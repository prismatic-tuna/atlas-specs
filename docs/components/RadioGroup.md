# RadioGroup

![RadioGroup component record showing anatomy, variants, states, tokens and RTL](images/radiogroup-board.png)

_Paper board "RadioGroup — component record", approved by Tuan 2026-12-01._

RadioGroup lets a user select one value from a group of native radio controls.

Parts: `AtlasRadioGroupRoot`, `AtlasRadioGroupLabel`, `AtlasRadioGroupDescription`, `AtlasRadioGroupMessage`, and `AtlasRadioGroupItem`.

![Radio control borders before and after the contrast change](images/control-border.png)

_Paper board “Fix 1 — Control border contrast”, approved by Tuan 2026-11-24._

![Group label typography before and after the font change](images/field-label-font.png)

_Paper board “Fix 3 — Label font family”, approved by Tuan 2026-11-24._

![Radio size, label alignment, and hit area](images/checkbox-radio-size.png)

_Paper board “Fix 6 — Checkbox and radio size”, approved by Tuan 2026-11-24._

## Purpose

Use RadioGroup when exactly one option should be selected from a related set. Use Checkbox group when multiple values may be selected.

## Visual specification

| Aspect         | Tokens and values                                                                                                                                                                                              |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Control        | Surface `--atlas-color-bg-surface-primary-default`, control border `--atlas-color-border-control`, selected fill `--atlas-color-bg-fill-primary-default`; invalid border `--atlas-color-border-danger-default` |
| Focus/disabled | Accent 2px outline, 2px offset; disabled opacity `.5`                                                                                                                                                          |
| Type/spacing   | `--font-sans`, `--text-sm` with paired line-height; gap 2 spacing units, horizontal gap 4                                                                                                                      |
| Radius         | `--atlas-radius-pill`                                                                                                                                                                                          |

## Screenshots and states

![RadioGroup default, hover, focus and active at mobile, tablet and desktop widths](images/radiogroup-states.png)

Radio group at mobile 360px, tablet 768px (`md`), and desktop 1280px (`xl`), captured at 2x on 2026-11-25 from `components-radiogroup--standalone`. Default and Focus rows are shown; Hover and Active have no visual change from Default. Required/form validation, disabled, RTL, and nested-group cases are covered in other stories. Loading is unsupported.

## API

Root accepts primitive `as`/`asChild`, `name`, `disabled`, `required`, `invalid`, `orientation` (`vertical` default), and `defaultValue` (read once); `v-model` controls the selected string. Item requires `value` and accepts field-control props (`id`, disabled/invalid/required overrides, `aria-describedby`, primitive props). Group label, description, and message are primitive parts, defaulting to `legend`, `p`, and `p`. No declared emits or named slots; default slots compose items and native events fall through.

## CSS and responsive rules

Group is grid; horizontal orientation is wrapping flex. Items are 6 spacing units circular controls with checked fill, focus-visible ring, invalid inset border, and disabled opacity. Forced-colors mode restores native appearance. No responsive breakpoint or reduced-motion behavior is declared. Layout includes physical margin/border/padding properties.

## Vue examples

```vue
<script setup lang="ts">
import { ref } from "vue";
import { AtlasRadioGroupRoot, AtlasRadioGroupItem } from "atlas-vue";
const plan = ref("basic");
</script>
<template>
  <AtlasRadioGroupRoot v-model="plan" name="plan"
    ><label><AtlasRadioGroupItem value="basic" />Basic</label
    ><label
      ><AtlasRadioGroupItem value="team" />Team</label
    ></AtlasRadioGroupRoot
  >
</template>
```

## Change history

| Date       | Change                                                                       |
| ---------- | ---------------------------------------------------------------------------- |
| 2026-11-24 | Added source-based usage guidance (ATLAS-138); no component behavior change. |

## Recommended follow-ups

- Hover and active are visually identical to default; decide if a distinct treatment is needed.
- Assess physical group layout properties for logical equivalents.
