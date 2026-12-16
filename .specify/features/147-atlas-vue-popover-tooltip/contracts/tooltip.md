# Contract: Tooltip family

Exported from the `atlas-vue` root entry and from `src/components/Tooltip/index.ts`. Parts render through `AtlasPrimitive`.

## AtlasTooltipProvider

| Prop                | Type          | Default |
| ------------------- | ------------- | ------- |
| `delayDuration`     | `number` (ms) | `700`   |
| `skipDelayDuration` | `number` (ms) | `300`   |

It renders no element, only its default slot. A tooltip that opens within `skipDelayDuration` of another one closing opens with no delay.

## AtlasTooltipRoot

| Prop            | Type      | Default        | Notes                  |
| --------------- | --------- | -------------- | ---------------------- |
| `open`          | `boolean` | —              | `v-model:open`         |
| `defaultOpen`   | `boolean` | `false`        | read once              |
| `contentId`     | `string`  | generated      |                        |
| `delayDuration` | `number`  | provider value | overrides the provider |
| `disabled`      | `boolean` | `false`        | never opens            |

| Emit          | Payload   |
| ------------- | --------- |
| `update:open` | `boolean` |

It must sit inside `AtlasTooltipProvider`. If it does not, it throws `AtlasTooltipRoot must be used within AtlasTooltipProvider`.

## AtlasTooltipTrigger

| Prop         | Type      | Default |
| ------------ | --------- | ------- |
| `ignoreBusy` | `boolean` | `true`  |

Renders `<button type="button">` by default (`asChild` lets you supply a focusable wrapper). It gets `aria-describedby=<contentId>` only while open, and `data-state`.

The trigger must have its own accessible name (D-147-2). A disabled native button cannot be a trigger: wrap it in a focusable element (spec Risks).

Behaviour:

- Hover, except touch, opens after the delay.
- Keyboard focus opens at once.
- Pointer leave closes after a 150 ms grace, but not while the trigger has `:focus-visible`.
- Blur, Escape or pressing the trigger closes it.

## AtlasTooltipContent

| Prop         | Type                                     | Default    |
| ------------ | ---------------------------------------- | ---------- |
| `side`       | `'top' \| 'right' \| 'bottom' \| 'left'` | `'top'`    |
| `align`      | `'start' \| 'center' \| 'end'`           | `'center'` |
| `forceMount` | `boolean`                                | `false`    |

Renders in the top layer with `role="tooltip"`, `id=contentId`, class `atlas-tooltip`, `data-state` (`closed` / `delayed-open` / `instant-open`), `data-side` and `data-align`. It must contain nothing focusable. In development, a warning is logged if a focusable descendant is found.

## Exported types

`AtlasTooltipProviderProps`, `AtlasTooltipRootProps`, `AtlasTooltipTriggerProps`, `AtlasTooltipContentProps`.
