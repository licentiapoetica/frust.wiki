# Configuration

f0ckm is configured through a single file, `config.yaml` in the repository root (copy it from `config_example.yaml`). The server watches it and applies edits to the running config. A file that fails to parse is ignored and the running config stays in place. Many values are read only once at startup (port, database, chat clients, IP hash secret, most template flags), so **restart after changing those**. Installs that still have an old `config.json` convert it once with `npm run config:migrate` (see the README).

Some settings live in the database instead and are changed in the admin panel. See [Site settings (admin panel)](#site-settings-admin-panel).

> **New settings:** `f0ckm config-update` adds the settings `config.yaml` is missing from `config_example.yaml`, with their comments, and leaves existing values alone (`--dry-run` lists them, `--from <file>` or `--from -` reads another example). `install.sh` runs it on every run, with the example filled in for the install (domain, `development: false`, `sql.host: f0ckm-db`), so re-running the installer keeps a production config up to date.

## Feature switches

The settings marked **Admin panel** below (the on/off switches such as lists, polls, chat, albums, direct messages and Flash, the upload rules, the comment settings, registration, what guests and anonymous accounts see, storing IPs, how long data is kept, the appearance, the media types, the captcha, the remote mirror's behaviour, the forgot-password link and the private society) are set in the admin panel, on the Site settings page (dashboard → Tools → Site settings). They're stored in the database, so a change applies at once on every server.

When a server with this change starts for the first time, each switch takes the value `config.yaml` has for it. From then on the panel decides: the key in `config.yaml` is ignored, the log says so at startup, and the Site settings page lists the keys that can be deleted. `f0ckm config-update` leaves them in place, because it runs before the server's first start and can't know yet whether a value has been imported. A new install starts with the values `config_example.yaml` used to have.

## Cloudflare gate page

What the fake Cloudflare error page says (`private_society` on, `private_society_gate` set to `cloudflare`) is set on the Site settings page, in the section "Cloudflare gate page" (`/admin/settings#gate`). These settings exist only in the admin panel and have no key in `config.yaml`, except the city (`websrv.private_society_gate_location`).

- **Heading:** title, error code, and the "Visit ... for ..." line (text, link, what for, or no line at all).
- **Browser, Cloudflare and Host:** for each, the status (Ok or Error), location, name and status text, and which of the three the arrow points at. An empty host location shows the site's address.
- **City:** behind Cloudflare, each visitor sees the data centre closest to them, and the real Ray ID. With "Visitor's own data centre" off, or when the site isn't behind Cloudflare, the page shows the city from the settings.
- **Explanation and footer:** "What happened?", "What can I do?" (plain text, line breaks are kept) and the "Performance & security by" name and link. Links have to start with `http://` or `https://`.

A preset fills in all of these at once and is saved right away; "Bad Gateway (default)" resets them. The preview shows what is typed before it is saved.

The sign-in stays hidden on the page: it opens from the last "a" of the title (the last letter if there is none) or from the bottom left corner of the window.

## Contents

- [main](#main)
- [Feature flags (top level)](#feature-flags-top-level)
- [anonymous_permissions](#anonymous_permissions)
- [Content types and ratings](#content-types-and-ratings)
- [websrv](#websrv)
- [clients](#clients)
- [sql](#sql)
- [Feature switches](#feature-switches)
- [Cloudflare gate page](#cloudflare-gate-page)
- [admins](#admins)
- [mimes](#mimes)
- [apis](#apis)
- [remote](#remote)
- [smtp](#smtp)
- [cap](#cap)
- [Other keys not in the example config](#other-keys-not-in-the-example-config)
- [Environment variables](#environment-variables)
- [Site settings (admin panel)](#site-settings-admin-panel)

"Code default" means the value the code falls back to when a key is missing. Rows marked *not in example config* are read by the code but missing from `config_example.yaml`.

## main

| Key | Type | Default | Description |
|---|---|---|---|
| `main.url.full` | string | `https://example.com` | Public base URL without trailing slash. Used for absolute links (bot messages, notifications, activation and reset mails). If it starts with `https`, cookies get the `Secure` flag and HSTS is sent. |
| `main.url.domain` | string | `example.com` | Bare host name. Used in page titles, OpenGraph URLs, the navbar brand (if `websrv.custom_navbar_brand_text` is empty), and as the WebAuthn RP ID unless `websrv.passkey_rp_id` is set. |
| `main.url.regex` | string | `example\.com` | Regex fragment matching your domain. The chat bot uses it to recognise links to your own site and reply with item info. |
| `main.url.base` | string | none | *Not in example config.* Base URL used to work out the site host for global chat background image URLs. Code default: `http://<main.url.domain>`. |
| `main.onion` | string | `http://your-onion-address.onion` | Your .onion URL. When set (and `websrv.enable_tor_hs` is not `false`) clearnet responses carry an `Onion-Location` header. |
| `main.socks` | string | `socks5h://tor:9050` | SOCKS5 proxy for outbound fetches: URL uploads via yt-dlp, the 4chan viewer, and metadata extraction. `tor:9050` is the bundled tor container; use `socks5h://127.0.0.1:9050` when the server runs outside Docker. `socks5h` resolves DNS through the proxy. Empty means a direct connection. |
| `main.mail` | string | `admin@example.com` | Contact address shown on the `/about` and `/privacy` pages. |
| `main.maxfilesize` | integer (bytes) | `104857600` | Maximum upload size for normal users. Code default: 150 MiB in the web upload handler. |
| `main.adminmultiplier` | number | `3.5` | Multiplier applied to `maxfilesize` (and to the comment attachment limit) for admins. |
| `main.upload_limit` | integer | `300` | **[Admin panel](#feature-switches).** Maximum uploads per user in a rolling 12-hour window. Admins and moderators are exempt. Code default: `69`. |
| `main.ignored` | list of strings | `[example.net, example.org]` | **Gone.** It was never read. |
| `main.invite_secret` | string | `YOUR_SECRET_HERE` | Secret mixed into invite tokens created through the Matrix `!invite` command. Also used as the IP hashing secret if neither `IP_HASH_SECRET` nor `main.ip_hash_secret` is set. Replace with a random value. |
| `main.ip_hash_secret` | string | `""` | HMAC-SHA256 secret for hashing IPs. The `IP_HASH_SECRET` environment variable takes precedence and is the recommended place for it. If neither is set, `invite_secret` is used. Startup fails if no secret is available at all. |
| `main.ip_hash_legacy_secrets` | list of strings | `[]` | Previous IP hash secrets. Only used to match bans hashed before a secret rotation, never to create new hashes. `invite_secret` is added automatically when a dedicated secret is set. |
| `main.hide_comments_from_public` | boolean | `false` | **[Admin panel](#feature-switches).** If `true`, comments are hidden from visitors who are not logged in. |
| `main.guest_anonymize` | boolean | `false` | **[Admin panel](#feature-switches).** If `true`, visitors who are not logged in don't see usernames (taggers, favoriters and similar). |
| `main.anon_anonymize` | boolean | `false` | **Gone.** It never applied (`anonymous_permissions.anonymize_users` always won); that one is in the admin panel. |
| `main.timezone` | string | `UTC` | Sets the process `TZ` unless `TZ` is already set in the environment. |
| `main.development` | boolean | `true` | Development mode. Forced to `false` when `NODE_ENV=production`, `CONTAINER=true`, or the DB host is `f0ckm-db` (Docker). When `true`: DB host defaults to `localhost`, port 5432 becomes 5454, `STORAGE_DIR` defaults to `f0ckm-data`, debug logging is on, and `127.0.0.1` is never IP-banned. Set it to `false` on any public instance. |
| `main.comment_max_length` | integer | none | *Not in example config.* Maximum comment length in characters (enforced server side and passed to the client). Unset means no limit. |
| `main.curl_impersonate` | boolean or string | none | *Not in example config.* Controls the browser-impersonating curl used by the 4chan viewer. `false` disables it. A string adds that directory to the search path. When unset, `curl_<browser><version>` binaries are looked up on `PATH` (the Docker image ships them). |
| `main.secret` | string | none | *Not in example config.* HMAC secret that signs the admin "impersonate user" cookie. When unset, a random key is generated at each start, so active impersonations end on restart. Set it to keep them across restarts. |
| `main.sitename` | string | none | *Not in example config.* Relying-party name shown by the browser when a passkey is registered. Code default: `f0ck.dev`. |
| `main.trigger` | string | `!w` | **Set on `/admin/chatbots`.** Upload command of every chat bot that has none of its own. |
| `main.upload_channel_keyword` | string | `w0bm` | **Set on `/admin/chatbots`.** IRC channels with this in their name take every link as an upload, without the command. |
| `main.bot_youtube_download` | boolean | `false` | **Set on `/admin/chatbots`.** `true` downloads YouTube links with yt-dlp. Otherwise they become embedded YouTube items like a web YouTube upload (skipped when `websrv.enable_youtube_upload` is `false`). |
| `main.telegram_forwards` | string | `anyone` | **Set on `/admin/chatbots`.** Who uploads by forwarding a message to the Telegram bot: `anyone`, `linked` or `off`. |

## Feature flags (top level)

These keys sit at the top level of the file, not under `main` or `websrv`. Several also accept the same key under `websrv` (see [Other keys](#other-keys-not-in-the-example-config)).

| Key | Type | Default | Description |
|---|---|---|---|
| `enable_pdf` | boolean | `false` | **[Admin panel](#feature-switches).** Allow PDF uploads. `application/pdf` must also be listed in `allowedMimes` and `mimes`, otherwise the upload is rejected earlier. |
| `enable_nsfl` | boolean | `false` | **[Admin panel](#feature-switches).** Enable the NSFL rating. Uploads rated NSFL are rejected while this is off. At startup the code checks that the tag with id `nsfl_tag_id` is called `nsfl` and warns if not. |
| `enable_comments` | boolean | `true` | **[Admin panel](#feature-switches).** `false` disables comments site-wide: comment routes are blocked and the comment UI is hidden. |
| `enable_private_uploads` | boolean | `true` | **[Admin panel](#feature-switches).** Allow upload visibility other than public (1 = unlisted, 2 = private). When `false` every upload is public. |
| `enable_expiring_uploads` | boolean | `true` | **[Admin panel](#feature-switches).** Allow uploads with an expiry time (a preset or a custom amount, at least 1 minute), after which they are deleted, and burn-after-read uploads. |
| `default_upload_visibility` | integer | `0` | **[Admin panel](#feature-switches).** Default visibility for new uploads: `0` public, `1` unlisted, `2` private. A user's own default setting takes precedence when `allow_user_upload_visibility` is on. |
| `allow_user_upload_visibility` | boolean | `true` | **[Admin panel](#feature-switches).** Let users choose visibility per upload (form field or `X-Upload-Visibility` header) and set their own default. When `false`, `default_upload_visibility` is always used. |
| `enable_item_slugs` | boolean | `true` | **[Admin panel](#feature-switches).** Address items by a random 11-character slug instead of the numeric ID. Missing slugs are backfilled at startup. |
| `enable_anonymous_access` | boolean | `true` | **[Admin panel](#feature-switches).** Let visitors use the site through an anonymous identity (tied to a device fingerprint) without registering. What they may do is set by `anonymous_permissions`. When `false`, existing anonymous sessions are logged out. |
| `onara` | boolean | `false` | **[Admin panel](#feature-switches).** Default for the per-user "Onara viewer" (opens items in a fullscreen modal instead of the item page). Users can always change it themselves. |

## anonymous_permissions

Permissions for anonymous-access users (see `enable_anonymous_access`). Any key you leave out falls back to its code default, which matches the example values.

| Key | Type | Default | Description |
|---|---|---|---|
| `anonymous_permissions.upload` | boolean | `false` | **Gone.** The Anon role on the Permissions page decides; config.yaml's value was carried over into it once. |
| `anonymous_permissions.comment` | boolean | `true` | **Gone.** The Anon role on the Permissions page decides; config.yaml's value was carried over into it once. |
| `anonymous_permissions.comment_attachments` | boolean | `false` | **Gone.** The Anon role on the Permissions page decides; config.yaml's value was carried over into it once. |
| `anonymous_permissions.comment_vote` | boolean | `true` | **Gone.** It was never checked anywhere. |
| `anonymous_permissions.poll_vote` | boolean | `true` | **Gone.** The Anon role on the Permissions page decides; config.yaml's value was carried over into it once. |
| `anonymous_permissions.tag` | boolean | `true` | **Gone.** The Anon role on the Permissions page decides; config.yaml's value was carried over into it once. |
| `anonymous_permissions.tag_vote` | boolean | `true` | **Gone.** It was never checked anywhere. |
| `anonymous_permissions.favorite` | boolean | `true` | **Gone.** The Anon role on the Permissions page decides; config.yaml's value was carried over into it once. |
| `anonymous_permissions.rate_item` | boolean | `false` | **Gone.** The Anon role on the Permissions page decides; config.yaml's value was carried over into it once. |
| `anonymous_permissions.filter` | boolean | `true` | **[Admin panel](#feature-switches).** May switch content modes and mime filters. When `false` they are locked to SFW. |
| `anonymous_permissions.exclude_tags` | boolean | `true` | **[Admin panel](#feature-switches).** May exclude tags from their feed. If unset, this follows `filter`. |
| `anonymous_permissions.chan` | boolean | `false` | **Gone.** The Anon role on the Permissions page decides; config.yaml's value was carried over into it once. |
| `anonymous_permissions.anonymize_users` | boolean | `false` | **[Admin panel](#feature-switches).** Hide usernames from anonymous users (like `main.guest_anonymize` for guests). |
| `anonymous_permissions.allowed_modes` | list | `[sfw, nsfw, untagged, all, nsfl]` | **[Admin panel](#feature-switches).** Content modes anonymous users may switch to. Removing `nsfw`/`nsfl` also filters those ratings out of their feeds. |
| `anonymous_permissions.allowed_mimes` | list | `[image, video, audio, flash, pdf]` | **[Admin panel](#feature-switches).** Media categories anonymous users may filter by. |

## Content types and ratings

| Key | Type | Default | Description |
|---|---|---|---|
| `allowedModes` | list of strings | `[sfw, nsfw, untagged, all, nsfl]` | Content modes, indexed by mode number (0 = sfw, 1 = nsfw, 2 = untagged, 3 = all, 4 = nsfl). A request to switch to a mode whose index has no entry is ignored. Keep the order. |
| `allowedMimes` | list of strings | `[audio, image, video, application/x-shockwave-flash, ...]` | **[Admin panel](#feature-switches).** Upload allow-list. An entry without `/` (e.g. `image`) allows every `image/*` type in `mimes`, and an entry with `/` allows that exact type. The guest scroller uses the `video`/`image`/`audio` entries. |
| `nsfl_tag_id` | integer | `4` | Tag ID of the NSFL rating tag (the seed script creates `nsfl` as tag 4). Code default: `3`. |
| `nsfp` | list of integers | `[2, 3, 4]` | "Not safe for public" tag IDs. Items with these tags are hidden from visitors who are not logged in and from anonymous users; their direct media URLs (`/b/`, `/t/`, `/ca/`) answer `403` for them (under `private_society` guests get the gate's `502`). Rating tags (2 = NSFW, `nsfl_tag_id`) are exempted where `public_nsfw` or `anonymous_permissions.allowed_modes` permit them. Can be overridden in the admin panel (`nsfp` site setting). |

## websrv

### Server, language, appearance

| Key | Type | Default | Description |
|---|---|---|---|
| `websrv.port` | string or integer | `"1337"` | HTTP listen port. The Docker setup expects 1337. |
| `websrv.language` | string | `en` | **[Admin panel](#feature-switches).** Default UI language: `en`, `de`, `nl` or `zange`. Code default: `en`. |
| `websrv.allow_language_change` | boolean | `true` | **[Admin panel](#feature-switches).** Let users choose their own language in settings. |
| `websrv.cache` | boolean | `false` | **Gone.** Nothing read it. |
| `websrv.eps` | integer | `155` | **[Admin panel](#feature-switches).** Items per page in feeds (entries per site). Required: there is no fallback for the main feed. |
| `websrv.default_thumb_size` | string | `m` | **[Admin panel](#feature-switches).** Default thumbnail size in the grid: `s`, `m`, `l` or `xl`. Code default: `m`. |
| `websrv.background` | boolean | `true` | **[Admin panel](#feature-switches).** Default for the per-user animated background. Code default: `true`. |
| `websrv.description` | string | `Example Description` | **[Admin panel](#feature-switches).** Default meta description of pages. Code default: `The webs dumpster`. |
| `websrv.themes` | list of strings | `[amoled]` | **[Admin panel](#feature-switches).** Themes users can pick from. The first entry is the fallback for unknown theme names. |
| `websrv.theme` | string | `amoled` | **[Admin panel](#feature-switches).** Default theme. Code default: `f0ck`. |
| `websrv.frontend` | string | `f0ckm` | **[Admin panel](#feature-switches).** The frontend new visitors get (`f0ckm` or an installed one). |
| `websrv.frontend_switch` | boolean | `true` | **[Admin panel](#feature-switches).** Visitors may switch to another frontend (`/frontend/<name>`). |
| `websrv.frontends` | list | `[]` | **[Admin panel](#feature-switches).** The frontends visitors may switch to; empty: all installed ones. The site's own frontend is always available. |
| `websrv.languages` | list | `[en, de, nl, zange]` | **[Admin panel](#feature-switches).** The languages visitors may pick; empty: all of them. The default language is always offered. |
| `websrv.bad_apple.enabled` | boolean | `true` | **[Admin panel](#feature-switches).** The Konami code (and links to `#bad-apple`) plays Bad Apple. |
| `websrv.bad_apple.theme` | string | `classic` | **[Admin panel](#feature-switches).** The player's window: `win10`, `classic`, `xp` or `breeze`. |
| `websrv.bad_apple.sound` | boolean | `true` | **[Admin panel](#feature-switches).** `false` plays it silently. |
| `websrv.default_font` | string | `""` | **[Admin panel](#feature-switches).** File name of a font in the fonts directory (`/s/fonts/`) used as the default font. Empty means the theme font. Fonts can be uploaded in the admin panel (Tools → Fonts). |
| `websrv.default_layout` | string | `legacy` | **[Admin panel](#feature-switches).** Default item page layout: `legacy` or `modern`. Any value other than `legacy` means modern. Code default: `modern`. |
| `websrv.custom_favicon` | string | `/s/img/favicon.gif` | Favicon URL (also the PWA manifest icon). Empty means `/s/img/favicon.gif`. A favicon uploaded in the admin panel (Branding) takes precedence until it is removed there. |
| `websrv.custom_brand_image` | string or list | `[]` | Navbar logo image URL(s). Only the initial value: once a brand image is set in the admin panel (`brand_image_url` site setting), that takes precedence. |
| `websrv.custom_navbar_brand_text` | string | `""` | Text in the navbar brand, shown next to the brand image when there is one. Empty: only the image, or `main.url.domain` without one. Only the initial value: once the brand text is saved in the admin panel (`brand_text` site setting), that takes precedence. |
| `websrv.show_koepfe` | boolean | `false` | **[Admin panel](#feature-switches).** Show the "Köpfe" overlay (a random image from a list). Users can hide it individually. |
| `websrv.koepfe` | list of strings | `[]` | **[Admin panel](#feature-switches).** Image URLs for the Köpfe overlay. Only used when the `koepfe` storage directory has no images. |
| `websrv.hide_sidebar_default` | boolean | `true` | **[Admin panel](#feature-switches).** Right sidebar is collapsed by default until the user toggles it. Code default: `false`. |
| `websrv.phrases` | list of strings | `[Hello World]` | **[Admin panel](#feature-switches).** Random phrase shown on item pages and the tags page. Required: an empty or missing list breaks those pages. |
| `websrv.show_content_warning` | boolean | `true` | **[Admin panel](#feature-switches).** Show a content warning modal to visitors. |
| `websrv.show_mime_picker` | boolean | `true` | **[Admin panel](#feature-switches).** Show the media type picker in the filter/excluded-tags dialog. |
| `websrv.enable_item_title` | boolean | `true` | **[Admin panel](#feature-switches).** Enable item titles (upload form field and display). |
| `websrv.enable_dynamic_thumbs` | boolean | `false` | **[Admin panel](#feature-switches).** In the main feed, show items with 5 or more favorites plus comments as larger thumbnails. |
| `websrv.enable_autoplay` | boolean | `false` | **[Admin panel](#feature-switches).** Default autoplay setting for new users and guests. `false` gives new accounts autoplay disabled. Code default: `true`. |
| `websrv.enable_swiping` | boolean | `true` | **[Admin panel](#feature-switches).** Default swipe-navigation setting for new users and guests. |
| `websrv.user_alternative_infobox` | boolean | `false` | **[Admin panel](#feature-switches).** Default for the per-user "alternative infobox" item layout. Code default: `true`. |
| `websrv.user_alternative_steuerung` | boolean | `false` | **[Admin panel](#feature-switches).** Default for the per-user "alternative controls" (Steuerung) item layout. Code default: `true`. |
| `websrv.paths.images` | string | `/b` | URL prefix of original files in generated links. This changes links only, not where files are served from. |
| `websrv.paths.thumbnails` | string | `/t` | URL prefix of thumbnails in generated links. |
| `websrv.paths.coverarts` | string | `/ca` | URL prefix of audio cover art in generated links. |
| `websrv.paths.emojis` | string | `/emojis` | Not read by the current code. |
| `websrv.paths.memes` | string | `/memes` | Not read by the current code. |

### Privacy, IP logging and retention

| Key | Type | Default | Description |
|---|---|---|---|
| `websrv.log_user_ips` | boolean | `false` | **[Admin panel](#feature-switches).** Store user IPs (sessions, uploads, comments, reports, ...). When `false`, no IPs are persisted. |
| `websrv.hash_user_ips` | boolean | `true` | When IPs are stored, store HMAC-SHA256 hashes instead of raw addresses (see `main.ip_hash_secret`). Code default: `false`. |
| `websrv.anon_hw_fingerprint` | boolean | `true` | **[Admin panel](#feature-switches).** Compute and store a device fingerprint for anonymous users (used to enforce bans). `false` stops collection and purges stored fingerprints on every retention run. Shown on `/privacy`. |
| `websrv.retention_ip_days` | integer | `30` | **[Admin panel](#feature-switches).** Days before stored IPs are deleted (`user_ips` rows) or nulled (other tables). `0` keeps them forever. The retention job runs hourly. |
| `websrv.retention_activity_log_days` | integer | `90` | **[Admin panel](#feature-switches).** Days before anonymous activity log entries are deleted. `0` = forever. |
| `websrv.retention_login_attempts_days` | integer | `30` | **[Admin panel](#feature-switches).** Days before login attempt records are deleted. `0` = forever. |
| `websrv.retention_sessions_days` | integer | `365` | **[Admin panel](#feature-switches).** Sessions unused this long are deleted (logged out). `0` = forever. |
| `websrv.retention_fingerprint_days` | integer | `365` | **[Admin panel](#feature-switches).** Device fingerprints of anonymous identities inactive this long are cleared. `0` = forever. Active bans are never touched. |
| `websrv.retention_scraper_days` | integer | `30` | **[Admin panel](#feature-switches).** Days before the scraper guard's per-hour request counts and past blocks are deleted. `0` = forever. |

### Registration, accounts and access

| Key | Type | Default | Description |
|---|---|---|---|
| `websrv.open_registration` | boolean | `false` | **Gone.** The dashboard's Registration switch alone decides whether registration is open. A value config.yaml decided with (`open_registration_web_toggle: false`) was carried over into that switch once. |
| `websrv.open_registration_web_toggle` | boolean | `false` | **Gone.** The dashboard's Registration switch alone decides whether registration is open. A value config.yaml decided with (`open_registration_web_toggle: false`) was carried over into that switch once. |
| `websrv.open_registration_require_mail_andor_token` | boolean | `false` | **[Admin panel](#feature-switches).** With open registration, require a valid email (account activated by mail link) or an invite token. When `false`, username and password are enough and the account is active immediately. |
| `websrv.registration_applications` | boolean | `false` | With registration closed, visitors without an invite token can apply with a message (20 to 1000 characters); admins approve or decline under `/admin/applications`. Only the value until the admin panel toggle is saved (`registration_applications` site setting). |
| `websrv.registration_applications_require_email` | boolean | `false` | Applications need an email address. Only the value until the admin panel toggle is saved (`applications_require_email` site setting). |
| `websrv.private_society` | boolean | `false` | **[Admin panel](#feature-switches).** Require login for the whole site. Visitors who are not logged in get a fake error "gate" page, and AJAX requests get a 502. Login, registration and static assets stay reachable. |
| `websrv.private_society_gate` | string | `cloudflare` | **[Admin panel](#feature-switches).** Gate page style: `cloudflare` (fake Cloudflare error page), `custom` (render `private_society_gate_template`), anything else means a plain nginx "502 Bad Gateway" page. |
| `websrv.private_society_gate_location` | string | `Frankfurt` | **[Admin panel](#feature-switches).** City shown under "Cloudflare" on the fake Cloudflare gate page. Behind Cloudflare every visitor sees the city of their own data centre instead (from the `CF-Ray` header), unless "Visitor's own data centre" is off. See [Cloudflare gate page](#cloudflare-gate-page). |
| `websrv.private_society_gate_template` | string | `_gate_template` | **[Admin panel](#feature-switches).** View name in `views/` (without `.html`) used when the gate is `custom`. |
| `websrv.protect_files` | boolean | `false` | **[Admin panel](#feature-switches).** Require a session cookie for direct file URLs. Without one, the request gets 401 (or the gate page under `private_society`). |
| `websrv.public_nsfw` | boolean | `false` | **[Admin panel](#feature-switches).** Let visitors who are not logged in see NSFW items. |
| `websrv.public_untagged` | boolean | `false` | **[Admin panel](#feature-switches).** Let visitors who are not logged in see unrated (untagged) items. |
| `websrv.enable_tor_hs` | boolean | `true` | When `false`, requests arriving via a .onion host get 503. When `true` and `main.onion` is set, the `Onion-Location` header is sent. |
| `websrv.inactivity_ban_days` | integer | `60` | **[Admin panel](#feature-switches).** Permanently ban regular accounts (not admins or moderators) that have not been seen for this many days, and end their sessions. Checked every 6 hours. `0` or unset disables it. |
| `websrv.enable_user_api_keys` | boolean | `true` | **[Admin panel](#feature-switches).** Let users create personal API keys (`X-API-Key` uploads). |
| `websrv.enable_user_invites` | boolean | `true` | **[Admin panel](#feature-switches).** Let eligible users create invite tokens. |
| `websrv.user_invite_slots` | integer | `2` | **[Admin panel](#feature-switches).** Invite tokens per user. A slot frees up 30 days after its token is used. Code default: `2`. |
| `websrv.invite_criteria.uploads` | integer | `10` | **[Admin panel](#feature-switches).** Minimum uploads before a user may invite. Code default: `150`. |
| `websrv.invite_criteria.age_days` | integer | `10` | **[Admin panel](#feature-switches).** Minimum account age in days. Code default: `30`. |
| `websrv.invite_criteria.comments` | integer | `10` | **[Admin panel](#feature-switches).** Minimum comments. Code default: `66`. |
| `websrv.invite_criteria.tags` | integer | `10` | **[Admin panel](#feature-switches).** Minimum tags added. Code default: `200`. |
| `websrv.enable_data_export` | boolean | `true` | **[Admin panel](#feature-switches).** Let registered users export their data from settings. |
| `websrv.enable_profile_description` | boolean | `true` | **[Admin panel](#feature-switches).** Let users set a profile description. |
| `websrv.user_banner_enabled` | boolean | `true` | **[Admin panel](#feature-switches).** Let users upload a profile banner. |
| `websrv.comment_banner_enabled` | boolean | `true` | **[Admin panel](#feature-switches).** Show user banners on comments (requires `user_banner_enabled`). |
| `websrv.comment_banner_max_height` | integer (px) | `300` | **[Admin panel](#feature-switches).** Maximum height of banners on comments. |

### Uploads

| Key | Type | Default | Description |
|---|---|---|---|
| `websrv.web_url_upload` | boolean | `true` | **[Admin panel](#feature-switches).** Allow uploads from a URL (downloaded server side). Code default: off. |
| `websrv.enable_youtube_upload` | boolean | `true` | **[Admin panel](#feature-switches).** A YouTube URL upload creates an embedded YouTube item instead of downloading the video. |
| `websrv.web_meta_extraction` | boolean | `true` | **[Admin panel](#feature-switches).** Enable the metadata (title, location and similar) fetch/extraction API for URLs and items. Code default: off. |
| `websrv.bypass_duplicate_check` | boolean | `true` | **[Admin panel](#feature-switches).** Skip the duplicate checks (checksum and perceptual hash) on upload and store duplicates with a modified checksum. Code default: `false`. |
| `websrv.shitpost_mode` | boolean | `false` | **[Admin panel](#feature-switches).** Treat every non-album upload as a "shitpost" (uploads without the normal rating/tag requirements). Users can also flag single uploads. |
| `websrv.shitpost_require_rating` | boolean | `false` | **[Admin panel](#feature-switches).** Shitposts still need a rating (except admin API uploads). |
| `websrv.shitpost_min_tags` | integer | `0` | **[Admin panel](#feature-switches).** Minimum tags on a shitpost. |
| `websrv.enable_swf` | boolean | `false` | **[Admin panel](#feature-switches).** Show Flash (SWF) items through Ruffle and include them in the scroller. Uploads additionally need the Flash mime types in `allowedMimes`. |
| `websrv.swf_thumb` | string | `/s/img/swf.png` | **[Admin panel](#feature-switches).** Thumbnail image for SWF items. Paths starting with `/` are relative to `public/`. |
| `websrv.enable_archive` | boolean | `true` | **[Admin panel](#feature-switches).** Allow archive uploads (any `application/*` type in `mimes` other than swf and pdf). `false` rejects them. |
| `websrv.archive_thumb` | string | `/s/img/archive.webp` | **[Admin panel](#feature-switches).** Thumbnail image for archive items. |
| `websrv.require_video_sound` | boolean | `false` | **[Admin panel](#feature-switches).** Reject video uploads that have no sound: no audio track, or one that is silent throughout (peak level at or below -90 dB). Applies to web uploads (album files included), URL uploads, 4chan rehosts and bot uploads; the upload fails with "This video has no sound." YouTube embeds are not checked. |
| `websrv.enable_cleanup` | boolean | `false` | Make the admin cleanup tool (`/admin/cleanup`, purges items uploaded in a date range) available. `false` disables it entirely. Otherwise it is switched on in the admin panel, and this value is the default until that is done. |
| `websrv.cleanup_timeframe_days` | integer | `30` | **Gone.** It was never read. |
| `websrv.ban_video` | string | `""` | **Gone.** It was never read. |

### Comments

| Key | Type | Default | Description |
|---|---|---|---|
| `websrv.allowed_comment_images` | list of strings | `[i.imgur.com, tenor.com, giphy.com]` | **[Admin panel](#feature-switches).** Hosts whose images may be embedded in comments. Also allowed (with the site host) as global chat backgrounds. |
| `websrv.embed_youtube_in_comments` | boolean | `true` | **[Admin panel](#feature-switches).** Default for the per-user setting that embeds YouTube links in comments. |
| `websrv.allow_fileupload_comments` | boolean | `true` | **[Admin panel](#feature-switches).** Allow file attachments in comments. |
| `websrv.fileupload_comments_multifile` | boolean | `true` | **[Admin panel](#feature-switches).** Allow more than one attachment per comment. |
| `websrv.fileupload_comments_size` | integer (bytes) | `104857600` | **[Admin panel](#feature-switches).** Maximum size per comment attachment (multiplied by `main.adminmultiplier` for admins). Code default: 10 MiB. |
| `websrv.fileupload_comments_max` | integer | `5` | **[Admin panel](#feature-switches).** Maximum attachments per comment. Only enforced in the browser. |
| `websrv.fileupload_comments_mode` | string | `attachment` | **Gone.** No code used it. |
| `websrv.fileupload_comments_mimes` | list of strings | `[image, video, audio]` | **[Admin panel](#feature-switches).** Allowed attachment categories, same format as `allowedMimes`. |
| `websrv.allow_comment_deletion` | — | — | **Removed.** Whether members may delete their own comments is the **Delete own comments** permission (admin panel → Permissions). When a server first starts with this change, a switch that was off (the default) takes that permission away from every role, group and account once, so nothing changes; a switch that was on leaves the permission as it was. |
| `websrv.enable_comment_polls` | boolean | `false` | **[Admin panel](#feature-switches).** Enable polls in comments. |
| `websrv.comment_polls_unvote` | boolean | `true` | **[Admin panel](#feature-switches).** Let voters take their poll vote back. When `false`, a vote can still be moved to another option but not withdrawn. |
| `websrv.default_comment_display_mode` | integer | `1` | **[Admin panel](#feature-switches).** Default comment display: `0` tree, `1` linear. Code default: `0`. |
| `websrv.expose_repost_links_to_guests` | boolean | `false` | **[Admin panel](#feature-switches).** Show the repost information row to visitors who are not logged in. |

### Features

| Key | Type | Default | Description |
|---|---|---|---|
| `websrv.enable_global_chat` | boolean | `true` | **[Admin panel](#feature-switches).** Enable the site-wide chat. Code default: off. |
| `websrv.enable_danmaku` | boolean | `true` | **[Admin panel](#feature-switches).** Enable danmaku (comments scrolling over media). |
| `websrv.private_messages` | boolean | `true` | **[Admin panel](#feature-switches).** Enable direct messages (end-to-end encrypted in the browser). |
| `websrv.dm_attachments` | boolean | `true` | **[Admin panel](#feature-switches).** Allow file attachments in DMs. Requires `private_messages`. |
| `websrv.dm_unencrypted` | boolean | `false` | **[Admin panel](#feature-switches).** Allow sending DMs and attachments without end-to-end encryption (e.g. to users who have no key yet). |
| `websrv.dm_attachment_expiry_days` | integer | `90` | **[Admin panel](#feature-switches).** Days until DM attachments expire. Code default: `90`. |
| `websrv.halls_enabled` | boolean | `true` | **[Admin panel](#feature-switches).** Enable the site lists, called halls in the code (`/lists`, `/list/<slug>` collections; the old `/halls` and `/h/<slug>` redirect there). |
| `websrv.userhalls_enabled` | boolean | `true` | **[Admin panel](#feature-switches).** Enable user-created halls. |
| `websrv.enable_userhall_image_upload` | boolean | `true` | **[Admin panel](#feature-switches).** Allow cover image uploads for user halls. |
| `websrv.enable_oc` | boolean | `true` | **[Admin panel](#feature-switches).** Let item managers mark items as OC (original content). |
| `websrv.abyss_enabled` | boolean | `true` | **[Admin panel](#feature-switches).** Enable `/abyss`, the endless vertical scroller. |
| `websrv.meme_creator` | boolean | `true` | **[Admin panel](#feature-switches).** Enable the meme creator. Code default: off. |

## clients

**Set on `/admin/chatbots`.** The list of chat bots. `config.yaml`'s list is taken over once, at the first start of a version with that page; from then on it is ignored. Changes on the page apply without a restart.

Setup steps per network, upload triggers, commands, account linking and permissions are on [[Chat clients|Chat-Clients]]. The fields, as they are stored:

| Key | Type | Default | Description |
|---|---|---|---|
| `clients[].type` | string | | `irc`, `tg`, `matrix` or `discord`. |
| `clients[].enabled` | boolean | `false` | The bot is switched on. For a Discord webhook: it is used. |
| `clients[].require_link` | boolean | `true` | Only people with a linked website account can upload with this bot. |
| `clients[].trigger` | string | `""` | This bot's upload command. Empty: `main.trigger`. |
| `clients[type=tg].token` | string | `""` | Telegram bot token. Also used for importing Telegram sticker packs. |
| `clients[type=tg].pollrate` | integer (ms) | `1001` | Pause after a failed poll (at least the 5 s reconnect backoff). Updates themselves are fetched by long polling. Code default: 1000. |
| `clients[type=matrix].baseUrl` | string | `https://matrix.org` | Homeserver URL. |
| `clients[type=matrix].token` | string | `""` | Access token of the bot account. |
| `clients[type=matrix].userId` | string | `"@user:matrix.org"` | Matrix ID of the bot account. |
| `clients[type=matrix].channels` | list of strings | `[]` | Rooms to join on start. |
| `clients[type=matrix].upload_channel_id` | string | `""` | If set, Matrix uploads are only accepted in this room. |
| `clients[type=matrix].notification_channel_id` | string | `""` | Room that gets a message for new public uploads. |
| `clients[type=irc].network` | string | `example` | Network name (label). |
| `clients[type=irc].host` | string | `irc.example.net` | IRC server. |
| `clients[type=irc].port` | integer | `6697` | Port. |
| `clients[type=irc].ssl` | boolean | `true` | Connect with TLS. |
| `clients[type=irc].selfSigned` | boolean | `true` | Accept self-signed/invalid TLS certificates. |
| `clients[type=irc].sasl` | boolean | `false` | Authenticate with SASL PLAIN (username + password). Otherwise a non-empty password is sent as `PASS`. |
| `clients[type=irc].nickname` | string | `bot` | Nick. |
| `clients[type=irc].username` | string | `bot` | Username (also the SASL account). |
| `clients[type=irc].password` | string | `""` | Password. |
| `clients[type=irc].realname` | string | `bot` | Real name. |
| `clients[type=irc].channels` | list of strings | `["#example"]` | Channels to join. |
| `clients[type=discord].token` | string | `""` | Discord bot token. Empty: no bot, only the webhook. |
| `clients[type=discord].upload_channel_id` | string | `""` | If set, Discord uploads are only accepted in this channel, its threads and direct messages. |
| `clients[type=discord].notification_channel_id` | string | `""` | Channel that gets a message from the bot for new public uploads. |
| `clients[type=discord].webhook_url` | string | `""` | Webhook that gets the same message, without a bot. |

## sql

The `sql` object is passed straight to the [postgres.js](https://github.com/porsager/postgres) client. Host, port, user, password and database can be overridden by environment variables (see below).

| Key | Type | Default | Description |
|---|---|---|---|
| `sql.host` | string | `localhost` | PostgreSQL host. In Docker this is `f0ckm-db` (set via `DB_HOST`). |
| `sql.port` | integer | `5432` | Port. In development mode, 5432 becomes 5454 (the port the compose DB is published on). |
| `sql.user` | string | `f0ckm` | User. |
| `sql.password` | string | `f0ckm` | Password. Change it for any real deployment. |
| `sql.database` | string | `f0ckm` | Database name. |
| `sql.multipleStatements` | boolean | `true` | Not a postgres.js option. Appears to be ignored. |
| `sql.max` | integer | `50` | Maximum connections in the pool. |

## admins

| Key | Type | Default | Description |
|---|---|---|---|
| `admins` | list of objects | `[{}]` | **Set on `/admin/chatbots`** (Bot admins); taken over from `config.yaml` once. Chat bot privileges. Each entry is `{prefix, level}`. A chat user whose prefix matches exactly (IRC `nick!user@host@<network>`, Telegram `username!id@Telegram`, Matrix `@u:server!@u:server`, Discord `username!id@Discord`; send `!self` to the bot to see yours) gets `level`, everyone else 0. Above 10: upload others' Matrix and Discord messages; above 50: the big upload size; 100: the maintenance commands. Website admins are managed in the database, not here. See [Chat clients](Chat-Clients#permissions-and-levels). |

## mimes

| Key | Type | Default | Description |
|---|---|---|---|
| `mimes` | map mime → extension | see example | **[Admin panel](#feature-switches).** Every MIME type f0ckm knows, with the file extension used to store it. Uploads must match an entry here *and* `allowedMimes`. Any `application/*` entry other than swf/pdf is treated as an archive. The browser's file picker `accept` list is built from this map. |

## apis

| Key | Type | Default | Description |
|---|---|---|---|
| `apis` | object | `{}` | Endpoints for an external NSFW classifier (`apis.nsfw1` and `apis.nsfw2`, each `{url, headers}`). The module that uses them is imported but never called, so this has no effect at the moment. |

## remote

A remote f0ck (f0ck-rs, API v3) as a data source: f0ckm shows that site's content as your account there sees it, so you can try f0ckm with real content.

`f0ckm remote-sync` logs in and copies the remote's items, tags, ratings, uploaders and favs into the database, no media. Media files, thumbnails and cover art are streamed through from the remote whenever they are viewed (Range requests included, so videos seek), and nothing is written to disk; blurred thumbnails are made per request in `tmp/` and removed again. With `remote.store_media` the first request instead fetches the file and keeps it in `b/`, `t/` and `ca/` like an upload, and a remote item without a thumbnail gets one made here from its file. The table `remote_items` maps each mirrored item to its remote id.

- Uploaders, taggers and fav users become local accounts that can't log in (password `!`). A remote login that also exists here maps to that local account, so your own remote items and favs land on your local account if the logins match.
- Their avatars come along: shown from the remote like the media (streamed, or kept in `a/` with `store_media`). An account that has its own avatar here keeps it.
- Chat details are not kept: every mirrored item's channel and network read `redacted`, Telegram sources (`tg://…`) are dropped, and uploads whose uploader is only a numeric Telegram id belong to one `redacted` account. Each sync also redacts rows mirrored before this and deletes the accounts it had made for Telegram ids.
- The remote wins: each sync replaces a mirrored item's tags with the remote's.
- Use a test database if you don't want the remote's accounts in your real one.

| Key | Type | Default | Description |
|---|---|---|---|
| `remote.enabled` | boolean | `false` | **[Admin panel](#feature-switches).** Turns the remote source on (sync and fetching media on demand). |
| `remote.url` | string | `https://f0ck.example` | Base URL of the remote site (`http://` or `https://`). |
| `remote.token` | string | `""` | An access token, used instead of logging in, so your password is never on this server. Log in on the remote site in a browser with "keep me signed in" (the token is then valid for 20 years, otherwise 12 hours) and copy `f0ck.access_token` from the site's local storage (developer tools → Application/Storage). `F0CKM_REMOTE_TOKEN` overrides it. Anyone who has it can use the remote as you until it expires; changing your password there doesn't revoke it. |
| `remote.username` | string | `""` | Your login on the remote (when no token is set). |
| `remote.password` | string | `""` | Your password there. The `F0CKM_REMOTE_PASSWORD` environment variable overrides it. |
| `remote.mode` | integer | `3` | **[Admin panel](#feature-switches).** What the remote shows: `0` sfw, `1` nsfw, `2` untagged, `3` all. |
| `remote.types` | list | `[]` | **[Admin panel](#feature-switches).** Only sync these kinds: any of `video`, `image`, `audio` (e.g. `[video]`). Each kind is synced on its own, from the remote's feed for that kind. Empty: everything. Items of a kind you drop later stay until `f0ckm remote-sync --prune`. |
| `remote.redact_src` | boolean / `admins` | `false` | **[Admin panel](#feature-switches).** `true`: don't keep the mirrored items' source URLs; each sync also blanks the ones mirrored before (for good). `admins`: keep them, but show them to admins only (item page in every frontend, scroller, and the `src:` / `has:src` search, so nobody else can find items by source). Takes effect right away, no sync needed. |
| `remote.keep_ids` | boolean | `true` | **[Admin panel](#feature-switches).** Insert items under the remote's ids where they are free here, so `/123` is the same item on both sites. Otherwise (or when taken) the next local id is used. |
| `remote.interval` | integer | `0` | **[Admin panel](#feature-switches).** Minutes between syncs while the server runs. New items are announced live like uploads. `0`: only `f0ckm remote-sync`. |
| `remote.watch` | integer | `0` | **[Admin panel](#feature-switches).** Seconds between checks for new posts on the remote while the server runs (at least `10`). Each check asks the remote only for items newer than the newest one mirrored (one small request when there's nothing new) and mirrors them right away, announced live like uploads. It doesn't refresh tags of older items; use `remote.interval` or `remote-sync` for that. The two never run at the same time. `0`: off. |
| `remote.store_media` | boolean | `false` | **[Admin panel](#feature-switches).** Keep viewed media in `b/`, `t/`, `ca/` (faster after the first view, but fills the disk). Off: stream everything from the remote every time. |
| `remote.max_media_mb` | integer | `1024` | **[Admin panel](#feature-switches).** With `store_media`: larger media files aren't kept. |

Commands:

| Command | Description |
|---|---|
| `f0ckm remote-sync` | Mirror new items, and refresh the newest 300 (tags added since). Resumes where an interrupted run stopped. |
| `f0ckm remote-sync --limit 50` | Stop after 50 new items, for a quick look. |
| `f0ckm remote-sync --thumbs` | With `store_media`: fetch the thumbnails of new items right away instead of on first view. |
| `f0ckm remote-sync --full` | Walk the whole remote and refresh every mirrored item. |
| `f0ckm remote-sync --watch [--every <seconds>]` | Sync, then keep watching the remote for new posts and mirror them as they come, every `--every` seconds (else `remote.watch`, else 30; at least 10). New items show up live on the running site. Ctrl-C stops. |
| `f0ckm remote-sync --prune [--yes]` | Delete the mirrored items whose kind isn't in `remote.types` (and their files), and the accounts made for remote users that have nothing left. |
| `f0ckm remote-sync --purge [--yes]` | Start over: delete every item mirrored from `remote.url`, its files, and the accounts made for remote users (listed first; an account that has anything outside the mirrored items is kept). The next `remote-sync` starts from scratch. |

## smtp

| Key | Type | Default | Description |
|---|---|---|---|
| `smtp.enabled` | boolean | `false` | Enables sending password reset mails. Activation mails are sent whenever `smtp.host` is set, regardless of this flag. Without SMTP, links are only logged to the console. |
| `smtp.host` | string | `smtp.example.com` | SMTP server. |
| `smtp.port` | integer | `465` | Port. |
| `smtp.secure` | boolean | `true` | Connect with implicit TLS. `false` uses a plain TCP connection. |
| `smtp.user` | string | `smtp_user` | Login user (placeholder). |
| `smtp.password` | string | `smtp_password` | Login password (placeholder). |
| `smtp.from` | string | `admin@example.com` | Sender address. |
| `smtp.mail_reset_password` | boolean | `false` | **[Admin panel](#feature-switches).** Show "forgot password" in the UI. Requires `smtp.enabled`. |

## cap

Cap, the self-hosted proof-of-work captcha (the browser solves small SHA-256 puzzles; no outside service). Without JavaScript an image captcha stands in. All of these are set in the admin panel (Site settings → Captcha); config.yaml's values were taken over once.

| Key | Type | Default | Description |
|---|---|---|---|
| `cap.enabled` | boolean | `true` | **[Admin panel](#feature-switches).** Captcha on registration, after failed logins, on reports, and as set below. |
| `cap.skip_onion` | boolean | `false` | **[Admin panel](#feature-switches).** No captcha for .onion visitors (Tor Browser on "Safest" runs no JavaScript). |
| `cap.uploads` | string | `anon` | **[Admin panel](#feature-switches).** Before uploading: `off`, `anon` (anonymous accounts) or `all`. Admins, moderators and API-key uploads are never asked. |
| `cap.comments` | string | `anon` | **[Admin panel](#feature-switches).** Before commenting: `off`, `anon` or `all`. |
| `cap.pass_minutes` | integer | `10` | **[Admin panel](#feature-switches).** Minutes one solved captcha covers uploads or comments. `0`: every upload (per file) and every comment. |
| `cap.pass_minutes_anon` | integer | `0` | **[Admin panel](#feature-switches).** The same for anonymous accounts. |
| `cap.challenge_count` | integer | `50` | **[Admin panel](#feature-switches).** Puzzles per captcha. |
| `cap.difficulty` | integer | `4` | **[Admin panel](#feature-switches).** Hex digits per puzzle (each one more is 16 times the work). |
| `cap.hard_challenge_count` | integer | `0` | **[Admin panel](#feature-switches).** For an IP with repeated failed logins or registrations. `0`: four times `challenge_count`. |
| `cap.hard_difficulty` | integer | `0` | **[Admin panel](#feature-switches).** The same; `0`: `difficulty`. |
| `recaptcha.enabled` | boolean | | **Gone.** reCAPTCHA was replaced by Cap; this value was taken over into `cap.enabled` once. `recaptcha.site_key` and `recaptcha.secret_key` aren't read. |

## Other keys not in the example config

Keys under `main` and `clients` that are missing from the example are listed in those sections above. The rest are listed here.

| Key | Type | Default | Description |
|---|---|---|---|
| `websrv.passkey_rp_id` | string | `main.url.domain` | WebAuthn relying-party ID for passkeys. |
| `websrv.passkey_extra_origins` | list of strings | none | Additional origins accepted for passkey ceremonies (besides `https://<rpId>` and localhost). |
| `websrv.albums_enabled` | boolean | `true` | **[Admin panel](#feature-switches).** Album uploads (several files as one post). `false` removes the Album tab and the album/separate-posts choice from the upload form, lets the file picker take several files only in shitpost mode (as separate posts), and makes the upload API reject album uploads with `403 Albums are disabled`. Existing albums stay viewable. |
| `websrv.max_album_items` | integer | `100` | Maximum files in one album upload. `websrv.max_album_images` is an alias. |
| `websrv.domain` | string | none | Used as the suffix of the item `title` field and in the Telegram channel display of item data. The HTML `<title>` uses `main.url.domain` instead. |
| `websrv.debug` | boolean | `false` | Extra logging for metadata extraction and reverse geocoding. |
| `websrv.api`, `websrv.lul` | any | none | Passed to templates, but no template uses them. |
| `audio_tuner` | object | none | Server-wide default tuning for the audio visualizer/background, merged over the built-in defaults. A user's saved tuning takes precedence. Aliases: `audio_visualizer`, `websrv.audio_tuner`. |
| `enable_swf` (top level) | boolean | none | Only passed to the settings page. `websrv.enable_swf` is the real switch. |
| `test_ban_localhost` | boolean | `false` | In development mode, apply IP bans to `127.0.0.1` as well (for testing). |
| `tagger.endpoint`, `tagger.btoa` | string | none | Only referenced in commented-out bot code. No effect. |
| Aliases | | | `websrv.enable_anonymous_access`, `anonymous_access` and `websrv.anonymous_access` work like `enable_anonymous_access`. `websrv.anonymous_permissions` is used if top-level `anonymous_permissions` is missing. `websrv.enable_item_slugs`, `websrv.enable_expiring_uploads` and `websrv.allow_user_upload_visibility` disable the feature when `false`. `websrv.default_upload_visibility` is used when the top-level key isn't a number. `websrv.onara` is used if `onara` is missing. `guest_anonymize` (top level) is used if `main.guest_anonymize` is missing. `main.anonymous_anonymize`, `anon_anonymize` and `anonymous_anonymize` work like `main.anon_anonymize`. |

## Environment variables

The app does not load `.env` itself. Docker Compose reads it. For a bare-metal install, export the variables in your shell or service unit.

### Read by the app

| Variable | Default | Description |
|---|---|---|
| `DB_HOST` / `POSTGRES_HOST` / `PGHOST` | `sql.host` | Database host (first one set wins). |
| `DB_PORT` / `POSTGRES_PORT` / `PGPORT` | `sql.port` | Database port. |
| `DB_USER` / `POSTGRES_USER` / `PGUSER` | `sql.user` | Database user. |
| `DB_PASS` / `POSTGRES_PASSWORD` / `PGPASSWORD` | `sql.password` | Database password. |
| `DB_NAME` / `POSTGRES_DB` / `PGDATABASE` | `sql.database` | Database name. |
| `STORAGE_DIR` | none (`f0ckm-data` in development) | Base directory for uploaded data (`b`, `t`, `ca`, `a`, `c`, `e`, `cu`, `memes`, `pending`, `deleted`, `tmp`, `logs`, `import`, and `emojis`/`koepfe`/`fonts` if they exist there). If unset, the directories under the repository's `public/` are used. |
| `IP_HASH_SECRET` | none | Secret for IP hashing. Overrides `main.ip_hash_secret`/`main.invite_secret`. Generate one with `openssl rand -hex 32`. |
| `NODE_ENV` | none | `production` forces `main.development` off and suppresses all `console.log` output except `[BOOT]` lines. |
| `CONTAINER` | none | `true` forces `main.development` off. |
| `TZ` | `main.timezone` | Process time zone. If set, `main.timezone` is ignored. |
| `GIT_HASH` | `unknown` | Version string shown in the UI. If `unknown`, the app tries `git rev-parse`. |
| `F0CKM_REMOTE_TOKEN` | `remote.token` | Access token for the [remote](#remote) source. |
| `F0CKM_REMOTE_PASSWORD` | `remote.password` | Password for the [remote](#remote) source. |
| `DM_ATTACHMENT_DIR` | `<storage>/e` | Directory for DM attachments. |
| `PATH` | system | Searched for `curl_<browser><version>` impersonation binaries (see `main.curl_impersonate`). |

### Docker Compose / `.env`

| Variable | Default | Description |
|---|---|---|
| `POSTGRES_USER`, `POSTGRES_DB`, `POSTGRES_PASSWORD` | `f0ckm` | Passed to the app as `DB_USER`/`DB_NAME`/`DB_PASS`. The shipped `f0ckm-db` service sets its own `POSTGRES_*` to `f0ckm` directly, so if you change these, change the DB service as well. |
| `IP_HASH_SECRET` | empty | Passed through to the app (see above). |
| `COMPOSE_PROFILES` | unset | Optional services: `f0ckm-nginx` (nginx-proxy + Let's Encrypt companion). Tor (SOCKS proxy on `tor:9050` and hidden service, data in `f0ckm-data/tor`) always runs. |
| `VIRTUAL_HOST` | `localhost` | Host name nginx-proxy routes to the app (`VIRTUAL_PORT` is fixed to 1337). |
| `LETSENCRYPT_HOST` | empty | Host name to request a certificate for (acme-companion). |
| `LETSENCRYPT_EMAIL` | empty | Contact email for Let's Encrypt. |
| `COMPOSE_FILE` | `docker-compose.yml` | `docker-compose.yml:docker-compose.anubis.yml` puts the [Anubis](https://anubis.techaro.lol) bot protection in front of the app (`ANUBIS=1 ./install.sh` sets it). Browsers solve a proof of work once per IP; needs JavaScript, the .onion bypasses it. nginx-proxy then routes the domain to the `f0ckm-anubis` container; an own proxy forwards to `127.0.0.1:8923` with `X-Real-IP` set. Rules: `config/anubis/botPolicy.yaml`. |
| `ANUBIS_KEY` | empty | 64 hex characters (`openssl rand -hex 32`) signing Anubis' pass cookies. Empty: a new key on every start, so everyone is checked again after a restart. |
| `ANUBIS_DOMAINS` | `localhost` | Comma-separated domains Anubis may send visitors back to after the check. Every domain the site is reached under must be listed, or visitors get "redirect domain not allowed". `install.sh` writes the site's domain here when it turns Anubis on; with an own proxy and no domain known to the installer, set it yourself. |
| `ANUBIS_TAG` | `v1.28.2` | Anubis image tag. |
| `ANUBIS_COOKIE_TIME` | `168h` | How long a passed check lasts. |
| `UID`, `GID` | `1000` | User/group the app container runs as. Should own `f0ckm-data/`. |
| `f0ckm_IMAGE` | `f0ckm` | Image name of the app container. |
| `f0ckm_TAG` | `latest` | Image tag. Also passed to the app as `GIT_HASH`. |
| `GIT_HASH` | `unknown` | Build argument baked into the image as `GIT_HASH`. At runtime compose overrides it with `f0ckm_TAG`. |

In Docker, `config.yaml` is mounted read-only into the container at `/opt/f0ckm/config.yaml`. Edit it on the host. Restart the container for settings that are only read at startup. The admin config API can't save inside Docker because of the read-only mount.

## Site settings (admin panel)

These values are stored in the `site_settings` database table, loaded at startup, and changed in the admin/moderator panel. `npm run seed` writes the seed values.

| Key | Seed value | Default if missing | Description |
|---|---|---|---|
| `motd` | `Hello World!` | none | Message of the day. Edited in the mod panel and pushed live to clients. |
| `manual_approval` | `true` | `true` | New uploads go to the pending queue for moderator approval. |
| `min_tags` | `3` | `3` | Minimum tags required on a normal upload (web and bot). |
| `trusted_uploads` | `3` | `0` | Users with fewer than this many uploads always go through manual approval, even when `manual_approval` is off. Admins and moderators are exempt. `0` disables this. |
| `registration_open` | `false` | `false` | Admin toggle for open registration. Only used when `websrv.open_registration_web_toggle` is not `false`. |
| `registration_applications` | none | `websrv.registration_applications` | Admin toggle: visitors can apply for an account while registration is closed. |
| `applications_require_email` | none | `websrv.registration_applications_require_email` | Admin toggle: applications need an email address. The decision is mailed to it when SMTP is set up. |
| `about_text`, `rules_text`, `terms_text` | empty | empty | Content of `/about`, `/rules` and `/terms`. |
| `brand_image_url` | none | `websrv.custom_brand_image` | Navbar logo. Overrides the config value. |
| `nsfp` | none | config `nsfp` | JSON array of "not safe for public" tag IDs. Overrides the config value. |
| `enable_cleanup` | none | `websrv.enable_cleanup` | Cleanup tool on/off (only if the config doesn't set `enable_cleanup: false`). |
| `cleanup_start_date`, `cleanup_end_date` | none | empty | Date range for the cleanup tool. |
| `cleanup_include_engaged` | none | `false` | Whether cleanup also purges items with engagement. |
| `disk_size` | none | none | Internal cache of total storage size for the ranking page. Not a setting. |
