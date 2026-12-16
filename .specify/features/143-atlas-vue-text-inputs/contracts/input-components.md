# Contract: Input family public API

Owner: `atlas-vue`, `src/components/Input/`. Consumers import from the package
root entry only.

## Exports

| Export                                                                                     | Kind      | Renders                                                                       |
| ------------------------------------------------------------------------------------------ | --------- | ----------------------------------------------------------------------------- |
| `AtlasInput`                                                                               | component | `<input>` (the default native `type`, or any text-like `type` passed through) |
| `AtlasInputTextarea`                                                                       | component | `<textarea>`                                                                  |
| `AtlasInputDate`                                                                           | component | `<input type="date">`                                                         |
| `AtlasInputTime`                                                                           | component | `<input type="time">`                                                         |
| `AtlasInputProps`, `AtlasInputTextareaProps`, `AtlasInputDateProps`, `AtlasInputTimeProps` | types     | n/a                                                                           |

## Props

| Prop                                                        | Input             | Textarea          | Date | Time |
| ----------------------------------------------------------- | ----------------- | ----------------- | ---- | ---- |
| `id`, `disabled`, `invalid`, `required`, `aria-describedby` | ✓                 | ✓                 | ✓    | ✓    |
| `modelValue` (`v-model`), `defaultValue` (`string`)         | ✓                 | ✓                 | ✓    | ✓    |
| `name`, `min`, `max`, `step`                                | attr fall-through | attr fall-through | ✓    | ✓    |

The field types are in [data-model.md](../data-model.md).

## Model

- `v-model` binds `modelValue` and receives `update:modelValue` with the element's
  string `value` after each native `input` event.
- This is the only declared emit (research R1).

## Rendered attributes (guaranteed)

| Condition         | Attributes on the native element                                                       |
| ----------------- | -------------------------------------------------------------------------------------- |
| always            | `class` includes `atlas-input`. `id` and `aria-describedby` come from the field merge. |
| merged `invalid`  | `aria-invalid="true"`, `data-invalid`                                                  |
| merged `required` | `required`                                                                             |
| busy              | `readonly`, `aria-disabled="true"` (no `disabled`)                                     |
| hard disabled     | `disabled`                                                                             |
| date / time       | `type`, plus `name` / `min` / `max` / `step` when set                                  |

## Fall-through

- There are no emits other than the model update, and no named slots (R-143-6).
- All other attributes and native listeners (`autocomplete`, `placeholder`,
  `rows`, `onInput`, `onChange`, `onFocus`, …) land on the native element.

## Styling

- `input.css` defines `.atlas-input` inside `@layer components`. State styling
  uses `[data-invalid]`, `[aria-disabled="true"]` and `:disabled`. The native
  date and time picker itself is not styled.
