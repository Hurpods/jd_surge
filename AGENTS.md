# AGENTS.md

Personal fork (`Hurpods/jd_surge`) of the JD cookie sync scripts. They intercept JD (京东) app traffic and push the captured
cookie into a Qinglong (青龙) panel as a `JD_COOKIE` env var. Surge / Quantumult X / Stash are supported.

## Deployment

Consumers install by raw GitHub URL from `main`:

```
https://raw.githubusercontent.com/Hurpods/jd_surge/main/<file>
```

A push to `main` reaches the installed module/override on its next refresh. There is no staging branch or release tag.

## Files and how they load

| File | Role |
|---|---|
| `jd_cookie_sync.js` | Main script. Runs as a `http-request` script on every matching JD API call. Reads `$request.headers` only (`requires-body=0`). |
| `config_helper.js` | Panel utility. Dispatches on `$argument`: `smart-check`, `clear`. |
| `jd_cookie_sync.sgmodule` | Surge module: script binding + `[MITM] hostname = %APPEND% api.m.jd.com`. |
| `jd_cookie_sync.snippet` | QX equivalent (`url script-request-header`). Must stay in sync with the sgmodule's regex. |
| `jd_cookie_sync.stoverride` | Stash YAML override: `arguments` form, `http.mitm`, `http.script`, `script-providers`. Must stay in sync with the other two trigger regexes. |
| `config_panel.sgmodule` | Optional Surge panel. Wires only `smart-check`. |
| `Scripts/QuantumultX/*.js` | Small QX loader stubs that `eval()` a remote `config_helper.js` — see gotcha below. |

Scripts are standalone: **no imports, no modules, no bundler**. Each file ends with a single-line minified vendored `Env()`
adapter — always the last line, so find it with `grep -n '^function Env'` rather than trusting a line number. The two blobs
are byte-identical. **Never hand-edit that line** — replace wholesale if it must change, and change both.

## Gotchas that cost time

**`Env` exposes only `$.get()` and `$.post()`.** There is no `$.delete()`/`$.put()`. Non-GET requests go through `post`
with the real verb in `opts.method` — see `httpRequest()` in `jd_cookie_sync.js`. `Env.post()` dispatches on
`$httpClient[opts.method.toLowerCase()]`, so DELETE lands on `$httpClient.delete` and PUT on `$httpClient.put`.

**QX loader stubs `eval()` a remote file.** `Scripts/QuantumultX/*.js` fetch `config_helper.js` from
`Hurpods/jd_surge@main` at runtime — they carry no logic of their own beyond setting `$argument`. Keep those URLs pointing
at this fork.

**Trigger regex lives in three files.** `jd_cookie_sync.sgmodule`, `jd_cookie_sync.snippet`, and
`jd_cookie_sync.stoverride` each hardcode `^https?:\/\/api\.m\.jd\.com\/client\.action`. Change one → change all three.
The Stash copy is single-quoted YAML (`match: '^https?://api\.m\.jd\.com/client\.action'`), so its slashes are unescaped.

Do **not** put a `functionId=` allowlist back into that regex. JD moved `functionId` out of the URL query string and into
the POST request body before 2026-09; the URL is now bare `/client.action?`. With a functionId allowlist the rule matched
**zero** requests, and Surge/QX/Stash report no error for that — it just looks like "nothing is being captured". The script
filters on `User-Agent` + `Cookie` instead.

**Stash overrides are YAML, not Surge INI.** `jd_cookie_sync.stoverride` uses `http.mitm`, `http.script`, and
`script-providers`. The `http.script[].name` (`jd_cookie_sync`) must match the `script-providers` key; that key is the
script cache identity in Stash. Do not paste `[Script]` / `[MITM]` sections into this file.

**Stash config arrives via `$argument`, not the store.** The override declares an `arguments` form and injects a JSON
string through `http.script[].argument`. `readArgumentConfig()` parses it; `getConfig()` prefers argument values over
`$persistentStore` and mirrors them back into the store so `config_helper.js` can read them. Keep the JSON key names
(`qlUrl`, `clientId`, `clientSecret`, `stripAppOpen`) in sync with the script. Never log the raw `$argument` — it contains
the client secret. Surge/QX never set `$argument` for the main script. Stash's `$persistentStore.read` returns `undefined`
for missing keys (Surge returns `null`); both are handled.

**JD rotates `pt_key` during app startup.** The app can fire several `startup` calls within ~1s, each carrying a different
`pt_key`; the earlier one may already be superseded. Every valid capture is written to `jd_cookie_latest_{ptPin}`, and the
lock holder waits `SYNC_SETTLE_MS` (1.5s), then syncs the **latest stored value**. If another capture lands during the
sync, it runs one more round. Do not revert to syncing the request's own cookie: that reintroduces stale-token writes.

**All accounts share the name `JD_COOKIE`.** There is no `JD_COOKIE_2`/`_3`. Identity is the `pt_pin` parsed out of the env
`value` (`extractPtPinFromEnv`).

**Qinglong `DELETE /open/envs` and `PUT /open/envs/enable` require integer arrays**, e.g. `[28, 29]`. String IDs fail with a
type error. Hence `Number(envId)` in `deleteEnv` and `envIds.map(Number)` in `enableEnvs`.

**Enable order is add → enable → delete.** `addEnv` returns the created env data from `POST /open/envs` (the backend
returns the new `Env[]` with `id`); `addAndEnableEnv` then calls `PUT /open/envs/enable`. If enabling fails, keep the old
envs and return failure — otherwise the account could be left with only a disabled variable. An existing exact-match env
that is disabled (`status === 1`) is also enabled.

**Sync order is add → enable → delete, and must stay that way.** `handleExistingEnvs` adds and enables the new `JD_COOKIE`
*before* deleting stale ones. Reversing add/delete reintroduces a window where a killed script leaves the account with zero
cookies in Qinglong. Follow-on rules: if `addEnv` or the enable call fails, keep the old envs and return early; if `addEnv`
returns `isDuplicate`, the new value landed on some *other* env row, so skip the cleanup or the account ends up with
nothing.

**Duplicate-value rejection is success.** Adding an env whose value already exists returns `code: 400` with
`errors[].type === 'unique violation'` on `path: 'value'`. Treat as synced, no user notification.

**`_respType: 'all'`** is required on Qinglong calls to get the raw `response.body` back for `JSON.parse`.

**Cache is written only after a confirmed sync** (`updateCache` runs inside the success branch). The cache stores only the
cookie value; there is no timestamp and no interval. An unchanged cookie is skipped by design; a changed cookie retries
automatically because a failed run never updates the cache.

**One sync at a time per account.** `acquireSyncLock` / `releaseSyncLock` use `jd_cookie_syncing_{ptPin}` with a
`SYNC_LOCK_TTL` expiry, released in a `finally`. The persistent store has no atomic compare-and-swap, so this only narrows
the race from a multi-second network round-trip to a single read+write — it is not a true mutex. The TTL exists because the
proxy can kill the script mid-flight; without it a crashed run would wedge the account forever. The trigger regex matches
every `/client.action` call (JD app launch fires many concurrently), so this path is exercised constantly.

**Timeout budgets must nest.** `REQUEST_TIMEOUT` (6s, `jd_cookie_sync.js`) must stay well under the sgmodule's `timeout=20`,
because a full sync is up to 5 serial round-trips (token → query → add → enable → delete) plus the `SYNC_SETTLE_MS`
(1.5s) startup-merge wait. A capture arriving mid-sync can trigger one extra round. If the module timeout is raised or
lowered, re-check the internal timeout and `SYNC_LOCK_TTL`.

## Runtime constraints

- Persistent store cannot be enumerated. An unchanged cookie is skipped; a changed cookie retries automatically because the
  cache is written only after a confirmed sync.
- Every entrypoint must terminate with `$.done({})` / `$.done()`, including the error path (`finally` block).
- Surge supplies `$argument` from the sgmodule `argument=`; QX stubs declare it as a `const` before `eval`; Stash supplies
  it from `http.script[].argument` (a JSON string after `${args.*|json}` expansion).

## Skip conditions in the main script (do not remove)

1. `User-Agent` must match `^(?:JD4iPhone|jdapp;)/i` — filters out browsers and third-party clients. Both prefixes are real
   JD-app UAs: `JD4iPhone/16.0.0 CFNetwork/...` (native stack, replaces the old `JD4iPhone/167783 (iPhone;...)` form) and
   `jdapp;iPhone;16.0.0;;;M/5.0;...` (in-app H5 / `pro.m.jd.com`). Dropping the `jdapp;` branch loses roughly a third of
   the cookie-bearing requests.
2. Guest cookies rejected: `pt_key` starting with `fake_`, or `pt_pin` equal to `guest`.
3. Unchanged cookie: `shouldUpdate` compares the captured cookie with `jd_cookie_cache_{ptPin}`. If equal, log
   `-> Cookie 未变化` and exit without any Qinglong request. A changed cookie or a missing cache syncs immediately.
   There is no interval and no manual force path — a manually deleted/edited Qinglong env is only rewritten after the
   cookie changes.

## Storage keys

Config: `ql_url`, `ql_client_id`, `ql_client_secret`, `jd_strip_app_open`.
Stash override arguments are mirrored into these same keys on the first run (so `config_helper.js` sees them).
Per-account cache: `jd_cookie_cache_{ptPin}` (last synced), `jd_cookie_latest_{ptPin}` (latest captured), `jd_cookie_syncing_{ptPin}` (lock).

`jd_strip_app_open` is opt-in and defaults to off. Since 2026-09 JD prefixes `pt_key` with `app_open`
(`app_openAAJqskN7...`). The default keeps the captured value verbatim — it is the exact credential JD's servers just
accepted; stripping it is only for users whose downstream sign-in scripts only accept the classic `AAJ...` form.

## Conventions

- Chinese for user-facing strings, log messages, and commit subjects (`fix:` / `feat:` / `refactor:` prefixes, Chinese body).
- Logs are **one line per request**: `-> <result>` (e.g. `-> Cookie 未变化`, `-> Cookie 同步成功`,
  `-> pt_key or pt_pin not found`). Use `logResult()`; do not add Env start/end, config-source, merge, or notification
  echo lines. `$.isMuteLog = true` and the `$.done` override keep the adapter quiet.
- Secrets are masked in any UI output (`maskString`); never log a raw `pt_key`, `client_secret`, or full cookie.
- API helpers return `{ success, message }` objects rather than throwing; the caller turns the failure into the
  single result line.
- User-facing alerts go through `$.msg(title, subtitle, body)`; these notifications are separate from the log line.
