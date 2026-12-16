# Contract: Checkbox family (`src/components/Checkbox/`)

All parts render through `AtlasPrimitive`. Shared field props (R-144-1): `id`,
`disabled`, `invalid`, `required`, `aria-describedby`.

## `AtlasCheckbox` → `<input type="checkbox" class="atlas-checkbox">`

| Prop                 | Type                         | Default                                |
| -------------------- | ---------------------------- | -------------------------------------- |
| `name`               | `string`                     | — (group name wins inside a group)     |
| `value`              | `string`                     | `"on"`                                 |
| `defaultChecked`     | `boolean \| "indeterminate"` | `false`, read once, ignored in a group |
| + shared field props |                              |                                        |

| Model / event                        | Payload                                                          |
| ------------------------------------ | ---------------------------------------------------------------- |
| `v-model:checked` / `update:checked` | `boolean \| "indeterminate"` (never emitted while soft disabled) |

| Attribute                    | Values                                              |
| ---------------------------- | --------------------------------------------------- |
| `data-state`                 | `checked` \| `unchecked` \| `indeterminate`         |
| `data-disabled`              | present when hard or soft disabled                  |
| `data-invalid`               | present when invalid                                |
| `aria-checked`               | `"mixed"` only when indeterminate; absent otherwise |
| `aria-disabled`              | `"true"` when soft disabled                         |
| DOM property `indeterminate` | `true` iff the model is `"indeterminate"`           |

## `AtlasCheckboxGroupRoot` → `<fieldset class="atlas-checkbox-group">`

| Prop                                                     | Type                         | Default                         |
| -------------------------------------------------------- | ---------------------------- | ------------------------------- |
| `name`                                                   | `string`                     | required for submission         |
| `defaultValue`                                           | `string[]`                   | `[]`, read once                 |
| `orientation`                                            | `"vertical" \| "horizontal"` | `"vertical"`                    |
| `requiredMessage`                                        | `string`                     | `t("checkbox.requiredMessage")` |
| `disabled`, `required`, `invalid` (+ shared field props) |                              |                                 |

| Model / event                   | Payload                 |
| ------------------------------- | ----------------------- |
| `v-model` / `update:modelValue` | `string[]` in DOM order |

Attributes: `data-orientation`, `data-disabled`, `data-invalid` (also set while
required and empty), and `aria-describedby` (description + message ids). Native
`disabled` is set on the fieldset when hard disabled.

Submission: `new FormData(form).getAll(name)` equals the checked values (AC-144-5).
Validity: required + empty → the first enabled item has
`validationMessage === requiredMessage` and `form.checkValidity() === false`
(AC-144-3).

## `AtlasCheckboxGroupLabel` → `<legend>`; `AtlasCheckboxGroupDescription` → `<p>` with id; `AtlasCheckboxGroupMessage` → `<p>` with id

These parts must be used inside `AtlasCheckboxGroupRoot`. Otherwise they throw.
Default slot only.

## Locale

`checkbox.requiredMessage` is declared on `AtlasMessages` in `messages.ts`.
