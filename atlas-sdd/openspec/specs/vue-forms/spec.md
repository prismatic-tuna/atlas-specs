# Vue Forms Specification

## Purpose

Preserve native form behavior, validation and accessible value entry.

## Contract

### Rules 142

**Form and Field** · [Acceptance](#requirement-142-form-and-field)

**Scope** — `src/components/Form/`: `AtlasForm`, `useForm`; `src/components/Field/`: `AtlasFieldRoot`, `AtlasFieldLabel`, `AtlasFieldDescription`, `AtlasFieldMessage`, `AtlasField`, `useFieldControl`; each family exported from the root entry

**Prerequisites** — The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `createContext` and `useAtlasId` from `@atlas-vue/composables`; `AtlasBusyScope`, `useBusyScope` and `provideDisabledScope` exported by the Busy family

- **R-142-1** `AtlasForm` MUST render a `form` by default and be a busy scope (`busy`, `announce` default on, `busyLabel`, `doneLabel`, `showDelay`, `minDuration`) and a disabled scope (`disabled`).
- **R-142-2** With an `onSubmit` handler, the form MUST prevent navigation, call `onSubmit(event, formData)` and track a returned promise. Without one, native submission MUST proceed.
- **R-142-3** While `busy`, blocked by a parent scope, or `disabled`, the form MUST refuse to submit.
- **R-142-4** The form's default slot MUST receive `{ busy, blocked, track }`. `useForm()` MUST give descendants the same, plus `disabled`.
- **R-142-5** `AtlasFieldRoot` MUST take `controlId`, `disabled`, `invalid` and `required`, generate a control id when none is given, and provide them to its parts and control.
- **R-142-6** `AtlasFieldLabel` (default `label`, `for` the control), `AtlasFieldDescription` and `AtlasFieldMessage` (default `p`) MUST register their ids only while they render text, so `aria-describedby` never points to an empty or missing element.
- **R-142-7** `useFieldControl(props)` MUST return the control's `id`, `aria-describedby` (the control's own value first, then description, then message), `aria-invalid` and `required`, and the merged `disabled`, with the control's own props winning over the field's.
- **R-142-8** `AtlasField` MUST compose the parts from `label`, `description` and `message` props, with same-named slots overriding them and the default slot holding the control.

### Rules 143

**Text inputs** · [Acceptance](#requirement-143-text-inputs)

**Scope** — `src/components/Input/`: `AtlasInput`, `AtlasInputTextarea`, `AtlasInputDate`, `AtlasInputTime`; each family exported from the root entry

**Prerequisites** — The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `useControllable` from `@atlas-vue/composables`; `useFieldControl` exported by the Field family; `useDisabledControl` exported by the Busy family

- **R-143-1** Every input MUST take `id`, `disabled`, `invalid`, `required` and `aria-describedby`, and merge them with the surrounding field through `useFieldControl`.
- **R-143-2** `AtlasInput` and `AtlasInputTextarea` MUST support `v-model` and `defaultValue` (read once at setup). Without `v-model` the value MUST be owned by the element.
- **R-143-3** `AtlasInputDate` and `AtlasInputTime` MUST render native `type="date"` and `type="time"` and add `name`, `min`, `max` and `step`. Values MUST be the native ISO strings (`YYYY-MM-DD`, `HH:MM`).
- **R-143-4** `invalid` MUST set `aria-invalid="true"` and `data-invalid`.
- **R-143-5** Inputs MUST follow soft (busy) and hard disabled state through `useDisabledControl`: a busy input keeps focus and its value but ignores typing and paste.
- **R-143-6** Inputs MUST declare no emits and no named slots; native events and attributes fall through.

### Rules 144

**Choice controls: Checkbox, Switch, RadioGroup, Select** · [Acceptance](#requirement-144-choice-controls)

**Scope** — `src/components/Checkbox/`: `AtlasCheckbox`, `AtlasCheckboxGroupRoot`, `AtlasCheckboxGroupLabel`, `AtlasCheckboxGroupDescription`, `AtlasCheckboxGroupMessage`; `src/components/Switch/`: `AtlasSwitch`; `src/components/RadioGroup/`: `AtlasRadioGroupRoot`, `AtlasRadioGroupItem`, `AtlasRadioGroupLabel`, `AtlasRadioGroupDescription`, `AtlasRadioGroupMessage`; `src/components/Select/`: `AtlasSelect`, `AtlasSelectOption`, `AtlasSelectGroup`; each family exported from the root entry

**Prerequisites** — The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `useControllable`, `useCollection`, `restoreNativeChecked` and `restoreNativeValue` from `@atlas-vue/composables`; `useFieldControl` exported by the Field family; `useDisabledControl` exported by the Busy family

- **R-144-1** Every control MUST take `id`, `disabled`, `invalid`, `required` and `aria-describedby`, merge them with the surrounding field, and follow hard and soft disabled state.
- **R-144-2** When soft disabled blocks a change, the control MUST restore the native `checked` or `value` so the element matches the model.
- **R-144-3** `AtlasCheckbox` MUST take `name`, `value` (default `on`) and `defaultChecked` (`true`, `false` or `"indeterminate"`, read once) and support `v-model:checked`. Indeterminate MUST set the native `indeterminate` property and `aria-checked="mixed"`.
- **R-144-4** The checkbox group (`AtlasCheckboxGroupRoot`, `Label`, `Description`, `Message`) MUST render a `fieldset` with `legend`, take `name`, `disabled`, `required`, `invalid`, `orientation` (default `vertical`), `requiredMessage` and `defaultValue` (string array), support `v-model` (string array) and submit checked values under the group's `name`.
- **R-144-5** A required checkbox group MUST be invalid until one box is checked, using the native constraint API with `requiredMessage` (locale key `checkbox.requiredMessage`).
- **R-144-6** `AtlasSwitch` MUST render a checkbox with `role="switch"`, take `name`, `value` and `defaultChecked` (read once), and support `v-model:checked` as a boolean.
- **R-144-7** `AtlasRadioGroupRoot` MUST render a `fieldset`, take `name`, `disabled`, `required`, `invalid`, `orientation` and `defaultValue`, and support `v-model` (string). `AtlasRadioGroupItem` MUST require `value`. Arrow keys MUST move between enabled items in DOM order and select them.
- **R-144-8** `AtlasSelect` MUST render a native `select`, take `name`, `placeholder`, `defaultValue` and `options` (`{ value, label, disabled? }[]`), and support `v-model`. `AtlasSelectOption` and `AtlasSelectGroup` MUST render `option` and `optgroup` for slot-built lists. A placeholder MUST be a disabled, hidden first option.

### Rules 145

**File upload** · [Acceptance](#requirement-145-file-upload)

**Scope** — `src/components/FileUpload/`: `AtlasFileUploadRoot`, `AtlasFileUploadTrigger`, `AtlasFileUploadDropzone`, `AtlasFileUploadList`, `AtlasFileUploadItem`; each family exported from the root entry

**Prerequisites** — The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `useFieldControl` exported by the Field family; `useDisabledControl` exported by the Busy family

- **R-145-1** `AtlasFileUploadRoot` MUST take `v-model` (`File[]`, default `[]`), `accept`, `multiple` (default false), `maxSize` (bytes per file), `maxFiles`, `name`, `id`, `aria-describedby`, `disabled`, `invalid` and `required`, and render a hidden native file input kept in sync with the model.
- **R-145-2** `accept` MUST match extensions (`.pdf`), MIME types (`image/png`) and wildcards (`image/*`), case-insensitively.
- **R-145-3** Files that break `accept`, `maxSize` or `maxFiles` MUST NOT enter the model and MUST be emitted once as `reject` with `{ file, reason }[]`, where reason is `type`, `size` or `count`.
- **R-145-4** Without `multiple`, an accepted selection MUST replace the current file; with `multiple`, it MUST append.
- **R-145-5** `AtlasFileUploadTrigger` (default `button`) MUST open the picker. `AtlasFileUploadDropzone` (default `div`) MUST open the picker on click, Enter or Space, accept dropped files and set `data-dragging` while a drag is over it.
- **R-145-6** `AtlasFileUploadList` (default `ul`) MUST expose `files` to its slot or render one `AtlasFileUploadItem` per file. `AtlasFileUploadItem` (default `li`) MUST require `file`, expose `{ file, remove }`, and by default show the file name and its formatted size. A remove control is the app's choice, built in the item slot with `remove`.
- **R-145-7** Disabled and busy state MUST block picking, dropping and removing.
- **R-145-8** The Root MUST NOT support `asChild`, because it also renders the native input.

## Requirements

### Requirement: 142 Form and Field

Form submission MUST preserve native defaults when no handler exists and track asynchronous handlers to settlement.

Apply [the Form and Field rules](#rules-142).

#### Scenario: AC-142-1 — A submit handler returns a promise

- **WHEN** a submit handler returns a promise
- **THEN** A submit handler returning a promise sets busy; a second submit while busy is ignored.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-142-2 — A form has no submit handler

- **WHEN** a form has no submit handler
- **THEN** Without a handler the native submit event is not prevented.

_Verification_ — component tests

#### Scenario: AC-142-3 — A control joins a field

- **WHEN** a control joins a field
- **THEN** A field's control is labelled by its label and described by description then message; an empty message is not referenced.

_Verification_ — component tests

#### Scenario: AC-142-4 — The form is disabled

- **WHEN** the form is disabled
- **THEN** `disabled` on a form disables every control inside; a control with `disabled: false` stays enabled.

_Verification_ — component tests

#### Scenario: AC-142-5 — Form states undergo accessibility review

- **WHEN** form states undergo accessibility review
- **THEN** Accessibility checks pass for valid, invalid, required and disabled fields.

_Verification_ — component tests with accessibility checks

#### Scenario: EX-142-1 — Rejected submit

- **WHEN** the only tracked submit promise rejects
- **THEN** local busy state clears without treating rejection as a successful submission.

### Requirement: 143 Text inputs

Inputs MUST expose validation state to assistive technologies and prevent edits while blocked.

Apply [the Text inputs rules](#rules-143).

#### Scenario: AC-143-1 — Inputs use controlled and default values

- **WHEN** inputs use controlled and default values
- **THEN** `v-model` and `defaultValue` both work and `defaultValue` is read once.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-143-2 — An input joins a field

- **WHEN** an input joins a field
- **THEN** Inside a field the input gets the field's id, description and invalid state.

_Verification_ — component tests

#### Scenario: AC-143-3 — A user edits a busy input

- **WHEN** a user edits a busy input
- **THEN** A busy input ignores typing and keeps its value in `FormData`.

_Verification_ — component tests

#### Scenario: AC-143-4 — Input states undergo accessibility review

- **WHEN** input states undergo accessibility review
- **THEN** Accessibility checks pass for default, invalid, required and disabled states.

_Verification_ — component tests with accessibility checks

#### Scenario: EX-143-1 — Invalid and busy

- **WHEN** an invalid input becomes busy and the user types
- **THEN** the value stays unchanged and the invalid state remains exposed.

### Requirement: 144 Choice controls

Choice controls MUST keep native values, accessible state and submitted values consistent.

Apply [the Choice controls: Checkbox, Switch, RadioGroup, Select rules](#rules-144).

#### Scenario: AC-144-1 — A control changes value

- **WHEN** a control changes value
- **THEN** Each control works with `v-model` and its uncontrolled default.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-144-2 — A blocked control is clicked

- **WHEN** a blocked control is clicked
- **THEN** A blocked click leaves native `checked` or `value` equal to the model.

_Verification_ — component tests

#### Scenario: AC-144-3 — A checkbox is indeterminate

- **WHEN** a checkbox is indeterminate
- **THEN** Indeterminate sets `aria-checked="mixed"`; a required empty checkbox group is invalid.

_Verification_ — component tests

#### Scenario: AC-144-4 — Arrow keys move within a group

- **WHEN** arrow keys move within a group
- **THEN** Arrow keys move and select inside a radio group and skip disabled items.

_Verification_ — component tests

#### Scenario: AC-144-5 — A group is submitted

- **WHEN** a group is submitted
- **THEN** Group values appear in `FormData` under the group's `name`.

_Verification_ — component tests

#### Scenario: AC-144-6 — Choice controls undergo accessibility review

- **WHEN** choice controls undergo accessibility review
- **THEN** Accessibility checks pass for every documented state of the four families.

_Verification_ — component tests with accessibility checks

#### Scenario: EX-144-1 — Blocked change

- **WHEN** a user attempts to toggle a blocked checkbox
- **THEN** neither the native checked value nor the bound selection changes.

### Requirement: 145 File upload

File selection MUST reject invalid candidates before updating the model and respect single or multiple mode.

Apply [the File upload rules](#rules-145).

#### Scenario: AC-145-1 — A user supplies invalid files

- **WHEN** a user supplies invalid files
- **THEN** Files over `maxSize`, of a wrong type, or over `maxFiles` are emitted in one `reject` with the right reasons and kept out of the model.

_Verification_ — `npm run test` in `packages/libs/atlas-vue/`

#### Scenario: AC-145-2 — A selection follows an earlier one

- **WHEN** a selection follows an earlier one
- **THEN** Single mode replaces, multiple mode appends, and the native input's files match the model.

_Verification_ — component tests

#### Scenario: AC-145-3 — A user activates the drop zone

- **WHEN** a user activates the drop zone
- **THEN** The drop zone opens the picker on Enter and Space and accepts a drop.

_Verification_ — component tests

#### Scenario: AC-145-4 — A file is removed

- **WHEN** a file is removed
- **THEN** Remove takes a file out of the model; disabled blocks pick, drop and remove.

_Verification_ — component tests

#### Scenario: AC-145-5 — Upload states undergo accessibility review

- **WHEN** upload states undergo accessibility review
- **THEN** Accessibility checks pass for empty, with-files, invalid and disabled states.

_Verification_ — component tests with accessibility checks

#### Scenario: EX-145-1 — Exact byte limit

- **WHEN** one otherwise valid file is exactly maxSize bytes and a second exceeds it by one byte
- **THEN** the first passes the size check and the second appears once in the rejection list.
