# Data Model: atlas-vue choice controls

There is no persistent storage. The "entities" are component models, private
group contexts and the native element state they mirror. **Invariant (all
controls)**: after any event settles, native `checked`/`value` equals the model
(R-144-2).

## Shared: FieldControlState

Merged result of a control's props + surrounding field (+ group root, for items).

| Field             | Type                  | Rule                                                                                    |
| ----------------- | --------------------- | --------------------------------------------------------------------------------------- |
| `id`              | `string`              | Own prop, else the field-provided id, else generated                                    |
| `disabled`        | `boolean`             | Hard disabled: OR of the prop, field and group values → native `disabled`               |
| `softDisabled`    | `boolean`             | From `useDisabledControl` (busy) → `aria-disabled="true"`, blocks changes               |
| `invalid`         | `boolean`             | OR of the prop, field and group values → `aria-invalid="true"`, `data-invalid`          |
| `required`        | `boolean`             | OR of the prop, field and group values                                                  |
| `ariaDescribedby` | `string \| undefined` | Space-joined, de-duplicated ids from the prop + field (+ group description/message ids) |

## Checkbox (standalone)

| Field             | Type                         | Default               | Notes                                                  |
| ----------------- | ---------------------------- | --------------------- | ------------------------------------------------------ |
| `checked` (model) | `boolean \| "indeterminate"` | from `defaultChecked` | `v-model:checked`                                      |
| `defaultChecked`  | `boolean \| "indeterminate"` | `false`               | Read once                                              |
| `name`            | `string?`                    | —                     | Ignored when inside a group (the group's name is used) |
| `value`           | `string`                     | `"on"`                | Submitted value                                        |

**State transitions** (user activation, not blocked):

```
unchecked ──click──▶ checked
checked ──click──▶ unchecked
indeterminate ──click──▶ checked
any ──soft-disabled click──▶ same (native restored)
```

`"indeterminate"` is only entered programmatically. Native: `indeterminate=true`,
`checked=false`, `aria-checked="mixed"`. Data attribute
`data-state ∈ {checked, unchecked, indeterminate}`.

## CheckboxGroupContext (private provide/inject)

| Field                                     | Type                         | Notes                                                                               |
| ----------------------------------------- | ---------------------------- | ----------------------------------------------------------------------------------- |
| `name`                                    | `string`                     | Applied to every member input                                                       |
| `model`                                   | `string[]`                   | `v-model`, from `defaultValue` (read once), DOM-ordered                             |
| `orientation`                             | `"vertical" \| "horizontal"` | Default `vertical` → `data-orientation`                                             |
| `required`                                | `boolean`                    | Invalid while `model.length === 0`                                                  |
| `requiredMessage`                         | `string`                     | Prop, else `t("checkbox.requiredMessage")`                                          |
| `labelId` / `descriptionId` / `messageId` | `string`                     | Registered by the parts; wired to `aria-labelledby`/`aria-describedby`              |
| `items`                                   | collection                   | From `useCollection`, DOM order; the first enabled item carries the custom validity |
| `toggle(value, checked)`                  | fn                           | No-op + restore when soft disabled                                                  |

**Validation**: `required && model.length === 0` → `setCustomValidity(requiredMessage)` on
the first enabled item, `data-invalid` on the root; otherwise the validity is cleared.

## Switch

| Field             | Type      | Default                                            |
| ----------------- | --------- | -------------------------------------------------- |
| `checked` (model) | `boolean` | from `defaultChecked` (read once, default `false`) |
| `name`            | `string?` | —                                                  |
| `value`           | `string`  | `"on"`                                             |

`data-state ∈ {on, off}`, `role="switch"`.

## RadioGroupContext (private)

| Field                               | Type                         | Notes                                                          |
| ----------------------------------- | ---------------------------- | -------------------------------------------------------------- |
| `name`                              | `string`                     | Required for submission. Applied to every item                 |
| `model`                             | `string \| undefined`        | `v-model`, from `defaultValue` (read once)                     |
| `orientation`                       | `"vertical" \| "horizontal"` | `data-orientation` only                                        |
| `disabled` / `required` / `invalid` | `boolean`                    | Merged with the field. `required` → native `required` on items |
| `items`                             | collection                   | DOM order, each item `{ value, el, disabled, softDisabled }`   |
| `select(value)`                     | fn                           | Blocked + restored when soft disabled                          |

**RadioGroupItem**: `value: string` (required), `disabled?: boolean`.
`data-state ∈ {checked, unchecked}`.

**Arrow navigation**: next/previous enabled item (hard and soft disabled are both
skipped), wraps around, focus + select. Directions are swapped for `rtl`.

## Select

| Field         | Type                  | Notes                                                                          |
| ------------- | --------------------- | ------------------------------------------------------------------------------ |
| `model`       | `string \| undefined` | `v-model`, from `defaultValue` (read once)                                     |
| `name`        | `string?`             | —                                                                              |
| `placeholder` | `string?`             | Renders `<option value="" disabled hidden>`, selected while the model is empty |
| `options`     | `SelectOptionData[]`  | Rendered before the slot content                                               |

`SelectOptionData = { value: string; label: string; disabled?: boolean }`

**SelectOption**: `value: string`, `disabled?`, label from the slot.
**SelectGroup**: `label: string`, `disabled?` → `optgroup`.

## Locale

| Key                        | Declared in                                       | Used by                 |
| -------------------------- | ------------------------------------------------- | ----------------------- |
| `checkbox.requiredMessage` | `Checkbox/messages.ts` (augments `AtlasMessages`) | Required checkbox group |
