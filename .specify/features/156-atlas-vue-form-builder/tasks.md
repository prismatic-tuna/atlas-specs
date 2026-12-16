---
description: "Task list for SPEC-156 atlas-vue schema form builder"
---

# Tasks: atlas-vue schema form builder

**Input**: Design documents from `.specify/features/156-atlas-vue-form-builder/` (`spec.md` is a read-only symlink to `specs/156-atlas-vue-form-builder.md`)

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/form-builder-api.md, quickstart.md

**Tests**: Requested. Every acceptance criterion in the spec (AC-156-1 … AC-156-9) is a test, so each story phase starts with its tests.

**Organization**: The spec has no explicit user stories. The stories below are taken from its Goals and Requirements (R-156-1 … R-156-15). Each story has the priority shown and maps to specific requirements and acceptance criteria.

**Existing code**: Per plan.md, all the source and test files below already exist in `packages/libs/atlas-vue/src/builder/` and `src/tests/builder/`. For each "implement" task, audit the existing code against the cited requirement, data-model fields and contract, and close any gaps. Do not rewrite code that already conforms. For each "test" task, extend the existing test file so the cited behaviour is covered. Make sure the new cases fail against any gap before you fix it.

**Execution rule (constitution G-1, root repository policy)**: Run every build, test, typecheck, lint and bundle check on GitHub-hosted Actions runners only. Do not use local compute, a VM, a developer machine or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate. "Verify" steps below mean "verified by the hosted Actions job".

**Package rules (all tasks)**: `@atlas-vue/...` aliases only (no `../` imports), JSDoc on every public export, no `any`, tests only under `packages/libs/atlas-vue/src/tests/`.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: User story the task belongs to (US1–US6)
- Paths are relative to the repository root. `PKG` = `packages/libs/atlas-vue`.

## User stories (derived from the spec)

| Story    | Title                                            | Priority  | Requirements                                             | Acceptance                    |
| -------- | ------------------------------------------------ | --------- | -------------------------------------------------------- | ----------------------------- |
| US1      | Render and submit a typed schema form            | P1 🎯 MVP | R-156-1, R-156-2, R-156-3, R-156-11, R-156-7 (sync path) | AC-156-1, `FormValues` typing |
| US2      | Three-layer validation with localized messages   | P1        | R-156-4, R-156-5, R-156-9, R-156-14                      | AC-156-2, AC-156-7            |
| US3      | Conditional fields: hidden, disabled, required   | P2        | R-156-6                                                  | AC-156-3                      |
| US4      | Async submit, server errors and template-ref API | P2        | R-156-7, R-156-8, R-156-10                               | AC-156-4                      |
| US5      | Repeating rows (`formArray`, opt-in)             | P3        | R-156-12, R-156-11 (row slots)                           | AC-156-5                      |
| US6      | Multi-step forms (`AtlasFormSteps`, opt-in)      | P3        | R-156-13                                                 | AC-156-6                      |
| (Polish) | Tree shaking, size caps, accessibility, docs     | —         | R-156-15                                                 | AC-156-8, AC-156-9            |

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Test fixtures and tooling that the acceptance tests need

- [ ] T001 Add Zod, Valibot and ArkType as pinned **devDependencies** only (never `dependencies`, D-156-1) in `packages/libs/atlas-vue/package.json`, and commit the matching `package-lock.json` update produced by the hosted Actions job or the dependency workflow (constitution G-7)
- [ ] T002 Confirm that the accessibility-check helper used by the existing component tests is available as a pinned dev dependency in `packages/libs/atlas-vue/package.json`. If it is missing, add it the same way as T001 (needed for AC-156-9)
- [ ] T003 [P] Confirm that `packages/libs/atlas-vue/vitest.config.ts` uses the jsdom 27 environment and includes `src/tests/builder/**`. Adjust it only if it does not
- [ ] T004 [P] Create shared test fixtures in `packages/libs/atlas-vue/src/tests/builder/fixtures/formSchemas.ts`: the spec's "Team" usage schema, plus equivalent Zod, Valibot and ArkType validators for it (`email` as an email string, `seats` coerced to an integer ≥ 1)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Types, schema normalisation, locale keys and the validation core that every story builds on

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T005 Align the public schema types in `packages/libs/atlas-vue/src/builder/formTypes.ts` with `data-model.md` `FormSchema.fields`, `FormSchema.validateOn`, `FormSchema.submit`, `FormField.name`, `FormField.type`, `FormField.label`, `FormField.description`, `FormField.default`, `FormField.props`, `FormField.rules`, `FormField.validate`, `FormField.visible`, `FormField.disabled`, `FormField.required`, `FormSection` and `FormArray.fields`/`FormArray.min`/`FormArray.max`/`FormArray.rowKey`/`FormArray.label`/`FormArray.description`/`FormArray.addLabel`/`FormArray.removeLabel`/`FormArray.visible`/`FormArray.disabled`. Also align the exported type names in the "supporting types" row of `contracts/form-builder-api.md` (`FormSchema`, `FormItem`, `FormFieldDef`, `FormSectionDef`, `FormArrayDef`, `FormSubmitContext`, `FormSubmitResult`, `FormBuilderExpose`, `FormBuilderProps`, `FormBuilderSlots`, `FieldRules`, `StandardSchemaV1`, `InferStandardOutput`), with JSDoc and no `any`
- [ ] T006 Implement schema normalisation in `packages/libs/atlas-vue/src/builder/define.ts` (shared by all stories). It must reject duplicate field names across sections per `data-model.md` `FormSchema.fields`, and reject names containing `.` per `data-model.md` `FormField.name`. When the schema is untrusted, it must strip `validate`, `rules.pattern` and function `rowKey` in this single place (research.md §5; `data-model.md` `FormField.validate`, `FormField.rules`, `FormArray.rowKey`). Unregistered or nested `array` items must be marked for skip-with-warning per `data-model.md` `FormArray.fields`. Fail closed (G-3): invalid input must be an error or a skip, never a silent default
- [ ] T007 [P] Reconcile the locale keys in `packages/libs/atlas-vue/src/locale/types.ts` (and the default messages it feeds via `packages/libs/atlas-vue/src/locale/index.ts`) with the "Locale keys added (`builder.*`)" list in `data-model.md`. Keep the keys that already exist (for example `builder.add`, `builder.next`, `builder.stepOf`) where they cover the same meaning, add only the keys that are missing (for example `builder.busy`), and keep the `{min}`, `{max}`, `{current}` and `{total}` parameters
- [ ] T008 [P] Implement the built-in rule engine in `packages/libs/atlas-vue/src/builder/validate.ts`. Use the fixed order `required` → `minLength` → `maxLength` → `min` → `max` → `pattern` and stop at the first failure (`data-model.md` "Validation pipeline", step 1; `data-model.md` `FormField.rules`). `min`/`max` parse the string draft numerically only to compare it (research.md §3, D-156-4). Failures are stored as `{ kind: "rule", key, params }` entries per `data-model.md` "Field error map", not as formatted strings
- [ ] T009 Implement the Standard Schema v1 runner and issue-path mapping in `packages/libs/atlas-vue/src/builder/validate.ts`. It must support sync and async `~standard.validate` and path segments that are a `PropertyKey` or `{ key }`. It joins them as dot paths (`contacts.1.email`) and sends empty or unmatched paths to the form-level error (contracts "Error paths"; `data-model.md` "Field error map"). No runtime validation-library import (D-156-1). Depends on T008 (same file, so not parallel with it)
- [ ] T010 Implement the active-set resolver in `packages/libs/atlas-vue/src/builder/FormBuilder.ts`, or a helper next to it in `packages/libs/atlas-vue/src/builder/condition.ts`. It evaluates `data-model.md` `FormField.visible`, `FormField.disabled` and `FormField.required` (boolean or JSON condition) against the draft, and makes a hidden or disabled `FormSection` (`data-model.md` `FormSection.visible`/`FormSection.disabled`) or `FormArray` (`data-model.md` `FormArray.visible`/`FormArray.disabled`) deactivate all its descendants (`data-model.md` "Active set")

**Checkpoint**: Types, normalisation, locale keys, rule engine and active set are ready, and the user stories can start

---

## Phase 3: User Story 1 - Render and submit a typed schema form (Priority: P1) 🎯 MVP

**Goal**: An app writes `defineForm({ fields, submit })` and renders it with `<AtlasFormBuilder>`. Each preset type renders the library's own control inside a labelled `AtlasField`, values are typed by `FormValues`, sections render as fieldsets, slots work, and a valid submit calls `@submit(output, ctx)`.

**Independent Test**: Render the "Team" fixture schema with `v-model` and no validator. Every preset type renders its labelled control, editing updates `v-model`, and clicking the default submit button emits `submit` with the active values. `FormValues<typeof schema>` type-checks as in quickstart scenario 10.

### Tests for User Story 1

- [ ] T011 [P] [US1] In `packages/libs/atlas-vue/src/tests/builder/FormBuilder.test.ts`, add AC-156-1 cases. One field of each of the 9 preset types renders its control inside a labelled `AtlasField`. A registry override for `input` (per-instance `components` and `provideAtlasBuilder`) wins over the preset. A `section` renders a `<fieldset>` with a `<legend>`, and its values stay flat by name. `v-model`, field defaults, preset empty values and `defaultValues` seed values in the order R-156-3 gives. The `header`, `footer`, `actions`, `field-<name>` and `control-<name>` slots receive the scopes from the contract, and `submit: false` removes the default button
- [ ] T012 [P] [US1] In `packages/libs/atlas-vue/src/tests/builder/builder.types.test.ts` (and the `packages/libs/atlas-vue/src/tests/builder/FormBuilder.types.vue` fixture), add the `FormValues` type tests from quickstart scenario 10: `email: string`, `seats: string`, a checkbox as `boolean`, `checkbox-group` as `string[]`, fields nested in sections flattened, and an unknown type as `unknown`

### Implementation for User Story 1

- [ ] T013 [P] [US1] Implement `defineForm` (typed identity that keeps literal types) and `FormValues<S>` in `packages/libs/atlas-vue/src/builder/formTypes.ts` (with `packages/libs/atlas-vue/src/builder/define.ts`). Map each preset type to its draft shape per `data-model.md` "Draft (`context.input`)", and map `data-model.md` `FormField.type` values outside the preset to `unknown`
- [ ] T014 [P] [US1] Implement the built-in preset in `packages/libs/atlas-vue/src/builder/formPreset.ts`. Map `input`, `textarea`, `date`, `time`, `select`, `checkbox`, `switch`, `radio-group` and `checkbox-group` to the root-entry controls, with each type's empty value per `data-model.md` "Draft (`context.input`)". Pass `data-model.md` `FormField.props` through to the control
- [ ] T015 [US1] Implement rendering and value handling in `packages/libs/atlas-vue/src/builder/FormBuilder.ts`. Resolve `data-model.md` `FormField.type` through the registry before the preset (R-156-2). Render each field as an `AtlasField` using `data-model.md` `FormField.label` and `FormField.description`. Render a `FormSection` as `<fieldset>`/`<legend>`. Seed the draft from `modelValue`, otherwise from `data-model.md` `FormField.default` or the preset empty value with `defaultValues` on top (R-156-3). Emit `update:modelValue` with the full draft. Pass `AtlasForm` props and attrs (for example `aria-label`) through. Depends on T013 and T014
- [ ] T016 [US1] Implement the slots and the default submit area in `packages/libs/atlas-vue/src/builder/FormBuilder.ts`: `header`, `footer`, `actions` (`busy`, `blocked`, `reset`, `values`), `field-<name>` and `control-<name>` with the scopes in `contracts/form-builder-api.md` "Slots". Honour `data-model.md` `FormSchema.submit` (`false` removes the button; `label`, `intent` and `size` style it, defaulting to `builder.submit`)
- [ ] T017 [US1] Implement the synchronous submit path in `packages/libs/atlas-vue/src/builder/FormBuilder.ts`. It emits `submit(output, { input, event, formData, setErrors })`, where `output` is the active values (projected through the active set from T010) and `input` is the raw draft (R-156-7). This task covers the sync path only; US4 adds async handling
- [ ] T018 [US1] Export `AtlasFormBuilder`, `defineForm`, `FormValues` and the supporting types from `packages/libs/atlas-vue/src/builder/index.ts` (re-exported by `packages/libs/atlas-vue/src/builder.ts`), with JSDoc on each export. Do not export `formArray` or `AtlasFormSteps` through any module that `FormBuilder.ts` imports (R-156-15)

**Checkpoint**: US1 is fully functional and testable on its own. This is the MVP.

---

## Phase 4: User Story 2 - Three-layer validation with localized messages (Priority: P1)

**Goal**: Built-in rules, trusted per-field `validate` callbacks and an optional Standard Schema validator combine, and the first error per field wins. Messages come from `builder.*` locale keys and update live when the locale changes. `validateOn` controls when validation runs. A failed submit focuses the first invalid control. Untrusted schemas ignore `validate` and `pattern`.

**Independent Test**: Using the "Team" fixture with `required`, `minLength`, a field `validate` and each of the Zod, Valibot and ArkType validators, a failed submit shows exactly one message per field from the earliest failing layer and moves focus to the first invalid control. Switching the locale updates the shown text. The same schema with `untrusted` never calls `validate` and ignores `pattern`.

### Tests for User Story 2

- [ ] T019 [P] [US2] In `packages/libs/atlas-vue/src/tests/builder/validate.test.ts`, add unit tests for the rule order and stop-at-first-failure behaviour, numeric `min`/`max` on string drafts, `{min}`/`{max}` parameters, Standard Schema issue-path mapping (`PropertyKey` and `{ key }` segments, empty or unmatched paths going to the form level), and AC-156-7 (with `untrusted`, the `validate` spy is never called and `pattern` is ignored; also `rowKey` functions are dropped)
- [ ] T020 [P] [US2] In `packages/libs/atlas-vue/src/tests/builder/FormBuilder.test.ts`, add AC-156-2 component tests with the Zod, Valibot and ArkType fixtures from T004 (one message per field, earliest layer wins, the validator's parsed output is passed as `output`), live locale switching that updates messages already shown, `validateOn` `submit`/`blur`/`change`, revalidating a field on edit after its error is shown (R-156-5), and focus moving to the first invalid control on a failed submit (R-156-9)

### Implementation for User Story 2

- [ ] T021 [US2] Implement the three-layer pipeline in `packages/libs/atlas-vue/src/builder/validate.ts`. Order: rules (T008), then `data-model.md` `FormField.validate` (trusted only, sync or async), then the whole-form validator. Run the validator only when the targeted fields have no layer 1 or 2 error, and drop issues for fields that already have an error (`data-model.md` "Validation pipeline"; research.md §2)
- [ ] T022 [US2] Wire validation into `packages/libs/atlas-vue/src/builder/FormBuilder.ts`. Honour `data-model.md` `FormSchema.validateOn` (default `submit`). Track touched and shown state per `data-model.md` "Touched / shown state", so a field with a shown error revalidates on its next edit whatever `validateOn` is. Pass the validator's parsed output as `output` when a `validator` is set
- [ ] T023 [US2] Format errors at render time in `packages/libs/atlas-vue/src/builder/FormBuilder.ts`. Format rule entries through `useLocale` with parameter substitution, and show text entries as they are, so that a locale change updates messages already shown (R-156-4; research.md §8). Render a form-level error in a live region
- [ ] T024 [US2] On a failed submit in `packages/libs/atlas-vue/src/builder/FormBuilder.ts`, set `aria-invalid` and `aria-describedby` on invalid controls and focus the first invalid control in DOM order (R-156-9; contracts "Rendered accessibility contract")

**Checkpoint**: US1 and US2 both work on their own

---

## Phase 5: User Story 3 - Conditional fields: hidden, disabled, required (Priority: P2)

**Goal**: `visible`, `disabled` and `required` conditions react to the draft. Hidden and disabled fields (including ones inside a hidden or disabled section) are neither validated nor submitted, but they stay in `context.input`.

**Independent Test**: Quickstart scenario 3. Hide one field with `visible` and disable another. Submit. Neither field is validated or present in `output`, and both are present in `context.input`. A `required` condition toggles the requirement as the draft changes.

### Tests for User Story 3

- [ ] T025 [P] [US3] In `packages/libs/atlas-vue/src/tests/builder/FormBuilder.test.ts`, add AC-156-3 cases: field-level and section-level `visible`/`disabled`, conditional `required`, exclusion from validation, from `output` and from the value passed to the validator, and presence in `context.input`. Use a `describe` block separate from the US1 and US2 blocks

### Implementation for User Story 3

- [ ] T026 [US3] In `packages/libs/atlas-vue/src/builder/FormBuilder.ts`, apply the active set (T010) to rendering (hidden fields are not rendered, disabled fields render disabled), to validation (only active paths; conditional `required` per `data-model.md` `FormField.required`), and to the `output` and validator input projections (R-156-6; D-156-2). `context.input` stays the raw draft

**Checkpoint**: US1–US3 work on their own

---

## Phase 6: User Story 4 - Async submit, server errors and template-ref API (Priority: P2)

**Goal**: A promise returned by the handler or the validator is tracked: the form is busy, the busy state is announced, and a second submit is blocked. A handler can return `{ errors, formError }` or call `setErrors`, and the errors show on fields and at form level. A template ref exposes `validate`, `validateField`, `reset`, `setErrors`, `clearErrors`, `append`, `remove` and `move`.

**Independent Test**: Quickstart scenario 4. The submit handler returns a pending promise. A second submit is ignored, and `aria-busy="true"` is set and announced. When it resolves with `{ errors: { email }, formError }`, the message shows on `email` and in the form-level live region. Template-ref methods work as the contract describes.

### Tests for User Story 4

- [ ] T027 [P] [US4] In `packages/libs/atlas-vue/src/tests/builder/FormBuilder.test.ts`, add AC-156-4 cases: a pending handler promise blocks a second submit; an async validator also sets busy; `aria-busy` and the busy announcement; a returned `{ errors, formError }` and `ctx.setErrors` both map to fields and the form level (including a `contacts.1.email` path); a rejected promise returns the form to idle. Also test the template-ref methods `validate()`, `validateField(name)`, `reset(values?)`, `setErrors()` and `clearErrors()` (R-156-10)

### Implementation for User Story 4

- [ ] T028 [US4] Implement the submit state machine in `packages/libs/atlas-vue/src/builder/FormBuilder.ts` per `data-model.md` "Submit state machine" (idle → validating → submitting → idle). `busy` and `blocked` are exposed to the `actions` slot, `aria-busy` is set, the busy state is announced through the existing announcer with `builder.busy`, and submits are blocked while validating (async) or submitting (R-156-7; research.md §9)
- [ ] T029 [US4] Implement server-error mapping in `packages/libs/atlas-vue/src/builder/FormBuilder.ts`. The handler's returned `{ errors, formError }` and `ctx.setErrors` go through the same dot-path mapping as T009. Unmatched paths go to the form-level error, and focus moves to the first invalid control afterwards (R-156-8, R-156-9)
- [ ] T030 [US4] Expose the template-ref API in `packages/libs/atlas-vue/src/builder/FormBuilder.ts` with the signatures in `contracts/form-builder-api.md` "Exposed via template ref" (`validate`, `validateField`, `reset`, `setErrors`, `clearErrors`, `append`, `remove`, `move`). `append`, `remove` and `move` delegate to the registered `array` entry and do nothing when it is not registered (they must not import `formArray.ts`), and they respect `data-model.md` `FormArray.min` and `FormArray.max`. Type the API as `FormBuilderExpose` in `packages/libs/atlas-vue/src/builder/formTypes.ts`

**Checkpoint**: US1–US4 work on their own

---

## Phase 7: User Story 5 - Repeating rows with `formArray` (Priority: P3)

**Goal**: An opt-in `formArray` registered under key `array` renders rows of plain objects with Add, Remove, Move up and Move down controls. `min` seeds rows and limits removal, `max` limits adding, and `rowKey` keeps rows (and focus) stable. Without registration an array field is skipped with a warning. Nested arrays are not supported.

**Independent Test**: Quickstart scenario 5. With `min: 1`, `max: 3` and `rowKey: "id"`, Add is disabled at 3 rows, Remove is disabled at 1 row, and a focused input keeps focus after a move. Row errors map from `contacts.1.email`. Without registration the field is skipped and a dev warning is logged.

### Tests for User Story 5

- [ ] T031 [P] [US5] In `packages/libs/atlas-vue/src/tests/builder/formArray.test.ts`, add AC-156-5 cases: seeding to `min`; Add disabled at `max` and Remove disabled at `min`; Move up and Move down disabled at the list ends; focus kept after a move with `rowKey`; a stale row action does nothing; the `row-<name>` and `array-actions-<name>` slot scopes; row error paths; the unregistered-array warning and skip; a nested-array warning and skip; and accessibility checks on a form with rows (AC-156-9)

### Implementation for User Story 5

- [ ] T032 [P] [US5] Implement the row-identity helpers in `packages/libs/atlas-vue/src/builder/arrayTypes.ts` per `data-model.md` "Row identity (arrays)" and `data-model.md` `FormArray.rowKey`. Key from the `rowKey` value (or a function in trusted schemas only), else object identity, else `"<name>:<index>"`. Actions resolve the row at run time, and a stale action does nothing (package repository policy form-array key rule)
- [ ] T033 [US5] Implement the `formArray` registry entry in `packages/libs/atlas-vue/src/builder/formArray.ts`. Rows are plain objects of `data-model.md` `FormArray.fields` (nested arrays skipped with a warning). Seed rows to `data-model.md` `FormArray.min` when there is no value, disable Remove at `min`, and disable Add at `data-model.md` `FormArray.max`. Disable Move up and Move down at the list ends. Labels come from `data-model.md` `FormArray.label`, `FormArray.description`, `FormArray.addLabel` and `FormArray.removeLabel`, falling back to the array locale keys from T007. `data-model.md` `FormArray.visible` and `FormArray.disabled` apply to the whole array. Provide the `row-<name>` and `array-actions-<name>` slot scopes from the contract. Depends on T032
- [ ] T034 [US5] In `packages/libs/atlas-vue/src/builder/FormBuilder.ts`, resolve `type: "array"` only through the registry key `array`. Skip the field with a dev warning when it is missing, and never import `formArray.ts` (R-156-12, R-156-15). Route row field values and errors through `name.index.field` paths
- [ ] T035 [US5] Export `formArray` from `packages/libs/atlas-vue/src/builder/index.ts` with JSDoc, as a separate module that `FormBuilder.ts` does not reach

**Checkpoint**: US1–US5 work on their own

---

## Phase 8: User Story 6 - Multi-step forms with `AtlasFormSteps` (Priority: P3)

**Goal**: The opt-in `AtlasFormSteps` wraps one `AtlasFormBuilder` and splits it into ordered steps. Next validates the current step's active fields, Back does not validate, and the whole-form validator and `@submit` run on the last step only. An error for a field on another step moves to that step and focuses the field.

**Independent Test**: Quickstart scenario 6. In a two-step form, Next is blocked while step 1 is invalid. Submitting from step 2 with a server error on a step-1 field returns the view to step 1 and focuses that field.

### Tests for User Story 6

- [ ] T036 [P] [US6] In `packages/libs/atlas-vue/src/tests/builder/FormStepsWrapper.test.ts`, add AC-156-6 cases: Next blocked on the current step's errors, with only active fields validated; Back not validating; Submit and the whole-form validator only on the last step; a validator or server error on an earlier step moving `current` and focus there; `FormStepsExpose` `next()`, `back()` and `goTo(i)`; localized step labels and progress; and accessibility checks on a stepped form (AC-156-9)

### Implementation for User Story 6

- [ ] T037 [P] [US6] Implement step state in `packages/libs/atlas-vue/src/builder/formStepsState.ts` per `data-model.md` "Step state" (`Step state.steps`, `Step state.current`, "on submit", "on error"), as a provide/inject context that only `AtlasFormSteps` creates (research.md §6)
- [ ] T038 [US6] Implement `AtlasFormSteps` in `packages/libs/atlas-vue/src/builder/FormStepsWrapper.ts`. It drives the wrapped builder through its exposed API and the steps context, renders Back and Next and shows Submit only on the last step, uses the steps locale keys from T007, and exposes `FormStepsExpose` (typed in `packages/libs/atlas-vue/src/builder/formTypes.ts`). Depends on T037
- [ ] T039 [US6] In `packages/libs/atlas-vue/src/builder/FormBuilder.ts`, read the optional steps context through `inject` only (no import of `FormStepsWrapper.ts`). This limits validation to the current step's fields, holds back the whole-form validator and `@submit` until the last step, and switches the step before focusing the first invalid control (R-156-13, R-156-15)
- [ ] T040 [US6] Export `AtlasFormSteps` and `FormStepsExpose` from `packages/libs/atlas-vue/src/builder/index.ts` with JSDoc, as a separate module that `FormBuilder.ts` does not reach

**Checkpoint**: All user stories work on their own

---

## Phase 9: Polish & Cross-Cutting Concerns

**Purpose**: Tree shaking and size caps, accessibility, docs, package rules and hosted validation

- [ ] T041 [P] In `packages/libs/atlas-vue/src/tests/builder/bundleSize.test.ts`, assert AC-156-8: a built consumer that imports only `AtlasFormBuilder` contains no `formArray` or `AtlasFormSteps` code, and the builder and no-array consumer bundles stay within the package's fixed raw/gzip caps (plan.md Constraints). **Never raise a cap.** If a cap is exceeded, report the exact byte counts to the owner and stop
- [ ] T042 [P] In `packages/libs/atlas-vue/src/tests/builder/FormBuilder.test.ts`, add AC-156-9 accessibility checks for a valid form and an invalid form (labels, `aria-invalid`, `aria-describedby`, fieldset/legend, form-level live region, `aria-busy`)
- [ ] T043 [P] Update `docs/builders.md` with `AtlasFormBuilder`, `defineForm`, `FormValues`, validation layers, conditions, submit and server errors, slots, the template-ref API, `formArray` and `AtlasFormSteps`. Include the spec's Risks mitigations: client validation is not security, so the same validation must run on the server; and `rowKey` must be an immutable id field
- [ ] T044 [P] Update `docs/i18n.md` with the `builder.*` keys and parameters as reconciled in T007
- [ ] T045 Audit all changed files under `packages/libs/atlas-vue/src/builder/` for the package rules: JSDoc on every public export, no `any`, `@atlas-vue/...` aliases instead of `../`, and no static import path from `FormBuilder.ts` to `formArray.ts` or `FormStepsWrapper.ts`
- [ ] T046 Raise the CI conflict with the package owner. Repository policy says local checks are the gate; constitution G-1 and the root repository policy require GitHub-hosted Actions. Record the owner's decision in the PR body. Until it is settled, follow G-1 and queue or escalate if hosted Actions is unavailable
- [ ] T047 Run the quickstart.md job steps (and the package guide's full gate list, including `src/tests/flags/bundleSize.test.ts`) on GitHub-hosted Actions against the final PR head. Record the job URL, the head SHA and every result (including failures) in the PR body. Merge only with explicit owner authorisation after all review gates pass (G-5)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies. T001 and T002 touch `package.json` in order; T003 and T004 can run in parallel.
- **Foundational (Phase 2)**: Depends on Setup. Blocks all stories. T005 → T006; T007 and T008 can run in parallel with T006; T009 runs after T008 (same file); T010 runs after T005.
- **User stories (Phases 3–8)**: All depend on Foundational.
- **Polish (Phase 9)**: T041 needs US1, US5 and US6 to be complete (it checks the tree-shaking boundary). T042–T045 need all included stories. T047 is last.

### User Story Dependencies

- **US1 (P1)**: Needs only Foundational. This is the MVP.
- **US2 (P1)**: Needs Foundational. It renders through US1's `FormBuilder.ts`, so do it after US1 (same file); its tests are independent.
- **US3 (P2)**: Needs Foundational (T010). Edits `FormBuilder.ts`, so do it after US1.
- **US4 (P2)**: Needs US1's submit path (T017) and T009's path mapping.
- **US5 (P3)**: Needs US1. T032 and T033 are in their own files and can start right after Foundational. T034 edits `FormBuilder.ts`. T030's `append`/`remove`/`move` are only testable once US5 is done.
- **US6 (P3)**: Needs US1 and US2 (Next validates). T037 and T038 are in their own files and can start after Foundational. T039 edits `FormBuilder.ts`.

### Within Each User Story

- Write the tests first and make sure they fail against any gap before you implement.
- Types and helpers come before `FormBuilder.ts` wiring, and wiring comes before exports in `index.ts`.
- `FormBuilder.ts` is shared, so tasks that edit it never run in parallel with each other.

### Parallel Opportunities

- Setup: T003 and T004.
- Foundational: T007, T008 and T006 (different files).
- US1: T011, T012, T013 and T014.
- US2: T019 and T020.
- After Foundational, the separate-file work of US5 (T031, T032, T033) and US6 (T036, T037, T038) can run alongside US1–US4.
- Polish: T041, T042, T043 and T044.

---

## Parallel Example: User Story 1

```bash
# Tests first (different files):
Task: "T011 [US1] AC-156-1 component tests in packages/libs/atlas-vue/src/tests/builder/FormBuilder.test.ts"
Task: "T012 [US1] FormValues type tests in packages/libs/atlas-vue/src/tests/builder/builder.types.test.ts"

# Then types and preset together:
Task: "T013 [US1] defineForm / FormValues in packages/libs/atlas-vue/src/builder/formTypes.ts"
Task: "T014 [US1] Built-in preset in packages/libs/atlas-vue/src/builder/formPreset.ts"
```

## Parallel Example: User Story 5 and User Story 6 (opt-in modules)

```bash
Task: "T031 [US5] formArray tests in packages/libs/atlas-vue/src/tests/builder/formArray.test.ts"
Task: "T032 [US5] Row identity in packages/libs/atlas-vue/src/builder/arrayTypes.ts"
Task: "T036 [US6] Steps tests in packages/libs/atlas-vue/src/tests/builder/FormStepsWrapper.test.ts"
Task: "T037 [US6] Step state in packages/libs/atlas-vue/src/builder/formStepsState.ts"
```

---

## Implementation Strategy

### MVP First (User Story 1 only)

1. Complete Phase 1 (Setup) and Phase 2 (Foundational).
2. Complete Phase 3 (US1).
3. **Stop and validate** on GitHub-hosted Actions: AC-156-1 and the `FormValues` type tests pass.

### Incremental Delivery

1. Setup and Foundational give the foundation.
2. US1 gives the MVP: render, typed values and submit.
3. US2 adds validation, then US3 adds conditions, then US4 adds async submit and server errors. That completes the core `AtlasFormBuilder`.
4. US5 (`formArray`) and US6 (`AtlasFormSteps`) are separate opt-in imports.
5. Polish checks the bundle boundary (AC-156-8) and accessibility (AC-156-9), and updates the docs.
6. Each increment is validated only through the hosted Actions job. Do not raise size caps, and do not merge without explicit owner authorisation.

---

## Notes

- [P] tasks touch different files and have no dependencies on incomplete tasks.
- `FormBuilder.ts` and `FormBuilder.test.ts` are shared across stories. Use separate `describe` blocks per story and do the edits one after another.
- Never edit `spec.md`; it is the approved spec (symlink).
- Commit or open a PR only when you are asked to. Follow the repository's review, spend and merge gates.
