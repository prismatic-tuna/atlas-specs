# Indicator

![Indicator component record showing status dot, count pill and corner placement](images/indicator-board.png)

_Paper board "Indicator — component record", approved by Tuan 2026-12-07._

Source: `components/Indicator/*.vue`, `types/indicator.ts`, styles in `src/styles/atlas-vue.css`, Storybook `stories/Indicator.stories.ts`.

## Purpose

Use Indicator for a decorative status dot or count/text pill, optionally positioned over a host using `AtlasIndicatorRoot`. It is not a live region; use an explicit live region or toast when dynamic changes must be announced.

## Visual specification

| Aspect     | Tokens and values                                                                                                                                     |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tone       | Semantic fill tokens for neutral, primary, success, warning, danger; text inverse except warning uses primary text                                    |
| Shape      | `--atlas-radius-pill`; root ring uses `--atlas-indicator-ring-width` and primary surface token                                                        |
| Dot sizes  | spacing ×2/3/4 for sm/md/lg                                                                                                                           |
| Pill sizes | spacing ×4/5/6 height, spacing-based min width and inline padding; text `--atlas-text-2xs`, `--text-xs` fallback .75rem, `--text-sm` fallback .875rem |
| Typeface   | `--font-sans` fallback system stack; weight 600, tabular numerals                                                                                     |
| Motion     | `ping` animation 1s; disabled under reduced motion                                                                                                    |

## Screenshots and states

![Indicator dot attached to a button at mobile, tablet and desktop widths](images/indicator-states.png)

DotOnButton story (`components-indicator--dot-on-button`), captured 2x on 2026-11-25 at mobile 360px, tablet 768px (`md`) and desktop 1280px (`xl`). Other stories cover dots/pills, five tones, corner placement, RTL, zero handling, processing, and accessible labels.

| State                                 | Status                                                         |
| ------------------------------------- | -------------------------------------------------------------- |
| Default                               | supported                                                      |
| Loading/processing                    | supported; ping animation when `processing`                    |
| Hover, Focus, Active, Disabled, Error | not supported; Indicator defines no interaction or error state |

## API

`AtlasIndicatorRoot`: `as` (default `span`), `asChild` (false), default slot. `AtlasIndicator`: `as` (default `span`), `asChild` (Primitive defaults), `placement` (`top-start`/`top-end`/`bottom-start`/`bottom-end`, default `top-end`), `tone` (neutral/primary/success/warning/danger, default danger), `size` (sm/md/lg, default md), `overlap` (rectangular/circular, default rectangular), `count?: number`, `max?: number` (default 99), `showZero?: boolean`, `processing?: boolean`, `label?: string`. Default slot content makes a pill and takes precedence over count. Count > max shows max+; zero is omitted unless showZero. Without label it is aria-hidden; with label the visible content is hidden from AT and label is visually hidden. No emits declared.

## CSS and responsive rules

Inline indicators are relative; direct children of root are absolutely positioned with corner placement and a surface-colored ring. Circular overlap uses 14% inset; rectangular uses 0%. Placement uses logical inline start/end with RTL transform counterparts. No responsive breakpoints. Processing ping is hidden for reduced motion.

## Vue examples

```vue
<script setup lang="ts">
import { AtlasAvatar, AtlasIndicator, AtlasIndicatorRoot } from "atlas-vue";
</script>

<template>
  <AtlasIndicatorRoot>
    <AtlasAvatar src="/people/ada.png" alt="Ada Lovelace" size="12" />
    <AtlasIndicator tone="success" overlap="circular" label="Online" />
  </AtlasIndicatorRoot>
</template>
```

## Change history

| Date       | Change                                                         |
| ---------- | -------------------------------------------------------------- |
| 2026-11-25 | Initial family doc (ATLAS-141); no component behavior changed. |

## Recommended follow-ups

- Validate large count pills on narrow hosts; `white-space: nowrap` and no wrapping/overflow policy can extend past a small host.
- RTL placement uses physical `top`/`bottom` for block-axis coordinates and logical inline properties, but translates with physical X/Y values and RTL mirror selectors; consider a logical-axis placement abstraction if this grows.
- Circular overlap's `14%` inset and the `1s` ping duration are hardcoded values rather than design tokens.
- Ensure processing ping and static dot are distinguishable in target themes; color/tone is the only non-motion visual difference.
