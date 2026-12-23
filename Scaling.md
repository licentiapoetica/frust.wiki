# Scaling

How to take f0ckm from one server to more, and what in the code has to change on the way. Written in November 2026 against the `rust-port` branch; the file references are to that code.

**Short version:** one f0ckm process on one machine goes a long way. Scale up (bigger machine, tuned Postgres, a CDN for media) before scaling out. Running several f0ckm processes behind a load balancer works only after the blockers in [Running several app servers](#stage-4-running-several-app-servers) are fixed. Most of them are small.

## Contents

- [How f0ckm runs today](#how-f0ckm-runs-today)
- [What already scales](#what-already-scales)
- [The stages](#the-stages)
  - [Stage 0: measure first](#stage-0-measure-first)
  - [Stage 1: one bigger server](#stage-1-one-bigger-server)
  - [Stage 2: media through a cache or CDN](#stage-2-media-through-a-cache-or-cdn)
  - [Stage 3: Postgres on its own server](#stage-3-postgres-on-its-own-server)
  - [Stage 4: running several app servers](#stage-4-running-several-app-servers)
  - [Stage 5: uploads and transcoding on worker machines](#stage-5-uploads-and-transcoding-on-worker-machines)
  - [Stage 6: object storage](#stage-6-object-storage)
- [Database hot spots](#database-hot-spots)
- [Rules for new code](#rules-for-new-code)

## How f0ckm runs today

One `docker compose` stack on one host:

| Part | What it does | State it keeps |
|---|---|---|
| `f0ckm` | One Rust process (tokio + hyper, HTTP/1). Renders pages, serves the API and the live socket, serves every media file, processes uploads (ffmpeg, ImageMagick), runs the chat bots and all background jobs. | Files on local disk (bind mounts under `f0ckm-data/`), caches and some counters in memory |
| `f0ckm-db` | Postgres 17 | Everything else |
| `f0ckm-nginx` | nginx-proxy + acme-companion: TLS, forwards everything to `:1337` | None (no caching configured) |
| `tor` | SOCKS proxy for outgoing fetches, the .onion service | Tor keys |
| `anubis` (optional, `docker-compose.anubis.yml`) | Bot check between the proxy and `:1337`: proof of work for browsers, then a pass cookie | Open challenges in memory; pass cookies are signed with `ANUBIS_KEY` |

Media lives in local folders: `a`, `b` (item files), `c`, `t` (thumbnails), `ca` (cover art), `pending`, `deleted`, `emojis`, `memes`, `fonts`, `hall_cache`, `hall_custom`, `tag_cache`, `koepfe`, `tmp`, and a few more (see `docker-compose.yml`).

## What already scales

These parts need no changes for more traffic or more servers:

- **Async Rust.** One process uses every CPU core. There's no per-request thread or worker count to tune.
- **Live events go through Postgres.** Everything the live socket shows (comments, notifications, new items, chat, MOTD, bans, maintenance, …) is sent with `pg_notify`, and every f0ckm process LISTENs (`server/src/routes/notifications.rs`, `CHANNELS`). A second process gets the same events and passes them to its own sockets. Keep it that way (see [Rules for new code](#rules-for-new-code)).
- **Sessions are in the database** (`user_sessions`), with only a 5-second cache per process (`state.rs`, `Caches::session`). Any process can serve any logged-in user.
- **Login and registration limits are in the database** (`login_attempts`, `server/src/security.rs`), so they hold across processes.
- **Client IP behind proxies** is already handled: `X-Real-IP`, then the last `X-Forwarded-For` entry, or a configured CDN header (`server/src/http/mod.rs`). A load balancer only has to set one of them.
- **Templates, locales and `config.yaml` reload on change**, and the schema builds itself on an empty database.

## The stages

Do them in order and only when the numbers say so. Each stage is useful on its own.

### Stage 0: measure first

Find out what is actually full before changing anything:

| Watch | Where | Means |
|---|---|---|
| CPU of the f0ckm container, split into the server and its `ffmpeg`/`magick` children | `docker stats`, `top` | Children busy: uploads are the load → stage 5. Server busy: page rendering → stage 1 or 4. |
| Slow queries | `pg_stat_statements` (enable it), `log_min_duration_statement = 250ms` | See [Database hot spots](#database-hot-spots). |
| Connections in use | `SELECT count(*) FROM pg_stat_activity` vs `sql.max` | Pool too small, or queries too slow. |
| Bytes out per second, and which paths | nginx access log | Mostly `/b/` and `/t/`: media is the load → stage 2. |
| Disk space and IO wait | `df`, `iostat` | Disk full → bigger disk, or stage 6. |
| Response times | nginx `$request_time` in the log format | The number visitors feel. |

### Stage 1: one bigger server

The cheapest step, and no code changes. A single f0ckm process on a machine with many cores and fast NVMe disks serves a lot.

- **More cores and RAM.** f0ckm uses them all. Postgres wants RAM for its cache.
- **Tune Postgres** (it runs on the image's defaults today): `shared_buffers` ≈ 25 % of RAM, `effective_cache_size` ≈ 50–75 %, `work_mem` 16–64 MB, `random_page_cost = 1.1` on SSD. Pass them as `command: postgres -c shared_buffers=… -c …` in `docker-compose.yml`.
- **Connection pool:** `sql.max` (default 50) is the pool size of one process. Raise it only together with Postgres' `max_connections` (default 100). More connections doesn't make slow queries faster.
- **Separate disks** for `f0ckm-data/postgres` and the media folders, so uploads don't slow the database down.
- **Backups** before anything else: `pg_dump` plus the media folders. Every later stage moves data around.

### Stage 2: media through a cache or CDN

Media is most of the bytes, and right now every byte of every file goes through the f0ckm process (`server/src/routes/static_files.rs`, `server/src/http/files.rs`). That's on purpose: f0ckm checks every media request first (private and unavailable items, ratings, `protect_files`, burn after read, see `server/src/app.rs`). So the cache can't simply sit in front of everything.

Two ways, combine them:

1. **Cache what's public.** Static assets (`/s/`, versioned with `?v=<mtime>`), thumbnails `/t/` and public item files are the same for everyone. An nginx `proxy_cache` or a CDN for them takes most of the load off. Requests that f0ckm answers differently per visitor (private items, `protect_files` on, burn after read) must not be cached: f0ckm has to send `Cache-Control: private, no-store` for those and the cache has to respect it. **Check this before turning a cache on**: the private-item gate is the one place where a mistake leaks content.
2. **Let nginx send the bytes.** f0ckm does the checks and answers with an `X-Accel-Redirect: /internal/b/<file>` header; nginx streams the file from disk (`location /internal/ { internal; alias …; }`). The Rust process then only handles a few hundred bytes per media request. Needs a small change in `http/files.rs` (`serve_file` sends the header instead of the body when a config flag is set) and nginx needs the media folders mounted read-only.

Uploads: `client_max_body_size 10000M` and the 120 s timeouts are in `config/nginx/f0ck.conf`. A CDN in front usually caps request bodies (often 100 MB) and times out sooner, so keep uploads on a hostname that goes straight to nginx if large files are allowed.

### Stage 3: Postgres on its own server

When the database and f0ckm fight over CPU, RAM or disk: move `f0ckm-db` to its own machine and point `sql.host` (or `DB_HOST`) at it. No code changes.

- Keep the network between them short (same data centre): a page runs several queries in a row, so latency adds up.
- Use streaming replication to a standby for failover and backups (Patroni or a managed Postgres).
- **Read replicas** are possible later but need code: f0ckm has one pool (`server/src/db.rs`). Reads that can be a second old (feeds, item pages, search, rankings) could use a second pool on the replica. Writes, and reads right after a write (post a comment, then show it), must stay on the primary.
- **PgBouncer:** if many app processes need more connections than Postgres allows, put PgBouncer in **transaction mode** in front for normal queries, but the LISTEN connection (`PgListener` in `routes/notifications.rs` and `routes/tag_image.rs`) has to go **directly** to Postgres or through a session-mode pool. LISTEN through transaction mode silently receives nothing, and the live socket goes quiet without an error.

### Stage 4: running several app servers

Several f0ckm processes, on one or more machines, behind a load balancer. Needed when one process can't keep up, or for zero-downtime deploys. **This is where the code needs work first.** The list below is everything that assumes there is only one process.

#### Must fix (otherwise things break or happen twice)

| What | Where | What goes wrong with 2+ processes | Fix |
|---|---|---|---|
| **Media files on local disk** | every path under `cfg.paths` | An upload on server A isn't there on server B: broken images. | Shared storage for all media folders: NFS/CephFS mounted at the same paths (no code change), later [object storage](#stage-6-object-storage). `tmp` stays local per server (see the rename note below). |
| **Background jobs run in every process** | `main.rs` `spawn_background_tasks`, `retention::start`, `media::delete::spawn_expiry_purger`, `media::duration::spawn_filler`, `routes::tag_image::spawn_listener`, `routes::ranking::spawn_disk_size_task`, `routes::messages::spawn_cleanup`, `routes::register::spawn_invite_expiry`, `backfill_slugs`, the notification cleanup in `routes/notifications.rs` | Each runs N times: expired uploads purged twice at once, tag preview images rebuilt by every process on every tag change, the duration filler running ffprobe N times on the same file. | One config switch, e.g. `websrv.role: all \| web \| worker` (default `all`, so a single server stays as it is). Only `all`/`worker` start the jobs. Or: each job takes a Postgres advisory lock (`pg_try_advisory_lock`) and skips the round when another process holds it. The lock is safer: a crashed worker is replaced automatically. |
| **Chat bots** (IRC, Telegram, Matrix, Discord) | `bot::start` in `main.rs`, `server/src/bot/` | Every process logs in: the bot joins IRC N times, Telegram answers `getUpdates` with a conflict, every message is handled N times. | Same switch: start the bots only on one process (`worker`). |
| **Site settings changed in the admin panel** | `settings::save` (`server/src/settings.rs`) writes `site_settings` and updates only its own memory | Other processes keep the old setting until they restart. Only MOTD and maintenance mode already go through `pg_notify`. | After saving, `pg_notify('settings', key)`; every process re-reads its settings in the LISTEN loop (`settings::load_from_db`). Same for the halls cache (`update_halls_cache`) and emojis. |
| **Captchas** (Cap and the image captcha) | `cap.rs` `CHALLENGES`, `TOKENS`, `PASSES`; `cap_image.rs` `PENDING` | Challenge comes from A, the answer goes to B: B doesn't know it, the visitor fails the captcha. | Make the challenge self-contained (HMAC-signed with `main.secret`, with expiry; keep only "already redeemed" ids, in a small DB table), or store challenges in a table. Sticky load balancing hides it but isn't a fix. |
| **WebAuthn (passkeys) ceremonies** | `webauthn.rs` `PENDING`, `CONFIRMED` | The start request and the finish request land on different servers: login with a passkey fails. | Same as captchas: a DB table with a short expiry, or sticky sessions. |
| **Burn after read** | `burn.rs` `INDEX`, `DELIVERY` | The bytes already sent to the first viewer are counted per process. With range requests split over two servers, the item is burned too early, too late, or the claim check runs on stale data. | Route `/b/` for burn items to one server, or keep the delivery state in the database. |
| **Private / unavailable items index** | `private_items.rs`, `state.rs` `PrivateItems`, refreshed every 30 s in `main.rs` | An item made private on A is still served as public on B for up to 30 s. | `pg_notify('private_items', id)` on every visibility change; each process updates its index at once. Keep the 30 s refresh as a safety net. |
| **config.yaml** | `config.rs`, `watch_config` in `main.rs`, `config_write.rs` | Every server needs the same file. `f0ckm config-update` changes only the file on the machine it runs on. | Deploy one `config.yaml` to all servers (same mount, or config management). Nothing in the admin panel writes it today; keep it that way, or move such settings to `site_settings`. |
| **Generated files** | PWA icons (`pwa.rs`), tag images (`tag_image.rs`), hall images, fonts | Generated on one server's disk. | Solved by the shared storage above, with the jobs on one process. |

#### Fine, or worse but harmless

| What | Where | Effect | Do |
|---|---|---|---|
| Per-process rate limits | `routes/external.rs` `PROXY_RATE`, `routes/comment_upload.rs` `UPLOAD_RATE`, `routes/chat.rs` `USER_LAST_MSG`, `cap.rs`/`cap_image.rs` `IP_HITS`, `webauthn.rs` `STARTS`, `csp.rs` report counter | Each limit is N times as loose. | Fine for a few servers. Move the ones that matter (chat flood, comment uploads) to a table or Redis if N gets large. |
| Short caches | `state.rs` `Caches` (session 5 s, upload counts 30 s, feed counts 90 s), `media_gate.rs` (10 s), `hidden_items.rs`, `routes/apiv2/index/meta.rs` | Changes show up a few seconds later on other servers. A ban takes up to 5 s to bite elsewhere. | Fine. Logout and bans could also `pg_notify` to drop the session cache entry. |
| Live socket clients | `routes/notifications.rs` `HUB` | Each process only knows its own sockets, which is right, because every event comes through Postgres. | Nothing, as long as new events use `pg_notify` and not `HUB.broadcast` directly. |
| Startup migrations | `prepare_db` in `main.rs` | Two processes starting at once run them at the same time. They're idempotent (`IF NOT EXISTS`), but `ALTER TABLE` takes locks. | Take an advisory lock around `prepare_db`, or start one process first when deploying. |

#### Load balancer settings

- **WebSockets:** `/api/notifications/ws` needs `Upgrade` passed through and a long read timeout. When a server goes away, clients reconnect (`F0ckLive` in `f0ck-core.js`) and land on another one. Events sent while a client was disconnected are not replayed; frontends that should catch up do it in their `reconnected` hook.
- **Client IP:** set `X-Real-IP` on the load balancer, and make sure the f0ckm servers aren't reachable without it (the header is trusted).
- **Sticky sessions** aren't needed once the "must fix" list is done. Before that, sticky by cookie or IP hides the captcha and WebAuthn problems, but not the background jobs or the bots.
- **Health check:** add a cheap `/healthz` route (process up, `SELECT 1`) instead of pointing the balancer at the homepage.
- **Rolling deploys:** stop sending traffic to a server, let its requests finish, restart it, repeat. The schema must work for the old and the new code while both run: add columns first, remove them a release later.

### Stage 5: uploads and transcoding on worker machines

Uploads run inside the upload request: the file is checked, hashed, transcoded (`media::transcode::transcode_to_mp4` in `routes/uploads/upload.rs`, `routes/apiv2/upload_url.rs`, `cli/import.rs`) and thumbnailed while the visitor waits. A few large videos at once use all the CPU of the web server and slow every page.

The change:

1. The upload request only stores the original file (in shared storage) and inserts the item with a state such as `processing`.
2. A **job table** (`media_jobs`: id, item_id, kind, state, attempts, locked_at, error) holds the work. Workers take jobs with `SELECT … FOR UPDATE SKIP LOCKED`, so any number of workers can run without a queue server. Put the table in `f0ckm_schema.sql` and `STARTUP_MIGRATIONS` (see `CLAUDE.md`).
3. A worker is the same f0ckm binary started as `f0ckm worker` (or `websrv.role: worker`): it transcodes, makes thumbnails, phash and duration, then sets the item active and sends the existing `pg_notify('new_item', …)`. The upload page already updates live, so visitors see the item appear.
4. The duplicate check (phash) moves into the worker; the upload answer says "processing" instead of "done".

This also fixes long upload requests running into proxy timeouts, and a restart in the middle of a transcode no longer loses the upload (the job is picked up again).

**Rename across filesystems:** `tmp` is best kept on local disk for speed, but `rename()` from local `tmp` to a shared `b` fails (`EXDEV`). `media::move_file` (`server/src/media/mod.rs`) already falls back to copy + delete. There are also direct `tokio::fs::rename` calls in `routes/uploads/upload.rs`, `routes/apiv2/upload_url.rs`, `routes/external.rs`, `routes/comment_upload.rs` and `media/delete.rs`. Those that stay inside one folder are fine. Any that move a file between `tmp`, `pending`, `deleted` and the media folders must use `move_file`, unless all of them live on the same shared filesystem.

### Stage 6: object storage

When the media no longer fits on one disk, or the shared filesystem becomes the bottleneck: store media in S3-compatible storage (MinIO, Garage, SeaweedFS self-hosted; Backblaze B2, Cloudflare R2, Hetzner Object Storage hosted).

- Put every file operation behind one small storage interface first (`put`, `get`/stream with range, `delete`, `move`, `exists`), with a local-disk implementation that behaves exactly as today. Then add the S3 one. Today paths are joined all over the code (`cfg.paths.b.join(…)`), so this is the largest refactor in this document. Doing the interface early, even with only the disk backend, makes the later switch a config change.
- **Serving:** public files from the bucket through the CDN. For gated files f0ckm keeps doing the checks and redirects to a **short-lived signed URL** (or proxies the stream). `pending` and `deleted` become prefixes or separate buckets, a "move" is copy + delete.
- ffmpeg and ImageMagick need local files: workers download to `tmp`, process, upload the results.
- Migrate with a script that copies folder by folder and a config flag per folder, so it can happen while the site runs.

## Database hot spots

Queries that are fine now and get slow as tables grow. Watch them in `pg_stat_statements`:

| Pattern | Where | Grows with | Fix when needed |
|---|---|---|---|
| `OFFSET` pagination | `f0cklib/feed.rs` | page number: page 500 reads and throws away 500 pages of rows | Keyset pagination (`WHERE id < last_seen_id ORDER BY id DESC LIMIT n`). The feed already has `newer_than`; an `older_than` cursor is the counterpart. Keep page numbers for links, as an approximation. |
| `ORDER BY random()` | `routes/scroller.rs`, `f0cklib/recommend.rs` | the whole matching table, every request | Random id in `[min, max]` then `WHERE id >= x LIMIT 1`, or `TABLESAMPLE SYSTEM`, or a pre-shuffled list refreshed every few minutes. |
| `ILIKE '%text%'` | `f0cklib/query.rs` (tag names, titles, user names) | number of tags / items | `CREATE EXTENSION pg_trgm` and GIN trigram indexes on `tags.tag`, `items.title`, `"user".login`. Schema + startup migration, as always. |
| Correlated `count(*)` per item (favs, comments, tag count) for sorting and filters | `f0cklib/feed.rs`, `f0cklib/query.rs` | items × favs/comments | Counter columns on `items` kept up to date by triggers, or a materialized view refreshed by the worker. |
| Total counts for page numbers | `Caches::feed_count` (90 s) | listing size | Already cached. With very large tables, show "many" instead of an exact number. |

Before scaling hardware for a slow page, run `EXPLAIN (ANALYZE, BUFFERS)` on its query. A missing index is cheaper than a second server.

## Rules for new code

Keep these and every stage above stays easy:

1. **No new state in process memory that other processes need.** If two servers must agree on it (a challenge, a token, a counter that's a security limit), it goes in Postgres. Caches are fine if being a few seconds stale is harmless.
2. **Every live event goes through `pg_notify`**, never straight to `HUB`. Then it reaches the sockets on every server.
3. **A change that other processes cache sends a `pg_notify`** (settings, halls, emojis, private items, …), and the LISTEN loop refreshes the cache.
4. **New background jobs** run only where jobs run (one role or an advisory lock), and must be safe to run twice.
5. **File access through the path helpers**, never by building paths from strings in a route, so a storage backend can replace them in one place. Moves use the copy-fallback helper, not bare `rename`.
6. **No work longer than a few seconds inside a request.** Anything that runs ffmpeg/ImageMagick on large input, or calls slow outside services, should be able to become a job.
7. **Schema changes that survive a rolling deploy:** add first, use in the next release, drop in the one after.
