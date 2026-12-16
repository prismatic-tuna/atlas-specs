---
description: "Task list for SPEC-119 atlas-vue access policy (gap closure)"
---

# Tasks: atlas-vue access policy

**Input**: Design documents from `.specify/features/119-atlas-vue-access-policy/`

**Prerequisites**: plan.md, spec.md (symlink, read-only), research.md, data-model.md, contracts/policy-entry.md, contracts/deny-matrix.md, quickstart.md

**Tests**: Included. The spec's acceptance criteria (AC-119-1 … AC-119-4) require unit, type, build-output and size tests, and contracts/deny-matrix.md requires one test per row.

**Organization**: The spec has no explicit "User Story / Priority" sections. The stories below are derived from its Goals and acceptance criteria and ordered by risk. US1 closes the security-relevant gap (a token alone counts as signed in), so it is the MVP.

**Where checks run**: Every build, test and check runs on the GitHub-hosted `quality` job in `.github/workflows/ci.yml` (constitution G-1, root AGENTS.md, research R9). Do not run them on agent compute, a VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate.

**Scope guard**: Do not edit `spec.md`, `packages/libs/atlas-vue/src/policy/router.ts`, `packages/libs/atlas-vue/AGENTS.md`, other specs, build config or package exports. Never change `POLICY_CAP`.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1–US4)
- All source paths are relative to the repository root. `PKG` = `packages/libs/atlas-vue`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm the preconditions the plan relies on. Both tasks are read-only.

- [ ] T001 Confirm that the hosted `quality` job in `.github/workflows/ci.yml` runs on `ubuntu-latest` and runs `build` before `npm test`, so that the size and registry tests can read `PKG/dist/` (research R9). This task is read-only. If the job is missing or disabled, stop and escalate instead of editing the workflow.
- [ ] T002 [P] Confirm that the only in-repo callers of `jwtClaims` are `PKG/src/tests/policy/policy.test.ts` and `docs/policy.md` (research R11). This task is read-only. Report any other caller in the PR body. Do not edit callers outside this feature's scope.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Make one dev-warning factory available to both the store (US2) and the `jwtClaims` adapter (US1).

**⚠️ CRITICAL**: US1 and US2 both depend on this phase.

- [ ] T003 Create `PKG/src/policy/warn.ts` and move `createWarn()` into it unchanged from `PKG/src/policy/store.ts:33`. It returns `(id, message)`, deduplicates by id per instance, emits only when `isDev()` from `@atlas-vue/utils` is true, prefixes messages with `[atlas-vue/policy] ` and has JSDoc (research R8). Import with `@atlas-vue/*` aliases, never `../`.
- [ ] T004 Update `PKG/src/policy/store.ts` to import `createWarn` from `./warn` and delete the local copy. This must not change behaviour: the existing warn ids `read`, `ready`, `missing`, `type:<name>` and `throw:<name>` stay the same. Depends on T003.

**Checkpoint**: The store and adapters can share `createWarn`. User stories can start.

---

## Phase 3: User Story 1 - An unverified or expired token never counts as signed in (Priority: P1) 🎯 MVP

**Goal**: `jwtClaims(getToken, { verified, roles?, permissions? })` keeps the identity not ready until `verified()` first returns exactly `true`. It reads as signed out whenever `verified()` is not `true` or the token is missing, malformed or expired. An expiring token flips a mounted `useCan` to `false` at `exp` (R-119-8, D-119-2, AC-119-2).

**Independent Test**: Run `PKG/src/tests/policy/policy.test.ts` in the hosted job and check deny-matrix rows D14–D20 plus the existing `jwtClaims` allow cases. A reactive `verified` ref going false → true → false makes checks deny `unauthenticated` → allow → deny. With fake timers, `useCan` goes from true to false at `exp` with no other trigger.

### Tests for User Story 1

> Write these first. They must fail against the current `jwtClaims` before T009–T015 land.

- [ ] T005 [US1] Update the existing `describe("jwtClaims")` block in `PKG/src/tests/policy/policy.test.ts` (around line 320) to the new signature. Every call passes `{ verified: () => true }`, and the custom-claim-names case passes `roles` / `permissions` in the same options object. The valid, malformed, expired, missing, space-separated and array claim cases must keep their current assertions.
- [ ] T006 [US1] Add tests for deny-matrix rows D14, D15 and D20 in `PKG/src/tests/policy/policy.test.ts`:
  - D14: with a reactive `verified` ref set to `false`, `usePolicy().ready` is `false` and every check denies with reason `unauthenticated` and the root node.
  - Setting the ref to `true` makes it ready and lets checks pass.
  - D20: setting the ref back to `false` makes checks deny `unauthenticated` again.
  - D15: a throwing `verified` denies and warns id `verified` exactly once.
- [ ] T007 [US1] Add check-level tests for deny-matrix rows D16, D17 and D18 in `PKG/src/tests/policy/policy.test.ts`. Today only `read()` is covered. With `verified` returning `true`, a missing, malformed or expired token gives a `check(...)` result with reason `unauthenticated` and the failing node.
- [ ] T008 [US1] Add a test for deny-matrix row D19 in `PKG/src/tests/policy/policy.test.ts` using `vi.useFakeTimers()`. With a mounted `useCan` and a token whose `exp` is in the future, `.value` is `true`. Advancing the clock to `exp` makes it `false` with no other reactive change. Add a second case where `exp` is beyond 2³¹−1 ms: the clamped timer fires early, and re-reading re-arms it rather than signing the user out early.

### Implementation for User Story 1

- [ ] T009 [US1] In `PKG/src/policy/adapters.ts`, add the exported `JwtClaimsOptions` interface with JSDoc, as in contracts/policy-entry.md. Its fields are `data-model.md` `JwtClaimsOptions.verified`, `JwtClaimsOptions.roles` and `JwtClaimsOptions.permissions`. Replace the `JwtClaimNames` interface with `/** @deprecated Use JwtClaimsOptions. */ type JwtClaimNames = Pick<JwtClaimsOptions, "roles" | "permissions">` (research R11; this is type-only and costs no runtime bytes).
- [ ] T010 [US1] In `PKG/src/policy/adapters.ts`, replace the three inline signed-out object literals with one frozen module-level signed-out identity and reuse it everywhere (`data-model.md` "Signed-out identity", using `Identity.authenticated`, `Identity.roles` and `Identity.permissions`; research R7 size saving).
- [ ] T011 [US1] In `PKG/src/policy/adapters.ts`, make the second parameter of `jwtClaims(getToken, options)` required and gate it on `verified` (research R4), following `data-model.md` `JwtClaimsOptions.verified` and `IdentityAdapter.ready`:
  - Expose `ready: Promise<void>`. It resolves through a Vue `watchEffect` the first time `verified()` returns exactly `true`, and the watcher then stops.
  - `read()` returns the signed-out identity whenever `verified()` is not exactly `true`.
  - If `verified()` throws, treat it as `false` and warn id `verified` through a per-adapter `createWarn()` from `./warn`. Keep the message short.

  Depends on T003 and T009.

- [ ] T012 [US1] In `PKG/src/policy/adapters.ts`, keep and tidy the verified read path so it maps a valid payload to an authenticated identity:
  - Set `data-model.md` `Identity.authenticated` to `true`.
  - Set `Identity.userId` from `sub`.
  - Fill `Identity.roles` and `Identity.permissions` from the claims named by `JwtClaimsOptions.roles` and `JwtClaimsOptions.permissions`.
  - Set `Identity.claims` to the raw payload.
  - Never set `Identity.tenantId`: it is supplied by the app's adapter, not by `jwtClaims`.

  Treat as signed out a missing token, a malformed token (as defined in data-model.md "jwtClaims session", which includes a payload that is not a plain object) and a numeric `exp` ≤ now. Never verify a signature and never make network calls (contract C4). Depends on T010 and T011.

- [ ] T013 [US1] In `PKG/src/policy/adapters.ts`, implement `subscribe(listener)` (`data-model.md` `IdentityAdapter.subscribe`) and the expiry timer (data-model.md "Expiry timer", research R5):
  - On each authenticated read with a numeric `exp`, clear any pending timeout and arm one for `min(exp − now, 2³¹−1 ms)` that notifies all listeners.
  - The function `subscribe` returns removes the listener and clears the timer once no listeners remain.
  - Rewrite the `jwtClaims` JSDoc: drop "follows the token getter, not the clock" and describe `verified`, readiness and expiry.

  Depends on T012.

- [ ] T014 [US1] In `PKG/src/policy/index.ts`, also export `type JwtClaimsOptions` from `./adapters` and keep `type JwtClaimNames` exported.
- [ ] T015 [US1] Check that `PKG/src/policy/store.ts` calls `adapter.subscribe`, bumps `data-model.md` `PolicyStore.version` on each notification, and calls the returned unsubscribe on app unmount (`IdentityAdapter.subscribe`). Change the store only if one of these is missing.
- [ ] T016 [P] [US1] Update `docs/policy.md`:
  - Rewrite the `jwtClaims` bullet (line 64) to show `jwtClaims(getToken, { verified, roles?, permissions? })`.
  - State that `verified` is required and must read reactive state, that the identity is not ready until `verified()` first returns `true`, that `ready` stays `true` after a later flip to `false` while checks still deny (research R4 known limitation), and that expiry now follows the clock.
  - Add a migration note for callers of the old one-argument or `JwtClaimNames` form.
  - Keep the line 8 warning that `jwtClaims` decodes and never verifies.

**Checkpoint**: Rows D14–D20 pass, and existing `jwtClaims` allow cases pass with `verified`. The constitution's G-3 fail-closed rule is restored for tokens.

---

## Phase 4: User Story 2 - Every deny path denies with the right reason and warns once (Priority: P2)

**Goal**: Every deny case in R-119-4 denies with the reason and rule given in contracts/deny-matrix.md. The 32-level depth boundary is exact, and each problem is warned once in development only (R-119-4, R-119-5, R-119-9, AC-119-1).

**Independent Test**: Run `PKG/src/tests/policy/policy.test.ts` in the hosted job and check rows D1–D13 and D21. Rules nested 32 levels deep evaluate, and rules nested 33 levels deep deny, for arrays and for `all`/`any`/`not`. A repeated problem prints one prefixed warning, and nothing prints when `isDev()` is false.

### Tests for User Story 2

- [ ] T017 [US2] In `PKG/src/tests/policy/policy.test.ts`, check that each existing test for rows D1–D7 and D10–D13 asserts `data-model.md` `PolicyResult.allowed`, `PolicyResult.reason` and `PolicyResult.rule` exactly as in contracts/deny-matrix.md. Add any missing assertion. For D1–D3, also assert `PolicyStore.ready` and `PolicyStore.settled` (data-model.md "Store readiness"). For D4, use a throwing `IdentityAdapter.read`. Tag each test with its row id (for example `// D4`) so every row maps to a test.
- [ ] T018 [US2] Add depth-boundary tests for rows D8 and D9 in `PKG/src/tests/policy/policy.test.ts`. Use rules nested exactly 32 and exactly 33 levels deep (root = level 1), built once from nested arrays and once from `all`/`any`/`not` nodes, with passing leaves. 32 levels evaluates to allowed. 33 levels denies with reason `forbidden` when the identity is authenticated and `unauthenticated` when it isn't.
- [ ] T019 [US2] Add tests for row D21 in `PKG/src/tests/policy/policy.test.ts`. Trigger the same problem twice on one store (for example a predicate that throws) and assert that `console.warn` is called once with a message starting `[atlas-vue/policy] `. With `isDev` from `@atlas-vue/utils` mocked to `false`, assert that nothing is printed.

### Implementation for User Story 2

- [ ] T020 [US2] Fix the off-by-one depth limit in `PKG/src/policy/expr.ts` (research R6; the `data-model.md` `PolicyNode.of` depth rule). Count the root as level 1 so that level 33 or deeper is invalid or failed, in both `toNode` (`path.length > MAX_DEPTH`, line 68) and `passes` (`depth > MAX_DEPTH`, line 86). Keep `denying` (line 153) and `describe` (line 194) consistent with the same counting. Keep `MAX_DEPTH = 32`.
- [ ] T021 [US2] In `PKG/src/policy/expr.ts`, check the remaining fail-closed paths against the tests from T017:
  - an unknown `data-model.md` `PolicyNode.kind` fails the whole check;
  - a non-boolean predicate result, including a promise (consume it so it can't cause an unhandled rejection), sets `failed`;
  - `not(...)` never turns `failed` into an allow;
  - `PolicyRules` lookup uses own properties only.

  Change code only where a test from T017 fails.

**Checkpoint**: Every row D1–D13 and D21 maps to a passing test, and the depth boundary is pinned.

---

## Phase 5: User Story 3 - Rule names are checked by TypeScript (Priority: P3)

**Goal**: An app that writes `declare module "atlas-vue/policy" { interface PolicyRegistry { names: … } }` gets a compile error for any unregistered rule name, proven against the built `dist` types (R-119-7, AC-119-3, contract C5, research R10).

**Independent Test**: In the hosted job, after `build`, `PKG/src/tests/policy/registry.test.ts` compiles the consumer fixture. Registered names give no diagnostics, and the single misspelled name gives exactly one assignability diagnostic. `types.test-d.ts` still passes unaugmented under `typecheck`.

### Tests for User Story 3

- [ ] T022 [P] [US3] Create `PKG/src/tests/policy/fixtures/registry-consumer.ts`. Augment `"atlas-vue/policy"` with `data-model.md` `PolicyRegistry.names` = `"billing.manage" | "users.invite" | "trial"`, exactly as in the contracts/policy-entry.md consumer example. Use the registered names with `useCan`, `usePolicy().can` / `.check`, `all`, `any`, `not` and as `PolicyRules` keys in `policies({ rules })`. Include exactly one misspelled use, `useCan("user.invite")`, on its own line and without `@ts-expect-error`.
- [ ] T023 [P] [US3] Add `"src/tests/policy/fixtures"` to the `exclude` list in `PKG/tsconfig.test.json`. Otherwise its augmentation would apply to the whole program and break the unaugmented `AtlasPolicy` check in `PKG/src/tests/policy/types.test-d.ts`, which stays unchanged.
- [ ] T024 [US3] Create `PKG/src/tests/policy/registry.test.ts`. Use the TypeScript compiler API to compile the fixture from T022, resolving `atlas-vue/policy` through the package `exports` to `PKG/dist/src/policy.d.ts`. Fail with a clear "run build first" message if `dist` is missing. Assert:
  - no diagnostics on lines that use registered names;
  - exactly one "not assignable" diagnostic, on the misspelled line.

  JSDoc and lint rules apply. Depends on T022 and T023.

### Implementation for User Story 3

- [ ] T025 [US3] This task applies only if T024 shows the augmentation doesn't merge through the `export *` chain. In that case, add `export type { PolicyRegistry } from "@atlas-vue/policy";` to `PKG/src/policy.ts` (research R10 fallback) and re-run in the hosted job. If T024 passes, mark this task done with no change.

**Checkpoint**: AC-119-3 is proven against the published specifier.

---

## Phase 6: User Story 4 - The policy entry stays isolated and within budget (Priority: P4)

**Goal**: The policy entry imports no component, the root entry contains no policy code, and `policy.js` plus its exclusive chunks stay within the existing cap (R-119-10, AC-119-4, contract C6, research R7).

**Independent Test**: In the hosted job, after `build`, `PKG/src/tests/policy/bundleSize.test.ts` passes with `POLICY_CAP` unchanged at 4,420 B raw and 1,960 B gzip-9. It also checks that the policy import closure contains no component chunk and that `atlas-vue.js` contains no policy references.

### Tests for User Story 4

- [ ] T026 [US4] Add a test to `PKG/src/tests/policy/bundleSize.test.ts` that walks the static import closure of `dist/policy.js`. It asserts that no file in the closure matches `chunks/composables-*` and that no component module is reachable (contract C6). Keep the existing size and root-isolation tests and the `POLICY_CAP` constant byte-for-byte unchanged.

### Implementation for User Story 4

- [ ] T027 [US4] Review the US1 and US2 additions in `PKG/src/policy/adapters.ts`, `PKG/src/policy/warn.ts` and `PKG/src/policy/expr.ts` for size (research R7):
  - one shared `createWarn`;
  - one frozen signed-out identity;
  - short warning strings;
  - no new runtime imports beyond `vue` and `isDev`.

  If the hosted size test fails, stop and report the exact raw and gzip bytes to the package owner in the PR. Never edit `POLICY_CAP`.

**Checkpoint**: AC-119-4 is green with the cap unchanged.

---

## Phase 7: Polish & Cross-Cutting Concerns

- [ ] T028 [P] Make sure every public export in `PKG/src/policy/adapters.ts`, `PKG/src/policy/index.ts` and `PKG/src/policy/warn.ts` has JSDoc (contract C7). In every changed file under `PKG/src/policy/` and `PKG/src/tests/policy/`, check that there are no `../` imports and no `any`.
- [ ] T029 Validate against `.specify/features/119-atlas-vue-access-policy/quickstart.md` on the hosted `quality` job:
  - Every scenario row and every "Done when" item holds.
  - Each deny-matrix row D1–D21 maps to a passing test.
  - The final head SHA is in the PR body.
  - The PR body also includes the `jwtClaims` migration note, the stale "CI is currently disabled" text in `PKG/AGENTS.md` flagged to the owner but not edited, and the other spec's `jwtClaims(session)` example reported but not edited.

  Do not merge. Merging needs explicit owner authorisation and all gates passing.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies. Both tasks are read-only.
- **Foundational (Phase 2)**: Depends on Setup. It blocks US1 (the adapter uses `createWarn`) and US2 (the store's warn-once path).
- **US1 (Phase 3)**: Depends on Phase 2.
- **US2 (Phase 4)**: Depends on Phase 2. It doesn't depend on US1 functionally. Both phases edit `policy.test.ts`, so run their test tasks one after the other.
- **US3 (Phase 5)**: Needs only the existing `dist` build and doesn't depend on US1 or US2. Run it last before Polish if US1 changes the exported types, so that the fixture compiles against the final API.
- **US4 (Phase 6)**: T026 can be written at any time. T027 needs US1 and US2 to be complete, because it measures their bytes.
- **Polish (Phase 7)**: Depends on all stories.

### User Story Dependencies

- **US1 (P1)**: Phase 2 → T005–T008 (tests) → T009 → T010 → T011 → T012 → T013 → T014, T015; T016 can run in parallel at any time.
- **US2 (P2)**: Phase 2 → T017–T019 (tests) → T020, T021.
- **US3 (P3)**: T022 ∥ T023 → T024 → T025 (only if needed).
- **US4 (P4)**: T026; then T027 after US1 and US2.

### Within Each User Story

- Write the tests first and confirm they fail against current code. The exception is T017: those rows mostly pass already, and it only tightens their assertions.
- Tasks on the same file run in order: `adapters.ts` T009→T013; `policy.test.ts` T005→T008, then T017→T019; `expr.ts` T020→T021.

### Parallel Opportunities

- T002 ∥ T001.
- T016 (`docs/policy.md`) ∥ any US1 task.
- T022 ∥ T023, and both ∥ all US1 and US2 tasks.
- T026 (`bundleSize.test.ts`) ∥ US1, US2 and US3 tasks.
- T020 (`expr.ts`) ∥ T009–T015 (`adapters.ts`, `index.ts`, `store.ts`) once T004 is done.
- T028 is marked [P] but must follow all implementation tasks.

---

## Parallel Example: User Story 1

```text
# One worker on the adapter, another on docs:
Task: "T009–T013 jwtClaims options, verified gating, expiry timer in PKG/src/policy/adapters.ts"
Task: "T016 Update jwtClaims bullet and migration note in docs/policy.md"
```

## Parallel Example: Cross-story

```text
# After Phase 2, these touch disjoint files:
Task: "T011 verified gating in PKG/src/policy/adapters.ts"            # US1
Task: "T020 depth off-by-one in PKG/src/policy/expr.ts"                # US2
Task: "T022 registry consumer fixture in PKG/src/tests/policy/fixtures/registry-consumer.ts"  # US3
Task: "T026 component-free closure test in PKG/src/tests/policy/bundleSize.test.ts"           # US4
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1 (read-only checks), then Phase 2 (`warn.ts`).
2. Phase 3 (US1): `verified` gating plus expiry. This removes the security-relevant "a token alone is signed in" gap.
3. **STOP and VALIDATE** on the hosted `quality` job: D14–D20 and the existing `jwtClaims` tests pass, and the size test is still green.

### Incremental Delivery

1. Setup + Foundational → US1 (MVP, fail-closed tokens).
2. US2 → exact depth boundary, every deny row asserted, warn-once proven.
3. US3 → registry augmentation proven against `dist`.
4. US4 → closure test and final size check.
5. Polish → JSDoc and import hygiene, quickstart validation, PR body. Do not merge without explicit owner authorisation.

---

## Notes

- `[P]` means a different file with no dependency on an incomplete task.
- data-model.md is the canonical source for field rules. Tasks cite `Entity.field` instead of restating those rules.
- The existing file names are kept: `expr.ts` stands for the Design tree's `rules.ts`, and `adapters.ts` for `identity.ts` (research R2). Tests live in `PKG/src/tests/policy/` (research R3).
- Out of scope: `router.ts`, route guards, server-side authorisation, renaming files, and editing other specs or `PKG/AGENTS.md`.
