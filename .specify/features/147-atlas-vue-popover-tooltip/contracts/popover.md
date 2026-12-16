# Contract: Popover family

Exported from the `atlas-vue` root entry and from `src/components/Popover/index.ts`. Every part renders through `AtlasPrimitive` and accepts `as` / `asChild` the same way the other families do.

## AtlasPopoverRoot

| Prop          | Type      | Default   | Notes          |
| ------------- | --------- | --------- | -------------- |
| `open`        | `boolean` | —         | `v-model:open` |
| `defaultOpen` | `boolean` | `false`   | read once      |
| `contentId`   | `string`  | generated |                |

| Emit          | Payload   |
| ------------- | --------- |
| `update:open` | `boolean` |

| Slot    | Props                                  |
| ------- | -------------------------------------- |
| default | `{ open: boolean; close: () => void }` |

`close()` closes the popover with reason `programmatic`. Focus does not move.

## AtlasPopoverTrigger

| Prop       | Type      | Default |
| ---------- | --------- | ------- |
| `disabled` | `boolean` | `false` |

Renders `<button type="button">` with `aria-haspopup="dialog"`, `aria-expanded`, `aria-controls` (only while content is mounted), `id` (trigger id) and `data-state`. Pressing it toggles the popover. `disabled` blocks opening.

## AtlasPopoverContent

| Prop         | Type                                     | Default    |
| ------------ | ---------------------------------------- | ---------- |
| `side`       | `'top' \| 'right' \| 'bottom' \| 'left'` | `'bottom'` |
| `align`      | `'start' \| 'center' \| 'end'`           | `'center'` |
| `forceMount` | `boolean`                                | `false`    |

| Emit                 | Payload         | Notes                                      |
| -------------------- | --------------- | ------------------------------------------ |
| `escapeKeyDown`      | `KeyboardEvent` | cancellable with `preventDefault()`        |
| `pointerDownOutside` | `PointerEvent`  | cancellable                                |
| `openAutoFocus`      | `Event`         | cancellable; stops the default first-focus |

Renders in the top layer with `role="dialog"`, `id=contentId`, `tabindex="-1"`, class `atlas-popover`, `data-state`, `data-side` and `data-align`. These are the resolved values after flip. It gets `aria-labelledby=<trigger id>` unless `aria-label` or `aria-labelledby` is passed.

## AtlasPopoverClose

| Prop         | Type      | Default |
| ------------ | --------- | ------- |
| `ignoreBusy` | `boolean` | `true`  |

Renders `<button type="button">`. Pressing it closes the popover and returns focus to the trigger.

## Exported types

`AtlasPopoverRootProps`, `AtlasPopoverTriggerProps`, `AtlasPopoverContentProps`, `AtlasPopoverCloseProps`.

## Errors

Using Trigger, Content or Close outside `AtlasPopoverRoot` throws `AtlasPopover<Part> must be used within AtlasPopoverRoot`.
