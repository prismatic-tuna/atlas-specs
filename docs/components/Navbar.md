# Navbar

![Navbar component record showing mobile toggle and desktop navigation](images/navbar-board.png)

_Paper board "Navbar — component record", approved by Tuan 2026-12-07._

Family doc for `AtlasNavbar`. Source: `packages/libs/atlas-vue/src/components/Navbar/Navbar.vue`, `types/navbar.ts`; styles in `styles/atlas-vue.css`; stories in `apps/storybook-vue/src/stories/Navbar.stories.ts`.

## Purpose

Use for a site-level navigation bar with brand, navigation, and action regions. Below `md`, links collapse behind a disclosure toggle; use `AtlasSidebar` for a persistent application navigation drawer.

## Visual specification

| Aspect           | Tokens actually used                                                                                                                         |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Surface and text | `--atlas-color-bg-surface-inverse-secondary-default`, `--atlas-color-text-inverse-default`, `--atlas-color-border-inverse-secondary-default` |
| Link states      | `--atlas-color-text-inverse-secondary-default`, `--atlas-color-bg-surface-inverse-hover`, `--atlas-color-bg-surface-inverse-default`         |
| Toggle focus     | `--atlas-color-border-accent-default`                                                                                                        |
| Type             | `--font-sans` system fallback; `--text-sm` with `--text-sm--line-height`                                                                     |
| Spacing/radius   | `var(--spacing, 0.25rem)` multiples; `var(--radius-md, 0.375rem)`                                                                            |

## Screenshots and states

![Navbar states at mobile, md, and xl](images/navbar-states.png)

Default, hover, focus and active at 360px, 768px (`md`) and 1280px (`xl`), 2x; Storybook `components-navbar--desktop`, captured 2026-11-25. Default shows the hamburger below `md`, while links are inline at `md` and `xl`; hover, focus and active are captured only at `md` and `xl`. The Team link has a visible focus ring. Disabled/loading/error are not supported by Navbar itself; item-level disabled is covered by NavigationItem. Active has no distinct CSS selector: active pointer state resembles hover.

## API

| Prop                  | Type               | Default                          | Behavior                                               |
| --------------------- | ------------------ | -------------------------------- | ------------------------------------------------------ |
| `items`               | `NavigationItem[]` | `[]`                             | Default navigation slot content.                       |
| `menuLabel`           | `string`           | locale fallback “Open main menu” | Accessible toggle label.                               |
| `defaultMobileOpen`   | `boolean`          | `false`                          | Initial uncontrolled state, read once.                 |
| `v-model:mobile-open` | `boolean`          | uncontrolled                     | Controls mobile disclosure; emits `update:mobileOpen`. |

Slots: `brand`, `navigation` (defaults to `AtlasNavigationItems` with `items`), `actions`. No other events are declared.

## CSS and responsive rules

Flex row wraps below `md`; navigation takes full row width and its links stack vertically. Closed disclosure is hidden below `md`; at `md`+, toggle is hidden, navigation is inline horizontal, and actions move to inline end. No overflow scrolling or truncation is implemented; the bar caps content width at `--container-7xl` (Tailwind's container scale, fallback 80rem). Focus-visible rings exist on toggle and navigation items. Active has no distinct pointer-active treatment; physical CSS properties were not found in Navbar rules.

## Vue examples

```vue
<script setup lang="ts">
import { AtlasNavbar } from "atlas-vue";
</script>
<template>
  <AtlasNavbar
    :items="[{ name: 'Docs', href: '/docs' }]"
    menu-label="Open site menu"
    ><template #brand><a href="/">Atlas</a></template></AtlasNavbar
  >
</template>
```

## Change history

| Date       | Change                                            |
| ---------- | ------------------------------------------------- |
| 2026-11-25 | Documented existing implementation for ATLAS-140. |

## Recommended follow-ups

- Distinguish active pointer state if desired; current `:active` has no separate treatment.
- Check long action/brand combinations: content wraps, but no explicit overflow strategy exists.
