# Contract: portal API client (R-160-1, R-160-2, R-160-7)

Owner: `@atlas/admin-portal` (`src/api/client.ts`, `src/api/auth-deadline.ts`).
Consumes: the gateway's `/api` routes and `@atlas/pure-utils/request` (+ `/secure`).
Entry: `getAccountApi(): Promise<PortalRequest>`. It loads the device key once
(`deviceKey()`), retries after a failed load, and builds `createPortalRequest(device)`.

## Every call

| Property          | Rule                                                                                                                   |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------- |
| URL               | `rest({ baseUrl: "/api" })`, resolved against the page origin. No absolute or cross-origin URL                         |
| `X-Atlas-Request` | `1` on **every** call (GAP-2)                                                                                          |
| Device proof      | `DPoP` header from `dpop(device)`, fresh per attempt (new `jti`), bound to method and URL and, for a body, its SHA-256 |
| Credentials       | Browser cookie only. No `Authorization` header, no token in JavaScript (D-160-1)                                       |
| Timeout           | 10 000 ms (`timeout(10_000)`), except the auth-write exception below                                                   |
| Transport         | `dpop()` refuses non-HTTPS URLs other than `localhost`, `127.0.0.1` and `[::1]`                                        |

## Calls

| Method                             | Purpose                                                                | Path                     | Tenant header             | Body                                                                          | Timeout                    | Abort                            |
| ---------------------------------- | ---------------------------------------------------------------------- | ------------------------ | ------------------------- | ----------------------------------------------------------------------------- | -------------------------- | -------------------------------- |
| `login(email, password, observe?)` | Sign in                                                                | `POST /api/auth/login`   | no                        | Encrypted envelope (`application/atlas-envelope+json`); no plaintext fallback | `authDeadline` (see below) | deadline signal                  |
| `session(signal?)`                 | Restore / poll                                                         | `GET /api/auth/session`  | no                        | none                                                                          | 10 s                       | caller signal                    |
| `logout(observe?, signal?)`        | Sign out                                                               | `POST /api/auth/logout`  | no                        | none (`parse: "response"`)                                                    | `authDeadline`             | caller signal                    |
| `me(tenantId)`                     | Verified account                                                       | `GET /api/me`            | `X-Tenant-ID: <tenantId>` | none                                                                          | 10 s                       | tenant epoch                     |
| `tenantConfig(id, etag?)`          | Out of scope (tenant presentation); listed because it shares the chain | `GET /api/tenant/config` | yes                       | none                                                                          | 10 s                       | tenant epoch                     |
| `flags(id, signal)`                | Out of scope (flag reads); shares the header rules                     | `GET /api/flags`         | yes                       | none                                                                          | 10 s                       | tenant epoch, caller, hidden tab |

## Encryption (login)

- `encryptBody()` seals POST/PUT/PATCH JSON with the gateway key from
  `GET /api/crypto/keys` (fetched by `@atlas/pure-utils`, not a portal call; O-4).
- If the key cannot be fetched or used, the call **fails**. No request with a
  plaintext body is ever sent (AC-160-5).
- One retry on `409 { error: "unknown_kid" }` with a refreshed key.

## Auth-write deadline (`authDeadline`)

| Phase                                              | Bounded by 10 s?          |
| -------------------------------------------------- | ------------------------- |
| Device key, proof and envelope preparation         | yes                       |
| Waiting for response headers of a dispatched write | **no** (owner item O-2)   |
| Reading the response body                          | yes (re-armed on receipt) |

A dispatched write with no answer sets `AuthWriteAttempt.responseStatus` unset, and
the store enters `uncertain-login` / `uncertain-logout` (sign-in paused).

## Error mapping (in `stores/session.ts`)

| Outcome                     | Condition                                      | Effect                                                                   |
| --------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------ |
| `RequestError("http", 401)` | request's captured `generation` is current     | `clear(true)`: signed out, `expired = true`                              |
| `RequestError("http", 401)` | `generation` changed since the request started | ignored (D-160-3)                                                        |
| `RequestError("http", 403)` | tenant call                                    | `accessError = "forbidden"`, still signed in (D-160-2)                   |
| `RequestError("aborted")`   | tenant epoch or caller abort                   | ignored                                                                  |
| other error                 |                                                | `accessError = "unavailable"` (account) or probe "unavailable" (session) |

## Verified by

`src/tests/api/client.test.ts` (per-call table, GAP-3), `src/tests/api/device-retry.test.ts`,
`src/tests/stores/session.test.ts` (error mapping, GAP-7).
