---
description: "Task list for atlas-vue route guards"
---

# Tasks: atlas-vue route guards

**Input**: Design documents from `.specify/features/154-atlas-vue-route-guards/`

**Prerequisites**: plan.md, spec.md (read-only symlink), research.md, data-model.md, contracts/router-entry.md, contracts/gate-entries.md, quickstart.md

**Tests**: Included. The spec's acceptance criteria (AC-154-1 … AC-154-8) are defined as router tests, a type check and a size test. Write each new test first and confirm on hosted CI that it fails before you implement the change.

**Organization**: The spec lists Goals and acceptance criteria, but no prioritized user stories. The stories below come from the spec's Goals and are ranked by the ACs they deliver. Most of the feature already exists (research.md, Finding 0). Many tasks therefore say **verify**: read the existing code against the cited contract or field, and change it only where it differs. When it differs, add a failing test first.

**Execution rules (apply to every task)**:

- All paths are relative to the repository root. The package root is `packages/libs/atlas-vue/` (shortened to `atlas-vue/` below).
- Builds, tests and checks run **only** on the GitHub-hosted `quality` job (`.github/workflows/ci.yml`). Do not run them on agent compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue the run or escalate (constitution G-1, root `AGENTS.md`).
- Never edit `.specify/features/154-atlas-vue-route-guards/spec.md` (a read-only symlink).
- Never change a size cap (D59). Only the owner sets caps.
- Use `@atlas-vue/...` aliases (no `../` imports). Add JSDoc to every public export, and avoid `any` (package `AGENTS.md`).
- Merge requires explicit owner authorisation, a completed CodeRabbit review of the current head, and passing checks. These tasks grant no merge authority.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: The user story the task belongs to (US1–US4)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm that the wiring for the three entries matches the plan. No new project structure is needed (plan.md, Structure Decision).

- [ ] T001 Verify that `atlas-vue/package.json` exports `./router`, `./flags/router` and `./policy/router` (types resolve to `dist/src/router.d.ts`, `dist/src/flags/router.d.ts` and `dist/src/policy/router.d.ts`), declares `vue-router` as an optional peer `^5`, and has dev dependency `vue-router ^5.5.3`. Do not widen the range to `^4` (research.md R-1). Record any mismatch in the PR body, and fix only `package.json`
- [ ] T002 [P] Verify that the `build.lib.entry` map in `atlas-vue/vite.config.ts` maps `router` → `src/router.ts`, `flags/router` → `src/flags/router.ts` and `policy/router` → `src/policy/router.ts` (research.md Finding 0). Make no edit in this task; the `external` change is T023
- [ ] T003 [P] Verify that the `quality` job in `.github/workflows/ci.yml` runs on `ubuntu-latest`, is not disabled (no `if: false`), and runs `npm run typecheck`, `npm run build`, `npm run lint:package -w atlas-vue` and `npm test`, in that order, so `dist/` exists before the size tests (research.md R-7). Read only. If the job is disabled or the order differs, escalate to the owner instead of working around it

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The shared public types that every gate and every story builds on

**⚠️ CRITICAL**: Finish this phase before any user story work

- [ ] T004 Verify the exported types in `atlas-vue/src/router/index.ts` against the Exports block of `contracts/router-entry.md`. Check the `DenyReason` values and their urgency rank (`data-model.md` DenyReason) and these fields from `data-model.md`: `Denial.reason`, `Denial.rule`, `GateDecision`, `Gate.option`, `Gate.check`, `Gate.whenReady`, `Gate.subscribe`, `GateFactory`, `GuardOptions.gates` and `GuardOptions.onDenied`. Fix only the signatures that differ, and keep the JSDoc on every export
- [ ] T005 [P] Verify that `atlas-vue/src/router.ts` re-exports `atlasGuard` and the types `Gate`, `GateFactory`, `GateDecision`, `GuardOptions`, `Denial` and `DenyReason` from `@atlas-vue/router` (spec Delivers, R-154-1, research.md R-2)
- [ ] T006 [P] Verify that `atlas-vue/src/flags/router.ts` and `atlas-vue/src/policy/router.ts` import `Gate`/`GateFactory` from `@atlas-vue/router` with `import type` only, and import no runtime code from the router entry (`contracts/gate-entries.md` header, D-154-2)

**Checkpoint**: The public types match the contract. The user stories can start.

---

## Phase 3: User Story 1 - Rules are enforced on navigation and fail closed (Priority: P1) 🎯 MVP

**Goal**: A route that declares `flag` or `policy` on `meta` or on a component (including named views) shows only when every rule passes. A route denied by a `meta` rule never loads its page chunk. Waits resolve or deny as `forbidden`, the most urgent reason is reported, and redirects never loop (R-154-1 … R-154-6, R-154-8, R-154-9; gap G-2).

**Independent Test**: `src/tests/router/router.test.ts` (describe blocks `router guard`, `reason precedence`, `loops` and `waiting`) passes on the hosted `quality` job, including the new G-2 cases. This covers AC-154-1 … AC-154-5 (quickstart.md, "What each router test proves").

### Tests for User Story 1 ⚠️

> Write T007 first and confirm on hosted CI that it fails before T010.

- [ ] T007 [US1] Add a test to the `waiting` describe block in `atlas-vue/src/tests/router/router.test.ts`: "denies as forbidden when a gate's whenReady throws synchronously". Use a stub `GateFactory` whose `check` returns `"wait"` and whose `whenReady` throws synchronously, without returning a promise. Expect the navigation to settle without rejecting, and expect `onDenied` to receive `{ reason: "forbidden", rule: undefined }` (`data-model.md` `Gate.whenReady`, `Denial.rule`). The stub gate must not use the flag or policy stores
- [ ] T008 [US1] In the same file, `atlas-vue/src/tests/router/router.test.ts`, add stub-gate tests for any of these cases that have no existing test: (a) `check` throws → `forbidden` (`data-model.md` `Gate.check`); (b) `whenReady` resolves but `check` still returns `"wait"` → `forbidden` (`data-model.md` `GateDecision`); (c) `whenReady` rejects → the second check runs and its answer decides. Do not duplicate the existing policy-store case "denies, without hanging, when the identity never becomes ready"
- [ ] T009 [US1] Map the existing tests in `atlas-vue/src/tests/router/router.test.ts` to the quickstart.md table. AC-154-1 is "enforces meta.policy before any chunk loads" (the loader must never be called). AC-154-2 is "checks named views and nested layouts". AC-154-4 is "reports unauthenticated before forbidden before flag-off". AC-154-5 is the `loops` block. The R-154-8/9 server cases are "does not wait on the server", "does not wait for the identity on the server" and "denies a malformed flag rule". Add a test only for a quickstart.md row that has none. List the mapping in the PR body

### Implementation for User Story 1

- [ ] T010 [US1] Close gap G-2 in `decide()` in `atlas-vue/src/router/index.ts` (the `Promise.all(first.waiting.map((gate) => gate.whenReady()))` call). Wrap each call so that a synchronous throw becomes a rejected promise, for example `new Promise<void>((resolve) => resolve(gate.whenReady()))`. Keep the existing `.catch(() => undefined)` and the second check. This implements `data-model.md` `Gate.whenReady` as amended by G-2. A gate that still waits after the second check must still give `{ reason: "forbidden", rule: undefined }` (`data-model.md` `Denial.rule`). Add **no** timer or timeout (research.md R-4, contracts/router-entry.md Non-guarantees). Makes T007 pass
- [ ] T011 [US1] Verify the rest of `atlasGuard` in `atlas-vue/src/router/index.ts` against `contracts/router-entry.md` C-R1 … C-R5 and the "One navigation" transitions in `data-model.md`. Check four things. First, `meta` rules are read in `beforeEach`, and `meta` plus component-option rules are read in `beforeResolve`, across every `to.matched` record and every named view (`data-model.md` Route rules). Second, every rule found must pass. Third, the reported reason is the lowest `DenyReason` rank, whatever the order of `GuardOptions.gates` (`data-model.md` `GuardOptions.gates`). Fourth, loop safety uses `redirected` exactly as `data-model.md` Guard runtime state defines it, and the navigation cancels when `GuardOptions.onDenied` throws, returns a falsy value or resolves to `to.fullPath`. Fix only real deviations, each with a failing test first in `atlas-vue/src/tests/router/router.test.ts`
- [ ] T012 [P] [US1] Verify `flagGate` in `atlas-vue/src/flags/router.ts` against `contracts/gate-entries.md` C-F1 … C-F4 and C-F6, and the "Flag gate: client and server" table in `data-model.md`. Check that `gate.option === "flag"`. On the client, it waits while `Flag store.loading` is true (`data-model.md` External stores) and `whenReady` resolves on the first change of `loading`. On the server (`typeof window === "undefined"`), it never waits. Every key must have `Flag store.read(key)?.enabled === true`; an unknown key or a malformed rule gives `{ reason: "flag-off", rule }`; with no store, it falls back to `noFlags` and denies. Fix only deviations, with a failing test first
- [ ] T013 [P] [US1] Verify `policyGate` in `atlas-vue/src/policy/router.ts` against `contracts/gate-entries.md` C-P1 … C-P4, and the "Policy gate: client and server" table in `data-model.md`. Check that `gate.option === "policy"`. With no store under `ATLAS_POLICY_KEY`, it gives `unauthenticated`. On the client it waits until `Policy store.settled`, and on the server it denies `unauthenticated` (`data-model.md` External stores). Once settled, `Policy store.check(rule, to)` decides: `{ allowed: true }` gives `"allow"`, and any other answer is passed through as the `Denial`. Fix only deviations, with a failing test first

**Checkpoint**: AC-154-1 … AC-154-5 pass on hosted CI, and gap G-2 is closed. This is the MVP.

---

## Phase 4: User Story 2 - Pages that become denied leave at once (Priority: P2)

**Goal**: When a gate reports a change (a flag is turned off, the user signs out, or a role is downgraded), the guard rechecks the open page and replaces it with the `onDenied` target. All hooks and subscriptions stop when the app unmounts (R-154-7).

**Independent Test**: The `re-check on change` describe block in `src/tests/router/router.test.ts` passes on hosted CI (AC-154-6 and the R-154-7 unmount row of quickstart.md).

### Tests for User Story 2 ⚠️

- [ ] T014 [US2] In the `re-check on change` block of `atlas-vue/src/tests/router/router.test.ts`, confirm coverage of logout, role downgrade, the flag kill switch, in-place identity changes and the "stops checking after the app unmounts" case. Add a test only for a missing case. In particular, if no test covers it, add "a change of the flag store's `loading` alone triggers a recheck" (`contracts/gate-entries.md` C-F5)

### Implementation for User Story 2

- [ ] T015 [US2] Verify the recheck path in `atlas-vue/src/router/index.ts` against `contracts/router-entry.md` C-R6/C-R7 and the "Change on an open page" transitions in `data-model.md`. Check that `Gate.subscribe` is called once per gate at install (`data-model.md` `Gate.subscribe`). Check that every hook remover and subscription stop is kept in `stops` and run from `app.onUnmount` (`data-model.md` Guard runtime state). A route that changed in the meantime is left alone, and errors from `router.replace` are ignored. Fix only deviations, with a failing test first
- [ ] T016 [P] [US2] Verify that `subscribe` in `atlas-vue/src/flags/router.ts` watches both `Flag store.version` and `Flag store.loading` (`data-model.md` External stores; `contracts/gate-entries.md` C-F5) and returns a stop function
- [ ] T017 [P] [US2] Verify that `subscribe` in `atlas-vue/src/policy/router.ts` watches `Policy store.version` and `Policy store.identity()` deeply (`data-model.md` External stores; `contracts/gate-entries.md` C-P5) and returns a stop function

**Checkpoint**: AC-154-6 and the R-154-7 cleanup pass on hosted CI.

---

## Phase 5: User Story 3 - Route rules are type-checked (Priority: P3)

**Goal**: A wrong rule type in `meta` or in a component option fails `npm run typecheck` (R-154-10, AC-154-7; gap G-1).

**Independent Test**: `npm run typecheck` on the hosted `quality` job passes, and every `@ts-expect-error` in `src/tests/router/types.test-d.ts` is used.

### Tests for User Story 3 ⚠️

> Write T018 first. Before T020 is done, the `meta` cases fail typecheck as "unused @ts-expect-error".

- [ ] T018 [US3] Create `atlas-vue/src/tests/router/types.test-d.ts`, modelled on `atlas-vue/src/tests/policy/types.test-d.ts` (same imports style and aliases). Bring the augmentations into scope with type-only or side-effect imports of `@atlas-vue/router`, `@atlas-vue/flags/router` and `@atlas-vue/policy/router`. Add the four `@ts-expect-error` cases from the Type-check contract in `contracts/gate-entries.md`: `meta: { flag: 1 }` (`data-model.md` `RouteMeta.flag`), `meta: { policy: 42 }` (`data-model.md` `RouteMeta.policy`), `defineComponent({ flag: { on: true } })` (`data-model.md` `ComponentCustomOptions.flag`) and `defineComponent({ policy: 42 })` (`data-model.md` `ComponentCustomOptions.policy`). Add positive cases too: a string and a `readonly string[]` for `flag`, and a valid `PolicyRule` for `policy`, both on `meta` and as component options
- [ ] T019 [P] [US3] Verify that `atlas-vue/tsconfig.test.json` includes `src/tests/**/*.test-d.ts`, so that `npm run typecheck` checks the new file (research.md R-3). Change it only if the file is not included

### Implementation for User Story 3

- [ ] T020 [US3] Close gap G-1 in `atlas-vue/src/router/index.ts`. Add `import type { PolicyRule } from "@atlas-vue/policy/types";` and a `declare module "vue-router" { interface RouteMeta { … } }` block that declares `flag` and `policy` as `data-model.md` `RouteMeta.flag` and `RouteMeta.policy` define them (contracts/router-entry.md, Type augmentation). The import must stay `import type`, so it is erased from `dist/router.js` (D-154-2). Add JSDoc to both fields. This edits the same file as T010, T011 and T015, so do not run it in parallel with them. Makes T018 pass
- [ ] T021 [P] [US3] Verify that the `ComponentCustomOptions` augmentation in `atlas-vue/src/flags/router.ts` declares `flag` as `data-model.md` `ComponentCustomOptions.flag` defines it, and that the one in `atlas-vue/src/policy/router.ts` declares `policy` as `data-model.md` `ComponentCustomOptions.policy` defines it (`contracts/gate-entries.md`). Fix only deviations

**Checkpoint**: AC-154-7 passes on hosted CI.

---

## Phase 6: User Story 4 - Apps load only the gates they use (Priority: P4)

**Goal**: The router entry contains no flag or policy code, never inlines `vue-router`, and each router entry stays inside its size budget (AC-154-8, D-154-2; gaps G-3 and G-4).

**Independent Test**: `src/tests/router/bundleSize.test.ts` passes on hosted CI after `npm run build`, and the owner has ratified the caps.

### Tests for User Story 4 ⚠️

- [ ] T022 [US4] Add a test to `atlas-vue/src/tests/router/bundleSize.test.ts`: "keeps flag and policy code out of the router entry". The current test only checks the opposite direction (`atlas-vue.js` and `flags.js`), so nothing yet proves AC-154-8's "contains no flag or policy code" for `dist/router.js`. Assert that `dist/router.js` does not import a flags or policy chunk or module, and does not contain `flagGate`, `policyGate`, `ATLAS_FLAGS_KEY` or `ATLAS_POLICY_KEY`. Do **not** assert on `DenyReason` strings: `router.js` may contain `"flag-off"` and `"unauthenticated"` because it ranks the reasons (`data-model.md` DenyReason). Do not touch `CAPS` (D59)

### Implementation for User Story 4

- [ ] T023 [US4] Close gap G-4. Add `/^vue-router/` to `build.rollupOptions.external` in `atlas-vue/vite.config.ts`, after the existing `"vue", "class-variance-authority", "clsx", "ts-pattern"` entries (research.md R-6). Change nothing else in the file
- [ ] T024 [US4] Close gap G-3, the owner ratification. Do not edit the `CAPS` values or the "Proposed D79" comment in `atlas-vue/src/tests/router/bundleSize.test.ts`. In the PR body, ask the owner to ratify `router.js` 1,600/800, `policy/router.js` 555/372 and `flags/router.js` 530/380 bytes (raw/gzip-9), or to supply other caps. Report the measured bytes from the hosted run after T010, T020 and T023. If any cap fails, report the exact bytes and stop. Never raise a cap (D59; research.md R-5). Merge stays blocked until the caps are ratified

**Checkpoint**: AC-154-8 passes on hosted CI. Merge stays blocked until T024's ratification.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Docs and agent-guide updates (gap G-5), then a full hosted validation

- [ ] T025 [P] Update `packages/libs/atlas-vue/AGENTS.md` (gap G-5). Replace "CI is currently disabled; these local checks are the gate" with wording that says the GitHub-hosted `quality` job is the gate, checks run only on hosted Actions, and a run is queued or escalated when Actions is unavailable (constitution G-1). Make the same change in "Before you open a PR". Add `src/tests/router/bundleSize.test.ts` to the size-test command, and change "Run both builder and flags size tests" to include the router size test. Add the router caps to the cap list **only after** T024's ratification, using the ratified numbers
- [ ] T026 [P] Update §5 "Route gating" in `docs/policy.md` (gap G-5). State that `meta.flag` and `meta.policy` are now typed through the `RouteMeta` augmentation in `atlas-vue/router`, matching the component options (`data-model.md` `RouteMeta.flag`, `RouteMeta.policy`). Show that a wrong type fails type checking, and that a guard waiting on a gate that throws or never settles denies as `forbidden`. Keep the existing statement that guards are not security, because the server enforces access (spec Risks). Update §8 "Size" only with caps that T024 ratified
- [ ] T027 Check the JSDoc and alias rules from the package `AGENTS.md` for every export and augmentation touched in `atlas-vue/src/router/index.ts`, `atlas-vue/src/flags/router.ts` and `atlas-vue/src/policy/router.ts`: JSDoc on public exports, no `any`, `@atlas-vue/...` aliases only, no `../` imports
- [ ] T028 Run quickstart.md steps 1–5 on the GitHub-hosted `quality` job for the PR head, as `.specify/features/154-atlas-vue-route-guards/quickstart.md` describes. Record each result and the tested head SHA in the PR body. If hosted Actions is unavailable, queue the run or escalate; do not run it elsewhere
- [ ] T029 Record the open owner items in the PR body. These are the spec Assumes text ("vue-router 4") against Stack and the package (`^5`) (research.md R-1); whether D-154-1 needs a guard timeout and its duration (research.md R-4); and cap ratification (T024). Wait for CodeRabbit's automatic review of the current head and answer every finding, without triggering it manually. Do not merge without explicit owner authorisation

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies
- **Foundational (Phase 2)**: Depends on Setup, and blocks all stories
- **US1 (Phase 3)**: After Foundational. MVP
- **US2 (Phase 4)**: After Foundational. Independent of US1 at the behaviour level
- **US3 (Phase 5)**: After Foundational. Independent of US1/US2 at the behaviour level
- **US4 (Phase 6)**: After Foundational. T024's byte report needs T010 and T020 to be finished, because both change `router.js`
- **Polish (Phase 7)**: T025 and T026 can start after T020 and T024. T028 needs every earlier task. T029 comes last

### User Story Dependencies

- **US1 (P1)**: None
- **US2 (P2)**: None on other stories. It shares the test file and `src/router/index.ts` with US1, so run it after US1 or coordinate edits
- **US3 (P3)**: None on other stories. T020 edits `src/router/index.ts`, which T010, T011 and T015 also touch
- **US4 (P4)**: T022 and T023 are independent. T024 depends on T010 and T020 (final `router.js` size)

### Same-file conflicts (not parallel)

- `atlas-vue/src/router/index.ts`: T004, T010, T011, T015, T020
- `atlas-vue/src/tests/router/router.test.ts`: T007, T008, T009, T014
- `atlas-vue/src/flags/router.ts`: T006, T012, T016, T021 (verification only unless a deviation is found)
- `atlas-vue/src/policy/router.ts`: T006, T013, T017, T021 (verification only unless a deviation is found)

### Within Each User Story

- Write a test, and see it fail on hosted CI, before the implementation it covers
- Fix shared types (Phase 2) before guard behaviour
- Leave a story's checkpoint green before moving to the next priority

---

## Parallel Examples

### Setup and Foundational

```text
Task: "T002 Verify the build entries in atlas-vue/vite.config.ts"
Task: "T003 Verify the quality job in .github/workflows/ci.yml"
Task: "T005 Verify the re-exports in atlas-vue/src/router.ts"
Task: "T006 Verify the type-only router imports in src/flags/router.ts and src/policy/router.ts"
```

### User Story 1

```text
# After T007–T009 (one file, sequential) and T010:
Task: "T012 Verify flagGate in atlas-vue/src/flags/router.ts"
Task: "T013 Verify policyGate in atlas-vue/src/policy/router.ts"
```

### User Story 2

```text
Task: "T016 Verify subscribe in atlas-vue/src/flags/router.ts"
Task: "T017 Verify subscribe in atlas-vue/src/policy/router.ts"
```

### User Story 3

```text
Task: "T018 Create atlas-vue/src/tests/router/types.test-d.ts"
Task: "T019 Verify that atlas-vue/tsconfig.test.json includes *.test-d.ts"
Task: "T021 Verify the ComponentCustomOptions augmentations in both gate entries"
```

### User Story 4 (alongside other stories)

```text
Task: "T022 Add the router-entry content test in atlas-vue/src/tests/router/bundleSize.test.ts"
Task: "T023 Add /^vue-router/ to external in atlas-vue/vite.config.ts"
```

### Polish

```text
Task: "T025 Update packages/libs/atlas-vue/AGENTS.md"
Task: "T026 Update docs/policy.md §5"
```

---

## Implementation Strategy

### MVP First (User Story 1 only)

1. Phase 1 Setup → Phase 2 Foundational
2. Phase 3 US1: the G-2 test (T007), then the fix (T010), and verify the rest
3. **Stop and validate**: the router tests pass on the hosted `quality` job (AC-154-1 … AC-154-5)

### Incremental Delivery

1. US1: navigation is enforced and fails closed (MVP)
2. US2: an open page leaves when a gate changes (AC-154-6)
3. US3: rule types are checked (AC-154-7; G-1)
4. US4: the router entry stays lean (AC-154-8; G-4, plus the G-3 owner ratification)
5. Polish: docs and the agent guide (G-5), full hosted validation, owner items

All stories can ship in one PR. The merge stays blocked on T024 (cap ratification) and on explicit owner authorisation.

---

## Notes

- [P] marks a task that touches a different file and has no dependency on an incomplete task
- A "Verify" task makes no change when the code already matches. Record the result in the PR body
- Never edit `spec.md`. Report spec problems to the owner (T029)
- Never raise a size cap. Report the exact bytes instead (D59)
