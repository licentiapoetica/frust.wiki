# Decisions

How f0ckm-rust is built and changed, as decided on 2026-12-03. A decision here holds until a later entry replaces it.

f0ckm is for its maintainer's own sites **and** for other people who install it. Changes have to work for both.

## Contents

- [How changes land](#how-changes-land)
- [Checks on every pull request](#checks-on-every-pull-request)
- [Dependency updates](#dependency-updates)
- [Database changes](#database-changes)
- [Tests with a database](#tests-with-a-database)
- [Updating an install](#updating-an-install)
- [Frontends](#frontends)
- [Rules for new code](#rules-for-new-code)
- [Order of the work](#order-of-the-work)
- [Configuration](#configuration)
- [Frontends: shared building blocks](#frontends-shared-building-blocks)
- [Live events and caches](#live-events-and-caches)
- [Monitoring](#monitoring)
- [Order of the work, second round](#order-of-the-work-second-round)

## How changes land

- Every change goes through a pull request into `main`. Nobody pushes to `main` directly. The owner keeps an admin override for emergencies, such as a hotfix on a live site.
- `main` is protected: a pull request merges only when its checks pass.
- Pull requests are merged with **rebase and merge**, so each logical commit lands on `main` as it was written. Squash merging is turned off.
- Other installs follow `main`. Because every change on `main` has passed the checks, there are no version tags for now. Tags can come later if people need to say which version they run.

## Checks on every pull request

GitHub Actions runs:

- `cargo fmt --check`
- `cargo clippy`, failing on any warning
- `cargo test`, which includes `f0ckm check-frontends`
- the Docker build that `install.sh` uses runs only after a merge into `main`, not for pull requests: it took 8 to 10 minutes per pull request and compiles the same code as the checks above (changed on 2026-12-03)

The code gets formatted once, in one commit listed in `.git-blame-ignore-revs`. A `rustfmt.toml` keeps the current long-line style. A few clippy lints that would only cause churn are switched off in `Cargo.toml`: `collapsible_if`, the large error type, and too many arguments.

## Dependency updates

- Safe updates merge automatically once the checks pass. Safe means a patch update, or a minor update of a crate at version 1.0 or above.
- Breaking updates never merge automatically. That covers major updates and every minor update of a `0.x` crate, since `0.29 → 0.30` is breaking in Rust. They stay open with the `needs-port` label until someone ports them: one dependency per pull request, with the code changes and tests.
- Safe updates arrive grouped: one pull request per week each for Rust, npm and Docker.
- A dependency that should never move gets an `ignore` entry in `dependabot.yml`.

An update that needs code changes can't pass the checks, so it can't merge itself.

## Database changes

- A fresh install builds its database from `migrations/f0ckm_schema.sql`, which always holds the complete schema.
- Existing databases are upgraded by **numbered migrations** (`migrations/0001_….sql`, …):
  - each runs exactly once and is recorded in a `schema_migrations` table;
  - each runs in a transaction, unless it starts with a `-- no-transaction` line, for statements that can't run inside one;
  - a failed migration stops startup with a clear error, instead of the server running on half a schema.
- The old list of always-safe startup statements becomes the **baseline**. It keeps running on every start, so installs on any old version still upgrade. It is frozen, and a test fails if it grows.
- A fresh install marks all numbered migrations as done.
- Every database change goes into `f0ckm_schema.sql` **and** a new numbered file, in the same pull request.
- A test proves that "fresh from `f0ckm_schema.sql`" and "old database plus baseline plus numbered migrations" produce the same database.
- The first numbered migration closes gaps found on 2026-12-03:
  - `favorites_private`, `hide_fav_badge`, `user_emoji_favorites` and `sticker_packs` existed only in the schema file, so older installs never got them;
  - `passkey_credentials` had a startup statement but was missing from the schema file.

  The loose, never-run `migrations/*.sql` files are removed.
- Schema changes still have to survive a rolling deploy: add first, use in the next release, drop in the one after (see [[Scaling]]).

## Tests with a database

- Tests that need Postgres create a throwaway database, build it from `f0ckm_schema.sql`, load the edge-case data set, and drop it afterwards. Locally this uses the development Postgres, never the development site's own database. In CI it uses a Postgres container.
- These tests run only when a test database is configured, so `cargo test` still works offline.
- The **edge-case data set** lives in `server/tests/data/edge/`, one SQL file per case, loaded in name order (`010_item_zero.sql`, `020_unrated.sql`, …). A `README.md` there lists the cases. Adding a case means one new file and a test that uses it.
- It starts with these cases:
  - item 0 and item 1
  - slugs on and off
  - items with no rating
  - unlisted, private and admin-only items
  - inactive items
  - expired and burn-after-read items
  - an album
  - a user with a hidden fav badge
  - an anonymous fav
  - items of a deleted user
  - an empty tag context

Why: on 2026-12-03 a bug only happened on a live site, because only its data had an item with id 0. Test data with such cases catches that kind of bug for every install, without copying anyone's real data.

## Updating an install

`install.sh update`:

1. stops if tracked files have local changes (`config.yaml` is ignored by git, so it never blocks an update);
2. runs `git pull --ff-only`;
3. rebuilds the image and restarts with `docker compose up -d`, which means a few seconds of downtime;
4. prints the old and the new commit.

## Frontends

All five frontends (f0ckm, w0bm, f0ckv2, f0ckgle, f0ckyou) are the same tier. The joke frontends are built to the same quality and get the same care: every page and every feature, in every frontend, as set out in `views/frontends/README.md`.

## Rules for new code

The rules for new code in [[Scaling]] become binding. CLAUDE.md lists them next to the schema and design rules.

## Order of the work

Each step is its own pull request, in this order:

1. CI, the one-time formatting and the clippy cleanup
2. the GitHub settings: protection, rebase-only merging, Dependabot auto-merge and grouping
3. the test database and the edge-case data set
4. numbered migrations and the gap fix
5. `install.sh update`
6. CLAUDE.md: the scaling rules, the new schema rule and the pull request workflow

## Configuration

Decided on 2026-12-03, in the second round.

- **`config.yaml` covers how the server runs:** database, paths, secrets, bots, proxy, Tor. **The admin panel covers how the site behaves.**
- **27 feature switches moved to the panel** (dashboard → Settings → Features, a closed block). On the first start each switch takes its value from `config.yaml`, once. After that the panel decides, and the key in `config.yaml` is ignored: the log and the Features block say so, and the admin can delete the line. `f0ckm config-update` doesn't remove these keys, because it runs before the server's first start and can't know whether a value has been imported yet.
- **These stay in `config.yaml`:** `enable_tor_hs` (needs the Tor container), `private_society` with its gate settings, and `public_nsfw` / `public_untagged`.
- **`allow_comment_deletion` is gone.** Whether members may delete their own comments is the **Delete own comments** permission alone.
- **That's the end of the moving.** No further settings leave `config.yaml` (limits, guest and anonymous rules): who may do what is the job of the permission settings. **The admin dashboard stays as it is.**

## Frontends: shared building blocks

- All five frontends stay the same tier, with every feature. To keep that affordable, a feature becomes **one shared building block**: a server-rendered partial with stable class names, plus one shared script that relies only on `data-*` hooks. Each frontend styles it in its own CSS. Where its look needs other markup, it puts its own copy of the partial at the same path, and the template lookup prefers it. Polls already work this way (`snippets/comment-poll.html`).
- **Comments come first, f0ckm included,** one pull request per frontend: the shared block and f0ckm first, then f0ckgle, f0ckyou, f0ckv2 and w0bm. Each is checked with JavaScript on and off.
- **Everything keeps working without JavaScript.** The no-JS form and its JavaScript version are written once, in the block.

## Live events and caches

- One app server for now; no work on this. Live events already go through `pg_notify`. The rules for new code (CLAUDE.md, [[Scaling]]) keep the step to several servers cheap. The seven in-memory caches get checked when a second server is actually needed.

## Monitoring

- **`/healthz`** answers `200 ok` while the server runs and its database answers, `503` otherwise. The app container has a Docker healthcheck on it.
- **A watchdog in the app** exits when the server itself stops running its tasks for a minute (`F0CKM_WATCHDOG_SECS`), and Docker's restart policy starts it again. A database outage doesn't restart anything: it only shows in `/healthz`.
- **Errors and warnings** are kept grouped by kind in the database: count, first and last seen, the latest message, and the request and who sent it. Kinds not seen for 30 days are removed. The list is at `/admin/errors`, with an Errors and a Warnings tab, for admins only.
- **Admins get a notification** (for errors only, never for warnings) when a kind of error is new, or comes back after a quiet day, at most once a day per kind. It follows the "system notifications" and do-not-disturb settings.

## Order of the work, second round

1. Monitoring
2. The feature switches into the panel (the last move)
3. Comments as a shared block (five pull requests)
