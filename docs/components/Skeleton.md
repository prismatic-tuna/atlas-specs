# Skeleton

![Skeleton component record showing loading placeholder shapes](images/skeleton-board.png)

_Paper board "Skeleton — component record", approved by Tuan 2026-12-07._

Source: `components/Skeleton/Skeleton.vue`, `types/primitive.ts`, styles in `src/styles/atlas-vue.css`, Storybook `stories/Skeleton.stories.ts`.

## Purpose

Use Skeleton as a decorative placeholder while content is loading. It is hidden from assistive technology; announce loading on the containing region with `aria-busy` and an accessible name. It does not determine its own shape; consumer dimensions and radius utilities do.

## Visual specification

| Aspect  | Tokens and values                                      |
| ------- | ------------------------------------------------------ |
| Surface | `--atlas-color-bg-surface-tertiary-default`            |
| Radius  | `--radius-md` fallback 0.375rem                        |
| Motion  | `--animate-atlas-pulse`, disabled under reduced motion |

## Screenshots and states

![Skeleton card story at mobile, tablet and desktop widths](images/skeleton-states.png)

Card story (`components-skeleton--card`), captured 2x on 2026-11-25 at mobile 360px, tablet 768px (`md`) and desktop 1280px (`xl`). Composite shows the first skeleton shape; story also includes text lines. UtilityOverride demonstrates consumer styling.

| State                                 | Status                                                                  |
| ------------------------------------- | ----------------------------------------------------------------------- |
| Loading placeholder                   | supported                                                               |
| Hover, Focus, Active, Disabled, Error | not supported; decorative and aria-hidden, no interactive/error styling |

## API

Props: `as?: string | Component` (default `div`); `asChild?: boolean` (default false). Default slot permits nested placeholder shapes. No emits declared; attrs fall through. Rendered element includes `aria-hidden="true"`.

## CSS and responsive rules

`.atlas-skeleton` applies surface, radius, and pulse animation only. Dimensions are consumer-supplied; no built-in breakpoint or responsive rules. `prefers-reduced-motion: reduce` disables animation.

## Vue examples

```vue
<script setup lang="ts">
import { AtlasSkeleton } from "atlas-vue";
</script>

<template>
  <section aria-busy="true" aria-label="Loading profile">
    <AtlasSkeleton class="h-12 w-12 rounded-full" />
    <AtlasSkeleton class="mt-3 h-4 w-3/5" />
  </section>
</template>
```

## Change history

| Date       | Change                                                         |
| ---------- | -------------------------------------------------------------- |
| 2026-11-25 | Initial family doc (ATLAS-141); no component behavior changed. |

## Recommended follow-ups

- Verify consumer dimension utilities at mobile widths; Skeleton itself has no responsive sizing or overflow rules.
- Check that pulse versus static reduced-motion appearance remains distinguishable; reduced motion removes animation but preserves the same surface.
