---
description: "Task list for atlas-vue file upload (SPEC-145)"
---

# Tasks: atlas-vue file upload

**Input**: Design documents from `.specify/features/145-atlas-vue-file-upload/`

**Prerequisites**: plan.md, spec.md (symlink to `specs/145-atlas-vue-file-upload.md`, approved, read-only), research.md, data-model.md, contracts/file-upload.md, quickstart.md

**Tests**: Included. The spec's acceptance criteria AC-145-1 to AC-145-5 call for component tests and accessibility checks.

**Organization**: This is a **gap-closing** change. The FileUpload family already exists and meets most of the spec (plan.md → Summary). Many implementation tasks therefore say "verify against the contract and fix any deviation", not "create". The spec has no prioritised user stories, so the stories below come from its Goals and Requirements. Their priorities are this document's choice.

**Execution rule (G-1, root `AGENTS.md`)**: Do not run builds, tests, lint or type checks on agent compute, Capy compute, the retired `atlas-sandbox` VM or the shared GKE cluster. Every check runs on GitHub-hosted Actions (`.github/workflows/ci.yml`) against the PR head. If hosted Actions is unavailable, queue or escalate.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: The user story the task belongs to (US1–US4)
- Paths are relative to the repository root. `PKG` = `packages/libs/atlas-vue`.

## Path Conventions

- Library source: `packages/libs/atlas-vue/src/`
- Tests: `packages/libs/atlas-vue/src/tests/components/FileUpload/`. This follows plan.md → Structure Decision and research R-7, not the spec Design's `tests/` folder.
- Field constraints are cited as `data-model.md` → `Entity.field`. They are not restated here.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Test dependencies and the hosted CI steps that every story's checks need.

- [ ] T001 Add `jsdom` `27.4.0` and `axe-core` `4.14.1` as **exact** (no `^`/`~`) `devDependencies` in `packages/libs/atlas-vue/package.json`. Update the matching workspace entry in `package-lock.json` to the versions the lockfile already resolves (research R-3, R-4; G-7). Do not run `npm install` on agent compute; the hosted `npm ci` step validates the lockfile.
- [ ] T002 [P] Make sure `.github/workflows/ci.yml` runs every command in quickstart.md → Check sequence on `ubuntu-latest`. These include the two bundle-size tests (`src/tests/builder/bundleSize.test.ts`, `src/tests/flags/bundleSize.test.ts`), `lint:package -w atlas-vue` and `npm test -w @atlas/storybook-vue`, with Playwright Chromium and its system libraries installed. Add only the missing steps (research R-10). Do not change any size cap.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Shared jsdom test helpers used by every story's tests.

**⚠️ CRITICAL**: No story test can be written until this phase is complete.

- [ ] T003 Create the test-only helper `packages/libs/atlas-vue/src/tests/components/FileUpload/helpers.ts`. It is not a `*.test.ts` file, so Vitest does not collect it. It contains:
  - a minimal `DataTransfer` stub (`items.add`, `files`), installed and removed per test (research R-3);
  - `makeFile(name, type, size)` that builds a `File` of the given byte size;
  - a `mountFileUpload(props, slots)` helper using Vue's `createApp` + `mount` on a jsdom container;
  - a `selectFiles(input, files)` helper that dispatches `change` on the hidden `.atlas-file-upload-input`;
  - a `dropFiles(el, files)` helper that dispatches `dragenter` → `dragover` → `drop`.

  Import only through `@atlas-vue/...` aliases (`domain-imports`) and use no `any`. Each test file using it starts with `// @vitest-environment jsdom`.

**Checkpoint**: Foundation ready. The story phases can now start.

---

## Phase 3: User Story 1 – Pick files by button and enforce limits (Priority: P1) 🎯 MVP

**Goal**: An app binds `v-model` (`File[]`) on `AtlasFileUploadRoot` and picks files with `AtlasFileUploadTrigger`. Files that break `accept`, `maxSize` or `maxFiles` stay out of the model and come back in a single `reject`. Single mode replaces the file; multiple mode appends. The hidden native input stays in sync (R-145-1 to R-145-4, R-145-8; AC-145-1, AC-145-2).

**Independent Test**: Run `accept.test.ts` and `limits.test.ts` (jsdom), plus the Storybook Basic story play function (Chromium), on hosted CI. They cover quickstart.md scenarios 1–4.

### Tests for User Story 1

- [ ] T004 [P] [US1] Write `packages/libs/atlas-vue/src/tests/components/FileUpload/accept.test.ts` for quickstart.md scenario 2. It checks `.PDF`, `IMAGE/PNG` and `image/*` against mixed-case names and types, whitespace and blank rules in the list, and that an empty or absent `accept` admits every file. Use the rule semantics in contracts/file-upload.md → `accept` matching and `data-model.md` → `FileUploadRootProps.accept`.
- [ ] T005 [P] [US1] Write `packages/libs/atlas-vue/src/tests/components/FileUpload/limits.test.ts` for quickstart.md scenarios 1 and 3. It covers:
  - the exact model `[a.PNG, d.pdf]` and one `reject` with `[{b.txt,"type"},{c.pdf,"size"},{e.pdf,"count"}]`;
  - single mode replaces and multiple mode appends;
  - single mode keeps its current file when every incoming file is rejected;
  - no `reject` is emitted when nothing is rejected;
  - the first failing check wins (`data-model.md` → `FileRejection.reason`);
  - the limit without `multiple` is 1 (`data-model.md` → `FileUploadRootProps.maxFiles`);
  - the hidden input carries the attributes listed in contracts/file-upload.md → `AtlasFileUploadRoot` → Renders;
  - a Trigger click causes a `click` on the hidden input.

  Where the jsdom `files` setter accepts the stub, also assert that `input.files` matches `data-model.md` → `Model.value`. Otherwise assert the model only (research R-3 fallback).

- [ ] T006 [P] [US1] In `apps/storybook-vue/src/stories/FileUpload.stories.ts`, add a play function to the Basic story for quickstart.md scenario 4. It selects two files, then removes one through an Item-slot remove control (add that control to the story if it is missing). After each step it asserts that the native `input.files` names equal the model, in order (`data-model.md` → `Model.value` invariant).

### Implementation for User Story 1

- [ ] T007 [US1] Check `packages/libs/atlas-vue/src/components/FileUpload/FileUploadRoot.vue` against contracts/file-upload.md → `AtlasFileUploadRoot` and fix any deviation. It must cover:
  - props `data-model.md` → `FileUploadRootProps.as`, `.accept`, `.multiple`, `.maxSize`, `.maxFiles`, `.name`, `.id`, `.aria-describedby`, `.disabled`, `.invalid`, `.required`, with no `asChild` (R-145-8);
  - the model `data-model.md` → `Model.value`;
  - the rejection entries `data-model.md` → `FileRejection.file` and `FileRejection.reason`;
  - the `addFiles` algorithm in data-model.md → State transitions → `addFiles(incoming)`, with exactly one `emit("reject", …)` per selection;
  - `sync()` of the hidden input after every model change.

  Blocking is **not** in scope here (US3).

- [ ] T008 [P] [US1] Check `packages/libs/atlas-vue/src/components/FileUpload/FileUploadTrigger.vue` against contracts/file-upload.md → `AtlasFileUploadTrigger` and fix any deviation. It must have default `button` with `type="button"`, open through the context's `open()`, be native `disabled` when hard-disabled and `aria-disabled` when busy, inherit `aria-describedby`, and set `data-disabled` and `data-busy`.
- [ ] T009 [P] [US1] In `packages/libs/atlas-vue/src/components/FileUpload/index.ts`, add `export type { FileUploadRootProps, FileUploadItemProps, FileRejection } from "@atlas-vue/types";` with JSDoc (research R-9). Keep the existing part and `injectFileUploadRootContext` exports, and keep the family re-export through `packages/libs/atlas-vue/src/components/index.ts`.

**Checkpoint**: Picking by button, limits, `reject` and model/input sync are covered and pass on hosted CI.

---

## Phase 4: User Story 2 – Pick by keyboard on the drop zone, or by dropping (Priority: P2)

**Goal**: `AtlasFileUploadDropzone` opens the picker on click, Enter or Space, accepts dropped files and shows `data-dragging` during a drag (R-145-5; AC-145-3).

**Independent Test**: Run `dropzone.test.ts` (jsdom) on hosted CI. It covers quickstart.md scenario 5.

### Tests for User Story 2

- [ ] T010 [P] [US2] Write `packages/libs/atlas-vue/src/tests/components/FileUpload/dropzone.test.ts` for quickstart.md scenario 5. It covers:
  - `role="button"` and `tabindex="0"`;
  - Enter and Space each cause exactly one `click` on the hidden input and call `preventDefault`;
  - a click opens the picker;
  - `dragenter` sets `data-dragging`, and `drop` clears it and adds the files through the same limits as US1;
  - `dragleave` to a child keeps `data-dragging`, and `dragleave` to an element outside the zone clears it (`data-model.md` → `Dropzone local state.dragging`).

### Implementation for User Story 2

- [ ] T011 [US2] Check `packages/libs/atlas-vue/src/components/FileUpload/FileUploadDropzone.vue` against contracts/file-upload.md → `AtlasFileUploadDropzone` and data-model.md → State transitions → Dropzone, and fix any deviation. It covers the local `dragging` state (`data-model.md` → `Dropzone local state.dragging`), click, Enter and Space → `open()`, `drop` → `addFiles(dataTransfer.files)`, `dragover` `preventDefault` so drops are allowed, and the `aria-describedby`, `aria-disabled`, `data-invalid`, `data-disabled` and `data-busy` attributes. The not-blocked guard on `dragging` belongs to US3 (T015).

**Checkpoint**: Keyboard and drop picking are covered and pass on hosted CI.

---

## Phase 5: User Story 3 – Disabled and busy state block picking, dropping and removing (Priority: P3)

**Goal**: Close the one unmet requirement, R-145-7. When the Root is hard-disabled **or** inside a busy `AtlasBusyScope` or `AtlasForm`, no path changes the model or emits `reject`. Blocked paths include the input change, a drop, an Item-slot `remove` and programmatic context calls (research R-1; G-3; AC-145-4).

**Independent Test**: Run `blocking.test.ts` (jsdom) on hosted CI. It covers quickstart.md scenarios 6 and 7.

### Tests for User Story 3

- [ ] T012 [P] [US3] Write `packages/libs/atlas-vue/src/tests/components/FileUpload/blocking.test.ts` for quickstart.md scenarios 6 and 7:
  - (a) Unblocked, `remove(file)` from an Item slot removes that exact `File` by identity.
  - (b) Repeat with the `disabled` prop, with a disabled `AtlasFieldRoot`, and inside a busy `AtlasBusyScope`. In each case, Trigger click, Dropzone click/Enter/Space, input `change`, drop, Item-slot `remove`, and direct `open()`, `addFiles()` and `remove()` calls through `injectFileUploadRootContext` must leave the model unchanged, emit no `reject`, send no `click` to the hidden input, and set no `data-dragging`.

### Implementation for User Story 3

- [ ] T013 [US3] In `packages/libs/atlas-vue/src/types/file-upload.ts`, add `blocked` with JSDoc to `FileUploadRootContext`, per `data-model.md` → `FileUploadRootContext.blocked`. Keep `data-model.md` → `FileUploadRootContext.files`, `.disabled`, `.invalid`, `.describedBy`, `.open()`, `.addFiles(files)` and `.remove(file)` unchanged in shape. `packages/libs/atlas-vue/src/components/FileUpload/context.ts` keeps its API (plan.md); confirm it compiles against the new field, by reading only.
- [ ] T014 [US3] In `packages/libs/atlas-vue/src/components/FileUpload/FileUploadRoot.vue` (after T007), compute `blocked` from `disabled` and `injectBusyScopeOptional()` (`@atlas-vue/composables`) and provide it on the context. Make `open()`, `addFiles()` and `remove()` return early when `blocked`, per `data-model.md` → `FileUploadRootContext.blocked`, `.open()`, `.addFiles(files)` and `.remove(file)`. Keep `data-model.md` → `FileUploadRootContext.disabled` as hard-disabled only, still driving `data-disabled`. Do **not** change `useDisabledControl` or any shared composable (research R-1, R-2; bundle caps).
- [ ] T015 [US3] In `packages/libs/atlas-vue/src/components/FileUpload/FileUploadDropzone.vue` (after T011), set `dragging` on `dragenter` only when the context is not `blocked` (`data-model.md` → `Dropzone local state.dragging`, `FileUploadRootContext.blocked`). Leave opening and dropping to the Root guards from T014; add no separate guard.
- [ ] T016 [US3] In `packages/libs/atlas-vue/src/components/FileUpload/FileUploadItem.vue`, make sure the slot's `remove` delegates to the context's `remove(file)` (`data-model.md` → `FileUploadRootContext.remove(file)`) and does not change the model any other way, so the Root guard applies.

**Checkpoint**: R-145-7 is met. Disabled and busy block every path, and the tests pass on hosted CI.

---

## Phase 6: User Story 4 – A restylable, localised file list (Priority: P4)

**Goal**: `AtlasFileUploadList` and `AtlasFileUploadItem` show each file's name and a localised size, expose slots the app can restyle, and the family's styles live in its own `file-upload.css` (R-145-6; research R-5, R-8).

**Independent Test**: Run `item.test.ts`, `useLocale.keys.test.ts` and the `src/tests/styles/` tests on hosted CI. They cover quickstart.md scenario 10, and the styles still ship in `style.css` and `tailwind.css`.

### Tests for User Story 4

- [ ] T017 [P] [US4] Write `packages/libs/atlas-vue/src/tests/components/FileUpload/item.test.ts` for quickstart.md scenario 10. It covers:
  - a 2048-byte Item shows `2.0 KB`, and shows `2.0 Ko` under `provideAtlasLocale({ messages: { "fileUpload.sizeKilobytes": "{size} Ko" } })`;
  - `B`, `KB` and `MB` thresholds as in contracts/file-upload.md → Locale keys;
  - a `resolveMessage` override receives the `bytes` parameter;
  - the default content spans `.atlas-file-upload-item-name` and `.atlas-file-upload-item-size`;
  - the List renders one Item per model file by default and passes `{ files }` to its slot;
  - the Item slot receives `{ file, remove }`;
  - mounting an Item without `file` produces a Vue required-prop warning (`data-model.md` → `FileUploadItemProps.file`).
- [ ] T018 [P] [US4] In `packages/libs/atlas-vue/src/tests/locale/useLocale.keys.test.ts`, add `fileUpload: "components/FileUpload/"` to `folderOf` (research R-5).

### Implementation for User Story 4

- [ ] T019 [US4] In `packages/libs/atlas-vue/src/locale/types.ts`, add `fileUpload.sizeBytes`, `fileUpload.sizeKilobytes` and `fileUpload.sizeMegabytes` to `atlasMessageKeys`, with the defaults in contracts/file-upload.md → Locale keys.
- [ ] T020 [US4] In `packages/libs/atlas-vue/src/components/FileUpload/FileUploadItem.vue` (after T016 and T019), replace the hard-coded size units with literal `useLocale().t("fileUpload.size…", "<default>", { size, bytes })` calls. Use one literal default per key, `toFixed(1)` for KB and MB, and no `Intl.NumberFormat` (research R-5). Keep the props per `data-model.md` → `FileUploadItemProps.as` and `FileUploadItemProps.file`. The file name stays untranslated.
- [ ] T021 [US4] Create `packages/libs/atlas-vue/src/components/FileUpload/file-upload.css`. Move every `.atlas-file-upload*` rule (about lines 1458–1566) out of `packages/libs/atlas-vue/src/styles/atlas-vue.css` and wrap it in `@layer components { … }`. Keep the selectors in contracts/file-upload.md → CSS hooks unchanged.
- [ ] T022 [US4] In `packages/libs/atlas-vue/src/styles/atlas-vue.css` (after T021), remove the moved block. Add an `@import` of `../components/FileUpload/file-upload.css` at the position that keeps the existing cascade and layer order, so `atlas-vue/style.css` and `tailwind.css` still ship the styles. Do not add a CSS import to `index.ts` (research R-8).
- [ ] T023 [P] [US4] In `packages/libs/atlas-vue/src/tests/styles/themeOrder.test.ts`, `logicalProperties.test.ts` and `branding.test.ts`, extend any test that reads only `src/styles/atlas-vue.css` so that it also scans `src/components/FileUpload/file-upload.css`. If `logicalProperties` then applies, convert `width` and `height` to `inline-size` and `block-size` in `file-upload.css`. `text-align: center` stays (research R-8 risk).

**Checkpoint**: The list is localised and restylable, the styles live in the family folder, and the tests pass on hosted CI.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Accessibility across all states, docs, and hosted validation.

- [ ] T024 [P] Write `packages/libs/atlas-vue/src/tests/components/FileUpload/a11y.test.ts` for quickstart.md scenarios 8 and 9 (AC-145-5). Run `axe-core` with the default rules over a Field-labelled Root with a Dropzone, a sibling Trigger and a List in four states: empty, with files, invalid and disabled. Assert 0 violations in each. Also assert that the same fixture with the Trigger **nested** inside the Dropzone reports `nested-interactive`. This depends on US1–US4.
- [ ] T025 [P] Update `docs/components/FileUpload.md`. Cover:
  - the full API from contracts/file-upload.md and the type exports;
  - busy and disabled blocking (R-145-7);
  - the three locale keys and how to override them;
  - the new CSS source path `src/components/FileUpload/file-upload.css` in the "Sources" line;
  - the sibling-not-nested Trigger/Dropzone guidance;
  - the D-145-2 note that the server must re-check files.
- [ ] T026 Review every file changed in T003–T025, by reading only, for: JSDoc on every public export, no `any`, only `@atlas-vue/...` cross-package imports (`domain-imports`), and tests only under `src/tests`. Fix anything found.
- [ ] T027 On the PR head, run quickstart.md → Check sequence and the validation scenarios on GitHub-hosted Actions only. Record each result and the head SHA in the PR body. Record the outcome of the two "confirm on first hosted run" items (jsdom `files` setter, research R-3; logical-properties scope, research R-8). Report any bundle-size overage in exact bytes without raising a cap. Wait for the CodeRabbit review of the head and fix or answer every finding. List the plan.md → Complexity Tracking deviations in the PR body for owner sign-off. Do **not** merge without explicit owner authorisation and all gates passing.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies. T001 and T002 can run together.
- **Foundational (Phase 2)**: T003 depends on T001 (jsdom types). It blocks every story's tests.
- **User stories (Phases 3–6)**: Each depends on Phase 2 only. Each is testable on its own.
- **Polish (Phase 7)**: T024 needs US1–US4. T025 and T026 need the stories they describe. T027 is last.

### User Story Dependencies

- **US1 (P1)**: Depends only on Foundational.
- **US2 (P2)**: Depends only on Foundational. It exercises the existing Root `addFiles`, which US1 verifies but does not change in a way US2 needs.
- **US3 (P3)**: Depends only on Foundational for its behaviour. Because files are shared, T014 must follow T007 (`FileUploadRoot.vue`) and T015 must follow T011 (`FileUploadDropzone.vue`).
- **US4 (P4)**: Depends only on Foundational for its behaviour. Because the file is shared, T020 must follow T016 (`FileUploadItem.vue`).

### Within Each User Story

- Write the tests first. Against the existing code, US1, US2 and US4 tests may already pass in part. The US3 blocking tests and the US4 locale and CSS checks are expected to fail until they are implemented.
- Types → Root → parts.
- Every check runs on hosted CI (G-1). Never run checks locally.

### Parallel Opportunities

- Phase 1: T001 ∥ T002.
- All story test files are separate files, so T004, T005, T006, T010, T012, T017 and T018 can run together once T003 is done.
- US1: T008 ∥ T009, and both ∥ T007.
- US4: T018 ∥ T019 ∥ T021 ∥ T023 (T022 after T021; T020 after T019).
- Polish: T024 ∥ T025.
- Phases 3 and 4 can run together. Phases 5 and 6 can run together with Phases 3 and 4, except for the same-file orderings above.

---

## Parallel Example: User Story 1

```bash
# Tests for US1 together (after T003):
Task: "Write accept.test.ts in packages/libs/atlas-vue/src/tests/components/FileUpload/accept.test.ts"
Task: "Write limits.test.ts in packages/libs/atlas-vue/src/tests/components/FileUpload/limits.test.ts"
Task: "Add Basic-story play function in apps/storybook-vue/src/stories/FileUpload.stories.ts"

# Implementation for US1 together:
Task: "Verify FileUploadRoot.vue against the contract"
Task: "Verify FileUploadTrigger.vue against the contract"
Task: "Add type exports to src/components/FileUpload/index.ts"
```

## Parallel Example: User Story 3

```bash
Task: "Write blocking.test.ts"            # T012
Task: "Add blocked to types/file-upload.ts" # T013, then T014 → T015 / T016
```

## Parallel Example: User Story 4

```bash
Task: "Write item.test.ts"                                   # T017
Task: "Add folderOf.fileUpload in useLocale.keys.test.ts"    # T018
Task: "Add fileUpload.size* keys in locale/types.ts"         # T019
Task: "Create components/FileUpload/file-upload.css"         # T021
```

---

## Implementation Strategy

### MVP First (User Story 1 only)

1. Phase 1 (Setup) → Phase 2 (helpers).
2. Phase 3 (US1): this gives test coverage for AC-145-1 and AC-145-2 and the type exports.
3. **Stop and validate** on hosted CI.

### Incremental Delivery

1. US1 → hosted CI green.
2. US2 (drop zone) → hosted CI green.
3. US3 (R-145-7, the only unmet requirement) → hosted CI green.
4. US4 (locale and CSS move) → hosted CI green.
5. Polish (a11y, docs, full quickstart on hosted CI, CodeRabbit). The PR then waits for explicit owner merge authorisation.

All four stories are expected in one PR (plan.md). The increments are checkpoints within that PR, not separate releases.

### Parallel Team Strategy

When workers are spawned, root `AGENTS.md` applies. Pin the task branch to a commit, and pass that SHA and `agents/worker.md` in each kickoff brief. A suggested split after Phase 2: worker A takes US1 + US2, and worker B takes US4 (except T020) plus T012 and T013. Then run T014 after T007, T015 after T011, T016, and finally T020 after T016 and T019, to avoid same-file conflicts.

---

## Notes

- [P] tasks touch different files and have no unmet dependencies.
- The spec is read-only. Deviations from its text are listed in plan.md → Complexity Tracking for owner sign-off. Do not edit `specs/145-atlas-vue-file-upload.md`.
- No GCP or infrastructure change is involved, so `infra/atlas-terraform/AGENTS.md` is not triggered (plan.md → G-4).
