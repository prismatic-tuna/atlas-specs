# Research: Public REST API (account endpoints and sessions)

Phase 0 output for [plan.md](./plan.md). Sources: the spec's Stack field and
Design section, the Atlas constitution, the gateway shell's published session
store contract (`SessionStore`: get / conditional create / compare-and-set
update / delete / per-session locks), and the existing gateway code that the
spec index says implementers may port from (`apps/api-gateway/src/auth/` in
this repository). That code is prior art only; the spec alone defines "done".
No network lookups were made; version-specific library details must be
confirmed against the pinned packages when the lockfile is regenerated on
hosted CI.

## R-1 What the routes receive from the request security pipeline

- **Decision**: Routes read exactly two values from the pipeline: the verified
  device thumbprint `jkt` and the decrypted body. Both are read through one
  adapter, `src/auth/context.ts` → `verifiedContext(request)`, which throws a
  500 `internal_error` if the pipeline did not run for the request. The plan
  assumes the pipeline decorates the request as `request.atlas = { jkt, body }`;
  if its owner names it differently, only `context.ts` changes.
- **Rationale**: R-220-2 requires every route to run behind the pipeline; the
  spec's Assumes field says the pipeline exposes `jkt`. A single adapter
  makes "pipeline did not run" fail closed (G-3) and keeps the coupling to one
  file.
- **Alternatives considered**: Verifying DPoP proofs inside the routes (as the
  existing gateway does) — rejected: proof verification is out of scope.
- **Open item O-2**: the spec's sequence diagram shows Login sending
  "credentials, device JWK, proof" to AuthService, but the pipeline is assumed
  to expose only `jkt` and the body. This plan's `AuthServiceClient.login`
  takes `jkt` only. If AuthService must re-check the proof or needs the full
  JWK, the pipeline must also expose them; the spec owner decides.

## R-2 The AuthService client interface

- **Decision**: Define `AuthServiceClient` (TypeScript interface) and
  `AuthServiceError` in `src/auth/auth-service.ts`, with the six operations the
  routes need: `login`, `refresh`, `exchangeToken`, `listMemberships`,
  `getAccount`, `logout`. Errors carry a closed `kind` union
  (`unauthenticated`, `invalid_credentials`, `locked`, `permission_denied`,
  `invalid_argument`, `resource_exhausted`, `unavailable`, `deadline`,
  `internal`, `unknown`). Tests use an in-process double
  (`src/auth/testing/auth-service-double.ts`) that implements refresh-token
  families with rotation and reuse detection, and fault injection per call.
  See [contracts/auth-service-client.md](./contracts/auth-service-client.md).
- **Rationale**: The spec's Context says routes call AuthService "through an
  interface" with an in-process double; the wire protocol is out of scope. No
  shipped artifact provides this interface yet, so the routes need it defined
  somewhere in the gateway.
- **Alternatives considered**: Depending on generated gRPC types — rejected,
  the wire protocol is out of scope and would pull `@grpc/grpc-js` in.
- **Open item O-1 (G-6)**: the spec _assumes_ the interface exists, yet no
  artifact delivers it, and a later network client is expected to implement
  "the gateway's AuthService client interface". This plan places the
  interface in `src/auth/` (inside **Delivers**) so the gateway owns it. The
  spec owner should confirm ownership.

## R-3 Session record and expiry (R-220-4)

- **Decision**: An `AccountSession` value is stored as the `data` of a
  gateway `SessionRecord`. Expiry is the earliest of
  `lastActivityAt + 30 min`, `createdAt + 7 days` and `refreshExpiresAt`,
  computed from an injectable clock on every read; an expired session is
  deleted and treated as absent (401). Every write sets the store TTL to that
  same instant, so the store drops records the gateway would reject anyway.
  Only `GET /api/me` updates `lastActivityAt`, and only when the stored value
  is at least 60 s old (compare-and-set; a version mismatch re-reads and skips,
  because another writer already persisted newer state).
- **Rationale**: Deriving expiry from stored fields makes the logic identical
  on Memory and Redis and testable with a fake clock (AC-220-2). The
  "at most once a minute" write means the idle deadline can be up to 60 s
  earlier than 30 min after the last request — accepted by the spec's wording.
- **Alternatives considered**: Sliding store TTL only (no stored
  `lastActivityAt`) — can't be tested deterministically on Redis and can't
  express the 7-day absolute cap; writing on every request — violates the
  once-a-minute rule.

## R-4 Serialised refresh and token exchange (R-220-6)

- **Decision**: `TokenBroker.accessToken(session, scope)` runs under the
  store's per-session lock (`acquireLock(id, 5 s)`), polled every 25 ms for up
  to 3 s; on timeout it fails with 503 `session_unavailable`. Under the lock it
  **re-reads** the record, returns a cached token if still valid for at least
  30 s, otherwise refreshes (user token) or exchanges (tenant token) using the
  re-read refresh/access token, then writes with compare-and-set. If the
  compare-and-set loses to a non-token write (activity touch), it re-reads and
  re-applies only the token fields (max 3 attempts). If the session was
  deleted meanwhile (logout), the newly issued refresh token is handed to the
  revocation queue and the request gets 401. The lock is released in
  `finally`.
  - Refresh outcome rules: `unauthenticated` / `permission_denied` → delete
    session, 401 `unauthenticated`. Ambiguous (`unavailable`, `deadline`,
    `internal`, `unknown`) → **delete session**, then 503 / 504 / 502 per
    R-220-8. Errors raised _before_ the call is sent (none in this feature,
    since breakers are out of scope) would not delete.
- **Rationale**: The re-read under the lock is what makes concurrent requests
  see the rotated token instead of reusing the old one; an ambiguous failure
  may already have rotated the token upstream, so resending it could trip
  reuse detection and revoke the family — deleting is the safe outcome.
- **Alternatives considered**: In-process mutex — fails with more than one
  replica on Redis; optimistic refresh without a lock — causes token reuse
  (AC-220-2 forbids it).

## R-5 Token cache shape

- **Decision**: The session holds the refresh token, its expiry, and a map of
  access tokens keyed `"<audience>:<kind>:<tenantId|->"` with
  `{ token, expiresAt }`. Tokens are never returned in responses, never logged
  (log redaction paths already cover `*.token`, `*.refreshToken`), and only
  ever leave the process towards AuthService.
- **Rationale**: R-220-3 "tokens never leave the gateway". Keyed cache allows
  per-tenant exchanged tokens. Token verification (JWKS) is not in scope.
- **Alternatives considered**: Separate token store — a second consistency
  domain with no benefit.

## R-6 Cookie

- **Decision**: `atlas_sid=<session id>; Path=/; HttpOnly; Secure;
SameSite=Lax; Max-Age=<seconds until the 7-day absolute expiry>`. Session id
  is the gateway's `generateSessionId()` (32 random bytes, base64url). Cookie
  parsing accepts exactly one `atlas_sid` matching `^[A-Za-z0-9_-]{43}$`;
  anything else is "no session". Logout and every "session gone" response
  send `atlas_sid=; Max-Age=0; Path=/; HttpOnly; Secure; SameSite=Lax`.
- **Rationale**: R-220-3 attributes; `Max-Age` lets "restore" survive a
  browser restart without outliving the server-side absolute cap. Duplicate
  cookies are rejected to avoid cookie-tossing ambiguity.
- **Alternatives considered**: Browser-session cookie without `Max-Age` —
  restore would fail after a browser restart; `__Host-` prefix — the spec
  fixes the name `atlas_sid`. Open item O-5 records the `Max-Age` choice.

## R-7 Device binding of the session

- **Decision**: The session stores the `jkt` from login. Every later request
  must present the same `jkt` (from the pipeline); a mismatch is 401
  `unauthenticated` and the session is **not** deleted (so a stolen cookie
  can't be used to log the victim out).
- **Rationale**: The design diagram says "device-bound session" and a stolen
  cookie must be useless from another device. The spec has no explicit
  requirement for this check; it is recorded as open item O-3.

## R-8 Response shapes the spec leaves open

- **Decision**:
  - `POST /api/auth/login` → `200 { user, memberships, defaultTenantId }`;
    `defaultTenantId` is the AuthService default when it is one of the
    memberships, else the first membership, else `null`.
  - `GET /api/auth/session` → `200 { user, memberships, defaultTenantId,
expiresAt }` from the session snapshot taken at login; no upstream call,
    no idle extension, no token refresh. No session → 401.
  - `GET /api/me` → `200 { user, memberships, tenantId, roles, permissions }`
    with live memberships.
  - `POST /api/auth/logout` → `204`, idempotent (no session → still 204).
- **Rationale**: The spec fixes only the login body. A browser client needs
  roles and permissions from the verified account, and a restore endpoint
  that does not depend on AuthService availability. `/api/me` stays the
  authoritative, live check. Open item O-4.
- **Alternatives considered**: Live memberships on restore (existing gateway)
  — needs a membership token and couples restore to AuthService availability;
  `200 { authenticated: false }` for no session — contradicts the spec ("or
  401").

## R-9 Error shape and codes (R-220-8)

- **Decision**: One error body `{ error: { code, message } }`, codes and
  messages fixed in [contracts/errors.md](./contracts/errors.md). One Fastify
  error handler scoped to the auth plugin maps `ApiError` and
  `AuthServiceError` to status + code; unknown errors become 500
  `internal_error` with no detail. Every response from these four routes —
  success and error — carries `Cache-Control: no-store`.
- **Rationale**: Fixed codes let clients branch without parsing messages; the
  pipeline uses the same shape for its own rejections.
- **Alternatives considered**: RFC 9457 problem+json — not the shape the spec
  requires.

## R-10 OpenAPI document and contract testing (R-220-1, AC-220-1)

- **Decision**: Hand-written `openapi.yaml` (OpenAPI 3.1.0,
  `info.version: 1.0.0`, server path `/api` per D-220-2) describing the four
  endpoints, the `atlas_sid` cookie security scheme, the `DPoP`,
  `X-Atlas-Request` and `X-Tenant-ID` headers, the login body as the
  plaintext the pipeline yields (with an `x-atlas-envelope: true` extension
  noting that the wire body is an envelope), all response schemas, required
  response headers, and the error schema. Contract tests:
  1. validate the document itself with `@seriousme/openapi-schema-validator`;
  2. validate every response produced by the route tests with Ajv 2020-12
     (`ajv/dist/2020` + `ajv-formats`) against the documented schema for its
     path, method, status and content type, plus documented headers;
  3. fail if any response status is produced that the document doesn't list,
     and fail if a documented (path, method, status) is never exercised.
     YAML is parsed with `yaml`. Request-validation schemas used at runtime live
     in `src/auth/schemas.ts`; a test asserts they equal the document's
     components (drift guard).
- **Rationale**: OpenAPI 3.1 uses JSON Schema 2020-12, which Ajv supports
  natively; coverage in both directions is what "every response" requires.
- **Alternatives considered**: Generating the document from Fastify route
  schemas (`@fastify/swagger`) — the spec makes the document the source;
  generating routes from the document — heavier tooling, not in the Stack.
- **Open item O-6**: the Stack lists no OpenAPI/YAML/JSON-schema packages;
  `yaml`, `ajv`, `ajv-formats` and `@seriousme/openapi-schema-validator` are
  added as exact-pinned dev dependencies (G-7), and adding them edits
  `package.json`, which is outside **Delivers**.
- **Open item O-7**: Goals say "every public endpoint", but the health and
  encryption-key endpoints belong to other parts of the gateway. This plan
  documents only the four account endpoints.

## R-11 Logout and the revocation queue (R-220-7)

- **Decision**: Logout: resolve the session (jkt must match) → `store.delete`
  → clear cookie → `authService.logout(refreshToken)`. If the delete fails
  (store unavailable) the response is 503 `session_unavailable` and AuthService
  is not called. If revocation fails with anything but `unauthenticated`, a
  `RevocationQueue` entry retries every 15 s until `refreshExpiresAt`. The
  queue is in-memory per replica, capacity 128, deduplicated by refresh
  token; when full, the new entry is dropped and a redacted warning is logged.
  Timers are `unref()`'d and cleared on server close. Logout always answers
  204 once the delete succeeded, whatever the upstream outcome.
- **Rationale**: Deleting first guarantees the browser session ends even if
  AuthService is down; the refresh token family still expires on its own.
  128 matches the existing gateway's bound.
- **Alternatives considered**: Durable queue in Redis — larger scope; the spec
  asks for a bounded queue only. Open item O-8 (entries lost on restart).

## R-12 Login over an existing session

- **Decision**: On successful login, if the request carries a valid
  `atlas_sid`, that old session is deleted and its refresh token is queued
  for revocation; a fresh session id is always issued.
- **Rationale**: Prevents session fixation and orphaned refresh families.

## R-13 Tests on Memory and Redis (AC-220-2) and end to end (AC-220-3)

- **Decision**: Session lifecycle tests are written once
  (`src/auth/testing/session-suite.ts`) and run against the Memory store and,
  when `ATLAS_TEST_REDIS_URL` is set, the Redis store with a unique key prefix
  per run. Expiry uses the injected clock (the gateway's expiry check runs on
  that clock regardless of the store's real TTL). Concurrency test: N parallel
  `/api/me` calls with an expired access token produce exactly one `refresh`
  call at the double, and the double's reuse detector never fires.
  AC-220-3: a Vitest integration file starts the real gateway on loopback
  with the pipeline, the Memory store and the AuthService double, and drives
  it with the real `@atlas/pure-utils/request/secure` client. That client
  needs IndexedDB, which Node 24 lacks, so the test installs `fake-indexeddb`
  (exact-pinned dev dependency, open item O-6).
- **Rationale**: Same suite on both stores is what AC-220-2 asks for. Node 24
  has Web Crypto, so only IndexedDB needs a stand-in.
- **Alternatives considered**: Browser-based E2E (Playwright) — heavier and
  not in the Stack.

## R-14 CI execution (G-1)

- **Decision**: All checks run on GitHub-hosted Actions in the gateway's
  existing job: `npm ci`, `npm test` with a Redis service container and
  `ATLAS_TEST_REDIS_URL` set, and the `@atlas/pure-utils` tarball present.
  No new workflow is created by this feature.
- **Rationale**: Constitution G-1 and repository instructions.
- **Open item O-9**: if the existing gateway job does not yet set
  `ATLAS_TEST_REDIS_URL` or provide the tarball, the Redis half of AC-220-2
  and AC-220-3 are skipped silently; the CI owner must confirm.

## R-15 Performance

- **Decision**: No numeric target (none in the spec). Bounded waits: lock wait
  3 s; AuthService deadlines are the client's concern.
