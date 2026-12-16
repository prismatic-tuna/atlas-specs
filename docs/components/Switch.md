# Switch

![Switch component record showing anatomy, variants, states, tokens and RTL](images/switch-board.png)

_Paper board "Switch — component record", approved by Tuan 2026-12-01._

Switch is a native form control for an on or off setting.

Part: `AtlasSwitch`.

![Switch track and thumb dimensions](images/switch-size.png)

_Paper board “Fix 5 — Switch target size”, approved by Tuan 2026-11-24._

![Switch off-state contrast options, with the neutral filled track approved](images/switch-off-contrast.png)

_Paper board “A clearer off state”, approved by Tuan 2026-11-24._
Use Switch for an immediate on/off setting, such as enabling alerts. Use Checkbox when the choice is part of a form that is explicitly submitted or when the label is a statement requiring agreement.

## Visual specification

| Aspect                 | Tokens and values                                                                                          |
| ---------------------- | ---------------------------------------------------------------------------------------------------------- |
| Off track              | `--atlas-color-bg-fill-neutral-default`                                                                    |
| On track               | `--atlas-color-bg-fill-primary-default`                                                                    |
| Thumb                  | `--atlas-color-bg-surface-primary-default`; pill radius `--atlas-radius-pill`                              |
| Size/animation         | Track 11×6 spacing units, thumb 5 units; 150ms inset-inline-start transition                               |
| Focus/invalid/disabled | Accent 2px outline, 2px offset; danger border `--atlas-color-border-danger-default`; disabled opacity `.5` |

## Screenshots and states

![Switch on and off states at mobile, tablet and desktop widths](images/switch-states.png)

Switch on and off states at mobile 360px, tablet 768px (`md`), and desktop 1280px (`xl`), captured at 2x on 2026-11-25 from `components-switch--standalone`. The off track uses the shipped dark neutral fill. Disabled/invalid, form, RTL, and refused change are covered in other stories. Loading is unsupported.

## API

Switch inherits field-control props (`as`, `asChild`, `id`, `disabled`, `invalid`, `required`, `aria-describedby`) and adds `name`, `value`, and `defaultChecked` (false, read once). `v-model:checked` controls the boolean state. No named slots or declared emits; default input events and attributes fall through.

## CSS and responsive rules

`.atlas-switch` is 11×6 spacing units; `data-state="checked"` changes track fill and shifts the thumb using logical `inset-inline-start`. `:focus-visible`, `data-invalid`, and `data-disabled` define the respective states. Reduced motion disables thumb transition. No breakpoint is defined. Physical width/height/margin/border remain in use; consider logical sizing properties.

## Vue examples

```vue
<script setup lang="ts">
import { ref } from "vue";
import { AtlasSwitch } from "atlas-vue";
const alerts = ref(false);
</script>
<template>
  <label
    ><AtlasSwitch v-model:checked="alerts" name="alerts" />Email alerts</label
  >
</template>
```

## Change history

| Date       | Change                                                                       |
| ---------- | ---------------------------------------------------------------------------- |
| 2026-11-24 | Added source-based usage guidance (ATLAS-138); no component behavior change. |

## Recommended follow-ups

- Off-state contrast fix shipped in #150.
- Hover and active have no distinct styles; decide if explicit treatments are needed.
- Assess physical sizing properties for logical equivalents.
