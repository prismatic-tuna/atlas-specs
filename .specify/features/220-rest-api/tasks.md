---
description: "Task list for the public REST API (account endpoints and sessions)"
---

# Tasks: Public REST API (account endpoints and sessions)

**Input**: Design documents from `.specify/features/220-rest-api/` (`spec.md` is a read-only symlink to the approved spec)

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/ (`http-api.md`, `errors.md`, `auth-service-client.md`, `pipeline-context.md`), quickstart.md

**Tests**: Included. The spec requires them: AC-220-1 (contract tests against `openapi.yaml`), AC-220-2 (session tests on Memory and Redis), AC-220-3 (end-to-end with the real client), AC-220-4 (route tests for caching and cookie attributes).

**User stories**: The spec has no user stories. The three below come from its Goals ("session lifecycle: login, restore, refresh, tenant selection, logout") and Requirements; priorities follow the lifecycle order. The OpenAPI document (first Goal) is built incrementally: each story adds its paths, and the Polish phase closes the coverage check.

**Execution rule (G-1, repository instructions)**: every install, build, lint, typecheck and test in this list runs on **GitHub-hosted Actions runners only** — never on local compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue the work or escalate.

**Open items carried from plan.md** (none blocks writing code):

- **O-1**: ownership of the `AuthServiceClient` interface (T005).
- **O-2**: login forwards only `jkt` to AuthService (T005, T020).
- **O-3**: `jkt` match on every request (T011).
- **O-4**: response bodies of `/api/auth/session` and `/api/me` (T016, T026).
- **O-5**: cookie `Max-Age` (T008).
- **O-6**: dev dependencies and edits to `package.json`, `src/server.ts`, `src/main.ts` outside **Delivers** (T001, T002, T039).
- **O-7**: only the four account endpoints are documented (T013).
- **O-8**: in-memory revocation queue (T031).
- **O-9**: hosted job must set `ATLAS_TEST_REDIS_URL` and stage the `@atlas/pure-utils` tarball (T042).
- **O-10**: error code table (T006).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: Which user story this task belongs to (US1–US3)
- `GW/` means `apps/atlas-services/api-gateway/`; `AUTH/` means `apps/atlas-services/api-gateway/src/auth/`. Paths are relative to the repository root.

## Path Conventions

Routes added to the existing standalone gateway project. Source and co-located tests in `AUTH/`; test-only helpers in `AUTH/testing/`; the API description at `GW/openapi.yaml` (plan.md → Project Structure). Port source for reference only: `apps/api-gateway/src/auth/` (its error shape differs, see plan.md).

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Dev dependencies and build exclusions for the new module (G-7)

- [ ] T001 Add exact-pinned dev dependencies `yaml`, `ajv` (8.x, using `ajv/dist/2020`), `ajv-formats`, `@seriousme/openapi-schema-validator` and `fake-indexeddb` to `apps/atlas-services/api-gateway/package.json` (research R-10, R-13; O-6 — file is outside **Delivers**, record it in the PR description). Do not add any gRPC package
- [ ] T002 Exclude `src/auth/testing/**` and `src/auth/**/*.test.ts` from `apps/atlas-services/api-gateway/tsconfig.build.json` so test helpers never ship (O-6)
- [ ] T003 Regenerate and commit `apps/atlas-services/api-gateway/package-lock.json` on a GitHub-hosted Actions run (`npm install --package-lock-only`, Node 24). Never on local compute (G-1, G-7). Depends on T001

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Types, error handling, pipeline adapter, cookie, session model, the OpenAPI skeleton and the test harness that all stories share

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T004 [P] Create `apps/atlas-services/api-gateway/src/auth/session-model.ts`: the constants table in data-model.md (`IDLE_TIMEOUT_MS`, `ABSOLUTE_TIMEOUT_MS`, `ACTIVITY_WRITE_INTERVAL_MS`, `TOKEN_MIN_REMAINING_MS`, lock and revocation constants); types `AccountSession` with fields per `data-model.md` → `AccountSession.userId`, `AccountSession.jkt`, `AccountSession.user`, `AccountSession.memberships`, `AccountSession.defaultTenantId`, `AccountSession.createdAt`, `AccountSession.lastActivityAt`, `AccountSession.refreshToken`, `AccountSession.refreshExpiresAt`, `AccountSession.accessTokens`; `CachedToken` per `data-model.md` → `CachedToken.token`, `CachedToken.expiresAt`; `TokenScope` per `data-model.md` → `TokenScope.audience`, `TokenScope.kind`, `TokenScope.tenantId`; and pure functions `expiryOf(session)` (the derived `expiresAt` rule), `isExpired(session, now)`, `ttlMs(session, now)`, `scopeKey(scope)`, `usableToken(cached, now)`, `chooseDefaultTenant(memberships, upstreamDefault)` (rule of `data-model.md` → `AccountSession.defaultTenantId`)
- [ ] T005 [P] Create `apps/atlas-services/api-gateway/src/auth/auth-service.ts` exactly as contracts/auth-service-client.md: `ClientInfo`, `TokenGrant`, `RefreshGrant`, `LoginResult`, `Account`, `AuthServiceClient`, `AuthServiceErrorKind`, `AuthServiceError`, plus `User` and `Membership` types per `data-model.md` → `User.id`, `User.email`, `User.displayName`, `Membership.tenantId`, `Membership.label`, and `Account` per `data-model.md` → `Account.user`, `Account.roles`, `Account.permissions`. Export `toAuthServiceError(unknown)` that turns any other rejection into kind `unknown` without copying its message (O-1, O-2)
- [ ] T006 [P] Create `apps/atlas-services/api-gateway/src/auth/errors.ts`: the code/status/message table in contracts/errors.md as a frozen map; `ApiError(code)`; `mapAuthServiceError(error, operation)` implementing the per-operation mapping table (`login`, `refresh`, `exchange`, `read`); `sendError(reply, code)` producing `{ error: { code, message } }`; and `authErrorHandler` (Fastify error handler) that maps `ApiError`, `AuthServiceError`, store errors (`SessionStoreUnavailableError` → `session_unavailable`) and anything else (→ `internal_error`, logged redacted, no detail in the body) (R-220-8, O-10)
- [ ] T007 [P] Create `apps/atlas-services/api-gateway/src/auth/context.ts` per contracts/pipeline-context.md: `VerifiedContext`, `verifiedContext(request)` (throws `ApiError('internal_error')` when `request.atlas` is absent or `jkt` is not 43 base64url chars) and `assertPipelinePresent(app)` (R-220-2, G-3)
- [ ] T008 [P] Create `apps/atlas-services/api-gateway/src/auth/cookie.ts`: `readSessionId(request)` (exactly one `atlas_sid`, value `^[A-Za-z0-9_-]{43}$`, else `undefined`), `setSessionCookie(reply, id, maxAgeSeconds)` and `clearSessionCookie(reply)` with the attributes in research R-6 (R-220-3, O-5)
- [ ] T009 [P] Create `apps/atlas-services/api-gateway/src/auth/schemas.ts`: Fastify/JSON-Schema objects for `LoginRequest` per `data-model.md` → `LoginRequest.email`, `LoginRequest.password` (with `additionalProperties: false`) and the `X-Tenant-ID` pattern per `data-model.md` → `TenantSelector.X-Tenant-ID header`
- [ ] T010 Create `apps/atlas-services/api-gateway/src/auth/session-lock.ts`: `withSessionLock(store, sessionId, fn, { clock })` using the gateway `SessionStore.acquireLock` with `LOCK_TTL_MS`, polling every `LOCK_POLL_MS` up to `LOCK_WAIT_MS`, then `ApiError('session_unavailable')`; release in `finally` (research R-4). Depends on T004, T006
- [ ] T011 Create `apps/atlas-services/api-gateway/src/auth/sessions.ts` → `SessionManager` with `create(loginResult, jkt, now)` (new id via the gateway's `generateSessionId()`, `store.create` with `ttlMs`), `resolve(request, jkt)` (cookie → `store.get` → expired? delete + 401 with cookie cleared → `jkt` mismatch? 401, keep session (research R-7, O-3)), `remove(id)` and `updateWithRetry(id, mutate)` (compare-and-set, re-read and re-apply on `SessionVersionMismatchError`, max 3 attempts, `SessionNotFoundError` → 401). Every write uses `ttlMs(session, now)` from T004. Depends on T004, T006, T008
- [ ] T012 Create `apps/atlas-services/api-gateway/src/auth/index.ts` → `registerAuthRoutes(app, { store, authService, clock, revocations? })` as a Fastify plugin: calls `assertPipelinePresent`, adds an `onSend` hook setting `Cache-Control: no-store` on every response in its scope, sets `authErrorHandler`, and registers route modules as they are added by the stories (R-220-2, R-220-8). Depends on T006, T007
- [ ] T013 [P] Create `apps/atlas-services/api-gateway/openapi.yaml` skeleton: `openapi: 3.1.0`, `info.version: 1.0.0` (D-220-2), `servers: [{ url: / }]`, security scheme `atlasSession` (cookie `atlas_sid`), reusable parameters `DPoP`, `XAtlasRequest`, `XTenantId`, header `CacheControlNoStore`, and component schemas `User`, `Membership`, `LoginRequest`, `Error` (code enum = every code in contracts/errors.md) matching data-model.md. Paths are added per story (R-220-1, O-7)
- [ ] T014 Create test helpers in `apps/atlas-services/api-gateway/src/auth/testing/`: `openapi.ts` (load `GW/openapi.yaml` with `yaml`, validate it with `@seriousme/openapi-schema-validator`, `assertResponse(method, path, response)` using Ajv 2020 + `ajv-formats` that fails on undocumented status, schema mismatch or missing documented header, and a coverage tracker reporting documented (path, method, status) never seen); `pipeline-stub.ts` (plugin decorating `hasRequestSecurityPipeline`, setting `request.atlas` from test-controlled `jkt`/body, counting invocations); `auth-service-double.ts` implementing every control in contracts/auth-service-client.md → Test double requirements; `harness.ts` → `buildTestApp({ store, clock, double })` registering pipeline stub + `registerAuthRoutes`. Depends on T005, T012
- [ ] T015 Write unit tests `apps/atlas-services/api-gateway/src/auth/session-model.test.ts`, `errors.test.ts`, `context.test.ts`, `cookie.test.ts`, `session-lock.test.ts`, `sessions.test.ts`, and `openapi.test.ts` (document validates; `schemas.ts` equals the document's `LoginRequest` component and `X-Tenant-ID` parameter). Cover: each expiry bound being the earliest; error body shape and fixed messages for every code; missing pipeline context → 500; duplicate/malformed cookies ignored; lock timeout → 503; CAS retry re-applies only the mutated fields. Depends on T004–T014

**Checkpoint**: Foundation ready. Stories can proceed; US2 and US3 need a session, which their tests create through the harness (login route from US1 or `SessionManager.create` directly).

---

## Phase 3: User Story 1 - Sign in and restore a session (Priority: P1) 🎯 MVP

**Goal**: `POST /api/auth/login` creates a device-bound server session and sets `atlas_sid`; `GET /api/auth/session` restores it or returns 401 (R-220-2, R-220-3, R-220-4 for restore, R-220-8).

**Independent Test**: `routes.contract.test.ts` login/session cases pass via `fastify.inject` with the double; every response validates against `openapi.yaml`.

### Tests for User Story 1 ⚠️

> Write these tests FIRST and confirm they FAIL before implementing

- [ ] T016 [P] [US1] Add login and session cases to `apps/atlas-services/api-gateway/src/auth/routes.contract.test.ts`, each response passed through `assertResponse`: login 200 returns `{ user, memberships, defaultTenantId }` only (no token, refresh token or session id anywhere in the body), `Set-Cookie` matches research R-6 exactly, `Cache-Control: no-store`; `defaultTenantId` rules (upstream default kept, replaced by first membership, `null` when none); invalid body → 400; double `invalid_credentials` → 401; `locked` → 429; `unavailable`/`deadline`/`internal`/`unknown` → 503/504/502; login with an existing valid cookie deletes the old session and queues its revocation; `GET /api/auth/session` → 200 snapshot with `expiresAt` (O-4), no AuthService call, no store write; no cookie / unknown id / foreign `jkt` → 401; all with `no-store` (AC-220-1, AC-220-4)
- [ ] T017 [P] [US1] Add `apps/atlas-services/api-gateway/src/auth/pipeline.test.ts`: with the pipeline stub configured to reject, no route handler of the plugin runs (handler spies untouched) for all four paths; registering the plugin without the pipeline throws at startup (R-220-2)

### Implementation for User Story 1

- [ ] T018 [US1] Add `/api/auth/login` and `/api/auth/session` paths to `apps/atlas-services/api-gateway/openapi.yaml` exactly as contracts/http-api.md (statuses, bodies, `Set-Cookie`, `Cache-Control`, `x-atlas-envelope: true` on the login body)
- [ ] T019 [P] [US1] Create `apps/atlas-services/api-gateway/src/auth/revocations.ts` with the `RevocationQueue` API only (`enqueue(entry)`, `close()`) and an immediate single-attempt implementation; US3 completes the retry behaviour (T031). Entry fields per `data-model.md` → `RevocationEntry.refreshToken`, `RevocationEntry.deadline`, `RevocationEntry.attempts`
- [ ] T020 [US1] Implement `apps/atlas-services/api-gateway/src/auth/routes/login.ts`: validate `verifiedContext(request).body` against `schemas.ts` `LoginRequest`; call `authService.login({ email, password, jkt, client: { ip, userAgent } })` (O-2); on success resolve any existing session from the cookie and delete + enqueue its revocation (research R-12); `SessionManager.create`; `setSessionCookie` with `Max-Age` to the absolute expiry; reply `{ user, memberships, defaultTenantId }` using `chooseDefaultTenant`. Errors via `mapAuthServiceError(e, 'login')`. Depends on T011, T019
- [ ] T021 [US1] Implement `apps/atlas-services/api-gateway/src/auth/routes/session.ts`: `SessionManager.resolve`; reply `{ user, memberships, defaultTenantId, expiresAt }` (ISO-8601) from the snapshot; never writes, never calls AuthService, never extends idle time (R-220-4). Depends on T011
- [ ] T022 [US1] Register both routes in `apps/atlas-services/api-gateway/src/auth/index.ts`. Depends on T020, T021

**Checkpoint**: Sign-in and restore work and validate against the document.

---

## Phase 4: User Story 2 - Read the verified account for a tenant (Priority: P2)

**Goal**: `GET /api/me` checks the session, the `X-Tenant-ID` header and live memberships, refreshes or exchanges tokens under the per-session lock, returns the verified account, and is the only route that extends idle time (R-220-4, R-220-5, R-220-6).

**Independent Test**: The session suite passes on Memory (and on Redis when `ATLAS_TEST_REDIS_URL` is set); `/api/me` contract cases pass.

### Tests for User Story 2 ⚠️

- [ ] T023 [P] [US2] Write the shared lifecycle suite `apps/atlas-services/api-gateway/src/auth/testing/session-suite.ts` → `runSessionSuite(name, makeStore)` with every case in quickstart.md Scenario 3 (idle 29 vs 31 min, restore does not extend idle, once-a-minute write counted at the store, 7-day absolute, refresh-expiry bound, 10 concurrent `/api/me` with an expired access token → exactly one `refresh` and `reuseDetected = 0`, ambiguous refresh kinds → 503/504/502 + session deleted, rotated-then-failed refresh (`afterSideEffect`) → session deleted, `unauthenticated` refresh → 401 + deleted, foreign `jkt` → 401 + kept, logout racing a refresh → new refresh token queued for revocation). Uses the injected clock for both stores (AC-220-2)
- [ ] T024 [P] [US2] Create `apps/atlas-services/api-gateway/src/auth/sessions.memory.test.ts` (runs the suite on the Memory store) and `apps/atlas-services/api-gateway/src/auth/sessions.redis.test.ts` (runs it on the Redis store when `ATLAS_TEST_REDIS_URL` is set, with a unique key prefix per run and cleanup; reported as skipped otherwise)
- [ ] T025 [P] [US2] Write `apps/atlas-services/api-gateway/src/auth/tokens.test.ts`: cached token reused while `TOKEN_MIN_REMAINING_MS` remains; re-read under the lock picks up a token written by a concurrent holder; CAS loss to an activity write re-applies token fields only; per-kind mapping from contracts/errors.md (refresh vs exchange)
- [ ] T026 [P] [US2] Add `/api/me` cases to `apps/atlas-services/api-gateway/src/auth/routes.contract.test.ts`: 200 body `{ user, memberships, tenantId, roles, permissions }` (O-4) with live memberships (change them in the double between calls), no tokens in the body, `no-store`; no session → 401 even when `X-Tenant-ID` is missing; missing, repeated or malformed `X-Tenant-ID` → 403 `tenant_required`; tenant not in live memberships → 403 `tenant_forbidden`; account `user.id` ≠ session user → 502; upstream kinds → 503/504/502 (AC-220-1, AC-220-4)

### Implementation for User Story 2

- [ ] T027 [US2] Add the `/api/me` path to `apps/atlas-services/api-gateway/openapi.yaml` exactly as contracts/http-api.md, plus the `Account` response schema per data-model.md
- [ ] T028 [US2] Implement `apps/atlas-services/api-gateway/src/auth/tokens.ts` → `TokenBroker.accessToken(sessionId, jkt, scope)`: inside `withSessionLock`, re-read the record, return `usableToken` from `accessTokens[scopeKey(scope)]` when valid; else for `kind: 'user'` call `authService.refresh` with the **re-read** refresh token, for `kind: 'tenant'` obtain the user token first then `authService.exchangeToken`; persist via `SessionManager.updateWithRetry` (token fields only); if the session vanished, enqueue the new refresh token for revocation and throw 401; on refresh failure apply the delete rules in contracts/errors.md (ambiguous kinds delete, then 503/504/502) (R-220-6, research R-4, R-5). Fields per `data-model.md` → `AccountSession.refreshToken`, `AccountSession.refreshExpiresAt`, `AccountSession.accessTokens`, `CachedToken.expiresAt`. Depends on T010, T011, T019
- [ ] T029 [US2] Implement `apps/atlas-services/api-gateway/src/auth/routes/me.ts` in the check order of contracts/http-api.md: `SessionManager.resolve` → `X-Tenant-ID` per `data-model.md` → `TenantSelector.X-Tenant-ID header` → user token → `authService.listMemberships` (tenant present, else 403) → tenant token → `authService.getAccount` (user id must equal `data-model.md` → `Account.user` rule) → if `now - lastActivityAt ≥ ACTIVITY_WRITE_INTERVAL_MS` update `data-model.md` → `AccountSession.lastActivityAt` via `updateWithRetry` (skip on version mismatch after re-read shows a newer value) → reply. Depends on T028
- [ ] T030 [US2] Register `/api/me` in `apps/atlas-services/api-gateway/src/auth/index.ts`. Depends on T029

**Checkpoint**: Login, restore and account reads work; lifecycle suite green on both stores.

---

## Phase 5: User Story 3 - Sign out (Priority: P3)

**Goal**: `POST /api/auth/logout` deletes the session first, clears the cookie, then revokes upstream; failed revocations retry every 15 s while the refresh token is valid, in a bounded queue (R-220-7).

**Independent Test**: Logout contract cases and `revocations.test.ts` pass with a fake clock.

### Tests for User Story 3 ⚠️

- [ ] T031 [P] [US3] Write `apps/atlas-services/api-gateway/src/auth/revocations.test.ts`: failed revoke retried after 15 s and again until success; `unauthenticated` counts as done; no retry once `now ≥ deadline`; duplicate refresh token not queued twice; 129th entry dropped with a redacted warning (no token in the log line); `close()` clears timers (O-8)
- [ ] T032 [P] [US3] Add logout cases to `apps/atlas-services/api-gateway/src/auth/routes.contract.test.ts`: 204 with the clearing `Set-Cookie` and `no-store`; store record gone **before** the double's `logout` is invoked (assert ordering through the double's call log and a store spy); double `logout` failing still returns 204 and enqueues; no cookie / unknown session → 204; foreign `jkt` → 401 and session kept; store delete failing → 503 `session_unavailable` and the double never called

### Implementation for User Story 3

- [ ] T033 [US3] Add the `/api/auth/logout` path to `apps/atlas-services/api-gateway/openapi.yaml` exactly as contracts/http-api.md
- [ ] T034 [US3] Complete `apps/atlas-services/api-gateway/src/auth/revocations.ts`: retry every `REVOCATION_RETRY_MS` until `data-model.md` → `RevocationEntry.deadline`, dedup by `data-model.md` → `RevocationEntry.refreshToken`, capacity `REVOCATION_QUEUE_CAPACITY`, `unref()`'d timers, injected clock/timers for tests, `close()` on server `onClose` (research R-11). Depends on T019
- [ ] T035 [US3] Implement `apps/atlas-services/api-gateway/src/auth/routes/logout.ts`: resolve (missing/expired → clear cookie, 204; foreign `jkt` → 401), `SessionManager.remove` (failure → 503, stop), clear cookie, `authService.logout({ refreshToken })`, on failure enqueue; always 204 after a successful delete. Depends on T011, T034
- [ ] T036 [US3] Register `/api/auth/logout` and the queue's `onClose` hook in `apps/atlas-services/api-gateway/src/auth/index.ts`. Depends on T035

**Checkpoint**: Full lifecycle complete.

---

## Phase 6: Polish & Cross-Cutting Concerns

- [ ] T037 Add a final `afterAll` in `apps/atlas-services/api-gateway/src/auth/routes.contract.test.ts` that fails when the `testing/openapi.ts` coverage tracker reports any documented (path, method, status) never produced (AC-220-1)
- [ ] T038 [P] Add a redaction test `apps/atlas-services/api-gateway/src/auth/logging.test.ts`: run login, `/api/me` (with refresh) and logout with the gateway logger captured; assert no password, refresh token, access token, session id or membership list appears (R-220-3 "tokens never leave the gateway")
- [ ] T039 Register `registerAuthRoutes` inside the pipeline's scope in `apps/atlas-services/api-gateway/src/server.ts` and inject the `AuthServiceClient` from `apps/atlas-services/api-gateway/src/main.ts` (outside **Delivers**, O-6). Until a network client exists, `main.ts` must refuse to start in production without one (G-3)
- [ ] T040 Write the end-to-end test `apps/atlas-services/api-gateway/src/auth/e2e.integration.test.ts` (quickstart Scenario 4): install `fake-indexeddb/auto`, start the gateway on `127.0.0.1:0` with the real pipeline, the Memory store and the AuthService double, then drive it with `@atlas/pure-utils/request/secure`: login → `/api/me` with `X-Tenant-ID` → logout → `/api/auth/session` 401; validate each response with `assertResponse` (AC-220-3). Depends on T039
- [ ] T041 [P] Document the four endpoints, cookie, expiry rules, error codes and the in-memory revocation queue limitation in `apps/atlas-services/api-gateway/README.md` (outside **Delivers**; skip if the owner prefers the OpenAPI document alone)
- [ ] T042 On the gateway's GitHub-hosted job, run quickstart.md Scenarios 1–5 and confirm the Redis suite and the end-to-end test are reported as **run**, not skipped (O-9). If the job lacks `ATLAS_TEST_REDIS_URL` or the tarball, hand the requirement to the CI owner

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: none; T003 depends on T001.
- **Foundational (Phase 2)**: depends on Setup; blocks all stories.
- **US1 (Phase 3)**: after Foundational.
- **US2 (Phase 4)**: after Foundational; uses T019 (revocation queue API) from US1 for the logout-race case; its tests create sessions through the login route or `SessionManager.create`.
- **US3 (Phase 5)**: after Foundational and T019.
- **Polish (Phase 6)**: after all stories; T040 needs T039; T042 last.

### Within Each User Story

- Tests first and failing; OpenAPI path before route implementation (the contract tests validate against it); route registration last.

### Parallel Opportunities

- Phase 2: T004–T009 and T013 in parallel; T012 after T006/T007; T014 after T005/T012.
- US1: T016, T017, T019 in parallel.
- US2: T023–T026 in parallel.
- US3: T031, T032 in parallel.
- Polish: T038 and T041 in parallel with T037.

## Parallel Example: User Story 2

```bash
Task: "Write session-suite.ts (T023)"
Task: "Create sessions.memory.test.ts and sessions.redis.test.ts (T024)"
Task: "Write tokens.test.ts (T025)"
Task: "Add /api/me contract cases (T026)"
```

## Implementation Strategy

### MVP First (User Story 1 only)

1. Phases 1–2.
2. Phase 3 (login + restore) → validate on hosted CI.

### Incremental Delivery

1. US1 → sign-in and restore.
2. US2 → verified account reads with refresh/exchange and idle extension (AC-220-2).
3. US3 → sign-out with revocation retry.
4. Polish → coverage gate, wiring, end-to-end (AC-220-3), hosted validation.

## Notes

- `[P]` = different files, no dependencies on incomplete tasks.
- Never place real credentials in tests; the double generates passwords per run (G-2).
- Commit after each task or logical group; all checks run on GitHub-hosted runners.
