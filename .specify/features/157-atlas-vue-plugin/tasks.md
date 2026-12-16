---
description: "Task list for 157-atlas-vue-plugin (createAtlas)"
---

# Tasks: atlas-vue app plugin (`createAtlas`)

**Input**: Design documents from `.specify/features/157-atlas-vue-plugin/`

**Prerequisites**: plan.md, spec.md (symlink to `specs/157-atlas-vue-plugin.md`, approved, never edited), research.md, data-model.md, contracts/create-atlas.md, quickstart.md

**Tests**: Requested. The spec's acceptance criteria AC-157-1…4 are defined as tests (unit, order, bundle, server-render), so each story phase starts with its tests.

**Organization**: The spec has no numbered user stories. The three stories below come from its Goals, with priorities set by dependency and value (inferred, not stated in the spec):

| Story    | Spec goal                                                  | Requirements              | Acceptance         |
| -------- | ---------------------------------------------------------- | ------------------------- | ------------------ |
| US1 (P1) | "One call to set up an app"                                | R-157-1, R-157-2, R-157-4 | AC-157-1, AC-157-2 |
| US2 (P2) | "No piece loaded or installed unless the app asks for it"  | R-157-3                   | AC-157-3           |
| US3 (P3) | "The same setup on the server and on the hydrating client" | R-157-5                   | AC-157-4           |

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: Which user story the task belongs to (US1, US2, US3)
- Paths are relative to the repository root. Package root: `packages/libs/atlas-vue/` (PKG below).

## Execution rules (apply to every task)

- Builds, tests, type checks and bundle checks run **only on GitHub-hosted Actions runners** (constitution G-1, root repository policy). Do not run them on local compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate; do not fall back.
- No new dependencies and no lockfile change (G-7).
- Use `@atlas-vue/...` path aliases, not `../` imports; add JSDoc to public exports; avoid `any`; tests live in `PKG/src/tests` (package repository policy).
- Do not edit the spec. Do not name spec IDs in code or docs (G-8).
- No merge without explicit owner authorisation and all review, spend and deployment gates.

## Brownfield baseline (read-only survey of the current tree, 2026-12-11)

Part of this feature already exists. Tasks below close the gaps against the contract instead of creating these files from scratch.

| File                           | Current state                                                                                                                                                                 | Gap vs design docs                                                                                                                                                                                                                                                                                                                  |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PKG/src/plugin.ts`            | `createAtlas` and `AtlasOptions` exist. Flags/policy imported with `import type` from `@atlas-vue/flags` and `@atlas-vue/policy`. Order is flags → policy → locale → builder. | Calls `options.flags?.install(app)` / `options.policy?.install(app)` directly; research R2 requires `app.use(...)`. Locale/builder guards use truthiness; data-model says "given" means `!== undefined`. JSDoc on `AtlasOptions` mentions only locale and builder; `createAtlas` JSDoc does not state the order or error behaviour. |
| `PKG/src/index.ts`             | Line 4 already exports `createAtlas, type AtlasOptions` from `./plugin`.                                                                                                      | None expected.                                                                                                                                                                                                                                                                                                                      |
| `PKG/src/tests/plugin.test.ts` | Server-render tests for `locale` alone, `builder` alone, and no options.                                                                                                      | No order test, no flags/policy coverage, no error pass-through test, no four-piece server-render test.                                                                                                                                                                                                                              |
| Bundle tests                   | `PKG/src/tests/flags/bundleSize.test.ts` and `PKG/src/tests/policy/bundleSize.test.ts` check only `dist/atlas-vue.js` itself for `atlas:flags` / `atlas:policy`.              | AC-157-3 needs the root entry **and every module it statically imports** checked (contract B1).                                                                                                                                                                                                                                     |
| `PKG/tsconfig.json`            | Extends `@tsconfig/strictest`; `verbatimModuleSyntax` is not set locally. Whether the base sets it could not be checked (no `node_modules`).                                  | Research R4 requires it to be on.                                                                                                                                                                                                                                                                                                   |
| Existing callers               | `PKG/src/tests/flags/flags.test.ts` (lines ~69, ~347) and `PKG/src/tests/policy/policy.test.ts` (~298) already call `createAtlas({ flags })` / `createAtlas({ policy })`.     | Must keep passing after the `app.use` switch.                                                                                                                                                                                                                                                                                       |

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm the starting point on the pinned task commit.

- [ ] T001 Compare the Brownfield baseline table above with `packages/libs/atlas-vue/src/plugin.ts`, `packages/libs/atlas-vue/src/index.ts`, `packages/libs/atlas-vue/src/tests/plugin.test.ts` and `packages/libs/atlas-vue/tsconfig.json` at the pinned task commit. If any row no longer matches, stop and report the difference before continuing (read-only; no edits).

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Make the public type match the contract so every story tests against the same type.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T002 Align `AtlasOptions` in `packages/libs/atlas-vue/src/plugin.ts` with `data-model.md` fields `AtlasOptions.locale`, `AtlasOptions.builder`, `AtlasOptions.flags` and `AtlasOptions.policy` and with `contracts/create-atlas.md` (Exports). Keep the existing `type`-only imports of `FlagsPlugin` (`@atlas-vue/flags`) and `PolicyPlugin` (`@atlas-vue/policy`) and the value imports of `installLocale`/`installBuilder`. Keep the `| undefined` on each optional field (needed under `exactOptionalPropertyTypes` from `@tsconfig/strictest`; it fits the data-model rule that a field is given only when not `undefined`). Replace the `AtlasOptions` JSDoc, which mentions only locale and builder, with one that describes all four fields and adds a one-line JSDoc per field. Do not redefine any owner's type (G-6).

**Checkpoint**: `AtlasOptions` matches the contract; story work can begin.

---

## Phase 3: User Story 1 - One-call setup in a fixed order (Priority: P1) 🎯 MVP

**Goal**: `app.use(createAtlas(options))` installs exactly the given pieces in the order flags → policy → locale → builder, installs nothing for `createAtlas()` / `createAtlas({})`, and lets installer errors through unchanged.

**Independent Test**: `npm run test` on the hosted runner passes `packages/libs/atlas-vue/src/tests/plugin.install.test.ts`. That proves contract C1–C5, AC-157-1 and AC-157-2 with mocked locale/registry installers and spy flags/policy plugins, without US2 or US3.

### Tests for User Story 1 ⚠️

> Write these first. T006 must fail against the current `plugin.ts` (which calls `.install` directly) before T007 is done.

- [ ] T003 [P] [US1] Create `packages/libs/atlas-vue/src/tests/plugin.install.test.ts`. Use `vi.mock("@atlas-vue/locale", …)` and `vi.mock("@atlas-vue/registry", …)` with `importOriginal` so that only `installLocale` / `installBuilder` become `vi.fn()`. Use spy plugins `{ install: vi.fn() }` typed as `FlagsPlugin` / `PolicyPlugin` (type imports). Use `createApp` from `vue` and import `createAtlas` from `@atlas-vue/plugin`. Cover these cases. C1: `createAtlas(opts)` returns an object whose only own key is `install` (`data-model.md` `Atlas plugin.install`) and calls no installer before install. C3: for each of the four options alone, only that piece is installed, with the same `app` and the **same object reference** that was passed in (no copy or defaults, per data-model validation rules). C4: `createAtlas()`, `createAtlas({})` and `createAtlas({ locale: undefined, builder: undefined, flags: undefined, policy: undefined })` install nothing and do not throw.
- [ ] T004 [US1] In `packages/libs/atlas-vue/src/tests/plugin.install.test.ts`, add the order test (C2, AC-157-2). Every spy pushes its name to one shared array. With all four given, expect `["flags", "policy", "locale", "builder"]`. Add two partial cases that check the skipped steps keep relative order: `{ policy, builder }` → `["policy", "builder"]` and `{ flags, locale }` → `["flags", "locale"]`.
- [ ] T005 [US1] In `packages/libs/atlas-vue/src/tests/plugin.install.test.ts`, add the error tests (C5, constitution G-3). (a) The policy spy throws a specific `Error` instance. `app.use(createAtlas({ flags, policy, locale, builder }))` must throw that same instance; flags was installed; `installLocale` and `installBuilder` were not called. (b) `installLocale` throws, so `installBuilder` is not called.
- [ ] T006 [US1] In `packages/libs/atlas-vue/src/tests/plugin.install.test.ts`, add the `app.use` test (research R2). Install a flags spy plugin with `app.use(flags)` directly. Then `app.use(createAtlas({ flags }))` on the same app must leave `flags.install` called exactly once (Vue's duplicate-plugin guard). Do the same for `policy`.

### Implementation for User Story 1

- [ ] T007 [US1] Update `createAtlas` in `packages/libs/atlas-vue/src/plugin.ts` per research R1, R2, R3, R5 and R6 and the data-model "Install sequence". Write four explicit guarded steps in the fixed order: `app.use(options.flags)`, `app.use(options.policy)`, `installLocale(app, options.locale)`, `installBuilder(app, options.builder)`. Each step runs only when its option is `!== undefined` (`data-model.md` `AtlasOptions.flags`, `AtlasOptions.policy`, `AtlasOptions.locale`, `AtlasOptions.builder`). This replaces the direct `.install(app)` calls and the truthiness checks. No try/catch, no runtime shape checks, no copying or defaulting of option contents, no loop over a table. The returned object has only `install` (`data-model.md` `Atlas plugin.install`). Update the `createAtlas` JSDoc to state the order, the "only when given" rule, and that installer errors reach the caller.
- [ ] T008 [US1] Review the existing `createAtlas` callers in `packages/libs/atlas-vue/src/tests/flags/flags.test.ts` (around lines 69 and 347) and `packages/libs/atlas-vue/src/tests/policy/policy.test.ts` (around line 298) for any reliance on the old direct `.install(app)` call. Examples: installing the same plugin object twice on one app, or asserting `install` call arguments. If any such case exists, stop and report it to the owner instead of changing those domain tests. Otherwise make no edit.
- [ ] T009 [US1] Confirm that `packages/libs/atlas-vue/src/index.ts` exports `createAtlas` and `type AtlasOptions` from `./plugin` (already on line 4). `createAtlas` must be the only new value export (contract: Compatibility). No edit is expected.

**Checkpoint**: US1 is complete and testable on its own (MVP).

---

## Phase 4: User Story 2 - Root entry carries no flag or policy code (Priority: P2)

**Goal**: An app that does not pass `flags` or `policy` never loads flag or policy code from the root entry `"atlas-vue"` (R-157-3, D-157-1).

**Independent Test**: on the hosted runner, after the package `build` script, `npm run test` passes `packages/libs/atlas-vue/src/tests/plugin.bundle.test.ts` (contract B1, AC-157-3), and the package `typecheck` script passes with `verbatimModuleSyntax` on.

### Tests for User Story 2 ⚠️

- [ ] T010 [P] [US2] Create `packages/libs/atlas-vue/src/tests/plugin.bundle.test.ts` (contract B1, research R4). Add a local copy of the static-import walker used in `packages/libs/atlas-vue/src/tests/policy/bundleSize.test.ts`; do not import from that test file. Collect `dist/atlas-vue.js` plus every file it statically imports. Assert: (a) no collected file is `dist/flags.js`, `dist/policy.js` or any file under `dist/flags/` or `dist/policy/`; (b) no collected file contains `atlas:flags` or `atlas:policy` (the Symbol descriptions in `src/flags/store.ts` and `src/policy/key.ts`); (c) no collected file contains the adapter factory names `unleash`, `flagsmith`, `memoryFlags`, `policies` or `jwtClaims` as whole words. Before you commit (c), check that each name is a real export under `packages/libs/atlas-vue/src/flags/` or `packages/libs/atlas-vue/src/policy/`. Drop any name that is not, and say so in the PR. Add positive controls so the test cannot pass vacuously. The walker must collect more than one file. `dist/flags.js` plus its static imports must contain `atlas:flags`, and `dist/policy.js` plus its static imports must contain `atlas:policy`. If a hosted run shows a false positive, report the file and matched string; do not weaken the assertion without owner approval.

### Implementation for User Story 2

- [ ] T011 [P] [US2] Make sure `verbatimModuleSyntax` is on for `packages/libs/atlas-vue/tsconfig.json` (research R4 step 2). Find out on the hosted runner whether `@tsconfig/strictest` (pinned in the lockfile) already sets it, for example with `tsc --showConfig` in the type-check job. If it does not, add `"verbatimModuleSyntax": true` to `compilerOptions` in `packages/libs/atlas-vue/tsconfig.json`. If turning it on causes type errors in files other than `src/plugin.ts`, stop and report the list to the owner; do not fix other domains in this feature. Also confirm that `packages/libs/atlas-vue/src/plugin.ts` references `@atlas-vue/flags` and `@atlas-vue/policy` only through `import type` (`data-model.md` `AtlasOptions.flags`, `AtlasOptions.policy`).

**Checkpoint**: US2 is complete; the root entry is proven free of flag and policy code.

---

## Phase 5: User Story 3 - Same setup on server and hydrating client (Priority: P3)

**Goal**: `createAtlas({...})` with all four pieces installs and renders inside a server render, reading no browser API (R-157-5).

**Independent Test**: `npm run test` on the hosted runner (Node environment) passes the new four-piece server-render case in `packages/libs/atlas-vue/src/tests/plugin.test.ts` (contract C6, AC-157-4).

### Tests for User Story 3 ⚠️

- [ ] T012 [P] [US3] Add a four-piece server-render test to `packages/libs/atlas-vue/src/tests/plugin.test.ts` (research R7). Keep the existing three tests. Make test-double `FlagsPlugin` and `PolicyPlugin` objects whose `install(app)` calls `app.provide` with a local test `InjectionKey`; do not use the real Unleash or Flagsmith adapters or real sessions (G-2). Render a probe component that reads the locale (`useLocale`), the builder registry (`useBuilderRegistry`) and both test doubles. Mount it with `createSSRApp`, call `app.use(createAtlas({ locale, builder, flags, policy }))` and `renderToString` from `vue/server-renderer`, then assert the exact HTML. At the start of the test, assert that `window`, `document`, `navigator` and `localStorage` are `undefined`. That way a future switch away from the Node environment cannot hide browser-global reads.

### Implementation for User Story 3

- [ ] T013 [US3] Review `packages/libs/atlas-vue/src/plugin.ts` after T007 for any read of `window`, `document`, `navigator`, `localStorage` or another browser global, at module load or inside `install` (research R7). None is expected and no edit should be needed; remove any that is found.

**Checkpoint**: All three stories work and are tested on their own.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Docs in the same PR (package repository policy: update docs with every API or behaviour change), then hosted validation.

- [ ] T014 [P] Update `docs/i18n.md`. The API table row for `createAtlas(options?)` (around line 149) lists only `locale`; list all four options. The design note "Today the only domain is `locale`" (around line 547) is out of date; change it to describe the four optional fields. State the install order flags → policy → locale → builder. Do not name spec IDs (G-8).
- [ ] T015 [P] Update `docs/feature-flags.md` and `docs/policy.md` next to their `createAtlas` setup examples. Add one sentence each: flags and policy install before locale and builder, so their stores exist before the first render. Also mention that `createAtlas` installs them through `app.use`, so installing the same plugin object directly as well does not install it twice. Do not name spec IDs (G-8).
- [ ] T016 Run quickstart scenarios 1–5 (`.specify/features/157-atlas-vue-plugin/quickstart.md`) in `packages/libs/atlas-vue/` on a GitHub-hosted Actions run, with the build before the bundle test. Link the run and the tested head SHA in the PR body. If hosted Actions is unavailable, queue or escalate; do not run locally, on a VM or on the shared cluster. Merging still needs explicit owner authorisation and all gates.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1, T001)**: no dependencies.
- **Foundational (Phase 2, T002)**: after T001; blocks all stories (every test file types against `AtlasOptions`).
- **US1 (Phase 3)**: after T002.
- **US2 (Phase 4)**: after T002; independent of US1 (the type-only imports already exist).
- **US3 (Phase 5)**: after T002. The test (T012) is independent of US1. The review (T013) runs after T007 because both touch `src/plugin.ts`.
- **Polish (Phase 6)**: T014/T015 after T007 (docs describe the final behaviour); T016 after all other tasks.

### User Story Dependencies

- **US1 (P1)**: no dependency on other stories.
- **US2 (P2)**: no dependency on other stories.
- **US3 (P3)**: test is independent; the code review (T013) follows T007 only to avoid two edits to the same file.

### Within Each User Story

- Tests first: T003 → T004 → T005 → T006, all in one file, so in sequence. Then T007, T008, T009.
- `src/plugin.ts` is edited by T002 then T007 (and possibly T013), so in sequence.

### Parallel Opportunities

- After T002: T003 (US1 test file), T010 (US2 bundle test), T011 (US2 tsconfig) and T012 (US3 test in `plugin.test.ts`) touch different files and can run in parallel.
- T014 and T015 (different docs files) can run in parallel after T007.

---

## Parallel Example: after Phase 2

```text
Task: "T003 [US1] Create src/tests/plugin.install.test.ts (C1, C3, C4)"
Task: "T010 [US2] Create src/tests/plugin.bundle.test.ts (B1)"
Task: "T011 [US2] Ensure verbatimModuleSyntax in tsconfig.json"
Task: "T012 [US3] Add four-piece SSR test to src/tests/plugin.test.ts (C6)"
```

## Parallel Example: Polish

```text
Task: "T014 Update docs/i18n.md"
Task: "T015 Update docs/feature-flags.md and docs/policy.md"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. T001 (baseline check) → T002 (type alignment).
2. US1: T003–T006 (tests, T006 fails first) → T007 → T008 → T009.
3. **Stop and validate**: hosted `npm run test` passes `plugin.install.test.ts` and the existing flags, policy and plugin tests.

### Incremental Delivery

1. Setup + Foundational → type ready.
2. US1 → order, only-when-given and error behaviour proven (AC-157-1, AC-157-2).
3. US2 → bundle guarantee and compiler guard (AC-157-3).
4. US3 → server render proven (AC-157-4).
5. Polish → docs, then one hosted run covering all quickstart scenarios.

---

## Notes

- Instruction conflict to resolve before execution: repository policy says "CI is currently disabled; these local checks are the gate". The root repository policy and constitution G-1 require GitHub-hosted Actions only, with queue or escalate as the fallback. These tasks follow the root rules. The owner should confirm, or hosted CI should be enabled, before T016.
- Package size caps (package repository policy, D59) are unaffected by design. If any existing `bundleSize` test exceeds a cap in the hosted run, report the exact bytes to the owner; never raise a cap.
- [P] tasks = different files, no dependency on incomplete tasks. [USn] maps to the story table at the top.
