---
description: "Task list for SPEC-144 atlas-vue choice controls"
---

# Tasks: atlas-vue choice controls (Checkbox, Switch, RadioGroup, Select)

**Input**: Design documents from `.specify/features/144-atlas-vue-choice-controls/`

**Prerequisites**: plan.md, spec.md (read-only symlink), research.md, data-model.md, contracts/, quickstart.md

**Tests**: Requested. Every acceptance criterion in the spec (AC-144-1 to AC-144-6) is a component test, so each story starts with tests that must fail before the implementation changes.

**Organization**: The spec has no "User Story" sections. Its Goals list four deliverables, so each family is one story, in the order the Goals list them: US1 Checkbox and checkbox group (P1), US2 Switch (P2), US3 RadioGroup (P3), US4 Select (P4). R-144-1 and R-144-2 apply to every story and are tested in each one.

## Existing code: this is gap-closing work, not greenfield

plan.md describes the four families as new, but `packages/libs/atlas-vue/src/components/{Checkbox,Switch,RadioGroup,Select}/` already exist and are already exported from the root entry (through `src/components/index.ts`). Props types live in `src/types/{checkbox,switch,radio-group,select}.ts`. CSS lives in `src/styles/atlas-vue.css`. `checkbox.requiredMessage` is declared in `src/locale/types.ts`, and one test exists: `src/tests/components/Checkbox/CheckboxGroupRoot.test.ts`. The tasks below **change these existing files** to meet the contracts. Do not re-create them. A read-only inspection on 2026-12-11 found these gaps:

- Checkbox: there's no `aria-checked="mixed"`. Group items use `??` (the prop overrides the group) instead of OR. The group model follows click order, not DOM order. The required validity goes on the first checkbox, even if it's disabled, and the root has no `data-invalid` while required and empty.
- Switch: `data-state` is `checked`/`unchecked`. The contract says `on`/`off`.
- RadioGroup: the root sets `role="radiogroup"` and `aria-orientation`, which the contract forbids. There's no arrow-key handling, and the collection records only hard disabled.
- Select: `options` is the slot's _fallback_. The contract says to render `options` then the slot. Nothing re-syncs the value after slot options mount.
- All families: there's no form `reset` handling (research R-11). There are no per-family `<family>.css` or `Checkbox/messages.ts` files. The `inject*RootContext` functions are exported from the family indexes, which contracts/exports.md says must not happen. The contract's `Atlas*Props` type names don't exist.

## Open discrepancies (owner decision needed; tasks use the recommendation)

1. **Test location.** The spec puts tests in `src/components/<Family>/tests/`. The package's `AGENTS.md` says tests go in `src/tests`, and existing tests live in `src/tests/components/<Family>/`. **Tasks use `src/tests/components/<Family>/`.**
2. **Radio item class.** contracts/radio-group.md says `atlas-radio-group__item`. The existing code and CSS use `atlas-radio-group-item`, matching every other part's `-` naming. **Tasks keep `atlas-radio-group-item`** (no breaking change). Ask the owner to correct the contract.
3. **Switch `data-state`.** data-model.md (`Switch.checked`) and contracts/switch.md say `on`/`off`. This is a breaking change for consumers styling `[data-state=checked]`. **Tasks follow the contract** and document the change (T041).
4. **Hosted CI.** The package's `AGENTS.md` says "CI is currently disabled; these local checks are the gate". The root `AGENTS.md` and constitution G-1 forbid local or agent-compute runs and say to queue or escalate. **T003 escalates before any validation.** No task runs checks locally.
5. **Accessibility helper (AC-144-6).** `package.json`, `src/testing.ts` and `vitest.config.ts` show no accessibility-check library or helper. Research R-9 says to stop and raise this rather than add a dependency. **T001 is a gate, and every `*.a11y.test.ts` task is blocked on it.**

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: US1–US4 as above
- Paths are relative to the repository root. `PKG` = `packages/libs/atlas-vue`

---

## Phase 1: Setup (gates and inventory)

**Purpose**: Settle the blockers before any code changes.

- [ ] T001 Confirm whether `packages/libs/atlas-vue` has an accessibility-check helper (look in `PKG/src/testing.ts`, `PKG/vitest.config.ts`, `PKG/package.json` and `PKG/src/tests/`). If there is none, stop all `*.a11y.test.ts` tasks (T009, T018, T024, T032) and raise the gap with the owner. Do not add a dependency (research R-9, constitution G-7). Record the outcome in the PR description.
- [ ] T002 [P] Search `packages/` and `apps/` for imports of `injectCheckboxGroupRootContext` and `injectRadioGroupRootContext` outside their own family folders (exported today from `PKG/src/components/Checkbox/index.ts` and `PKG/src/components/RadioGroup/index.ts`). Record each consumer in the PR description. T016 and T030 remove these exports only if no consumer exists. Otherwise, raise it with the owner.
- [ ] T003 [P] Confirm a GitHub-hosted Actions job runs `npm test -w atlas-vue` and the other checks in `PKG/AGENTS.md` for this branch. If hosted CI is disabled (as `PKG/AGENTS.md` states), escalate to the owner and queue validation. Do not run checks on agent compute, the retired `atlas-sandbox` VM or the shared GKE cluster (root `AGENTS.md`, G-1).
- [ ] T004 [P] Read `useFieldControl`, `useDisabledControl`, `useControllable`, `useCollection`, `restoreNativeChecked` and `restoreNativeValue` in `PKG/src/composables/`. Record in the PR description: (a) whether `useFieldControl` already ORs `disabled`/`invalid`/`required` and de-duplicates `aria-describedby` with the field, per data-model.md `FieldControlState.disabled`, `FieldControlState.invalid`, `FieldControlState.required` and `FieldControlState.ariaDescribedby`; (b) how soft disabled (data-model.md `FieldControlState.softDisabled`) is exposed and whether writes through `useControllable` are already blocked while soft disabled; (c) the signature and timing of the two restore helpers. The story tasks rely on these answers. Do not change these composables: they belong to the Field and Busy families (G-6).

---

## Phase 2: Foundational (blocking prerequisites)

**Purpose**: Shared structure that all four stories edit, done once so the stories don't collide in shared files.

**⚠️ CRITICAL**: Finish this phase before starting the story phases.

- [ ] T005 Move the choice-control rules out of `PKG/src/styles/atlas-vue.css` (the `.atlas-checkbox*`, `.atlas-switch`, `.atlas-radio-group*` and `.atlas-select` blocks around lines 1088–1390, including the shared `label:has(...)` selector and the shared `.atlas-checkbox, .atlas-radio-group-item` block) into new files: `PKG/src/components/Checkbox/checkbox.css`, `PKG/src/components/Switch/switch.css`, `PKG/src/components/RadioGroup/radio-group.css` and `PKG/src/components/Select/select.css`. Each file wraps its rules in `@layer components { … }`. Split shared selectors so each family file holds only its own class. Include the four files from `PKG/src/styles/atlas-vue.css` in the same way the build already includes other stylesheets (check `PKG/css-target.ts` and `PKG/vite.config.ts`). The compiled CSS must stay the same apart from rule order inside the layer.
- [ ] T006 [P] Create `PKG/src/components/Checkbox/messages.ts`, which declares the `checkbox.requiredMessage` key on `AtlasMessages` (data-model.md Locale table). Keep `atlasMessageKeys` in `PKG/src/locale/types.ts` and the exported `AtlasMessageKey` type unchanged, so existing locale consumers still type-check. If the locale module can't take a per-family augmentation without a `../` import or a `domain-imports` violation, keep the declaration where it is and record why in the PR.

**Checkpoint**: The family CSS files and messages file exist. Story phases can now run in parallel.

---

## Phase 3: User Story 1 – Checkbox and checkbox group (Priority: P1) 🎯 MVP

**Goal**: A standalone checkbox with an indeterminate state, and a `fieldset` checkbox group that submits under one name, keeps a DOM-ordered `string[]` model and is invalid while required and empty (R-144-1 to R-144-5).

**Independent Test**: The US1 tests pass on hosted CI: quickstart scenarios 1–5, 7, 11 and 12 for Checkbox, plus scenario 9 for the Checkbox family. Nothing from other stories is needed.

### Tests for User Story 1 ⚠️ (write first; they must fail against the current code)

- [ ] T007 [P] [US1] Write `PKG/src/tests/components/Checkbox/Checkbox.test.ts`, covering standalone `AtlasCheckbox`:
  - `v-model:checked` both ways, and `defaultChecked` read once (quickstart 1–2).
  - `value` defaults to `"on"`.
  - When the model is `"indeterminate"`: `el.indeterminate === true`, `el.checked === false`, `aria-checked="mixed"` and `data-state="indeterminate"`. A click moves it to `true`. `aria-checked` is absent in every other state (quickstart 4).
  - A soft-disabled click emits no `update:checked` and leaves `el.checked` equal to the model (quickstart 3).
  - The prop ORs with the field for `disabled`/`invalid`/`required`, and `aria-describedby` merges.
  - `form.reset()` brings back the native default and the model follows (quickstart 12).
- [ ] T008 [P] [US1] Extend `PKG/src/tests/components/Checkbox/CheckboxGroupRoot.test.ts` with:
  - `v-model` as a `string[]` in DOM order, regardless of click order, and `defaultValue` read once.
  - `FormData.getAll(name)` returns the checked values in DOM order (quickstart 7).
  - An item's `disabled`/`invalid` ORs with the group's (an item can't re-enable a disabled group).
  - Required and empty: `form.checkValidity() === false`, and the first _enabled_ box's `validationMessage` is the locale default, or `requiredMessage` when given. Other boxes have no custom validity. The root has `data-invalid`. Checking one box clears all of this (quickstart 5).
  - A soft-disabled toggle emits nothing and restores `checked`.
  - `data-orientation` defaults to `vertical`.
  - `AtlasCheckboxGroupLabel`, `Description` and `Message` throw a descriptive error outside the root (quickstart 11).
  - Reset (quickstart 12).
- [ ] T009 [P] [US1] Write `PKG/src/tests/components/Checkbox/Checkbox.a11y.test.ts`. It runs the accessibility helper from T001 over every documented Checkbox state: unchecked, checked, indeterminate, hard disabled, soft disabled, invalid, grouped, and group required and empty. It also asserts that a checkbox with no accessible name fails (quickstart 9, AC-144-6). **Blocked on T001.**

### Implementation for User Story 1

- [ ] T010 [US1] Update `PKG/src/components/Checkbox/context.ts` and `PKG/src/types/checkbox.ts` so the group item context carries a `useCollection` collection of member items in DOM order (data-model.md `CheckboxGroupContext.items`), plus merged `required` and soft-disabled state. Keep the provide/inject keys private (contracts/exports.md).
- [ ] T011 [US1] Update `PKG/src/components/Checkbox/Checkbox.vue`:
  - Render `aria-checked="mixed"` only for the indeterminate state, and set the `indeterminate` DOM property in a post-flush watcher (research R-3). See data-model.md `Checkbox.checked` and `Checkbox.defaultChecked`.
  - Inside a group, use the group's name (data-model.md `Checkbox.name`) and ignore `defaultChecked`/`"indeterminate"`.
  - Submit `value` (data-model.md `Checkbox.value`).
  - Replace the `props.x ?? group.x` merges with OR for `disabled`, `invalid` and `required` (data-model.md `FieldControlState.disabled`, `FieldControlState.invalid`, `FieldControlState.required`, research R-2).
  - Register with the group collection from T010.
  - While soft disabled (data-model.md `FieldControlState.softDisabled`), emit nothing and restore native `checked`, using the T004 findings.
- [ ] T012 [US1] Update `PKG/src/components/Checkbox/CheckboxGroupRoot.vue`:
  - Merge `id`/`aria-describedby` with the surrounding field through `useFieldControl` (research R-2), and OR `disabled`/`required`/`invalid` with the field.
  - Make `toggle` produce a DOM-ordered model (data-model.md `CheckboxGroupContext.model`, `CheckboxGroupContext.toggle`) and do nothing while soft disabled.
  - Put the custom validity on the first _enabled_ item from the collection and clear it on all others. Recompute when the model, collection or disabled state changes (data-model.md `CheckboxGroupContext.required`, `CheckboxGroupContext.requiredMessage`, research R-5).
  - Set `data-invalid` while required and empty. Keep `orientation` defaulting to `vertical` (data-model.md `CheckboxGroupContext.orientation`).
  - Apply `name` to every member (data-model.md `CheckboxGroupContext.name`).
- [ ] T013 [US1] In `PKG/src/components/Checkbox/CheckboxGroupLabel.vue`, `CheckboxGroupDescription.vue` and `CheckboxGroupMessage.vue`, make every part throw a descriptive error naming itself and `AtlasCheckboxGroupRoot` when there is no root (research R-8). Wire the part ids to the root's `aria-describedby` (data-model.md `CheckboxGroupContext.labelId` / `descriptionId` / `messageId`). The Label stays a `<legend>`, so it names the fieldset natively.
- [ ] T014 [US1] Add form-reset handling to `PKG/src/components/Checkbox/Checkbox.vue` and `PKG/src/components/Checkbox/CheckboxGroupRoot.vue` (research R-11). Show `defaultChecked`/`defaultValue` as the native `defaultChecked`. When the owning form fires `reset`, wait a microtask, read the native state back and emit it.
- [ ] T015 [US1] Adjust `PKG/src/components/Checkbox/checkbox.css` (from T005) for the `data-state="indeterminate"`, `data-invalid` and `data-disabled` selectors this story adds. Keep it inside `@layer components`.
- [ ] T016 [US1] Update `PKG/src/components/Checkbox/index.ts` to:
  - Export the props types `AtlasCheckboxProps`, `AtlasCheckboxGroupRootProps` and `AtlasCheckboxCheckedState` (`boolean | "indeterminate"`), as aliases of the types in `PKG/src/types/checkbox.ts`, each with JSDoc.
  - Remove the `injectCheckboxGroupRootContext` export, only if T002 found no consumers (contracts/exports.md).

**Checkpoint**: The US1 tests (T007, T008, and T009 if unblocked) pass on hosted CI.

---

## Phase 4: User Story 2 – Switch (Priority: P2)

**Goal**: A native checkbox with `role="switch"`, a boolean `v-model:checked` and an `on`/`off` state (R-144-6, R-144-1, R-144-2).

**Independent Test**: `Switch.test.ts` and `Switch.a11y.test.ts` pass on hosted CI (quickstart 1–3, 9 and 12 for Switch).

### Tests for User Story 2 ⚠️

- [ ] T017 [P] [US2] Write `PKG/src/tests/components/Switch/Switch.test.ts`, covering:
  - `role="switch"`, and `aria-checked` never present.
  - `data-state="on"`/`"off"`.
  - `v-model:checked` as a boolean, and `defaultChecked` read once.
  - `value` defaults to `"on"`, and `name` submits through `FormData`.
  - A soft-disabled click emits nothing and leaves `el.checked` equal to the model.
  - Field merge (OR) of `disabled`/`invalid`/`required` and `aria-describedby`.
  - `form.reset()` restores the default and the model follows.
- [ ] T018 [P] [US2] Write `PKG/src/tests/components/Switch/Switch.a11y.test.ts`, covering on, off, hard disabled, soft disabled and invalid, named by `aria-label`, a wrapping `<label>` or a field label. A switch with no name must fail. **Blocked on T001.**

### Implementation for User Story 2

- [ ] T019 [US2] Update `PKG/src/components/Switch/Switch.vue`:
  - Set `data-state` to `on`/`off` (data-model.md `Switch.checked`).
  - Never render `aria-checked`.
  - Submit `name` and `value` (data-model.md `Switch.name`, `Switch.value`).
  - OR the prop with the field (data-model.md `FieldControlState.disabled`, `FieldControlState.invalid`, `FieldControlState.required`).
  - While soft disabled (data-model.md `FieldControlState.softDisabled`), emit nothing and restore native `checked`.
  - Add reset handling as in T014 (research R-11).
- [ ] T020 [P] [US2] Update `PKG/src/components/Switch/switch.css` so any `[data-state=checked|unchecked]` selectors become `[data-state=on|off]`.
- [ ] T021 [US2] Export an `AtlasSwitchProps` type alias of `SwitchProps` (from `PKG/src/types/switch.ts`), with JSDoc, from `PKG/src/components/Switch/index.ts`.

**Checkpoint**: The US2 tests pass on hosted CI, independently of US1.

---

## Phase 5: User Story 3 – RadioGroup (Priority: P3)

**Goal**: A `fieldset` radio group with a string `v-model`, native submission, and arrow keys that move between items and select them, skipping hard- and soft-disabled items (R-144-7, R-144-1, R-144-2).

**Independent Test**: `RadioGroup.test.ts` and `RadioGroup.a11y.test.ts` pass on hosted CI (quickstart 1–3, 6, 8, 9, 11 and 12 for RadioGroup).

### Tests for User Story 3 ⚠️

- [ ] T022 [P] [US3] Write `PKG/src/tests/components/RadioGroup/RadioGroup.test.ts`, covering:
  - `v-model` (string) and `defaultValue` read once.
  - `FormData.get(name)` equals the selection (quickstart 8).
  - Arrow keys on A, B (disabled), C (soft disabled), D: from A, `ArrowDown` focuses and selects D, then wraps to A, and `ArrowUp` from A selects D. `ArrowRight`/`ArrowLeft` behave the same in LTR and are swapped under `dir="rtl"`. In a soft-disabled group, arrows move focus only (quickstart 6).
  - A soft-disabled item click emits nothing, the item that holds the model value stays checked, and the clicked one is cleared.
  - `required` puts native `required` on items.
  - The root has no `role` or `aria-orientation` attribute, and `data-orientation` is present.
  - `AtlasRadioGroupItem`, `Label`, `Description` and `Message` throw outside the root (quickstart 11).
  - Reset (quickstart 12).
- [ ] T023 [P] [US3] Check that `AtlasRadioGroupItem` without `value` fails type-checking. Add a `// @ts-expect-error` case in `PKG/src/tests/components/RadioGroup/RadioGroup.types.test.ts`.
- [ ] T024 [P] [US3] Write `PKG/src/tests/components/RadioGroup/RadioGroup.a11y.test.ts`, covering unselected, selected, a hard-disabled item, a soft-disabled item, a disabled group, invalid and required. An unnamed item must fail. **Blocked on T001.**

### Implementation for User Story 3

- [ ] T025 [US3] Update `PKG/src/components/RadioGroup/context.ts` and `PKG/src/types/radio-group.ts` so the context exposes `select(value)` (blocked when soft disabled), the merged `disabled`/`required`/`invalid`, and collection items that record both `disabled` and `softDisabled` (data-model.md `RadioGroupContext.items`, `RadioGroupContext.select`, `RadioGroupContext.disabled` / `required` / `invalid`).
- [ ] T026 [US3] Update `PKG/src/components/RadioGroup/RadioGroupRoot.vue`:
  - Remove `role="radiogroup"` and `aria-orientation`, and keep `data-orientation` (data-model.md `RadioGroupContext.orientation`, research R-7).
  - Merge with the surrounding field through `useFieldControl` (research R-2).
  - Provide `name` (data-model.md `RadioGroupContext.name`) and the `v-model` (data-model.md `RadioGroupContext.model`).
  - Add a `keydown` handler: `ArrowDown`/`ArrowRight` go to the next item and `ArrowUp`/`ArrowLeft` to the previous one, with left and right swapped when the computed direction is `rtl`. It calls `preventDefault`, skips hard- and soft-disabled items, wraps around, then focuses and selects the target. In a soft-disabled group it only focuses.
- [ ] T027 [US3] Update `PKG/src/components/RadioGroup/RadioGroupItem.vue`:
  - Require `value` (data-model.md `RadioGroupItem.value`).
  - OR the item's `disabled` with the group's (data-model.md `RadioGroupItem.disabled`, `FieldControlState.disabled`).
  - Register `softDisabled` in the collection (data-model.md `FieldControlState.softDisabled`).
  - Replace the hand-written `nextTick` restore with `restoreNativeChecked`, aimed at the item that holds the model value (research R-1).
  - Keep the class `atlas-radio-group-item` (open discrepancy 2).
  - Add reset handling as in T014 (research R-11).
- [ ] T028 [US3] In `PKG/src/components/RadioGroup/RadioGroupLabel.vue`, `RadioGroupDescription.vue` and `RadioGroupMessage.vue`, make the parts (and the item, through the context injection) throw a descriptive error naming the part and `AtlasRadioGroupRoot` when there is no root (research R-8).
- [ ] T029 [P] [US3] Update `PKG/src/components/RadioGroup/radio-group.css` for any selectors that relied on `role="radiogroup"` or `aria-orientation` (use `data-orientation` instead).
- [ ] T030 [US3] Update `PKG/src/components/RadioGroup/index.ts` to:
  - Export `AtlasRadioGroupRootProps` and `AtlasRadioGroupItemProps` type aliases, with JSDoc.
  - Remove the `injectRadioGroupRootContext` export, only if T002 found no consumers.

**Checkpoint**: The US3 tests pass on hosted CI, independently of US1 and US2.

---

## Phase 6: User Story 4 – Select (Priority: P4)

**Goal**: A native `select` with options from data and slots, a hidden placeholder and a string `v-model` that always matches the DOM (R-144-8, R-144-1, R-144-2).

**Independent Test**: `Select.test.ts` and `Select.a11y.test.ts` pass on hosted CI (quickstart 1–3, 8–10 and 12 for Select).

### Tests for User Story 4 ⚠️

- [ ] T031 [P] [US4] Write `PKG/src/tests/components/Select/Select.test.ts`, covering:
  - `v-model` and `defaultValue` read once.
  - Render order: placeholder, then `options`, then the slot (`AtlasSelectOption`/`AtlasSelectGroup` give `option`/`optgroup`). Both `options` and the slot appear when both are given.
  - The placeholder is `value=""`, `disabled`, `hidden` and selected while the model is empty, and `data-placeholder` is present. With `required`, the form is invalid until a real option is chosen (quickstart 10).
  - With slot-only options and an initial model, `el.value` equals the model after mount.
  - A soft-disabled change emits nothing, leaves `el.value` equal to the model (or `""`), and sets `aria-disabled="true"`.
  - `FormData.get(name)` (quickstart 8).
  - Field merge.
  - Reset (quickstart 12).
- [ ] T032 [P] [US4] Write `PKG/src/tests/components/Select/Select.a11y.test.ts`, covering empty with a placeholder, selected, a disabled option or optgroup, hard disabled, soft disabled, invalid and required. An unnamed select must fail. **Blocked on T001.**

### Implementation for User Story 4

- [ ] T033 [US4] Update `PKG/src/components/Select/Select.vue`:
  - Render `options` and _then_ the default slot, not `options` as the slot fallback (data-model.md `Select.options`, `SelectOptionData.value`, `SelectOptionData.label`, `SelectOptionData.disabled`).
  - Render the placeholder as the first option, selected while the model is `undefined` or `""` (data-model.md `Select.placeholder`).
  - Set `el.value` from the model in a post-flush hook after mount and after every update (data-model.md `Select.model`, research R-10).
  - Pass `name` through (data-model.md `Select.name`).
  - OR the prop with the field.
  - While soft disabled (data-model.md `FieldControlState.softDisabled`), emit nothing, call `restoreNativeValue` and set `aria-disabled="true"`.
  - Add reset handling with `defaultSelected` on the matching option (research R-11).
  - Keep the existing `data-filled` attribute unless the owner asks to remove it.
- [ ] T034 [P] [US4] Make `value` required on `PKG/src/components/Select/SelectOption.vue` (data-model.md `SelectOption.value`) and `label` required on `PKG/src/components/Select/SelectGroup.vue` (data-model.md `SelectGroup.label`), both with optional `disabled`. Update `PKG/src/types/select.ts` to match.
- [ ] T035 [P] [US4] Update `PKG/src/components/Select/select.css` for the `data-placeholder`, `data-invalid` and `data-disabled` states.
- [ ] T036 [US4] Export `AtlasSelectProps`, `AtlasSelectOptionProps`, `AtlasSelectGroupProps` and `AtlasSelectOptionData` type aliases, with JSDoc, from `PKG/src/components/Select/index.ts`.

**Checkpoint**: All four stories pass on hosted CI.

---

## Phase 7: Polish and cross-cutting concerns

- [ ] T037 [P] Update `docs/components/Checkbox.md` for indeterminate and `aria-checked`, DOM-ordered group values, the required behaviour and reset.
- [ ] T038 [P] Update `docs/components/Switch.md`, including a **breaking-change note**: `data-state` is now `on`/`off`.
- [ ] T039 [P] Update `docs/components/RadioGroup.md` for arrow keys, RTL, skipping disabled items, and the removal of `role="radiogroup"` and `aria-orientation`.
- [ ] T040 [P] Update `docs/components/Select.md` for render order, the placeholder, the slot plus `options`, and reset.
- [ ] T041 Check across `PKG/src/components/{Checkbox,Switch,RadioGroup,Select}/` that:
  - Every public export has JSDoc.
  - There's no `any` and no `../` imports (`domain-imports`).
  - No provide/inject key is exported.
  - `PKG/src/index.ts` still re-exports all four families through `src/components/index.ts` (contracts/exports.md).
- [ ] T042 Push the task branch and validate on **GitHub-hosted Actions only**. Run every check in `PKG/AGENTS.md` "Build and test", including both bundle-size tests (never raise a cap; report the exact bytes if one is exceeded), and quickstart.md scenarios 1–12. If hosted Actions is unavailable, queue or escalate per T003. Record the head SHA and every result in the PR body.
- [ ] T043 Wait for CodeRabbit's automatic review of the current head and answer every finding. This task gives no merge authority: merging needs an explicit owner authorisation and all gates.

---

## Dependencies and execution order

### Phase dependencies

- **Setup (T001–T004)**: No dependencies. T001 blocks only the a11y tests. T002 blocks only T016 and T030. T003 blocks T042. T004 informs every implementation task.
- **Foundational (T005–T006)**: After Setup. Blocks all story phases. T005 owns the shared `atlas-vue.css` edit, so story CSS tasks never touch that file.
- **US1–US4 (Phases 3–6)**: Each starts once Phase 2 is done. They don't depend on each other: each story edits only its own family folder, its own types file and its own test folder.
- **Polish (T037–T043)**: Docs tasks follow their story. T041–T043 follow all the stories.

### Within each story

Tests come first and must fail. Then context and types, then the components, then CSS, then the index exports. Tasks without [P] in the same story touch the same or dependent files, so run them in order: T010 → T011 → T012 → T013 → T014 → T016 · T019 → T021 · T025 → T026 → T027 → T028 → T030 · T033 → T036.

### Story completion order

Phase 2 ─┬─ US1 (P1, MVP) ─┐
├─ US2 (P2) ──────┤
├─ US3 (P3) ──────┼─ Polish
└─ US4 (P4) ──────┘

---

## Parallel examples

```text
# Setup
Task: T002 inventory of inject* consumers
Task: T003 hosted-CI confirmation or escalation
Task: T004 composable semantics read-through

# US1 tests together
Task: T007 Checkbox.test.ts
Task: T008 CheckboxGroupRoot.test.ts
Task: T009 Checkbox.a11y.test.ts (if T001 passed)

# After Phase 2, one worker per family
Task: US1 (T007–T016)   Task: US2 (T017–T021)
Task: US3 (T022–T030)   Task: US4 (T031–T036)

# Docs together
Task: T037  Task: T038  Task: T039  Task: T040
```

---

## Implementation strategy

### MVP first (User Story 1)

1. Phase 1: settle the a11y helper, the context-export consumers and hosted CI. Escalate any blocker.
2. Phase 2: split the CSS and add the messages file.
3. Phase 3 (US1): validate on hosted CI. **Stop and review.** The checkbox group covers the hardest shared rules: DOM order, the constraint API and restore-on-block.

### Incremental delivery

US2 (smallest), then US3 (keyboard), then US4. Each one is validated on hosted CI as its own increment, and the docs are updated in the same PR (`PKG/AGENTS.md`).

### Handoff

When a Captain gives a story to a worker, follow the root `AGENTS.md`. Pin the task branch to a commit. Pass that SHA and `agents/worker.md` in the brief, along with this file and the feature directory. The worker must read the contract before starting.

---

## Notes

- data-model.md is the canonical source for every field cited above. Tasks cite it rather than restating it.
- [P] means a different file with no incomplete dependency. The family folders don't overlap, so stories can run in parallel after Phase 2.
- No task runs builds, tests or checks outside GitHub-hosted Actions.
