# Toast

![Toast component record showing neutral, success and danger notifications](images/toast-board.png)

_Paper board "Toast — component record", approved by Tuan 2026-12-07._

Sources: `src/types/toast.ts`, `src/components/Toast/`, `src/composables/useToast.ts`, `src/styles/atlas-vue.css` and `apps/storybook-vue/src/stories/Toast.stories.ts`.

## Purpose

Use Toast for brief notifications, optionally with an action. Use Dialog for a modal interaction that requires focus containment. A Provider holds the queue; `useToast()` adds or dismisses items from descendants and Viewport displays them.

## Visual specification

| Aspect      | Actual CSS                                                                                                                                                                                                                                                                                                                                                                     |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Color       | `--atlas-color-bg-surface-primary-default`, `--atlas-color-text-primary-default`, `--atlas-color-border-secondary-default` and `--atlas-color-shadow-secondary-default`; description and close use `--atlas-color-text-secondary-default`. Success and danger use `--atlas-color-border-success-default` and `--atlas-color-border-danger-default` on the inline-start border. |
| Interaction | Action and Close hover use `--atlas-color-bg-surface-secondary-hover`; focus-visible outline uses `--atlas-color-border-primary-default`.                                                                                                                                                                                                                                      |
| Type        | `--font-sans` with system fallback, `var(--text-sm, 0.875rem)` and its line-height token; title weight 600, action weight 500.                                                                                                                                                                                                                                                 |
| Spacing     | `var(--spacing, 0.25rem)` × 3 block and × 4 inline padding, × 3 gap; viewport inset × 4 and width at most × 96 or viewport width minus × 8.                                                                                                                                                                                                                                    |
| Radius      | Root `var(--radius-lg, 0.5rem)`; Action and Close `var(--radius-md, 0.375rem)`.                                                                                                                                                                                                                                                                                                |
| Transition  | Root opacity and translate, 150ms ease-out; none under reduced motion.                                                                                                                                                                                                                                                                                                         |

## Screenshots and states

![Neutral, success and danger toasts at mobile, tablet and desktop widths](images/toast-states.png)

`components-toast--default`, captured 2026-11-24 at 2x at 360px, 768px (`md`) and 1280px (`xl`), after clicking each story launcher.

| State    | Status                                                                                      |
| -------- | ------------------------------------------------------------------------------------------- |
| Default  | Supported: neutral, success and danger variants shown.                                      |
| Hover    | Supported on Action and Close; not captured. Hovering the viewport pauses timers.           |
| Focus    | Supported on Root, Action and Close; not captured. Focus inside the viewport pauses timers. |
| Active   | Not distinct: Action and Close have no `:active` CSS rule.                                  |
| Disabled | Action and Close inherit disabled-control handling; not captured.                           |
| Loading  | Not supported: Toast has no loading state.                                                  |
| Error    | Supported as the `danger` variant, shown above.                                             |

## API

| Part                                              | Prop            | Default                                                             | Behavior                                                        |
| ------------------------------------------------- | --------------- | ------------------------------------------------------------------- | --------------------------------------------------------------- |
| Provider                                          | `duration`      | `5000` ms                                                           | Default timeout; `Infinity` keeps a toast open.                 |
| Provider                                          | `max`           | `5`                                                                 | Maximum queued items visible at once.                           |
| Provider                                          | `label`         | localized `Notifications`                                           | Accessible name of the region.                                  |
| Root                                              | `variant`       | `neutral`                                                           | `neutral`, `success`, or `danger`.                              |
| Root                                              | `defaultOpen`   | `true`                                                              | Initial uncontrolled state.                                     |
| Root                                              | `v-model:open`  | unset                                                               | Controlled state; emits `update:open`.                          |
| Root                                              | `duration`      | Provider duration                                                   | Timeout override.                                               |
| Action                                            | `altText`       | required                                                            | Accessible action description, starting with its visible label. |
| Close                                             | `label`         | localized `Close`                                                   | Accessible name.                                                |
| Action, Close                                     | `ignoreBusy`    | `true`                                                              | Opt out of surrounding busy scope.                              |
| Root, Viewport, Title, Description, Action, Close | `as`, `asChild` | Root `li`; Action and Close `button`; others `div`; `asChild` false | Change the rendered element or merge into one child.            |

All parts have default slots; Viewport exposes `toasts` to its slot and otherwise renders queued items. Close defaults to an X icon. No other emits are declared. `useToast().toast()` takes `title`, `description`, `variant`, `duration` and optional `action: { label, altText?, onClick? }`, returning an ID; `dismiss(id)` removes it. Danger announcements use the assertive live region; other variants use polite announcements. Escape dismisses a focused toast. Timers pause while the viewport is hovered or focused or the window is blurred.

## CSS and responsive rules

Viewport is fixed at the block-end and inline-end using logical insets; its width is constrained by the viewport without a breakpoint. Toast uses a logical inline-start variant border. The viewport uses the native popover top layer where available and moves into a modal host when needed. The root transition is disabled for reduced motion.

## Vue examples

```vue
<script setup lang="ts">
import { AtlasToastProvider, AtlasToastViewport } from "atlas-vue";
import NotificationsButton from "./NotificationsButton.vue";
</script>

<template>
  <AtlasToastProvider>
    <NotificationsButton />
    <AtlasToastViewport />
  </AtlasToastProvider>
</template>
```

The descendant can call `const { toast } = useToast()` and `toast({ title: "Saved", variant: "success" })` after importing `useToast` from `atlas-vue`.

## Change history

| Date       | Change                                                                |
| ---------- | --------------------------------------------------------------------- |
| 2026-11-24 | Documented existing Toast behavior and captured variants (ATLAS-139). |

## Recommended follow-ups

- Consider a distinct active style for Action and Close; neither has an `:active` CSS rule.
- Review the hardcoded `0 4px 12px` shadow and 150ms transition against the design tokens.
