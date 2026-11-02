# API

f0ckm has an HTTP API under `/api` (mostly `/api/v2`). The web frontend uses the same API, so almost everything the site can do is available to scripts, bots and other clients. This page covers what all endpoints share. The endpoints themselves are on four pages:

| Page | Covers |
|---|---|
| [[Items, tags and uploads\|API-Content]] | Uploading, items, feeds, search, tags, favorites, metadata, memes, emojis, reports |
| [[Account and settings\|API-Account-and-Settings]] | Login, API keys, profile, avatar and banner, preferences, passkeys, user halls |
| [[Comments, chat and messaging\|API-Social]] | Comments, global chat, chat uploads, direct messages, notifications, real-time events, polls, anonymous identities |
| [[Admin and moderation\|API-Admin-and-Moderation]] | Users and bans, approval queue, reports, warnings, halls, emojis, stickers, site settings |

- [Authentication](#authentication)
- [Getting a session](#getting-a-session)
- [CSRF token](#csrf-token)
- [Access levels](#access-levels)
- [Request bodies](#request-bodies)
- [Responses and errors](#responses-and-errors)
- [CORS](#cors)
- [Real-time events](#real-time-events)
- [Quick start](#quick-start)

## Authentication

There are four ways to authenticate:

| Method | How | Works for |
|---|---|---|
| Session cookie | `session` cookie from `POST /login` or a passkey login | Every endpoint, within the account's permissions |
| User API key | `X-API-Key: <key>` header, sent **without** a session cookie | Only `POST /api/v2/upload` and `GET /api/v2/uploads/:id/status` |
| Chat upload key | `X-API-Key: cu_...` header | Only `/api/chat/upload` and the chat link preview endpoints |
| Anonymous passkey session | `session` cookie from the `/api/v2/anon/*` passkey flow | Endpoints labelled "Logged in", limited by the anonymous permission settings |

- **User API keys:** each registered user can have one. Create it with `POST /api/v2/settings/api-key/regenerate`; the full key is shown only once. `GET /api/v2/settings/api-key/sharex-config` downloads a ready-made ShareX config. Keys are switched off entirely when `websrv.enable_user_api_keys` is `false`. Requests made with a key don't need a CSRF token. If a session cookie is sent as well, the session is used and CSRF applies. See [[Account and settings|API-Account-and-Settings]].
- **Chat upload keys** belong to external chat clients rather than users. Admins manage them on the server with `node scripts/chat-upload-key.mjs create|list|revoke`. See [[Comments, chat and messaging|API-Social]].

## Getting a session

```sh
curl -sS -c cookies.txt https://example.com/login \
  -H "Accept: application/json" \
  --data-urlencode "username=alice" \
  --data-urlencode "password=..." \
  --data-urlencode "kmsi=1"
```

- `username` accepts the login name or the email address. `kmsi` ("keep me signed in") is optional.
- On success the server answers `301` to `/` and sets `session=<64 hex>` (`HttpOnly`, `SameSite=Lax`, plus `Secure` when `main.url.full` starts with `https`).
- On failure it returns `{"success":false,"msg":"..."}`, but only when the request sends `Accept: application/json` or `X-Requested-With: XMLHttpRequest`. Otherwise you get the HTML login page back.
- After 5 failed attempts from one IP within 10 hours, login returns `429`.
- `GET /logout` ends the session.

Registered accounts can also log in with a passkey through `POST /api/v2/settings/passkeys/login/begin` and `/finish`.

## CSRF token

Every `POST`, `PUT`, `PATCH` and `DELETE` request made with a session cookie must include the session's CSRF token. Without it the server returns `403 {"success":false,"msg":"Invalid CSRF token"}`.

- **Sending it:** use the `X-CSRF-Token` header. Most endpoints also accept a `csrf_token` field in the body or query string, but several upload endpoints only read the header. Always using the header is the safe choice.
- **Getting it:** there is no dedicated endpoint. Load any HTML page with the session cookie (for example `GET /`) and read `<meta name="csrf-token" content="...">`. The token stays the same for the whole session.

  ```sh
  CSRF=$(curl -sS -b cookies.txt https://example.com/ | grep -oP '<meta name="csrf-token" content="\K[^"]+')
  ```

- **Exceptions:**
  - `/login` and `/register`, and the anonymous and passkey login and registration steps, need no token.
  - A few upload endpoints (`/api/v2/upload`, avatar, banner, comment, meme and emoji uploads) check the token in their own handler instead of globally. They still require it, mostly as the header.
  - Requests authenticated with an API key need no token.

  Each endpoint page notes where an endpoint differs from these rules.

## Access levels

The endpoint pages use these labels:

| Label | Meaning |
|---|---|
| Public | No session needed. Results may still depend on who is asking (see below). |
| Logged in | Any session, including anonymous passkey identities. |
| Registered | A registered account, not an anonymous identity. |
| Moderator | Moderators and admins. |
| Admin | Admins only. |
| Chan | A registered account in the `4chan` group. |
| API key | An `X-API-Key` header, as described above. |

Public read endpoints apply the viewer's filters:
- Guests only see SFW content unless `websrv.public_nsfw` is set.
- Private and unlisted items are hidden from everyone except their owner and staff.
- Registered users' excluded tags are filtered out.

Banned accounts get a JSON ban notice (`{"banned":true,"msg":"YOU ARE BANNED!","reason":...,"expires":...}`) from every `/api/` endpoint. If an account has to change its password, every endpoint except `/api/v2/settings/password` and `/logout` returns `403` with `"force_password_change":true`.

## Request bodies

- **Form data:** `application/x-www-form-urlencoded` works everywhere. It can't carry arrays or real booleans.
- **JSON:** JSON is only parsed when `Content-Type` is **exactly** `application/json`. With `application/json; charset=utf-8` the body is read as form data and every field is lost. Endpoints that take arrays (`ids`, `item_ids` and similar) need JSON.
- **Multipart:** `multipart/form-data` is used by the upload endpoints (`/api/v2/upload`, avatar, banner, comment and DM attachments, emojis, memes). Set an explicit content type on file parts (`-F "file=@clip.mp4;type=video/mp4"`); parts sent as `application/octet-stream` are rejected.
- **IDs:** item IDs in paths accept either the 11-character slug (`[a-zA-Z0-9_-]{11}`) or the numeric ID, unless an endpoint says it needs the numeric ID.

## Responses and errors

Most endpoints return JSON shaped like this:

```json
{"success": true, ...}
{"success": false, "msg": "Human-readable error"}
```

There are a few inconsistencies to handle:
- Some endpoints use `message` instead of `msg`, mostly the hall, emoji, sticker and meme endpoints.
- Several endpoints send a JSON body with `Content-Type: text/html`. Parse the body as JSON regardless of the header.
- Endpoints guarded by the generic auth middleware answer `401` with the plain-text body `401 - Unauthorized`, not JSON.
- Disabled features usually return `403` or `404` (for example, every comment endpoint returns `404 {"success":false,"message":"Comments are disabled"}` when `websrv.enable_comments` is off). Which config option turns each endpoint off is noted on its page; see [[Configuration]].

Common status codes:

| Code | Meaning |
|---|---|
| `400` | Missing or invalid parameter |
| `401` | No session or insufficient role |
| `403` | CSRF failure, anonymous user on a registered-only endpoint, banned key owner, or feature disabled |
| `404` | Not found, or not visible to you |
| `409` | Duplicate upload (body includes `repost: <item id>`) |
| `413` | File too large |
| `429` | Rate limit (login attempts, uploads per 12 hours) |

## CORS

All `/api/` responses send `Access-Control-Allow-Origin` (mirroring the request's `Origin`) and `Access-Control-Allow-Credentials: true`, and answer `OPTIONS` preflight requests with `204`. The session cookie is `SameSite=Lax`, so browsers won't send it on cross-site API calls. Browser clients on another site have to use an API key.

## Real-time events

`GET /api/notifications/stream` is a Server-Sent Events stream. It carries notifications, direct messages, global chat, new comments, activity, warnings and bans as JSON messages of the form `{type, data}`. There is no WebSocket API. The event types are documented under [[Comments, chat and messaging|API-Social]].

## Quick start

Upload a file with a user API key:

```sh
curl -sS https://example.com/api/v2/upload \
  -H "X-API-Key: $F0CKM_API_KEY" \
  -F "file=@clip.mp4;type=video/mp4" \
  -F "rating=sfw" \
  -F "tags=cat,funny,compilation"
```

The response contains `itemid` and `status` (`pending` or `live`). While the upload waits for approval, poll `GET /api/v2/uploads/<itemid>/status` with the same key.

Make a session request that changes something (here, toggling a favorite):

```sh
curl -sS -b cookies.txt https://example.com/api/v2/togglefav \
  -H "X-CSRF-Token: $CSRF" \
  -H "Content-Type: application/json" \
  -d '{"postid": 12345}'
```
