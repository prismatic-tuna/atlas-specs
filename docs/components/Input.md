# Input

![Input component record showing anatomy, variants, states, tokens and RTL](images/input-board.png)

_Paper board "Input — component record", approved by Tuan 2026-12-01._

Inputs collect text, dates, and times through native form controls.

Parts: `AtlasInput`, `AtlasTextarea`, `AtlasInputDate`, and `AtlasInputTime`.

![Input control borders before and after the contrast change](images/control-border.png)

_Paper board “Fix 1 — Control border contrast”, approved by Tuan 2026-11-24._

## Purpose

Use `AtlasInput` for one-line text and `AtlasTextarea` for multi-line text; use `AtlasInputDate` and `AtlasInputTime` for native date/time values. Use `AtlasSelect` for a finite set of predefined choices.

## Visual specification

| Aspect         | Tokens and values                                                                                                                                                                                                                                                                     |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Color          | Surface `--atlas-color-bg-surface-primary-default`, text `--atlas-color-text-primary-default`, control border `--atlas-color-border-control`; placeholder `--atlas-color-text-tertiary-default`; invalid border `--atlas-color-border-danger-default`; disabled surface/text tertiary |
| Focus          | `--atlas-color-border-accent-default`, 2px outline with 2px offset                                                                                                                                                                                                                    |
| Typography     | `--font-sans` fallback, `--text-sm` and paired line-height                                                                                                                                                                                                                            |
| Spacing/radius | Padding `2` and `3` spacing units; `--radius-md` fallback `.375rem`                                                                                                                                                                                                                   |

## Screenshots and states

![Input default, hover, focus and active at mobile, tablet and desktop widths](images/input-states.png)

Input at mobile 360px, tablet 768px (`md`), and desktop 1280px (`xl`), captured at 2x on 2026-11-25 from `components-input--standalone`. The story starts with a composed value. Default and Focus rows are shown. Active has no visual change from Focus; Hover has no visual change from Default. Invalid/required, disabled, textarea, and field-associated variants are covered separately. Loading is unsupported.

## API

All inputs inherit field-control props: primitive `as`/`asChild`, `id`, `disabled`, `invalid`, `required`, and `aria-describedby`. Input and textarea support `defaultValue` (read once) and `v-model`; temporal controls additionally support `name`, `min`, `max`, and `step`. `AtlasInputDate` and `AtlasInputTime` default to native `date` and `time` types. No declared emits or named slots; native events and attrs fall through.

## CSS and responsive rules

`.atlas-input` is block and width 100%; it uses control tokens above and focus/invalid/disabled data attributes. No family breakpoint or reduced-motion rule is declared. Physical `padding` and border properties remain in use; assess logical-property equivalents.

## Vue examples

```vue
<script setup lang="ts">
import { ref } from "vue";
import { AtlasInput } from "atlas-vue";
const email = ref("");
</script>
<template>
  <AtlasInput v-model="email" type="email" name="email" required />
</template>
```

## Change history

| Date       | Change                                                                       |
| ---------- | ---------------------------------------------------------------------------- |
| 2026-11-24 | Added source-based usage guidance (ATLAS-138); no component behavior change. |

## Recommended follow-ups

- Audit physical padding and sizing properties for logical properties.
- Hover and active have no distinct styles; decide whether explicit treatment is needed.
