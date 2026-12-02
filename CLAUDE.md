# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a personal fork (`Hurpods/jd_surge`) of a proxy automation project for Surge / Quantumult X / Stash. It captures JingDong (JD.com) cookies from the JD mobile app and syncs them to a Qinglong (青龙) automation panel. The project consists of:

- **jd_cookie_sync.js**: Main script that intercepts JD API requests, extracts cookies, and syncs to Qinglong
- **config_helper.js**: Configuration check utility
- **jd_cookie_sync.sgmodule**: Surge module configuration for cookie interception
- **config_panel.sgmodule**: Optional Surge panel UI for configuration management
- **jd_cookie_sync.stoverride**: Stash YAML override (arguments form + MITM + script binding)

## Architecture

### Core Workflow

1. **Cookie Capture**: The proxy client intercepts JD API requests (via MITM) matching `^https?://api\.m\.jd\.com/client\.action` (path only — `functionId` moved into the POST body in 2026-09)
2. **Cookie Extraction**: Extract `pt_key` and `pt_pin` from Cookie header
3. **Cache Management**: Every valid capture is stored as `jd_cookie_latest_{ptPin}`. JD rotates `pt_key` during startup, so the sync waits `SYNC_SETTLE_MS` (1.5s) and syncs the latest stored value; a capture arriving during the sync triggers one more round. If the latest equals `jd_cookie_cache_{ptPin}`, log `-> Cookie 未变化` and exit without contacting Qinglong.
4. **Qinglong Sync**: Authenticate with Qinglong API → Query existing env vars → Add the new `JD_COOKIE` → Enable it (`PUT /open/envs/enable`) → Delete stale duplicates
5. **Multi-Account Support**: Multiple JD accounts identified by `pt_pin`, all stored as `JD_COOKIE` (not numbered)

### Key Components

#### Surge Environment Adapter (`Env` class)
- Provides unified interface for Surge's native APIs
- Wraps `$httpClient`, `$notification`, `$persistentStore`
- Used by both main script and config helper

#### Configuration Management
- **Storage**: Uses the proxy client's `$persistentStore` for persistence
- **Keys**: `ql_url`, `ql_client_id`, `ql_client_secret`, `jd_strip_app_open`
- **Cache Keys**: `jd_cookie_cache_{ptPin}`, `jd_cookie_latest_{ptPin}`, `jd_cookie_syncing_{ptPin}`

#### Stash Adaptation

Stash treats overrides as YAML (`.stoverride`), not Surge's INI-style sections:

- Config is declared with `arguments-version: 1` + `arguments` in `jd_cookie_sync.stoverride`; values are injected as a JSON string through `http.script[].argument` (`${args.name|json}`).
- `getConfig()` prefers `$argument` values and mirrors them into `$persistentStore`, so `config_helper.js` can reuse them. Surge/QX never set `$argument` for the main script, so their path is unchanged.
- Qinglong envs are enabled via `PUT /open/envs/enable` with a numeric ID array after adding; order is add → enable → delete old.
- The trigger regex must stay identical across the sgmodule, snippet, and stoverride files.

#### Qinglong API Integration
- **Auth**: `/open/auth/token` with client credentials
- **Query**: `/open/envs?searchValue=JD_COOKIE` to find existing cookies
- **Update**: Add the new env, enable it, then delete old duplicates (add → enable → delete)
- **Add**: POST to `/open/envs` with array of env objects; response `data` contains the created env(s) with `id`
- **Enable**: PUT `/open/envs/enable` with an integer ID array (same shape as DELETE)

### Important Design Decisions

1. **Unified Cookie Naming**: All accounts use `JD_COOKIE` (not `JD_COOKIE_2`, `JD_COOKIE_3`). Script finds duplicates by matching `pt_pin` in values
2. **Update Strategy**: Updates are ADD → ENABLE → DELETE so the account always has an enabled cookie and old rows are cleaned up
3. **Duplicate Handling**: Script detects and removes all duplicate entries for same `pt_pin` before adding updated cookie

## Configuration

### Configuration via Script Editor

Set configuration in Surge → Tools → Scripts → Editor:

```javascript
// Set Qinglong credentials
$persistentStore.write('http://192.168.1.100:5700', 'ql_url');
$persistentStore.write('your_client_id', 'ql_client_id');
$persistentStore.write('your_client_secret', 'ql_client_secret');

$done()
```

Clear configuration:

```javascript
$persistentStore.write('', 'ql_url');
$persistentStore.write('', 'ql_client_id');
$persistentStore.write('', 'ql_client_secret');

$done()
```

### Debugging

Each request prints exactly one result line. Look for:
- `-> Cookie 未变化` - Unchanged cookie skipped without contacting Qinglong
- `-> Cookie 同步成功` - New cookie written and enabled
- `-> Cookie 无需更新` - Qinglong already had the same value
- `-> Cookie 值已存在` - Qinglong rejected the value as a duplicate
- `-> Cookie 同步失败: ...` - Qinglong/API failure
- `-> pt_key or pt_pin not found` / `-> Guest cookie detected` - Skipped request

## Code Conventions

### Logging
- Use emoji prefixes for log categorization: ✅ (success), ❌ (error), ⚠️ (warning), 🔄 (processing), 🔍 (debug)
- All logs go through `$.log()` method
- Structure: `$.log(\`emoji message: details\`)`

### Async Patterns
- All HTTP operations use Promises wrapped around Surge's callback-based `$httpClient`
- Main execution in async IIFE: `(async () => { ... })();`
- Always end with `$done({})` to signal completion

### Error Handling
- Try-catch blocks around all API calls
- Graceful degradation: return `{ success: false, message: error }` objects
- User notifications via `$.msg()` for important errors

### Configuration Validation
- Always validate config completeness before API calls
- Check URL format (must start with `http://` or `https://`)
- Strip trailing slashes from URLs

## Important Constraints

### Proxy Client API Characteristics
- **HTTP Methods**: Stash natively supports `$httpClient.get/post/put/delete/head/options/patch`. The shared `Env` adapter exposes `get`/`post`, and `Env.post()` dispatches on `opts.method`, so non-GET requests must put the real verb in `opts.method`.
- **No enumeration**: Can't list all persistent store keys; the script only compares the per-account cookie cache and never needs to enumerate
- **Async only for HTTP**: Synchronous operations use callbacks, HTTP operations use Promises
- **Stash differences**: `$persistentStore.read` returns `undefined` for missing keys (Surge returns `null`); request scripts use `require-body` (not `requires-body`).

### Security Considerations
- Cookie values contain authentication tokens (`pt_key`, `pt_pin`)
- Qinglong credentials stored in plaintext in persistent store
- MITM certificate required - sensitive data intercepted over network
- Always validate URL schemes to prevent injection

## Module File Structure

### sgmodule Format
```
#!name=Module Name
#!desc=Module Description
#!system=ios

[Script]
script_name = type=http-request|generic, pattern=regex, script-path=url, argument=args

[MITM]
hostname = %APPEND% domain.com

[Panel]
panel_name = script-name=script_name, title="Title", content="Content"
```

### Stash Override Format (.stoverride)

Stash overrides are YAML. Do not use the INI-style sections above:

```yaml
name: JD Cookie Sync to Qinglong
arguments-version: 1
arguments:
  ql_url:
    type: input
    title: 青龙面板地址
    required: true

http:
  mitm:
    - api.m.jd.com
  script:
    - name: jd_cookie_sync
      match: '^https?://api\.m\.jd\.com/client\.action'
      type: request
      require-body: false
      timeout: 20
      argument: '{"qlUrl":${args.ql_url|json}}'

script-providers:
  jd_cookie_sync:
    url: https://raw.githubusercontent.com/Hurpods/jd_surge/main/jd_cookie_sync.js
    interval: 86400
```

An `http.script[].name` must match a key under `script-providers`.

### Pattern Matching
- Main script triggers on the `api.m.jd.com/client.action` path itself, because JD moved `functionId` from the URL query into the POST body in 2026-09
- The script then filters by User-Agent (`JD4iPhone` / `jdapp;`) and Cookie presence, reducing unnecessary Qinglong calls

## Working with Qinglong API

### Expected Response Format
```javascript
// Success
{ "code": 200, "data": { "token": "..." } }
{ "code": 200, "data": [{ "_id": "...", "name": "JD_COOKIE", "value": "..." }] }

// Failure
{ "code": 400, "message": "error description" }
```

### Environment Variable Structure
```javascript
{
  name: "JD_COOKIE",
  value: "pt_key=xxx;pt_pin=xxx;",
  remarks: "Account: {ptPin}" or "Added by Surge at {timestamp}"
}
```

### Authentication Flow
1. GET `/open/auth/token?client_id={id}&client_secret={secret}`
2. Extract `token` from response
3. Use `Authorization: Bearer {token}` header for subsequent requests
4. Token expires - no refresh logic, gets new token each sync

### DELETE API Requirements
**Critical**: DELETE `/open/envs` expects **integer array**, not string array
```javascript
// Correct
[28, 29, 30]

// Incorrect (will fail with "must be of type object" error)
["28", "29", "30"]
```

### Error Handling Patterns
**Unique Violation Errors**: When adding env vars with duplicate values, API returns:
```javascript
{
  code: 400,
  message: "Validation error",
  errors: [{
    type: "unique violation",
    path: "value",
    message: "value must be unique"
  }]
}
```
- Script detects this error and treats it as success (value already exists correctly)
- No user notification shown for duplicate value errors (silent handling)
- Updates cache as if sync succeeded

## Git Workflow

This is a personal fork; changes are not synced back to the original project.

1. Ensure GitHub raw URLs work (`https://raw.githubusercontent.com/Hurpods/jd_surge/main/{file}`)
2. Module/override installations reference raw GitHub URLs, so changes on `main` take effect on the next refresh
