# Popover

![Popover component record showing trigger and open anchored panel](images/popover-board.png)

_Paper board "Popover — component record", approved by Tuan 2026-12-07._

Sources: `src/types/popover.ts`, `src/components/Popover/`, `src/styles/atlas-vue.css` and `apps/storybook-vue/src/stories/Popover.stories.ts`.

## Purpose

Use Popover for a non-modal dialog anchored to a trigger, including interactive content. For a short non-interactive description use Tooltip instead; for a modal interaction use Dialog.

## Visual specification

| Aspect                  | Actual CSS                                                                                                                                                                                          |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Content color           | `--atlas-color-bg-surface-primary-default`, `--atlas-color-text-primary-default`, 1px `--atlas-color-border-tertiary-default`; shadow uses `--atlas-color-shadow-secondary-default`                 |
| Trigger and close color | `--atlas-color-text-primary-default`; hover `--atlas-color-bg-surface-secondary-hover`; focus outline `--atlas-color-border-primary-default`                                                        |
| Type                    | `--font-sans` with system fallback, `var(--text-sm, 0.875rem)` and `var(--text-sm--line-height, calc(1.25 / 0.875))`                                                                                |
| Spacing                 | `var(--spacing, 0.25rem)` × 4 content padding, × 80 maximum inline size; trigger padding × 2 block and × 3 inline; anchored offset `var(--atlas-popover-offset, calc(var(--spacing, 0.25rem) * 2))` |
| Radius                  | `var(--radius-md, 0.375rem)`                                                                                                                                                                        |
| Transition              | Anchored layer opacity and translate, 150ms ease; disabled under reduced motion.                                                                                                                    |

## Screenshots and states

![Open Popover content at mobile, tablet and desktop widths](images/popover-states.png)

`components-popover--default`, captured at 2x at 360px, 768px (`md`) and 1280px (`xl`). The trigger is clicked before capture; the story's Outside button is also visible. The first focusable item receives focus on opening.

| State    | Status                                                                                     |
| -------- | ------------------------------------------------------------------------------------------ |
| Default  | Supported: open state captured after clicking the trigger.                                 |
| Hover    | No visual change from Default in the open content; Trigger and Close have hover styles.    |
| Focus    | Supported with a focus-visible outline; the story's content button receives focus on open. |
| Active   | Not distinct: no `:active` rule in the family CSS.                                         |
| Disabled | Supported on Trigger; not captured in this story.                                          |
| Loading  | Not supported: no loading state.                                                           |
| Error    | Not supported: no error state.                                                             |

## API

| Part           | Prop            | Default           | Behavior                                                          |
| -------------- | --------------- | ----------------- | ----------------------------------------------------------------- |
| Root           | `defaultOpen`   | `false`           | Initial uncontrolled state, read once.                            |
| Root           | `v-model:open`  | unset             | Controlled state; emits `update:open`.                            |
| Root           | `contentId`     | generated         | ID of content.                                                    |
| Trigger        | `disabled`      | unset             | Disables the trigger.                                             |
| Trigger, Close | `as`, `asChild` | `button`, `false` | Render another element or merge into one child.                   |
| Close          | `ignoreBusy`    | `true`            | Opts out of a surrounding busy scope.                             |
| Content        | `as`, `asChild` | `div`, `false`    | Render another element or merge into one child.                   |
| Content        | `side`          | `bottom`          | Preferred `top`, `right`, `bottom`, or `left`.                    |
| Content        | `align`         | `center`          | `start`, `center`, or `end`.                                      |
| Content        | `forceMount`    | `false`           | Keep content in the DOM while closed; the browser still hides it. |

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:f1f7c0c61e66abcdc4f8d0b7fb8fb2e0dd4a8f9d4968785b2edbe66358403595 -->

All parts have a default slot. Root exposes `open` and `close` to its slot. No other emits are declared. Trigger supplies `aria-haspopup`, `aria-expanded` and, when content is mounted, `aria-controls`; Content has `role="dialog"` and is labelled by the trigger unless given `aria-label`. On open, the popover tries focus targets in document order: links with an `href`, enabled buttons and form controls, and elements with an explicit `tabindex` other than `-1`. If none takes focus, the dialog itself receives focus. This also applies inside a shadow root. Escape, outside press or focus leaving dismisses it; Escape and Close return focus to the trigger.

<!-- /coderabbit-ai-generated:v1 -->

## CSS and responsive rules

The content is a native popover in the top layer, positioned by CSS anchors with a JavaScript fallback. With the JS engine `data-side` reflects a flip; with CSS anchors it keeps the requested side. Content uses logical maximum inline size; there is no family breakpoint. Anchored transitions are reduced to zero duration with `prefers-reduced-motion`. Trigger and Close use `data-disabled` opacity and `:focus-visible` outlines.

## Vue examples

```vue
<script setup lang="ts">
import {
  AtlasPopoverRoot,
  AtlasPopoverTrigger,
  AtlasPopoverContent,
  AtlasPopoverClose,
} from "atlas-vue";
</script>

<template>
  <AtlasPopoverRoot>
    <AtlasPopoverTrigger>Share</AtlasPopoverTrigger>
    <AtlasPopoverContent>
      <button type="button">Copy link</button>
      <AtlasPopoverClose>Close</AtlasPopoverClose>
    </AtlasPopoverContent>
  </AtlasPopoverRoot>
</template>
```

## Change history

| Date       | Change                                                                     |
| ---------- | -------------------------------------------------------------------------- |
| 2026-11-24 | Documented existing Popover behavior and captured open states (ATLAS-139). |

## Recommended follow-ups

- Consider a distinct active style for Trigger and Close; neither has an `:active` CSS rule.
- Review physical `left` and `right` side values for RTL use; the API currently takes physical sides.
