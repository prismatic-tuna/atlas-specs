# Busy

![Busy component record showing busy scope and descendant controls](images/busy-board.png)

_Paper board "Busy — component record", approved by Tuan 2026-12-07._

Source: `components/Busy/BusyScope.vue`, `types/busy.ts`, `composables/useBusy.ts`, Storybook `stories/Busy.stories.ts`.

## Purpose

Use `AtlasBusyScope` to track promise-backed work and expose busy state to descendants. It can politely announce delayed work and an optional successful completion. It is behavioral infrastructure, not a spinner or visual progress indicator; pair it with consumer styling or a dedicated progress component.

## Visual specification

BusyScope itself has no visual styling tokens. It exposes `aria-busy`, `data-busy`, `data-loading`, and `data-state` (`busy`/`idle`) for consumers; it renders a polite status announcement when enabled. No color, typography, spacing, radius, or transition values are read by this component.

## Screenshots and states

![Busy scope story render at mobile, tablet and desktop widths](images/busy-states.png)

PersistentBusy story (`components-busy-scope--persistent-busy`), captured at 2x on 2026-11-25 for mobile 360px, tablet 768px (`md`) and desktop 1280px (`xl`). It captures the scope with `aria-busy="true"` and `data-busy`, status text, and a descendant button with `aria-disabled="true"`; BusyScope has no spinner or overlay of its own.

| State                          | Status                                                                                             |
| ------------------------------ | -------------------------------------------------------------------------------------------------- |
| Default/idle                   | supported; `data-state="idle"`                                                                     |
| Loading/busy                   | supported and captured in `PersistentBusy`; scope is busy and descendant button is blocked         |
| Error                          | not supported as a visual state; rejection suppresses done announcement, consumer handles error UI |
| Hover, Focus, Active, Disabled | not supported; scope is a wrapper and defines no interaction styling                               |

## API

Props: `as?: string | Component` (default `"div"`); `asChild?: boolean` (default false); `busy?: boolean` (default unset); `announce?: boolean` (default resolves to composable default, which enables announcement); `busyLabel?: string` (defaults to locale `busy.loading`, fallback `"Loading"`); `doneLabel?: string` (unset); `showDelay?: number` ms (default 150); `minDuration?: number` ms (default 400). Default slot receives `{ busy, blocked, track }`; `busy` is this scope's own activity, `blocked` includes parent scope state, `track(promise)` returns the same promise. No emits declared; attrs fall through to rendered element. Exposes same context.

## CSS and responsive rules

No component CSS or breakpoint rules. `useBusyScope` sets `aria-busy`, `data-busy`, `data-loading`, and `data-state`. Descendant controls can consume the scope; rejected work does not produce `doneLabel`. The delayed flag preserves loading for `minDuration`; announcements are throttled to five seconds in the composable.

## Vue examples

```vue
<script setup lang="ts">
import { AtlasBusyScope, AtlasButton } from "atlas-vue";
</script>

<template>
  <AtlasBusyScope v-slot="{ track }" busy-label="Saving">
    <AtlasButton @click="track(save())">Save</AtlasButton>
  </AtlasBusyScope>
</template>
```

## Change history

| Date       | Change                                                         |
| ---------- | -------------------------------------------------------------- |
| 2026-11-24 | Initial family doc (ATLAS-141); no component behavior changed. |

## Recommended follow-ups

- Scope has no own visual treatment and its blocked button remains visually identical; consumers must provide clear loading/error affordances, with responsive behavior.
- The busy state's only visible cue in the current example is small status text, which provides weak feedback; consider a consumer-level spinner or progress treatment.
