---
description: "Task list for the atlas-vue package shell"
---

# Tasks: atlas-vue package shell

**Input**: Design documents from `.specify/features/110-atlas-vue-package/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md) (symlink to `specs/110-atlas-vue-package.md`; read-only, never edit), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/](./contracts/), [quickstart.md](./quickstart.md)

**Tests**: Included. The spec's acceptance criteria require them (AC-110-4 lint negative test, AC-110-5 size test, AC-110-6 build output check), and [contracts/build-and-checks.md](./contracts/build-and-checks.md#package-tests-srctestspackage-new) defines the package tests.

**Organization**: The spec has no prioritized user stories. The stories below come from its three **Goals**, plus R-110-5 as a separate published contract. Every requirement and acceptance criterion is assigned to exactly one story or phase:

| Story        | Priority  | Spec source                                                 | Covers                                                     |
| ------------ | --------- | ----------------------------------------------------------- | ---------------------------------------------------------- |
| US1          | P1 🎯 MVP | Goal "builds, type-checks, tests and passes package checks" | R-110-4, R-110-8, AC-110-1, AC-110-2, AC-110-3             |
| US2          | P2        | Goal "one way to add a public entry"                        | R-110-1, R-110-9, R-110-10, AC-110-5, Design "three lines" |
| US3          | P3        | Goal "apps pay only for what they import"                   | R-110-2, R-110-3, R-110-6, AC-110-6                        |
| US4          | P4        | R-110-5 (`atlas-vue/css-target`)                            | R-110-5                                                    |
| Foundational | —         | Stack, G-7                                                  | R-110-11                                                   |
| Polish       | —         | —                                                           | R-110-7, AC-110-4 (both already met today; verified only)  |

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: The user story the task belongs to (US1–US4)
- Paths are relative to the repository root. The package is `packages/libs/atlas-vue/`, **not** `apps/atlas-monorepo/…` (research R1).

## Execution rules for every task

- **Where checks run**: builds, tests, typecheck and lint run only on GitHub-hosted Actions: the `quality` job in `.github/workflows/ci.yml` on the PR. Do not use agent compute, a developer machine as the gate, the retired `atlas-sandbox` VM or the shared GKE cluster. This overrides "local checks are the gate" in `packages/libs/atlas-vue/AGENTS.md` (research R12). If hosted Actions is unavailable, queue or escalate.
- **Size caps**: never raise an existing cap. If a measurement exceeds a carried-over cap, stop and bring the exact bytes to the package owner (`packages/libs/atlas-vue/AGENTS.md`, D59).
- **Fail closed (G-3)**: every new check reports a failure as an error. A missing budget or an unresolved specifier must never cause a skip.
- **Scope (G-8)**: do not change what existing entries export, do not edit the per-concern `bundleSize` tests, and do not edit `apps/storybook-vue/`.
- **Merge**: merge requires explicit owner authorization and all review gates, including the CodeRabbit review of the current head. These tasks grant no merge authority.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm the execution path and open the owner decisions the plan depends on.

- [ ] T001 Read `.github/workflows/ci.yml` (do not modify it) and confirm that its `quality` job runs `npm run typecheck`, `npm run build`, `npm run lint:package -w atlas-vue`, `npm run lint`, `npm run test:lint-rules` and `npm test` on `pull_request`. Every later verification step uses that job's logs. If the job is disabled or unavailable, stop and escalate (research R12).
- [ ] T002 [P] Draft the PR body section "Owner decisions" covering: R1 (keep the populated `src/index.ts` and use the path `packages/libs/atlas-vue/`), R10 (AC-110-6 means "no Vue source bundled"), R11 (CSS exports are exempt from `types`/`import`), and R8 (new budgets awaiting approval). Take the wording from `.specify/features/110-atlas-vue-package/research.md`. Do not edit `spec.md`.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Make the toolchain reproducible and prove that TypeScript 7 works with vue-tsc 3. Every later CI result depends on this.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T003 Pin every tool in `packages/libs/atlas-vue/package.json` `devDependencies` to the exact version in research R4 (no `^`/`~`), and add `"typescript": "7.0.2"`. Pin `@vitejs/plugin-vue` 6.0.11, `vue-tsc` 3.3.14, `vitest` 5.1.2, `publint` 0.3.25, `@arethetypeswrong/cli` 0.18.5, `tailwindcss` 4.3.5, `tsc-alias` 1.9.12, `@tailwindcss/vite` 4.3.5, `@tailwindcss/node` 4.3.5 and `@tsconfig/strictest` 2.0.9. Keep `vite` at 8.3.8. Leave `dependencies` and `peerDependencies` ranges unchanged. Cite data-model.md `Dependency policy.devDependencies`.
- [ ] T004 Update `package-lock.json` so that only the atlas-vue workspace specifiers and the newly declared `typescript` 7.0.2 change, and every other resolved version stays the same (G-7). Generate it with `npm install` in an environment the repository rules allow (not Capy compute). Review the diff and reject unrelated version changes.
- [ ] T005 Write `packages/libs/atlas-vue/src/tests/package/entries.test.ts` with a first `describe("tool pins")` block. It reads `packages/libs/atlas-vue/package.json` and asserts that every tool listed in T003 is declared in `devDependencies` with a specifier matching `/^\d+\.\d+\.\d+$/`, and that `typescript` is `7.0.2` (R-110-11; data-model.md `Dependency policy.devDependencies`).
- [ ] T006 **Checkpoint (hosted CI)**: push T003–T005 and check that the `quality` job's `npm run typecheck` and `npm run build` pass with TypeScript 7.0.2 resolved for atlas-vue (quickstart scenario 0). **If vue-tsc 3.3.14 cannot run on TypeScript 7.0.2, stop and escalate to the spec owner.** Do not fall back to 5.9.3 on your own (research R3). Record the head SHA and the result for the PR body.

**Checkpoint**: The toolchain is pinned and TypeScript 7 is proven on hosted CI. User stories can now start.

---

## Phase 3: User Story 1 - The shell builds and emits declarations consumers can resolve (Priority: P1) 🎯 MVP

**Goal**: `npm run build` emits `dist/atlas-vue.js` and `dist/src/index.d.ts`. Every relative specifier in `.d.ts` files carries `.js`, and no `@atlas-vue/` alias is left. `publint` and `attw --profile esm-only` pass, and the type-check covers source and tests.

**Independent Test**: On hosted CI, quickstart scenarios 0, 1 (atlas-vue files only), 2 (`dist.test.ts` only) and 4 pass. On a throwaway CI branch, deleting `dist/src/utils/index.d.ts` before `dts-extensions.mjs` runs makes the build exit 1 and name the specifier.

### Tests for User Story 1 ⚠️

> Write these tests first. Since no local runs are allowed, the first hosted CI run must show them failing against the current `dts-extensions.mjs` (the bare `import "…"` and leftover-alias cases).

- [ ] T007 [US1] Create `packages/libs/atlas-vue/src/tests/package/dist.test.ts`, which needs `dist/`. Add a `describe("build output")` block that asserts:
  - `dist/atlas-vue.js` and `dist/src/index.d.ts` exist (AC-110-1);
  - in every `dist/**/*.d.ts`, each relative specifier in `from "…"`, `import("…")` and bare `import "…"` ends in `.js` and resolves to an existing `.d.ts` (R-110-4);
  - no `dist/**/*.d.ts` contains an `@atlas-vue/` specifier.

  Resolve `dist` with `fileURLToPath(new URL("../../../dist/", import.meta.url))`, as `src/tests/flags/bundleSize.test.ts` does. A missing `dist/` must fail the test, not skip it (G-3).

### Implementation for User Story 1

- [ ] T008 [US1] Harden `packages/libs/atlas-vue/scripts/dts-extensions.mjs` to the contract in contracts/build-and-checks.md (`scripts/dts-extensions.mjs`):
  - Extend the regex so it also rewrites bare `import "./x"` side-effect imports.
  - Leave a specifier that already ends in `.js` and resolves unchanged, so the script stays idempotent.
  - Collect every relative specifier that resolves to neither `<spec>.d.ts` nor `<spec>/index.d.ts` (and does not already end in a resolving `.js`) as `file:specifier`.
  - After the rewrite pass, also collect every `@atlas-vue/` specifier left in any `.d.ts`.
  - If either list is non-empty, print it to stderr and `process.exit(1)`.

  Do not change the script's invocation in `package.json`.

- [ ] T009 [US1] Leave the `build`, `typecheck`, `test` and `lint:package` scripts in `packages/libs/atlas-vue/package.json` unchanged (R-110-8; contracts/build-and-checks.md "Scripts"). Confirm that `lint:package` still ends with `--profile esm-only --exclude-entrypoints style.css tailwind.css`. This task makes no edit; record the confirmation for the PR body.
- [ ] T010 [US1] **Verify on hosted CI**: `npm run build`, `npm run lint:package -w atlas-vue`, `npm run typecheck` and `src/tests/package/dist.test.ts` pass on the PR head (AC-110-1, AC-110-2, AC-110-3). Then, on a throwaway CI branch only, run the quickstart negative check "Delete `dist/src/utils/index.d.ts` before running `dts-extensions.mjs`" and confirm the script exits 1 and names the specifier. Record the results and SHAs.

**Checkpoint**: The MVP is verified. The shell builds, emits declarations consumers can resolve, and passes the package checks.

---

## Phase 4: User Story 2 - One way to add a public entry (Priority: P2)

**Goal**: Adding an entry takes exactly three edits: an `exports` key, a Vite `lib.entry` key and a budget row. A test fails if any of the three is missing. The TSDoc lint picks up the new source with no extra edit, and every entry is held to a raw and gzip-9 budget that has a recorded reason.

**Independent Test**: On hosted CI, `entries.test.ts`, `budget.test.ts` and `entrySize.test.ts` pass, and `npm run lint` passes with the derived file list. On a throwaway branch, the quickstart negative check "Add an `exports` key without a `lib.entry` or budget" fails `entries.test.ts`.

### Tests for User Story 2 ⚠️

- [ ] T011 [P] [US2] Create `packages/libs/atlas-vue/src/tests/package/budget.test.ts` (AC-110-5; no `dist/` needed). Using the pure checker from T014 and in-memory `Buffer` inputs, assert that `checkBudget` passes at and under the budget, and **fails** when raw alone exceeds it, when gzip alone exceeds it, and when both do (data-model.md `Budget.raw`, `Budget.gzip`). Also assert that a budget table missing an entry name is reported as a failure, not a skip (G-3).
- [ ] T012 [US2] Add a `describe("entry lists in step")` block to `packages/libs/atlas-vue/src/tests/package/entries.test.ts`, which needs no build. Import the default export of `packages/libs/atlas-vue/vite.config.ts`, the budget table from `budgets.ts` and `package.json`. Assert:
  - the set of JS `exports` keys (excluding `*.css` keys, see data-model.md `Asset export`) mapped to `name` equals the `build.lib.entry` key set, which equals the budget key set (data-model.md `Entry.name`, `Entry.exportKey`, `Entry.budget`);
  - every JS export has both `types` and `import`, with `types` listed first (R-110-1);
  - `import` equals `./dist/<name>.js` (data-model.md `Entry.distJs`);
  - `types` equals `./dist/src/<source without .ts>.d.ts` (data-model.md `Entry.distDts`);
  - each `lib.entry` value ends in `src/index.ts` for `atlas-vue`, otherwise in `src/<name>.ts`, and that file exists (data-model.md `Entry.source`).

  Depends on T005 (same file).

- [ ] T013 [P] [US2] Create `packages/libs/atlas-vue/src/tests/package/entrySize.test.ts`, which needs `dist/`. For every Vite `lib.entry` key, measure `exclusiveFiles` with `measure` (T014) and check it with `checkBudget` against `budgets.ts`. Use one `it` per entry. A missing budget fails (R-110-9; data-model.md `Entry.budget`). The failure message must print the measured raw and gzip bytes, so hosted CI logs supply the proposed numbers for T016.

### Implementation for User Story 2

- [ ] T014 [P] [US2] Create `packages/libs/atlas-vue/src/tests/package/budget.ts`. It exports:
  - `type Budget = { raw: number; gzip: number; reason: string }`, with constraints from data-model.md `Budget.raw`, `Budget.gzip` and `Budget.reason`;
  - `importsOf(file, seen?)`: the relative `import`/`import()` walker, using the regex from `src/tests/flags/bundleSize.test.ts` lines 18–33;
  - `exclusiveFiles(dist, name)`: the root returns every file reachable from `dist/atlas-vue.js`; other entries return the files reachable from `dist/<name>.js` minus the root's set (data-model.md Budget "Exclusive chunks");
  - `measure(files)`: summed unminified bytes and summed per-file `gzipSync(…, { level: 9 })` bytes;
  - `checkBudget(measured, budget)`: returns `{ ok, failures }`, checking raw and gzip separately.

  Add a `validateBudget(budget)` that rejects `raw <= 0`, `gzip <= 0`, `gzip > raw` and an empty `reason`. Pure functions only, no `vitest` import.

- [ ] T015 [US2] Create `packages/libs/atlas-vue/src/tests/package/budgets.ts`: a `Record<string, Budget>` keyed by Vite entry name (data-model.md `Entry.name`, `Budget.raw`, `Budget.gzip`, `Budget.reason`). Copy these caps **verbatim** (research R8):

  | Entry             | raw / gzip      | Reason source                       |
  | ----------------- | --------------- | ----------------------------------- |
  | `builder`         | 27,860 / 10,690 | `packages/libs/atlas-vue/AGENTS.md` |
  | `flags`           | 3,700 / 1,800   | D62                                 |
  | `flags/unleash`   | 1,010 / 605     | D62 / ATLAS-167                     |
  | `flags/flagsmith` | 1,360 / 770     | D62 amendment / ATLAS-167           |
  | `policy`          | 4,420 / 1,960   |                                     |
  | `router`          | 1,600 / 800     |                                     |
  | `policy/router`   | 555 / 372       |                                     |
  | `flags/router`    | 530 / 380       |                                     |

  Each `reason` quotes the decision or comment from the existing `src/tests/<concern>/bundleSize.test.ts` or from `AGENTS.md`. Leave `atlas-vue` and `testing` out of the table until T016, so the generic test fails closed for them.

- [ ] T016 [US2] After the first hosted CI run of T013, add `atlas-vue` and `testing` rows to `packages/libs/atlas-vue/src/tests/package/budgets.ts`. Use the measured raw/gzip from the CI log plus about 5%, rounded up to the nearest 10. Set `reason` to "measured on <SHA> plus about 5%; proposed, awaiting owner approval" (data-model.md `Budget.reason`; state `proposed`). List both numbers in the PR body's "Owner decisions". Do not merge until the owner approves them (research R8).
- [ ] T017 [US2] **Escalation gate**: if `entrySize.test.ts` shows that a carried-over cap from T015 is exceeded because the generic exclusive-chunk measurement differs from the old per-concern measurement (for example, `flags/unleash` and `flags/flagsmith` were measured as single files), do not change the cap. Report the exact bytes and the measurement difference to the package owner and record them in the PR body (`packages/libs/atlas-vue/AGENTS.md`, D59).
- [ ] T018 [P] [US2] In `eslint.config.js`, replace the hand-written `files` list of the `atlas/exported-jsdoc` block (lines 734–745) with a list derived from `packages/libs/atlas-vue/package.json` `exports`. Read it with `readFileSync` + `JSON.parse`, keep the keys whose value is an object (JS entries; data-model.md `Asset export` exclusion), and map `.` → `atlasSrc + "/index.ts"` and `./<name>` → `atlasSrc + "/<name>.ts"` (data-model.md `Entry.source`; R-110-10). Keep the rule and plugin configuration unchanged.
- [ ] T019 [US2] **Verify on hosted CI**: `entries.test.ts`, `budget.test.ts`, `entrySize.test.ts` and `npm run lint` pass. The derived lint list still covers all 10 existing entry sources. On a throwaway branch only, run the quickstart negative checks "Add an `exports` key without a `lib.entry` or budget" and "Change `vue-tsc` to `^3.3.14`", and confirm each fails `entries.test.ts`.

**Checkpoint**: The add-an-entry rule is enforced, and every existing entry has a budget, carried over or proposed.

---

## Phase 5: User Story 3 - Apps pay only for what they import (Priority: P3)

**Goal**: No peer or runtime dependency code is bundled, shared code lives in named chunks and is never duplicated, only CSS is side-effectful, and the dependency set is exactly the allowed one.

**Independent Test**: On hosted CI, the build guard passes and `dist.test.ts` "no bundled Vue" plus the `entries.test.ts` dependency block pass. On a throwaway branch, the quickstart negative check "Temporarily delete `peerDependencies.vue`" makes the build fail in the guard plugin.

### Tests for User Story 3 ⚠️

- [ ] T020 [US3] Add a `describe("dependency policy")` block to `packages/libs/atlas-vue/src/tests/package/entries.test.ts`. Assert:
  - the `dependencies` key set is exactly `clsx`, `class-variance-authority`, `ts-pattern` (data-model.md `Dependency policy.dependencies`);
  - `peerDependencies.vue` is `^3.5`, and `vue-router`, if present, is marked `optional: true` in `peerDependenciesMeta` (data-model.md `Dependency policy.peerDependencies`);
  - `sideEffects` deep-equals `["**/*.css"]` (R-110-6).

  Depends on T012 (same file).

- [ ] T021 [US3] Add a `describe("no bundled dependencies")` block to `packages/libs/atlas-vue/src/tests/package/dist.test.ts` (AC-110-6, interpreted per research R10). Scan `dist/**/*.js` and assert:
  - every import specifier equal to `vue` or starting with `vue/` (likewise for each peer and dependency name) is a bare specifier, never a relative path;
  - no file contains `/node_modules/`, `@vue/shared`, `@vue/runtime-core` or `@vue/reactivity` markers.

  Depends on T007 (same file).

### Implementation for User Story 3

- [ ] T022 [US3] In `packages/libs/atlas-vue/vite.config.ts`, replace the hand-written `rollupOptions.external` array with a function derived from `package.json`. Read `peerDependencies` and `dependencies` with `readFileSync` (as the file already does for `tsconfig.json`), regex-escape each name, and build `^(?:name1|name2|…)(?:/|$)` (data-model.md `Dependency policy.Build externals`; research R5). This adds `vue-router` and every `name/…` subpath. Keep `formats: ["es"]`, `fileName`, `chunkFileNames: "chunks/[name]-[hash].js"` and the `manualChunks` → `"composables"` grouping unchanged (R-110-3; research R6).
- [ ] T023 [US3] Add an inline guard plugin `atlas-vue-bundle-guard` to `plugins` in `packages/libs/atlas-vue/vite.config.ts`. In `generateBundle(_, bundle)`, walk every output of `type === "chunk"` and call `this.error(…)`, listing the module and chunks, if:
  - a module ID appears in more than one chunk's `moduleIds`, or
  - a module ID contains `/node_modules/<name>/` for any peer or dependency name from T022, or contains `/node_modules/@vue/`.

  Do not add exemptions. If a virtual or helper module trips the check on CI, escalate rather than adding a silent allow-list (G-3; contracts/build-and-checks.md "`vite.config.ts` obligations").

- [ ] T024 [US3] **Verify on hosted CI**: `npm run build` passes with the guard and the full `npm test` passes, including the existing per-concern `bundleSize` tests with caps unchanged (quickstart scenario 3). On a throwaway branch only, delete `peerDependencies.vue` and confirm the guard fails the build. Record the SHAs.

**Checkpoint**: Dependency and chunking rules are configured and enforced at build time and by tests.

---

## Phase 6: User Story 4 - Shared browser targets published as `atlas-vue/css-target` (Priority: P4)

**Goal**: One module, `src/css-target.ts`, defines the browser floor. The library's own build uses it for both JS (`build.target`) and CSS (`build.cssTarget`), and other builds import it as `atlas-vue/css-target`.

**Independent Test**: On hosted CI, `dist/css-target.js` and `dist/src/css-target.d.ts` exist, `attw` reports no problems for `./css-target`, the four package tests pass with the new entry, and the storybook build still succeeds through the root shim (quickstart scenarios 1, 4, 6).

**Depends on**: US2 (the budget table and `entries.test.ts` sync check, which require the third "line" of a new entry).

### Tests for User Story 4 ⚠️

- [ ] T025 [US4] Extend the `describe("build output")` block in `packages/libs/atlas-vue/src/tests/package/dist.test.ts` to also require `dist/css-target.js` and `dist/src/css-target.d.ts`, and assert that `dist/css-target.js` has no `import` statements (contracts/package-exports.md "`atlas-vue/css-target`"). Depends on T021 (same file).

### Implementation for User Story 4

- [ ] T026 [P] [US4] Create `packages/libs/atlas-vue/src/css-target.ts`, exporting `cssTarget` as an `as const` readonly tuple, per data-model.md `CssTarget.cssTarget`. Add the TSDoc from contracts/package-exports.md ("Browser floor for JavaScript and CSS output of atlas-vue and every build that ships it."). Use no imports and no side effects.
- [ ] T027 [US4] Replace the contents of `packages/libs/atlas-vue/css-target.ts` (package root) with a one-line re-export, `export { cssTarget } from "./src/css-target.js";`, plus a comment that it is a transitional shim for `apps/storybook-vue/.storybook/main.ts` and should be deleted once storybook imports `atlas-vue/css-target` (research R2). Depends on T026.
- [ ] T028 [US4] In `packages/libs/atlas-vue/vite.config.ts`:
  - change the import to `import { cssTarget } from "./src/css-target.js";`;
  - set both `build.target: [...cssTarget]` and `build.cssTarget: [...cssTarget]` (data-model.md `CssTarget.cssTarget`; R-110-5), keeping the D24 comment and extending it to say JS too;
  - add `"css-target": resolve(import.meta.dirname, "./src/css-target.ts")` to `build.lib.entry` (data-model.md `Entry.name`, `Entry.source`).

  Depends on T026 and T022/T023 (same file).

- [ ] T029 [US4] Add `"./css-target": { "types": "./dist/src/css-target.d.ts", "import": "./dist/css-target.js" }` to `packages/libs/atlas-vue/package.json` `exports`, after `./testing` and before the CSS asset keys, with `types` first (data-model.md `Entry.exportKey`, `Entry.distJs`, `Entry.distDts`; contracts/package-exports.md "Export map").
- [ ] T030 [US4] After the first hosted CI run that includes T028/T029, add a `css-target` row to `packages/libs/atlas-vue/src/tests/package/budgets.ts`. Use the measured size plus about 5%, rounded up to the nearest 10, with the `reason` "measured on <SHA> plus about 5%; proposed, awaiting owner approval" (data-model.md `Entry.budget`, `Budget.raw`, `Budget.gzip`, `Budget.reason`). This must be the smallest budget in the table (contracts/package-exports.md guarantee). Add it to the PR body's "Owner decisions". Depends on T015/T016.
- [ ] T031 [US4] **Verify on hosted CI**: quickstart scenario 1 (all four `dist` files), scenario 2 (all package tests), scenario 4 (`attw` clean for `./css-target`) and scenario 6 (storybook builds through the shim via the root `npm run build`). Confirm that `npm run lint` covers `src/css-target.ts` through the derived list from T018.

**Checkpoint**: All four stories are complete. The package has 11 JS entries and 2 CSS asset exports.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Verify the requirements that already hold, update documentation, and collect the gate evidence.

- [ ] T032 [P] Confirm, without editing, that `eslint.config.js` still applies `no-restricted-imports` with `(^|/)\.\./` to `packages/libs/atlas-vue/src/**`, and that `eslint-rules/domain-imports.test.js` still contains the `../` negative case (AC-110-4; R-110-7). Its hosted CI result is quickstart scenario 5 (`npm run test:lint-rules`).
- [ ] T033 [P] Confirm, without editing, that `packages/libs/atlas-vue/vitest.config.ts` uses `mergeConfig` with `vite.config.ts` and does not redeclare aliases, and that `packages/libs/atlas-vue/tsconfig.json` `compilerOptions.paths` remains the only alias declaration (data-model.md `Path alias.alias → path`; R-110-7).
- [ ] T034 [P] Search `docs/` for atlas-vue entry points or browser targets (`css-target`, `cssTarget`, "browser floor"). In the same PR, update any page that documents them so it covers the `atlas-vue/css-target` entry and the three-edit "add an entry" rule from contracts/package-exports.md (required by `packages/libs/atlas-vue/AGENTS.md`). If no page covers them, say so in the PR body.
- [ ] T035 Run all of quickstart scenarios 0–6 from `.specify/features/110-atlas-vue-package/quickstart.md` on the final PR head through the hosted `quality` job. Record the head SHA and every result in the PR body, including the throwaway-branch negative-check SHAs from T010, T019 and T024, and any failures or unavailable prerequisites.
- [ ] T036 Complete the PR body "Owner decisions" section drafted in T002 with the R1/R10/R11 confirmations and the R8 budget approvals for `atlas-vue`, `testing` and `css-target`. Wait for the automatic CodeRabbit review of the final head and address every finding. Do not merge without explicit owner authorization and all gates passing.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: no dependencies.
- **Foundational (Phase 2)**: depends on Setup. The T006 checkpoint (TypeScript 7 on hosted CI) **blocks all stories**. If it fails, everything stops for the owner's decision.
- **US1 (Phase 3)**: depends on Foundational only.
- **US2 (Phase 4)**: depends on Foundational. Its `entries.test.ts` edits follow T005.
- **US3 (Phase 5)**: depends on Foundational. It shares `entries.test.ts` with US2 (T020 after T012) and `dist.test.ts` with US1 (T021 after T007). Its logic is otherwise independent.
- **US4 (Phase 6)**: depends on **US2** (budget table and sync test) and touches `vite.config.ts` after US3 (T028 after T022/T023).
- **Polish (Phase 7)**: depends on all stories.

### User Story Dependencies

```text
Setup ─► Foundational (T006 TS7 gate)
            ├─► US1 (P1, MVP) ─────────────┐
            ├─► US2 (P2) ──────────► US4 (P4)
            └─► US3 (P3) ─(vite.config)─► US4
                              all ─► Polish
```

### Shared-file ordering (no [P] across these)

- `packages/libs/atlas-vue/src/tests/package/entries.test.ts`: T005 → T012 → T020
- `packages/libs/atlas-vue/src/tests/package/dist.test.ts`: T007 → T021 → T025
- `packages/libs/atlas-vue/src/tests/package/budgets.ts`: T015 → T016 → T030
- `packages/libs/atlas-vue/vite.config.ts`: T022 → T023 → T028
- `packages/libs/atlas-vue/package.json`: T003 → T029

### Within Each User Story

- Write the tests first. The first hosted CI run should show them failing for the gap they cover.
- Implement, then verify on hosted CI (the "Verify" task closes each story).
- Budget numbers for new entries come only from hosted CI measurements and need owner approval.

### Parallel Opportunities

- Setup: T002 runs alongside T001.
- US2: T011, T013, T014 and T018 touch different files and can start together. T012 waits on T005.
- US4: T026 can start as soon as US2 starts. It does not touch shared files.
- Polish: T032, T033 and T034 run in parallel.
- US1 and US2 can proceed in parallel after Foundational. US3 can proceed in parallel apart from its shared-file ordering.

---

## Parallel Example: User Story 2

```bash
# Different files, no unmet dependencies; start together:
Task: "T011 Create budget.test.ts (AC-110-5) in packages/libs/atlas-vue/src/tests/package/budget.test.ts"
Task: "T013 Create entrySize.test.ts in packages/libs/atlas-vue/src/tests/package/entrySize.test.ts"
Task: "T014 Create pure budget helpers in packages/libs/atlas-vue/src/tests/package/budget.ts"
Task: "T018 Derive exported-jsdoc file list from exports in eslint.config.js"
```

## Parallel Example: User Story 1 and User Story 4 setup

```bash
# After the Foundational gate, these touch disjoint files:
Task: "T008 Harden packages/libs/atlas-vue/scripts/dts-extensions.mjs"
Task: "T026 Create packages/libs/atlas-vue/src/css-target.ts"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1 Setup.
2. Phase 2 Foundational. **Stop at T006** if TypeScript 7 fails on hosted CI.
3. Phase 3 US1: harden the declaration pipeline and prove AC-110-1/2/3 on hosted CI.
4. **Stop and validate**: consumers get resolvable types, and the package checks pass.

### Incremental Delivery

1. Foundational → toolchain reproducible.
2. US1 → build and declarations verified (MVP).
3. US2 → add-an-entry rule and budgets enforced (needs owner approval of the proposed budgets before merge).
4. US3 → dependency and chunk guarantees enforced.
5. US4 → `atlas-vue/css-target` published, using the US2 rule.
6. Polish → full quickstart on the final head and owner decisions recorded.

Each increment can be a reviewable commit on the same feature branch. A merge happens only once, with explicit owner authorization and all gates passing.

---

## Notes

- `[P]` tasks touch different files and have no unmet dependencies.
- No task edits `spec.md`, `apps/storybook-vue/`, the per-concern `bundleSize` tests, or what existing entries export.
- Every constrained field in data-model.md is cited by at least one implementing task:
  - `Entry.name` (T012, T015, T028), `Entry.exportKey` (T012, T029), `Entry.source` (T012, T018, T028), `Entry.distJs` / `Entry.distDts` (T012, T029), `Entry.budget` (T012, T013, T030);
  - `Budget.raw` / `Budget.gzip` / `Budget.reason` (T011, T014, T015, T016, T030);
  - `CssTarget.cssTarget` (T026, T028);
  - `Dependency policy.peerDependencies` (T020), `Dependency policy.dependencies` (T020), `Dependency policy.devDependencies` (T003, T005), `Dependency policy.Build externals` (T022);
  - `Path alias.alias → path` (T033);
  - `Asset export` (T012, T018).
