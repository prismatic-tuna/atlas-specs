# Data Model: atlas-vue Indicator (SPEC-151)

The feature does not store anything. The "entities" are the component props
and the display state derived from them. The public surface is in
[contracts/indicator-api.md](contracts/indicator-api.md).

## AtlasIndicatorRoot

| Field     | Type            | Default  | Notes                 |
| --------- | --------------- | -------- | --------------------- |
| `as`      | tag / component | `"span"` | From `PrimitiveProps` |
| `asChild` | boolean         | `false`  | From `PrimitiveProps` |

Relationship: wraps one host element and zero or more `AtlasIndicator`
children. Any `.atlas-indicator` that is a direct child is positioned
absolutely against it (R-151-1).

## AtlasIndicator

| Field            | Type                                                           | Default            | Rule                                                      |
| ---------------- | -------------------------------------------------------------- | ------------------ | --------------------------------------------------------- |
| `as` / `asChild` | `PrimitiveProps`                                               | `"span"` / `false` |                                                           |
| `placement`      | `"top-start" \| "top-end" \| "bottom-start" \| "bottom-end"`   | `"top-end"`        | Logical; mirrors in RTL (R-151-6). Ignored outside a root |
| `tone`           | `"neutral" \| "primary" \| "success" \| "warning" \| "danger"` | `"danger"`         |                                                           |
| `size`           | `"sm" \| "md" \| "lg"`                                         | `"md"`             |                                                           |
| `overlap`        | `"rectangular" \| "circular"`                                  | `"rectangular"`    | `circular` insets by 14%                                  |
| `count`          | `number \| undefined`                                          | —                  |                                                           |
| `max`            | `number`                                                       | `99`               |                                                           |
| `showZero`       | `boolean`                                                      | `false`            |                                                           |
| `processing`     | `boolean`                                                      | `false`            | Sets `data-processing`                                    |
| `label`          | `string \| undefined`                                          | —                  | Empty string counts as no label                           |
| default slot     | content                                                        | —                  | Takes priority over `count`                               |

## Derived display state

The state is evaluated in this order. The first match wins.

| #   | Condition                            | Rendered                 | Shape  |
| --- | ------------------------------------ | ------------------------ | ------ |
| 1   | default slot present                 | slot content             | `pill` |
| 2   | `count === 0 && !showZero`           | **nothing** (no element) | —      |
| 3   | `count !== undefined && count > max` | `` `${max}+` ``          | `pill` |
| 4   | `count !== undefined`                | `String(count)`          | `pill` |
| 5   | otherwise                            | empty                    | `dot`  |

## Accessibility state (R-151-4, D-151-1)

| `label`        | Root element         | Visible content      | Extra node                                   |
| -------------- | -------------------- | -------------------- | -------------------------------------------- |
| absent / empty | `aria-hidden="true"` | (inherits hidden)    | —                                            |
| present        | no `aria-hidden`     | `aria-hidden="true"` | `<span class="atlas-sr-only">{label}</span>` |

The ping layer (`.atlas-indicator-ping`) is always `aria-hidden="true"`.

## Transitions

The component has no internal state machine. Prop changes re-derive the
display state. A change of `count` is never announced by the component
(Out of scope). Apps that need announcements use a live region.

## Validation rules

- Variant props accept only the literal unions above, which TypeScript
  enforces through `VariantProps<typeof IndicatorVariants>`.
- `max` is not validated at runtime. Negative or non-integer `count` values
  render as given (research.md, edge cases).
