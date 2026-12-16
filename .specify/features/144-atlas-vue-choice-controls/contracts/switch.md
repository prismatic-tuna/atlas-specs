# Contract: Switch family (`src/components/Switch/`)

## `AtlasSwitch` → `<input type="checkbox" role="switch" class="atlas-switch">`

| Prop                                                        | Type      | Default               |
| ----------------------------------------------------------- | --------- | --------------------- |
| `name`                                                      | `string`  | —                     |
| `value`                                                     | `string`  | `"on"`                |
| `defaultChecked`                                            | `boolean` | `false`, read once    |
| `id`, `disabled`, `invalid`, `required`, `aria-describedby` |           | merged with the field |

| Model / event                        | Payload                                       |
| ------------------------------------ | --------------------------------------------- |
| `v-model:checked` / `update:checked` | `boolean` (never emitted while soft disabled) |

| Attribute                       | Values                                  |
| ------------------------------- | --------------------------------------- |
| `role`                          | `switch`                                |
| `data-state`                    | `on` \| `off`                           |
| `data-disabled`, `data-invalid` | present when applicable                 |
| `aria-disabled`                 | `"true"` when soft disabled             |
| `aria-checked`                  | never set (the native state conveys it) |

A blocked click leaves `el.checked === model` (AC-144-2). An accessible name is
required from `aria-label`, a wrapping `<label>`, or a field label.
