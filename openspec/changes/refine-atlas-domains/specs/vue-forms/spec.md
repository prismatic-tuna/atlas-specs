# Spec Delta

## MODIFIED Requirements

### Requirement: Form and Field

Form submission MUST preserve native defaults when no handler exists and track asynchronous handlers to settlement.

The local rules R-142-1 through R-142-8 apply.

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

#### Scenario: Rejected submit

- **WHEN** the only tracked submit promise rejects
- **THEN** local busy state clears without treating rejection as a successful submission.

### Requirement: Text inputs

Inputs MUST expose validation state to assistive technologies and prevent edits while blocked.

The local rules R-143-1 through R-143-6 apply.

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

#### Scenario: Invalid and busy

- **WHEN** an invalid input becomes busy and the user types
- **THEN** the value stays unchanged and the invalid state remains exposed.

### Requirement: Choice controls: Checkbox, Switch, RadioGroup, Select

Choice controls MUST keep native values, accessible state and submitted values consistent.

The local rules R-144-1 through R-144-8 apply.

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

#### Scenario: Blocked change

- **WHEN** a user attempts to toggle a blocked checkbox
- **THEN** neither the native checked value nor the bound selection changes.

### Requirement: File upload

File selection MUST reject invalid candidates before updating the model and respect single or multiple mode.

The local rules R-145-1 through R-145-8 apply.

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

#### Scenario: Exact byte limit

- **WHEN** one otherwise valid file is exactly maxSize bytes and a second exceeds it by one byte
- **THEN** the first passes the size check and the second appears once in the rejection list.
