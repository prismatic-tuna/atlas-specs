# Select

![Select component record showing anatomy, variants, states, tokens and RTL](images/select-board.png)

_Paper board "Select — component record", approved by Tuan 2026-12-01._

Select provides a native selection control with options and groups.

Parts: `AtlasSelect`, `AtlasSelectOption`, and `AtlasSelectGroup`.

![Select control borders before and after the contrast change](images/control-border.png)

_Paper board “Fix 1 — Control border contrast”, approved by Tuan 2026-11-24._

## Purpose

Use Select for a native single-choice control with a finite option list. Use RadioGroup when the choices should remain visible without opening a native picker; use Input for free-form entry.

## Visual specification

| Aspect         | Tokens and values                                                                                                                                                                                                                         |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Color          | Surface `--atlas-color-bg-surface-primary-default`, text `--atlas-color-text-primary-default`, border `--atlas-color-border-control`; placeholder tertiary; invalid `--atlas-color-border-danger-default`; disabled surface/text tertiary |
| Focus          | Accent 2px outline with 2px offset                                                                                                                                                                                                        |
| Typography     | `--font-sans`, `--text-sm` with paired line-height                                                                                                                                                                                        |
| Spacing/radius | 2/3 spacing-unit padding; `--radius-md` fallback `.375rem`; enhanced picker padding 1 spacing unit                                                                                                                                        |

## Screenshots and states

![Select default, hover, focus and active at mobile, tablet and desktop widths](images/select-states.png)

Select at mobile 360px, tablet 768px (`md`), and desktop 1280px (`xl`), captured at 2x on 2026-11-25 from `components-select--standalone`. Default and Active are shown; Focus and Hover have no visual change from Default in this browser capture. Slot options, fallback, required/field, refused change, and typeahead are covered in other stories. Loading is unsupported; picker popup visuals vary by browser.

## API

`AtlasSelect` inherits field-control props and adds `name`, `placeholder`, `defaultValue` (read once), and `options` (`{ value, label, disabled? }[]`). `v-model` controls the selected value. Option takes required `value`, optional `disabled`; group takes required `label`. Option and group default to native `option` and `optgroup`. No declared emits or named slots; default slot supports native options/groups and native events fall through.

## CSS and responsive rules

`.atlas-select` is full-width and styled as a native select. When `appearance: base-select` is supported, CSS styles its picker, hover/focus options, and selected option; otherwise browser-native rendering is retained. No breakpoint or reduced-motion rule is present. Physical padding/border properties are used.

## Vue examples

```vue
<script setup lang="ts">
import { ref } from "vue";
import { AtlasSelect } from "atlas-vue";
const plan = ref("");
const options = [
  { value: "basic", label: "Basic" },
  { value: "team", label: "Team" },
];
</script>
<template>
  <AtlasSelect
    v-model="plan"
    name="plan"
    placeholder="Choose a plan"
    :options="options"
  />
</template>
```

## Change history

| Date       | Change                                                                       |
| ---------- | ---------------------------------------------------------------------------- |
| 2026-11-24 | Added source-based usage guidance (ATLAS-138); no component behavior change. |

## Recommended follow-ups

- Verify picker focus/hover appearance across browsers because enhanced picker styling is conditional.
- Audit physical padding properties for logical equivalents.
