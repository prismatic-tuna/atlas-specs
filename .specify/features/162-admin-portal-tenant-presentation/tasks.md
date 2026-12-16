---
description: "Task list for admin-portal tenant presentation"
---

# Tasks: admin-portal tenant presentation

**Input**: Design documents from `.specify/features/162-admin-portal-tenant-presentation/`

**Prerequisites**: plan.md, spec.md (read-only symlink), research.md, data-model.md, contracts/tenant-config-reader.md, contracts/tenant-presentation.md, contracts/use-tenant-format.md, contracts/presentation-gate.md, quickstart.md

**Tests**: Included. The spec's acceptance criteria (AC-162-1 … AC-162-4) are defined as Vitest tests. Write each new test first and confirm on hosted CI that it fails (where the gap is real) before the change.

**Organization**: The spec lists Goals and requirements but no prioritized user stories. The stories below come from the Goals and are ranked by the requirements they deliver. Most of the feature already exists (research.md, Finding 0), so many tasks say **verify**: read the code against the cited contract or field and change it only where it differs, adding a failing test first. Plan gaps are named GAP-1 … GAP-5 (not the constitution's G-n).

**Execution rules (apply to every task)**:

- The app root is `apps/admin-portal/` (not `apps/atlas-monorepo/admin-portal/` as the spec says; research.md Finding 0, open item O-1). Paths below are relative to the repository root.
- Builds, tests and checks run **only** on the GitHub-hosted `quality` job (`.github/workflows/ci.yml`). Never on local compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate (constitution G-1, root repository policy).
- Never edit `.specify/features/162-admin-portal-tenant-presentation/spec.md` (read-only symlink).
- Use the `@/` alias (no `../` imports; existing lint rule). Do not change tenant switching (route commit, epoch, storage) or the session store; this feature only verifies the presentation parts of `src/stores/tenant.ts` and `src/App.vue` (plan.md Complexity Tracking).
- No new dependency; no `.env` file (constitution G-2, G-7).
- Merge requires explicit owner authorisation and all gates. These tasks grant no merge authority.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: The user story the task belongs to (US1–US4)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm the hosted checks cover the workspace

- [ ] T001 Verify that the hosted `quality` job in `.github/workflows/ci.yml` runs root `npm run lint`, `npm run typecheck`, `npm run build` and `npm test` (nx `run-many`, which includes `@atlas/admin-portal`) per quickstart.md. Read only; escalate if the admin-portal target is skipped

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The config document shape and the request it travels on, used by every story

**⚠️ CRITICAL**: Finish this phase before user story work

- [ ] T002 Verify `TenantConfig` and `validConfig` in `apps/admin-portal/src/api/tenant-config.ts` against `data-model.md` TenantConfig.schemaVersion, TenantConfig.tenantId, TenantConfig.label, TenantConfig.locale, TenantConfig.currency, TenantConfig.timeZone, TenantConfig.branding and TenantConfig.logo: any mismatch rejects the whole document. Fix only differences
- [ ] T003 [P] Verify `tenantConfig(id, etag?)` in `apps/admin-portal/src/api/client.ts` against contracts/tenant-config-reader.md "HTTP (consumed)": `abortOn(tenantSignal)` before `tenant(() => id)`, `If-None-Match` only when an etag is given, returns `{ body, etag }` from the `ETag` header. No change expected

**Checkpoint**: The wire shape and request match their contracts.

---

## Phase 3: User Story 1 - Neutral presentation until verified, behind a development flag (Priority: P1) 🎯 MVP

**Goal**: Presentation is off unless `VITE_TENANT_CONFIG=true` in development; stays neutral until the current account and membership are verified; 401/403 from config reads are fenced by staleness and target; account and sign-out controls survive a config outage (R-162-1, R-162-2, R-162-4, R-162-7, D-162-1; gaps GAP-3, GAP-5).

**Independent Test**: The flag, gate, fencing and outage cases in `src/tests/tenant-config-activation.test.ts` pass on the hosted job (AC-162-1, AC-162-3).

### Tests for User Story 1 ⚠️

- [ ] T004 [P] [US1] Add to `apps/admin-portal/src/tests/tenant-config-activation.test.ts` an `it.each` of flag cases next to "does not fetch config when the feature is disabled": `VITE_TENANT_CONFIG` unset, `"1"`, `"TRUE"`, and `"true"` with `vi.stubEnv("DEV", false)`; each runs `setTenant("orca", false)` and expects `getAccountApi` not called and `presentation.locale === "en"` (AC-162-1, gap GAP-3, research.md R-1). Reset with `vi.unstubAllEnvs()`
- [ ] T005 [P] [US1] Confirm the existing tests "prepares config for a confirmed but unpublished login session", "publishes only a verified tenant and clears presentation on revocation", "mounts authorized presentation and clears it on session loss" and "keeps mounted presentation neutral when a failed target retires source verification" in `apps/admin-portal/src/tests/tenant-config-activation.test.ts` cover every condition of `data-model.md` Presentation gate.presentation (authenticated, verified tenant, membership, config tenant). Add a case for any condition not exercised (R-162-2)
- [ ] T006 [P] [US1] Confirm `apps/admin-portal/src/tests/tenant-config-activation.test.ts` "fences config authorization failure" (current-401, stale-401, displayed-403, target-403) asserts, for target-403, that `tenant.failedTenantId === "other"` and `tenant.currentTenantId === "orca"`; add those assertions if missing (AC-162-3, R-162-4)
- [ ] T007 [US1] Add to `apps/admin-portal/src/tests/tenant-config-activation.test.ts` "keeps account and sign-out usable during a config outage": flag on, session authenticated and verified, `tenantConfig` rejects with `RequestError` 503 (and, in an `it.each` twin, a `TypeError` network error) on `setTenant`; mount `App` with the router; expect the `Sign out` button click to call the mocked `logout`, `router.push("/account")` to render the account view, and `document.documentElement.lang === "en"` (R-162-7, gap GAP-5, research.md R-7)

### Implementation for User Story 1

- [ ] T008 [US1] Verify the flag in `apps/admin-portal/src/stores/tenant.ts` against contracts/presentation-gate.md guarantee 1: `data-model.md` Presentation gate.enabled is `import.meta.env.DEV && import.meta.env.VITE_TENANT_CONFIG === "true"` and, when false, `setTenant` never calls `getAccountApi` or the reader. Fix only what T004 shows failing
- [ ] T009 [US1] Verify the `presentation` computed and the sync session watch in `apps/admin-portal/src/stores/tenant.ts` against contracts/presentation-gate.md guarantees 2–4: `data-model.md` Presentation gate.presentation passes `data-model.md` Presentation gate.committedConfig only under all gate conditions; `committedConfig` is set only inside the switch commit and cleared on session version change, sign-out or lost membership. Fix only what T005 shows failing
- [ ] T010 [US1] Verify the `catch` block of `setTenant` in `apps/admin-portal/src/stores/tenant.ts` against contracts/presentation-gate.md guarantee 5 and the data-model.md "Config errors in `setTenant`" transition: only when `allowed()`; 401 → `session.clear(true)`; 403 for `currentTenantId` → epoch advance, `verified` cleared, `accessError = "forbidden"`, descriptor and `data-model.md` Presentation gate.committedConfig cleared; other failures set `error`/`failedTenantId` only. Fix only what T006 shows failing
- [ ] T011 [US1] Verify `apps/admin-portal/src/App.vue` against contracts/presentation-gate.md "App.vue" rules 1–4: removes every `brandingTokens` key before applying `data-model.md` TenantPresentation.tokens to the root element; sets `<html lang dir>` from `data-model.md` TenantPresentation.locale and TenantPresentation.dir and resets them on cleanup; renders `data-model.md` TenantPresentation.logo only when set; renders the `Account` link and `Sign out` button whenever authenticated, independent of config. Fix only what T007 shows failing

**Checkpoint**: AC-162-1 and AC-162-3 pass; R-162-2 and R-162-7 covered.

---

## Phase 4: User Story 2 - Cached config reads that never outlive a failure (Priority: P1)

**Goal**: Config reads are cached per tenant with `If-None-Match`; only the latest request per tenant may update the cache; any failure of the latest read evicts only that tenant's entry (R-162-3; gap GAP-1).

**Independent Test**: `src/tests/api/tenant-config.test.ts` passes, including the new eviction cases.

### Tests for User Story 2 ⚠️

- [ ] T012 [P] [US2] Add to `apps/admin-portal/src/tests/api/tenant-config.test.ts` an `it.each` over `failure(503)`, `new RequestError("aborted", …)` (or the closest kind the package exports), `new TypeError("network")`, a malformed 200 body and a 200 with `etag: null`: cache `a` and `b`, fail the next `a` read, then expect the following `a` request to have no `If-None-Match` (`["a", undefined]`) and the following `b` request to still send `b`'s etag (R-162-3, gap GAP-1, research.md R-3)
- [ ] T013 [P] [US2] Add to `apps/admin-portal/src/tests/api/tenant-config.test.ts` "a superseded read that fails does not evict the newer entry": start read 1 for `a` (held), complete read 2 for `a` with a new etag, then reject read 1 with 503; the next `a` request sends read 2's etag (contracts/tenant-config-reader.md guarantees 4 and 6)
- [ ] T014 [P] [US2] Confirm the existing tests in `apps/admin-portal/src/tests/api/tenant-config.test.ts` still cover per-tenant 304 reuse, delayed older 200/304, session change and `clear()`, post-invalidation 304, mismatched tenant and malformed fields; no change expected (contracts/tenant-config-reader.md guarantees 1–5)

### Implementation for User Story 2

- [ ] T015 [US2] In `createTenantConfigReader` in `apps/admin-portal/src/api/tenant-config.ts`, change the eviction branch of `catch`: after the `304` cache-hit return, delete the `data-model.md` Cache entry for the tenant (keyed by Cache entry.key, holding Cache entry.etag and Cache entry.config) whenever `data-model.md` Reader state.generation is unchanged and `data-model.md` Reader state.pending still holds this token, for any error, not only 401/403 (gap GAP-1). Keep `data-model.md` Reader state.session handling and the finally-block cleanup unchanged
- [ ] T016 [US2] Verify that the 200 path in `apps/admin-portal/src/api/tenant-config.ts` writes `data-model.md` Cache entry.etag and Cache entry.config only for the latest token with a valid body and non-empty `ETag` (contracts/tenant-config-reader.md guarantees 4–5). No change expected

**Checkpoint**: R-162-3 fully covered; stale failures and other tenants are untouched.

---

## Phase 5: User Story 3 - Sanitise every server value (Priority: P2)

**Goal**: `tenantPresentation(config)` turns every field into a safe value with the specified fallback, including right-to-left direction (R-162-5, D-162-2; gap GAP-4).

**Independent Test**: `src/tests/tenant-presentation.test.ts` passes (AC-162-2, AC-162-4).

### Tests for User Story 3 ⚠️

- [ ] T017 [P] [US3] Add to `apps/admin-portal/src/tests/tenant-presentation.test.ts` an `it.each` of invalid currencies (`"usd"`, `"US"`, `"USDX"`, `""`, `" USD"`) → `currency === "USD"` while the other fields keep the tenant's values (contracts/tenant-presentation.md guarantee 3) (AC-162-2, gap GAP-4)
- [ ] T018 [P] [US3] Add to `apps/admin-portal/src/tests/tenant-presentation.test.ts` an `it.each` of invalid locales (`""`, `"en_US"`, `"-"`) → `locale === "en"`, `dir === "ltr"`; and time zones (`""`, `"Mars/Base"`, `"UTC+99"`) → `timeZone === "UTC"`; and `timeZone` absent → `"UTC"` (AC-162-2)
- [ ] T019 [P] [US3] Add to `apps/admin-portal/src/tests/tenant-presentation.test.ts` branding cases cast through `as never`: `null`, `[]`, `{ "--unknown": "#111" }`, `{ "__proto__": "#111" }` → `tokens` equal `{}` (AC-162-2)
- [ ] T020 [P] [US3] Extend the logo table in `apps/admin-portal/src/tests/tenant-presentation.test.ts` with: `.gif` extension, uppercase hex, 63-hex name, `#fragment`, `/api/tenant/assets/<hash>.png/extra`, `javascript:` URL; each → `logo` undefined; and `.webp`/`.svg` with a valid hash → kept (AC-162-2)
- [ ] T021 [P] [US3] Add to `apps/admin-portal/src/tests/tenant-presentation.test.ts` native-path direction cases (no stub): `he`, `fa-IR` → `rtl`; `en-US` → `ltr` (AC-162-4)

### Implementation for User Story 3

- [ ] T022 [US3] Verify `tenantPresentation` in `apps/admin-portal/src/tenants/presentation.ts` against contracts/tenant-presentation.md guarantees 1–6 and `data-model.md` TenantPresentation.locale, TenantPresentation.dir, TenantPresentation.currency and TenantPresentation.timeZone. Fix only what T017, T018 and T021 show failing
- [ ] T023 [US3] Verify the branding and logo rules in `apps/admin-portal/src/tenants/presentation.ts` against `data-model.md` TenantPresentation.tokens (only `sanitizeBranding(...).tokens`, never raw input) and TenantPresentation.logo (anchored asset-path regex). Fix only what T019 and T020 show failing

**Checkpoint**: AC-162-2 and AC-162-4 pass.

---

## Phase 6: User Story 4 - Format dates, numbers and money for the tenant (Priority: P3)

**Goal**: `useTenantFormat()` formats with the sanitised, gated locale, currency and time zone (R-162-6; gap GAP-2).

**Independent Test**: `src/tests/tenant-format.test.ts` passes.

### Tests for User Story 4 ⚠️

- [ ] T024 [US4] Create `apps/admin-portal/src/tests/tenant-format.test.ts`: with an active Pinia, flag off (neutral), expect `number(1234.5)`, `currency(1234.5)` and `date(new Date("2026-01-01T23:30:00Z"))` to equal the same `Intl` calls with `en`, `USD`, `UTC` made in the test (do not hard-code ICU strings) (R-162-6, gap GAP-2)
- [ ] T025 [US4] In `apps/admin-portal/src/tests/tenant-format.test.ts` add: flag on, session authenticated and verified for `orca`, committed config `ar-EG`/`EGP`/`Africa/Cairo` (mock `getAccountApi` as in `tenant-config-activation.test.ts`); the same composable instance formats with those values (the date shows 2 January in Cairo); after `session.clear(false)` it formats neutrally again without being re-created (contracts/use-tenant-format.md guarantee 5)

### Implementation for User Story 4

- [ ] T026 [US4] Verify `apps/admin-portal/src/tenants/useTenantFormat.ts` against contracts/use-tenant-format.md guarantees 1–5: `data-model.md` Formatter.number, Formatter.currency and Formatter.date read `presentation` at call time and pass only `data-model.md` TenantPresentation.locale, TenantPresentation.currency and TenantPresentation.timeZone to `Intl`. Fix only what T024–T025 show failing

**Checkpoint**: R-162-6 covered.

---

## Phase 7: Polish & Cross-Cutting Concerns

- [ ] T027 [P] Update the "Tenant presentation (local development)" section of `apps/admin-portal/README.md`: state that any failed config read evicts only that tenant's cache entry (after T015), that the flag is honoured only in Vite development, and that a config outage blocks the tenant switch while account and sign-out stay available (open item O-4). Do not change the tenant-switching sections
- [ ] T028 [P] Add a JSDoc comment on `createTenantConfigReader` in `apps/admin-portal/src/api/tenant-config.ts` summarising contracts/tenant-config-reader.md guarantees 3–6 (per-tenant `If-None-Match`, latest-only writes, eviction on failure)
- [ ] T029 Record open items O-1 … O-5 (research.md, Open items) in the PR body for the owner, including the spec path mismatch (O-1), the R-162-3 reading (O-2) and the `selectTenant`/R-162-4 interaction (O-3)
- [ ] T030 Run quickstart.md steps 1–4 on the hosted `quality` job and record the head SHA and results in the PR body

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: none.
- **Foundational (Phase 2)**: after Setup; blocks all stories.
- **US1 (Phase 3)** and **US2 (Phase 4)**: after Phase 2; independent (different files: store/App vs reader). T015 changes eviction that US1 fencing tests rely on only through rethrown errors, so no ordering is needed.
- **US3 (Phase 5)**: after Phase 2; independent of US1/US2.
- **US4 (Phase 6)**: T025 uses the store gate verified in T009; run after US1.
- **Polish (Phase 7)**: T027 after T015; T030 after all stories.

### Story completion order

US1 → US2 → US3 → US4 (US2 and US3 may run in parallel with US1).

### Parallel Opportunities

- T002 and T003 in parallel.
- US1: T004, T005, T006 in parallel (separate `it` blocks; coordinate edits in one file); T007 after them.
- US2: T012, T013, T014 in parallel.
- US3: T017–T021 in parallel (one file, separate blocks).
- Polish: T027, T028 in parallel.

## Parallel Example: User Story 3

```text
Task: "T017 invalid currency table in apps/admin-portal/src/tests/tenant-presentation.test.ts"
Task: "T020 logo URL table in apps/admin-portal/src/tests/tenant-presentation.test.ts"
```

## Implementation Strategy

### MVP First (User Story 1)

1. Phases 1–2.
2. Phase 3 (US1): AC-162-1 and AC-162-3 green on hosted CI; neutral-on-doubt and outage behaviour proven.
3. Stop and validate; this is the safety core (D-162-1).

### Incremental Delivery

1. US2 closes GAP-1, the only code change (cache eviction).
2. US3 widens AC-162-2 and AC-162-4 coverage.
3. US4 adds formatter tests.
4. Polish: docs and open items.
