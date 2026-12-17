# RunApps MCP tools

Server: `https://www.runapps.ai/api/mcp` (Streamable HTTP, stateless, JSON responses), header `Authorization: Bearer rk_…`. Every tool returns its result as JSON text (also as structured content). A failed call sets `isError` and the text says why; a missing scope reads `this key was not approved for the "<scope>" scope …`.

Apps are addressed by `app`: the id (UUID) or the slug, among the apps **this account created**.

## Read

### `list_apps` — scope `read`
No arguments. Returns an array of
```json
{"id": "uuid", "slug": "proj-1a2b3c4d", "name": "…", "description": "…", "category": "Productivity",
 "visibility": "draft|pending|public|private|rejected", "has_bundle": true,
 "url": "https://proj-1a2b3c4d.runapps.dev", "page_url": "https://www.runapps.ai/projects/proj-1a2b3c4d",
 "review_note": "…", "updated_at": "…"}
```
(`review_note` only when set.)

### `get_app` — scope `read`
`{"app": "<id or slug>"}`. The row above plus `long_description`, `icon_url`, `rebate_rate` (creator fee, 0–0.5), `entry_path`, `private_prompts` (ids found in the bundle).

### `get_review` — scope `read`
`{"app": …}` → `{"app_id", "slug", "visibility", "review_note", "updated_at"}`. `pending` = waiting for a reviewer; `rejected` = read `review_note`, fix, set `public` again.

### `check_bundle` — scope `read`
`{"app": …}` → the bundle report:
```json
{"entry_path": "index.html", "files": 12, "size_bytes": 123456,
 "sdk": "latest.js (platform-served, recommended)",
 "private_prompts": ["system"], "note": "dot folders (.private/…) are never served to browsers",
 "warnings": ["…"], "url": "https://<slug>.runapps.dev"}
```
Warnings worth fixing before publishing: entry not at the zip root, SDK not loaded, an API key in the page. `own_sdk` (only for a bundle stored before such uploads were refused) lists files that carry their own SDK or agent harness, or load a fixed version: the next upload must use the platform's scripts.

A bundle with server functions (`.private/server/` + `"server"` in `bundle.json`) has one more key:
```json
{"server": {"available": true, "why": "…only when available is false…",
  "functions": [{"name": "score"}], "routes": [{"path": "/api/*", "fn": "api", "auth": "optional"}],
  "schedules": [{"cron": "0 9 * * *", "fn": "daily"}], "daily_budget": 5,
  "files": [".private/server/score.js"], "code_bytes": 2568,
  "load_check": "3 of 3 handler files load",
  "secrets_set": ["RATE_KEY"], "secrets_missing": ["OTHER_KEY"],
  "problems": ["…"]}}
```
`problems` lists what to fix: a declared entry that was left out and why, a handler file that does not load (syntax error, missing import, no default export; files are loaded, never run), a secret the code reads by name that the user has not set on the publish page. `available: false` means the functions will not run for this app (`why`: switched off on the platform, not open to this account yet, or switched off for the app); the rest of the bundle works as usual.

A bundle that declares model slots (`"models"` in `bundle.json`; a call names one as `model: "@<slot>"`) has a `models` key:
```json
{"models": {"slots": [{"name": "architect", "capability": "text", "label": {"en": "Architecture"},
                       "default": "GPT-6.2 Astra", "model": "GPT-6.2 Astra", "from": "app"}],
  "problems": ["models.bad: capability \"smell\" is not one of …; left out",
               "models.cover: default \"Seedream 9\" is not a model in the catalogue (list_models has the names); the slot runs on the platform default until it is"]}}
```
`model` is what a call naming the slot runs on now; `from` says where that came from (`admin`: chosen by the platform for this app, `app`: the slot's own `default`, `default`: the platform default). `problems` has two kinds of entry. A slot that was **left out** (a bad name or capability) is not in `slots`, and calls naming it run on the platform default until the bundle is fixed. A slot whose **`default` cannot be used** (not a name from `list_models`, a model that left the catalogue, or one of another kind than the slot's capability) is kept and works, on the platform default: fix the name in `bundle.json` and upload again. Neither is ever an error for the app's users.

### `list_models` — scope `read`
`{"capability": "text|vision|image_generation|image_edit|text_to_speech|speech_to_text|video_generation|embedding|realtime"}` (optional). Each row: `name` (use verbatim as `model`), `capability`, `provider`, and either `usd_per_mtok_in` / `usd_per_mtok_out` or `usd_per_call`.

## Develop

### `create_app` — scope `develop`
`{"name": "…", "description": "…", "category": "…"}` (name required). Returns the full app row (`visibility: "draft"`, `has_bundle: false`) plus `next` (what to do). The slug is assigned by the platform here and never changes; there is no way to choose one.

### `update_app` — scope `develop`; `visibility` also needs `publish`
```json
{"app": "…", "name": "…", "description": "one line", "long_description": "Markdown",
 "category": "Video|Image|Audio|Writing|Engineering",
 "icon_url": "https://… or data:image/…", "visibility": "draft|private|public",
 "screenshots": ["<url>", "…"], "screenshot_locales": {"<url>": "zh|en|"}}
```
Only the fields present are changed. `screenshots` lists the urls of the app's current screenshots (from `get_app` or `upload_screenshot`) in the order to show them; one left out is deleted, and a url that is not one of them is refused (new pictures come from `upload_screenshot`). `screenshot_locales`, with `screenshots`, marks the pictures it names with the interface language they show (`zh`, `en`, or `""` for every language); a picture not named keeps its mark. `visibility: "public"` requires a bundle; the first time it stores `pending` (reviewed) and the result carries a `note`; an app that is already public stays public. Returns the full app row.

### `upload_bundle` — scope `develop`
`{"app": "…", "entry_path": "index.html"}` (entry optional). Returns
```json
{"upload_url": "https://www.runapps.ai/api/agent/upload/<token>", "method": "PUT",
 "content_type": "application/zip", "max_bytes": 104857600, "expires_in": 600,
 "curl": "curl -sS -X PUT -H 'Content-Type: application/zip' --data-binary @app.zip '<upload_url>'"}
```
The URL is single-use and needs no other authentication. The PUT answers `{"success": true, "data": <bundle report>}` or `{"success": false, "error": "…"}` (not a zip, no HTML file, entry not found, over 100 MB, link expired). On success the new bundle is live immediately and the old one is deleted.

### `upload_bundle_base64` — scope `develop`
`{"app": "…", "data_base64": "<zip as base64>", "entry_path": "…"}`. Same effect and report as the PUT. For small bundles only (the whole zip travels inside the JSON-RPC message).

### `upload_screenshot` — scope `develop`
`{"app": "…", "locale": "zh|en"}` (locale optional) returns
```json
{"upload_url": "https://www.runapps.ai/api/agent/upload/<token>", "method": "PUT",
 "max_bytes": 20971520, "expires_in": 600,
 "curl": "curl -sS -X PUT --data-binary @shot.png '<upload_url>'"}
```
`PUT` a PNG, JPEG or WebP there; it answers `{"success": true, "data": {"screenshots": [{"url", "thumb_url", "width", "height", "locale"}, …]}}`, the app's list with the new picture last. Or pass `"data_base64"` (the picture inline, a `data:` URL is fine) and get the list at once. The page shows them as a strip under the open button; they are live at once. `locale` is the interface language the picture shows, for an app that has a Chinese and an English interface: take a set in each. A visitor sees the pictures marked with their language and the unmarked ones, in list order, and the other language's when there is nothing for theirs; leave it out for a picture that suits both. Rules: at most 8 a language (an unmarked picture counts in each); the longer side at most 2.5× the shorter; the shorter side at least 320 px; up to 20 MB. The platform shrinks the longest side to 2560 and re-encodes as WebP (metadata dropped). Take them from the running app: 3 to 5 that show its main screens.

## Danger

### `unpublish_app` — scope `danger`
`{"app": "…", "confirm": true}`. `public` → `private`: out of the library, still opens by link. Ask the user first.

### `delete_app` — scope `danger`
`{"app": "…", "confirm": true}`. Soft-deletes the app and removes its bundle; the slug stops resolving. Ask the user first.

## Key

### `revoke_my_key`
`{"confirm": true}`. Revokes the key this connection uses; the next call is a 401.

## Errors at the transport level

| HTTP | meaning |
|---|---|
| 401 `invalid or revoked key` | wrong or revoked `rk_` key: run the device-code flow again |
| 401 `this is a personal API key…` | a personal key from the API keys page; the MCP endpoint takes agent keys (device-code flow, or made by hand on the AI assistants page) |
| 404 on the upload URL | ticket expired (10 min) or already used: call `upload_bundle` again |
