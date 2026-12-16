# Headers

![Headers component record showing mobile menu and desktop header](images/headers-board.png)

_Paper board "Headers — component record", approved by Tuan 2026-12-07._

Family uses `AtlasHeader` and its private parts in `components/Headers/`; public exports and `types/header.ts`; styles in `styles/atlas-vue.css`; stories in `Header.stories.ts`.

## Purpose

Use the assembled product/site header with brand, product menu, navigation and login/action regions, including a mobile dialog. Prefer `AtlasNavbar` for a simpler navigation bar without product-menu composition.

## Visual specification

| Aspect                    | Tokens actually used                                                                                                                                                                                                                                                                                                   |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Surface, borders and text | `--atlas-color-bg-surface-inverse-secondary-default`, `--atlas-color-bg-surface-inverse-hover`, `--atlas-color-text-inverse-default`, `--atlas-color-text-inverse-secondary-default`, `--atlas-color-text-quaternary-default`, `--atlas-color-border-inverse-secondary-default`, `--atlas-color-border-accent-default` |
| Type                      | `--font-sans` fallback and `--text-sm` with paired line height                                                                                                                                                                                                                                                         |
| Spacing/radius            | `var(--spacing, 0.25rem)` multiples; `var(--radius-md, 0.375rem)`                                                                                                                                                                                                                                                      |
| Motion                    | `150ms` transition declarations in header rules                                                                                                                                                                                                                                                                        |

## Screenshots and states

![Header states at mobile, md, and xl](images/headers-states.png)

Default/hover/active on Storybook `components-header--default`, 360/768/1280px at 2x, captured 2026-11-25. The Focus row was not distinct from Default and was omitted by the capture script. Below `lg`, mobile menu/dialog replaces desktop navigation; `lg` and above shows desktop navigation. Disabled/loading/error are not header-level states; child controls may expose their own disabled state. Active is not a distinct CSS pseudo-state.

## API

`AtlasHeader` props (`HeaderProps`): required `brandName`, `logoHref`, `productLabel`; optional `logoSrc`, `navigation`, `productItems`, `productActions`, nullable `loginItem`, and uncontrolled defaults `defaultOpen`, `defaultMobileOpen`, `defaultMobileProductOpen`. Models: `open`, `mobileOpen`, `mobileProductOpen` with matching update events. Slots: `brand`, `products`, `navigation`; these render in desktop/mobile surfaces, so do not use fixed IDs. Data types: `HeaderProductItem` extends NavigationItem with `description` and `icon`; `HeaderActionItem` adds `icon`.

## CSS and responsive rules

Desktop/mobile visibility switches at `lg` (64rem), not `md`. Product menu and mobile content use disclosure state; mobile navigation is in a dialog. Slot content is rendered twice. Header uses nested CSS selectors and semantic tokens; no new breakpoint declaration. The nav content width is capped at `--container-7xl` (Tailwind's container scale, fallback 80rem). Focus treatment comes from constituent controls; no distinct loading/error state is provided. The header CSS contains physical `left`/`right` references in a directional login icon rule; the RTL-specific `:dir(rtl)` transform handles one direction explicitly.

## Vue examples

```vue
<script setup lang="ts">
import { AtlasHeader } from "atlas-vue";
</script>
<template>
  <AtlasHeader
    brand-name="Atlas"
    logo-href="/"
    product-label="Products"
    :navigation="[{ name: 'Docs', href: '/docs' }]"
  />
</template>
```

## Change history

| Date       | Change                                            |
| ---------- | ------------------------------------------------- |
| 2026-11-25 | Documented existing implementation for ATLAS-140. |

## Recommended follow-ups

- Header contains literal pixel/transition values in its CSS; audit against token-only guidance.
- Check duplicate content/IDs in consumer slot content because slots render twice.
- Active interaction has no distinct active treatment; report observed styling before changing it.
