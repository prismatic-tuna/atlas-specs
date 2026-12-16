# Dialog

![Dialog component record showing open modal and drawer](images/dialog-board.png)

_Paper board "Dialog — component record", approved by Tuan 2026-12-07._

Sources: `src/types/dialog.ts`, `src/components/Dialog/`, `src/styles/atlas-vue.css` and `apps/storybook-vue/src/stories/Dialog.stories.ts`.

## Purpose

Use Dialog for a modal interaction that makes the background inert. Use Popover for an anchored non-modal interaction. Give Content an accessible name with `aria-label` or `aria-labelledby`.

## Visual specification

| Aspect     | Actual CSS                                                                                                                                                                                                             |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Color      | `--atlas-color-bg-surface-primary-default` background, `--atlas-color-text-primary-default` text, `--atlas-color-bg-overlay-default` backdrop; Trigger and Close hover uses `--atlas-color-bg-surface-secondary-hover` |
| Focus      | Trigger and Close use a 2px `--atlas-color-border-primary-default` focus-visible outline, offset 2px.                                                                                                                  |
| Type       | `--font-sans` with system fallback; Trigger and Close use `var(--text-sm, 0.875rem)` and its line-height token.                                                                                                        |
| Spacing    | Content width `100vw` minus `var(--spacing, 0.25rem)` × 8, maximum × 128; drawer maximum width × 80. Trigger and Close padding × 2 block, × 3 inline.                                                                  |
| Radius     | Content `var(--radius-lg, 0.5rem)`; Trigger and Close `var(--radius-md, 0.375rem)`; drawer has no radius.                                                                                                              |
| Transition | None specified in Dialog CSS.                                                                                                                                                                                          |

## Screenshots and states

![Open dialog at mobile, tablet and desktop widths](images/dialog-states.png)

`components-dialog--default`, captured 2026-11-24 at 2x at 360px, 768px (`md`) and 1280px (`xl`), after clicking the trigger. The screenshot crops to the modal and a small portion of its backdrop; its heading and input are story content.

| State    | Status                                                                           |
| -------- | -------------------------------------------------------------------------------- |
| Default  | Supported: open modal captured.                                                  |
| Hover    | Supported on Trigger and Close; not captured.                                    |
| Focus    | Supported on Trigger and Close; not captured. Native dialog manages modal focus. |
| Active   | Not distinct: Trigger and Close have no `:active` CSS rule.                      |
| Disabled | Trigger and Close inherit disabled control handling; not captured.               |
| Loading  | Not supported: no Dialog loading state.                                          |
| Error    | Not supported: no Dialog error state.                                            |

## API

| Part           | Prop            | Default           | Behavior                                                                      |
| -------------- | --------------- | ----------------- | ----------------------------------------------------------------------------- |
| Root           | `defaultOpen`   | `false`           | Initial uncontrolled state, read once.                                        |
| Root           | `v-model:open`  | unset             | Controlled state; emits `update:open`.                                        |
| Root           | `contentId`     | generated         | ID shared with Trigger.                                                       |
| Root           | `as`, `asChild` | `div`, `false`    | Render another element or merge into one child.                               |
| Trigger, Close | `as`, `asChild` | `button`, `false` | Render another element or merge into one child.                               |
| Close          | `ignoreBusy`    | `true`            | Opts out of a surrounding busy scope.                                         |
| Content        | `as`, `asChild` | `dialog`, `false` | The rendered element must still be a native `dialog` for `showModal()`.       |
| Content        | `side`          | unset             | `start` or `end` renders a drawer; `left` and `right` are deprecated aliases. |

All parts render default slots; no other emits are declared. Trigger supplies `aria-haspopup`, `aria-expanded`, and `aria-controls`. Content calls `showModal()`; Escape and backdrop clicks request close. Closing returns focus to the trigger when focus is still inside the dialog or on the document body.

## CSS and responsive rules

Content sizes against viewport width with a maximum, without a breakpoint. Drawer placement uses logical `inset-inline` and `inset-block`; the side API retains deprecated physical names. No Dialog-specific reduced-motion rule is specified. Trigger and Close use `data-disabled` and `:focus-visible` styles.

## Vue examples

```vue
<script setup lang="ts">
import {
  AtlasDialogRoot,
  AtlasDialogTrigger,
  AtlasDialogContent,
  AtlasDialogClose,
} from "atlas-vue";
</script>

<template>
  <AtlasDialogRoot>
    <AtlasDialogTrigger>Edit profile</AtlasDialogTrigger>
    <AtlasDialogContent aria-label="Edit profile">
      <p>Change your profile details.</p>
      <AtlasDialogClose>Close</AtlasDialogClose>
    </AtlasDialogContent>
  </AtlasDialogRoot>
</template>
```

## Change history

| Date       | Change                                                                       |
| ---------- | ---------------------------------------------------------------------------- |
| 2026-11-24 | Documented existing Dialog behavior and captured its open state (ATLAS-139). |

## Recommended follow-ups

- Review the heavy dark border visible in the capture and the plain appearance of the story's close button and field; this documentation change leaves styling untouched.
- Consider a distinct active style for Trigger and Close; neither has an `:active` CSS rule.
- Retire deprecated physical `left` and `right` side aliases at the next compatible API change.
