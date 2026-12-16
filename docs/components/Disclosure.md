# Disclosure

![Disclosure component record showing anatomy, variants, states, tokens and RTL](images/disclosure-board.png)

_Paper board "Disclosure — component record", approved by Tuan 2026-12-01._

Disclosure reveals or hides content with a trigger.

Parts: `AtlasDisclosureRoot`, `AtlasDisclosureTrigger`, and `AtlasDisclosureContent`.

![Disclosure trigger inheriting text color on light and dark surfaces](images/disclosure-trigger-colour.png)

_Paper board “Fix 2 — Disclosure trigger colour”, approved by Tuan 2026-11-24._

## Purpose

Use Disclosure for a single expandable section whose trigger and content belong together. Use Tabs for switching among peer panels; use Accordion when multiple disclosures need coordinated behavior.

## Visual specification

The component CSS styles state and layout rather than prescribing a complete visual theme. Trigger text inherits its surrounding color. Content uses the `data-state` attribute; no color, typography, spacing, radius, or transition tokens are consumed by these selectors.

## Screenshots and states

![Disclosure default, hover, focus and active at mobile, tablet and desktop widths](images/disclosure-states.png)

Disclosure trigger and outside content at mobile 360px, tablet 768px (`md`), and desktop 1280px (`xl`), captured at 2x on 2026-11-25 from `components-disclosure--default`. The labels remain fully visible. Loading and Error are not supported; Disabled is covered in the stories. Open/closed are exposed as `data-state`.

## API

Root takes primitive props (`as`, `asChild`), `defaultOpen` (false, read once), `disabled` (unset), and `contentId`; `v-model:open` controls state. Trigger accepts primitive props and defaults to `button`. Content accepts primitive props and `forceMount` (false); force mount suppresses `hidden` and marks `data-force-mount`. There are no declared emits or named slots; the default slot composes trigger/content.

## CSS and responsive rules

Closed content is hidden unless force-mounted; state is emitted as `data-state`. No component-specific breakpoints or reduced-motion rules exist. Visibility/animation for force-mounted content is consumer-owned. The trigger uses no dedicated focus styling; verify inherited/native focus remains visible in consumer resets.

## Vue examples

```vue
<script setup lang="ts">
import {
  AtlasDisclosureRoot,
  AtlasDisclosureTrigger,
  AtlasDisclosureContent,
} from "atlas-vue";
</script>
<template>
  <AtlasDisclosureRoot
    ><AtlasDisclosureTrigger>Details</AtlasDisclosureTrigger
    ><AtlasDisclosureContent
      >Additional information.</AtlasDisclosureContent
    ></AtlasDisclosureRoot
  >
</template>
```

## Change history

| Date       | Change                                                                       |
| ---------- | ---------------------------------------------------------------------------- |
| 2026-11-24 | Added source-based usage guidance (ATLAS-138); no component behavior change. |

## Recommended follow-ups

- Add/verify a visible focus indicator for the trigger; the family CSS has no focus rule.
- Closed/open appearance depends on consumer styling; document or provide a distinct transition if needed.
- The trigger's hover and active states look the same; consider adding a distinct active treatment.
