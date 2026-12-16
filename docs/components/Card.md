# Card

![Card component record showing header, content and footer](images/card-board.png)

_Paper board "Card — component record", approved by Tuan 2026-12-07._

Source: `components/Card/*.vue`, `types/primitive.ts`, styles in `src/styles/atlas-vue.css`, Storybook `stories/Card.stories.ts`.

## Purpose

Use Card as a non-interactive content container with optional header, content, and footer regions. It is not an interactive selectable card; use a link or button for an action and preserve its semantic element with `as`/`asChild`.

## Visual specification

| Aspect           | Tokens and values                                                                                   |
| ---------------- | --------------------------------------------------------------------------------------------------- |
| Border           | `--atlas-color-border-inverse-tertiary-default`, 1px                                                |
| Surface and text | `--atlas-color-bg-surface-inverse-slate-default`, `--atlas-color-text-inverse-default`              |
| Type             | `--font-sans` with system fallback; `--text-base` fallback 1rem and paired line-height fallback 1.5 |
| Radius           | `--radius-lg` fallback 0.5rem                                                                       |
| Part padding     | `--spacing` fallback 0.25rem × 4                                                                    |

## Screenshots and states

![Card default composition at mobile, tablet and desktop widths](images/card-states.png)

Default story (`components-card--default`), captured 2x on 2026-11-25 at mobile 360px, tablet 768px (`md`) and desktop 1280px (`xl`). Other stories show content-only and semantic/as-child composition.

| State                                          | Status                                             |
| ---------------------------------------------- | -------------------------------------------------- |
| Default                                        | supported                                          |
| Hover, Focus, Active, Disabled, Loading, Error | not supported; Card declares no interactive states |

## API

`AtlasCardRoot`, `AtlasCardHeader`, `AtlasCardContent`, `AtlasCardFooter` each accept `as?: string | Component` (default `"div"`) and `asChild?: boolean` (default false), and expose a default slot. No emits are declared; native events/attrs fall through.

## CSS and responsive rules

`.atlas-card` is full-width, border-box, column flex. Header/content/footer each use spacing ×4 padding; header has a bottom border and footer a top border. No breakpoint, hover, focus, or motion rules are defined. Logical properties are not needed by the current CSS.

## Vue examples

```vue
<script setup lang="ts">
import {
  AtlasCardRoot,
  AtlasCardHeader,
  AtlasCardContent,
  AtlasCardFooter,
} from "atlas-vue";
</script>

<template>
  <AtlasCardRoot as="article">
    <AtlasCardHeader><h2>Project overview</h2></AtlasCardHeader>
    <AtlasCardContent>Keep notes and resources together.</AtlasCardContent>
    <AtlasCardFooter>Updated today</AtlasCardFooter>
  </AtlasCardRoot>
</template>
```

## Change history

| Date       | Change                                                         |
| ---------- | -------------------------------------------------------------- |
| 2026-11-25 | Initial family doc (ATLAS-141); no component behavior changed. |

## Recommended follow-ups

- Current inverse slate surface and inverse text may appear identical across states by design; there are no hover/focus state styles. Keep interaction affordances in the actual interactive child.
- Validate long unbreakable content at narrow widths; Card sets width 100% but no overflow policy.
- Border width (`1px`) is hardcoded rather than tokenized; consider a border-width token if the design system needs coordinated scaling.
