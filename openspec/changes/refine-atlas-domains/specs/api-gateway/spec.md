# Spec Delta

## MODIFIED Requirements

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
