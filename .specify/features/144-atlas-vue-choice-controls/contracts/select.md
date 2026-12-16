# Contract: Select family (`src/components/Select/`)

## `AtlasSelect` → `<select class="atlas-select">`

| Prop                                                        | Type                                                     | Default                |
| ----------------------------------------------------------- | -------------------------------------------------------- | ---------------------- |
| `name`                                                      | `string`                                                 | —                      |
| `placeholder`                                               | `string`                                                 | —                      |
| `defaultValue`                                              | `string`                                                 | `undefined`, read once |
| `options`                                                   | `{ value: string; label: string; disabled?: boolean }[]` | `[]`                   |
| `id`, `disabled`, `invalid`, `required`, `aria-describedby` |                                                          | merged with the field  |

| Model / event                   | Payload                                      |
| ------------------------------- | -------------------------------------------- |
| `v-model` / `update:modelValue` | `string` (never emitted while soft disabled) |

| Slot    | Content                                                            |
| ------- | ------------------------------------------------------------------ |
| default | `AtlasSelectOption` / `AtlasSelectGroup`, rendered after `options` |

Render order: placeholder option (if set) → `options` → slot.

Placeholder: `<option value="" disabled hidden>{placeholder}</option>`. It is
selected while the model is empty. With `required`, the form is invalid until a
real option is chosen.

Attributes: `data-disabled`, `data-invalid`, `data-placeholder` (present while
the placeholder is shown), and `aria-disabled="true"` when soft disabled.

A blocked change leaves `el.value === model` (or `""` when the model is empty)
(AC-144-2).

## `AtlasSelectOption` → `<option>`

Props: `value: string` (required), `disabled?: boolean`. The default slot is the label.

## `AtlasSelectGroup` → `<optgroup>`

Props: `label: string` (required), `disabled?: boolean`. The default slot holds `AtlasSelectOption`s.
