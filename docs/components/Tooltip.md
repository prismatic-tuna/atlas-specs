# Tooltip

![Tooltip component record showing open tooltip on hover and focus](images/tooltip-board.png)

_Paper board "Tooltip — component record", approved by Tuan 2026-12-07._

Sources: `src/types/tooltip.ts`, `src/components/Tooltip/`, `src/styles/atlas-vue.css` and `apps/storybook-vue/src/stories/Tooltip.stories.ts`.

## Purpose

Use Tooltip for a short, non-interactive description of a trigger. Use Popover for content with focusable controls. Tooltip does not open on touch, so provide the information another way for touch users. A disabled native button needs a focusable wrapper to receive pointer and keyboard interaction.

## Visual specification

| Aspect     | Actual CSS                                                                                                                                                         |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Color      | `--atlas-color-bg-surface-inverse-default` background and `--atlas-color-text-inverse-default` text                                                                |
| Type       | `--font-sans` with system fallback; `var(--text-xs, 0.75rem)` and `var(--text-xs--line-height, calc(1 / 0.75))`                                                    |
| Spacing    | `var(--spacing, 0.25rem)` × 2 block padding, × 3 inline padding; maximum inline size × 60; offset `var(--atlas-tooltip-offset, calc(var(--spacing, 0.25rem) * 2))` |
| Radius     | `var(--radius-md, 0.375rem)`                                                                                                                                       |
| Transition | None specified in Tooltip CSS.                                                                                                                                     |

## Screenshots and states

![Tooltip open on hover and keyboard focus at mobile, tablet and desktop widths](images/tooltip-states.png)

`components-tooltip--default`, captured at 2x at 360px, 768px (`md`) and 1280px (`xl`). Hover and focus interact with the trigger to open the content; the adjacent Other button belongs to the story.

| State    | Status                                                                                                           |
| -------- | ---------------------------------------------------------------------------------------------------------------- |
| Default  | Not captured: content is closed until interaction.                                                               |
| Hover    | Supported: pointer hover opens after a delay.                                                                    |
| Focus    | Supported: focus-visible opens immediately.                                                                      |
| Active   | Not supported: pointer down closes the tooltip.                                                                  |
| Disabled | Supported by Root's `disabled` prop, which prevents opening; not captured because closed content is not visible. |
| Loading  | Not supported: no loading state.                                                                                 |
| Error    | Not supported: no error state.                                                                                   |

## API

Pointer leave cancels a pending hover open. It does not close a tooltip while the trigger has visible keyboard focus; blur, Escape, and pressing the trigger still dismiss it.

| Part     | Prop                | Default                    | Behavior                                                                |
| -------- | ------------------- | -------------------------- | ----------------------------------------------------------------------- |
| Provider | `delayDuration`     | `700` ms                   | Pointer delay before opening.                                           |
| Provider | `skipDelayDuration` | `300` ms                   | Opening another tooltip within this interval after closing skips delay. |
| Root     | `defaultOpen`       | `false`                    | Initial uncontrolled open state, read once.                             |
| Root     | `v-model:open`      | unset                      | Controlled open state; emits `update:open`.                             |
| Root     | `delayDuration`     | Provider value or `700` ms | Overrides the pointer delay.                                            |
| Root     | `contentId`         | generated                  | ID associated with the trigger.                                         |
| Root     | `disabled`          | `false`                    | Prevents opening.                                                       |
| Trigger  | `as`, `asChild`     | `button`, `false`          | Render another element or merge into a single child.                    |
| Trigger  | `ignoreBusy`        | `true`                     | Opts out of a surrounding busy scope.                                   |
| Content  | `as`, `asChild`     | `div`, `false`             | Render another element or merge into a single child.                    |
| Content  | `side`              | `top`                      | `top`, `right`, `bottom`, or `left`.                                    |
| Content  | `align`             | `center`                   | `start`, `center`, or `end`.                                            |
| Content  | `forceMount`        | `false`                    | Keep content mounted while closed; the browser still hides it.          |

Provider, Trigger and Content render their default slots. Root's default slot receives `open`. No other component emits are declared. Trigger gets `aria-describedby` while open; Content has `role="tooltip"`. Escape, blur and trigger pointer down close it; pointer leave has a 150ms grace period so the pointer can enter content.

## CSS and responsive rules

`.atlas-tooltip-content` uses logical `max-inline-size` and padding, and applies its offset when `data-side` is present. There is no Tooltip-specific breakpoint or reduced-motion rule. Positioning uses an anchored layer with CSS anchor positioning and a JavaScript fallback; `side` is physical rather than logical. Trigger has no Tooltip-specific CSS in `atlas-vue.css`, so its appearance and focus indicator depend on its rendered element or consumer styling.

## Vue examples

```vue
<script setup lang="ts">
import {
  AtlasTooltipRoot,
  AtlasTooltipTrigger,
  AtlasTooltipContent,
} from "atlas-vue";
</script>

<template>
  <AtlasTooltipRoot>
    <AtlasTooltipTrigger>Save</AtlasTooltipTrigger>
    <AtlasTooltipContent>Save the document</AtlasTooltipContent>
  </AtlasTooltipRoot>
</template>
```

## Change history

| Date       | Change                                                                     |
| ---------- | -------------------------------------------------------------------------- |
| 2026-11-24 | Documented existing Tooltip behavior and captured open states (ATLAS-139). |

## Recommended follow-ups

- Give TooltipTrigger an explicit shared focus-visible style: the family currently relies on the rendered element's or consumer's focus indicator.
- Review physical `left` and `right` side values for RTL usage; they are physical by design today.
- Provide equivalent information for touch users: the trigger explicitly ignores touch pointer entry.
