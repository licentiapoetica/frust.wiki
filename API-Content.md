# API: Items, tags and uploads

This page documents the content side of the f0ckm HTTP API: uploading files and URLs, reading and editing items, the JSON feeds used by the grid, scroller and recommendation views, random selection, tags and ratings, favorites, metadata helpers, memes and emojis, reports, the 4chan viewer, and the older `/ajax/*` endpoints that return rendered HTML. Everything here comes from reading the route handlers in `src/inc/routes/`, `src/inc/routes/apiv2/` and the bypass handlers in `src/*_handler.mjs`.

See [[API]] for authentication, CSRF and error format. API keys are created under Settings (see [[Account and settings|API-Account-and-Settings]]).

## Contents

- [Conventions used on this page](#conventions-used-on-this-page)
- [Uploading](#uploading)
- [Items](#items)
- [Feeds & browsing](#feeds--browsing)
- [Search & random](#search--random)
- [Tags](#tags)
- [Favorites](#favorites)
- [Metadata](#metadata)
- [Memes & emojis](#memes--emojis)
- [Reports](#reports)
- [4chan viewer](#4chan-viewer)
- [Misc](#misc)
- [Legacy /ajax endpoints](#legacy-ajax-endpoints)

## Conventions used on this page

**Auth labels.** Public (no session needed), Logged in (`lib.loggedin`: any session, including anonymous passkey users), Registered (`lib.registeredUser`: not anonymous), Moderator (`lib.modAuth`: moderator or admin), Admin, Chan (`lib.chanAuth`: a registered session in the `4chan` group), API key (`X-API-Key` header). Some handlers add their own checks (owner-or-moderator, anonymous permission flags); these are listed per endpoint.

**CSRF.** Any non-GET request that carries a session cookie must send `X-CSRF-Token`. Only deviations are noted.

**Item ids.** `:id` written as `[a-zA-Z0-9_-]{11}|\d+` accepts either the 11-character item slug or the numeric id. Many write endpoints accept only the numeric id; this is noted per endpoint.

**Request bodies.** Router endpoints get their body from flummpress `readBody`, which parses JSON only when `Content-Type` is exactly `application/json` (no `; charset=...`). Every other body is parsed as `application/x-www-form-urlencoded`, which cannot carry arrays. Endpoints that take arrays (`item_ids`, `ids`) need a JSON body. Bypass endpoints (`/api/v2/upload`, `/api/v2/meta/extract-file`, `/api/v2/meta/strip-gps`, `/api/v2/items/:id/thumbnail`) read the raw stream themselves.

**Rating modes.** Several read endpoints take `mode`: `0` SFW (SFW plus untagged), `1` NSFW, `2` untagged, `3` all, `4` NSFL (empty unless `cfg.enable_nsfl`). Guests are always forced to mode `0` and the `sfw` rating regardless of what they send. Anonymous passkey sessions are restricted to the modes allowed in the anonymous permission settings. For logged-in users the default comes from the session (or the `mode` cookie), and the `ratings` cookie (`sfw|nsfw|nsfl|untagged`, `|` or `,` separated) narrows it further.

**Viewer-dependent results.** Unless stated otherwise, read endpoints apply the viewer's filters: private (`visibility = 2`) and unlisted (`1`) items are hidden except from their owner and moderators/admins; guests and anonymous sessions do not see items carrying tags listed in `cfg.nsfp` (NSFW is let through for guests when `cfg.websrv.public_nsfw` is set); registered users' excluded tags are removed. When the viewer is in "anonymize" mode, usernames in responses are replaced with `anonymous`.

**Private society.** With `cfg.websrv.private_society` on, requests without a session cookie to anything except `/api/v2/upload`, `/api/v2/auth*` and static assets are answered with the gate page (or `502 {"success":false,"msg":"Bad Gateway"}` when `X-Requested-With: XMLHttpRequest` is set). This also applies to `GET /api/v2/uploads/:id/status` with only an API key.

## Uploading

### `POST /api/v2/upload`

The main upload endpoint (`src/upload_handler.mjs`). It accepts one file, several files (album), a single URL, or URL album items. The handler runs before the router, so it does its own session lookup and CSRF check.

- **Auth**: one of
  - Session cookie + `X-CSRF-Token` header. The token must be in the header; `csrf_token` in the body is not read here. Anonymous passkey sessions may upload only if the anonymous `upload` permission is enabled (otherwise `403`).
  - API key: `X-API-Key: <key>` with no session cookie, when `cfg.websrv.enable_user_api_keys !== false`. No CSRF token needed. The key is looked up by its SHA-256 in `user_api_keys`. A banned owner gets `403 {"success":false,"msg":"Account banned"}`. If a valid session cookie is also sent, the session takes precedence and CSRF is required.
  - Neither: `401 {"success":false,"msg":"Unauthorized"}`.
- **Content types**: `multipart/form-data` (normal case), `application/json`, or `application/x-www-form-urlencoded` (JSON and urlencoded are only useful for URL uploads). Anything else returns `400 Invalid content type`.
- **Params** (body fields; multipart field names):

| Field | Type | Notes |
|---|---|---|
| `file` | file | The upload. Repeat `file` (or use `files` / `files[]`) for several files. A string starting with `http(s)://` in `file` is treated as `url`. |
| `url` | string | Upload from a URL instead of a file. Wins over any file parts. `igsh` query param is stripped. Disabled when `cfg.websrv.web_url_upload === false` (`403`). |
| `rating` | `sfw` \| `nsfw` \| `nsfl` | Required (`400 Rating (sfw/nsfw/nsfl) is required`), except in shitpost mode and for admins authenticating with an API key (the item is then left unrated). `nsfl` requires `cfg.enable_nsfl`. |
| `tags` | string | Comma-separated. `sfw`/`nsfw`/`nsfl` are ignored here (use `rating`). At least `min_tags` tags are required (admin setting, default `3`; `0` disables). The minimum applies to API-key and admin uploads as well. |
| `title` | string | Optional, trimmed, max 500 characters. |
| `comment` | string | Optional first comment, posted as the uploader (word filter applied). Max `cfg.main.comment_max_length` if set. Ignored when `cfg.enable_comments === false`. |
| `visibility` | `public`\|`0`, `unlisted`\|`1`, `private`\|`2` | Optional. Also accepted as the `X-Upload-Visibility` header (header wins). Default: the user's `default_upload_visibility` preference, else `cfg.default_upload_visibility` (or `cfg.websrv.default_upload_visibility`), else `0`. Ignored (forced to the system default) when `cfg.allow_user_upload_visibility === false`; always `0` when `cfg.enable_private_uploads === false`. |
| `expiry` / `expires_at` | string | Optional auto-delete time. Also accepted as `X-Upload-Expiry` header. Values: `30m`/`30minutes`/`1800`, `1h`/`1hour`/`3600`, `24h`/`1day`/`86400`, `1w`/`7days`/`604800`, `1m`/`30days`/`2592000`, `permanent`/`never`/`0`, any other number of seconds (at least 60), or an absolute Unix timestamp (> 2000000000). `custom` takes `expiry_amount` (a positive number, decimals allowed) and `expiry_unit` (`minutes`, `hours`, `days`, `weeks`; default `minutes`), at least 1 minute, at most 10 years; a missing or invalid amount is `400 Enter a custom expiration (at least 1 minute)`. Ignored when `cfg.enable_expiring_uploads === false`. |
| `burn_after_read` | `true`\|`1`\|`on` | Burn after read: only the first person to open the item (its page or the file's direct URL) sees it. The uploader, admins and moderators don't count; bots and link previews (Discord, Telegram, ...), prefetches and `HEAD` requests can't open it. Only that viewer (recognised by a `f0ck_burn` cookie) gets the files, and the item is deleted the moment every byte of its files has been sent to them (a video's range requests add up to one viewing), or after 60 seconds without a request from them (closed tab, YouTube embed, never played). Everyone else gets a 404. The upload is made at least unlisted. Also accepted as the `X-Upload-Burn` header. Ignored when `cfg.enable_expiring_uploads === false`. The response has `"burn_after_read": true`. |
| `is_oc` | `true`\|`1` | Marks the item as original content and adds the tags `oc` and `original content`. |
| `is_album` | `true`\|`1` | Force album mode. Album mode is also chosen automatically when more than one file/URL is sent (unless `is_shitpost`). Max items: `cfg.websrv.max_album_items` (default 100). With `cfg.websrv.albums_enabled === false` an album upload (this flag, or several files/URLs without `is_shitpost`) fails with `403 Albums are disabled`. |
| `is_shitpost` | `true`\|`1` | Shitpost mode (single item only): rating optional unless `cfg.websrv.shitpost_require_rating`; tag minimum is `cfg.websrv.shitpost_min_tags` (default 0). Forced on when `cfg.websrv.shitpost_mode === true`. |
| `subf0ck_url_0` ... `subf0ck_url_100` | string | URL items (for example YouTube links) to include in an album. A URL-only album uses the first one as the main item. |
| `subf0ck_tags_<i>` / `subtags_<i>` | string | Per-album-item tags (comma, semicolon or newline separated). |
| `thumbnail` | file | Custom thumbnail, used only for Flash (`.swf`) uploads. |

- **Type checks**: the first file's part `Content-Type` must be one of the MIME types allowed by `cfg.allowedMimes` (categories such as `image`, `video`, `audio` or exact types) and mapped in `cfg.mimes`. A file sent as `application/octet-stream` is rejected (`400 Invalid file type: application/octet-stream`) unless its name ends in `.swf`, so set the part type explicitly in scripts. The server then re-detects the type with `file --mime-type` and checks it again. PDFs need the PDF setting enabled; archives need `cfg.websrv.enable_archive !== false`. MPEG-1/2 video is transcoded to MP4. Album items after the first that have an unsupported type are skipped silently. With `cfg.websrv.require_video_sound` on, a video without sound (no audio track, or a silent one), in the first file or any album file, fails the whole upload with `400 This video has no sound.` (`Album item #n: ...` for album files).
- **Size limit**: `cfg.main.maxfilesize` bytes (default 150 MB if unset; `config_example.yaml` uses 100 MB), multiplied by `cfg.main.adminmultiplier` for admins. Too large: `413 {"success":false,"msg":"File too large"}`. URL downloads use the same limit.
- **URL uploads**: YouTube links (when `cfg.websrv.enable_youtube_upload !== false`) become embed items (`mime: video/youtube`, `dest: yt:<id>`) without downloading, and get the tag `youtube`. Other URLs are downloaded synchronously with yt-dlp (max 1080p, merged to MP4), falling back to plain yt-dlp and then curl, through `cfg.main.socks` if configured. The HTTP request stays open until the download finishes (curl times out after 300 s).
- **Duplicate checks** (skipped when the admin setting "bypass duplicate check" is on): URL already uploaded, same SHA-256 checksum, or perceptual-hash match. Each returns `409` with the existing item id:
  ```json
  {"success": false, "msg": "This file already exists", "repost": 12345}
  ```
  Messages: `This URL has already been uploaded`, `This file already exists`, `This file is a visual duplicate`.
- **Manual approval**: when the admin setting `manual_approval` is on (default `true`), or the uploader has fewer non-deleted uploads than the `trusted_uploads` threshold, the item is stored inactive in the pending area (`status: "pending"`) until a moderator approves it. Admins and moderators are not subject to the trusted-uploads threshold, but the global `manual_approval` setting applies to everyone.
- **Rate limit**: only when the upload is auto-approved and the user is not an admin/moderator: `cfg.main.upload_limit` (default 69) non-deleted uploads per rolling 12 hours, then `429 Rate limit exceeded. You can only upload N files every 12 hours.`
- **Response** (`200`):
  ```json
  {
    "success": true,
    "msg": "Upload successful! Your upload is pending admin approval.",
    "itemid": 12345,
    "slug": "aB3dE5fG7hI",
    "visibility": 0,
    "manual_approval": true,
    "status": "pending",
    "redirect": null,
    "url": "https://example.com/pending#i12345",
    "status_url": "https://example.com/pending#i12345",
    "status_api": "https://example.com/api/v2/uploads/12345/status",
    "file_url": null,
    "dest": "3f2a...e1.mp4",
    "mime": "video/mp4",
    "tag_id": 1,
    "is_oc": false,
    "is_album": false,
    "album_count": 0,
    "display_name": null,
    "username": "alice"
  }
  ```
  When the upload is live, `status` is `"live"`, `redirect` is `/<slug>`, `url` is the item page and `file_url` is the direct file URL (`<cfg.main.url.full><cfg.websrv.paths.images>/<dest>`). `tag_id` is `1` (sfw), `2` (nsfw), `cfg.nsfl_tag_id` (nsfl) or `0` (unrated). Thumbnails and notifications are generated after the response, so the thumbnail may not exist yet.
- **Errors**: `400` for missing file/URL, bad rating, too few tags, bad type, comment too long, empty album item, failed download; `403` for disabled features; `409` duplicate; `413` too large; `429` rate limit; `500` other failures.
- **Example** (API key):
  ```sh
  curl -sS https://example.com/api/v2/upload \
    -H "X-API-Key: $F0CKM_API_KEY" \
    -F "file=@clip.mp4;type=video/mp4" \
    -F "rating=sfw" \
    -F "tags=cat,funny,compilation" \
    -F "title=Cat compilation" \
    -F "visibility=unlisted"
  ```
  URL upload with a session instead:
  ```sh
  curl -sS https://example.com/api/v2/upload \
    -b "session=$SESSION" -H "X-CSRF-Token: $CSRF" \
    -F "url=https://example.org/video.mp4" -F "rating=nsfw" -F "tags=a,b,c"
  ```
- **Notes**: Poll `GET /api/v2/uploads/:id/status` with the returned `itemid` to follow a pending upload. ShareX users can download a ready-made `.sxcu` from the Settings API-key endpoints.

### `GET /api/v2/uploads/:id/status`

Status of one of your own uploads; intended for API clients polling after a pending upload. `:id` is numeric.

- **Auth**: Logged in (session) or API key (`X-API-Key`, when `cfg.websrv.enable_user_api_keys !== false`; banned owners are rejected). Only the uploader, moderators and admins see the item; anyone else gets `404`.
- **Params**: none.
- **Response**:
  ```json
  {
    "success": true,
    "itemid": 12345,
    "slug": "aB3dE5fG7hI",
    "status": "live",
    "reason": null,
    "url": "https://example.com/aB3dE5fG7hI",
    "status_url": "https://example.com/pending#i12345"
  }
  ```
  `status` is `pending`, `live`, `denied` (deleted) or `removed` (purged). `reason` is the latest moderator reason from the audit log for `denied`/`removed`, else `null`. While not live, `url` points to the pending page.
- **Notes**: `401 {"success":false,"msg":"Login or X-Api-Key required"}` without credentials. Under `private_society` an API-key-only request is blocked by the gate (see conventions).

### `POST /api/v2/upload-url`

Older URL upload path used by the web UI. Non-YouTube URLs are processed in the background and tracked by a job id.

- **Auth**: Registered, or an anonymous session with the anonymous `upload` permission. Session only (no API key). CSRF required.
- **Params** (body): `url` (required), `rating` (`sfw`/`nsfw`/`nsfl`, required unless `is_shitpost`), `tags` (comma-separated, `min_tags` minimum unless `is_shitpost`), `title` (max 500), `comment`, `is_oc`, `is_shitpost`, `visibility` (or `X-Upload-Visibility`), `expiry`/`expires_at` (or `X-Upload-Expiry`) with `expiry_amount`/`expiry_unit` for `custom`, `burn_after_read` (or `X-Upload-Burn`).
- **Response**: YouTube links are embedded immediately:
  ```json
  {"success": true, "msg": "YouTube video embedded!", "itemid": 12345, "manual_approval": false}
  ```
  Other URLs return at once and continue in the background:
  ```json
  {"success": true, "pending": true, "jobId": "9f8e...", "msg": "URL processing started in background. You will receive a notification when it is finished."}
  ```
  Completion or failure is also delivered as an `upload_success` / `upload_error` notification.
- **Notes**: Only active when `cfg.websrv.web_url_upload` is truthy (stricter than `/api/v2/upload`, which only checks `=== false`). Admins/moderators are exempt from the limit of 69 uploads per 12 hours, which is hard-coded here (it does not read `cfg.main.upload_limit`). Duplicate URL returns `409` with `repost`; checksum/phash duplicates surface as a job error. A video without sound under `cfg.websrv.require_video_sound` also ends as a job error (`This video has no sound.`). Prefer `POST /api/v2/upload` for scripts.

### `GET /api/v2/upload-url/progress/:jobId`

Progress of a background URL job started by `POST /api/v2/upload-url`.

- **Auth**: same as `POST /api/v2/upload-url`. Any authorised user who knows the job id can read it.
- **Response** (`Cache-Control: no-store`):
  ```json
  {"success": true, "stage": "downloading", "percent": 42.5, "speed": "2.1MiB/s", "eta": "00:12", "done": false, "error": null}
  ```
  `stage` is `queued`, `downloading`, `analyzing`, `saving`, `done` or `error`. On `done`/`error` an `itemId` field is added (the new item, or the existing item for duplicates). Unknown or expired jobs: `404 {"success":false,"msg":"Job not found"}`.
- **Notes**: Jobs are held in memory and removed 10 minutes after completion or on restart.

## Items

### `GET /api/v2/item/:id`

Raw item row plus neighbouring ids. `:id` is a slug or numeric id.

- **Auth**: Public. Unlisted/private items are returned only to the owner and moderators/admins; guests also cannot see NSFW/NSFL or `cfg.nsfp`-tagged items.
- **Params** (query): `mode` (optional; affects only `next`/`prev`).
- **Response**:
  ```json
  {
    "success": true,
    "rows": {
      "id": 12345, "slug": "aB3dE5fG7hI", "src": "", "dest": "3f2a...e1.mp4",
      "mime": "video/mp4", "size": 1048576, "username": "alice", "stamp": 1730000000,
      "title": null, "visibility": 0, "is_oc": false, "width": 1280, "height": 720,
      "next": 12346, "prev": 12344
    }
  }
  ```
  `rows` contains all columns of the `items` table. Not found or hidden: `{"success":false,"msg":"no items found"}` with status `200`.
- **Notes**: The handler reads `req.query.mode`, but the router never sets `req.query`. For items that pass the visibility checks this probably throws and the request gets no response. Until this is fixed, use `GET /ajax/item/:id` or the feed endpoints.

### `GET /api/v2/items/get`

Compact id/mime/rating listing for timelines, 150 rows per call.

- **Auth**: Public (viewer filters apply).
- **Params** (query): `older` (id; returns ids `<= older`, newest first), `newer` (id; returns ids `>= newer`), `mode` (`0`-`4`; omitted means SFW).
- **Response**:
  ```json
  {"atEnd": false, "atStart": false, "success": true, "items": [{"id": 12345, "mime": "image/png", "tag_id": 1}]}
  ```
  Items are sorted by id descending. `atEnd` is true when the newest item on the site is included, `atStart` when the oldest is. `tag_id` is the rating tag (`0` = untagged).
- **Notes**: An item with several rating tags can appear twice.

### `GET /api/v2/item-page`

Which grid page an item is on in a given listing context.

- **Auth**: Public.
- **Params** (query): `id` (or `slug`, `item`; required), `tag`, `hall`, `userHall`, `userHallOwner`, `user`, `mime` (falls back to the `mime` cookie), `fav=true`, `strict=1`, `tagger`.
- **Response**: `{"success": true, "page": 3}`. On error or a missing id: `{"success": false, "page": 1}`.

### `PATCH /api/v2/items/:id/title`

Set or clear an item's title. `:id` is numeric.

- **Auth**: Registered; the uploader or a moderator/admin (`403 Forbidden` otherwise).
- **Params** (body, JSON or urlencoded): `title` (string; empty or missing clears it; max 500).
- **Response**: `{"success": true, "title": "New title"}`. `404` if not found or inactive.

### `POST /api/v2/item/visibility`

Change an item's visibility.

- **Auth**: Registered; uploader or moderator/admin.
- **Params** (body): `postid` or `id` (numeric id or slug), `visibility` (`0` public, `1` unlisted, `2` private, `3` unavailable). `3` is moderator/admin only.
- **Response**: `{"success": true, "itemid": 12345, "slug": "aB3dE5fG7hI", "visibility": 2}`.
- **Notes**: `403 Private uploads feature disabled` when `cfg.enable_private_uploads === false` (admins excepted). Private and unavailable items also have their files protected.

### `POST /api/v2/items/bulk-visibility`

Set visibility on up to 500 items at once.

- **Auth**: Moderator/admin (checked in the handler; other logged-in users get `403`).
- **Params** (JSON body): `item_ids` (array of numeric ids, required), `visibility` (`0`-`3`).
- **Response**: `{"success": true, "updated": 2, "item_ids": [1, 2], "visibility": 1}`. If nothing changes: `{"success": true, "updated": 0, "visibility": 1, "msg": "Nothing to change"}`.
- **Notes**: Same `cfg.enable_private_uploads` gate as above.

### `POST /api/v2/items/:id/expiry`

Set or remove an auto-delete time. `:id` is numeric.

- **Auth**: Registered; uploader or moderator/admin.
- **Params** (body): `expiry` or `expires_at`, same values as the upload `expiry` field (`custom` with `expiry_amount` and `expiry_unit`). Empty or `permanent` removes the expiry. A burn-after-read item that was already opened can't be given a later expiry.
- **Response**:
  ```json
  {"success": true, "itemid": 12345, "expires_at": 1730086400, "expires_in": "1 day", "purged": false}
  ```
  If the time is already in the past, the item is purged right away and `purged` is `true`.
- **Notes**: `403` when `cfg.enable_expiring_uploads === false` or `cfg.websrv.enable_expiring_uploads === false`.

### `POST /api/v2/item/:id/rating`

Set or cycle an item's rating. `:id` is numeric.

- **Auth**: Registered, or an anonymous session with the `rate_item` permission. The caller must be the uploader (permission `rate`), have the `rate_any` permission ("Rate any upload"), or have `mod_edit_items`. Everyone else can propose a rating instead (`proposed_rating` on [`POST /api/v2/report`](#post-apiv2report)).
- **Params** (body or query): `rating` (`sfw`/`nsfw`/`nsfl`; omitted cycles sfw -> nsfw -> nsfl (if enabled) -> sfw), `subf0ck_id` (optional album-item id, index or slug; rates only that album item).
- **Response**:
  ```json
  {"success": true, "itemid": 12345, "subf0ck_id": null, "rating": "nsfw", "tags": [{"id": 2, "tag": "nsfw", "normalized": "nsfw"}]}
  ```
- **Notes**: Rating an album also re-rates all of its album items.

### `POST /api/v2/toggle-oc`

Toggle the "original content" flag; adds or removes the tags `oc` and `original content`.

- **Auth**: Registered; uploader or moderator/admin.
- **Params** (body): `postid` (numeric).
- **Response**: `{"success": true, "is_oc": true, "tags": [ ... ]}`.

### `POST /api/v2/items/:id/rethumb`

Regenerate the thumbnail (and the blurred thumbnail and audio cover art) from the stored file. `:id` is numeric.

- **Auth**: Registered; uploader or moderator/admin.
- **Params**: none.
- **Response**: `{"success": true, "itemid": 12345, "has_coverart": false}`. `500 Thumbnail regeneration failed` on error.

### `POST /api/v2/items/:id/thumbnail`

Upload a custom thumbnail. Bypass handler (`src/rethumb_handler.mjs`). Only Flash items support this.

- **Auth**: Session cookie (registered or anonymous); uploader or moderator/admin (`403 Insufficient permissions`). `X-CSRF-Token` header required. No API key.
- **Params**: `multipart/form-data` with field `file`: GIF, JPEG, PNG or WebP, max 5 MB (checked by both the declared type and detection).
- **Response**: `{"success": true, "msg": "Thumbnail updated successfully"}`. Non-Flash items: `400 Only Flash uploads support custom thumbnails at this time`.
- **Notes**: The image is center-cropped to 512x512 WebP. Works for pending items too. `:id` should be numeric (the path accepts anything, but the lookup is by numeric id).

## Feeds & browsing

### `GET /api/v2/tag-feed`

Paginated items for a tag (or several), used by the tag feed view.

- **Auth**: Public (viewer filters apply).
- **Params** (query): `tag` (required; comma-separated tags must all match), `limit` (default 20, max 50), `offset` (default 0), `order` (`desc` default, or `asc`), `focus_id` (item id; the page is moved so it contains this item), `mode`, `mime` (falls back to cookie), `strict` (`1`/`true`, exact tag match; also on when the user has strict mode enabled or several tags are given). Without strict mode a tag matches by substring of its normalized form.
- **Response**:
  ```json
  {
    "success": true, "tag": "cat", "order": "desc", "total": 240, "offset": 0, "limit": 20, "hasMore": true,
    "items": [{
      "id": 12345, "title": null, "slug": "aB3dE5fG7hI", "mime": "image/jpeg", "dest": "3f2a...e1.jpg",
      "thumb": "/t/12345.webp", "username": "alice", "display_name": "alice", "username_color": null,
      "avatar": null, "avatar_file": null, "stamp": 1730000000, "tags": ["cat", "funny"],
      "rating_tag_id": 1, "rating_class": "sfw",
      "width": 1024, "height": 768, "has_coverart": false, "target_subf0ck_slug": null
    }]
  }
  ```
  For albums whose album items match the tag, `dest`/`mime`/`thumb` point to the first matching album item (`matching_sub_*` fields).
- **Errors**: `400 {"success":false,"error":"Tag is required"}`.

### `GET /api/v2/favs-feed`

A user's favorites as a paginated feed.

- **Auth**: Public (respects private-favorites settings of the target user).
- **Params** (query): `user` (required), `limit` (default 20, max 50), `offset`, `order` (`desc`/`asc`), `focus_id`, `mode`.
- **Response**:
  ```json
  {"success": true, "user": "alice", "order": "desc", "total": 87, "offset": 0, "limit": 20, "hasMore": true, "items": [ ... ]}
  ```
  Items are grid rows (`id`, `title`, `slug`, `stamp`, `visibility`, `mime`, `dest`, `username`, `tag`, `tag_id`, `rating_class`, `rating_label`, `is_album`, `album_count`, `display_name`, ...). Hidden or missing: `{"success": false, "error": "not found", "items": [], "total": 0}`.
- **Notes**: `order=asc` only reverses the current page; it does not page from the oldest item.

### `GET /api/v2/scroller/feed`

Item batches for the vertical scroller ("abyss") view.

- **Auth**: Public. Returns `404` when `cfg.websrv.abyss_enabled === false`; `502` for guests under `private_society`.
- **Params** (query): `limit` (default 12, max 30), `orderby` (`random` default, `newest`, `oldest`), `after` (id cursor for `newest`/`oldest`), `exclude` (comma-separated ids already seen, for `random`; max 500), `mime` (comma list of `image`, `video`, `audio`), `tag` (comma list; an item matches if any tag matches by substring), `mode`, `anchor` (item id to return first; the remaining items are random).
- **Response** (`Cache-Control: no-store`):
  ```json
  {
    "success": true,
    "nextCursor": 12300,
    "items": [{
      "id": 12345, "mime": "video/mp4", "dest": "/b/3f2a...e1.mp4", "thumbnail": "/t/12345.webp",
      "username": "alice", "display_name": "alice", "avatar": "/a/default.png", "username_color": null,
      "stamp": 1730000000, "timeago": "2 days ago", "tags": "cat, funny", "is_oc": false,
      "is_faved": false, "fav_count": 3, "comment_count": 1, "is_swf": false, "is_archive": false,
      "is_video": true, "is_youtube": false, "is_audio": false, "is_image": false,
      "rating_label": "SFW", "rating_class": "sfw", "src_host": "example.org"
    }]
  }
  ```
  `nextCursor` is the id of the last item. PDFs and archives are never included; Flash only if `cfg.websrv.enable_swf`. For YouTube items `dest` is `yt:<videoId>`.

### `GET /api/v2/scroller/meta`

Live counters for up to 50 items (refresh for the scroller).

- **Auth**: Public. Same `abyss_enabled` / `private_society` gates as the scroller feed.
- **Params** (query): `ids` (comma-separated numeric ids, max 50).
- **Response** (object keyed by id, `Cache-Control: no-store`):
  ```json
  {"12345": {"tags": "cat, funny", "fav_count": 3, "comment_count": 1, "is_faved": false}}
  ```
- **Notes**: No visibility filtering; it returns counters for any id.

### `GET /api/v2/scroller/tags`

Tag autocomplete for the scroller.

- **Auth**: Public. Same gates as the scroller feed.
- **Params** (query): `q` (required; substring of the normalized tag).
- **Response**: an array of up to 10 tags, by use count: `[{"tag": "cat", "normalized": "cat", "uses": 120}]`. Rating tags are excluded.

### `GET /api/v2/recommendations` (also `/recommendations/videos`, `/recommendations/all`)

Personalized recommendations (based on the user's affinity data when logged in).

- **Auth**: Public; personalization needs a session.
- **Params** (query): `limit` (default 20, max 50), `mode` (`0`-`3`), `mime` (default `video` on `/videos`, otherwise the cookie), `exclude_ids` (comma-separated, max 150), `session_tags`, `session_creators` (comma lists from the client session), `continuation` (`1`/`true`), `prefer_personalized` (`true`/`false`).
- **Response**:
  ```json
  {"success": true, "items": [{
    "id": 12345, "title": null, "slug": "aB3dE5fG7hI", "dest": "3f2a...e1.mp4", "mime": "video/mp4",
    "stamp": 1730000000, "username": "alice", "display_name": null, "username_color": null,
    "has_coverart": false, "rating_class": "sfw",
    "personalized": true, "tags": ["cat"], "score": 4.2, "rank_score": 4.2
  }]}
  ```
- **Errors**: `500 {"success": false, "error": "Failed to load recommendations"}`.

### `POST /api/v2/track/interaction`

Report a viewing signal that feeds recommendations.

- **Auth**: Public; signals are stored only for logged-in users. CSRF applies when a session is present.
- **Params** (body): `item_id` (or `itemId`, numeric, required), `duration` (seconds), `percent` (0-100), `type` (`dwell` default, `skip`, `click_suggestion`, `finish`).
- **Response**: `{"success": true, "delta": 1.5}` (the affinity change that was applied).
- **Notes**: Always send a non-empty body. With an empty body the handler tries to re-read the already consumed request stream, and the request may hang.

### `POST /api/v2/track/search`

Report a tag search as an interest signal.

- **Auth**: Public; stored only for logged-in users.
- **Params** (body or query): `tag` or `q` (required).
- **Response**: `{"success": true}`.

## Search & random

### `GET /api/v2/random` (also `/random/image`, `/random/video`, `/random/audio`, `/random/user/:name`)

Pick one random item matching the filters.

- **Auth**: Public (viewer filters apply).
- **Params** (query): `user` (or path `/user/:name`), `mime` (or path segment; the `mime` cookie also applies; an explicit empty `mime=` disables the filter), `tag`, `hall`, `userHall`, `userHallOwner`, `fav=true`, `strict=1`, `mode`.
- **Response**:
  ```json
  {"success": true, "items": {
    "id": 12345, "slug": "aB3dE5fG7hI", "mime": "image/png", "dest": "/b/3f2a...e1.png",
    "url": "https://example.com/b/3f2a...e1.png", "direct_url": "https://example.com/b/3f2a...e1.png",
    "page": 1, "size": 52311, "stamp": 1730000000, "title": null
  }}
  ```
  `items` is a single object (all item columns except `username` and `src`). `slug` is `null` unless item slugs are enabled. YouTube items have `dest`/`url` = `yt:<videoId>`. Nothing found: `{"success": false, "items": []}`.

### `GET /api/v2/random-pool`

All candidate items for a filter set, so the client can choose at random locally.

- **Auth**: Public.
- **Params** (query): same as `/api/v2/random` (`user`, `mime`, `tag`, `hall`, `userHall`, `userHallOwner`, `fav`, `strict`, `mode`).
- **Response**:
  ```json
  {"items": ["aB3dE5fG7hI", "12346"], "id_map": {"aB3dE5fG7hI": 12345}, "total": 2, "sampled": false, "nsfp_version": "2,3,4"}
  ```
  `items` holds slugs (or numeric ids as strings when there is no slug), capped at 10000 (`sampled: true` when the cap was reached). `nsfp_version` changes when `cfg.nsfp` changes; clients use it to discard cached pools.

### `GET /api/v2/items/suggest`

Title autocomplete.

- **Auth**: Public.
- **Params** (query): `q` (required; case-insensitive substring of the title).
- **Response**: `{"success": true, "suggestions": [{"id": 12345, "title": "Cat compilation"}]}` (max 8, newest first).
- **Notes**: Matches all active items, including unlisted and private ones.

### `GET /api/v2/tags/suggest`

Tag autocomplete.

- **Auth**: Public.
- **Params** (query): `q` (required).
- **Response**: `{"success": true, "suggestions": [{"tag": "cat", "tagged": "120", "score": 0.95}]}`. Up to 15 used tags whose normalized form contains `q`, sorted by a fuzzy match score (`src/inc/routeinc/search.mjs`). `tagged` is the use count (a string from Postgres). Empty `q` returns `{"success": false, "suggestions": {}, "error": "too short lol"}`; a missing `q` returns `"error": "Tag suggestion error"`.

## Tags

### `GET /api/tags`

Top tags by item count, 50 per page (the tag cloud).

- **Auth**: Public. Counts only public, active items allowed by the viewer's mode and filters.
- **Params** (query): `page` (default 1), `strict=1` (exact counts; otherwise each count also includes tags that contain this tag's name), `ajax` (any value, or `X-Requested-With: XMLHttpRequest`: return rendered HTML instead of `tags`).
- **Response**:
  ```json
  {"success": true, "tags": [{"id": 17, "tag": "cat", "normalized": "cat", "total_items": 120, "safe_tag": "cat", "encoded_tag": "cat"}], "currentPage": 1, "hasMore": true}
  ```
  In HTML mode, `tags` is replaced by `html`.

### `GET /api/v2/tags/:postid`

Tags of an item. `:postid` is numeric.

- **Auth**: Logged in.
- **Params** (query): `subf0ck_id` or `subf0ck` (album item id, index or slug; returns that album item's tags, inheriting the parent rating if it has none).
- **Response**:
  ```json
  {"success": true, "tags": [{"id": 1, "tag": "sfw", "normalized": "sfw", "user": "alice", "display_name": null}, {"id": 17, "tag": "cat", "normalized": "cat", "user": "bob", "display_name": "Bob"}]}
  ```
  Rating tags come first. `user`/`display_name` (who added the tag) are included only for registered, non-anonymized sessions.
- **Notes**: No visibility check on the item.

### `POST /api/v2/tags/:postid`

Add a tag to an item (the tag is created if new). `:postid` is numeric.

- **Auth**: Logged in; anonymous sessions need the `tag` permission. Any user may tag any item.
- **Params** (body): `tagname` (required, max 85 characters; `sfw`/`nsfw`/`nsfl` are rejected), `subf0ck_id`/`subf0ck` (optional album item; the tag is added to both the album item and the parent).
- **Response**:
  ```json
  {"success": true, "postid": 12345, "subf0ck_id": null, "tag": "cat", "tags": [ ... ]}
  ```
  Failures return `200` with `success: false` (`missing postid or tag`, `tag is too long!`, reserved name, `Tag already exists` plus the current `tags`).

### `DELETE /api/v2/tags/:postid/:tagname`

Remove a tag from an item. `:tagname` is URL-encoded; it is matched against the tag name or its normalized form.

- **Auth**: Moderator.
- **Params** (body or query): `subf0ck_id`/`subf0ck` (album item), `reason` (stored in the audit log).
- **Response**: `{"success": true, "tagid": 17, "subf0ck_id": null, "tags": [ ... ]}`. Not assigned: `{"success": false, "msg": "tag is not assigned", "tags": [ ... ]}`.

### `PUT /api/v2/tags/:postid/cycle-rating`

Set or cycle the rating via the tag API.

- **Auth**: Logged in (anonymous sessions need `rate_item`); uploader (`rate`), `rate_any` or `mod_edit_items`.
- **Params** (body or query): `rating` (`sfw`/`nsfw`/`nsfl`; omitted cycles sfw -> nsfw -> nsfl -> sfw), `subf0ck_id`.
- **Response**: `{"success": true, "rating_tag_id": 2, "rating_label": "NSFW", "rating_class": "nsfw"}`.
- **Notes**: Unlike `POST /api/v2/item/:id/rating`, cycling here includes NSFL even when `cfg.enable_nsfl` is off.

### `PUT /api/v2/tags/:postid/toggle`

Toggle between SFW and NSFW (adds SFW if the item has neither).

- **Auth**: Moderator.
- **Response**: `{"success": true, "tags": [ ... ]}`.

### `PUT /api/v2/tags/rename/:tagname`

Rename a tag globally.

- **Auth**: Moderator.
- **Params**: path `:tagname` (exact current name, URL-encoded); body `newtag` (required). Renaming to or from `sfw`/`nsfw` returns `405 {"msg":"f0ck you"}`.
- **Response**: the updated tag row, e.g. `{"id": 17, "tag": "Cat", "normalized": "cat"}`, with status `201` (or `200` if the name is unchanged). `404 no tag found`.

### `POST /api/v2/tags/bulk`

Bulk tag operations on up to 500 items.

- **Auth**: Moderator/admin (checked in the handler; `403` for others).
- **Params** (JSON body): `item_ids` (array, required), `action`:
  - `add` (default): `tags` (array or comma/newline separated string; max 85 characters each; rating names are ignored).
  - `remove`: `tags` (matched by lower-cased name against `normalized`).
  - `set_rating`: `rating` (`sfw`/`nsfw`/`nsfl`).
- **Response**: `{"success": true, "count": 3, "tags": ["cat"], "msg": "Successfully added 1 tag(s) to 3 item(s)"}` (`set_rating` returns `rating` instead of `tags`). Unknown action: `400`.

## Favorites

### `POST /api/v2/togglefav`

Add or remove a favorite.

- **Auth**: Logged in; anonymous sessions need the `favorite` permission.
- **Params** (body or query): `postid` (numeric id or slug, required), `action` (`add`/`favorite` or `delete`/`remove`/`unfavorite`) or `favorited` (`true`/`false`); without either, the current state is toggled. `chan_url` (or `url`): fallback lookup by source URL for rehosted 4chan media.
- **Response**:
  ```json
  {"success": true, "itemid": 12345, "favorited": true, "favs": [{"user_id": 7, "user": "alice", "login": "alice", "avatar": null, "avatar_file": null, "display_name": null, "username_color": null, "hide_fav_badge": false}]}
  ```
  `favs` lists everyone who favorited the item; anonymous accounts appear as `anonymous`. `404 Item not found`.

### `POST /api/v2/favorites/import`

Import favorites in bulk (for example from local storage after signing up).

- **Auth**: Logged in; anonymous sessions need the `favorite` permission.
- **Params** (body): `ids` (JSON array or comma-separated string of numeric ids; first 500 used).
- **Response**: `{"success": true, "imported": 12}` (number of new favorites; unknown or inactive ids are skipped).

## Metadata

### `POST /api/v2/meta/extract-file`

Extract tag suggestions from a file before uploading it (EXIF/IPTC/XMP for images, ffprobe tags for audio/video). Bypass handler (`src/meta_extract_handler.mjs`).

- **Auth**: Session cookie (any session) and `X-CSRF-Token` header. No API key.
- **Params**: `multipart/form-data` with field `file`. The body limit is 5 MB, so clients usually send only the first chunk of large files.
- **Response**:
  ```json
  {"success": true, "fields": ["IMG_2041", "Canon", "Canon EOS 80D", "52.520008,13.404954", "Berlin", "Germany"], "hasGpsData": true}
  ```
  For images with GPS coordinates and no location text, a reverse geocode (Nominatim) is attempted, but only when `cfg.main.socks` is set.
- **Notes**: Not gated by `cfg.websrv.web_meta_extraction`.

### `POST /api/v2/meta/strip-gps`

Remove GPS and location EXIF/IPTC/XMP tags from an image and return the cleaned file. Bypass handler (`src/meta_strip_handler.mjs`).

- **Auth**: Session cookie and `X-CSRF-Token` header.
- **Params**: `multipart/form-data` with field `file` (max 20 MB).
- **Response**: the cleaned bytes, with the original part's `Content-Type`, `Content-Disposition: attachment; filename="..."` and `X-GPS-Stripped: 1`. Errors are JSON (`400`, `401`, `403`, `500`).

### `GET /api/v2/meta/extract/item/:id`

Tag suggestions from an already uploaded item's file (original filename first, then embedded metadata). `:id` is numeric.

- **Auth**: Logged in.
- **Response**: `{"success": true, "fields": ["holiday_clip", "Artist Name"]}`. Flash, YouTube and non-media items: `400`.
- **Notes**: Does not check the item's visibility.

### `GET /api/v2/meta/extract-url`

Tag suggestions for a URL before uploading it (URL-derived tags such as `youtube`, plus title and first description line via yt-dlp, 5 s timeout).

- **Auth**: Registered, or an anonymous session with `upload` permission.
- **Params** (query): `url` (required).
- **Response**: `{"success": true, "fields": ["youtube", "Some video title"]}`.

### `GET /api/v2/meta/fetch`

Page metadata (title, site, author and more) for a URL, used for link previews and upload titles.

- **Auth**: Public for cached URLs; a cache miss needs a session (`401 {"success":false,"msg":"Not cached"}` for guests).
- **Params** (query): `url` (required). Direct media URLs (`.mp4`, `.jpg`, ...) are rejected with `400`.
- **Response**:
  ```json
  {"success": true, "meta": {"title": "Some video", "site_name": "youtube.com", "author": "Channel"}}
  ```
  YouTube uses oEmbed, then yt-dlp. Other sites try yt-dlp (3 attempts), then fetch the HTML with curl (max 2 MB) and parse `<title>`, OpenGraph, Twitter card and JSON-LD (fields such as `description`, `og_title`, `og_desc`, `keywords`, `article_tags`, `ld_name`, `ld_keywords`, `twitter_labels`).
- **Notes**: `403` when `cfg.websrv.web_meta_extraction` is falsy. Results are cached in memory (2000 entries) and in the `meta_cache` table. Fetches go through `cfg.main.socks` when set.

### `POST /api/v2/meta/cache`

Store YouTube metadata that the browser fetched itself, so the server does not have to fetch it.

- **Auth**: Logged in.
- **Params** (JSON body): `url` (must be a YouTube URL), `meta.title` (required), `meta.author`.
- **Response**: `{"success": true}`.
- **Notes**: Gated by `cfg.websrv.web_meta_extraction`. The handler reads the raw body after the router has already parsed it. Whether this works with the memoized `readBody` is unclear; treat this endpoint as internal.

### `GET /api/v2/audio-metadata`

Artist/title/album tags of an audio file, with a fallback that parses `Artist - Title` from the filename.

- **Auth**: Public.
- **Params** (query): `src` or `file` (file name under the images path; only the basename is used) or `id` (item or album item, numeric id or slug). One of them is required.
- **Response**:
  ```json
  {"success": true, "artist": "Artist", "title": "Track", "album": "", "genre": "", "date": "2019", "has_meta": true}
  ```
  Cached in memory (1000 entries). `404` if the file is missing.
- **Notes**: No visibility check; anyone who knows a file name or id can read its tags.

## Memes & emojis

### `GET /api/v2/memes`

Meme templates.

- **Auth**: Public.
- **Response**: `{"success": true, "memes": [{"id": 1, "template_id": "drake", "name": "Drake", "url": "/memes/drake.png", "category": "classic"}]}`, sorted by name.

### `GET /api/v2/emojis`

Custom emojis and sticker packs.

- **Auth**: Public.
- **Response**:
  ```json
  {
    "success": true,
    "emojis": [{"id": 3, "name": "pog", "url": "/s/emojis/pog.webp", "pack_id": null}],
    "packs": [{"id": null, "name": "Custom Emojis", "tg_name": null, "emojis": [{"id": 3, "name": "pog", "url": "/s/emojis/pog.webp"}]}]
  }
  ```
  `emojis` is the flat list; `packs` groups the same emojis by sticker pack (packs also carry `thumb_url`). Older databases without pack columns return `packs: []`.

## Reports

### `POST /api/v2/report`

Report an item, comment or user to the moderators.

- **Auth**: Public. Guests must pass reCAPTCHA when `cfg.recaptcha.enabled` and a secret are set (not on `.onion` or localhost).
- **Params** (body): one or more of `item_id`, `comment_id`, `reported_user_id` (required: at least one); `reason` (free text) and/or `categories` (also `categories[]`; comma-separated; values `wrong_rating`, `spam`, `duplicate`, `copyright`, `illegal`, `other`). At least a reason or one category is required. Guests: `g-recaptcha-response`.
- **Rating proposal**: `proposed_rating` (`sfw`/`nsfw`/`nsfl`, NSFL only when enabled; posts only) suggests the rating the reporter thinks is right, for visitors who may not rate the post themselves. It adds the `wrong_rating` category; proposing the post's current rating is refused (400). A second proposal by the same account for the same post replaces its pending one (no new notification). Moderators apply it with [`POST /api/v2/mod/reports/:id/apply-rating`](API-Admin-and-Moderation#post-apiv2modreportsidapply-rating).
- **Response**: `{"success": true, "msg": "Report submitted successfully."}` (with a proposal: `"Rating proposal sent to the moderators."`). All moderators and admins get a notification.

## 4chan viewer

These endpoints back the built-in 4chan viewer and rehosting. All use `lib.chanAuth` (a registered session in the `4chan` group: `401`/`403` JSON otherwise), except `rehost-meta`. The proxy GETs share a per-user limit of 5000 requests per 10 minutes (`429`). Upstream requests go through the configured chan proxy.

### `GET /api/v2/chan/:board/:thread/media`

Media list for a thread (sidebar).

- **Auth**: Chan.
- **Response** (`Cache-Control: max-age=60`):
  ```json
  {"success": true, "board": "wsg", "tid": 123456, "subject": "YLYL", "total": 1, "items": [{
    "no": 123457, "tim": 1730000000123, "ext": ".webm", "filename": "clip.webm", "w": 640, "h": 360,
    "dest": "/api/v2/scroller/external/4chan/wsg/media/1730000000123.webm",
    "thumb": "/api/v2/scroller/external/4chan/wsg/media/1730000000123s.jpg",
    "is_video": true, "is_image": false, "index": 1, "local_id": null, "local_path": null, "rehosted": false
  }], "media": [ ... ]}
  ```
  `media` is the same array as `items`. `local_id` / `local_path` link to an existing rehost.

### `GET /api/v2/scroller/external/4chan/:board/:tid`

Raw 4chan thread JSON (`posts`) plus rehost lookups.

- **Auth**: Chan.
- **Response**: `{"success": true, "posts": [ ... ], "board": "wsg", "tid": "123456", "rehosts": {"1730000000123": 12345}, "rehost_paths": {"12345": "aB3dE5fG7hI"}}`.

### `GET /api/v2/scroller/external/4chan/:board/catalog`

Flattened board catalog (`Cache-Control: max-age=120`).

- **Auth**: Chan.
- **Response**: `{"success": true, "board": "wsg", "threads": [{"no": 123456, "sub": "", "com": "first 120 chars", "replies": 10, "images": 5, "tim": 1730000000123, "ext": ".jpg", "sticky": 0}]}`.

### `GET /api/v2/scroller/external/4chan/:board/find/:postno`

Resolve a post number to its thread (checks whether it is an OP, then the catalog's last replies).

- **Auth**: Chan.
- **Response**: `{"success": true, "tid": 123456, "board": "wsg"}` or `{"success": false, "msg": "post_not_found"}`.

### `GET /api/v2/scroller/external/4chan/:board/media/:file`

Streams a file from `i.4cdn.org`. Allowed extensions: jpg, jpeg, png, gif, webp, webm, mp4.

- **Auth**: Chan.
- **Response**: the binary stream, with `Cache-Control: public, max-age=86400` and `Access-Control-Allow-Origin: *`.

### `POST /api/v2/scroller/rehost`

Copy a 4chan media file onto the site as a new item.

- **Auth**: Chan.
- **Params** (body): `url` (required; must be an `i.4cdn.org`/`boards.4cdn.org` URL or this site's media proxy URL), `rating` (optional `sfw`/`nsfw`/`nsfl`; no rating tag if omitted), `tags`, `comment`, `is_oc`, `original_filename`, `width`, `height`.
- **Response**: `{"success": true, "item_id": 12345, "item_path": "aB3dE5fG7hI"}`. If the file is already on the site (checksum or perceptual hash): `{"success": true, "repost": true, "item_id": 12000, "item_path": "...", "msg": "Already on site"}` and the user is subscribed to that item's comments.
- **Notes**: Subject to the manual approval setting and `cfg.main.maxfilesize`; does not enforce `min_tags` or the upload rate limit.

### `GET /api/v2/scroller/rehost/details/:id`

Current rating and tags of a rehosted item.

- **Auth**: Chan.
- **Response**: `{"success": true, "item_id": 12345, "rating": "sfw", "tags": ["cat"]}` (`rating` is `untagged` if none).

### `POST /api/v2/scroller/rehost/details`

Set rating, replace tags and/or add a comment on a rehosted item.

- **Auth**: Chan. Changing tags or adding a comment requires the uploader or a moderator/admin; changing only the rating is allowed for any chan user.
- **Params** (body): `item_id` (required), `rating` (`sfw`/`nsfw`/`nsfl`/`untagged`), `tags` (array or comma string; replaces the caller's own non-rating tags, or all of them for the owner), `comment`.
- **Response**: `{"success": true, "item_id": 12345, "item_path": "aB3dE5fG7hI", "rating": "nsfw", "tags": [{"id": 17, "tag": "cat", "normalized": "cat", "badge": null}]}`.

### `POST /api/v2/scroller/external/rehost-meta`

Uploader/avatar/rating metadata for a set of local item ids (decorates rehosted posts in the viewer).

- **Auth**: Logged in. Exempt from the global CSRF check.
- **Params** (body): `ids` (comma-separated numeric ids).
- **Response** (object keyed by id): `{"12345": {"username": "alice", "display_name": "alice", "avatar": "/a/default.png", "stamp": 1730000000, "rating_class": "sfw", "rating_label": "SFW", "comment_count": 2}}`.
- **Notes**: No visibility filtering.

## Misc

### `GET /api/v2`

Liveness check. Returns the plain text `api lol`.

- **Auth**: Public.

### `GET /api/v2/ambient/yt/:videoId`

Colour samples for a YouTube video (ambient background effect). Taken from the YouTube storyboard (a 10x10 grid of RGB triples), or from the thumbnail (3x3) as a fallback.

- **Auth**: Public.
- **Response** (`Cache-Control: public, max-age=86400, stale-while-revalidate=604800`):
  ```json
  {"videoId": "dQw4w9WgXcQ", "duration": 212, "colors": [[30, 30, 35], [42, 40, 51]]}
  ```
  Errors: `500 {"error": "..."}`.
- **Notes**: The first request per video runs yt-dlp (15 s timeout); results are cached on disk as `ambient_<id>.json` in the thumbnail directory.

### `GET /api/v2/orakel/user`

A random user seen in the last 7 days (any non-banned user as a fallback). Used by the "Orakel" feature.

- **Auth**: Public.
- **Response**: `{"success": true, "username": "alice", "display_name": null, "id": 7}`. Anonymized sessions always get `{"username": "anonymous", "display_name": "Anonymous", "id": 0}`.

### `POST /api/v2/invite-request`

An anonymous passkey user asks an admin for an invite to register.

- **Auth**: Logged in, and the session must be anonymous (`400 You already have a registered account` otherwise).
- **Params** (body): `reason` (optional, max 500).
- **Response**: `{"success": true, "msg": "Invite request submitted! An admin will review it shortly."}`. `409` if a request is already pending. Admins are notified.

### `GET /api/v2/invite-request/status`

Status of the caller's latest invite request.

- **Auth**: Logged in.
- **Response**: `{"success": true, "status": "approved", "created_at": "...", "reviewed_at": "...", "token": "invite-token"}`. `status` is `pending`, `approved`, `denied`, `revoked` or `null` (no request). `token` is only present when approved; an approved request whose token was used or deleted is changed to `revoked`.

## Legacy /ajax endpoints

These endpoints serve the server-rendered web UI. They return HTML fragments wrapped in JSON and are not a stable API, but they are the most complete way to load an item as the site shows it.

### `GET /ajax/item/:id`

Rendered item view. `:id` is a slug or numeric id.

- **Auth**: Public (viewer filters apply; guests are forced to SFW).
- **Params** (query): listing context `tag`, `hall`, `user`, `userHall` + `userHallOwner`, `fav=true`, `mime`, `ids`; `mode`; `strict` (`1`/`true`); `random=1`; `subf0ck` (album item); `bypass`/`force`/`allow` (`1`/`true`) or `see_anyways=1` (show an item hidden by the rating filter); `prefetch=1` (or a `Purpose`/`Sec-Purpose: prefetch` header); `tagger`.
- **Response**:
  ```json
  {"html": "<div ...>", "pagination": "<nav ...>", "title": "...", "id": "aB3dE5fG7hI", "numeric_id": "12345", "slug": "aB3dE5fG7hI", "page": 3, "thumb": "/t/12345.webp", "mode": "sfw", "tag_id": 1, "mime": "image/png", "user": "alice", "username": "alice", "dest": "3f2a...e1.png"}
  ```
  Not visible: `{"html": "<error partial>", "pagination": "", "error": true}`.

### `GET /ajax/item/random`

Picks a random item (same filters as `/api/v2/random`) and returns it in the `/ajax/item/:id` format, with `is_random: true`.

- **Auth**: Public.
- **Params** (query): `tag`, `hall`, `user`, `userHall`, `userHallOwner`, `fav`, `strict`, `mime`, `mode`, `bypass=1`, `subf0ck`, `prefetch`.
- **Response**: as above. Nothing found: `{"html": "", "error": true, "success": false, "message": "No items found"}`.

### `GET /ajax/items`

Rendered thumbnail grid page (infinite scroll).

- **Auth**: Public.
- **Params** (query): `page` (default 1), `tag`, `hall`, `user`, `userHall`, `userHallOwner`, `mime`, `mode`, `fav=true`, `ids`, `total`, `random=1` (or the `random_mode=1` cookie), `strict`, `newer` (id; only items newer than this), `tagger`.
- **Response** (no-cache headers):
  ```json
  {"success": true, "html": "<div class=\"...\">", "titleHtml": "...", "pagination": "...", "hasMore": true, "nextPage": 2, "currentPage": 1}
  ```
  Private favorites: `{"success": false, "is_private": true, "html": "...", "hasMore": false}`.

### `GET /ajax/halls`

All halls (curated collections) as JSON.

- **Auth**: Public.
- **Response**: an array of hall objects from `f0cklib.getHalls()`. `500 {"error": true, "msg": "Failed to fetch halls"}` on failure.
- **Notes**: Does not check `cfg.websrv.halls_enabled`.

### `GET /ajax/notifications`

The caller's notification history, rendered, 50 per page.

- **Auth**: Logged in (`401 {"success": false}`).
- **Params** (query): `page`, `tab` (forced to `system` when comments are disabled).
- **Response**: `{"success": true, "html": "...", "hasMore": true, "currentPage": 1, "nextPage": 2}`.

### `GET /ajax/subscriptions`

The caller's comment subscriptions, rendered, `cfg.websrv.eps` per page.

- **Auth**: Logged in (`401 {"success": false}`).
- **Params** (query): `page`.
- **Response**: `{"success": true, "html": "...", "pagination": "...", "hasMore": true, "currentPage": 1}`.
