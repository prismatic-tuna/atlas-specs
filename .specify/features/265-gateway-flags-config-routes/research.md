# Research: api-gateway flags and tenant config routes

**Feature**: `265-gateway-flags-config-routes` | **Date**: 2026-12-14 | **Plan**: [plan.md](./plan.md)

The spec's Stack field and Design section fix the technology. Nothing in the
Technical Context was left as NEEDS CLARIFICATION. The items below are the
places where the spec leaves a design choice open; each is settled here so
that `/speckit-tasks` has a single answer.

---

## R1. Where the flag result cache and the flags tokens live

- **Decision**: Two separate stores.
  - **Flags token cache**: in-process, bounded LRU, used only for
    `ExchangeFlagsToken` results. It has its own capacity setting and shares no
    memory with any other token cache. It is keyed by
    `(sessionId, sessionVersion, tenantId)`. An entry is dropped at
    `min(token exp, session expiry) − skew`. Tokens are never written to Redis,
    logs or responses.
  - **Flag result cache**: Redis (node-redis 6 client) with a TTL in
    milliseconds. The key is `flags:v1:<sha256(sessionId)>:<tenantId>`. The value
    is `{ flags, cacheRevision, sessionVersion, expiresAt }`. The TTL is
    `min(15 000 ms, token exp − now, session expiry − now)`. No entry is written
    if that minimum is ≤ 0.
- **Rationale**: R-265-2 calls for separate capacity for flags tokens and
  forbids returning them to the client. Keeping bearer tokens in process memory
  means they never cross the network. Every gateway replica must see the same
  cached result, because the revision probe (R-265-5) is the thing that makes
  the cache safe. Hashing the session id keeps raw session identifiers out of
  Redis.
- **Alternatives considered**: Both caches in process. Rejected because replicas
  would disagree, though the probe still keeps that safe, and it is a weaker
  reason. Tokens in Redis. Rejected because bearer material would sit at rest
  in a shared store. A shared token cache with an extra audience key. Rejected
  because it breaks "separate cache capacity".

## R2. Cache-hit protocol (R-265-5, D-265-1)

- **Decision**: The order on each request is:
  1. Pipeline: session, device proof, tenant check.
  2. Get the flags token from the cache or from `ExchangeFlagsToken`.
  3. Look up the Redis entry.
  4. On a hit, call `GetRevision` with the same token and tenant:
     - `OK` and the revision equals `cacheRevision`: re-read the session
       version. If it equals the entry's `sessionVersion`, serve the hit.
       Otherwise delete the entry and go to step 5.
     - `OK` with a different revision: delete the entry and go to step 5.
     - A denial status: delete the entry and map it with the R-265-4 table
       (401 or 403).
     - Timeout, transport error, a malformed reply or any other status: delete
       the entry and return 503 `flags_unavailable`. `Evaluate` is not called.
  5. Call `Evaluate` once. Cache the result only when the status is `OK`.
- **Rationale**: This is the order D-265-1 asks for. A failed probe ends the
  request, so the gateway never sends a second RPC to make up for a failed one
  (R-265-4 "MUST NOT retry"). It also cannot serve stale data (fail closed,
  G-3). Degraded results are not cached, so recovery shows up on the next poll.
- **Alternatives considered**: Fall through to `Evaluate` when the probe fails.
  Rejected because it amounts to a retry against a struggling dependency. Serve
  stale data on probe timeout. Rejected by R-265-5.

## R3. `ExchangeFlagsToken` failure mapping

- **Decision**: `UNAUTHENTICATED` maps to 401. `PERMISSION_DENIED` maps to 403.
  Any other failure or a deadline maps to 503 `flags_unavailable`. There is no
  retry and no fallback exchange. The browser session is never rotated or
  invalidated, whatever the outcome.
- **Rationale**: This follows R-265-2 and R-265-4, and fails closed.
- **Alternatives considered**: Clear the session cookie on a 401 from the
  exchange. Rejected because R-265-2 forbids it.

## R4. `EvaluationStatus` → HTTP mapping and degraded defaults

- **Decision**:

  | Status class (flag-service enum)               | HTTP | Body                                                   |
  | ---------------------------------------------- | ---- | ------------------------------------------------------ |
  | `OK`                                           | 200  | `{ flags, degraded: false }`                           |
  | `EVALUATION_UNAVAILABLE`                       | 200  | `{ flags: <defaults from the reply>, degraded: true }` |
  | token invalid / wrong audience / expired       | 401  | JSON error shape                                       |
  | identity mismatch / membership denied          | 403  | JSON error shape                                       |
  | anything else, including unknown future values | 503  | JSON error, code `flags_unavailable`                   |

  The `EvaluationStatus` enum belongs to feature-flag-service. The exact
  identifiers are taken from its published proto. The mapping is a single
  exhaustive `switch` with a `default` branch that returns 503.

- **Defaults**: The defaults are the flag values that feature-flag-service
  returns with `EVALUATION_UNAVAILABLE`. The gateway keeps no flag catalog of
  its own (G-6). If that reply has no usable flag map, it counts as "anything
  else" and returns 503.
- **Rationale**: This follows R-265-3, R-265-4 and G-6. Unknown values fail
  closed.

## R5. Token and session expiry inputs

- **Decision**: jose 6 `decodeJwt` reads `exp` from the exchanged token, to bound
  the cache TTL only. The gateway does not verify the token: the flag service is
  the verifier. Session expiry and version come from the existing session
  pipeline.
- **Alternatives considered**: Trust a TTL sent alongside the token by
  AuthService. Use that value only if the RPC returns one, and always take the
  smaller of the two.

## R6. Device-proof bucket for flag reads (R-265-6)

- **Decision**: Reuse the existing device-proof replay store, with a dedicated
  bucket (namespace) for `GET /api/flags`. When the bucket is full, the request
  gets 503 with `Retry-After: 1` and error code `proof_capacity`. A duplicate
  proof keeps its existing denial and is never turned into a 503.
- **Rationale**: The portal polls, so flag reads must not use up proof capacity
  needed by other routes. A retryable 503 says "try later" without accepting a
  proof that was not recorded.

## R7. Tenant config projection and 4 KiB gzip budget (R-265-7)

- **Decision**: `projection.ts` exposes a pure function
  `projectTenantConfig(reply, expectedTenantId)`. It returns
  `{ ok: true, body: string, etag: string }` or `{ ok: false, reason }`. The
  function:
  1. Checks that `schemaVersion === 1`, that `tenantId === expectedTenantId`
     and that `label.length ≤ 4096` (UTF-16 code units, as JS measures).
  2. Runs `validateAppearance` from `@atlas/pure-utils/branding` on the
     branding.
  3. Builds the object in a fixed key order:
     `{ schemaVersion, tenantId, label, locale, currency, timeZone?, branding, logo? }`.
     Optional keys are left out, not set to null. `logo` is
     `{ url: "/api/tenant/assets/<hash>.<ext>", alt }`.
  4. Serializes it with `JSON.stringify`, then runs `zlib.gzipSync` at the
     default level. If the gzipped size is over 4096 bytes, it returns
     `over_budget`.
  5. Sets `etag = '"' + sha256(bodyUtf8).base64url + '"'`.

  Any failure becomes 503 `tenant_config_unavailable`.

- **Rationale**: A pure function is easy to test and to publish (R-265-11). A
  fixed key order makes the ETag deterministic. The gzip default level matches
  what a typical server sends.
- **Alternatives considered**: Measure the raw size. Rejected because the spec
  says gzipped. Use a weak ETag. Rejected by R-265-8.

## R8. ETag / 304 handling (R-265-8)

- **Decision**: The route always calls `GetConfig`, so freshness comes from the
  owning service. It projects the reply and computes the ETag. If
  `If-None-Match` contains the strong ETag or `*` (comma-separated list, and
  `W/` entries never match), the route re-checks the session's active state and
  version, then sends 304 with the `ETag` and `Cache-Control` headers and no
  body. If that check fails, it sends 401 and no 304.
- **Alternatives considered**: Cache config in the gateway. Rejected because it
  adds invalidation logic and the spec does not ask for it.

## R9. Asset route (R-265-9, D-265-2)

- **Decision**:
  - The id must match `^[0-9a-f]{64}\.(png|webp|svg)$` (lowercase hex only, the
    canonical content hash). Anything else gets 404 with `no-store`, and no RPC
    is made.
  - Media types are `image/png`, `image/webp` and `image/svg+xml`, taken from the
    extension. If `GetPublishedLogo` returns a different media type, the gateway
    treats it as a failure and returns 503.
  - Size outside 1 B to 256 KiB is a failure and returns 503 `no-store`.
  - SHA-256 of the bytes must equal the id hash. A mismatch returns 503. This is
    defence in depth for the `immutable` caching.
  - The route is registered outside the session, device-proof and tenant
    pipeline, but it still gets the gateway's standard security headers.
- **Rationale**: Content addressing makes year-long immutable caching safe only
  if the bytes really match the hash.

## R10. Package export `./tenant-config` (R-265-11, G-6)

- **Decision**: `src/tenant-config/index.ts` re-exports `projectTenantConfig`,
  its types and `validateAppearance`. `package.json` `exports` gets
  `"./tenant-config": { "types": "./dist/tenant-config/index.d.ts", "default": "./dist/tenant-config/index.js" }`.
  The entry point does not import Fastify or gRPC. Other projects must use this
  export, not deep imports.
- **Rationale**: One owner, one published contract (G-6).

## R11. RPC deadlines and configuration

- **Decision**: Each RPC gets an explicit deadline read from validated config:
  `exchange`, `evaluate`, `revision`, `config`, `asset`. The probe deadline
  should be the shortest. The cache TTL ceiling (≤ 15 s), the token-cache
  capacity and the Redis URL are required config. A missing or invalid value
  fails startup (G-3). Concrete values belong to deploy configuration, not this
  plan.

## R12. Testing approach

- **Decision**: Vitest 5 with Fastify `inject()`. gRPC clients are faked behind
  small interfaces. Redis is an in-memory fake that has the same TTL semantics.
  The OpenAPI contract tests check responses against `openapi.yaml` using the
  gateway's existing contract-test harness, with no new dependency. All of this
  runs with `npm test` on GitHub-hosted Actions only (G-1).
