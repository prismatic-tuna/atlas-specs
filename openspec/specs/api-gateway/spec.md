# API Gateway Specification

## Purpose

Enforce public HTTP contracts and translate authorized calls to service operations.

## Normative rules

### Gateway runtime and session infrastructure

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

### Public REST API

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

### Gateway flags and tenant config routes

**Scope** — `apps/atlas-services/api-gateway/src/flags/` (`GET /api/flags`) and `src/tenant-config/` (`GET /api/tenant/config`, `GET /api/tenant/assets/:assetId`), their `openapi.yaml` entries and tests

**Prerequisites** — The api-gateway (Node 24, Fastify 5) with cookie sessions, device proofs, the request security pipeline and the JSON error shape; AuthService's `ExchangeFlagsToken` RPC returning a token for audience `atlas-feature-flag-service`; feature-flag-service RPCs `Evaluate`, `GetRevision`, `GetConfig` and `GetPublishedLogo` with the `EvaluationStatus` codes; the appearance validator from `@atlas/pure-utils/branding`

- **R-265-1** `GET /api/flags` and `GET /api/tenant/config` MUST require the session cookie, a valid device proof and `X-Tenant-ID` matching `^[a-z0-9-]{1,48}$`; no session → 401, a bad or unauthorised tenant → 403.
- **R-265-2** The gateway MUST obtain flag-service tokens only through `ExchangeFlagsToken`, keep separate cache capacity for them, never fall back to another exchange, never rotate or invalidate the browser session because of a flags exchange, and never return the token to the client.
- **R-265-3** `GET /api/flags` MUST return exactly `{ flags, degraded }`, where `flags` maps keys to `{ enabled, variant? }`, with `Cache-Control: private, no-store`. `EVALUATION_UNAVAILABLE` MUST return the defaults with `degraded: true`.
- **R-265-4** Flag statuses MUST map: invalid, wrong-audience or expired token → 401; identity mismatch or membership denied → 403; anything else → 503 `flags_unavailable`. The gateway MUST NOT retry RPCs.
- **R-265-5** Flag results MAY be cached per session and tenant for at most 15 seconds, never past the token or session expiry. Before serving a cached result the gateway MUST call `GetRevision` with the same checks and serve the hit only if the cache revision matches, then recheck the session version. A denied, timed-out or unverifiable probe MUST NOT serve the cached result. The cache revision MUST never be exposed over HTTP.
- **R-265-6** A full device-proof bucket for flag reads MUST reject new proofs with a retryable 503; duplicate proofs MUST stay denied.
- **R-265-7** `GET /api/tenant/config` MUST call `GetConfig`, check that schema is 1, the tenant id matches and the label is at most 4096 chars, validate the appearance, and project `{ schemaVersion, tenantId, label, locale, currency, timeZone?, branding, logo? }` where `logo` is `{ url, alt }`. A body over 4 KiB gzipped MUST be treated as unavailable.
- **R-265-8** The config response MUST carry `Cache-Control: private, no-cache` and a strong `ETag` (SHA-256 of the body) and answer a matching `If-None-Match` with 304, after confirming the session is still active.
- **R-265-9** `GET /api/tenant/assets/:assetId` MUST accept only `<64 hex>.png|webp|svg`, need no session, return 404 for unknown ids and 503 on failure with `no-store`, and serve a found asset (1 byte to 256 KiB) with its media type, `Cache-Control: public, max-age=31536000, immutable`, `X-Content-Type-Options: nosniff` and `Content-Security-Policy: sandbox; default-src 'none'`.
- **R-265-10** Deploy order MUST be: AuthService with `ExchangeFlagsToken`, then the flag service with `GetRevision`, then the gateway routes. Rollback MUST go in reverse order.

## Requirements

### Requirement: Gateway runtime and session infrastructure

The gateway MUST validate explicit production configuration before serving traffic.

The local rules R-200-1 through R-200-8 apply.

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

#### Scenario: Partial production configuration

- **WHEN** TLS and allowed origins are supplied but the required session store is missing
- **THEN** startup fails and identifies the missing setting without logging credentials.

### Requirement: Public REST API

Account routes MUST enforce session security and keep service tokens inside the gateway.

The local rules R-220-1 through R-220-8 apply.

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

#### Scenario: Successful login

- **WHEN** a user signs in with valid credentials
- **THEN** the browser receives the opaque session cookie and account details without any service token.

### Requirement: Gateway flags and tenant config routes

Gateway reads MUST enforce session and tenant checks ahead of private cache reuse and preserve the separate public asset contract. Public asset reads require no session. Device proof and session verification are separate checks.

The local rules R-265-1 through R-265-10 apply.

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

- **WHEN** a configuration validator matches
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

#### Scenario: Expired session with a matching validator

- **WHEN** a configuration request supplies a matching ETag after the session expires
- **THEN** the gateway rejects the session instead of returning 304.
