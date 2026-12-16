---
description: "Task list for the admin-portal flag reader"
---

# Tasks: admin-portal flag reader

**Input**: Design documents from `.specify/features/163-admin-portal-flags/`

**Prerequisites**: plan.md, spec.md (read-only symlink), research.md, data-model.md, contracts/flags-response.md, contracts/flags-reader.md, contracts/portal-flags.md, quickstart.md

**Tests**: Included. The spec's acceptance criteria (AC-163-1 … AC-163-5) are defined as Vitest tests. Write each new test first and confirm on hosted CI that it fails (where the gap is real) before the change.

**Organization**: The spec lists Goals and requirements but no prioritized user stories. The stories below come from the Goals and the safety requirements and are ranked by risk. The feature already exists (research.md, Finding 0), so many tasks say **verify**: read the code against the cited contract or field and change it only where it differs, adding a failing test first.

**Execution rules (apply to every task)**:

- The app root is `apps/admin-portal/` (not `apps/atlas-monorepo/admin-portal/` as the spec says; research.md Finding 0, open item O-1). Paths below are relative to the repository root.
- Builds, tests and checks run **only** on the GitHub-hosted `quality` job (`.github/workflows/ci.yml`). Never on local compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate (constitution G-1, root repository policy).
- Never edit `.specify/features/163-admin-portal-flags/spec.md` (read-only symlink).
- Use the `@/` alias (no `../` imports). Do not change `src/stores/session.ts` recheck machinery (plan.md Complexity Tracking) unless a task below shows it failing.
- Merge requires explicit owner authorisation and all gates. These tasks grant no merge authority.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: The user story the task belongs to (US1–US5)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm the hosted job runs everything the ACs need

- [ ] T001 Verify that the hosted `quality` job in `.github/workflows/ci.yml` runs root `npm run typecheck`, `npm run build` (workspace packages first) and then `npm test` (nx `run-many`, which includes `@atlas/admin-portal`). Read only; escalate if the admin-portal target is skipped or `npm test` runs before the packages are built (the build test in T006 needs them)
- [ ] T002 [P] Create the folder `apps/admin-portal/src/tests/build/` (for T006) and confirm `apps/admin-portal/vite.config.ts` `test` block picks up `src/tests/**/*.test.ts` without change

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The request and the owner model every story relies on

**⚠️ CRITICAL**: Finish this phase before user story work

- [ ] T003 Verify `flagsRequest` in `apps/admin-portal/src/api/client.ts` against contracts/flags-response.md "Request" and "Response handling": `cache: "no-store"`, `redirect: "error"`, DPoP, `X-Tenant-ID` from `data-model.md` FlagOwner.tenantId, `abortOn(tenantSignal)`, 10 s timeout, hidden-page abort before `fetch`, non-200 throws (R-163-3). Fix only differences
- [ ] T004 [P] Verify `committedOwner` in `apps/admin-portal/src/modules/flags/portal.ts` builds `data-model.md` FlagOwner.key, FlagOwner.sessionKey, FlagOwner.tenantId and FlagOwner.expiresAt exactly as data-model.md describes and returns no owner in every suspended state listed there (R-163-3, R-163-5)

**Checkpoint**: Request and owner match their contracts.

---

## Phase 3: User Story 1 - Off by default, never in production (Priority: P1) 🎯 MVP

**Goal**: The reader installs only in Vite development mode with `VITE_PORTAL_FLAGS=true`; production output contains no reader (R-163-1, AC-163-5; GAP-1).

**Independent Test**: `src/tests/build/portal-flags-build.test.ts` passes on the hosted job.

### Tests for User Story 1 ⚠️

- [ ] T005 [US1] Create `apps/admin-portal/src/tests/build/portal-flags-build.test.ts` with a first-line `// @vitest-environment node` comment. Before each case set `process.env.VITE_PORTAL_FLAGS = "true"`; restore it in `afterEach`. Call `build({ root: <app root>, configFile: <app>/vite.config.ts, mode, logLevel: "silent", build: { write: false } })` from `vite` and join the `code` of every output chunk (research.md R-1). Case 1 `mode: "production"`: joined code does not contain `portal-bff`. Timeout 120 000 ms
- [ ] T006 [US1] In the same file add the positive control: `mode: "development"` with the flag on → joined code contains `portal-bff` (research.md R-1 step 2). If Vite keeps `DEV` false for `vite build --mode development` in this version, set `process.env.NODE_ENV = "development"` for the case and restore it; record the outcome in the PR body

### Implementation for User Story 1

- [ ] T007 [US1] In `apps/admin-portal/src/modules/flags/portal.ts`, write `export const portalFlags = /* @__PURE__ */ defineFlagAdapter(...)` (contracts/portal-flags.md "Enabling"). Re-run T005; if `portal-bff` is still present, check which module-scope statement in `portal.ts` keeps it (the `data-model.md` Portal state.degraded, Portal state.activeReaders and Portal state.unresolvedDenials `WeakMap`s are side-effect free) and fix that only
- [ ] T008 [US1] Verify `apps/admin-portal/src/main.ts` uses exactly the gate in contracts/portal-flags.md "Enabling" (strict `=== "true"`, `DEV` first) and passes `undefined` to `createAtlas` otherwise; no change expected

**Checkpoint**: AC-163-5 passes.

---

## Phase 4: User Story 2 - Strict response parsing (Priority: P1)

**Goal**: `parseFlags` accepts only the exact shape and limits; anything else rejects the whole body and counts as an outage (R-163-2, D-163-2, AC-163-1; GAP-2).

**Independent Test**: `src/tests/api/flags.test.ts` passes.

### Tests for User Story 2 ⚠️

- [ ] T009 [P] [US2] Create `apps/admin-portal/src/tests/api/flags.test.ts` with `it.each` over every malformed row listed in research.md R-2 (each expects `parseFlags` to throw) and accepted rows: exactly 256 flags; a key and a variant of 128 code points including astral characters (e.g. `"😀".repeat(128)`); a value without `variant` (result has no `variant` property); `__proto__` as a key (stored in the `Map`, no prototype change) (AC-163-1)
- [ ] T010 [P] [US2] In `apps/admin-portal/src/tests/modules/flags/reader.test.ts` add "treats a malformed body as an availability failure": `fetch` rejects with the error `parseFlags` throws after a healthy read → values cleared, `degraded()` true, back-off started (D-163-2)

### Implementation for User Story 2

- [ ] T011 [US2] In `apps/admin-portal/src/api/flags.ts`, check `data-model.md` Flag key.key and FlagSnapshot.variant lengths in code points (`[...s].length`) instead of `.length` (research.md R-2, open item O-3). Keep every other check, which already enforces `data-model.md` Flags response body.flags, Flags response body.degraded and FlagSnapshot.enabled; fix only what T009 shows failing

**Checkpoint**: AC-163-1 passes.

---

## Phase 5: User Story 3 - Snapshots never outlive their owner (Priority: P1)

**Goal**: A tenant switch, sign-out, session replacement or expiry retires the snapshot; old results never publish; 401/403 clears values and allows one recheck per owner; a remount starts neutral (R-163-5, R-163-8, R-163-10, AC-163-3, AC-163-4; GAP-3, GAP-4).

**Independent Test**: retire, denial and remount cases in `reader.test.ts` and `portal.test.ts` pass.

### Tests for User Story 3 ⚠️

- [ ] T012 [P] [US3] Confirm `apps/admin-portal/src/tests/modules/flags/reader.test.ts` "retires on switch/logout and ignores old successes and denials" and `portal.test.ts` "publishes only the committed owner and masks flag reads during switch and logout" cover AC-163-3 for a tenant switch and a sign-out. Add a portal case for **session replacement** (new `version` same user and tenant) with a read pending: the old result never becomes visible (R-163-5)
- [ ] T013 [P] [US3] Confirm `portal.test.ts` covers AC-163-4: a 403 clears values (`useFlags().flag` false) and exactly one `session` probe and one `me` call follow; a second 403 for the same owner triggers none (R-163-8)
- [ ] T014 [US3] Add to `apps/admin-portal/src/tests/modules/flags/portal.test.ts` "healthy polling never rechecks the account": fake timers, commit, advance 100 s with healthy responses → `flags` called 6 times, `me` and `probe` not called (R-163-8, GAP-4)
- [ ] T015 [US3] Add to `apps/admin-portal/src/tests/modules/flags/portal.test.ts` "a same-owner remount starts neutral": after a healthy then degraded read, leave a read pending, unmount and mount a new app with `portalFlags({ session, tenant })` on the same Pinia; before any new response the flag reads false and `portalFlagsDegraded(session).value` is false; resolving the old read changes nothing (R-163-10, GAP-3)

### Implementation for User Story 3

- [ ] T016 [US3] Verify `sync`, `retire` and `refresh` in `apps/admin-portal/src/modules/flags/reader.ts` against contracts/flags-reader.md guarantees 1–2: a new owner key clears `data-model.md` Reader state.visible, Reader state.healthy and Reader state.degraded, aborts Reader state.pending, and the expiry timer retires at `data-model.md` FlagOwner.expiresAt. Fix only what T012 shows failing
- [ ] T017 [US3] Verify `handleDenial` and `confirm` in `apps/admin-portal/src/modules/flags/reader.ts` against contracts/flags-reader.md guarantees 7–8 for `data-model.md` Reader state.denied and Reader state.revalidation (one recheck per owner; reads resume only on `"confirmed"`). Fix only what T013–T014 show failing
- [ ] T018 [US3] Verify `start`/`stop` in `apps/admin-portal/src/modules/flags/portal.ts` against contracts/portal-flags.md "Remount": the new reader takes over `data-model.md` Portal state.activeReaders, resets Portal state.degraded, and only the unresolved latch in Portal state.unresolvedDenials carries (open item O-2). Fix only what T015 shows failing; add a short code comment stating the O-2 interpretation

**Checkpoint**: AC-163-3 and AC-163-4 pass.

---

## Phase 6: User Story 4 - Fresh flags without hammering the gateway (Priority: P2)

**Goal**: Poll every 20 s while visible, revalidate on focus, send nothing while hidden, cancel without an outage when hiding before dispatch, back off 20/40/60 s and never let focus bypass the wait (R-163-4, R-163-7, AC-163-2; GAP-5).

**Independent Test**: cadence and back-off cases in `portal.test.ts`, `reader.test.ts` and `client.test.ts` pass with fake timers.

### Tests for User Story 4 ⚠️

- [ ] T019 [US4] Add to `apps/admin-portal/src/tests/modules/flags/portal.test.ts` "polls every 20 seconds while visible and on focus": fake timers; commit → read at 0; advance 60 s → 4 reads total; dispatch `focus` → one more read at once; the next poll is 20 s after the focus read (R-163-4)
- [ ] T020 [US4] In the same file add "sends no reads while hidden": visibility `hidden` + `visibilitychange`, advance 60 s → no reads; back to `visible` + `visibilitychange` → one read at once (R-163-4)
- [ ] T021 [P] [US4] Confirm `client.test.ts` "cancels at the transport boundary if the tab hides during device signing" and `reader.test.ts` "does not degrade or back off on a cancelled dispatch" together cover "hiding before a read is sent cancels it without counting an outage" (R-163-4); add nothing if they do
- [ ] T022 [P] [US4] Confirm `portal.test.ts` "schedules portal availability backoff from failure at 20, 40 and a capped 60 seconds" also dispatches `focus` during a wait and expects no read; add that step if missing (R-163-7)

### Implementation for User Story 4

- [ ] T023 [US4] Verify `refresh` scheduling in `apps/admin-portal/src/modules/flags/portal.ts` and `pollDelay` in `apps/admin-portal/src/modules/flags/reader.ts` against contracts/portal-flags.md "Scheduling" and contracts/flags-reader.md guarantees 5–6, using `data-model.md` Reader state.failures and Reader state.nextAttempt. Fix only what T019–T022 show failing

**Checkpoint**: AC-163-2 passes.

---

## Phase 7: User Story 5 - Visible degraded state, clear on outage (Priority: P2)

**Goal**: A degraded response replaces values; an availability failure clears them (no retention classification in v1); `portalFlagsDegraded(session)` is read-only (R-163-6, R-163-9, D-163-1).

**Independent Test**: degraded and outage cases in `reader.test.ts` and `portal.test.ts` pass.

### Tests for User Story 5 ⚠️

- [ ] T024 [P] [US5] Confirm `reader.test.ts` "expires at the session deadline and replaces values on degraded 200" and "keeps only explicitly eligible last-good values until the exact non-sliding boundary" cover R-163-6 (replacement, 60 s limit, session-expiry limit)
- [ ] T025 [US5] Add to `apps/admin-portal/src/tests/modules/flags/portal.test.ts` "clears all values on outage and exposes a read-only degraded state": healthy read, then `flags` rejects → flag false and `portalFlagsDegraded(session).value` true; assigning `.value` on the returned ref does not change it (Vue readonly warning expected) (R-163-6 v1, R-163-9)

### Implementation for User Story 5

- [ ] T026 [US5] Verify that `apps/admin-portal/src/modules/flags/portal.ts` passes no `eligible` set to `createFlagsReader`, so `data-model.md` Retention classification.eligible is empty in v1, and that `portalFlagsDegraded` returns `readonly` of `data-model.md` Portal state.degraded (R-163-6, R-163-9). Fix only what T025 shows failing

**Checkpoint**: R-163-6 and R-163-9 pass.

---

## Phase 8: Polish & Cross-Cutting Concerns

- [ ] T027 [P] Verify `apps/admin-portal/README.md` "Portal flag reads" still matches the code after T007, T011 and T018; add one sentence on code-point length limits and the remount rule (open items O-2, O-3). Keep the statement that flags grant nothing (spec Risks row)
- [ ] T028 Record open items O-1 … O-4 (research.md, Open items) in the PR body for the owner, including the spec path mismatch (O-1) and the R-163-10 / R-163-8 interpretation (O-2)
- [ ] T029 Run quickstart.md steps 1–3 on the hosted `quality` job and record the head SHA and results in the PR body

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: none. T002 blocks T005.
- **Foundational (Phase 2)**: after Setup; blocks all stories.
- **US1 (Phase 3)**: T005–T006 before T007.
- **US2 (Phase 4)**: independent of US1; T009 before T011.
- **US3 (Phase 5)**: after Phase 2. T014, T015 and T019, T020, T025 all edit `portal.test.ts`: do them one after another.
- **US4 (Phase 6)**, **US5 (Phase 7)**: after Phase 2; share `portal.test.ts` with US3.
- **Polish (Phase 8)**: after all stories.

### Story completion order

US1 → US2 → US3 → US4 → US5. US1 and US2 touch different files and may run in parallel.

### Parallel Opportunities

- T001 and T002.
- T003 and T004.
- US2: T009 and T010 (different files), in parallel with US1.
- US3: T012 and T013 (read and confirm) in parallel.
- US4: T021 and T022 in parallel with T019–T020.
- Polish: T027 in parallel with T028.

## Parallel Example: User Story 2

```text
Task: "T009 malformed-shape table in apps/admin-portal/src/tests/api/flags.test.ts"
Task: "T010 malformed body as outage in apps/admin-portal/src/tests/modules/flags/reader.test.ts"
```

## Implementation Strategy

### MVP First (User Story 1)

1. Phases 1–2.
2. Phase 3 (US1): AC-163-5 green on hosted CI. This is the only guarantee that the reader never runs in production.
3. Stop and validate.

### Incremental Delivery

1. US2 closes the strict-parsing test gap and the length-counting fix.
2. US3 proves owner binding, denial and remount behaviour.
3. US4 adds portal-level cadence tests.
4. US5 confirms the outage and degraded rules.
5. Polish: docs and open items.
