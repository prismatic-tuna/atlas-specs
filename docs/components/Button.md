# Button

![Button component record showing anatomy, variants, states, tokens and RTL](images/button-board.png)

_Paper board "Button — component record", approved by Tuan 2026-12-01._

Family doc for the Button component (`AtlasButton`), per D54 and GUIDE 11. Source: `packages/libs/atlas-vue/src/components/Buttons/Button.vue`, types in `packages/libs/atlas-vue/src/types/button.ts`, styles in `packages/libs/atlas-vue/src/styles/atlas-vue.css`. Storybook stories: `apps/storybook-vue/src/stories/Button.stories.ts`.

## Purpose

Use a button to run an action on the page or submit or reset a form. Use the `primary` intent for the main action of a view, `secondary` for a supporting action, and `outline` or `ghost` for quieter actions. Use `as-child` with a link when navigation needs button styling.

Do not use a button for navigation to a new page by default, and do not use `loading` alone to announce work to assistive technology. A standalone loading button is blocking and visual only; use a busy scope or `Form` when progress must be announced.

## Visual specification

| Aspect           | Tokens and values                                                                                                                                             |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Color, primary   | `--atlas-color-bg-fill-primary-default` fill, `--atlas-color-text-inverse-default` text; hover `--atlas-color-bg-fill-primary-hover`                          |
| Color, secondary | `--atlas-color-bg-fill-secondary-default` fill, inverse text; hover `--atlas-color-bg-fill-secondary-hover`                                                   |
| Color, outline   | `--atlas-color-border-primary-default` 2px border, `--atlas-color-text-accent-default` text, transparent fill; hover `--atlas-color-bg-surface-primary-hover` |
| Color, ghost     | `--atlas-color-text-accent-default` text, transparent fill; hover `--atlas-color-bg-surface-primary-hover`                                                    |
| Focus ring       | 2px `--atlas-color-border-primary-default` outline, 2px offset, on `:focus-visible`                                                                           |
| Type             | `--font-sans` with system fallback, weight 500; `--text-sm` (md), `--text-xs` (sm), `--text-base` (lg), `--text-lg` (xl), each with its paired line height    |
| Spacing          | `calc(var(--spacing, 0.25rem) * n)` for padding, min-height 3rem at md, icon and trailing gap 0.5rem                                                          |
| Radius           | `var(--radius-md, 0.375rem)`                                                                                                                                  |
| Transition       | background-color, color and border-color, 150ms                                                                                                               |

Sizes: `sm`, `md` (default), `lg`, `xl`. Intents: `primary` (default), `secondary`, `outline`, `ghost`.

## Screenshots and states

![Button default, hover, focus, active, disabled and loading at mobile, tablet and desktop widths](images/button-states.png)

Default, hover, focus, active, disabled and loading at mobile 360px, tablet 768px (`md`) and desktop 1280px (`xl`), captured at 2x from the existing Button stories at commit `fda6c42`. Hover, focus and active use Playwright interactions; loading uses the story's toggle. Reduced motion stops the spinner. The default button has no viewport-specific size change; its icon and trailing layout changes at `md`.

Active has no distinct `:active` style and matches hover. Error is not supported: Button has no error state, so the consumer owns error feedback next to the control. The screenshot script and its Button row configuration are in `apps/storybook-vue/scripts/`.

## API

Props, from `BaseButtonProps` in `types/button.ts` and `Button.vue`:

| Prop          | Type                                       | Default   | Behavior                                                                                           |
| ------------- | ------------------------------------------ | --------- | -------------------------------------------------------------------------------------------------- |
| `intent`      | `primary \| secondary \| outline \| ghost` | `primary` | Visual variant.                                                                                    |
| `size`        | `sm \| md \| lg \| xl`                     | `md`      | Visual size.                                                                                       |
| `type`        | `button \| submit \| reset`                | `button`  | Applied only when the rendered element is a native `button`.                                       |
| `disabled`    | `boolean`                                  | unset     | Disables the control.                                                                              |
| `loading`     | `boolean`                                  | `false`   | Blocks activation at once and shows a spinner after `showDelay`. The accessible name is unchanged. |
| `showDelay`   | `number` (ms)                              | `150`     | Delay before `data-loading` and the spinner appear.                                                |
| `minDuration` | `number` (ms)                              | `400`     | Minimum time `data-loading` stays once shown.                                                      |
| `ignoreBusy`  | `boolean`                                  | unset     | Opts out of a surrounding busy scope. Own `loading` and `disabled` still apply.                    |
| `as`          | `string \| Component`                      | `button`  | Element or component to render.                                                                    |
| `asChild`     | `boolean`                                  | `false`   | Merges attributes into a single child. No spinner is rendered with `asChild`.                      |

Slots:

| Slot       | Purpose                                                        |
| ---------- | -------------------------------------------------------------- |
| default    | Label, or the single child with `asChild`.                     |
| `icon`     | Leading icon. Sets `data-icon`.                                |
| `trailing` | Trailing icon. Sets `data-trailing`.                           |
| `loading`  | Custom spinner content, rendered inside an `aria-hidden` span. |

Events: Button declares no emits. Native events such as `click` fall through to the rendered element.

## CSS and responsive rules

- `.atlas-button` is `inline-flex`, centered, with `font-weight: 500` and no border except outline (2px).
- Intent and size are modifier classes (`.atlas-button--primary`, `.atlas-button--md`, and so on) from `class-variance-authority`.
- Breakpoints follow Tailwind's defaults and are not redefined: `sm` 40rem, `md` 48rem, `lg` 64rem, `xl` 80rem, `2xl` 96rem. The only media query on Button is `md` (`width >= theme(--breakpoint-md)`): below `md`, `data-icon` and `data-trailing` buttons stack their content in a column; at `md` and up they become a row with adjusted inline padding.
- Padding uses logical `padding-inline`, so RTL direction flows through the same rules.
- `[data-loading]` sets `color: transparent` and hides the label visually. The spinner is absolutely positioned and keeps the width unchanged. The spinner arc stops spinning under `prefers-reduced-motion: reduce`.
- The `focus-visible` ring is the only focus indicator. Do not remove it with a consumer style.

## Vue examples

```vue
<script setup lang="ts">
import { ref } from "vue";
import { AtlasButton } from "atlas-vue";

const saving = ref(false);

function save() {
  saving.value = true;
}
</script>

<template>
  <AtlasButton :loading="saving" @click="save">Save</AtlasButton>
  <AtlasButton intent="outline" size="sm">Cancel</AtlasButton>
  <AtlasButton as-child intent="outline">
    <a href="/docs">Read the docs</a>
  </AtlasButton>
</template>
```

Import order doesn't matter (D30). To make atlas follow a customised scale the app doesn't use, declare it with `@theme static`.

## Change history

| Date       | Change                                                                                       |
| ---------- | -------------------------------------------------------------------------------------------- |
| 2026-11-24 | Family doc created with usage sections for Button (ATLAS-136). No component behavior change. |

## Recommended follow-ups

- Add a visible `:active` style (for example a darker fill) so pressing is distinguishable from hover.
- Check loading-width stability across labels and custom slots. The composite uses a shorter “Save” label for loading than “Click me” for default; measuring the same Save button gave 70.30px before and during loading, so it does not establish a layout shift.
- Decide whether a button needs an error state; today the consumer owns it.
