# Checkbox

![Checkbox component record showing anatomy, variants, states, tokens and RTL](images/checkbox-board.png)

_Paper board "Checkbox — component record", approved by Tuan 2026-12-01._

Checkbox represents a single choice or a set of choices in a group.

Parts: `AtlasCheckbox`, `AtlasCheckboxGroupRoot`, `AtlasCheckboxGroupLabel`, `AtlasCheckboxGroupDescription`, and `AtlasCheckboxGroupMessage`.

![Checkbox control borders before and after the contrast change](images/control-border.png)

_Paper board “Fix 1 — Control border contrast”, approved by Tuan 2026-11-24._

![Group label typography before and after the font change](images/field-label-font.png)

_Paper board “Fix 3 — Label font family”, approved by Tuan 2026-11-24._

![Checkbox size, label alignment, and hit area](images/checkbox-radio-size.png)

_Paper board “Fix 6 — Checkbox and radio size”, approved by Tuan 2026-11-24._

## Purpose

Use `AtlasCheckbox` for an independent yes/no choice, including a tri-state standalone value, or compose the group parts for a set of related values. Use `AtlasRadioGroup` when choices are mutually exclusive. In groups, checked values are submitted under the group's `name`; a standalone checkbox defaults its submitted `value` to `on`.

## Visual specification

| Aspect           | Tokens and values                                                                                                                                                                                                                                                 |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Control          | Surface `--atlas-color-bg-surface-primary-default`, control border `--atlas-color-border-control`, checked fill `--atlas-color-bg-fill-primary-default`, inverse check `--atlas-color-text-inverse-default`; invalid border `--atlas-color-border-danger-default` |
| Focus / disabled | Accent outline `--atlas-color-border-accent-default`, 2px with 2px offset; disabled opacity `.5`                                                                                                                                                                  |
| Type and spacing | `--font-sans` fallback, `--text-sm` and paired line-height; group gap `calc(var(--spacing, 0.25rem) * 2)`; control 6 spacing units                                                                                                                                |
| Radius           | `--radius-sm` fallback `0.25rem`                                                                                                                                                                                                                                  |

## Screenshots and states

![Checkbox default and focus at mobile, tablet and desktop widths](images/checkbox-states.png)

Checkbox at mobile 360px, tablet 768px (`md`), and desktop 1280px (`xl`), captured at 2x on 2026-11-25 from `components-checkbox--standalone`. The control starts checked; only Default and Focus rows differ visually. Disabled and invalid are covered in `Checkbox.stories.ts` but not shown here. Loading is unsupported. Hover and Active have no visual change from Default.

## API

`AtlasCheckbox` takes shared field-control props (`as`, `asChild`, `id`, `disabled`, `invalid`, `required`, `aria-describedby`), plus `name`, `value` (default `on`), and `defaultChecked` (default `false`, boolean or `indeterminate`, read at setup). `v-model:checked` controls the checked state. Group root accepts `name`, `disabled`, `required`, `invalid`, `orientation` (`vertical` default), `requiredMessage` and `defaultValue` (initial string array); `v-model` controls values. Group label, description and message accept primitive props and render as `legend`, `p`, and `p`. There are no declared emits or named slots; default slots carry child content and native input events fall through.

## CSS and responsive rules

The checkbox is an appearance-reset inline grid, 6 spacing units square, with a check or dash mask for checked/indeterminate. Focus-visible has a 2px accent outline; invalid changes the inset control border and disabled reduces opacity. Group layout is grid; horizontal orientation wraps with flex. Label/control alignment uses `inline-flex`; no component-specific breakpoint or reduced-motion rule is present. Shared CSS uses some physical properties (`width`, `height`, `margin`, `border`, `padding`); follow up to assess logical equivalents.

## Vue examples

```vue
<script setup lang="ts">
import { ref } from "vue";
import { AtlasCheckbox } from "atlas-vue";
const accepted = ref(false);
</script>
<template>
  <label
    ><AtlasCheckbox v-model:checked="accepted" name="terms" /> Accept
    terms</label
  >
</template>
```

## Change history

| Date       | Change                                                                       |
| ---------- | ---------------------------------------------------------------------------- |
| 2026-11-24 | Added source-based usage guidance (ATLAS-138); no component behavior change. |

## Recommended follow-ups

- Add a distinct hover/active visual treatment if those states are required; current CSS does not distinguish them.
- Assess physical sizing/border properties for logical-property equivalents.
