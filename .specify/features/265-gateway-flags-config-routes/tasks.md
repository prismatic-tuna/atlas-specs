---
description: "Task list for api-gateway flags and tenant config routes"
---

# Tasks: api-gateway flags and tenant config routes

**Input**: Design documents from `.specify/features/265-gateway-flags-config-routes/`

**Prerequisites**: plan.md, spec.md (read-only symlink), research.md, data-model.md, contracts/, quickstart.md

**Tests**: Included. The spec's Delivers field names tests, and AC-265-1 to AC-265-6 are route, projection and OpenAPI contract tests.

**Organization**: The spec has no prioritised user stories. They are derived here from its requirements, one story per route group:

| Story                                           | Priority | Scope                                                     | Requirements                        | Acceptance           |
| ----------------------------------------------- | -------- | --------------------------------------------------------- | ----------------------------------- | -------------------- |
| US1 Portal reads its feature flags              | P1       | `GET /api/flags`                                          | R-265-1 to R-265-6                  | AC-265-1, -2, -3, -6 |
| US2 Portal loads tenant config on tenant switch | P2       | `GET /api/tenant/config` and the `./tenant-config` export | R-265-1, R-265-7, R-265-8, R-265-11 | AC-265-4, -6         |
| US3 Browser loads a tenant logo                 | P3       | `GET /api/tenant/assets/:assetId`                         | R-265-9                             | AC-265-5, -6         |

R-265-10 (rollout order) is covered in the Polish phase.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: The user story the task belongs to (US1, US2, US3)
- `GW` below means `apps/atlas-services/api-gateway`. Every path in a task is written in full.

## Execution rules (apply to every task)

- Run builds, tests and checks **only on GitHub-hosted Actions** (G-1, quickstart.md). Do not run them on agent compute, a VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate.
- If a listed file already exists, **adapt it to this spec** and keep the existing behaviour other routes rely on. Do not replace it blindly.
- Add no dependency beyond the spec's Stack (G-7). Never log, persist or return the flags token or the cache revision (R-265-2, R-265-5, G-2).
- If a task finds that a GCP change is needed, stop and follow `infra/atlas-terraform/AGENTS.md`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm the gateway project and its toolchain match what the plan assumes.

- [ ] T001 Confirm the gateway project exists at `apps/atlas-services/api-gateway/` (with `package.json`, `src/`, the Vitest config, the session/device-proof/tenant security pipeline and the existing OpenAPI contract-test harness). If it does not exist there (for example, it is only at `apps/api-gateway/`), **stop and escalate**: moving the project is outside this feature. List any existing `src/flags/` and `src/tenant-config/` files in `apps/atlas-services/api-gateway/` so that later tasks adapt them instead of overwriting them.
- [ ] T002 Check that `apps/atlas-services/api-gateway/package.json` already declares fastify 5, @grpc/grpc-js 1.14, jose 6, redis 6, vitest 5 and `@atlas/pure-utils` (for `@atlas/pure-utils/branding`). Report any version mismatch. Do not add new packages (G-7).
- [ ] T003 [P] Confirm that the generated gRPC bindings used by `apps/atlas-services/api-gateway/src/clients/` provide AuthService `ExchangeFlagsToken` and feature-flag-service `Evaluate`, `GetRevision`, `GetConfig`, `GetPublishedLogo` and the `EvaluationStatus` enum. Record the exact `EvaluationStatus` identifiers from the owning proto (research.md R4) in a comment at the top of `apps/atlas-services/api-gateway/src/clients/feature-flags.ts`. If an RPC is missing, stop: the deploy order requires it (R-265-10).

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Shared OpenAPI components, client interfaces, configuration, request context and test fakes used by all three routes.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T004 Merge the shared `components` from `.specify/features/265-gateway-flags-config-routes/contracts/openapi-routes.yaml` (`parameters.TenantId`, `responses.NoStoreError`, `schemas.FlagValue`, `schemas.FlagsResponse`, `schemas.TenantConfig`) into `apps/atlas-services/api-gateway/openapi.yaml`. Reference the existing `ErrorResponse` schema and the `sessionCookie`/`deviceProof` security schemes; do not redefine them. Leave `paths` to the story phases.
- [ ] T005 [P] Define narrow, fakeable client interfaces in `apps/atlas-services/api-gateway/src/clients/auth.ts` (`exchangeFlagsToken`) and `apps/atlas-services/api-gateway/src/clients/feature-flags.ts` (`evaluate`, `getRevision`, `getConfig`, `getPublishedLogo`). Each call takes an explicit per-RPC deadline and makes exactly one attempt: no retry and no interceptor that retries (R-265-4, research.md R11).
- [ ] T006 [P] Add route configuration with startup validation in `apps/atlas-services/api-gateway/src/routes-config.ts` (a new file the plan does not name). It holds the deadlines `exchange`, `evaluate`, `revision`, `config` and `asset`; a flag-result TTL ceiling of at most 15 000 ms; the flags-token cache capacity; and the Redis URL. A missing or invalid value throws at startup (G-3, research.md R11). Concrete values come from deploy configuration, not committed files (G-2).
- [ ] T007 [P] Unit-test `apps/atlas-services/api-gateway/src/routes-config.ts` in `apps/atlas-services/api-gateway/src/routes-config.test.ts`: each missing or invalid value fails, a TTL ceiling over 15 000 fails, and a valid config loads.
- [ ] T008 Expose the request context the routes need from the existing security pipeline in `apps/atlas-services/api-gateway/src/auth/` (see data-model.md `Request context.sessionId`, `Request context.sessionVersion`, `Request context.sessionExpiresAt`, `Request context.tenantId`, `Request context.deviceProof`). Add a `recheckSession(sessionId)` helper that returns whether the session is active and its current version, for the cache hit in US1 and the 304 in US2. Reuse the pipeline's existing 401/403 handling (R-265-1); add no parallel implementation.
- [ ] T009 [P] Add shared test fakes in `apps/atlas-services/api-gateway/src/tests/fakes.ts`: fake AuthService and feature-flag-service clients that record calls and can be scripted per call (reply, status, timeout, transport error, malformed reply), and an in-memory Redis fake with millisecond TTL semantics. Reuse an existing Redis fixture if there is one. No network and no secrets (quickstart.md).

**Checkpoint**: Foundation ready. User stories can now proceed in parallel.

---

## Phase 3: User Story 1 - Portal reads its feature flags (Priority: P1) 🎯 MVP

**Goal**: `GET /api/flags` turns a signed-in session into a flags token, evaluates flags and returns `{ flags, degraded }` with `private, no-store`. A 15-second per-session/tenant cache is served only after a matching `GetRevision` probe and a session-version recheck.

**Independent Test**: Use Fastify `inject()` with the fakes from T009 to run quickstart.md scenarios 1–8 and the `/api/flags` part of scenario 15. US2 and US3 are not needed.

### Tests for User Story 1 ⚠️ (write first, confirm they fail)

- [ ] T010 [P] [US1] Add OpenAPI contract tests for `GET /api/flags` to the gateway's existing contract-test suite, in `apps/atlas-services/api-gateway/src/tests/openapi-contract.test.ts` (or the suite's existing file). Cover 200 normal, 200 degraded, 401, 403, 503 `flags_unavailable` and 503 `proof_capacity` with `Retry-After` (AC-265-6).
- [ ] T011 [P] [US1] Write the status-mapping and auth-gate tests in `apps/atlas-services/api-gateway/src/flags/route.test.ts`: every `EvaluationStatus` value plus an unknown value, mapped per research.md R4; `EVALUATION_UNAVAILABLE` returns the reply's defaults with `degraded: true`, and a reply with no usable flag map returns 503; exactly one `Evaluate` per request; no session → 401; an `X-Tenant-ID` that fails the pattern or is not authorised → 403 (quickstart scenario 1, AC-265-1, R-265-1).
- [ ] T012 [US1] Write the cache-protocol tests in `apps/atlas-services/api-gateway/src/flags/route.test.ts`, following the lifecycle in data-model.md `FlagCacheEntry` and research.md R2. Same revision and same session version → served, no `Evaluate`. Different revision → entry deleted, one `Evaluate`. Probe denied → 401/403. Probe timed out, failed or malformed → 503 with no `Evaluate`. Session version bumped after the probe → not served. TTL is never past token or session expiry, and nothing is written when the TTL ≤ 0. `EVALUATION_UNAVAILABLE` results are not cached (quickstart scenarios 2–5, AC-265-2).
- [ ] T013 [US1] Write the leak, exchange and proof-bucket tests in `apps/atlas-services/api-gateway/src/flags/route.test.ts`. Every outcome carries `Cache-Control: private, no-store` (errors: `no-store`), and no body or header contains the cache revision or the flags token. An exchange that fails with `UNAUTHENTICATED`, `PERMISSION_DENIED` or another error / a deadline returns 401/403/503 with no second exchange and the session cookie unchanged. A full flags proof bucket returns 503 `proof_capacity` with `Retry-After: 1`. A duplicate proof keeps its existing denial (quickstart scenarios 6–8, AC-265-3, R-265-6).

### Implementation for User Story 1

- [ ] T014 [US1] Add `paths./api/flags` from `.specify/features/265-gateway-flags-config-routes/contracts/openapi-routes.yaml` to `apps/atlas-services/api-gateway/openapi.yaml`.
- [ ] T015 [US1] Implement the dedicated flags-token cache in `apps/atlas-services/api-gateway/src/flags/route.ts`. It is an in-process bounded LRU with its own capacity from T006 and is shared with no other token cache (data-model.md `FlagsToken.key`, `FlagsToken.token`, `FlagsToken.expiresAt`; research.md R1, R5). Read `exp` with jose `decodeJwt` only, without verifying.
- [ ] T016 [US1] Implement the `ExchangeFlagsToken` call and its failure mapping in `apps/atlas-services/api-gateway/src/flags/route.ts` as described in research.md R3. There is no fallback exchange, no retry, and no session rotation or invalidation on any outcome (R-265-2).
- [ ] T017 [US1] Implement the `Evaluate` call and the `EvaluationStatus` mapping in `apps/atlas-services/api-gateway/src/flags/route.ts` as a single exhaustive `switch` whose `default` returns 503 `flags_unavailable` (research.md R4). Build the response with exactly the keys in data-model.md `FlagsResponse.flags` and `FlagsResponse.degraded`. Each flag follows `FlagValue.enabled` and `FlagValue.variant`; omit `variant` when it is absent. Set `Cache-Control: private, no-store` on every response (R-265-3).
- [ ] T018 [US1] Implement the Redis flag-result cache and the probe protocol in `apps/atlas-services/api-gateway/src/flags/route.ts` (data-model.md `FlagCacheEntry.key`, `FlagCacheEntry.flags`, `FlagCacheEntry.cacheRevision`, `FlagCacheEntry.sessionVersion`, `FlagCacheEntry.expiresAt`; research.md R2). Hash the session id with SHA-256 in the key. The TTL ceiling comes from T006. Use `recheckSession` from T008 after a matching probe.
- [ ] T019 [US1] Use a dedicated device-proof replay bucket for `GET /api/flags` in `apps/atlas-services/api-gateway/src/flags/route.ts`, built on the existing replay store (data-model.md `Request context.deviceProof`; research.md R6). Add the narrowing: when the bucket is full, return 503 `proof_capacity` with `Retry-After: 1` and `no-store`.
- [ ] T020 [US1] Register `GET /api/flags` behind the session, device-proof and tenant pipeline in `apps/atlas-services/api-gateway/src/server.ts`, wiring the clients, the config from T006 and the Redis client. Make T010–T013 pass on hosted Actions.

**Checkpoint**: US1 is fully functional and testable on its own (MVP).

---

## Phase 4: User Story 2 - Portal loads tenant config on tenant switch (Priority: P2)

**Goal**: `GET /api/tenant/config` returns a validated projection of at most 4 KiB gzipped, with `private, no-cache` and a strong SHA-256 `ETag`. A matching `If-None-Match` returns 304 only once the session is confirmed active. The projection is published as `@atlas/api-gateway/tenant-config`.

**Independent Test**: Run the projection unit tests, the route tests for quickstart scenarios 9–11, the `/api/tenant/config` part of scenario 15, and the scenario-16 export check. US1 and US3 are not needed.

### Tests for User Story 2 ⚠️ (write first, confirm they fail)

- [ ] T021 [P] [US2] Write the projection unit tests in `apps/atlas-services/api-gateway/src/tenant-config/projection.test.ts`. Cover each `reason` (`schema_version`, `tenant_mismatch`, `label_too_long`, `invalid_appearance`, `over_budget`) from `.specify/features/265-gateway-flags-config-routes/contracts/tenant-config-export.md`; the fixed key order; optional keys left out rather than set to null; the `logo.url` format; an `ETag` matching `^"[A-Za-z0-9_-]{43}"$`; and the gzip boundary at exactly 4096 bytes and at 4097 bytes.
- [ ] T022 [P] [US2] Write the route tests in `apps/atlas-services/api-gateway/src/tenant-config/route.test.ts`: 200 with a strong `ETag` and `private, no-cache`; 304 with no body for a matching ETag, a list containing it, or `*`; `W/` entries never match; the session revoked before 304 → 401 and never 304; any projection failure or `GetConfig` failure → 503 `tenant_config_unavailable` with `no-store`; no session → 401; bad or unauthorised tenant → 403 (quickstart scenarios 9–11, AC-265-4, R-265-1).
- [ ] T023 [P] [US2] Write a consumer test in `apps/atlas-services/api-gateway/src/tenant-config/export.test.ts`. It imports `projectTenantConfig`, `validateAppearance` and `TENANT_CONFIG_GZIP_BUDGET_BYTES` from `@atlas/api-gateway/tenant-config` and checks that the entry's import graph includes no Fastify, gRPC, Redis or Node HTTP modules (quickstart scenario 16, R-265-11).
- [ ] T024 [US2] Add OpenAPI contract tests for `GET /api/tenant/config` (200, 304, 401, 403, 503) to `apps/atlas-services/api-gateway/src/tests/openapi-contract.test.ts` (AC-265-6). This is the same file as T010, so run it after T010.

### Implementation for User Story 2

- [ ] T025 [US2] Implement `projectTenantConfig(reply, expectedTenantId)` and `TENANT_CONFIG_GZIP_BUDGET_BYTES = 4096` in `apps/atlas-services/api-gateway/src/tenant-config/projection.ts`. Apply the validation order in data-model.md `TenantConfigReply` and build the body from data-model.md `TenantConfig.schemaVersion`, `TenantConfig.tenantId`, `TenantConfig.label`, `TenantConfig.locale`, `TenantConfig.currency`, `TenantConfig.timeZone`, `TenantConfig.branding`, `TenantConfig.logo` (research.md R7). Call `validateAppearance` from `@atlas/pure-utils/branding`; do not copy it. Import only `zlib` and `crypto` from Node.
- [ ] T026 [US2] Create the framework-free entry point `apps/atlas-services/api-gateway/src/tenant-config/index.ts`. It re-exports `projectTenantConfig`, `TENANT_CONFIG_GZIP_BUDGET_BYTES`, the types `TenantConfig`, `TenantConfigReply` and `ProjectionResult`, and `validateAppearance` (contracts/tenant-config-export.md, research.md R10).
- [ ] T027 [US2] Add `exports["./tenant-config"]` (`types` → `./dist/tenant-config/index.d.ts`, `default` → `./dist/tenant-config/index.js`) to `apps/atlas-services/api-gateway/package.json`. Make sure the build config emits both files.
- [ ] T028 [US2] Implement `GET /api/tenant/config` in `apps/atlas-services/api-gateway/src/tenant-config/route.ts`. Call `GetConfig` once with the `config` deadline and project the reply. Parse `If-None-Match` per research.md R8 and call `recheckSession` from T008 before any 304. Set `Cache-Control: private, no-cache` and the `ETag` on both 200 and 304. Any failure → 503 `tenant_config_unavailable` with `no-store` (R-265-8).
- [ ] T029 [US2] Add `paths./api/tenant/config` from `.specify/features/265-gateway-flags-config-routes/contracts/openapi-routes.yaml` to `apps/atlas-services/api-gateway/openapi.yaml`.
- [ ] T030 [US2] Register `GET /api/tenant/config` behind the session, device-proof and tenant pipeline in `apps/atlas-services/api-gateway/src/server.ts`. Make T021–T024 pass on hosted Actions.

**Checkpoint**: US1 and US2 each work independently.

---

## Phase 5: User Story 3 - Browser loads a tenant logo (Priority: P3)

**Goal**: `GET /api/tenant/assets/:assetId` serves content-addressed logos without a session, with immutable caching and a sandbox CSP. It fails closed on any id, size, type or hash problem.

**Independent Test**: Use Fastify `inject()` with a fake `GetPublishedLogo` to run quickstart.md scenarios 12–14 and the asset part of scenario 15, without a cookie or proof.

### Tests for User Story 3 ⚠️ (write first, confirm they fail)

- [ ] T031 [P] [US3] Write the route tests in `apps/atlas-services/api-gateway/src/tenant-config/assets.test.ts`. Uppercase hex, 63 hex, `.gif` and path-traversal ids → 404 `no-store` with no RPC call. A found asset → 200 with the right media type, `public, max-age=31536000, immutable`, `nosniff` and `sandbox; default-src 'none'`, with no session needed. Unknown id → 404. A 0-byte asset, an asset over 262 144 bytes, a hash mismatch, a media-type mismatch or an RPC failure → 503 `no-store` (quickstart scenarios 12–14, AC-265-5).
- [ ] T032 [US3] Add OpenAPI contract tests for `GET /api/tenant/assets/{assetId}` (200 for each media type, 404, 503) to `apps/atlas-services/api-gateway/src/tests/openapi-contract.test.ts` (AC-265-6). This is the same file as T010 and T024, so run it after them.

### Implementation for User Story 3

- [ ] T033 [US3] Implement the asset route in `apps/atlas-services/api-gateway/src/tenant-config/assets.ts` (data-model.md `AssetId.assetId`, `Asset.mediaType`, `Asset.bytes`; research.md R9). Reject a bad id before any RPC. Call `GetPublishedLogo` once with the `asset` deadline. Check that the size is in range, the media type matches the RPC reply and `sha256(bytes)` equals the id hash. On success, set the R-265-9 headers. Every error response uses `no-store`.
- [ ] T034 [US3] Add `paths./api/tenant/assets/{assetId}` from `.specify/features/265-gateway-flags-config-routes/contracts/openapi-routes.yaml` to `apps/atlas-services/api-gateway/openapi.yaml`.
- [ ] T035 [US3] Register `GET /api/tenant/assets/:assetId` in `apps/atlas-services/api-gateway/src/server.ts` **outside** the session, device-proof and tenant pipeline, but still with the gateway's standard security headers (D-265-2). Make T031–T032 pass on hosted Actions.

**Checkpoint**: All three user stories are independently functional.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Leak hardening, documentation, rollout notes and full validation.

- [ ] T036 [P] Review logging in `apps/atlas-services/api-gateway/src/flags/route.ts` and `apps/atlas-services/api-gateway/src/tenant-config/route.ts` so that no log line contains the flags token, a raw session id or the cache revision (G-2, R-265-2, R-265-5). Add a log-capture assertion to `apps/atlas-services/api-gateway/src/flags/route.test.ts`.
- [ ] T037 [P] Document the three routes, the new configuration keys from T006 and the `@atlas/api-gateway/tenant-config` export in `apps/atlas-services/api-gateway/README.md`. Add the rollout notes (R-265-10): deploy AuthService with `ExchangeFlagsToken`, then feature-flag-service with `GetRevision`, then the gateway, confirming each step is live before the next. Roll back in reverse order. All deploys go through the approval-gated deploy only (G-5).
- [ ] T038 Check that `apps/atlas-services/api-gateway/openapi.yaml` now contains every path and component in `.specify/features/265-gateway-flags-config-routes/contracts/openapi-routes.yaml`, with no duplicate or redefined `ErrorResponse` or security schemes.
- [ ] T039 Validate every scenario in `.specify/features/265-gateway-flags-config-routes/quickstart.md` through the PR's GitHub-hosted Actions run of `npm ci`, `npm test` and `npm run build` in `apps/atlas-services/api-gateway/`. Confirm that `dist/tenant-config/index.js` and `dist/tenant-config/index.d.ts` are emitted. If hosted Actions is unavailable, queue or escalate; do not run locally. This task grants no merge or deploy authority.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies. T001 is a hard gate: if it fails, stop.
- **Foundational (Phase 2)**: Depends on Setup. Blocks all user stories. T004 must finish before any story's `openapi.yaml` task. T008 must finish before T018 and T028.
- **User Stories (Phases 3–5)**: All depend on Foundational only. They are independent of each other.
- **Polish (Phase 6)**: Depends on every story in scope.

### User Story Dependencies

- **US1 (P1)**: Needs only Phase 2.
- **US2 (P2)**: Needs only Phase 2. The `logo.url` format points to the US3 route but does not call it.
- **US3 (P3)**: Needs only Phase 2.

### Shared-file ordering (not parallel)

- `apps/atlas-services/api-gateway/openapi.yaml`: T004 → T014 / T029 / T034 (one at a time) → T038
- `apps/atlas-services/api-gateway/src/tests/openapi-contract.test.ts`: T010 → T024 → T032
- `apps/atlas-services/api-gateway/src/server.ts`: T020 / T030 / T035 (one at a time)
- `apps/atlas-services/api-gateway/src/flags/route.ts`: T015 → T016 → T017 → T018 → T019
- `apps/atlas-services/api-gateway/src/flags/route.test.ts`: T011 → T012 → T013 → T036

### Within Each User Story

- Tests are written first and must fail before implementation.
- Projection (T025) comes before the entry point (T026), the export map (T027) and the route (T028).
- Route logic comes before server registration.

---

## Parallel Example: User Story 1

```text
Task: "T010 OpenAPI contract tests for GET /api/flags in apps/atlas-services/api-gateway/src/tests/openapi-contract.test.ts"
Task: "T011 Status-mapping and auth-gate tests in apps/atlas-services/api-gateway/src/flags/route.test.ts"
Task: "T014 Add paths./api/flags to apps/atlas-services/api-gateway/openapi.yaml"
```

T015–T019 all edit `src/flags/route.ts`, so they run in sequence.

## Parallel Example: User Story 2

```text
Task: "T021 Projection unit tests in apps/atlas-services/api-gateway/src/tenant-config/projection.test.ts"
Task: "T022 Route tests in apps/atlas-services/api-gateway/src/tenant-config/route.test.ts"
Task: "T023 Export consumer test in apps/atlas-services/api-gateway/src/tenant-config/export.test.ts"
```

## Parallel Example: User Story 3

```text
Task: "T031 Asset route tests in apps/atlas-services/api-gateway/src/tenant-config/assets.test.ts"
Task: "T033 Asset route in apps/atlas-services/api-gateway/src/tenant-config/assets.ts"   # after T031 fails
```

## Parallel Example: across stories (after Phase 2)

```text
Worker A: US1 (T010–T020)
Worker B: US2 (T021–T030)
Worker C: US3 (T031–T035)
```

Coordinate the shared-file edits listed above.

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1: Setup. Stop if T001 fails.
2. Phase 2: Foundational.
3. Phase 3: US1 (`GET /api/flags`).
4. **STOP and VALIDATE** on hosted Actions: quickstart scenarios 1–8 and the flags part of 15.
5. Any deploy goes only through the approval-gated deploy, after AuthService and feature-flag-service are live (R-265-10, G-5).

### Incremental Delivery

1. Setup + Foundational → foundation ready.
2. US1 → validate → MVP.
3. US2 → validate (scenarios 9–11, 16).
4. US3 → validate (scenarios 12–14).
5. Polish → full quickstart on hosted Actions.

---

## Notes

- data-model.md is the source for field constraints. Tasks cite `Entity.field` there instead of copying the rules. The only narrowing added here is T019's `Retry-After: 1` / `proof_capacity`, taken from research.md R6.
- Merging grants no deploy authority, and this file grants no merge authority.
