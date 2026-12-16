# FormField

![FormField component record showing anatomy, variants, states, tokens and RTL](images/formfield-board.png)

_Paper board "FormField — component record", approved by Tuan 2026-12-01._

FormField combines a label, control, description, and message into a field.

Parts: `AtlasFormField`, `AtlasFieldRoot`, `AtlasFieldLabel`, `AtlasFieldDescription`, and `AtlasFieldMessage`.

![Field label, description, and message typography](images/field-label-font.png)

_Paper board “Fix 3 — Label font family”, approved by Tuan 2026-11-24._

![Field label, control, message, and stack spacing](images/field-rhythm.png)

_Paper board “Fix 7 — Field vertical rhythm”, approved by Tuan 2026-11-24._

## Purpose

Use `AtlasFormField` to pair one control with its label, description, and validation message. Use the lower-level `AtlasFieldRoot` parts when those elements need custom markup or layout. Checkbox and radio groups have their own group label/description/message parts.

## Visual specification

| Aspect              | Tokens and values                                                                                                                  |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Label               | `--font-sans` fallback, `--text-sm` with paired line height, weight 500, `--atlas-color-text-primary-default`                      |
| Description/message | `--text-sm` with paired line-height; secondary `--atlas-color-text-secondary-default`; message `--atlas-color-text-danger-default` |
| Rhythm              | `.atlas-field` grid gap `calc(var(--spacing, 0.25rem) * 2)`; checkbox field has special grid placement                             |

## Screenshots and states

![FormField default, hover, focus and active at mobile, tablet and desktop widths](images/formfield-states.png)

Field layout at mobile 360px, tablet 768px (`md`), and desktop 1280px (`xl`), captured at 2x on 2026-11-25 from `components-formfield--with-props`. Default and Focus rows are shown. Active has no visual change from Focus; Hover has no visual change from Default. Error and disabled behavior is exercised by stories through the nested control; the field itself has no loading state.

## API

Root props: `controlId`, `disabled`, `invalid`, `required` plus primitive `as`/`asChild`. `AtlasFormField` adds `label`, `description`, and `message`; its default slot is the control and its `label`, `description`, and `message` slots override corresponding prop content (see `FormField.vue`). Parts take primitive props; label supports `id` and defaults to a label element, description/message default to `p`. No emits are declared. Field context associates generated/control ids and description/message ids and propagates disabled, invalid, and required semantics.

## CSS and responsive rules

`.atlas-field` uses a grid with spacing-token gap; checkbox-specific selectors arrange checkbox and label inline and put descriptive content on the next row. Typography uses font/text tokens above. No family breakpoints or reduced-motion styles are declared. CSS includes physical properties such as `margin`, `padding`, and `border`; consider logical properties.

## Vue examples

```vue
<script setup lang="ts">
import { AtlasFormField, AtlasInput } from "atlas-vue";
</script>
<template>
  <AtlasFormField label="Email" description="Used for account updates."
    ><AtlasInput type="email" name="email"
  /></AtlasFormField>
</template>
```

## Change history

| Date       | Change                                                                       |
| ---------- | ---------------------------------------------------------------------------- |
| 2026-11-24 | Added source-based usage guidance (ATLAS-138); no component behavior change. |

## Recommended follow-ups

- Audit physical layout properties for RTL-aware logical properties.
- Verify visible focus remains provided by the nested control, rather than assuming the field wrapper indicates focus.
