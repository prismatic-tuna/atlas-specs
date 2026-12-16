# Navigation

![Navigation component record showing current and disabled navigation items](images/navigation-board.png)

_Paper board "Navigation — component record", approved by Tuan 2026-12-07._

Family comprises `AtlasNavigationItem` and `AtlasNavigationItems`; source `components/Navigation/`, `types/navigation.ts`, plus shared `Link` types and CSS. Storybook: `NavigationItem.stories.ts`, `NavigationItems.stories.ts`.

## Purpose

Use `NavigationItems` as a neutral list and compose `NavigationItem` links within it. The list does not create a navigation landmark, menu keyboard model, or focus management; the parent owns those. Use `AtlasLink` for a standalone link.

## Visual specification

| Aspect            | Tokens actually used                                                                                                                                                  |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Item text/surface | `--atlas-color-text-secondary-default`, `--atlas-color-bg-surface-secondary-hover`, `--atlas-color-text-primary-default`, `--atlas-color-bg-surface-tertiary-default` |
| Focus             | `--atlas-color-border-primary-default`                                                                                                                                |
| Type              | Inherits font; `--text-sm` / paired line height for links                                                                                                             |
| Spacing/radius    | `var(--spacing, 0.25rem)`; `var(--radius-md, 0.375rem)`                                                                                                               |

## Screenshots and states

![Navigation list states at mobile, md, and xl](images/navigation-states.png)

Default/hover/focus/active interactions on a `NavigationItem` in `components-navigationitems--site-navigation`, 360/768/1280px at 2x, captured 2026-11-25. Disabled/loading/error are not supported at list-family level; NavigationItem supports disabled. The focus ring is visible; active pointer styling is not distinct from hover.

## API

`AtlasNavigationItems` props: `orientation: 'horizontal' | 'vertical'` (default horizontal), `items: NavigationItem[]` (default `[]`), and primitive `as`/`asChild` (default `ul`). `items` are wrapped in `li` for `ul`/`ol`; default slot replaces generated items. Slots: default only.

`AtlasNavigationItem` inherits `LinkProps`: `href`, `active`, `disabled`, `as`, `asChild` and primitive attributes. It defaults to anchor rendering; use `as="button"` for actions. Slots: `icon`, default label, `trailing`. Event: `select(MouseEvent)` emitted on enabled click.

## CSS and responsive rules

List uses flex with spacing and `data-orientation`; vertical stacks. No breakpoint rules, wrapping, or overflow handling are specified. Item is inline-flex with logical spacing, rounded surface and hover/focus/active/disabled styles. Disabled prevents navigation and select. No loading/error state. Physical left/right properties are not used in these rules.

## Vue examples

```vue
<script setup lang="ts">
import { AtlasNavigationItems } from "atlas-vue";
const items = [
  { name: "Overview", href: "/", active: true },
  { name: "Usage", href: "/usage" },
];
</script>
<template>
  <nav aria-label="Primary"><AtlasNavigationItems :items="items" /></nav>
</template>
```

## Change history

| Date       | Change                                            |
| ---------- | ------------------------------------------------- |
| 2026-11-25 | Documented existing implementation for ATLAS-140. |

## Recommended follow-ups

- Add explicit wrapping/overflow guidance for long horizontal lists at narrow widths.
- NavigationItem focus state is implemented; no loading or error state exists by design.
