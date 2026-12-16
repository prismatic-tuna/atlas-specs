# API Gateway Specification

## Purpose

Enforce public HTTP contracts and translate authorized calls to service operations.

## Contract

### Rules 200

**Gateway runtime and session infrastructure** · [Acceptance](#requirement-200-gateway-runtime-and-session-infrastructure)

**Scope** — `apps/atlas-services/api-gateway/` (standalone npm project)

**Prerequisites** — `@atlas/pure-utils` available as a packed tarball (for `./branding`)

- **R-200-1** The gateway MUST be a standalone npm project (own `package.json` and `package-lock.json`) on Node 24 with Fastify 5, TypeScript strict mode and ESM.
- **R-200-2** Configuration MUST come from environment variables, validated at startup into a typed object. Invalid or missing required values MUST stop startup with a message naming the variable, never the value.
- **R-200-3** In production (`NODE_ENV=production`) the gateway MUST require explicit `ATLAS_SESSION_STORE`, `AUTH_ALLOWED_ORIGINS` and TLS settings for every non-loopback upstream; defaults apply only outside production.
- **R-200-4** `GET /healthz` MUST return `{ "status": "ok" }` without touching dependencies. A separate readiness check MUST fail while the session store is unreachable.
- **R-200-5** The session store interface MUST support get, conditional create, compare-and-set update, delete, and per-session locks with expiry. Memory and Redis MUST pass one shared contract test suite.
- **R-200-6** Redis MUST use `rediss://` except on loopback and a configurable key prefix (default `atlas:sess:`). The gateway MUST NOT start if Redis is configured but unavailable.
- **R-200-7** The gateway MUST hold an RSA-OAEP-256 encryption key pair through a key-provider interface (development: generated or loaded from a PEM path; production: a secret mount), with current and previous keys for rotation.
- **R-200-8** Logs MUST be structured JSON and MUST NOT contain cookies, tokens, proofs, request bodies or membership lists.
- **R-200-9** The gateway MUST serve `GET /readyz` separately from liveness. Return 503 if a required dependency is unavailable. A readiness result MUST identify its profile without exposing customer data.
- **REQ-WIRE-003** The gateway SHALL expose local health through `GET /healthz` and the GraphQL health query independently of authentication and encryption configuration. Neither check SHALL require upstream readiness.

### Rules 220

**Public REST API** · [Acceptance](#requirement-220-public-rest-api)

**Scope** — `api-gateway/src/auth/`, `api-gateway/openapi.yaml`

**Prerequisites** — The api-gateway shell with its session store; a request pipeline that verifies device proofs and decrypts bodies, exposing the device `jkt`; an AuthService client interface

- **R-220-1** The API MUST be described in `openapi.yaml` (OpenAPI 3.1) and the implementation MUST be tested against it.
- **R-220-2** Endpoints: `POST /api/auth/login`, `GET /api/auth/session`, `GET /api/me`, `POST /api/auth/logout`. Every one MUST run behind the request security pipeline.
- **R-220-3** Login MUST set `atlas_sid` (random, opaque, `HttpOnly; Secure; SameSite=Lax; Path=/`) and return `{ user, memberships, defaultTenantId }`. Tokens never leave the gateway.
- **R-220-4** Sessions MUST expire at the earliest of 30 minutes idle, seven days absolute, or refresh-token expiry. Only `GET /api/me` extends idle time, persisted at most once a minute.
- **R-220-5** `GET /api/me` MUST require `X-Tenant-ID` and check it against the user's live memberships; missing session → 401, missing or unauthorised tenant → 403.
- **R-220-6** Refresh and token exchange MUST be serialised per session under one lock, re-reading the current token under the lock. An ambiguous refresh failure (unavailable, deadline, internal, unknown) MUST delete the session.
- **R-220-7** Logout MUST delete the session before revoking upstream; failed upstream revocations retry every 15 seconds while the refresh token is valid (bounded queue).
- **R-220-8** Errors MUST use one JSON shape `{ error: { code, message } }` with fixed codes; upstream unavailable → 503, deadline → 504, internal → 502. Responses carrying account data MUST be `Cache-Control: no-store`.
- **R-220-9** With no candidate cookie, session status MUST return 200 with authentication false and null expiry. With a bound session it MUST return authentication state, ISO expiry, version and fresh summaries without a tenant selector. Logout with no candidate and valid CSRF headers clears the cookie and returns 204.
- **R-220-10** The gateway MUST strip caller identity headers. On `/api/me`, bind user and tenant to the fresh result, cap permission reuse at the earlier of 60 seconds and token expiry, then recheck session activity before returning the account.
- **REQ-ACCESS-001** The gateway SHALL check fresh admitted membership before tenant exchange for `/api/me` and return HTTP 403 when the requested tenant is absent. Membership summaries SHALL omit missing registry entries.
- **REQ-AUTH-002** After protected login, the gateway SHALL persist the session and resolve current membership summaries before returning a session cookie and account data. It SHALL keep refresh material out of the browser response and select only an admitted default tenant or an empty selection.
- **REQ-AUTH-003** The gateway SHALL accept a valid bound, bodyless logout with CSRF protection without requiring tenant selection or a membership lookup. Successful removal SHALL invalidate the session and return HTTP 204.

### Rules 265

**Gateway flags and tenant config routes** · [Acceptance](#requirement-265-gateway-flags-and-tenant-config-routes)

**Scope** — `apps/atlas-services/api-gateway/src/flags/` (`GET /api/flags`) and `src/tenant-config/` (`GET /api/tenant/config`, `GET /api/tenant/assets/:assetId`), their `openapi.yaml` entries and tests

**Prerequisites** — The api-gateway (Node 24, Fastify 5) with cookie sessions, device proofs, the request security pipeline and the JSON error shape; AuthService's `ExchangeFlagsToken` RPC returning a token for audience `atlas-feature-flag-service`; feature-flag-service RPCs `Evaluate`, `GetRevision`, `GetConfig` and `GetPublishedLogo` with the `EvaluationStatus` codes; the appearance validator from `@atlas/pure-utils/branding`

- **R-265-1** `GET /api/flags` and `GET /api/tenant/config` MUST require the session cookie, a valid device proof and `X-Tenant-ID` matching `^[a-z0-9-]{1,48}$`; no session → 401, a bad or unauthorised tenant → 403.
- **R-265-2** The gateway MUST obtain flag-service tokens only through `ExchangeFlagsToken`, keep separate cache capacity for them, never fall back to another exchange, never rotate or invalidate the browser session because of a flags exchange, and never return the token to the client.
- **R-265-3** `GET /api/flags` MUST return exactly `{ flags, degraded }`, where `flags` maps keys to `{ enabled, variant? }`, with `Cache-Control: private, no-store`. `EVALUATION_UNAVAILABLE` MUST return the defaults with `degraded: true`.
- **R-265-4** Flag statuses MUST map: invalid, wrong-audience or expired token → 401; identity mismatch or membership denied → 403; evaluation unavailable → 200 degraded with no cached result; remaining failures → 503 `flags_unavailable`. The gateway MUST NOT retry RPCs.
- **R-265-5** Flag results MAY be cached per session and tenant for at most 15 seconds, never past the token or session expiry. Before serving a cached result the gateway MUST call `GetRevision` with the same checks and serve the hit only if the cache revision matches, then recheck the session version. A denied, timed-out or unverifiable probe MUST NOT serve the cached result. The cache revision MUST never be exposed over HTTP.
- **R-265-6** A full device-proof bucket for flag reads MUST reject new proofs with a retryable 503; duplicate proofs MUST stay denied.
- **R-265-7** `GET /api/tenant/config` MUST call `GetConfig`, check that schema is 1, the tenant id matches and the label is at most 4096 chars, validate the appearance, and project `{ schemaVersion, tenantId, label, locale, currency, timeZone?, branding, logo? }` where `logo` is `{ url, alt }`. A body over 4 KiB gzipped MUST be treated as unavailable.
- **R-265-8** The config response MUST carry `Cache-Control: private, no-cache` and a strong `ETag` (SHA-256 of the body) and answer a matching `If-None-Match` with 304, after confirming the session is still active.
- **R-265-9** `GET /api/tenant/assets/:assetId` MUST accept only `<64 hex>.png|webp|svg`, need no session, return 404 for unknown ids and 503 on failure with `no-store`, and serve a found asset (1 byte to 256 KiB) with its media type, `Cache-Control: public, max-age=31536000, immutable`, `X-Content-Type-Options: nosniff` and `Content-Security-Policy: sandbox; default-src 'none'`.
- **R-265-10** Deploy order MUST be: AuthService with `ExchangeFlagsToken`, then the flag service with `GetRevision`, then the gateway routes. Rollback MUST go in reverse order.
- **R-265-11** A published asset MUST be readable by a direct browser image request without custom headers. Malformed, unknown or unreferenced digests return 404 with no-store. Never attach private tenant data. Removing the last reference only withdraws origin availability.
- **REQ-TENANT-002** The gateway SHALL check session activity before applying configuration cache conditions. A matching weak ETag for unchanged authorized content SHALL yield HTTP 304 with the current ETag.
- **REQ-TENANT-004** The origin SHALL deliver only referenced published assets with a positive payload size of at most 256 KiB. For an unreferenced asset it SHALL map NotFound to HTTP 404 with no-store.

## Requirements

### Requirement: 200 Gateway runtime and session infrastructure

The gateway MUST validate explicit production configuration before serving traffic.

Apply [the Gateway runtime and session infrastructure rules](#rules-200).

#### Scenario: AC-200-1 — The gateway is compiled and linted

- **WHEN** the gateway is compiled and linted
- **THEN** Typecheck, lint and unit tests pass.

_Verification_ — `npm ci && npm test` in `apps/atlas-services/api-gateway/`

#### Scenario: AC-200-2 — A session store implements the contract

- **WHEN** a session store implements the contract
- **THEN** The session store contract passes on Memory, and on Redis using a Redis service container.

_Verification_ — `npm test` with `ATLAS_TEST_REDIS_URL` set to a disposable Redis

#### Scenario: AC-200-3 — Startup configuration is invalid

- **WHEN** startup configuration is invalid
- **THEN** Startup fails with a clear message for each missing production variable (table-driven test).

_Verification_ — unit tests

#### Scenario: AC-200-4 — A request contains sensitive data

- **WHEN** a request contains sensitive data
- **THEN** A log-redaction test confirms no secret field appears in logs.

_Verification_ — unit tests

#### Scenario: EX-200-1 — Partial production configuration

- **WHEN** TLS and allowed origins are supplied but the required session store is missing
- **THEN** startup fails and identifies the missing setting without logging credentials.

#### Scenario: REQ-WIRE-003 — Report gateway liveness

- **GIVEN** a server built without auth or a keyring
- **WHEN** GET /healthz and POST /graphql with { health } succeed
- **THEN** both return 200 with status ok and data.health ok respectively.

#### Scenario: AC-200-5 — Store failure does not trigger a restart loop

- **GIVEN** a running gateway whose required session store becomes unreachable
- **WHEN** an operator probes health and readiness
- **THEN** `/healthz` still returns 200 and `/readyz` returns 503 with the active profile and no account details.

### Requirement: 220 Public REST API

Account routes MUST enforce session security and keep service tokens inside the gateway.

Apply [the Public REST API rules](#rules-220).

#### Scenario: AC-220-1 — A public endpoint responds

- **WHEN** a public endpoint responds
- **THEN** Contract tests validate every response against `openapi.yaml`.

_Verification_ — `npm test` in `apps/atlas-services/api-gateway/`

#### Scenario: AC-220-2 — Sessions expire or refresh concurrently

- **WHEN** sessions expire or refresh concurrently
- **THEN** Idle, absolute and refresh expiry are enforced, concurrent refresh never reuses a token, and an ambiguous refresh deletes the session.

_Verification_ — tests on Memory and Redis

#### Scenario: AC-220-3 — The secure client completes an account flow

- **WHEN** the secure client completes an account flow
- **THEN** the real `@atlas/pure-utils/request/secure` client logs in, reads `/api/me` and logs out against the running gateway.

_Verification_ — integration test in `apps/atlas-services/api-gateway/`

#### Scenario: AC-220-4 — An account response sets cookies

- **WHEN** an account response sets cookies
- **THEN** No account response is cacheable; cookie attributes match R-220-3.

_Verification_ — route tests

#### Scenario: EX-220-1 — Successful login

- **WHEN** a user signs in with valid credentials
- **THEN** the browser receives the opaque session cookie and account details without any service token.

#### Scenario: REQ-ACCESS-001 — Resolve a member’s tenant access

- **GIVEN** a bound session and tenant outside the fresh list
- **WHEN** the member requests /api/me
- **THEN** the gateway returns 403 without tenant exchange.

#### Scenario: REQ-AUTH-002 — Establish a device-bound session

- **GIVEN** a valid protected sign-in
- **WHEN** session creation and membership lookup succeed
- **THEN** the response sets a cookie and returns account data without refresh material.

#### Scenario: REQ-AUTH-003 — Restore or end a session

- **GIVEN** a valid active session
- **WHEN** a bound bodyless logout passes CSRF
- **THEN** the gateway returns 204 and the removed session no longer authenticates.

#### Scenario: AC-SESSION-EMPTY — New browser

- **WHEN** a browser with no cookie requests session status
- **THEN** the response is 200 with authentication false and a null expiry.

#### Scenario: AC-220-EMPTY — Account without tenants

- **GIVEN** a valid login and an empty admitted membership list
- **WHEN** the browser obtains a session and requests an arbitrary tenant
- **THEN** login returns an empty membership array and empty default tenant ID, the tenant request fails with 403 and the session can still log out.

### Requirement: 265 Gateway flags and tenant config routes

Gateway reads MUST enforce session and tenant checks ahead of private cache reuse and preserve the separate public asset contract. Public asset reads require no session. Require device proof for both private reads.

Apply [the Gateway flags and tenant config routes rules](#rules-265).

#### Scenario: AC-265-1 — Evaluation returns a status

- **WHEN** evaluation returns a status
- **THEN** Each `EvaluationStatus` maps to its HTTP status and body.

_Verification_ — `npm test` in `apps/atlas-services/api-gateway/`

#### Scenario: AC-265-2 — A cached result is considered

- **WHEN** a cached result is considered
- **THEN** A cached flag result is served only after a matching `GetRevision`; a denied or failed probe never serves it.

_Verification_ — route tests

#### Scenario: AC-265-3 — The gateway responds to a flag read

- **WHEN** the gateway responds to a flag read
- **THEN** Flag responses always carry `private, no-store` and never contain a revision.

_Verification_ — route tests

#### Scenario: AC-265-4 — A configuration validator matches

- **WHEN** the active authorized session supplies a matching configuration validator
- **THEN** Config returns 304 for a matching ETag and rejects an over-budget body.

_Verification_ — route tests

#### Scenario: AC-265-5 — An asset identifier is supplied

- **WHEN** an asset identifier is supplied
- **THEN** Asset ids that are not 64 hex plus a known extension return 404; served assets carry the immutable cache and sandbox headers.

_Verification_ — route tests

#### Scenario: AC-265-6 — Public routes undergo contract testing

- **WHEN** public routes undergo contract testing
- **THEN** The routes match `openapi.yaml`.

_Verification_ — OpenAPI contract tests

#### Scenario: EX-265-1 — Expired session with a matching validator

- **WHEN** a configuration request supplies a matching ETag after the session expires
- **THEN** the gateway rejects the session instead of returning 304.

#### Scenario: REQ-TENANT-002 — Reauthorize tenant configuration before conditional delivery

- **GIVEN** an authorized request and an unchanged configuration
- **WHEN** If-None-Match carries the matching weak tag
- **THEN** the gateway returns 304 with the current ETag.

#### Scenario: REQ-TENANT-004 — Deliver valid referenced media by public asset ID

- **GIVEN** a syntactically valid asset ID with zero references
- **WHEN** a reader fetches it from the origin
- **THEN** the gateway maps RPC NotFound to HTTP 404 with no-store.

#### Scenario: AC-MEDIA-PUBLIC — Public image load

- **WHEN** a clean browser loads a referenced digest without a cookie or DPoP
- **THEN** the origin returns only the image with immutable caching and sandbox headers.

### Requirement: REV-1 Atomic handoff

Persistent logout SHALL atomically remove the local session and retain protected, expiry-bounded revocation work before acknowledging successful removal. A failed handoff SHALL NOT produce a success response.

#### Scenario: AC-REV1-1 — Storage cannot accept work

- **GIVEN** a persistent store at its approved work limit
- **WHEN** the removal and handoff cannot commit
- **THEN** the gateway reports failure and does not silently drop accepted work.

### Requirement: REV-2 Restart recovery

A recovery worker SHALL claim outstanding work with expiring ownership, retry at the established 15-second interval within credential validity and treat an already revoked credential as terminal.

#### Scenario: AC-REV2-1 — Restart during remote failure

- **GIVEN** an acknowledged removal with pending work and a still-valid credential
- **WHEN** a replacement worker acquires the expired claim and Auth reports the credential is already revoked
- **THEN** the worker completes that item without restoring the session or affecting another family.
