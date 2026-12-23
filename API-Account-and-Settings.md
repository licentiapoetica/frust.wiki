# API: Account and settings

These endpoints cover everything tied to the signed-in user: logging in and out, user API keys, profile fields, avatar and banner images, per-user preferences, passwords and passkeys, linked chat accounts, invites, personal halls, warnings, emoji favorites and the data export. A few public lookups about other users (user suggestions, a user's tags) are listed here too. Almost all of them work on the account behind the `session` cookie; only uploads and upload status checks also accept a user API key.

See [[API]] for authentication, CSRF and error format.

Auth labels used below: **Public** (no session needed), **Logged in** (any session, including anonymous passkey users), **Registered** (a real account; anonymous sessions get `403 {"success":false,"msg":"Action requires a registered account"}`), **Moderator**, **Admin**. A missing session gives `401` with the plain-text body `401 - Unauthorized` unless noted otherwise.

Request bodies are read as JSON only when `Content-Type` is exactly `application/json` (no `; charset=...` suffix). Anything else is parsed as `application/x-www-form-urlencoded`, so a JSON body sent with a charset suffix ends up with no fields.

## Contents

- [Sessions and login](#sessions-and-login)
- [User API keys](#user-api-keys)
- [Profile and identity](#profile-and-identity)
- [Avatar and banner](#avatar-and-banner)
- [Preferences](#preferences)
- [Excluded tags](#excluded-tags)
- [Password and passkeys](#password-and-passkeys)
- [Linked chat accounts](#linked-chat-accounts)
- [Invites](#invites)
- [Personal halls](#personal-halls)
- [Warnings](#warnings)
- [Emoji favorites](#emoji-favorites)
- [Subscriptions](#subscriptions)
- [Other users](#other-users)
- [Data export](#data-export)

---

## Sessions and login

A session is a random 64-character hex token stored in the `session` cookie (`Path=/; SameSite=Lax; HttpOnly`, plus `Secure` when `main.url.full` is https, expiry 31 Dec 9999). The database stores only its SHA-256 hash, together with a per-session CSRF token. If the cookie names a session that no longer exists, every request answers `307` back to the same URL and clears the cookie.

### Getting the CSRF token

No JSON endpoint is dedicated to this. A client gets the token in one of these ways:

1. Load any HTML page (for example `GET /`) with the session cookie and read `<meta name="csrf-token" content="...">` from the page head. The same value is in the inline script as `window.f0ckSession.csrf_token`.
2. `GET /api/v2/anon/identity` returns `csrf_token` for any session, registered or anonymous, but only while anonymous access is enabled on the site. With anonymous access disabled it returns `{"logged_in":false,"is_anon":false,"disabled":true}`.

The token stays the same for the whole life of the session. Send it as the `X-CSRF-Token` header on every request that is not GET, HEAD or OPTIONS.

### `POST /login`

Logs in with a username or email and a password, and creates a session.

- **Auth**: Public. No CSRF token needed (exempt).
- **Params** (body):
  - `username` (string, required): login name (case-insensitive) or email address.
  - `password` (string, required).
  - `kmsi` (any, optional): "keep me signed in". If the field is present at all, the session is marked `kmsi=1`. Sessions without it are deleted once they have been unused for 7 days (cleanup runs on the next login by anyone).
  - `cap-token` (string): a solved Cap captcha token. Only needed after repeated failures, see the captcha note below.
- **Response**:
  - Success: `301` with `Location: /` and `Set-Cookie: session=<token>; ...`. The body is empty. Read the cookie from the redirect response itself.
  - Failure, when the request has `X-Requested-With: XMLHttpRequest` or `Accept: application/json`: `200 {"success":false,"msg":"user doesn't exist or wrong password","captcha":false}`. `captcha: true` means the next attempt has to carry a `cap-token`. Other messages: `"Invalid username or password."` (missing field) and `"This account is not activated. Please check your email."`. Without those headers the HTML login page is rendered with the error.
  - Banned account (JSON mode): `200 {"success":false,"banned":true,"msg":"You are banned! reason: ... expire: ...","redirect":"/banned"}`. Otherwise a `302` to `/banned`.
  - Captcha needed but missing or invalid: `200 {"success":false,"msg":"Too many failed logins, please complete the captcha.","captcha":true}` (or `"Captcha expired or invalid. Please try again."`). The password is not checked, and this doesn't count as a failed attempt.
  - Rate limited: `429 {"success":false,"msg":"Too many attempts."}` (JSON mode). With the captcha (`cap.enabled`) this comes after 30 failed attempts from one IP within 10 hours, without it after 5.
- **Captcha**: with `cap.enabled`, an IP with 5 failed logins within 10 hours has to solve a captcha on every further login until a login succeeds (which clears the counter). The challenge such an IP gets from `POST /api/cap/challenge` is harder than the normal one (`cap.hard_challenge_count` / `cap.hard_difficulty`), and only tokens from a hard challenge are accepted. Registration always needs a captcha; after 5 failed registrations or logins from the IP it needs the hard one too.
- **Notes**: Every failure is delayed by 1 second. If the account has `force_password_change` set, the session can only call `PUT /api/v2/settings/password` and `/logout` until the password is changed. Everything else returns `403 {"success":false,"msg":"Password change required","force_password_change":true}`.

```sh
curl -si -X POST https://example.com/login \
  -H 'Accept: application/json' \
  --data-urlencode 'username=alice' --data-urlencode 'password=...' -d 'kmsi=1' \
  | grep -i '^set-cookie'
```

### `GET /logout`

Deletes the current session row and clears the cookie.

- **Auth**: Public. Without a session it only clears the cookie.
- **Response**: `301` to `/` with `Set-Cookie: session=; Expires=Thu, 01 Jan 1970 ...`.
- **Notes**: GET, so no CSRF token is needed. `GET /login` only redirects (to `/?already_logged_in=1` with a session, otherwise to `/?login=1`). Anonymous passkey sessions have their own `POST /api/v2/anon/logout`. Passkey login for registered users is under [Password and passkeys](#password-and-passkeys).

---

## User API keys

Each registered user can hold **one** API key: 64 hex characters (256 random bits). Clients send it as the `X-API-Key` header.

The key itself is never stored. Table `user_api_keys` (one row per user) holds its SHA-256 in `key_hash` and its last 8 characters in `key_tail`, for the preview. A lookup hashes the `X-API-Key` header and compares the hashes, so a value copied from the database doesn't work as a key. A lost key can't be recovered, only replaced.

**Upgrading:** older versions stored the key as plain text in column `api_key`. The first start of a newer version (or the first CLI command that applies the startup migrations) hashes those keys in place; they keep working and nobody needs a new one. The table is rewritten, so the plain keys are gone from its data file and from the planner statistics. Notes for operators:

- It can't be undone. Older builds look for the removed `api_key` column, so key uploads fail on every instance still running one. Update all instances together.
- Database backups and archived WAL from before the upgrade still contain the plain keys. Delete them, or have users generate new keys, if someone else may have had access to them.

What a key authorizes:

- `POST /api/v2/upload`, the normal upload endpoint (see [[API-Content]]). The key is only checked when the request carries **no** session cookie. Requests authenticated by key skip the CSRF check. Banned accounts get `403 {"success":false,"msg":"Account banned"}`.
- `GET /api/v2/uploads/:id/status`, which lets an uploader poll whether its upload went live, is pending or was denied.

Nothing else accepts the key.

All management endpoints return `403 {"success":false,"msg":"API keys are disabled"}` when `websrv.enable_user_api_keys` is `false`.

### `GET /api/v2/settings/api-key`

Shows whether the user has a key, with a masked preview.

- **Auth**: Registered.
- **Response**:
  ```json
  {"success":true,"has_key":true,"preview":"****1a2b3c4d","created_at":"2026-10-01T12:00:00.000Z"}
  ```
  or `{"success":true,"has_key":false}`.

### `POST /api/v2/settings/api-key/regenerate`

Creates a key, or replaces the existing one. The old key stops working immediately.

- **Auth**: Registered, with the `api_keys` permission. Needs the owner's confirmation, see [Confirming account changes](#confirming-account-changes).
- **Params**: `current_password` (unless confirmed with a passkey). Plain forms only: `back` and `reveal` (see below).
- **Response**:
  ```json
  {"success":true,"api_key":"<64 hex chars>","sharex":{"filename":"example.com.sxcu","content":"<file content>"},"msg":"API key generated. Copy it now — it will not be shown again in full."}
  ```
  `sharex` is a ready-made ShareX custom uploader file: save `content` (JSON text) as `filename`. It has `RequestURL: <site>/api/v2/upload`, header `X-Api-Key: <key>`, multipart field `file`, extra parameter `rating: sfw`, and `URL: {json:file_url}`.
- **Plain forms** (without JavaScript: `application/x-www-form-urlencoded` with `csrf_token` and `back`): a success is not redirected, because the key must not end up in the message cookie. With `reveal=sharex` the answer is the ShareX config as a file download; with anything else it is the settings page showing the key. Both are sent with `Cache-Control: no-store`. Every post makes a new key, so the key in an earlier file or page stops working. Errors go back to `back` with their message, as usual.
- **Notes**: This response is the only place the full key ever appears: in `api_key` and `sharex`, or on that page or in that file for a plain form. The settings page offers the ShareX config as a single download next to the new key; after that download, or once the page is left, a new config needs a new key. The former `GET /api/v2/settings/api-key/sharex-config` was removed, because it returned the full key again to any logged-in session.

### `DELETE /api/v2/settings/api-key`

Revokes the key. `POST /api/v2/settings/api-key/revoke` does the same (for plain forms).

- **Auth**: Registered.
- **Response**: `{"success":true,"msg":"API key revoked"}`. Returns `404 {"success":false,"msg":"No API key to revoke"}` if there was no key.

---

## Profile and identity

### `GET /api/v2/settings/me`

Returns the current user's names, read straight from the database rather than the session cache.

- **Auth**: Logged in.
- **Response**: `{"success":true,"login":"alice","user":"Alice","display_name":"Ali"}`. `display_name` is `null` when unset.

### `PUT /api/v2/settings/display_name`

- **Auth**: Registered.
- **Params**: `display_name` (string, optional). Trimmed and cut to 32 characters. Empty or missing clears it to `null`.
- **Response**: `{"success":true,"display_name":"Ali","msg":"Display name updated successfully"}`
- **Notes**: Sends a `profile_update` notification to live clients.

### `PUT /api/v2/settings/description`

Sets the profile description.

- **Auth**: Registered.
- **Params**: `description` (string, optional). Trimmed and cut to 2000 characters. Empty clears it.
- **Response**: `{"success":true,"description":"..."}`
- **Notes**: Returns `403 {"success":false,"msg":"Profile descriptions are disabled"}` unless `websrv.enable_profile_description` is truthy.

### `PUT /api/v2/settings/username_color`

- **Auth**: Registered.
- **Params**: `color` (string, required), a hex color `#rgb` or `#rrggbb`.
- **Response**: `{"success":true,"color":"#ff8800"}`. Returns `400 {"success":false,"msg":"Invalid color format"}` otherwise.

### `PUT /api/v2/settings/email`

- **Auth**: Registered. Needs the owner's confirmation, see [Confirming account changes](#confirming-account-changes).
- **Params**: `email` (string, required, must contain `@`, at most 254 characters). `current_password` (unless confirmed with a passkey).
- **Response**: `{"success":true,"msg":"Email updated successfully"}`. Errors (`400`): `Email is required`, `Invalid email address`, `Email already in use`.
- **Notes**: No confirmation email is sent. A password reset link sent before the change stops working.

---

## Avatar and banner

Avatar and banner uploads are handled by middleware that runs before the router (it needs the raw multipart body). Those handlers look up the session themselves and accept the CSRF token **only** as the `X-CSRF-Token` header, not in the body. Accounts whose username starts with `anon_` get `403 {"success":false,"msg":"Action requires a registered account"}`. Files are stored in the avatar directory and served at `/a/<file>`.

### `POST /api/v2/settings/uploadAvatar`

Uploads a custom avatar.

- **Auth**: Registered. Send the CSRF token as the `X-CSRF-Token` header.
- **Params**: `multipart/form-data` with field `file`. Allowed types are gif, jpeg, png and webp, checked against both the part's content type and the file's magic bytes. Maximum size 5 MB.
- **Response**: `{"success":true,"avatar_file":"<48 hex>.webp","msg":"Avatar uploaded successfully"}`
- **Notes**: The image is converted to a 256x256 webp (cropped to center). The previous custom avatar file is deleted, and the item-based avatar (`avatar`) is reset to `NULL`, so the uploaded file is shown. A body that is too large gives `413`.

### `DELETE /api/v2/settings/uploadAvatar`

Removes the custom avatar file.

- **Auth**: Registered. Send `X-CSRF-Token`.
- **Response**: `{"success":true,"msg":"Custom avatar removed"}`

### `PUT /api/v2/settings/setAvatar`

Uses an item's thumbnail as the avatar.

- **Auth**: Registered.
- **Params**: `avatar` (integer item ID, required, must be an active item).
- **Response**: `200 {"msg":[]}` (the raw database result). Returns `400 {"msg":"no avatar provided"}` or `404 {"msg":"itemid not found"}`.

### `PUT /api/v2/settings/useCustomAvatar`

Switches back from an item avatar to the uploaded avatar file (sets `avatar = 0`).

- **Auth**: Registered.
- **Params**: none.
- **Response**: `{"success":true,"avatar_file":"<file>.webp","msg":"Switched to custom avatar"}`. Returns `400 {"success":false,"msg":"No custom avatar uploaded"}` if no file exists.

### `POST /api/v2/settings/uploadBanner`

Uploads a profile banner.

- **Auth**: Registered. Send `X-CSRF-Token`.
- **Params**: `multipart/form-data`:
  - `file` (required): gif, jpeg, png or webp, maximum 5 MB. Only the first frame is kept. It is scaled down to fit within 3840x3840 and saved as `banner_<uuid>.webp`.
  - `file_orig` (optional): an uncropped original, saved alongside as `banner_<uuid>_orig.webp`.
  - `banner_position` (default `center`), `banner_size` (default `cover`), `banner_repeat` (default `repeat`): CSS-style values stored as given.
- **Response**: `{"success":true,"banner_file":"banner_<uuid>.webp","msg":"Banner uploaded successfully"}`
- **Notes**: Disabled when `websrv.user_banner_enabled` is `false`. In that case the middleware calls `res.reply()` with the wrong arguments, so the client gets `200` with an empty body instead of a JSON 403.

### `DELETE /api/v2/settings/uploadBanner`

Removes the banner and its original.

- **Auth**: Registered. Send `X-CSRF-Token`.
- **Response**: `{"success":true,"msg":"Custom banner removed"}`
- **Notes**: Same `websrv.user_banner_enabled` gate as the upload.

---

## Preferences

Every preference below is a `PUT` to `/api/v2/settings/<name>` and requires **Logged in** (anonymous sessions work too) unless marked otherwise. A boolean field counts as true only when it is JSON `true` or the string `"true"`. Any other value, including a missing field, saves `false`. The response echoes the stored value: `{"success":true,"<field>":<value>}`. On a database error it is `500 {"success":false,"msg":"Error updating preference"}`.

| Endpoint | Body | Effect |
|---|---|---|
| `PUT /api/v2/settings/motd` | `show` (bool) | Show the message of the day. Response key is `show`. |
| `PUT /api/v2/settings/autoplay` | `disable_autoplay` (bool) | Don't autoplay media on load. |
| `PUT /api/v2/settings/swiping` | `disable_swiping` (bool) | Disable swipe navigation. |
| `PUT /api/v2/settings/layout` | `use_new_layout` (bool) | New layout instead of legacy. |
| `PUT /api/v2/settings/favorites_private` | `favorites_private` (bool) | Hide your favorites from others. |
| `PUT /api/v2/settings/hide_fav_badge` | `hide_fav_badge` (bool) | Hide your badge in item favorite lists. |
| `PUT /api/v2/settings/background` | `show_background` (bool) | Show the blurred item background. |
| `PUT /api/v2/settings/quote_emojis` | `quote_emojis` (bool) | Render `:emoji:` inside quoted replies. |
| `PUT /api/v2/settings/embed_youtube_in_comments` | `embed_youtube_in_comments` (bool) | Embed YouTube links in comments. |
| `PUT /api/v2/settings/hide_koepfe` | `hide_koepfe` (bool) | Hide the "Köpfe" background images (when the site enables them). |
| `PUT /api/v2/settings/alternative_infobox` | `use_alternative_infobox` (bool) | Use the rich author block. Creates the `user_options` row if missing. |
| `PUT /api/v2/settings/alternative_steuerung` | `use_alternative_steuerung` (bool) | Icon-only navigation. |
| `PUT /api/v2/settings/ruffle` | `ruffle_background` (bool), `ruffle_volume` (float 0–1, optional) | Flash (Ruffle) player settings. `ruffle_background` is always written, so leaving it out resets it to `false`. Bad volume gives `400`. |
| `PUT /api/v2/settings/font` | `font` (string, optional), `weight` (number, optional) | `font` must be the exact filename of a `.ttf`, `.otf`, `.woff` or `.woff2` file in the fonts directory (`400 Invalid font selection` otherwise). Empty or missing resets to the default. `weight` (100–900) is the weight plain text is drawn in; it is kept only when the family offers it (separate weight files, or the `wght` range of a variable font), else the font's own. Response: `{success, font, weight, css}` (`css`: the `/user-font.css?f=…&w=…` stylesheet declaring it as `'CustomUserFont'`). |
| `PUT /api/v2/settings/font_size` | `size`: `80`, `90`, `110`, `120`, `130`, `140` or `150` (percent), anything else = 100 | Text size. Response key is `size` (`null` for 100). |
| `PUT /api/v2/settings/language` | `language`: `en`, `de`, `nl`, `zange`, or empty/`null` for the site default | `403` when `websrv.allow_language_change` is `false`. `400 Unsupported language` for other values. |
| `PUT /api/v2/settings/comment_display_mode` | `mode`: `0` (tree) or `1` (linear) | `403 "Comment layout is locked for your account."` when a moderator has forced the mode. Response key is `mode`. |
| `PUT /api/v2/settings/default_upload_visibility` | `default_upload_visibility`: `0` public, `1` unlisted, `2` private | **Registered**. `403` when `allow_user_upload_visibility` is `false` (top-level or under `websrv`). `400 Invalid visibility option` otherwise. |

Example:

```sh
curl -X PUT https://example.com/api/v2/settings/autoplay \
  -b "session=$S" -H "X-CSRF-Token: $CSRF" -H 'Content-Type: application/json' \
  -d '{"disable_autoplay":true}'
# {"success":true,"disable_autoplay":true}
```

### `POST /api/v2/settings/notifications`

Sets one notification preference.

- **Auth**: Logged in.
- **Params**: `key` (required): one of `receive_system_notifications`, `receive_user_notifications`, `do_not_disturb`. `value` (bool).
- **Response**: `{"success":true,"do_not_disturb":true}`. An unknown key gives `400 {"success":false,"msg":"Invalid preference key"}`.

---

## Excluded tags

Items carrying an excluded tag are hidden from the user's listings. Anonymous sessions get `403 {"success":false,"msg":"Tag exclusion is disabled for anonymous users"}` unless the site's anonymous permissions allow `exclude_tags`.

### `GET /api/v2/settings/excluded_tags`

- **Auth**: Logged in.
- **Response**: `{"success":true,"tags":[{"id":42,"tag":"Spiders","normalized":"spiders"}]}`

### `POST /api/v2/settings/excluded_tags`

Adds a tag. Adding a tag that is already excluded does nothing.

- **Auth**: Logged in.
- **Params**: `tag_id` (int) or `tagname` (string, matched by exact name or by its slugified form). One of them is required.
- **Response**: `{"success":true,"tags":[...],"tag":{"id":42,"tag":"Spiders","normalized":"spiders"}}`. Returns `400 No tag provided` or `404 Tag not found`.

### `DELETE /api/v2/settings/excluded_tags/:tag`

Removes a tag. `:tag` is a numeric tag ID or a URL-encoded tag name.

- **Auth**: Logged in.
- **Response**: same shape as the POST.

---

## Password and passkeys

### Confirming account changes

A stolen session alone must not be enough to keep an account. These endpoints therefore also need the account's owner:

- `POST /api/v2/settings/api-key/regenerate`
- `PUT /api/v2/settings/email`
- `POST /api/v2/settings/passkeys/register/begin`
- `POST /api/v2/settings/account/delete`

There are two ways to confirm:

- **Password:** send `current_password` with the request. Errors: `400 Current password is required`, `401 Incorrect current password`.
- **Passkey:** confirm with one of the account's passkeys first (`passkeys/confirm/begin` and `/finish`, below), then send the request without a password. This also works for accounts that have a password. It covers all four endpoints for 5 minutes, only in the session that confirmed. It is kept in server memory, so a restart ends it.

Accounts with password login disabled can only use a passkey. Without a recent confirmation the answer is `403 {"success":false,"msg":"Please confirm with your passkey.","reauth":"passkey"}`: confirm, then send the request again. An account with neither a password nor a passkey has nothing to confirm with and is let through.

### `POST /api/v2/settings/passkeys/confirm/begin`

Starts a passkey confirmation and returns WebAuthn request options.

- **Auth**: Registered. CSRF-checked.
- **Response**: `{"success":true,"options":{...}}`
- **Notes**: The challenge is single-use and expires after 5 minutes.

### `POST /api/v2/settings/passkeys/confirm/finish`

Verifies the passkey and confirms the current session for 5 minutes.

- **Auth**: Registered. CSRF-checked.
- **Params** (base64url strings): `challenge`, `clientDataJSON`, `authenticatorData`, `signature`, `credentialId` (all required). `userHandle` (optional).
- **Response**: `{"success":true}`. Errors: `400` (`Missing required WebAuthn fields`, `Challenge expired or invalid`, `Wrong challenge type`) and `401` (`This passkey doesn't belong to your account.`, `Authentication failed: ...`).

### `PUT /api/v2/settings/password`

Changes the password. If password login was disabled, this sets a password and turns password login back on.

- **Auth**: Registered. This is the one endpoint (with `/logout`) that a session with `force_password_change` set may call.
- **Params**:
  - `current_password`: required, except when the account is being forced to change its password or password login is disabled.
  - `new_password`, `new_password_confirm` (required, must match, at least 20 characters).
- **Response**: `{"success":true,"msg":"Password updated successfully"}`. Errors: `400` (missing fields, mismatch, too short) and `401 Incorrect current password`.
- **Notes**: Every **other** session of the user is deleted. The current one stays.

### `POST /api/v2/settings/password/disable`

Turns off password login (a passkey-only account).

- **Auth**: Registered.
- **Params**: `current_password` (required).
- **Response**: `{"success":true,"msg":"Password login disabled. Use your passkey to sign in."}`. Errors: `400` (already disabled, or no passkey registered yet) and `401 Incorrect current password`.
- **Notes**: Deletes all other sessions. Setting a password with `PUT /password` turns password login back on.


### `POST /api/v2/settings/account/delete`

Deletes the caller's own account, the same way an admin's delete does: uploads, comments, tags and halls move to the `deleted_user` ghost; profile, avatar and banner files, email, passkeys, sessions, favourites, notifications and settings are removed.

- **Auth**: Registered. Admins are refused (403).
- **Params**: `confirm` (required, truthy), `confirm_username` (required, the caller's own username typed out), `current_password` (unless confirmed with a passkey, see [Confirming account changes](#confirming-account-changes)).
- **Response**: `{"success":true,"msg":"Your account was deleted.","redirect":"/"}` and the session cookie is cleared. A plain form post is answered with a 303 to `/`. Errors: 400 (not confirmed, wrong username, password missing), 401 (wrong password).
- **Notes**: written to the audit log as `self_delete_user` without the name.

### `GET /api/v2/settings/passkeys`

Lists the user's passkeys.

- **Auth**: Registered.
- **Response**:
  ```json
  {"success":true,"passkeys":[{"id":3,"credential_id":"<b64url>","name":"Laptop","aaguid":"<hex>","created_at":"...","last_used":"...","provider":"iCloud Keychain","current":true}]}
  ```
  `current` marks the passkey the current session was opened with. `provider` is `"Undisclosed"` for an all-zero AAGUID and `null` when the AAGUID is unknown.

### `POST /api/v2/settings/passkeys/register/begin`

Starts adding a passkey and returns WebAuthn creation options.

- **Auth**: Registered. Not CSRF-checked (on the exempt list). Needs the owner's confirmation, see [Confirming account changes](#confirming-account-changes).
- **Params**: `name` (string, optional, at most 64 characters). `current_password` (unless confirmed with a passkey).
- **Response**: `{"success":true,"options":{"rp":{...},"user":{...},"challenge":"<b64url>","pubKeyCredParams":[{"type":"public-key","alg":-7}],"timeout":60000,"excludeCredentials":[...],"authenticatorSelection":{...},"attestation":"none"},"passkey_name":"Laptop"}`
- **Notes**: Only ES256 is offered. The challenge is single-use, kept in server memory, and expires after 5 minutes. The RP ID is derived from the `Host` header.

### `POST /api/v2/settings/passkeys/register/finish`

Verifies the attestation and stores the passkey.

- **Auth**: Registered. Not CSRF-checked.
- **Params** (base64url strings): `challenge`, `clientDataJSON`, `attestationObject`, `credentialId` (all required). `name` (optional, defaults to `Passkey`).
- **Response**: `{"success":true,"credential_id":"<b64url>","name":"Laptop"}`. Errors (`400`): `Missing required WebAuthn fields`, `Challenge expired or invalid`, `Challenge mismatch`, `Registration failed: ...`.

### `POST /api/v2/settings/passkeys/delete`

Removes a passkey.

- **Auth**: Registered. Not CSRF-checked.
- **Params**: `credential_id` (required).
- **Response**: `{"success":true}`. Errors: `404 Passkey not found`, and `400` when it is the passkey this session was opened with, or the last passkey of an account with password login disabled.

### `DELETE /api/v2/settings/passkeys/:credentialId`

Older variant of the delete endpoint, kept for compatibility. It applies the same checks, but unlike the POST version it **is** CSRF-checked.

### `POST /api/v2/settings/passkeys/login/begin`

Starts a passkey login for a registered account.

- **Auth**: Public. Not CSRF-checked.
- **Response**: `{"success":true,"options":{"challenge":"<b64url>","rpId":"example.com","allowCredentials":[],"userVerification":"preferred","timeout":60000}}`. The empty `allowCredentials` means any discoverable credential can answer.

### `POST /api/v2/settings/passkeys/login/finish`

Verifies the assertion and creates a session, just like `POST /login`.

- **Auth**: Public. Not CSRF-checked.
- **Params** (base64url): `challenge`, `clientDataJSON`, `authenticatorData`, `signature`, `credentialId` (all required).
- **Response**: `{"success":true,"user":"Alice","login":"alice","force_password_change":false}`, plus `Set-Cookie: session=...`. Errors: `401` (unknown credential, or verification failed) and `403` (banned or not activated).
- **Notes**: Only passkeys that belong to registered accounts work here. Anonymous identities log in through `/api/v2/anon/passkey/auth/*`. The session is always "keep me signed in", and it records which passkey opened it.

---

## Linked chat accounts

A user links a chat account by generating a short token on the site and then sending `!link <TOKEN>` to one of the site's chat bots in a direct message. The bot stores the chat alias with type `telegram`, `matrix`, `discord` or `irc`. The token is valid for 10 minutes and works once.

### `POST /api/v2/settings/link/token`

- **Auth**: Registered.
- **Params**: `type` (string, optional, default `discord`). It is echoed back but not stored: any bot can redeem the token.
- **Response**: `{"success":true,"token":"K3J9QX","type":"matrix"}`. The token is 64 uppercase hex characters (shortened here).

### `GET /api/v2/settings/link/accounts`

- **Auth**: Registered.
- **Response**: `{"success":true,"aliases":[{"alias":"@alice:matrix.org","type":"matrix"}]}`. `<`, `>` and `"` in the alias are HTML-escaped.

### `DELETE /api/v2/settings/link/unlink/:type/:alias`

- **Auth**: Registered.
- **Params**: `:type` (lowercase letters only), `:alias` (URL-encoded, matched case-insensitively).
- **Response**: `{"success":true,"msg":"Account unlinked"}` or `404 {"success":false,"msg":"Account not found"}`.

### Legacy Discord endpoints

Older variants of the endpoints above that only handle type `discord`. All require **Registered**.

| Endpoint | Response |
|---|---|
| `POST /api/v2/settings/discord/token` | `{"success":true,"token":"K3J9QX"}` |
| `GET /api/v2/settings/discord/linked` | `{"success":true,"aliases":[{"alias":"..."}]}` |
| `DELETE /api/v2/settings/discord/unlink/:alias` | `{"success":true,"msg":"Account unlinked"}`, even if nothing matched |

---

## Invites

Registered users who meet the activity criteria can create invite tokens for registration. All three endpoints return `403 {"success":false,"msg":"Invite system is disabled"}` when `websrv.enable_user_invites` is `false`. The criteria are set in `websrv.invite_criteria` (defaults: 150 uploads, 30 days account age, 66 comments, 200 tag assignments). Each user gets `websrv.user_invite_slots` slots (default 2). A slot is used up when someone registers with a token, and it frees up again 30 days after that use. Admins skip both the criteria and the slot limit. A token nobody registers with expires 7 days after it was created: registration refuses it from then on, and an hourly job deletes it (an approved invite request whose token expires becomes `revoked`).

### `GET /api/v2/settings/invites`

- **Auth**: Registered.
- **Response**:
  ```json
  {"success":true,"is_admin":false,"eligible":false,
   "criteria":{"uploads":{"current":12,"required":150,"met":false},"age_days":{...},"comments":{...},"tags":{...}},
   "tokens":[{"id":7,"token":"9F2C...","is_used":false,"used_at":null,"created_at":1761900000,"used_by_name":null}],
   "slots_total":2,"slots_consumed":0,"slots_available":2,"refresh_days":30,"expire_days":7}
  ```
  For admins, `criteria` and the `slots_*` fields are `null`. `expire_days` is how long an unused token stays valid after `created_at`.

### `POST /api/v2/settings/invites/create`

- **Auth**: Registered.
- **Response**: `{"success":true,"token":"<32 hex uppercase>"}`. Returns `403` when not eligible or no slots are left.

### `POST /api/v2/settings/invites/delete`

Deletes one of your own tokens that has not been used yet.

- **Auth**: Registered.
- **Params**: `id` (token ID, required).
- **Response**: `{"success":true}`. Returns `404 Token not found or already used`.

---

## Personal halls

Halls (shown to visitors as *lists*) are named collections of items owned by a user, browsable at `/user/:owner/lists` and `/user/:owner/list/:slug` (the old `/user/:owner/halls` and `/user/:owner/hall/:slug` redirect there with `301`). All endpoints below return `404 {"success":false}` when `websrv.userhalls_enabled` is `false`, except the two item endpoints, which do not check that flag. Authorization is checked inside each handler: any session works, including anonymous ones, and without one the response is `401 {"success":false,"msg":"Login required"}`. Errors from the hall helpers use the key `message`, not `msg`. Slugs are lowercased, with runs of characters other than `a-z0-9` turned into `-`.

An admin can manage another user's halls by adding `?user_id=<id>` to the create, update, delete and image endpoints. Every write endpoint also takes a plain HTML form post (`application/x-www-form-urlencoded`, or `multipart/form-data` for the image) with a `csrf_token` field and a `back` field (a local path, optionally with `#anchor`). The server then answers with a redirect to `back` instead of JSON, and a failure's message is shown once on that page. PATCH and DELETE have `POST` equivalents for this, listed with each endpoint.

### `GET /api/v2/me/lists`

Lists your halls, private ones included.

- **Auth**: Logged in.
- **Response**:
  ```json
  {"success":true,"halls":[{"id":5,"name":"Cats","slug":"cats","description":null,"is_private":false,"custom_image":false,"created_at":"...","total_items":"12","latest_item_id":4711}]}
  ```
  `total_items` counts active items of every rating; your excluded tags are not applied. It may arrive as a string, because Postgres returns `COUNT` as bigint.

### `POST /api/v2/me/lists`

Creates a hall.

- **Auth**: Logged in.
- **Params**: `name` (required). `slug` (optional, derived from `name` if missing). `description` (optional). `is_private` (optional, see below; new halls are public by default).
- **Response**: `{"success":true,"hall":{"id":5,"name":"Cats","slug":"cats"}}`. Returns `400 {"success":false,"msg":"Name is required"}` or `409 {"success":false,"message":"A hall with this slug already exists"}`.

### `PATCH /api/v2/me/lists/:slug`

Updates a hall. Fields that are left out keep their current value. `POST /api/v2/me/lists/:slug` does the same (for plain forms).

- **Auth**: Logged in (owner).
- **Params**: `name` (an empty name is refused), `slug` (new slug), `description` (empty string clears it), `is_private` (`true`, `"true"`, `"1"`, `"on"` or `1` count as true; anything else, e.g. `"0"`, as false).
- **Response**: `{"success":true,"newSlug":"cats"}`. Returns `400 {"success":false,"msg":"Name cannot be empty"}` or `400 {"success":false,"message":"Hall not found" | "Slug already taken"}`.

### `DELETE /api/v2/me/lists/:slug`

Deletes a hall and its custom image. `POST /api/v2/me/lists/:slug/delete` does the same (for plain forms).

- **Auth**: Logged in (owner), or an admin with `?user_id=<id>`.
- **Response**: `{"success":true}` or `404 {"success":false,"message":"Hall not found"}`.

### `POST /api/v2/me/lists/:slug/items`

Adds an item to a hall.

- **Auth**: Logged in (owner).
- **Params**: `item_id` (int, required, must be an active item).
- **Response**: `{"success":true}`. Returns `400 Missing item_id`, `404 Hall not found`, or `409 {"success":false,"message":"Item is already in this hall" | "Item not found or not active"}`.

### `DELETE /api/v2/me/lists/:slug/items/:itemid`

Removes an item from a hall.

- **Auth**: Logged in (owner).
- **Response**: `{"success":true}` or `404 Hall not found`.

### `POST /api/v2/me/list-items`

The item's halls dialog of every frontend, as one form: puts an item into one of your halls or takes it out, or creates a hall with the item in it.

- **Auth**: Logged in (not an anonymous account: `401 Login required`).
- **Params**: `item_id` (required). `hall` (slug of one of your halls). `action` (`add`, the default, or `remove`). `new_name`: with no `hall` and `action=add`, a hall of that name is created first.
- **Response**: `{"success":true,"msg":"Added to hall" | "Removed from hall","hall":{"slug":"cats","name":"Cats"}}`, plus `"created":{"slug","name"}` when a hall was created. Returns `400 Missing item_id`, `400 Choose a hall or enter a new name.`, `404 Hall not found`, or `409` with the helper's message (e.g. `Item is already in this hall`, `A hall with this slug already exists`).

### `POST /api/v2/me/lists/:slug/image`

Uploads a custom cover image for a hall.

- **Auth**: Logged in (owner), or an admin with `?user_id=<id>`. This is handled by pre-router middleware with its own session lookup. With no session it returns `403 {"success":false,"msg":"Unauthorized"}` (not 401). The CSRF token is accepted as the `X-CSRF-Token` header or the `?csrf_token=` query parameter; a plain form post (no header, not an XHR/JSON request) sends it as a `csrf_token` field of the multipart body instead, and may add a `back` field.
- **Params**: `multipart/form-data` with field `file`: gif, jpeg, png or webp, maximum 10 MB.
- **Response**: `{"success":true}`. Errors: `404 Hall not found`, `400` (bad type, size or content type).
- **Notes**: Saved as a 600x300 webp. The cached mosaic thumbnails are cleared. This upload is only active when both `websrv.userhalls_enabled` and `websrv.enable_userhall_image_upload` are not `false`. Otherwise the request reaches a fallback route that always answers `400 {"success":false,"msg":"Send as multipart/form-data"}`. The path must not have a trailing slash.

### `DELETE /api/v2/me/lists/:slug/image`

Removes the custom image. The hall falls back to an automatic mosaic of 3 random items. `POST /api/v2/me/lists/:slug/image/delete` does the same (for plain forms).

- **Auth**: Logged in (owner), or an admin with `?user_id=<id>`.
- **Response**: `{"success":true}` or `404 Hall not found`.

The hall image itself is served at `GET /user_list_image/:userId/:slug?m=<mode>`. Mosaic images (`m`: 0 sfw, 1 nsfw) are cached for one hour. The halls pages add `&v=<time>` (the custom image's modification time, `0` without one), so a changed image gets a new URL.

`GET /item-lists/:itemid` returns the body of the default frontend's halls dialog for an item as HTML (logged-in members only, `401` otherwise); f0ckm.js loads it after every change.

---

## Warnings

Moderators can issue warnings to a user (see [[API-Admin-and-Moderation]]). The user sees them until they are acknowledged.

### `GET /api/v2/user/warnings`

- **Auth**: Logged in.
- **Response**: `{"success":true,"warnings":[{"id":3,"reason":"...","created_at":"..."}]}`. Only warnings that have not been acknowledged are returned, oldest first.

### `POST /api/v2/user/warnings/:id/acknowledge`

- **Auth**: Logged in.
- **Response**: `{"success":true,"msg":"Warning acknowledged."}` or `404 {"success":false,"msg":"Warning not found or already acknowledged."}`.

---

## Emoji favorites

### `GET /api/v2/user/emoji-favorites`

- **Auth**: Logged in.
- **Response**: `{"success":true,"favorites":[{"name":"kekw","url":"<emoji image url>"}]}`. The `Content-Type` header is `text/html`, so parse the body as JSON explicitly.

### `POST /api/v2/user/emoji-favorites/toggle`

Adds or removes one favorite.

- **Auth**: Logged in. The handler checks CSRF itself and only accepts the `X-CSRF-Token` header.
- **Params**: `name` and `url` (both required). `action`: `remove` removes the favorite. Any other value, or none, adds it.
- **Response**: `{"success":true}`. Errors use the key `message`: `400 "name and url required"`, `403 "Invalid CSRF token"`.

---

## Subscriptions

### `POST /api/v2/user/subscribe-all-uploads`

Subscribes you to comment notifications on every item you have uploaded.

- **Auth**: Logged in. The handler checks for a session itself and returns `401 {"success":false,"message":"Unauthorized"}` without one.
- **Response**: `{"success":true,"message":"Successfully subscribed to your uploads"}`. The `Content-Type` header is `text/html`.
- **Notes**: Returns `404 {"success":false,"message":"Comments are disabled"}` when `enable_comments` is `false`.

---

## Other users

### `GET /api/v2/users/suggest`

Autocompletes usernames and display names by prefix (case-insensitive).

- **Auth**: Public.
- **Params**: `q` (query, required).
- **Response**: `{"success":true,"suggestions":[{"user":"alice","display_name":"Ali","avatar":123,"avatar_file":null}]}`. At most 10 results. Returns `{"success":false,"suggestions":[]}` when `q` is empty, and an empty list when the viewer is anonymized (guest or anonymous anonymization is on).

### `GET /api/v2/user/:user` and `GET /api/v2/user/:user/:count`

Meant to list a user's latest items (default 50).

- **Auth**: Public. Returns `{"success":false,"msg":"access denied"}` for anonymized viewers.
- **Response**: Always `{"success":false,"items":[]}`. The handler never awaits its database query, so it cannot return items. Use the item listing endpoints in [[API-Content]] instead.

### `GET /api/user/:user/tags`

Lists the tags a user has assigned, sorted by item count, 50 per page.

- **Auth**: Public. Returns `403 {"success":false,"msg":"Access denied"}` for anonymized viewers and `404 User not found`. Both are sent with a `text/html` content type.
- **Params** (query): `page` (int, default 1). `strict=1` applies strict mode. `ajax` (any value) returns rendered HTML instead; sending `X-Requested-With: XMLHttpRequest` does the same.
- **Response**:
  ```json
  {"success":true,"tags":[{"id":42,"tag":"Spiders","normalized":"spiders","total_items":17,"safe_tag":"spiders","encoded_tag":"Spiders"}],"currentPage":1,"hasMore":false}
  ```
  The HTML variant returns `{"success":true,"html":"...","currentPage":1,"pagination":"...","hasMore":false}`. Only public, active items in the viewer's current rating mode are counted. The `sfw`/`nsfw` tags are left out.

---

## Data export

### `GET /settings/export-data`

Returns the IDs and file names of your uploads and favorites, for download.

- **Auth**: Logged in. Without a session it redirects to `/login` (`307`).
- **Response**: `{"uploads":[{"id":4711,"dest":"abc.mp4","mime":"video/mp4"}],"favorites":[{"id":42,"dest":"def.png","mime":"image/png"}]}`. Both lists contain active items only, newest first, and the `Content-Type` header is `text/html`.
- **Notes**: Only works when `websrv.enable_data_export` is truthy, and not for anonymous sessions. For both of those refusals the handler calls `res.status()`, which the router does not provide, so expect a 500 or a dropped connection instead of the intended `403` text. The file itself is served at `/b/<dest>`.
