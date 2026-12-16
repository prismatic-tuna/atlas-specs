# Data Model: atlas-vue Popover and Tooltip

This is client-side component state only, with nothing persisted. Each "entity" is a context object made with `createContext` or a piece of state local to a component.

## Shared types

| Type        | Values                                                                                                   |
| ----------- | -------------------------------------------------------------------------------------------------------- |
| `Side`      | `'top' \| 'right' \| 'bottom' \| 'left'`                                                                 |
| `Align`     | `'start' \| 'center' \| 'end'`                                                                           |
| `DataState` | `'open' \| 'closed'` (tooltip also uses `'delayed-open'` / `'instant-open'` for `data-state` on content) |

## PopoverRootContext

Provided by `AtlasPopoverRoot` and injected by Trigger, Content and Close.

| Field                   | Type                       | Source / rule                                                                                                    |
| ----------------------- | -------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `open`                  | `Ref<boolean>`             | `useControllable(props.open, emit('update:open'), props.defaultOpen = false)`; `defaultOpen` read once (R-147-1) |
| `contentId`             | `string`                   | `props.contentId ?? useAtlasId('popover-content')`                                                               |
| `triggerId`             | `string`                   | `useAtlasId('popover-trigger')`                                                                                  |
| `triggerEl`             | `Ref<HTMLElement \| null>` | set by Trigger                                                                                                   |
| `contentEl`             | `Ref<HTMLElement \| null>` | set by Content                                                                                                   |
| `isContentMounted`      | `Ref<boolean>`             | set by Content from presence/`forceMount`; drives `aria-controls`                                                |
| `setOpen(next, reason)` | fn                         | `reason: CloseReason`; restores focus to trigger for `escape` and `close-button`                                 |

`CloseReason` = `'escape' | 'outside' | 'focus-out' | 'close-button' | 'trigger' | 'programmatic'`.

**Validation**: Parts outside a root throw through `createContext`. Values outside the `side`/`align` sets are rejected by the prop `validator` in development.

### Popover state transitions

```text
closed --(trigger press, not disabled)--> open      [focus → first focusable | content]
open   --(trigger press)----------------> closed    [focus stays on trigger]
open   --(Escape)-----------------------> closed    [focus → trigger]
open   --(AtlasPopoverClose)------------> closed    [focus → trigger]
open   --(outside press)----------------> closed    [focus untouched]
open   --(focus leaves trigger+content)-> closed    [focus untouched]
any    --(v-model:open write)-----------> that state
```

## TooltipProviderContext

Provided by `AtlasTooltipProvider`.

| Field               | Type           | Rule                                                                                        |
| ------------------- | -------------- | ------------------------------------------------------------------------------------------- |
| `delayDuration`     | `Ref<number>`  | default `700`                                                                               |
| `skipDelayDuration` | `Ref<number>`  | default `300`                                                                               |
| `isOpenDelayed`     | `Ref<boolean>` | initial `true`; `false` while a tooltip is open and for `skipDelayDuration` after it closes |
| `onTooltipOpen()`   | fn             | clear skip timer; `isOpenDelayed = false`                                                   |
| `onTooltipClose()`  | fn             | start skip timer → `isOpenDelayed = true`                                                   |

## TooltipRootContext

Provided by `AtlasTooltipRoot`. The root requires the provider (fail closed, research R-1).

| Field                     | Type                         | Rule                                                    |
| ------------------------- | ---------------------------- | ------------------------------------------------------- |
| `open`                    | `Ref<boolean>`               | `useControllable`, `defaultOpen = false`                |
| `contentId`               | `string`                     | `props.contentId ?? useAtlasId('tooltip-content')`      |
| `delayDuration`           | `ComputedRef<number>`        | `props.delayDuration ?? provider.delayDuration`         |
| `disabled`                | `Ref<boolean>`               | when true the tooltip never opens and closes if open    |
| `triggerEl`, `contentEl`  | `Ref<HTMLElement \| null>`   | set by parts                                            |
| `openTimer`, `graceTimer` | timer handles                | internal                                                |
| `touchInteraction`        | `boolean`                    | set by touch `pointerdown`; blocks focus-open           |
| `suppressUntilLeave`      | `boolean`                    | set by trigger press; cleared on `pointerleave`         |
| `openReason`              | `'hover' \| 'focus' \| null` | used for `data-state` (`delayed-open` / `instant-open`) |

### Tooltip state transitions

```text
closed  --(pointerenter, non-touch, !disabled, !suppress)--> pending
pending --(timer: isOpenDelayed ? delay : 0)---------------> open
pending --(pointerleave | blur | press)--------------------> closed
closed  --(focus, :focus-visible, !touchInteraction)-------> open   (instant)
open    --(pointerleave trigger/content)-------------------> grace
grace   --(pointerenter trigger/content)-------------------> open
grace   --(150 ms, trigger NOT :focus-visible)-------------> closed
grace   --(150 ms, trigger :focus-visible)-----------------> open
open    --(blur | Escape | trigger pointerdown)------------> closed
any     --(disabled becomes true)--------------------------> closed
```

Every move into `open` calls `provider.onTooltipOpen()`. Every move out of `open` or `grace` into `closed` calls `provider.onTooltipClose()`.

## Derived DOM state

| Element         | Attribute                                                                                                     | Rule    |
| --------------- | ------------------------------------------------------------------------------------------------------------- | ------- |
| Popover trigger | `aria-haspopup="dialog"`, `aria-expanded`, `aria-controls` (only when mounted), `data-state`, `disabled`      | R-147-2 |
| Popover content | `role="dialog"`, `id`, `tabindex="-1"`, `aria-labelledby` (fallback), `data-state`, `data-side`, `data-align` | R-147-3 |
| Tooltip trigger | `aria-describedby` (only while open), `data-state`                                                            | R-147-7 |
| Tooltip content | `role="tooltip"`, `id`, `data-state`, `data-side`, `data-align`; no focusable descendants                     | R-147-7 |
