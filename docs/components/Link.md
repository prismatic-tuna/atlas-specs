# Link

![Link component record showing link render modes and states](images/link-board.png)

_Paper board "Link — component record", approved by Tuan 2026-12-07._

Source: `components/Link/Link.vue`, `types/link.ts`, styles in `styles/atlas-vue.css`, Storybook `Link.stories.ts`.

## Purpose

Use for navigation to a URL or a lightweight action rendered as a button. Use `AtlasButton` for prominent actions and `NavigationItem` for navigation-specific slots and semantics.

## Visual specification

| Aspect         | Tokens actually used                                                                                                                                                  |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Text/surface   | `--atlas-color-text-secondary-default`, `--atlas-color-bg-surface-secondary-hover`, `--atlas-color-text-primary-default`, `--atlas-color-bg-surface-tertiary-default` |
| Focus          | `--atlas-color-border-primary-default`                                                                                                                                |
| Type           | Inherited font plus `--text-sm` and paired line height; weight 500                                                                                                    |
| Spacing/radius | `var(--spacing, 0.25rem)`; `var(--radius-md, 0.375rem)`                                                                                                               |

## Screenshots and states

![Link states at mobile, md, and xl](images/link-states.png)

Default/hover/focus/active on `primitives-link--controls`, 360/768/1280px at 2x, captured 2026-11-25. Disabled supported; loading/error not supported. The controls story includes button, disabled, no-href and as-child examples; state-row screenshot targets the first `.atlas-link`.

## API

Props from `LinkProps`: `href`, `active`, `disabled`, primitive `as` (default anchor), `asChild` (false), plus native/fallthrough attributes. `active` sets `aria-current="page"`; disabled removes `href`, sets `aria-disabled`, and blocks click. Slot: default. Event: `select(MouseEvent)` on enabled click.

## CSS and responsive rules

Inline-flex with inline gap/padding, rounded surface, hover, focus-visible, active and disabled styles. No responsive breakpoint or wrapping/overflow rule; content follows inline layout. `as="button"` uses button semantics; `asChild` merges onto the child. No loading/error treatment. CSS uses logical spacing, not physical left/right.

## Vue examples

```vue
<script setup lang="ts">
import { AtlasLink } from "atlas-vue";
</script>
<template>
  <AtlasLink href="/docs">Documentation</AtlasLink
  ><AtlasLink as="button" @select="refresh">Refresh</AtlasLink>
</template>
```

## Change history

| Date       | Change                                            |
| ---------- | ------------------------------------------------- |
| 2026-11-25 | Documented existing implementation for ATLAS-140. |

## Recommended follow-ups

- No responsive wrapping/overflow policy exists for unusually long link labels.
- Focus-visible style exists; loading and error are not Link states.
