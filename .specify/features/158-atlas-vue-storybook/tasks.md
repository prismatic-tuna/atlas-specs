---
description: "Task list for SPEC-158 atlas-vue Storybook"
---

# Tasks: atlas-vue Storybook

**Input**: Design documents from `.specify/features/158-atlas-vue-storybook/` (`spec.md` is a symlink to the approved `specs/158-atlas-vue-storybook.md`, and is not edited)

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/cli.md, contracts/preview.md, quickstart.md

**Tests**: Included. R-158-10 requires a self-test, with fixtures, for every check that must fail on bad input. Each fixture and self-test task comes before the check it proves.

**Organization**: The spec has no numbered user stories, so the stories below come from its Goals and Requirements. Each phase is one story and can be tested on its own.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: US1–US5, defined below
- Paths are from the repository root. The workspace is `apps/storybook-vue/` (research R1), not the spec's `apps/atlas-monorepo/storybook-vue/`
- Data-model citations use the form `data-model.md` › _Section_`.field`, where _Section_ is the `##` heading without its parenthetical

## Execution rules (all tasks)

- Builds, tests, typecheck and the check scripts run **only** on GitHub-hosted Actions (`ci.yml` Node job; constitution G-1, `AGENTS.md`). Never use Capy compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate. "Verify" tasks below mean reading the code, or reading a hosted CI log.
- Do not import library source anywhere. `packages/libs/atlas-vue/` is not changed by this feature (G-6).
- Do not merge. This feature grants no merge authority.

## Findings that change the plan

- **`apps/storybook-vue/tsconfig.json` already exists.** Plan R9 says it is missing. It does not extend `@tsconfig/strictest`, does not include `vitest.config.ts` and does not exclude `scripts/fixtures`. T004 edits it instead of creating it.
- **No nx change is needed (R11).** `nx.json` `targetDefaults` already gives `build`, `typecheck` and `test` the setting `dependsOn: ["^build"]`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Pinned toolchain, typecheck project and the upstream prerequisite check

- [ ] T001 Read `packages/libs/atlas-vue/package.json` (read only) and confirm that `exports` has a `"./css-target"` key with JS and `types` targets (research R2). Record the result under T017 in `.specify/features/158-atlas-vue-storybook/tasks.md`. If the key is missing, mark T017 **BLOCKED** and escalate to the `atlas-vue` owner. Do not edit the library, and do not add a workaround
- [ ] T002 Edit `apps/storybook-vue/package.json` (research R8; contracts/cli.md "npm scripts"):
  - Set `storybook`, every `@storybook/*` package and `eslint-plugin-storybook` to the same exact version, `10.6.9`, with no caret.
  - Add `typescript` as an exact-version devDependency.
  - Add `@tsconfig/strictest` as an exact devDependency, at the version the library uses, unless the root workspace already provides it pinned.
  - Leave the `dev`, `build`, `test`, `typecheck` and `screenshots` scripts unchanged.
  - Add no runtime dependencies.
- [ ] T003 Update the root `package-lock.json` to match T002 with `npm install --package-lock-only`, which resolves only and does not build or test, then commit it (G-7). Acceptance is `npm ci` in the hosted `ci.yml` job (depends on T002)
- [ ] T004 [P] Edit the existing `apps/storybook-vue/tsconfig.json` to match research R9:
  - `extends: "@tsconfig/strictest"`
  - `moduleResolution: "bundler"`
  - `types: ["vite/client", "@vitest/browser/providers/playwright"]`
  - `resolveJsonModule: true`
  - `include`: `src`, `.storybook` and `vitest.config.ts`
  - `exclude`: `node_modules` and `scripts/fixtures`

  Keep `jsx: "preserve"`, and keep `lib` with DOM. Keep `apps/storybook-vue/vitest.shims.d.ts` in the project if it is still referenced.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Make `npm run test` run the self-tests next to the browser stories. Every story phase adds a self-test that depends on this.

**⚠️ CRITICAL**: The self-test tasks in US1–US3 and US5 need this phase to be complete

- [ ] T005 Edit `apps/storybook-vue/vitest.config.ts` (research R3):
  - Keep the existing `storybook` project exactly as it is: `storybookTest`, Playwright, a single headless `chromium` instance and `.storybook/vitest.setup.ts`.
  - Add a second project named `self-tests` with `environment: "node"`, `include: ["scripts/self-tests/*.test.mjs"]`, no browser and no `storybookTest` plugin.
  - Make sure neither project picks up anything under `scripts/fixtures/`.

**Checkpoint**: `npm run test` runs both projects. With no self-test files yet, `self-tests` reports no files, and the `storybook` project behaves as before.

---

## Phase 3: User Story 1 - Every story is an accessible browser test (Priority: P1) 🎯 MVP

**Goal**: `npm run test` renders every story in one headless Chromium instance. A render error, a failed play function or an axe violation fails the run, and a self-test proves that axe violations fail it (R-158-3, R-158-7, R-158-10, D-158-1, D-158-2, AC-158-1).

**Independent Test**: In the hosted CI log for `npm run test -w @atlas/storybook-vue`:

- the `storybook` project passes every story file;
- `a11y-violation.test.mjs` passes, because its fixture run failed with `button-name` (quickstart scenarios 1 and 7).

### Tests for User Story 1 ⚠️

- [ ] T006 [P] [US1] Create `apps/storybook-vue/scripts/fixtures/a11y/Violation.stories.ts` (research R4). It holds one story: an icon-only `AtlasButton` with no accessible name, which triggers the axe rule `button-name`. It imports `atlas-vue` by package name only, following `data-model.md` › _Story file_`.Imports`
- [ ] T007 [P] [US1] Create the fixture Storybook config at `apps/storybook-vue/scripts/fixtures/a11y/.storybook-a11y/main.ts` and `apps/storybook-vue/scripts/fixtures/a11y/.storybook-a11y/preview.ts`:
  - `main.ts` sets `stories` to `../Violation.stories.ts` only, with the same framework and addons as `apps/storybook-vue/.storybook/main.ts`.
  - `preview.ts` re-exports the real `apps/storybook-vue/.storybook/preview.ts`, so `a11y.test: "error"` comes from the real preview.
- [ ] T008 [US1] Create `apps/storybook-vue/scripts/fixtures/a11y/vitest.config.ts`. It uses `storybookTest({ configDir: <this dir>/.storybook-a11y })` with Playwright, headless `chromium` and `setupFiles` set to the real `apps/storybook-vue/.storybook/vitest.setup.ts` (depends on T007)
- [ ] T009 [US1] Create `apps/storybook-vue/scripts/self-tests/a11y-violation.test.mjs` (contracts/cli.md "Self-tests").
  - Use `spawnSync(process.execPath, [<vitest bin>, "run", "--config", "scripts/fixtures/a11y/vitest.config.ts"])` with `cwd` set to `apps/storybook-vue`.
  - Assert `status !== 0`, and that stdout plus stderr contains `button-name`.
  - Follow `data-model.md` › _Self-test case_`.check` (`a11y`), `.bad input` and `.expected`. Per _Self-test case_`.good input`, there is no good-input run, because the `storybook` project covers it (depends on T005 and T008).

### Implementation for User Story 1

- [ ] T010 [US1] Check `apps/storybook-vue/.storybook/preview.ts` against contracts/preview.md "Preview setup", and fix only what differs:
  - `parameters.a11y.test = "error"`.
  - `createAtlas` with `resolveStoryMessage`, `storyFlags` and `storyPolicy.plugin`. See `data-model.md` › _Story app context_`.Locale`, `.Flags` and `.Policy`.
  - `AtlasIconKey` resolver backed by `@lucide/vue`, as in `data-model.md` › _Story app context_`.Icons`.
  - `StoryControls` and `StoryControlButton` registered globally.
  - `atlas-vue/style.css` imported before `./preview.css`.
- [ ] T011 [P] [US1] Check `apps/storybook-vue/.storybook/storyPolicy.ts` and `apps/storybook-vue/.storybook/storyFlags.ts` against contracts/preview.md "Helpers". Follow `data-model.md` › _Story app context_`.Policy`, including the identity state transitions (G-3), and _Story app context_`.Flags`. Fix only what differs
- [ ] T012 [P] [US1] Check that `apps/storybook-vue/.storybook/vitest.setup.ts` still calls `resetTopLayer()` between stories and applies the project annotations from the real preview (research R10)
- [ ] T013 [US1] Using the hosted CI `npm run test` log, fix every story under `apps/storybook-vue/src/stories/` that fails to render, fails its play function or has an axe violation, so that each one meets `data-model.md` › _Story file_`.Test result`. Do not weaken `a11y.test`, and do not add per-story a11y opt-outs (D-158-2) (depends on T005 and T010)

**Checkpoint**: The MVP is in place. Every story is a browser test, and a11y failures are proven to fail the run.

---

## Phase 4: User Story 2 - Stories use only the public package (Priority: P1)

**Goal**: No file imports library source. The CSS target comes from `atlas-vue/css-target`, and an import check proves both rules (R-158-2, R-158-8, D-158-3, AC-158-4).

**Independent Test**: In the hosted CI log, `check-imports.test.mjs` passes. That means the fixture run fails with `imports library source` and the real tree prints `check-imports: ok` (quickstart scenario 4).

### Tests for User Story 2 ⚠️

- [ ] T014 [P] [US2] Create `apps/storybook-vue/scripts/fixtures/imports/LibrarySource.stories.ts` with one import of each forbidden form, following `data-model.md` › _Story file_`.Imports`:
  - a relative import into `packages/libs/atlas-vue/src/components/Buttons/`;
  - an `@atlas-vue/*` alias;
  - `atlas-vue/<subpath>` with a subpath that is not in `exports`.

  The file is outside the story glob and is excluded from typecheck by T004.

- [ ] T015 [US2] Create `apps/storybook-vue/scripts/self-tests/check-imports.test.mjs` (contracts/cli.md "Self-tests"):
  - **Fixture run:** `--root scripts/fixtures/imports`. Assert `status !== 0` and output containing `imports library source`, with one line per forbidden form from T014.
  - **Real-tree run:** no arguments. Assert `status === 0` and output containing `check-imports: ok`.

  Follow `data-model.md` › _Self-test case_`.check`, `.good input`, `.bad input` and `.expected`. The real-tree assertion stays red until T017 lands, which is expected (depends on T005 and T014).

### Implementation for User Story 2

- [ ] T016 [US2] Create `apps/storybook-vue/scripts/check-imports.mjs` following research R6 and contracts/cli.md "`scripts/check-imports.mjs`":
  - `--root` can be repeated. The defaults are `src`, `.storybook` and `vitest.config.ts`, and `scripts/` is never scanned by default.
  - Scan `.ts`, `.mts`, `.mjs` and `.js` files, and collect specifiers with `ts.preProcessFile`.
  - Read the allowed subpaths from the resolved `atlas-vue` `package.json` `exports` keys.
  - Apply the allowed-import rule in `data-model.md` › _Story file_`.Imports`.
  - Print the exact messages and exit codes from the contract.
  - Exit 1 on an unknown argument, or if a root is missing (G-3).
- [ ] T017 [US2] **Gated by T001.** In `apps/storybook-vue/.storybook/main.ts`, replace line 5 (`import { cssTarget } from "../../../packages/libs/atlas-vue/css-target"`) with `import { cssTarget } from "atlas-vue/css-target"`. Keep the Vite `build.cssTarget` set from it.
  - If T001 found the export missing, leave this task **BLOCKED**. Do not keep, copy or re-point the source import (research R2, G-3).
  - _T001 result:_ _(fill in)_
- [ ] T018 [US2] Using the hosted CI log of the T015 real-tree run, fix every other violation reported in `apps/storybook-vue/src/stories/` and `apps/storybook-vue/.storybook/`. Use the `atlas-vue` entries listed in contracts/preview.md "Package imports" (depends on T016)

**Checkpoint**: The import check passes on the real tree and fails on the fixture. While T017 is BLOCKED, it correctly fails on `main.ts`.

---

## Phase 5: User Story 3 - Every family has a story file covering its documented states (Priority: P2)

**Goal**: Each `atlas-vue` component family maps to at least one story file. Shared concerns have their own story files, and a coverage check proves it (R-158-6, AC-158-5).

**Independent Test**: In the hosted CI log, `check-coverage.test.mjs` passes. That means the `Orphan` fixture fails and the real family list prints `check-coverage: ok (28 families)` (quickstart scenario 5). The state coverage review in T024 is done.

### Tests for User Story 3 ⚠️

- [ ] T019 [P] [US3] Create the fixture family folder `apps/storybook-vue/scripts/fixtures/coverage/families/Orphan/` with a placeholder `index.d.ts`, so that Git tracks the folder. There is deliberately no `Orphan.stories.ts` and no map entry
- [ ] T020 [US3] Create `apps/storybook-vue/scripts/self-tests/check-coverage.test.mjs` (contracts/cli.md "Self-tests"):
  - **Fixture run:** `--families scripts/fixtures/coverage/families`. Assert `status !== 0` and output containing `family "Orphan" has no story file`.
  - **Real-tree run:** no arguments. Assert `status === 0` and output containing `check-coverage: ok`.
  - **Empty folder:** create an empty folder with `fs.mkdtempSync` and run against it. Assert `status !== 0` and output containing `no families found` (G-3).

  Follow `data-model.md` › _Self-test case_`.check`, `.good input`, `.bad input` and `.expected` (depends on T005 and T019).

### Implementation for User Story 3

- [ ] T021 [P] [US3] Decide how `Primitive` is covered (research R5). Compare every state listed in `docs/components/Primitive.md` with the stories in `apps/storybook-vue/src/stories/ControlSemantics.stories.ts`.
  - If every state is covered, keep `"Primitive": ["ControlSemantics"]`.
  - Otherwise, create `apps/storybook-vue/src/stories/Primitive.stories.ts` with one story for each missing state, and drop the map entry.

  Record the decision in the PR description.

- [ ] T022 [US3] Create `apps/storybook-vue/story-families.json` from the map in contracts/preview.md "Family map", adjusted for the T021 decision. Follow `data-model.md` › _Family map_`.key` and _Family map_`.value` (depends on T021)
- [ ] T023 [US3] Create `apps/storybook-vue/scripts/check-coverage.mjs` following research R5 and contracts/cli.md "`scripts/check-coverage.mjs`":
  - The `--families` default is `dist/src/components` of the `atlas-vue` package resolved by package name, never `packages/libs/atlas-vue/src`.
  - Count only directories as families.
  - Defaults: `--stories src/stories`, `--map story-families.json`.
  - Validate the map against `data-model.md` › _Family map_`.key` and _Family map_`.value`.
  - A family with no map entry needs `<Family>.stories.ts`.
  - Print the exact messages, and exit 1 on any problem or unknown argument.
- [ ] T024 [US3] Review state coverage (R-158-6; quickstart "Review checklist").
  - **Family stories:** for each `docs/components/<Name>.md`, find its story files through `apps/storybook-vue/story-families.json`, or the same name if unmapped. Make sure each documented state has its own named export, following `data-model.md` › _Story file_`.Path` and _Story file_`.Stories`. Add any missing story to that `apps/storybook-vue/src/stories/<Name>.stories.ts`, with a `play` function for interaction states.
  - **Shared concerns:** confirm each one has its own file: `FeatureFlags`, `Policy`, `I18n`, `NativeForm`, `NestedLayers`, and `AtlasBuilder`/`FormBuilder` for builders.

  Depends on T021.

**Checkpoint**: The coverage check passes on the real tree and fails on `Orphan` and on an empty folder.

---

## Phase 6: User Story 4 - Direction and message toolbar, and shared viewports (Priority: P3)

**Goal**: The toolbar switches direction (`ltr`/`rtl`) and messages (`en`/`pseudo`). The pseudo locale accents every library message, and the three Atlas viewports are defined once (R-158-4, R-158-5). This is mostly in place already, so these tasks check against the contract and fix only what differs.

**Independent Test**: The hosted CI `storybook` project passes `I18n.stories.ts`. The quickstart "Manual checks" for Direction, Messages and the viewport menu behave as described.

### Implementation for User Story 4

- [ ] T025 [P] [US4] Check `apps/storybook-vue/.storybook/atlas-viewports.json` against `data-model.md` › _Viewport_`.key`, `.name`, `.styles.width` / `.styles.height` and `.type`. Then search `apps/storybook-vue/` to confirm that no other file defines the 360×800, 768×1024 or 1280×800 sizes. Fix only what differs
- [ ] T026 [P] [US4] Check `apps/storybook-vue/.storybook/storyLocale.ts`:
  - `pseudo(text)` matches the formula in contracts/preview.md "Toolbar globals".
  - `resolveStoryMessage` wraps every resolved library message and records it in `seen`, following `data-model.md` › _Story app context_`.Locale`.
  - An unknown locale value falls back to `en`, following `data-model.md` › _Story globals_`.locale`.

  Fix only what differs.

- [ ] T027 [US4] Check the toolbar in `apps/storybook-vue/.storybook/preview.ts`:
  - `globalTypes` items, labels and initial values match contracts/preview.md "Toolbar globals".
  - The decorator sets `document.documentElement.dir`, and unknown values fall back. See `data-model.md` › _Story globals_`.dir` and _Story globals_`.locale`.
  - `parameters.viewport.viewports` is `INITIAL_VIEWPORTS` plus `atlas-viewports.json`.

  Fix only what differs. This edits the same file as T010, so it runs after T010.

**Checkpoint**: The toolbar and viewports match contracts/preview.md.

---

## Phase 7: User Story 5 - Repeatable screenshots at three fixed widths (Priority: P3)

**Goal**: `npm run screenshots` captures named stories and interaction states at the Atlas viewports, at 2× scale, with story controls hidden. A bad config fails with a stable message before Chromium starts (R-158-9, R-158-10).

**Independent Test**: In the hosted CI log, `screenshots-config.test.mjs` passes: the output contains `invalid config` and not `browser launch failed` (quickstart scenario 6). The manual screenshot command in quickstart writes one labelled 2× PNG.

### Tests for User Story 5 ⚠️

- [ ] T028 [P] [US5] Create `apps/storybook-vue/scripts/fixtures/screenshots/bad-config.json`, a valid JSON array in which each row breaks exactly one rule:
  - no `label`, against `data-model.md` › _Screenshot row_`.label`;
  - `interaction: "press"`, against _Screenshot row_`.interaction`;
  - `viewports: ["atlasWatch"]`, against _Screenshot row_`.viewports`;
  - `padding: -1`, against _Screenshot row_`.padding`;
  - an unknown key, against the strict-row rule in _Screenshot row_.
- [ ] T029 [US5] Create `apps/storybook-vue/scripts/self-tests/screenshots-config.test.mjs` (contracts/cli.md "Self-tests").
  - **Bad input:** run `scripts/screenshots.mjs` with `--url http://127.0.0.1:9 --story x --output <tmpdir> --name t --config scripts/fixtures/screenshots/bad-config.json --browser /nonexistent/chromium`.
  - Assert `status !== 0`, output containing `screenshots: invalid config`, and output **not** containing `browser launch failed`.
  - Also import the schemas from `scripts/screenshot-config.mjs` and assert that `scripts/button-captures.json` and `.storybook/atlas-viewports.json` parse.
  - Follow `data-model.md` › _Self-test case_`.check` (`screenshots`), `.bad input` and `.expected`. For _Self-test case_`.good input`, see Open issue 1.

  Depends on T005, T028 and T030.

### Implementation for User Story 5

- [ ] T030 [US5] Create `apps/storybook-vue/scripts/screenshot-config.mjs` with zod 4 schemas (research R7):
  - **Viewports file:** follow `data-model.md` › _Viewport_`.key`, `.name`, `.styles.width` / `.styles.height` and `.type`.
  - **Config rows:** follow `data-model.md` › _Screenshot row_`.label`, `.story`, `.selector` / `.captureSelector` / `.click` / `.waitFor`, `.args`, `.interaction`, `.blur`, `.padding`, `.viewports` and `.before`. Rows are strict, and the array must not be empty.
  - **Exports:** `parseViewports(json, path)` and `parseConfig(json, path, viewportKeys)`. On failure, each throws an error whose message is `<issue path>: <message>` for the first zod issue.
- [ ] T031 [US5] Edit `apps/storybook-vue/scripts/screenshots.mjs` to follow contracts/cli.md "`scripts/screenshots.mjs`":
  - Parse the arguments, then load and validate `atlas-viewports.json`, then `--config`, and only then call `chromium.launch`.
  - On error, print the five error prefixes from the contract as one line on stderr, with no stack trace, and exit 1.
  - Wrap the launch so that its error prints `screenshots: browser launch failed: <message>`.
  - Keep device scale factor 2, hiding `.story-controls` and leaving it out of crop bounds, and `--separate`.
  - Read viewport sizes only from `atlas-viewports.json`.

  Depends on T030.

- [ ] T032 [P] [US5] Read `apps/storybook-vue/scripts/button-captures.json` and fix any row that the strict `data-model.md` › _Screenshot row_ schema would reject, for example an unknown key

**Checkpoint**: The screenshot script fails fast on a bad config, and the example config is valid.

---

## Phase 8: Polish & Cross-Cutting Concerns

- [ ] T033 Using the hosted CI `npm run typecheck` log, fix the type errors in `apps/storybook-vue/src/stories/` and `apps/storybook-vue/.storybook/` that the stricter `apps/storybook-vue/tsconfig.json` from T004 exposes. Do not loosen the config (AC-158-3)
- [ ] T034 Push the task branch and validate every scenario in `.specify/features/158-atlas-vue-storybook/quickstart.md` (1–7) against the hosted `ci.yml` run. Record each scenario as pass, fail or blocked in the PR description. If hosted Actions is unavailable, queue or escalate; there is no local, Capy or GKE fallback. Do not merge
- [ ] T035 Update `.specify/features/158-atlas-vue-storybook/tasks.md` with the final T017 status. If it is still BLOCKED, mark AC-158-4 and R-158-8 as unmet in the PR description, pending the upstream `atlas-vue` `exports["./css-target"]`

---

## Open issues

1. **Screenshots good-input direction.** `data-model.md` › _Self-test case_`.good input` says the good input "expects exit 0". `screenshots.mjs` can only exit 0 with a running Storybook and Chromium. The contract has no dry-run flag. T029 adds a schema-level positive assertion, but that is **not** an exit-0 run. Choose one:
   - add a `--validate-only` flag to contracts/cli.md;
   - accept the schema assertion and amend data-model.md.
2. **nx build outputs.** `nx.json` `targetDefaults.build.outputs` is `{projectRoot}/dist`, but `storybook build` writes `storybook-static/`. A cached nx build would not restore it. This is outside the plan; decide whether to add a project-level `outputs` override.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies. T003 depends on T002.
- **Foundational (Phase 2)**: T005 blocks every self-test task (T009, T015, T020, T029).
- **US1–US5 (Phases 3–7)**: Each can start after Phase 2.
- **Polish (Phase 8)**: Runs after the stories it validates.

### User Story Dependencies

- **US1 (P1)**: Independent.
- **US2 (P1)**: Independent. T017 is gated by T001 (upstream export), and T015's real-tree assertion is red until T017 lands.
- **US3 (P2)**: Independent. T024 may add stories, and those become US1 browser tests automatically.
- **US4 (P3)**: Independent. T027 follows T010 because both edit `preview.ts`.
- **US5 (P3)**: Independent. T030 reads the viewport shape that T025 checks, but needs no change from it.

### Within Each Story

Fixture, then self-test (red), then check implementation, then fix the real tree. A self-test may land red only where noted (T015 before T017).

---

## Parallel Examples

```text
# Setup
T002 package.json  ‖  T004 tsconfig.json

# US1
T006 Violation.stories.ts  ‖  T007 .storybook-a11y/*  ‖  T011 storyPolicy/storyFlags  ‖  T012 vitest.setup.ts

# US2
T014 LibrarySource.stories.ts fixture  ‖  T016 check-imports.mjs

# US3
T019 Orphan fixture  ‖  T021 Primitive decision  ‖  T023 check-coverage.mjs

# US4
T025 atlas-viewports.json  ‖  T026 storyLocale.ts

# US5
T028 bad-config.json  ‖  T030 screenshot-config.mjs  ‖  T032 button-captures.json

# Across stories, after Phase 2: one worker per story (US1..US5); only T010/T027 share a file
```

---

## Implementation Strategy

### MVP First (User Story 1)

1. Phase 1 (T001–T004), then Phase 2 (T005).
2. Phase 3 (US1). **Stop and validate** on hosted CI: every story passes, and the a11y self-test proves that a violation fails the run.

### Incremental Delivery

1. Setup and Foundational: both Vitest projects are wired.
2. US1: accessible browser tests (MVP).
3. US2: public imports only. This is complete only once the upstream export unblocks T017.
4. US3: family coverage and the state review.
5. US4: toolbar and viewports conform to the contract.
6. US5: fail-fast screenshot config.
7. Polish: typecheck sweep and quickstart validation on hosted CI.

## Notes

- `spec.md` is the approved spec. Do not edit it. Raise any spec discrepancy, such as the R1 workspace path, in the PR description.
- Each worker gets a pinned commit SHA and `agents/worker.md`, as `AGENTS.md` requires.
