# Data Model: atlas-vue text inputs

There is no persistent data. The "entities" are the components' props, the
resolved state they render, and the state transitions. The public API is in
[contracts/input-components.md](contracts/input-components.md).

## Entity: BaseInputProps (shared by all four parts, R-143-1)

| Field              | Type       | Notes                                                                                |
| ------------------ | ---------- | ------------------------------------------------------------------------------------ |
| `id`               | `string?`  | Passed to `useFieldControl`. The field may supply one.                               |
| `disabled`         | `boolean?` | Combined with field and busy state through `useFieldControl` / `useDisabledControl`. |
| `invalid`          | `boolean?` | After merging, renders `aria-invalid="true"` + `data-invalid` (R-143-4).             |
| `required`         | `boolean?` | Renders native `required`.                                                           |
| `aria-describedby` | `string?`  | Merged with the field's description ids by `useFieldControl`.                        |

## Entity: ValueProps (all four parts, R-143-2)

| Field          | Type      | Notes                                                         |
| -------------- | --------- | ------------------------------------------------------------- |
| `modelValue`   | `string?` | Present means controlled (`v-model`).                         |
| `defaultValue` | `string?` | Uncontrolled seed, read once at setup and ignored afterwards. |

Validation: values are always strings, and an empty value is `""` (D-143-2).

## Entity: DateTimeProps (`AtlasInputDate`, `AtlasInputTime`, R-143-3)

| Field  | Type                | Notes                                            |
| ------ | ------------------- | ------------------------------------------------ |
| `name` | `string?`           | Native `name`.                                   |
| `min`  | `string?`           | Date: `YYYY-MM-DD`. Time: `HH:MM[:SS]`.          |
| `max`  | `string?`           | Same format as `min`.                            |
| `step` | `string \| number?` | Native `step` (days for date, seconds for time). |

## Entity: ResolvedControlState (derived, not a prop)

| Field          | Source               | Rendered as                           |
| -------------- | -------------------- | ------------------------------------- |
| `id`           | `useFieldControl`    | `id`                                  |
| `describedBy`  | `useFieldControl`    | `aria-describedby`                    |
| `invalid`      | `useFieldControl`    | `aria-invalid="true"`, `data-invalid` |
| `required`     | `useFieldControl`    | `required`                            |
| `disabledMode` | `useDisabledControl` | see the state machine below           |

## State: value ownership

```
            modelValue passed? ── yes ──▶ CONTROLLED
                    │                     value = modelValue; on native input → update:modelValue
                    no
                    ▼
              UNCONTROLLED
              element default ← defaultValue (once); element owns value thereafter
```

The mode is fixed at setup. A component doesn't switch between controlled and
uncontrolled while mounted.

## State: disabledMode (R-143-5)

| Mode              | Native attrs                       | Focusable | Accepts typing/paste | In `FormData` |
| ----------------- | ---------------------------------- | --------- | -------------------- | ------------- |
| `enabled`         | none                               | yes       | yes                  | yes           |
| `busy` (soft)     | `readonly`, `aria-disabled="true"` | yes       | no                   | yes           |
| `disabled` (hard) | `disabled`                         | no        | no                   | no            |

Transitions follow the reactive output of `useDisabledControl`. Going from
`busy` back to `enabled` keeps focus and the current value.
