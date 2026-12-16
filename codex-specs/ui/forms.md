# Forms and inputs

[UI library](README.md) / Forms and inputs

A keyboard user should be able to find an invalid field, understand the error and resubmit once. Verify the resulting native form data as well as what appears on screen.

[Form and Field](#form-and-field) · [Text inputs](#text-inputs) · [Checkbox, Switch, RadioGroup and Select](#checkbox-switch-radiogroup-and-select) · [File upload](#file-upload)

## Form and Field

Form submission must preserve native defaults when no handler exists and track asynchronous handlers to settlement.

- `AtlasForm` must render a `form` by default and be a busy scope (`busy`, `announce` default on, `busyLabel`, `doneLabel`, `showDelay`, `minDuration`) and a disabled scope (`disabled`).
- With an `onSubmit` handler, the form must prevent navigation, call `onSubmit(event, formData)` and track a returned promise. Without one, native submission must proceed.
- While `busy`, blocked by a parent scope, or `disabled`, the form must refuse to submit.
- The form's default slot must receive `{ busy, blocked, track }`. `useForm()` must give descendants the same, plus `disabled`.
- `AtlasFieldRoot` must take `controlId`, `disabled`, `invalid` and `required`, generate a control id when none is given, and provide them to its parts and control.
- `AtlasFieldLabel` (default `label`, `for` the control), `AtlasFieldDescription` and `AtlasFieldMessage` (default `p`) must register their ids only while they render text, so `aria-describedby` never points to an empty or missing element.
- `useFieldControl(props)` must return the control's `id`, `aria-describedby` (the control's own value first, then description, then message), `aria-invalid` and `required`, and the merged `disabled`, with the control's own props winning over the field's.
- `AtlasField` must compose the parts from `label`, `description` and `message` props, with same-named slots overriding them and the default slot holding the control.

**Acceptance checks**

- A submit handler returning a promise sets busy. A second submit while busy is ignored.
- Without a handler the native submit event is not prevented.
- A field's control is labelled by its label and described by description then message. An empty message is not referenced.
- `disabled` on a form disables every control inside. A control with `disabled: false` stays enabled.
- Accessibility checks pass for valid, invalid, required and disabled fields.
- When the only tracked submit promise rejects, local busy state clears without treating rejection as a successful submission.

## Text inputs

Inputs must expose validation state to assistive technologies and prevent edits while blocked.

- Every input must take `id`, `disabled`, `invalid`, `required` and `aria-describedby`, and merge them with the surrounding field through `useFieldControl`.
- `AtlasInput` and `AtlasInputTextarea` must support `v-model` and `defaultValue` (read once at setup). Without `v-model` the value must be owned by the element.
- `AtlasInputDate` and `AtlasInputTime` must render native `type="date"` and `type="time"` and add `name`, `min`, `max` and `step`. Values must be the native ISO strings (`YYYY-MM-DD`, `HH:MM`).
- `invalid` must set `aria-invalid="true"` and `data-invalid`.
- Inputs must follow soft (busy) and hard disabled state through `useDisabledControl`. A busy input keeps focus and its value but ignores typing and paste.
- Inputs must declare no emits and no named slots. Native events and attributes fall through.

**Acceptance checks**

- `v-model` and `defaultValue` both work and `defaultValue` is read once.
- Inside a field the input gets the field's id, description and invalid state.
- A busy input ignores typing and keeps its value in `FormData`.
- Accessibility checks pass for default, invalid, required and disabled states.
- When an invalid input becomes busy and the user types, the value stays unchanged and the invalid state remains exposed.

## Checkbox, Switch, RadioGroup and Select

Choice controls must keep native values, accessible state and submitted values consistent.

- Every control must take `id`, `disabled`, `invalid`, `required` and `aria-describedby`, merge them with the surrounding field, and follow hard and soft disabled state.
- When soft disabled blocks a change, the control must restore the native `checked` or `value` so the element matches the model.
- `AtlasCheckbox` must take `name`, `value` (default `on`) and `defaultChecked` (`true`, `false` or `"indeterminate"`, read once) and support `v-model:checked`. Indeterminate must set the native `indeterminate` property and `aria-checked="mixed"`.
- The checkbox group (`AtlasCheckboxGroupRoot`, `Label`, `Description`, `Message`) must render a `fieldset` with `legend`, take `name`, `disabled`, `required`, `invalid`, `orientation` (default `vertical`), `requiredMessage` and `defaultValue` (string array), support `v-model` (string array) and submit checked values under the group's `name`.
- A required checkbox group must be invalid until one box is checked, using the native constraint API with `requiredMessage` (locale key `checkbox.requiredMessage`).
- `AtlasSwitch` must render a checkbox with `role="switch"`, take `name`, `value` and `defaultChecked` (read once), and support `v-model:checked` as a boolean.
- `AtlasRadioGroupRoot` must render a `fieldset`, take `name`, `disabled`, `required`, `invalid`, `orientation` and `defaultValue`, and support `v-model` (string). `AtlasRadioGroupItem` must require `value`. Arrow keys must move between enabled items in DOM order and select them.
- `AtlasSelect` must render a native `select`, take `name`, `placeholder`, `defaultValue` and `options` (`{ value, label, disabled? }[]`), and support `v-model`. `AtlasSelectOption` and `AtlasSelectGroup` must render `option` and `optgroup` for slot-built lists. A placeholder must be a disabled, hidden first option.

**Acceptance checks**

- Each control works with `v-model` and its uncontrolled default.
- A blocked click leaves native `checked` or `value` equal to the model.
- Indeterminate sets `aria-checked="mixed"`. A required empty checkbox group is invalid.
- Arrow keys move and select inside a radio group and skip disabled items.
- Group values appear in `FormData` under the group's `name`.
- Accessibility checks pass for every documented state of the four families.
- When a user attempts to toggle a blocked checkbox, neither the native checked value nor the bound selection changes.

## File upload

File selection must reject invalid candidates before updating the model and respect single or multiple mode.

- `AtlasFileUploadRoot` must take `v-model` (`File[]`, default `[]`), `accept`, `multiple` (default false), `maxSize` (bytes per file), `maxFiles`, `name`, `id`, `aria-describedby`, `disabled`, `invalid` and `required`, and render a hidden native file input kept in sync with the model.
- `accept` must match extensions (`.pdf`), MIME types (`image/png`) and wildcards (`image/*`), case-insensitively.
- Files that break `accept`, `maxSize` or `maxFiles` must not enter the model and must be emitted once as `reject` with `{ file, reason }[]`, where reason is `type`, `size` or `count`.
- Without `multiple`, an accepted selection must replace the current file. With `multiple`, it must append.
- `AtlasFileUploadTrigger` (default `button`) must open the picker. `AtlasFileUploadDropzone` (default `div`) must open the picker on click, Enter or Space, accept dropped files and set `data-dragging` while a drag is over it.
- `AtlasFileUploadList` (default `ul`) must expose `files` to its slot or render one `AtlasFileUploadItem` per file. `AtlasFileUploadItem` (default `li`) must require `file`, expose `{ file, remove }`, and by default show the file name and its formatted size. A remove control is the app's choice, built in the item slot with `remove`.
- Disabled and busy state must block picking, dropping and removing.
- The Root must not support `asChild`, because it also renders the native input.

**Acceptance checks**

- Files over `maxSize`, of a wrong type, or over `maxFiles` are emitted in one `reject` with the right reasons and kept out of the model.
- Single mode replaces, multiple mode appends, and the native input's files match the model.
- The drop zone opens the picker on Enter and Space and accepts a drop.
- Remove takes a file out of the model. Disabled blocks pick, drop and remove.
- Accessibility checks pass for empty, with-files, invalid and disabled states.
- When one otherwise valid file is exactly maxSize bytes and a second exceeds it by one byte, the first passes the size check and the second appears once in the rejection list.
