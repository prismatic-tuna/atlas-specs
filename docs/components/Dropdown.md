# Dropdown

![Dropdown component record showing anatomy, variants, states, tokens and RTL](images/dropdown-board.png)

_Paper board "Dropdown — component record", approved by Tuan 2026-12-01._

Dropdown is a navigation disclosure with a trigger and a list of links.

Part: `AtlasDropdown`.

![Dropdown trigger inheriting its surrounding text color](images/disclosure-trigger-colour.png)

_Paper board “Fix 2 — Disclosure trigger colour”, approved by Tuan 2026-11-24._

## Purpose

Use Dropdown for a compact navigation disclosure with a trigger and navigation links. Use Disclosure for arbitrary expandable content; use a navigation menu pattern for a larger, structured navigation hierarchy.

## Visual specification

The trigger inherits surrounding text color. Dropdown selectors define layout and state, not a component-specific palette or typography tokens; its content positioning uses the existing shared positioning styles.

## Screenshots and states

![Dropdown default, hover, focus and active at mobile, tablet and desktop widths](images/dropdown-states.png)

Dropdown trigger at mobile 360px, tablet 768px (`md`), and desktop 1280px (`xl`), captured at 2x on 2026-11-25 from `components-dropdown--default`. Default, Hover, Focus, and Active rows are visible. Loading and Error are not supported; controlled/RTL/composed links are separately covered by `Dropdown.stories.ts`.

## API

`AtlasDropdown` props: `defaultOpen` (undefined), `disabled` (undefined), `text` (undefined), and `items` (empty array). `v-model:open` controls visibility. Named `trigger` slot replaces text; default slot replaces navigation links and receives a `close` callback. No emits are declared. `NavigationItem` is the navigation module's public type; see `types/navigation.ts` for its fields. Trigger interaction opens/closes the navigation and link activation closes it.

## CSS and responsive rules

`.atlas-dropdown` contains the toggle and content; content links use the navigation item styles. The family CSS has no dedicated responsive breakpoint or reduced-motion rule. RTL behavior is explicitly represented by a story. Verify small-screen overflow with longer link labels; no family-specific wrapping rule is declared.

## Vue examples

```vue
<script setup lang="ts">
import { AtlasDropdown } from "atlas-vue";
const items = [
  { label: "Overview", href: "/overview" },
  { label: "Guides", href: "/guides" },
];
</script>
<template><AtlasDropdown text="Documentation" :items="items" /></template>
```

## Change history

| Date       | Change                                                                       |
| ---------- | ---------------------------------------------------------------------------- |
| 2026-11-24 | Added source-based usage guidance (ATLAS-138); no component behavior change. |

## Recommended follow-ups

- Verify keyboard focus visibility and small-screen overflow for longer navigation labels.
- Confirm the complete `NavigationItem` shape from `types/navigation.ts` when documenting richer item content.
