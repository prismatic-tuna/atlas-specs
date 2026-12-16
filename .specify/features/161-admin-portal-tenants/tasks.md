---
description: "Task list for admin-portal tenant switching and tenant routes"
---

# Tasks: admin-portal tenant switching and tenant routes

**Input**: Design documents from `.specify/features/161-admin-portal-tenants/`

**Prerequisites**: plan.md, spec.md (read-only symlink), research.md, data-model.md, contracts/, quickstart.md

**Tests**: Included. The spec's acceptance criteria AC-161-1…AC-161-5 are defined as tests, and quickstart.md maps each one to a test file.

**Organization**: The spec lists goals and requirements but no prioritized user stories. The stories below come from the spec's three Goals, in the order they are listed, plus R-161-7 (switcher) as a fourth story. P1–P4 are therefore derived, not taken from the spec.

**Brownfield**: The app already exists at `apps/admin-portal/`. The spec's `apps/atlas-monorepo/admin-portal/` path is a typo ([research R0](research.md#r0-where-is-the-app-and-does-it-already-exist)). Do not create that tree. All paths below are relative to the repository root.

**Where checks run (G-1, repository policy)**: Typecheck, build and tests run only in the GitHub-hosted `quality` job (`.github/workflows/ci.yml`). Don't run them on local compute, the retired `atlas-sandbox` VM, or the shared GKE cluster. If hosted Actions is unavailable, queue the run or escalate. "Verify" steps below mean "verified by that CI job".

**Data-model citations**: Tasks cite constrained fields as `data-model.md › Entity.field`. The entity names map to the data-model.md sections as follows: `Membership` → § Membership; `TenantStore` → § Tenant store state (including its module-private state); `TenantEpoch` → § Tenant epoch; `RouteRegistry` → § Route registry (and its § Module route validation); `RouterTenantSlot` → § Router tenant slot; `Persistence` → § Persistence. `TenantStore.committedConfig` and `TenantStore.presentation` cover branding, which is out of scope, so no task changes them.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: US1–US4, defined below

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm the target app and record the open decisions before code changes.

- [ ] T001 Confirm the target is the existing workspace `@atlas/admin-portal` in `apps/admin-portal/package.json`, and that every file in the spec's Delivers list exists under `apps/admin-portal/src/` (research R0). Create nothing under `apps/atlas-monorepo/`.
- [ ] T002 Record the two open reviewer decisions in the PR description, citing `.specify/features/161-admin-portal-tenants/research.md`: R2 (the epoch advances when a switch starts as well as when it commits) and R5 (the logo is shown only for the current tenant). Implement the plan's default for both unless the spec owner rules otherwise.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The breaking signature changes from contracts/tenant-store.md ("Breaking change"). Every story builds on these.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T003 [P] Export a `TenantRouteModule` type (`{ routes: RouteRecordRaw[] }`) from `apps/admin-portal/src/tenants/registry.ts`. Use it in the `satisfies` clause of `tenantRoutes` and as the return type of `tenantRoute()`. Behaviour stays the same: lookup uses own keys only, otherwise `default.routes` (`data-model.md › RouteRegistry.tenantRoutes`, `data-model.md › RouteRegistry.TenantRouteModule`).
- [ ] T004 [P] In `apps/admin-portal/src/router/index.ts`, change `switchTenantRoutes` to `(id, commit, allowed) => Promise<boolean>`. Remove the unused `_navigate` parameter. Return `false` when superseded (`sequence !== latest || !allowed()`) and `true` after `commit` runs (`data-model.md › RouterTenantSlot.latest`). Export a `TenantRoutesInvalidError extends Error` class from this file; it is not thrown yet (US2 uses it).
- [ ] T005 Change `setTenant(id, navigate = true)` in `apps/admin-portal/src/stores/tenant.ts` to `setTenant(id: string): Promise<boolean>`. Call `switchTenantRoutes(id, commit, allowed)` with the new argument order. Resolve `true` only when it returns `true`, and `false` on every other path (early `allowed()` exits, `catch`). Type `error` as `"tenant-not-member" | TenantRoutesInvalidError | unknown` (`data-model.md › TenantStore.error`). Depends on T004.
- [ ] T006 Drop the second argument at the `tenant.setTenant(id, false)` call in `readAccount` in `apps/admin-portal/src/stores/session.ts` (around line 220). Leave the `selectTenant` call (around line 913) and the restore order as they are. Depends on T005.
- [ ] T007 [P] Remove the `false` second argument from every `setTenant(…, false)` call in `apps/admin-portal/src/tests/dashboard-recovery.test.ts`, `apps/admin-portal/src/tests/fixed-route.test.ts`, `apps/admin-portal/src/tests/smoke.test.ts` and `apps/admin-portal/src/tests/tenant-config-activation.test.ts`. Depends on T005.

**Checkpoint**: The new signatures typecheck (hosted `quality` job). Behaviour is otherwise unchanged.

---

## Phase 3: User Story 1 – Switch tenants safely while requests are in flight (Priority: P1) 🎯 MVP

**Goal**: Only members can be selected, and a non-member call is an observable error (R-161-1). A switch aborts the old epoch's requests and rejects late responses (R-161-2). Only the latest switch can commit, and a failed load keeps the previous tenant (R-161-4, the supersede and failure part). There is a hook for future tenant caches (R-161-8).

**Independent Test**: Run `api/client.test.ts` and `stores/tenant.test.ts` in the hosted `quality` job (quickstart scenarios 1–5). A non-member call resolves `false` with `tenant-not-member` and nothing else changes. Old requests are aborted, and a late response is rejected even when the transport ignored the abort. With two quick switches only the last commits. A rejected loader keeps tenant A.

### Tests for User Story 1 ⚠️

> Write these first and make sure they fail (or, for behaviour that already exists, pass) for the right reason before implementing.

- [ ] T008 [P] [US1] Add quickstart scenario 1 to `apps/admin-portal/src/tests/api/client.test.ts`. Start a `me()` request, call `advanceTenantEpoch()`, then resolve the mock transport anyway, ignoring the abort. Assert that the captured signal is aborted, the promise rejects with `kind: "aborted"`, and a request started after the advance succeeds (contracts/tenant-epoch.md E1–E3).
- [ ] T009 [US1] Add quickstart scenarios 2 and 5 to `apps/admin-portal/src/tests/stores/tenant.test.ts`. (2) A request started for tenant A is aborted before B's route loader resolves. (5) `setTenant("not-a-member")` resolves `false`, sets `error === "tenant-not-member"`, leaves `failedTenantId` undefined, and leaves `currentTenantId`, `descriptor`, both `active-tenant` storage keys and `tenantEpoch()` unchanged (contract S1, S2).
- [ ] T010 [US1] Add quickstart scenarios 3 and 4 (loader-rejects variant) to `apps/admin-portal/src/tests/stores/tenant.test.ts`, using controllable mocked loaders for `@/tenants/registry`. (3) `setTenant("A")` and `setTenant("B")` run back to back and A's loader resolves last. A resolves `false` with no `error` set, B resolves `true`, `currentTenantId === "B"`, and storage holds B. (4) With A committed, `setTenant("B")` with a rejecting loader resolves `false`, sets `failedTenantId === "B"` and `error`, keeps `currentTenantId === "A"`, and leaves storage unchanged. Also assert that `switching` is `false` only after the latest call ends (contract S3–S5). Depends on T009 (same file).
- [ ] T011 [US1] Add an `onTenantSwitch` test to `apps/admin-portal/src/tests/stores/tenant.test.ts`. The listener runs once, synchronously, inside the commit with `(previousId, nextId)`. It does not run for a rejected, failed or superseded call. The returned function unsubscribes it. Depends on T010 (same file).

### Implementation for User Story 1

- [ ] T012 [US1] In `setTenant` in `apps/admin-portal/src/stores/tenant.ts`, when `isTenantId(id, session.memberships)` is false: set `error.value = "tenant-not-member"` and return `false`. Do not change `failedTenantId`, `sequence`, `switching`, the epoch or storage (`data-model.md › TenantStore.error`, `data-model.md › TenantStore.failedTenantId`, `data-model.md › Membership.tenantId`).
- [ ] T013 [US1] In `apps/admin-portal/src/stores/tenant.ts`, make sure a superseded call (`!allowed()`) resolves `false` and sets no error. A load failure that is still the latest sets `error` and `failedTenantId` and keeps the existing 401/403 handling (research R7). `switching` resets only when the ending call is still the latest (`data-model.md › TenantStore.switching`, `data-model.md › TenantStore.sequence`). Depends on T012.
- [ ] T014 [US1] Add the module-private `switchListeners` set and `onTenantSwitch(listener): () => void` to `apps/admin-portal/src/stores/tenant.ts` and return it from the store. Inside the commit callback, after the preference is saved, call each listener synchronously with `(previousId, id)` (`data-model.md › TenantStore.switchListeners`; research R6). Don't add a cache. Depends on T013.
- [ ] T015 [P] [US1] Check that `apps/admin-portal/src/api/tenant-epoch.ts` and the tenant-scoped requests (`me`, `tenantConfig`, `flags`) in `apps/admin-portal/src/api/client.ts` match contracts/tenant-epoch.md: `abortOn(tenantSignal)` is applied before `tenant(() => id)`, and `advanceTenantEpoch()` aborts the old controller before replacing it (`data-model.md › TenantEpoch.epoch`, `data-model.md › TenantEpoch.controller`). Change code only if T008 shows a gap.

**Checkpoint**: Scenarios 1–5 pass in CI. US1 is shippable on its own; route registration is still the old dashboard-only behaviour.

---

## Phase 4: User Story 2 – Per-tenant route modules with a default (Priority: P2)

**Goal**: Route modules are resolved by own key, with `default.routes.ts` as the fallback (R-161-3). Their routes are validated, registered with the router and swapped atomically when a switch commits, and the store then navigates to the current path or `/dashboard` (R-161-4). Tenant folders stay isolated (Risks), and tenant routes render only for the verified account of the committed tenant (G-3).

**Independent Test**: Run `tenants.test.ts`, `tenants-boundary.test.ts` and the routing cases in `stores/tenant.test.ts` in CI (quickstart scenarios 3, 4, 6, 7, 8). `orca` gets its module and every other id, including inherited names, gets the default. Only the committed tenant's routes are registered. Reserved names or paths keep the previous tenant. Navigation keeps the full path or falls back to `/dashboard`.

### Tests for User Story 2 ⚠️

- [ ] T016 [P] [US2] Add quickstart scenario 7 to `apps/admin-portal/src/tests/tenants.test.ts`. `tenantRoute(id)` returns the orca loader for `orca`, and the `default.routes` loader for `new-tenant`, `constructor`, `toString`, `__proto__` and `hasOwnProperty` (AC-161-3).
- [ ] T017 [P] [US2] Create `apps/admin-portal/src/tests/tenants-boundary.test.ts` (quickstart scenario 8). Load every `src/**/*.{ts,vue}` file as raw text with `import.meta.glob(..., { query: "?raw", import: "default", eager: true })`. Fail on any `@/tenants/<id>/` import outside `src/tenants/registry.ts` and that tenant's own folder (contracts/route-modules.md § Isolation).
- [ ] T018 [US2] Add routing cases to `apps/admin-portal/src/tests/stores/tenant.test.ts`. (a) Extend scenario 3: after the quick switches, the router has only B's non-`Dashboard` routes. (b) Scenario 4, reserved variant: B's module reuses a reserved name or path, so `setTenant("B")` resolves `false`, `error` is a `TenantRoutesInvalidError`, and A's routes stay registered. (c) Scenario 6: on `/orca-only?x=1#h`, switching to a tenant without that path lands on `/dashboard`; on a path the new tenant has, the full path is kept, query and hash included. Depends on T011 (same file).
- [ ] T019 [P] [US2] Add a render-gate case to `apps/admin-portal/src/tests/fixed-route.test.ts`. A module route other than `Dashboard` does not render while `session.account?.tenantId !== tenant.currentTenantId`, and renders once they match (research R3, "Render gate").

### Implementation for User Story 2

- [ ] T020 [US2] Add `validateTenantRoutes(routes)` to `apps/admin-portal/src/router/index.ts`, implementing `data-model.md › RouteRegistry.TenantRouteModule` as constrained by § Module route validation. Throw `TenantRoutesInvalidError` on failure. Call it on the loaded module before the superseded check, so an invalid module fails as a load error in `setTenant` (`data-model.md › TenantStore.error`).
- [ ] T021 [US2] Add module-level `removeActive` handles to `apps/admin-portal/src/router/index.ts`. In the same synchronous block, after the superseded check: call each previous `remove()`, `router.addRoute(record)` every module route except the one named `Dashboard`, store the new handles, then call `commit(routes)` (`data-model.md › RouterTenantSlot.removeActive`, `data-model.md › RouterTenantSlot.latest`). The commit callback in `apps/admin-portal/src/stores/tenant.ts` keeps setting `descriptor` with all module routes, so `navItems` is unchanged (`data-model.md › TenantStore.descriptor`, `data-model.md › TenantStore.navItems`). Depends on T020.
- [ ] T022 [US2] After the commit in `switchTenantRoutes` in `apps/admin-portal/src/router/index.ts`, call `router.replace(target)` and then return `true`. `target` is `router.currentRoute.value.fullPath` unless `router.resolve(fullPath).name === "NotFound"`, in which case it is `/dashboard` (contract S6; research R3). Depends on T021.
- [ ] T023 [P] [US2] Tighten the tenant `RouterView` condition in `apps/admin-portal/src/App.vue` so it also requires `session.account?.tenantId === tenant.currentTenantId` (G-3; research R3).

**Checkpoint**: Scenarios 3, 4, 6, 7 and 8 and the regression suites (scenario 13) pass in CI.

---

## Phase 5: User Story 3 – Remember the tenant per tab and restore safely (Priority: P3)

**Goal**: The active tenant is per tab in `sessionStorage`, and `localStorage` gives a new tab its starting choice (R-161-5, D-161-2). Restore tries the saved tenant only if it is still a membership, then the remaining memberships in order. There is no hard-coded default (R-161-6, G-3).

**Independent Test**: Run `stores/tenant.test.ts` (scenario 11) and `stores/session.test.ts` (scenarios 9 and 10) in CI. Two tabs keep their own tenants, a new tab starts from the last-used tenant, and a throwing `getItem` counts as empty. A removed saved tenant is never requested, and with nothing saved the first membership is tried first.

### Tests for User Story 3 ⚠️

- [ ] T024 [P] [US3] Add quickstart scenarios 9 and 10 to `apps/admin-portal/src/tests/stores/session.test.ts`. (9) Saved `C` is not a membership and memberships are `[A, B]`: `C` is never requested, A is tried first and commits, and if A's `/me` returns 403 then B commits. (10) Nothing is saved and memberships are `[B, A]`: B is tried first (AC-161-4).
- [ ] T025 [US3] Extend the existing two-tab test in `apps/admin-portal/src/tests/stores/tenant.test.ts` (quickstart scenario 11): tabs have separate `sessionStorage` and a shared `localStorage`. A switch in tab B leaves tab A unchanged, a new tab starts from the last-used tenant, a throwing `getItem` counts as empty, and with no stored value `currentTenantId === ""` (contract S7). Depends on T018 (same file).

### Implementation for User Story 3

- [ ] T026 [US3] In `apps/admin-portal/src/stores/tenant.ts`, replace the initial read with a safe helper. Try `sessionStorage.getItem("active-tenant")`, then `localStorage.getItem("active-tenant")`, each in its own try/catch where a throw counts as `null`. Initialise `currentTenantId` to that value or `""`, and remove the `"orca"` fallback (`data-model.md › TenantStore.currentTenantId`, `data-model.md › Persistence.sessionStorage`, `data-model.md › Persistence.localStorage`). Keep the existing safe writes in the commit.
- [ ] T027 [US3] Check that `restore()`, `loadAccount` and `readAccount` in `apps/admin-portal/src/stores/session.ts` build `[saved, ...memberships]` candidates, de-duplicate them, and skip `""` and non-members before any request (data-model.md § Restore order; `data-model.md › Membership.tenantId`). Change code only if T024 shows a gap. Depends on T026.
- [ ] T028 [US3] Update existing suites that relied on the implicit `"orca"` starting tenant so they set memberships or `sessionStorage["active-tenant"]` explicitly, in `apps/admin-portal/src/tests/smoke.test.ts`, `apps/admin-portal/src/tests/fixed-route.test.ts`, `apps/admin-portal/src/tests/dashboard-recovery.test.ts`, `apps/admin-portal/src/tests/tenant-config-activation.test.ts`, `apps/admin-portal/src/tests/tenant-presentation.test.ts` and `apps/admin-portal/src/tests/stores/session.test.ts`. Fix the tests, not the fail-closed default (plan, Risks). Depends on T026.

**Checkpoint**: Scenarios 9–11 and all existing suites pass in CI.

---

## Phase 6: User Story 4 – Accessible tenant switcher (Priority: P4)

**Goal**: The switcher lists memberships by label, falling back to tenant id, with the current tenant's logo. It is keyboard operable and marks the current tenant, and it passes an automated accessibility check (R-161-7, AC-161-5).

**Independent Test**: Run `components/TenantSwitcher.test.ts` in CI (quickstart scenario 12). axe reports zero violations, the options read `Orca` and `acme`, the current tenant is `selected`, and the accessible name is "Tenant".

### Setup for User Story 4

- [ ] T029 [US4] Add `axe-core` to `devDependencies` in `apps/admin-portal/package.json` with an exact version (no `^`/`~`), and commit the updated root `package-lock.json` (G-7; research R4). This needs `npm install`, a network command. Run it only in an implementation environment where network access is authorised; it was not run while generating these tasks. The hosted `quality` job's `npm ci` verifies the lockfile.

### Tests for User Story 4 ⚠️

- [ ] T030 [US4] Create `apps/admin-portal/src/tests/components/TenantSwitcher.test.ts` (quickstart scenario 12). Mount `TenantSwitcher` with `createApp` in jsdom, as the existing tests do, with memberships `[{ tenantId: "orca", label: "Orca", logoUrl }, { tenantId: "acme" }]`. Run `axe.run(element, { rules: { "color-contrast": { enabled: false } } })` and expect `violations` to equal `[]`. Assert the accessible name "Tenant", option text `Orca`/`acme` (label falls back to `tenantId`), the current tenant `selected`, a native focusable `<select>`, a decorative `<img alt="">` hidden after an `error` event, and nothing rendered with no memberships (contracts/tenant-switcher.md). Depends on T029.

### Implementation for User Story 4

- [ ] T031 [US4] Check `apps/admin-portal/src/components/TenantSwitcher.vue` against contracts/tenant-switcher.md: option text `label || tenantId` (`data-model.md › Membership.label`), value `tenantId` (`data-model.md › Membership.tenantId`), and a decorative logo for the current tenant only, hidden on error (`data-model.md › Membership.logoUrl`). Make no functional change unless T030 reports a violation. If it does, fix the markup only, and keep the native `AtlasSelect`.

**Checkpoint**: All four stories work; AC-161-1…AC-161-5 are covered.

---

## Phase 7: Polish & Cross-Cutting Concerns

- [ ] T032 [P] Update the `setTenant` paragraph in `apps/admin-portal/README.md`: it resolves a boolean, reports `tenant-not-member`, validates reserved route names and paths, navigates after commit, and exposes `onTenantSwitch`. Restate the R-161-8 rule there: a future tenant cache keys entries by tenant id and evicts the previous tenant in an `onTenantSwitch` listener.
- [ ] T033 Search `apps/admin-portal/src/` for leftovers, as a text search only: no `setTenant(` call with two arguments, no `"orca"` fallback in `apps/admin-portal/src/stores/tenant.ts`, and no `_navigate` in `apps/admin-portal/src/router/index.ts`.
- [ ] T034 Push the task branch and open or update the PR so the hosted `quality` job (`.github/workflows/ci.yml`) runs `npm ci`, `npm run typecheck`, `npm run build` and `npm test`. Confirm all scenarios in `.specify/features/161-admin-portal-tenants/quickstart.md` pass there. If hosted Actions is unavailable, queue or escalate; never fall back to local, VM or GKE compute. Don't merge without explicit authorization and all review gates.
- [ ] T035 [P] In the PR description, note for the spec owner that `apps/atlas-monorepo/admin-portal/` in the spec's Delivers field and AC-161-1 should read `apps/admin-portal/` (research R0). Don't edit `specs/161-admin-portal-tenants.md` here.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies.
- **Foundational (Phase 2)**: Depends on Setup. Blocks every story. T004 → T005 → T006 and T007; T003 runs in parallel with T004.
- **US1 (Phase 3)**: Depends on Phase 2.
- **US2 (Phase 4)**: Depends on Phase 2. In practice it follows US1, because T018 extends tests written in T010 and T021 edits the commit block that T014 extends.
- **US3 (Phase 5)**: Depends on Phase 2. T025/T026 share `stores/tenant.test.ts` and `stores/tenant.ts` with US1/US2, so run it after them, or merge the edits carefully. T024 and T027 (`session.ts`/`session.test.ts`) are independent of US1/US2.
- **US4 (Phase 6)**: Depends only on Phase 2. It touches files no other story touches and can run in parallel with US1–US3.
- **Polish (Phase 7)**: Depends on every story being complete.

### User Story Dependencies

```text
Phase 1 → Phase 2 ─┬─► US1 (P1) ─► US2 (P2) ─► US3 (P3, tenant.ts parts) ─┐
                   ├─► US3 (session.ts parts: T024, T027) ────────────────┤
                   └─► US4 (P4) ──────────────────────────────────────────┴─► Phase 7
```

The behaviour of each story is independently testable. The ordering above only avoids edit conflicts in the shared files `apps/admin-portal/src/stores/tenant.ts`, `apps/admin-portal/src/router/index.ts` and `apps/admin-portal/src/tests/stores/tenant.test.ts`.

### Within Each User Story

- Write tests first. They should fail for missing behaviour, or pass for behaviour that already exists, which the plan identifies.
- `router/index.ts` changes come before the `tenant.ts` commit callback changes that depend on them.
- Each story finishes at its checkpoint, verified by the hosted `quality` job.

## Parallel Opportunities

- Phase 2: T003 ∥ T004; then T006 ∥ T007 after T005.
- US1: T008 (client.test.ts) ∥ T009–T011 (tenant.test.ts); T015 ∥ T012–T014.
- US2: T016 ∥ T017 ∥ T019 ∥ T023; T020 → T021 → T022 run in sequence (same file).
- US3: T024 ∥ T025.
- US4: the whole phase can run in parallel with US1–US3.
- Polish: T032 ∥ T035.

## Parallel Example: User Story 2

```text
Task: "T016 [US2] Inherited-key registry tests in apps/admin-portal/src/tests/tenants.test.ts"
Task: "T017 [US2] Cross-tenant import boundary test in apps/admin-portal/src/tests/tenants-boundary.test.ts"
Task: "T019 [US2] Render-gate case in apps/admin-portal/src/tests/fixed-route.test.ts"
Task: "T023 [US2] Tighten RouterView gate in apps/admin-portal/src/App.vue"
```

## Parallel Example: User Story 1 + User Story 4

```text
Worker A: T008 → T009 → T010 → T011 → T012 → T013 → T014 (US1)
Worker B: T029 → T030 → T031 (US4, separate files)
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1 → Phase 2 (signature changes; existing suites still pass in CI).
2. Phase 3 (US1): R-161-1 is observable, R-161-2 is proven against an ignored abort, only the latest switch commits, and a failed load keeps the old tenant.
3. **Stop and validate** in the hosted `quality` job (AC-161-1, AC-161-2 loader-failure case).

### Incremental Delivery

1. US1: safe switching (MVP).
2. US2: tenant routes actually reach the router, with navigation and fail-closed validation (AC-161-2 complete, AC-161-3).
3. US3: per-tab memory and restore without a hard-coded default (AC-161-4).
4. US4: switcher accessibility check (AC-161-5). This can land at any point after Phase 2.
5. Polish: README, leftover search, full CI run and the PR note.

## Notes

- `[P]` means different files and no dependency on an incomplete task.
- Never edit `.specify/features/161-admin-portal-tenants/spec.md`; it is a symlink to the approved spec.
- `src/api/tenant-epoch.ts`, `src/api/client.ts` and `src/components/TenantSwitcher.vue` are expected to need no functional change. Edit them only if a new test shows a gap.
- Don't add a tenant data cache (R-161-8 only needs the hook) and don't touch branding (`committedConfig`, `presentation`, `src/api/tenant-config.ts`).
