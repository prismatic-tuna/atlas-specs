---
description: "Task list for atlas-vue Form and Field (SPEC-142)"
---

# Tasks: atlas-vue Form and Field

**Input**: Design documents from `.specify/features/142-atlas-vue-form-field/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md) (SPEC-142, read-only symlink), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/form.md](./contracts/form.md), [contracts/field.md](./contracts/field.md), [quickstart.md](./quickstart.md)

**Tests**: Included. SPEC-142's acceptance criteria AC-142-1 to AC-142-5 require component tests, and AC-142-5 requires accessibility checks. Within each story, write the tests first and confirm in CI that they fail before implementation.

**Organization**: SPEC-142 has no user stories. It has goals, requirements R-142-1 to R-142-8 and acceptance criteria. The four stories below are derived from them, and their priorities are assigned here. US1 is first because it is the only story that does not depend on the Busy family's disabled scope.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: The user story the task belongs to (US1 to US4)

## Path conventions

Paths are relative to the repository root.

- `PKG` = `packages/libs/atlas-vue`
- `FORM` = `packages/libs/atlas-vue/src/components/Form`
- `FIELD` = `packages/libs/atlas-vue/src/components/Field`
- `TFORM` = `packages/libs/atlas-vue/src/tests/components/Form`
- `TFIELD` = `packages/libs/atlas-vue/src/tests/components/Field`

`TFORM` and `TFIELD` follow plan open item 2 and must be confirmed in T001.

## Execution rules (apply to every task)

- **Hosted CI only** (constitution G-1, root repository policy). Lint, typecheck, build, tests and size checks run on GitHub-hosted Actions (`.github/workflows/ci.yml`). Do not run them locally, on local compute, on the retired `atlas-sandbox` VM or on the shared GKE cluster. If hosted Actions is unavailable, queue or escalate. "Confirm in CI" means: read the hosted run's result for the current PR head.
- Do not edit `spec.md`; it is the approved spec.
- Use `@atlas-vue/...` aliases, never `../`. Add JSDoc to every public export, and do not use `any`.
- DOM tests start with `// @vitest-environment jsdom` and use the jsdom helper `PKG/src/tests/components/Busy/dom.ts` from the Busy work. Leave `PKG/vitest.config.ts` at `environment: "node"`.
- Never raise a bundle-size cap. Do not merge without explicit owner authorisation and all review gates (CodeRabbit on the current head).

## Facts found while generating tasks (not in plan.md)

These were found by reading the repository. Nothing was run. They change how the plan must be carried out, and T001 and T002 handle them.

- **F1. The Busy work is planned separately, as `.specify/features/140-atlas-vue-busy-state/tasks.md`, and none of it is done.** That work:
  - adds `axe-core` and `jsdom` (its T002), so this feature does **not** add `axe-core` again (G-6);
  - names the Busy-scope creator `provideBusyScope` and the reader `useBusyScope()` (its T007);
  - makes `Form.vue` call `provideDisabledScope` and **deletes** `PKG/src/composables/useForm.ts`, `provideForm`, `injectFormOptional` and the old `FormContext` (its T036). This feature therefore _creates_ `FORM/useForm.ts` rather than moving it;
  - already owns `TFORM/Form.busy.dom.test.ts` (its T048), so this feature uses different test file names.
- **F2. `useFieldControl` return shape conflict.** In the Busy work, T011–T014 remove `primitiveElement` and `controlAttrs` from `useFieldControl`, and each control calls `useDisabledControl` itself. [contracts/field.md](./contracts/field.md) still returns `primitiveElement` and `controlAttrs`. Both shapes satisfy R-142-7; the owner picks one in T001.
- **F3. Lint blocks controls from importing the Field family.** `eslint.config.js` `atlasComponentImports` allows component families to import only `components/(?:Icons|Link)$`; the Busy work widens it to `Busy` as well. Input, Select, Switch, Checkbox and FileUpload therefore cannot import `@atlas-vue/components/Field`. The fallback in research R-4, a re-export from `@atlas-vue/composables`, would create an import cycle, because the Field family itself imports `@atlas-vue/composables`.
- **F4. `useHasText` is shared.** `PKG/src/composables/useHasText.ts` checks the DOM after mount and is also used by the Checkbox and RadioGroup messages. The render-time check in research R-5 is a new Field-internal helper; `useHasText` is not changed.
- **F5. No family has its own stylesheet yet.** The `.atlas-form` and `.atlas-field*` rules live in `PKG/src/styles/atlas-vue.css` (around lines 113 and 1577–1680). That file also holds the FormBuilder classes `.atlas-form-section`, `-array`, `-row`, `-steps` and `-error`, which stay where they are.

---

## Phase 1: Setup (gates and shared test tooling)

**Purpose**: Resolve the open decisions, confirm the preconditions, and prepare the lint and test tooling.

- [ ] T001 **Blocking gate.** Get explicit owner answers and record them under "Open items" in `.specify/features/142-atlas-vue-form-field/plan.md`:
  - (a) Plan open item 1: implementation starts only after the Busy work has landed (see T002).
  - (b) Plan open item 2: tests go under `TFORM`/`TFIELD`, not under family `tests/` folders.
  - (c) F3: either **A** (recommended) add `Field` to the layer-0 allow-list in T003, or **B** another route chosen by the owner. Do not use the composables re-export, because of the import cycle.
  - (d) F2: either **A** (recommended) the Busy work's split, where `useFieldControl` returns the `data-model.md` FieldControlBinding values and controls call `useDisabledControl`, or **B** the `contracts/field.md` shape with `primitiveElement` and `controlAttrs`.
  - (e) Keep or drop the deprecated `AtlasFormField` alias (research R-11).
  - (f) F5: move the Form and Field rules into `form.css`/`field.css` and `@import` them from `PKG/src/styles/atlas-vue.css`.

  Stop if (a) or (b) is refused. Later tasks follow the recommended options; adjust them if the owner chooses otherwise.

- [ ] T002 **Read-only precondition check** on the task branch. Do not build these here; if any is missing, stop and report it to the Busy family's owner (G-3, G-8, research R-2). Check that:
  - `PKG/src/components/Busy/index.ts` exports `AtlasBusyScope`, `useBusyScope`, `provideBusyScope`, `provideDisabledScope` and `useDisabledControl` (returning `hard`);
  - `eslint.config.js` allows `components/(?:Icons|Link|Busy)$`;
  - `PKG/package.json` pins `axe-core` and `jsdom` exactly, and the lockfile is committed;
  - `PKG/src/tests/components/Busy/dom.ts` exists;
  - `PKG/src/composables/useForm.ts` is gone and `Form.vue` calls `provideDisabledScope`.

  Record in plan.md that the spec's assumed creator `useBusyScope` is exported as `provideBusyScope`.

- [ ] T003 [P] Per T001(c) option A, change the `atlasComponentImports` pattern in `eslint.config.js` from `components/(?:Icons|Link|Busy)$` to `components/(?:Icons|Link|Busy|Field)$` and name Field in its message. In `eslint-rules/domain-imports.test.js`, add two cases:
  - valid: a file under `components/Input/` imports `@atlas-vue/components/Field`;
  - invalid: the same file imports `@atlas-vue/components/Field/useFieldControl`, a deep path.

  Confirm in CI (`npm run test:lint-rules`).

- [ ] T004 [P] Create `TFIELD/axe.ts`, which exports `expectNoAxeViolations(container: Element)`. It runs `axe.run(container)` with the `color-contrast` rule disabled (research R-9) and fails with the violation ids and targets. Import `axe-core` from the existing devDependency; do not add a dependency.

---

## Phase 2: Foundational (shared types)

**Purpose**: Types that every story compiles against.

**⚠️ CRITICAL**: No story starts until T001, T002 and this phase are complete.

- [ ] T005 [P] In `PKG/src/types/form.ts`, add a new `FormContext` interface with members `data-model.md` `FormState.busy`, `FormState.blocked`, `FormState.track` and `FormState.disabled`. The Busy work removed the old one. Also align `FormProps` with the prop table in [contracts/form.md](./contracts/form.md#props), including `onSubmit: (event: SubmitEvent, formData: FormData) => unknown` as a prop (D-142-1). Add JSDoc.
- [ ] T006 [P] In `PKG/src/types/field.ts`, define the following with JSDoc:
  - `FieldRootProps`: `data-model.md` `FieldRootState.controlId`, `FieldRootState.disabled`, `FieldRootState.invalid` and `FieldRootState.required`, plus `as`/`asChild`;
  - `FieldLabelProps`;
  - `FieldControlProps`: the inputs listed under `data-model.md` FieldControlBinding;
  - `FieldPartRegistry`: `data-model.md` `FieldRootState.registry`;
  - `FieldContext`: `data-model.md` `FieldRootState.id`, `FieldRootState.labelId`, `FieldRootState.describedBy`, `FieldRootState.disabled`, `FieldRootState.invalid` and `FieldRootState.required`, plus `setControlId` and `register`;
  - `FieldProps`, renamed from `FormFieldProps`. Keep `FormFieldProps` as a `@deprecated` alias only if T001(e) keeps the component alias.
- [ ] T007 Update `PKG/src/types/index.ts` to export the types from T005 and T006, and remove `FormFieldProps` unless it is kept. Depends on T005 and T006.

**Checkpoint**: Types compile. Stories can start.

---

## Phase 3: User Story 1 - A field links its control to its label, description and message (Priority: P1) 🎯 MVP

**Goal**: `AtlasFieldRoot` and its parts give a control its id, label link and `aria-describedby` with no manual ids. A part links only while it renders text (R-142-5, R-142-6, and the id and ARIA half of R-142-7; D-142-2).

**Independent Test**: Use `AtlasFieldRoot`, `AtlasFieldLabel`, `AtlasFieldDescription` and `AtlasFieldMessage` around `AtlasInput`, with no form. Quickstart scenarios 5, 6, 7 and 9 pass (AC-142-3).

### Tests for User Story 1

- [ ] T008 [P] [US1] Create `TFIELD/hasText.test.ts` (node environment, vnodes built with `h()`). Cover the following, per research R-5:
  - `Comment` nodes are ignored;
  - whitespace-only text is empty;
  - nested `Fragment` and array children are walked;
  - element and component vnodes count as content.
- [ ] T009 [P] [US1] Create `TFIELD/Field.link.dom.test.ts` (jsdom). Cover quickstart scenarios 5, 6, 7 and 9, plus the following:
  - a message that goes empty → "Required" → empty links and unlinks with no app code;
  - an empty label renders no `id`, and the control gets `labelId` `undefined`;
  - a control's own `aria-describedby` comes first;
  - each part used outside `AtlasFieldRoot` throws.

  Confirm in CI that it fails before T010–T022.

### Implementation for User Story 1

- [ ] T010 [P] [US1] Create `FIELD/hasText.ts` with an internal `hasText(vnodes: VNode[] | undefined): boolean` that implements the `hasText` rule under "Part registration transitions" in `data-model.md`. Do not export it from `FIELD/index.ts`, and do not change `PKG/src/composables/useHasText.ts` (F4).
- [ ] T011 [US1] Reshape `FIELD/context.ts`:
  - create the `FieldContext` with `createContext` from `@atlas-vue/composables`;
  - add a root-side helper that builds `data-model.md` `FieldRootState.registry` as reactive state, `FieldRootState.describedBy` as a computed, and `FieldRootState.labelId` (`undefined` unless `registry.label`);
  - add `register(part, hasText)`, which writes only when the value changes;
  - derive `FieldRootState.descriptionId` and `FieldRootState.messageId` once per root.

  Depends on T007.

- [ ] T012 [US1] Rework `FIELD/FieldRoot.vue`:
  - props from T006;
  - `data-model.md` `FieldRootState.generatedId` via `useAtlasId("field-control")`;
  - `FieldRootState.controlIdOverride`, set through `setControlId` and cleared when the control unmounts;
  - the effective `FieldRootState.id`.

  Provide the context from T011, and render `class="atlas-field"`, `data-invalid` and `data-disabled` ([contracts/field.md](./contracts/field.md#atlasfieldroot-r-142-5)). Depends on T011.

- [ ] T013 [P] [US1] Rework `FIELD/FieldLabel.vue` (default tag `label`):
  - compute `hasText` from the default slot at render time;
  - while it has text, render `id` = `data-model.md` `FieldRootState.labelId` (the label's own `id` prop wins) and `for` = `FieldRootState.id`, and register `label`;
  - while empty, render no `id`;
  - clear the registration on unmount;
  - keep the `onMouseDown` double-click guard (research R-6).

  Depends on T010–T012.

- [ ] T014 [P] [US1] Rework `FIELD/FieldDescription.vue` (default tag `p`):
  - stop registering on mount;
  - compute `hasText` at render time;
  - render `id` = `data-model.md` `FieldRootState.descriptionId` and register `description` only while it has text;
  - clear on unmount.

  Depends on T010–T012.

- [ ] T015 [P] [US1] Rework `FIELD/FieldMessage.vue` (default tag `p`):
  - replace `useHasText` with the render-time `hasText`;
  - render `id` = `data-model.md` `FieldRootState.messageId` and register `message` only while it has text;
  - when empty, render no `id` and set `data-empty`;
  - keep `aria-live="polite"` (research R-12);
  - clear on unmount.

  Depends on T010–T012.

- [ ] T016 [US1] Create `FIELD/useFieldControl.ts` from `PKG/src/composables/useField.ts`, in the return shape chosen in T001(d). Implement:
  - `data-model.md` `FieldControlBinding.id`: the control's own `id` wins, and is registered through `setControlId`, which sets `FieldRootState.controlIdOverride`;
  - `FieldControlBinding.aria-describedby`;
  - `FieldControlBinding.labelId`.

  Outside a field, the control's props pass through. Leave the current `invalid`, `required` and `disabled` behaviour as it is; T033 makes it conform. Depends on T011.

- [ ] T017 [US1] Delete `PKG/src/composables/useField.ts` and remove `useFieldControl` from `PKG/src/composables/index.ts`. First check with grep that no other importer remains. Depends on T016.
- [ ] T018 [P] [US1] In `PKG/src/components/Input/Input.vue` and `PKG/src/components/Input/Textarea.vue`, import `useFieldControl` from `@atlas-vue/components/Field` (per T001(c)) and bind the id and `aria-describedby` from it. Depends on T003, T016.
- [ ] T019 [P] [US1] Apply the T018 change to `PKG/src/components/Select/Select.vue` and `PKG/src/components/Switch/Switch.vue`. They keep using `labelId` for `aria-labelledby`. Depends on T003, T016.
- [ ] T020 [P] [US1] Apply the T018 change to `PKG/src/components/Checkbox/Checkbox.vue` and `PKG/src/components/FileUpload/FileUploadRoot.vue`. Depends on T003, T016.
- [ ] T021 [US1] Create `FIELD/field.css` with `@layer components { … }`. Move into it the `.atlas-field`, `.atlas-field-label`, `.atlas-field-description` and `.atlas-field-message` rules from `PKG/src/styles/atlas-vue.css`, including `.atlas-field-message[data-empty]` and the `:has(> .atlas-checkbox)` block. `@import` the file from `atlas-vue.css` per T001(f). Use only theme variables and `data-*` selectors, and leave the FormBuilder classes in place (F5). Confirm in CI that `PKG/src/tests/styles/*.test.ts` still pass.
- [ ] T022 [US1] Update `FIELD/index.ts` to export `AtlasFieldRoot`, `AtlasFieldLabel`, `AtlasFieldDescription`, `AtlasFieldMessage`, `useFieldControl`, `FieldRootProps`, `FieldLabelProps` and `FieldControlProps`, each with the JSDoc summary from [contracts/field.md](./contracts/field.md#exports). Export the same from `PKG/src/index.ts`. Depends on T012–T016.
- [ ] T023 [US1] Confirm in CI that T008, T009, lint (including `domain-imports`), typecheck and the existing control tests pass.

**Checkpoint**: Fields link correctly on their own (AC-142-3). This can ship as the MVP.

---

## Phase 4: User Story 2 - Async submission that cannot double-submit (Priority: P2)

**Goal**: `AtlasForm` renders a `form` and acts as a busy scope and a disabled scope. It tracks a promise returned by `onSubmit`, refuses to submit while busy, blocked or disabled, and exposes `useForm()` (R-142-1 to R-142-4, D-142-1).

**Independent Test**: Quickstart scenarios 1–4 pass with plain native controls and no field (AC-142-1, AC-142-2).

### Tests for User Story 2

- [ ] T024 [P] [US2] Create `TFORM/Form.submit.dom.test.ts` (jsdom). Cover quickstart scenarios 1, 2 and 3, plus the following:
  - the default tag is `form`;
  - `onSubmit` receives `(SubmitEvent, FormData)`, and the `FormData` includes the submitter;
  - a rejected promise clears `busy` and does not announce `doneLabel` ([contracts/form.md](./contracts/form.md#behaviour) item 4).

  Do not repeat the descendant soft/hard cases in `TFORM/Form.busy.dom.test.ts` (F1).

- [ ] T025 [P] [US2] Create `TFORM/Form.context.dom.test.ts` (jsdom). Cover quickstart scenario 4: `useForm()` returns `{ busy, blocked, track, disabled }`, and its values match the default slot's `{ busy, blocked, track }`. `useForm()` throws outside `AtlasForm`.

### Implementation for User Story 2

- [ ] T026 [US2] Create `FORM/useForm.ts`. Create the `FormContext` from T005 with `createContext`, and export:
  - `useForm()`, which throws outside a form (research R-3);
  - an internal provider, exposing `data-model.md` `FormState.busy`, `FormState.blocked`, `FormState.track` and `FormState.disabled`.

  Do not recreate `provideForm` or `injectFormOptional`; the disabled scope belongs to the Busy family. Depends on T007.

- [ ] T027 [US2] Rework `FORM/Form.vue` with the props from [contracts/form.md](./contracts/form.md#props):
  - create the busy scope with `provideBusyScope` from `@atlas-vue/components/Busy` (`busy`, `announce`, `busyLabel`, `doneLabel`, `showDelay`, `minDuration`), which gives `data-model.md` `FormState.busy`, `FormState.blocked` and `FormState.track`;
  - keep `provideDisabledScope(() => props.disabled)` for `FormState.disabled`;
  - provide the context from T026;
  - pass `{ busy, blocked, track }` to the default slot, with booleans unwrapped;
  - keep the existing submit logic, which follows the "Submission state transitions" in `data-model.md` (research R-1);
  - render `class="atlas-form"` and the busy-scope attributes.

  Depends on T026.

- [ ] T028 [P] [US2] Create `FORM/form.css` with `@layer components { … }`. Move the `.atlas-form` rules (around lines 1645 and 1667 of `PKG/src/styles/atlas-vue.css`) into it and `@import` the file the same way as T021, but not in parallel with T021: both edit `atlas-vue.css`.
- [ ] T029 [US2] Update `FORM/index.ts` to export `AtlasForm`, `useForm`, `FormProps` and `FormContext`, each with the JSDoc summary from [contracts/form.md](./contracts/form.md#exports). Export the same from `PKG/src/index.ts`, not at the same time as T022 or T037, which also edit that file. Depends on T026, T027.
- [ ] T030 [US2] Confirm in CI that T024, T025 and the Busy work's `TFORM/Form.busy.dom.test.ts` pass.

**Checkpoint**: Forms submit safely on their own (AC-142-1, AC-142-2).

---

## Phase 5: User Story 3 - Disabled, invalid and required set once (Priority: P3)

**Goal**: A control reads disabled, invalid and required from its field and from the nearest disabled scope. Its own props win, and an explicit `false` counts (R-142-7, AC-142-4, research R-8).

**Independent Test**: Quickstart scenario 8, plus the invalid and required cases below. This needs only US1 and the `AtlasForm` disabled scope that the Busy work provides.

### Tests for User Story 3

- [ ] T031 [P] [US3] Create `TFIELD/Field.state.dom.test.ts` (jsdom). Cover:
  - quickstart scenario 8;
  - a field without `disabled`, inside a disabled form, has a disabled control;
  - `invalid` on the field gives `aria-invalid="true"`, and the attribute is absent (never `"false"`) when not invalid;
  - `:invalid="false"` on the control wins inside an invalid field;
  - `required` is native on `input`, `textarea` and `select`, and `aria-required` on Switch;
  - a control outside any field keeps its own props, and the disabled scope still applies.

### Implementation for User Story 3

- [ ] T032 [US3] In `FIELD/useFieldControl.ts`, implement `data-model.md` `FieldControlBinding.aria-invalid`, `FieldControlBinding.required` and `FieldControlBinding.disabled`. A control prop that is `undefined` falls through, and an explicit `false` wins. Read the disabled scope only through the Busy family's public entry (G-6). If that entry has no way to read it, stop and escalate rather than adding a Field-owned scope. Leave the native-versus-ARIA `required` mapping to `useDisabledControl`. Depends on T016.
- [ ] T033 [P] [US3] In `PKG/src/components/Input/Input.vue`, `Input/Textarea.vue`, `Select/Select.vue`, `Switch/Switch.vue`, `Checkbox/Checkbox.vue` and `FileUpload/FileUploadRoot.vue`, bind `aria-invalid`, `required` and `disabled` from the T032 binding. Remove any local `props.x ?? field.x` merges that duplicate it. Depends on T032.
- [ ] T034 [US3] Confirm in CI that T031 and the Busy work's field-inheritance scenario in `PKG/src/tests/components/Busy/useDisabledControl.hard.dom.test.ts` pass.

**Checkpoint**: AC-142-4 is met.

---

## Phase 6: User Story 4 - One-line `AtlasField` composition (Priority: P4)

**Goal**: `AtlasField` composes the label, control, description and message from props, with same-named slots overriding them. It replaces `AtlasFormField` (R-142-8, research R-11).

**Independent Test**: Render the Usage example from SPEC-142's Design section. The label, description and message render in order and link as they do in US1.

### Tests for User Story 4

- [ ] T035 [P] [US4] Create `TFIELD/Field.compose.dom.test.ts` (jsdom). Cover:
  - props render;
  - `#label`, `#description` and `#message` slots override the props;
  - the render order is label, control, description, message;
  - the message is always mounted;
  - the label and description are mounted only when a prop or slot is given;
  - root props are forwarded;
  - the SPEC-142 Usage example renders;
  - `AtlasFormField` resolves to `AtlasField`, if T001(e) keeps the alias.

### Implementation for User Story 4

- [ ] T036 [US4] Rename `FIELD/FormField.vue` to `FIELD/Field.vue` (`AtlasField`). It forwards `data-model.md` `AtlasField.controlId`, `AtlasField.disabled`, `AtlasField.invalid`, `AtlasField.required`, `AtlasField.as` and `AtlasField.asChild` to `AtlasFieldRoot`. It renders `AtlasField.label`, `AtlasField.description` and `AtlasField.message` with slot overrides, following the "AtlasField composition" table. Depends on T012–T015.
- [ ] T037 [US4] Export `AtlasField` and `FieldProps` from `FIELD/index.ts` and `PKG/src/index.ts`, with JSDoc. Add `AtlasFormField` as a `@deprecated` alias only if T001(e) keeps it. Depends on T036.
- [ ] T038 [P] [US4] Update `PKG/src/builder/FormBuilder.ts` to use `AtlasField`. Depends on T037.
- [ ] T039 [P] [US4] Update `apps/admin-portal/src/modules/account/LoginView.vue` to use `AtlasField`. Depends on T037.
- [ ] T040 [P] [US4] Rename `apps/storybook-vue/src/stories/FormField.stories.ts` to `Field.stories.ts` and update `apps/storybook-vue/src/stories/InputDateTime.stories.ts`, both to use `AtlasField`. Depends on T037.
- [ ] T041 [US4] Confirm in CI that T035, the builder tests and `npm test -w @atlas/storybook-vue` pass.

**Checkpoint**: All four stories work.

---

## Phase 7: Polish & Cross-Cutting Concerns

- [ ] T042 [P] Create `TFIELD/Field.a11y.dom.test.ts` (jsdom) for AC-142-5 and quickstart scenario 10. Mount `AtlasField` + `AtlasInput` in four states: valid, `invalid` with a message, `required`, and `disabled` (field-level and inside a disabled `AtlasForm`). Use `expectNoAxeViolations` from T004 in each. Depends on T004, T033, T036.
- [ ] T043 [P] Write `docs/components/Form.md` (new, or update it if it exists). Cover:
  - the props, the slot and `useForm`;
  - `onSubmit` as a prop (D-142-1);
  - a clear statement that the form shows messages only and does not validate (SPEC-142 Risks).
- [ ] T044 [P] Replace `docs/components/FormField.md` with `docs/components/Field.md`. Cover:
  - the parts and `AtlasField`;
  - the `useFieldControl` precedence;
  - linking at render time;
  - the component-vnode and SSR limitations (research R-5);
  - the deprecated alias, if kept.

  Update the links to `FormField.md` in `README.md` and in `docs/` (find them with grep).

- [ ] T045 [P] Check that every export in `FORM/*.ts`, `FIELD/*.ts`, `PKG/src/types/form.ts` and `PKG/src/types/field.ts` has JSDoc and no `any`, and that no file in `FORM` or `FIELD` imports with `../`.
- [ ] T046 Check `PKG/vite.config.ts` `manualChunks`. Moving `useField.ts` out of `/src/composables/` takes it out of the shared `composables` chunk. Run both size tests in CI: `npm test -w atlas-vue -- src/tests/builder/bundleSize.test.ts src/tests/flags/bundleSize.test.ts`. If a cap is exceeded, stop and report the exact raw and gzip bytes to the owner. Do not raise a cap. A `manualChunks` change is allowed only if the size tests confirm it.
- [ ] T047 Run every CI step in [quickstart.md](./quickstart.md#ci-job-steps-repository-root-on-the-pr-head) on hosted runners for the PR head. Record each result and the tested head SHA in the PR body. Wait for CodeRabbit's automatic review of the current head and address every finding. Do not merge without explicit owner authorisation.

---

## Dependencies & Execution Order

### Phase dependencies

- **Setup (Phase 1)**: T001 and T002 come first and block everything else. T003 and T004 can run in parallel after T001.
- **Foundational (Phase 2)**: Depends on T001 and T002. It blocks all stories.
- **Stories (Phases 3–6)**: Each depends on Phase 2, with the cross-story links below.
- **Polish (Phase 7)**: Runs after the stories it touches. T042 needs US3 and US4.

### Story dependencies

- **US1 (P1)**: Phase 2 and T003. Independent of the other stories.
- **US2 (P2)**: Phase 2 only. Independent of US1.
- **US3 (P3)**: Needs US1 (T016) and the `AtlasForm` disabled scope that the Busy work provides. It does not need US2.
- **US4 (P4)**: Needs US1's parts (T012–T015).

### Shared files (never edit at the same time)

- `PKG/src/index.ts`: T022, T029, T037.
- `PKG/src/styles/atlas-vue.css`: T021, T028.
- `FIELD/useFieldControl.ts`: T016, then T032.
- The six control files: T018–T020, then T033.

### Within each story

Tests first, confirmed failing in CI. Then types and context, then components, then exports, then the CI confirmation.

---

## Parallel examples

```text
# Setup, after T001:
T003 eslint allow-list         T004 TFIELD/axe.ts

# US1:
T008 hasText.test.ts           T009 Field.link.dom.test.ts       T010 FIELD/hasText.ts
T013 FieldLabel.vue            T014 FieldDescription.vue         T015 FieldMessage.vue
T018 Input + Textarea          T019 Select + Switch              T020 Checkbox + FileUploadRoot

# US2 (alongside US1, by another worker):
T024 Form.submit.dom.test.ts   T025 Form.context.dom.test.ts

# US4:
T038 FormBuilder.ts            T039 LoginView.vue                T040 Storybook stories

# Polish:
T042 a11y test   T043 Form.md   T044 Field.md   T045 JSDoc/imports check
```

---

## Implementation Strategy

### MVP (US1 only)

1. T001 owner gate and T002 Busy-precondition check. Stop if either fails.
2. Phase 2 types.
3. US1: fields link correctly. Validate AC-142-3 in CI.

### Incremental delivery

1. US1 → AC-142-3.
2. US2 → AC-142-1 and AC-142-2. It can run in parallel with US1.
3. US3 → AC-142-4.
4. US4 → R-142-8 and the consumer migration.
5. Polish → AC-142-5, docs, size caps and the full quickstart CI run.

Each increment is confirmed on hosted CI only.

## Notes

- Constrained fields are cited as `data-model.md` `Entity.field`. The "AtlasField composition" table is cited as `AtlasField.<prop>`.
- `[P]` means a different file with no dependency on an incomplete task.
- If a gate or precondition fails, stop and escalate. Never work around it silently (G-3).
