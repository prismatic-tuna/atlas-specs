# Contract: RadioGroup family (`src/components/RadioGroup/`)

## `AtlasRadioGroupRoot` → `<fieldset class="atlas-radio-group">`

| Prop                                                        | Type                         | Default                 |
| ----------------------------------------------------------- | ---------------------------- | ----------------------- |
| `name`                                                      | `string`                     | required for submission |
| `defaultValue`                                              | `string`                     | `undefined`, read once  |
| `orientation`                                               | `"vertical" \| "horizontal"` | `"vertical"`            |
| `disabled`, `required`, `invalid`, `id`, `aria-describedby` |                              | merged with the field   |

| Model / event                   | Payload                                      |
| ------------------------------- | -------------------------------------------- |
| `v-model` / `update:modelValue` | `string` (never emitted while soft disabled) |

Attributes: `data-orientation`, `data-disabled`, `data-invalid`, and
`aria-describedby`. There is no `aria-orientation`, because the fieldset keeps
its native group role.

**Keyboard** (handled on the root):

| Key                             | Action                                             |
| ------------------------------- | -------------------------------------------------- |
| `ArrowDown`, `ArrowRight` (LTR) | Focus + select the next enabled item, wrapping     |
| `ArrowUp`, `ArrowLeft` (LTR)    | Focus + select the previous enabled item, wrapping |
| (RTL)                           | `ArrowLeft`/`ArrowRight` are swapped               |

Hard- and soft-disabled items are skipped (AC-144-4). In a soft-disabled group,
the arrow keys move focus only.

## `AtlasRadioGroupItem` → `<input type="radio" class="atlas-radio-group__item">`

| Prop       | Type      | Default      |
| ---------- | --------- | ------------ |
| `value`    | `string`  | **required** |
| `disabled` | `boolean` | `false`      |

Attributes: `name` (from the root), `required` (from the root), `data-state`
(`checked` \| `unchecked`) and `data-disabled`. Throws if it is used outside
`AtlasRadioGroupRoot`.

## `AtlasRadioGroupLabel` → `<legend>`; `AtlasRadioGroupDescription` / `AtlasRadioGroupMessage` → `<p>` with id

These parts must be used inside the root. Otherwise they throw. Default slot only.
