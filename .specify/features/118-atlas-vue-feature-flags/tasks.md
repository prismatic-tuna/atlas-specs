---
description: "Task list for SPEC-118 atlas-vue feature flags (gap closure)"
---

# Tasks: atlas-vue feature flags

**Input**: Design documents from `.specify/features/118-atlas-vue-feature-flags/`

**Prerequisites**: plan.md, spec.md (approved, read-only symlink), research.md, data-model.md, contracts/flag-adapter.md, contracts/package-entries.md, quickstart.md

**Tests**: Requested. AC-118-1, AC-118-2 and AC-118-3 are test-based, so every story writes or updates its tests first.

**Organization**: spec.md has no numbered user stories. The stories below come from its three Goals and the plan's four gaps:

| Story | Priority  | Spec goal                                                                                                            | Gaps         | Requirements                            |
| ----- | --------- | -------------------------------------------------------------------------------------------------------------------- | ------------ | --------------------------------------- |
| US1   | P1 🎯 MVP | "A flag service outage never turns a feature on by accident."                                                        | GAP-1        | R-118-3, R-118-4, R-118-5, D-118-1, G-3 |
| US2   | P2        | "A test kit that proves any adapter behaves correctly."                                                              | GAP-2        | R-118-10 (checks R-118-1/3/4/6)         |
| US3   | P3        | "Apps read flags the same way whatever the flag service." Entries stay vendor-free, component-free and within budget | GAP-3, GAP-4 | R-118-9, R-118-12, AC-118-3             |

All other requirements are already met (plan.md, Gap analysis). Phase 2 only confirms them and changes nothing.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: US1, US2 or US3
- Unless stated otherwise, paths are relative to `packages/libs/atlas-vue/`

## Ground rules for every task

- **Where checks run**: only on GitHub-hosted Actions (constitution G-1, root repository policy). Repository policy says "CI is currently disabled; these local checks are the gate". That conflicts with the root rules, and the root rules apply: if hosted Actions is unavailable, queue or escalate. Do not run checks locally, on local compute, on the retired `atlas-sandbox` VM or on the shared GKE cluster.
- **Size caps are fixed** (package repository policy, D59/D62). If a size test goes over a cap, report the exact bytes to the cap owner. Do not raise a cap, change the measurement or add a minify step. This narrows the plan's "raise the budget through the D62 amendment process" option: only the owner can take that path.
- No new dependencies. Do not touch `src/flags/router.ts` or its export (research R6). Use `@atlas-vue/...` aliases, not `../` imports. Every public export needs JSDoc. Do not use `any`.
- Do not edit `spec.md`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm the baseline that the plan assumes before changing anything

- [ ] T001 Confirm that the task branch at its pinned commit matches the layout in plan.md "Source Code": `src/flags/{store,contract,types,useFlags,expr,memory,unleash,flagsmith}.ts`, `src/flags/adapters/{unleash,flagsmith}.ts`, `src/flags.ts`, `src/testing.ts`, and `src/tests/flags/{flags,unleash,flagsmith,bundleSize}.test.ts`. Also confirm that `vitest.config.ts` only collects `src/tests/**/*.test.ts`, that `vite.config.ts` builds the entries `flags`, `flags/unleash`, `flags/flagsmith` and `testing`, and that `package.json` pins `unleash-proxy-client` 3.8.3 and `flagsmith` 10.0.0 exactly as devDependencies. If anything differs, stop and report it. Do not adapt the plan.
- [ ] T002 [P] Get a baseline run of the `quality` job in `.github/workflows/ci.yml` on GitHub-hosted runners for the pinned commit, and record its pass/fail state in the PR or task notes. Later failures can then be attributed to this feature. If hosted Actions is unavailable, queue or escalate (see Ground rules).

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Confirm the requirements the plan marks as "already met", so that story work does not regress them. These tasks only read code. If a mismatch turns up, report it instead of widening the scope.

- [ ] T003 [P] Read `src/flags/adapters/unleash.ts` and `src/flags/adapters/flagsmith.ts`. Confirm they map `data-model.md` FlagContext.tenantId to a vendor property or trait, drop `undefined` values of `data-model.md` FlagContext.attributes, set `data-model.md` FlagSnapshot.variant only for an enabled vendor variant, and import no vendor SDK (contracts/flag-adapter.md A7). No change is expected.
- [ ] T004 [P] Read `src/plugin.ts`, `src/index.ts`, `src/flags/store.ts`, `src/flags/useFlags.ts` and `src/flags/expr.ts`. Confirm that `createFlagStore` passes `data-model.md` FlagSetup.context, defaulting to `{}`, to `start`. Confirm four more things. `createAtlas` imports `FlagsPlugin` as a type only (R-118-12, root half). `useFlags()` exposes the full R-118-2 surface listed in contracts/package-entries.md. Only `=== true` turns a flag on (`data-model.md` FlagSnapshot.enabled). A payload whose type differs from its fallback returns the fallback with one `type:<key>` warning (`data-model.md` FlagSnapshot.value). No change is expected.

**Checkpoint**: Baseline confirmed. US1, US2 and US3 can start. Note the shared-file constraint under Dependencies.

---

## Phase 3: User Story 1 - Flags stay off until the service confirms them (Priority: P1) 🎯 MVP

**Goal**: Before the adapter is ready (before start settles, after `readyTimeout`, and after a failed `start`), reads answer only from `bootstrap`. Keys that are not in `bootstrap` read off, and their payloads read as the fallback. A vendor client with a warm cache can no longer turn a flag on (GAP-1, research R3).

**Independent Test**: In the `quality` job, `src/tests/flags/flags.test.ts` and `src/tests/flags/unleash.test.ts` pass, including the new GAP-1 case. This covers quickstart.md scenarios 1–7.

### Tests for User Story 1 ⚠️ (write first; they must fail against the current `store.ts`)

- [ ] T005 [US1] Add a test to `src/tests/flags/flags.test.ts` named "reads a key missing from bootstrap as off before ready, even when the client has it cached" (quickstart scenario 2). Use `adapterOf` with a `read` spy that returns `{ enabled: true, variant: "B", value: "cached" }` for key `a`, a `start` that is held pending, and `bootstrap: { b: { enabled: true } }`. Before `start` resolves, assert that `flag("a")` is `false`, `flag("a").payload("fb")` is `"fb"`, `flag("a").variant` is `undefined`, `flag("b")` is `true`, and the `read` spy was not called. After `start` resolves, `flag("a")` is `true` and `flag("b")` follows the adapter. Add two more cases with the same shape. In the first, `readyTimeout` has passed with fake timers and the store is still not ready. In the second, `start` rejected. Both must stay bootstrap-only. These cases cover the window defined by `data-model.md` FlagSetup.bootstrap, the timeout of `data-model.md` FlagSetup.readyTimeout, and the `data-model.md` FlagStore.ready and FlagStore.loading transitions.
- [ ] T006 [US1] Update the existing tests in `src/tests/flags/flags.test.ts` that rely on the pre-ready fall-through that GAP-1 removes. Each test must wait for `ready` (for example `await vi.waitFor(() => expect(ready.value).toBe(true))`) before it asserts adapter values. Keep every warning-count assertion. The affected tests are "warns once for a wrong-type payload and uses the default", "re-evaluates live as the engine pushes", "uses defaults when read throws, with one warning and no error" and "evaluates every node kind and nesting on memory flags" (check whether its `await nextTick()` still reaches ready). In "queues context changes behind startup and keeps old values during the update", the pre-ready assertion `expect(out.f.value).toBe(true)` becomes `false`, because there is no bootstrap. Do not weaken any test in any other way. Depends on T005 (same file).
- [ ] T007 [P] [US1] Update "falls back to bootstrap and defaults when startup fails after an update" in `src/tests/flags/unleash.test.ts`. Before start settles, `expect(a.value).toBe(true)` reads key `a`, which is not in bootstrap, from the client cache. That is exactly the warm-cache path GAP-1 forbids, so assert `false`. Keep the assertions after the failure as they are. Check the rest of the file for any other store-level read made before ready. `src/tests/flags/flagsmith.test.ts` does not use the store and needs no change for US1.

### Implementation for User Story 1

- [ ] T008 [US1] In `src/flags/store.ts`, change `read(key)` to the read resolution in data-model.md "Read resolution (after the GAP-1 fix)". When `data-model.md` FlagStore.ready is true, return `adapter.read(key)`. Otherwise, return the `data-model.md` FlagSetup.bootstrap entry for the key, or `undefined`. Keep the `try/catch` around `adapter.read` and its single `read:<key>` warning. Remove `startFailure` from `read()`, but keep it in `update()`, which recovers to ready after a failed start. Do not change the timeout, the queue, `stop` or the warnings. Do not add a bump of `data-model.md` FlagStore.version. The existing bump when start settles is what makes expressions switch from bootstrap to adapter values. Depends on T005–T007.
- [ ] T009 [US1] In `src/flags/types.ts`, update the JSDoc of `FlagSetup.bootstrap`, which currently says "answer reads until `start()` resolves". It must say that bootstrap answers reads while the adapter is not ready and only then: before start settles, after `readyTimeout` and after a failed start (`data-model.md` FlagSetup.bootstrap).

**Checkpoint**: US1 is complete. This is the MVP: an outage or slow start can no longer turn on a flag that is missing from bootstrap.

---

## Phase 4: User Story 2 - The contract kit rejects broken adapters and names the rule (Priority: P2)

**Goal**: `runFlagAdapterContract(makeAdapter, probeKeys)` applies every check in contracts/flag-adapter.md and never passes without checking anything. Each failure reads `Flag adapter contract broken (<rule id>): <description>` (GAP-2, research R4).

**Independent Test**: In the `quality` job, the contract cases in `src/tests/flags/flags.test.ts` pass, and so do the contract runs against the fake and real SDKs in `unleash.test.ts` and `flagsmith.test.ts`. This covers quickstart.md scenarios 8–9.

### Tests for User Story 2 ⚠️ (write first; they must fail against the current `contract.ts`)

- [ ] T010 [US2] Add rejection cases to `src/tests/flags/flags.test.ts`. Each asserts that the error message contains the rule id. These are the cases:
  - an empty `probeKeys` names `(R-118-10)`
  - `read("atlas-contract-missing")` returning a snapshot names `(R-118-3)`
  - `read` throwing for a probe key names `(R-118-3)`
  - `subscribe` not returning a function names `(R-118-1)`
  - a rejected `start` names `(R-118-4)`
  - a `start` that never settles names `(R-118-4)` and the case finishes within the kit's bounded wait (see T011)
  - a `setContext` that never settles names `(R-118-6)`
  - a `setContext` that rejects the second of two queued store calls names `(R-118-6)` because `store.context` does not end on the second context

  Also tighten the existing "rejects an adapter that swaps its cache before setContext settles" case to match `/\(R-118-6\)/`. Add a spy case showing that the kit unsubscribes and calls `stop()` after a failure. Depends on T006 when US1 runs first (same file).

### Implementation for User Story 2

- [ ] T011 [US2] Rewrite `src/flags/contract.ts` to follow contracts/flag-adapter.md "`runFlagAdapterContract`":
  - **Error format**: `check(condition, ruleId, description)` throws `Flag adapter contract broken (<rule id>): <description>`.
  - **Checks**: run every row of the contract's check table in order, each with the rule it names.
  - **Bounded waits**: wait for `start` and `setContext` with a named, documented deadline (suggested 2,000 ms, below Vitest's default 5,000 ms test timeout). Clear the timer in every path. Without a deadline, a `start` that never settles hangs the kit instead of failing with `(R-118-4)`.
  - **No silent pass**: drop the `if (store.ready.value)` branch that skipped checks. If `start` does not reach ready, throw `(R-118-4)`.
  - **Queued context check**: queue two `store.setContext` calls, `{ userId: "contract-1" }` then `{ userId: "contract-2" }`. Assert that `data-model.md` FlagStore.context ends on the second (it holds only the committed context) and that `data-model.md` FlagStore.error is `undefined`.
  - **Cleanup**: keep the `finally` that unsubscribes and calls `stop()`.

  Depends on T010.

- [ ] T012 [US2] Rewrite the JSDoc of `runFlagAdapterContract` in `src/flags/contract.ts` so that it says `probeKeys` must not be empty and an empty list throws. It must also give the error format, list the rule ids the kit checks, and document the bounded wait. Remove the stale wording "an empty list checks nothing" and "Builds a fresh adapter for each check" (unless T011 changes the code to build a fresh adapter for each check). Depends on T011 (same file).
- [ ] T013 [P] [US2] Confirm that the contract runs in `src/tests/flags/unleash.test.ts` still pass under the stricter kit. These are "passes the adapter contract with real probe keys" and "runs the contract against the real UnleashClient with fetch mocked". If one fails, fix the fake client or the `fetch` mock so that it starts and settles. Never loosen the kit. Depends on T011.
- [ ] T014 [P] [US2] Do the same for "passes the adapter contract with real probe keys" and "runs the contract against the real flagsmith client with fetch mocked" in `src/tests/flags/flagsmith.test.ts`. Depends on T011.

**Checkpoint**: US2 is complete. A broken or non-starting adapter, or an empty probe list, now fails with a message that names the broken rule.

---

## Phase 5: User Story 3 - Flags entries stay isolated and within budget (Priority: P3)

**Goal**: Automated proof that the flags entries reach no component code (R-118-12) and contain no vendor SDK code (R-118-9). The Unleash and Flagsmith budgets now count the entry plus its exclusive chunks (GAP-3, GAP-4, research R5). The caps stay the same.

**Independent Test**: In the `quality` job, which builds before it tests, `src/tests/flags/bundleSize.test.ts` passes and `npm run lint:package -w atlas-vue` reports no errors. This covers quickstart.md scenarios 10–11.

### Tests for User Story 3 (the tests are the deliverable; everything is in one file, so the tasks run in order)

- [ ] T015 [US3] In `src/tests/flags/bundleSize.test.ts`, move the `imports()` dist walker to module scope, together with a `dist` constant. Add `exclusive(entry, ...shared)`, which returns the files reachable from `entry` that are not reachable from any of the `shared` entries. Refactor the `flags.js` budget test to use these helpers without changing its result (shared = `atlas-vue.js`).
- [ ] T016 [US3] GAP-4, Unleash: measure `flags/unleash.js` plus its chunks that are exclusive of both `atlas-vue.js` and `flags.js`, against `UNLEASH_CAP` (1,010 raw / 605 gzip-9, unchanged). Depends on T015.
- [ ] T017 [US3] GAP-4, Flagsmith: measure `flags/flagsmith.js` the same way against `FLAGSMITH_CAP` (1,360 / 770, unchanged). Rename the test to "keeps the flagsmith entry and its exclusive chunks under 1,360 B raw and 770 B gzip". If either budget fails in CI, follow Ground rules (report exact bytes to the cap owner). Depends on T016.
- [ ] T018 [US3] GAP-3, vendor code: add a test that walks the dist graphs of `flags.js`, `flags/unleash.js` and `flags/flagsmith.js`. Assert that no file imports `unleash-proxy-client` or `flagsmith`, whether through a static `from`, a dynamic `import()` or `require()`. Match the specifier exactly, because the adapter source legitimately contains the string `"flagsmith"` (for example as an adapter name). Also assert the absence of one distinctive marker string from each pinned SDK's own source (chosen from `node_modules/unleash-proxy-client/` and `node_modules/flagsmith/`, with a comment naming the source) to catch inlined code. Depends on T017.
- [ ] T019 [US3] GAP-3, component code: add a source-graph test that starts from `src/flags.ts`, `src/flags/unleash.ts` and `src/flags/flagsmith.ts`. Follow relative imports and `@atlas-vue/*` aliases, resolving them from `tsconfig.json` `compilerOptions.paths` in the same way as `vite.config.ts`. Use `node:fs` and `node:path` only. Assert that no reachable file is under `src/components/` and that none ends in `.vue`. Follow type-only imports too, because R-118-12 says "MUST NOT import any component". If a type-only import trips the check, report it. Do not relax the check. Keep the existing "keeps flags references out of the main bundle" test. Depends on T018.

**Checkpoint**: US3 is complete. Entry isolation and the budgets are enforced by tests.

---

## Phase 6: Polish & Cross-Cutting Concerns

- [ ] T020 [P] Update `docs/feature-flags.md` (repository root) in the same PR, as package repository policy requires (GUIDE 11, D58). Document three changes:
  - Before the adapter is ready, including after a timeout or a failed start, reads come only from bootstrap.
  - The contract kit now rejects an empty `probeKeys` and a `start` that does not reach ready. Its errors name the rule in the `Flag adapter contract broken (R-118-…)` format, and it waits for `start` and `setContext` only up to a deadline.
  - The Unleash and Flagsmith budgets now count exclusive chunks.
- [ ] T021 [P] Check the changed files (`src/flags/store.ts`, `src/flags/types.ts`, `src/flags/contract.ts` and the four test files) against package repository policy: JSDoc on every public export, no `any`, and no `../` imports.
- [ ] T022 Check that the diff is limited to the files named in this task list. `package.json`, `package-lock.json`, `vite.config.ts`, `vitest.config.ts`, `src/flags/router.ts` and the cap constants must be unchanged.
- [ ] T023 Validate on GitHub-hosted Actions only. Push the task branch, then open or refresh its PR. Confirm that the `quality` job passes quickstart.md scenarios 1–11, and that the hosted run also covers the remaining commands in package repository policy "Build and test" (lint, format:check, test:lint-rules, both size-test files, lint:package, and the Storybook tests). Record every result and the tested head SHA in the PR body. If hosted Actions is unavailable or a command is missing from the workflow, queue or escalate. Do not run it elsewhere.
- [ ] T024 In the PR body, ask reviewers to confirm the research R3 interpretation: bootstrap keeps answering after a failed `start` rather than following a strict "off" reading. If reviewers want the strict reading, only `src/flags/store.ts` `read()` and its tests change. Wait for CodeRabbit's automatic review of the current head and address every finding without triggering it manually. Do not merge without explicit user authorization and all review, spend and deployment gates passing.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: no dependencies.
- **Foundational (Phase 2)**: needs T001. It only reads code, but it blocks story work so that any regression in the baseline is found first.
- **US1, US2, US3 (Phases 3–5)**: each needs Phase 2. None needs another story's behaviour to be testable.
- **Polish (Phase 6)**: needs every story you plan to ship. T023 needs all code tasks to be done, and T024 needs T023.

### User Story Dependencies

- **US1 (P1)**: independent.
- **US2 (P2)**: independent in behaviour, because the contract's post-ready checks hold with or without GAP-1. It shares `src/tests/flags/flags.test.ts` with US1 (T005, T006 and T010), so those edits must run one after another, not in parallel. US2's T013 and T014 edit `unleash.test.ts` and `flagsmith.test.ts` only if a fake needs fixing. If T007 is still open, run T013 after it.
- **US3 (P3)**: fully independent. It touches only `src/tests/flags/bundleSize.test.ts`, so it can run alongside US1 and US2.

### Within Each Story

- Tests first, and they must fail. Then the implementation, then the JSDoc.
- Tasks on the same file run in ID order.

### Parallel Opportunities

- T002 can run alongside T001's review. T003 and T004 can run in parallel.
- US1: T007 (`unleash.test.ts`) can run alongside T005 and T006 (`flags.test.ts`).
- US2: T013 and T014 can run in parallel once T011 is done.
- US3 can run alongside all of US1 and US2.
- T020 and T021 can run in parallel.

---

## Parallel Example: User Story 1

```text
Task: "T005/T006 – add the GAP-1 case and update pre-ready assertions in src/tests/flags/flags.test.ts"
Task: "T007 – update the warm-cache pre-ready assertion in src/tests/flags/unleash.test.ts"
```

## Parallel Example: User Story 2

```text
# After T011:
Task: "T013 – confirm the Unleash contract runs in src/tests/flags/unleash.test.ts"
Task: "T014 – confirm the Flagsmith contract runs in src/tests/flags/flagsmith.test.ts"
```

## Parallel Example: across stories

```text
Worker A: US1 then US2 (they share flags.test.ts)
Worker B: US3 (bundleSize.test.ts only)
```

---

## Implementation Strategy

### MVP First (User Story 1 only)

1. Phase 1 (T001–T002) and Phase 2 (T003–T004).
2. Phase 3 (T005–T009).
3. **Stop and validate**: run the `quality` job on hosted Actions and check quickstart scenarios 1–7.
4. US1 alone closes the fail-closed gap (D-118-1, G-3). It is the highest-risk gap.

### Incremental Delivery

1. US1 makes reads fail closed before ready.
2. US2 makes the contract kit strict, so that AC-118-2 actually means something.
3. US3 adds the isolation proofs and the correct budget measurement (AC-118-3). Of the three stories, this is the most likely to surface a cap overrun (plan.md risk). Report any overrun to the cap owner.
4. Then Phase 6. One PR or one per story both work. Each needs a green hosted `quality` run.

---

## Notes

- `[P]` means a different file with no dependency on an incomplete task.
- All validation runs on GitHub-hosted Actions. No task runs builds or tests anywhere else.
- No merge or deploy authority is implied by any task.
