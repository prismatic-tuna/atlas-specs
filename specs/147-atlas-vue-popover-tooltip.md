# SPEC-147: atlas-vue anchored overlays: Popover and Tooltip

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Assumes  | The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `createContext`, `useAtlasId`, `useControllable`, `useDismiss`, `useAnchoredLayer` (top layer plus anchor positioning with fallback) and `usePresence` from `@atlas-vue/composables`; `useDisabledControl` exported by the Busy family |
| Delivers | `src/components/Popover/`: `AtlasPopoverRoot`, `AtlasPopoverTrigger`, `AtlasPopoverContent`, `AtlasPopoverClose`; `src/components/Tooltip/`: `AtlasTooltipProvider`, `AtlasTooltipRoot`, `AtlasTooltipTrigger`, `AtlasTooltipContent`; each family exported from the root entry                                                                                                                                                                                                                                                                                                                                                                  |

## Context

Both families show content anchored to a trigger, above the rest of the
page:

- A **popover** is a non-modal dialog. It can hold buttons and inputs, takes
  focus when it opens, and closes on Escape, an outside press or focus
  leaving it.
- A **tooltip** is a short, non-interactive description. It opens on hover
  after a delay, or at once on keyboard focus, and never takes focus.

They share placement (`side`, `align`), the top layer and dismissal, which
is why they are one spec; each is its own folder.

## Goals

- Correct ARIA for each: `role="dialog"` for popover, `role="tooltip"` for
  tooltip.
- Placement that flips to stay on screen.
- Tooltip delays that feel calm when moving across a toolbar.

## Out of scope

- Modal dialogs and drawers.
- Menus with menu-item keyboard models.
- Tooltips on touch: touch users need the information another way.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                                                                                                       |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-147-1 | Both roots MUST take `defaultOpen` (false, read once) and `contentId` (generated), and support `v-model:open`. Content MUST take `side` (`top`, `right`, `bottom`, `left`), `align` (`start`, `center`, `end`) and `forceMount`, and render in the top layer anchored to its trigger, flipping to stay in view.                                   |
| R-147-2 | The popover trigger MUST render a `button` with `aria-haspopup="dialog"`, `aria-expanded` and, while content is mounted, `aria-controls`. Its `disabled` prop MUST block opening.                                                                                                                                                                 |
| R-147-3 | Popover content MUST have `role="dialog"`, default `side="bottom"`, be labelled by the trigger unless it has `aria-label` or `aria-labelledby`, and on open move focus to its first focusable element, else to itself. This MUST also work inside a shadow root.                                                                                  |
| R-147-4 | A popover MUST close on Escape, an outside press, or focus leaving both trigger and content. Escape and `AtlasPopoverClose` MUST return focus to the trigger. Close MUST default `ignoreBusy` on. The root slot MUST expose `open` and `close`.                                                                                                   |
| R-147-5 | `AtlasTooltipProvider` MUST take `delayDuration` (700 ms) and `skipDelayDuration` (300 ms). Opening another tooltip within `skipDelayDuration` of one closing MUST skip the delay. A root MAY override `delayDuration` and take `disabled`.                                                                                                       |
| R-147-6 | A tooltip MUST open after the delay on pointer hover and at once on keyboard focus, never on touch. Pointer leave MUST cancel a pending open and close after a 150 ms grace period that lets the pointer reach the content, but MUST NOT close while the trigger has visible keyboard focus. Blur, Escape and pressing the trigger MUST close it. |
| R-147-7 | Tooltip content MUST have `role="tooltip"`, default `side="top"`, contain nothing focusable, and the trigger MUST get `aria-describedby` only while open. The trigger MUST default `ignoreBusy` on.                                                                                                                                               |

## Design

**Files**

```
src/components/Popover/
├── index.ts     # exports parts, props types
├── PopoverRoot.vue  PopoverTrigger.vue  PopoverContent.vue  PopoverClose.vue
├── popover.css  # @layer components { .atlas-popover { … } }
└── tests/

src/components/Tooltip/
├── index.ts     # exports parts, props types
├── TooltipProvider.vue  TooltipRoot.vue  TooltipTrigger.vue  TooltipContent.vue
├── tooltip.css  # @layer components { .atlas-tooltip { … } }
└── tests/
```

**Usage**

```vue
<AtlasPopoverRoot v-slot="{ close }">
  <AtlasPopoverTrigger>Filters</AtlasPopoverTrigger>
  <AtlasPopoverContent side="bottom" align="start" aria-label="Filters">
    <AtlasCheckbox /> Active only
    <AtlasPopoverClose>Done</AtlasPopoverClose>
  </AtlasPopoverContent>
</AtlasPopoverRoot>

<AtlasTooltipProvider>
  <AtlasTooltipRoot>
    <AtlasTooltipTrigger aria-label="Delete"><AtlasIcon name="Trash" /></AtlasTooltipTrigger>
    <AtlasTooltipContent>Delete permanently</AtlasTooltipContent>
  </AtlasTooltipRoot>
</AtlasTooltipProvider>
```

> **D-147-1** Tooltips never open on touch. _Reason:_ on touch the first
> tap would both show the tooltip and activate the trigger; the label must
> be available another way. Rejected: long-press tooltips.

> **D-147-2** Tooltips describe, they don't name. _Reason:_ the trigger
> needs its own accessible name; `aria-describedby` adds the tooltip as
> extra information only while it is visible.

> **D-147-3** Content uses the browser top layer. _Reason:_ no z-index
> wars and no portal to a body-level container.

## Acceptance criteria

| ID       | Check                                                                                                                                         | How it runs                                  |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| AC-147-1 | Popover opens, focuses its first control, and closes on Escape, outside press and focus leaving; Escape returns focus to the trigger          | `npm run test` in `packages/libs/atlas-vue/` |
| AC-147-2 | Popover focus works inside a shadow root                                                                                                      | component tests                              |
| AC-147-3 | Tooltip opens after `delayDuration` on hover, at once on keyboard focus, skips the delay within `skipDelayDuration`, and never opens on touch | component tests with fake timers             |
| AC-147-4 | Tooltip stays open during the grace period and while the trigger has keyboard focus                                                           | component tests with fake timers             |
| AC-147-5 | Content flips side when it would overflow                                                                                                     | browser tests in `packages/libs/atlas-vue/`  |
| AC-147-6 | Accessibility checks pass for open and closed states of both families                                                                         | component tests with accessibility checks    |

## Risks

| Risk                                                        | Mitigation                                                             |
| ----------------------------------------------------------- | ---------------------------------------------------------------------- |
| A disabled native button never fires hover or focus         | Docs require a focusable wrapper as the trigger for disabled controls. |
| Anchor positioning is missing in an older supported browser | The anchored-layer composable falls back to measured positioning.      |
