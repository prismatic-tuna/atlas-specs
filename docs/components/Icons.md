# Icons

![Icons component record showing icon glyphs and sizes](images/icons-board.png)

_Paper board "Icons — component record", approved by Tuan 2026-12-07._

Source: `components/Icons/Icon.vue`, `DefaultIcon.vue`, `types/icon.ts`, styles in `src/styles/atlas-vue.css`, Storybook `stories/Icon.stories.ts`.

## Purpose

Use `AtlasIcon` for decorative SVG icon rendering, resolving `name` through the injected icon resolver and falling back to the built-in icon. The component is always `aria-hidden`; provide a separate accessible label on the surrounding control. It is not an accessible standalone control.

## Visual specification

| Aspect     | Tokens and values                                                                               |
| ---------- | ----------------------------------------------------------------------------------------------- |
| Dimensions | `--spacing` fallback `0.25rem` × 4 (`sm`), 5 (`md`), 6 (`lg`), 8 (`xl`)                         |
| Color      | SVG uses `currentColor`; `xl` hover background uses `--atlas-color-bg-surface-tertiary-default` |

## Screenshots and states

![Icon default at mobile, tablet and desktop widths](images/icons-states.png)

Default story (`components-icon--default`), captured 2x on 2026-11-25 at mobile 360px, tablet 768px (`md`) and desktop 1280px (`xl`). Other stories cover unknown-name fallback and `asChild` forwarding.

| State                                   | Status                                                                          |
| --------------------------------------- | ------------------------------------------------------------------------------- |
| Default                                 | supported                                                                       |
| Hover                                   | supported only at `xl` size with no `data-disabled`                             |
| Focus, Active, Disabled, Loading, Error | not supported by Icon itself; surrounding interactive control owns these states |

## API

Props: `name: string` (required by `AtlasIconProps`; resolver receives it); `size?: "sm" | "md" | "lg" | "xl"` (default `"md"`); `asChild?: boolean` (default false). Default slot forwards content to resolved component. No emits declared; attrs fall through. The default resolver renders built-in `image-off`, `Menu`, `X`, `ChevronDown`; unknown names warn and fall back as implemented by `DefaultIcon`.

## CSS and responsive rules

`.atlas-icon` is non-shrinking and square, sized by data-size. At `xl`, hover background is applied unless `[data-disabled]`; no media queries or focus styles. SVG stroke uses `currentColor`, width 2, round caps/joins and 24×24 viewBox in built-in icon.

## Vue examples

```vue
<script setup lang="ts">
import { AtlasIcon } from "atlas-vue";
</script>

<template>
  <button aria-label="Open menu"><AtlasIcon name="Menu" /></button>
</template>
```

## Change history

| Date       | Change                                                         |
| ---------- | -------------------------------------------------------------- |
| 2026-11-25 | Initial family doc (ATLAS-141); no component behavior changed. |

## Recommended follow-ups

- `xl` hover is the only interactive visual state and has no corresponding focus-visible treatment; add focus styling if Icon is used as an interactive element rather than inside a control.
- Confirm the icon resolver and fallback use cases in an app; current Storybook demonstrates an unknown-name fallback.
