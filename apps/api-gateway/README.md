# API gateway

See the [Phase 1 account and authentication guide](../../docs/account-auth.md) for the end-to-end flow.

`GET /api/tenant/config` is enabled when the gateway runs with `NODE_ENV=development`. It uses the session cookie, a fresh DPoP proof and `X-Tenant-ID`, then checks live membership and admission through the feature-flag service on `127.0.0.1:5002`. It returns v1 `tenantId`, `label`, `locale`, `currency`, `branding`, optional `timeZone`, and optional `logo: { url, alt }`. The response is capped at 4 KiB measured with gzip; `Cache-Control: private, no-cache` and a strong `ETag` allow 304 only after those checks and a final session-version check. An unseeded or invalid appearance does not produce a cacheable response.

`GET /api/tenant/assets/<sha256>.<png|webp|svg>` is public and needs no cookies or DPoP. The same loopback service serves only digests with a current published reference. Successes are immutable for one year; 404s are not cached. Removing the final reference stops new origin reads but cannot retract already cached public bytes.

Standalone gateway `dev`, `build`, `typecheck` and `test` build the branding dependency and generate protobuf bindings before running. `bash scripts/smoke-gateway-clean-build.sh` checks standalone typecheck and build independently from an artifact-free snapshot of the current commit.

This is the BFF for the Atlas portal. It serves the account REST routes and exposes `GET /healthz` and a GraphQL health query at `/graphql`.

Run `npm ci` at the repository root, then `npm run dev -w @atlas/api-gateway`. The gateway listens on port 3000 by default; set `PORT` to change it. `npm run build -w @atlas/api-gateway` generates the clients from the root proto module and compiles the app. `npm start -w @atlas/api-gateway` runs that build.

The dev command loads the root `.env` if present. See the [data layer guide](../../docs/data-layer.md) for local configuration and disposable provider tests.

### Auth configuration

| Variable                                       | Purpose                                                                                                                                                                         |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AUTH_GRPC_ADDRESS`                            | AuthService gRPC host and port. Defaults to `127.0.0.1:5001`.                                                                                                                   |
| `AUTH_ALLOWED_ORIGINS`                         | Comma-separated exact portal origins, without trailing slashes. Defaults to `http://localhost:5173` outside production and is required in production.                           |
| `AUTH_TLS_CA`, `AUTH_TLS_CERT`, `AUTH_TLS_KEY` | Paths to the PEM CA, client certificate and private key for AuthService mTLS. All three are required unless using literal loopback (`127.0.0.1` or `[::1]`) outside production. |
| `ATLAS_SESSION_STORE`                          | `memory` for a single replica, or `redis` for shared sessions. Defaults to `memory` outside production; production requires an explicit value.                                  |
| `ATLAS_SESSION_KEY_PREFIX`                     | Redis key namespace. Defaults to `atlas:sess:`; use the same prefix on every replica sharing sessions.                                                                          |
| `REDIS_URL`                                    | Required for `redis`. Use `rediss://` except for loopback. The gateway does not start if Redis is unavailable.                                                                  |

### Account endpoints

| Request                 | Result                                                                                                                                                                                                                                                                                              |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `POST /api/auth/login`  | Accepts an encrypted `{ email, password }` payload and a signed device proof. Requires an allowed `Origin` and `X-Atlas-Request: 1`. Returns `{ user, memberships, defaultTenantId }` and sets the session cookie.                                                                                  |
| `POST /api/auth/logout` | Requires the same CSRF headers and a fresh DPoP proof for an active session. Send no body. Clears the cookie, invalidates the local session and revokes the refresh family. A rejected proof still clears and revokes the session and returns 401. Upstream revocation is best effort on that path. |
| `GET /api/auth/session` | Returns `{ authenticated, expiresAt, version, memberships }` for an active session. Requires a fresh DPoP proof but no `X-Tenant-ID`. An inactive session returns `{ authenticated: false, expiresAt: null }`. The response is `Cache-Control: no-store`; polling doesn't extend the idle deadline. |
| `GET /api/me`           | Requires `X-Tenant-ID`, a session cookie and a fresh DPoP proof. Returns `{ user, memberships, tenantId, roles, permissions }`. Missing sessions get 401; missing or unauthorized tenant selectors get 403.                                                                                         |

Login, active session restore, and `/api/me` return `memberships: [{ tenantId, label }]` for the verified user. The gateway reads the list from AuthService on every successful request and doesn't log it. Revoked assignments and unadmitted tenants are omitted. A successful list may be empty; unavailable data returns 503 and an upstream deadline returns 504, never an empty substitute. Restore does not rotate the refresh token. `label` is additive for older portals. `logoUrl` is not returned yet. See the [rollout runbook](../../docs/account-auth.md#membership-rollout-runbook) before deploying the gateway.

The browser receives only `atlas_sid`, a Secure, HttpOnly, SameSite=Lax cookie. Sessions are server-side, expire after 30 minutes of inactivity or seven days total, or when the refresh token expires, whichever comes first. Only memory sessions are always lost on restart. Successful account requests to `/api/me` persist activity at most once a minute, so the idle deadline can be up to one minute earlier than 30 minutes after the most recent request. The gateway caches verified access JWTs per session, audience, token kind and tenant (where applicable), requiring the sole audience `auth-service` for AuthService reads. It rotates refresh tokens internally and never sends tokens to the browser. Auth RPCs use a two-second deadline. Membership mint and list share their own eight-call pool and circuit, leaving the general 32-call pool available for calls such as logout. Each circuit opens for ten seconds after five consecutive upstream failures.

If Auth rejects a refresh token, the gateway deletes the session and the triggering `/api/me` returns 401. If a refresh RPC ends with `UNAVAILABLE`, `DEADLINE_EXCEEDED`, `INTERNAL` or `UNKNOWN`, the gateway also deletes the session: Auth might already have rotated the token, so resending it could trigger reuse detection. The request that hit the upstream failure returns 503, 504 or 502 respectively (both `INTERNAL` and `UNKNOWN` map to 502). The browser may still carry the old cookie, but the next session check reports `authenticated: false`, and `/api/me` returns 401 until the user signs in again. A refresh rejected locally by the circuit breaker or bulkhead is not sent, so it returns 503 and releases its claim when the store is reachable. If ownership cannot be cleared after a store outage, the session fails closed once the claim expires.

Failed upstream sign-outs are retried every 15 seconds while the refresh token is valid. This per-replica retry queue holds at most 128 tasks in memory and is lost on restart; session deletion precedes the AuthService call. If the store cannot confirm deletion, the gateway rejects the request and retries the conditional delete before handing off to AuthService; the retry is lost if that replica stops. No more than 16 of the 32 gRPC slots can be occupied by sign-in calls.

See the [secure transport spec](docs/secure-transport.md) for device binding, encrypted login, public encryption key discovery and the same-origin proxy setup. This transport does not cover the GraphQL health route.

### Session store tests

Run `npm test -w @atlas/api-gateway`. The memory contract always runs. Set `ATLAS_TEST_REDIS_URL` (preferred) or `REDIS_URL` to run the same contract and the two-replica integration test on Redis. Without either variable, Redis tests are reported as skipped. Tests use and clean up an isolated key prefix.
