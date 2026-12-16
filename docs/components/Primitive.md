# Primitive

![Primitive component record showing default render and asChild element forwarding](images/primitive-board.png)

_Paper board "Primitive — component record", approved by Tuan 2026-12-07._

Source: `components/Primitive/Primitive.ts`, `Slot.ts`, `mergeSlotProps.ts`, `usePrimitiveElement.ts`, `types/primitive.ts`.

## Purpose

Internal render-as/slot helper used by atlas-vue components. It renders the requested native tag or Vue component, or with `asChild` merges its attrs and event handlers into exactly one meaningful child. It is not a styled UI component and should not be used as a public visual primitive.

## API

When both the child and Slot supply listeners for a native event, Vue dispatches the child listeners first. A child that prevents the default action skips the Slot listeners; a child that stops immediate propagation also skips the remaining child listeners.

`AtlasPrimitive` accepts `as?: AsTag | Component` (default `"div"`) and `asChild?: boolean` (default false), plus fallthrough attrs and a default slot. `AsTag` includes HTML element names, SVG element names, or arbitrary custom strings. It declares no emits. In `asChild` mode fragments are flattened and comments ignored; attrs merge only when exactly one non-text child remains. Otherwise children pass through unchanged and development builds warn if attrs could not be forwarded. HTML void tags render without children to avoid hydration mismatch.

## Vue examples

```vue
<script setup lang="ts">
import { AtlasPrimitive } from "atlas-vue";
</script>

<template>
  <AtlasPrimitive as="button" type="button">Save</AtlasPrimitive>
  <AtlasPrimitive as-child class="button"><button>Save</button></AtlasPrimitive>
</template>
```

## Change history

| Date       | Change                                                                           |
| ---------- | -------------------------------------------------------------------------------- |
| 2026-11-24 | Initial API-only internal helper doc (ATLAS-141); no component behavior changed. |

## Recommended follow-ups

- Keep the single-child and void-element constraints explicit in tests/examples; this helper intentionally has no screenshot or visual specification.
