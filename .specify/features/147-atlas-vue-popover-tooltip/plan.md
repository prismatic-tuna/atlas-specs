# Implementation Plan: atlas-vue anchored overlays: Popover and Tooltip

**Branch**: `147-atlas-vue-popover-tooltip` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/147-atlas-vue-popover-tooltip/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Add two component families to `atlas-vue`, both shown above the page and anchored to a trigger:

- **Popover** (`AtlasPopoverRoot`, `AtlasPopoverTrigger`, `AtlasPopoverContent`, `AtlasPopoverClose`) is a non-modal `role="dialog"`. It takes focus when it opens. It closes on Escape, on a press outside it, or when focus leaves both the trigger and the content. Escape and Close send focus back to the trigger.
- **Tooltip** (`AtlasTooltipProvider`, `AtlasTooltipRoot`, `AtlasTooltipTrigger`, `AtlasTooltipContent`) is a non-interactive `role="tooltip"`. It opens after a delay on pointer hover and at once on keyboard focus, and never on touch. It has a skip-delay window shared through the provider and a 150 ms grace period on pointer leave.

Neither family adds new low-level code. Both are built on the existing `@atlas-vue/composables` (`createContext`, `useAtlasId`, `useControllable`, `useDismiss`, `useAnchoredLayer`, `usePresence`), on `AtlasPrimitive`, and on `useDisabledControl` from the Busy family. The content renders in the browser top layer. It is placed with CSS anchor positioning, with flip, and falls back to measured positioning where anchor positioning is missing. Each family follows the component family rules (folder, `index.ts`, `<family>.css` in `@layer components`, `data-*` state). Details: [research.md](./research.md).

## Technical Context

**Language/Version**: TypeScript 7; Vue 3.5 single-file components (`<script setup lang="ts">`)

**Primary Dependencies**: Vue 3.5, Tailwind CSS 4, class-variance-authority 0.7 (not needed here, see research R-11), `@atlas-vue/primitive` (`AtlasPrimitive`), `@atlas-vue/composables` (`createContext`, `useAtlasId`, `useControllable`, `useDismiss`, `useAnchoredLayer`, `usePresence`), and `useDisabledControl` from the Busy family. No new runtime or dev dependencies.

**Storage**: N/A

**Testing**: Vitest 5 with jsdom 27 for component tests (fake timers for tooltip delays, accessibility checks). Vitest browser tests for flip/overflow (AC-147-5). Everything runs through `npm run test` in `packages/libs/atlas-vue/` on GitHub-hosted Actions only.

**Target Platform**: The browsers `atlas-vue` already supports. Anchor positioning is used where present, with measured fallback otherwise (spec Risks).

**Project Type**: Library (Vue component package inside the monorepo)

**Performance Goals**: No layout work while closed. Tooltip delay timers are exact (700 ms default, 300 ms skip window, 150 ms grace). Fallback positioning runs at most once per animation frame while open (handled by `useAnchoredLayer`).

**Constraints**: Content renders in the top layer, with no portal and no z-index (D-147-3). Focus logic must work inside a shadow root (R-147-3). Tooltip content must contain nothing focusable (R-147-7). Tooltips never open on touch (D-147-1). Builds and tests run on hosted CI only (G-1).

**Scale/Scope**: 2 families, 8 public components, 2 CSS files, and tests for each family (AC-147-1 … AC-147-6).

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Applies  | Status | Notes                                                                                                                                                                                                                                                                |
| -------------------------- | -------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | Yes      | PASS   | All AC commands (`npm run test`, browser tests) run on GitHub-hosted Actions. The quickstart does not tell anyone to run on agent compute, a developer VM or the shared GKE cluster.                                                                                 |
| G-2 No secrets in Git      | Marginal | PASS   | No credentials or env files involved.                                                                                                                                                                                                                                |
| G-3 Fail closed            | Yes      | PASS   | `AtlasTooltipRoot` without an `AtlasTooltipProvider` and any part used outside its root throw a clear error through `createContext`, with no silent defaults (research R-1).                                                                                         |
| G-4 Additive cloud IAM     | No       | N/A    | No infrastructure.                                                                                                                                                                                                                                                   |
| G-5 Approval gates         | Marginal | PASS   | Library change; no deploy. Existing review and merge gates stay in place.                                                                                                                                                                                            |
| G-6 One owner per contract | Yes      | PASS   | The public component API is owned by `atlas-vue` ([contracts/](./contracts/)). Composables are consumed only through `@atlas-vue/composables` and `@atlas-vue/primitive` exports, and `useDisabledControl` through the Busy family's export (`domain-imports` lint). |
| G-7 Reproducible builds    | Yes      | PASS   | No new dependencies; the lockfile is unchanged.                                                                                                                                                                                                                      |
| G-8 One spec, one concern  | Yes      | PASS   | This plan names concrete artifacts only and does not reference other specs.                                                                                                                                                                                          |
| Atlas execution and merge  | Yes      | PASS   | No local or agent-compute test runs. A merge needs explicit owner authorisation.                                                                                                                                                                                     |

**Post-design re-check (after Phase 1)**: PASS. The design adds no dependencies and no infrastructure, adds a fail-closed provider requirement, and keeps all validation on hosted CI. No violations, so Complexity Tracking is empty.

## Project Structure

### Documentation (this feature)

```text
.specify/features/147-atlas-vue-popover-tooltip/
├── spec.md              # Symlink to the approved spec (read-only)
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   ├── popover.md       # Public API of the Popover family
│   └── tooltip.md       # Public API of the Tooltip family
└── tasks.md             # Phase 2 output (/speckit-tasks, not created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
└── src/
    ├── index.ts                     # root entry: add Popover and Tooltip exports
    └── components/
        ├── Popover/
        │   ├── index.ts             # parts + props types
        │   ├── context.ts           # PopoverRootContext via createContext
        │   ├── PopoverRoot.vue
        │   ├── PopoverTrigger.vue
        │   ├── PopoverContent.vue
        │   ├── PopoverClose.vue
        │   ├── popover.css          # @layer components { .atlas-popover { … } }
        │   └── tests/
        │       ├── popover.test.ts          # AC-147-1, AC-147-6 (jsdom)
        │       ├── popover.shadow.test.ts   # AC-147-2 (jsdom, shadow root)
        │       └── popover.browser.test.ts  # AC-147-5 (browser)
        └── Tooltip/
            ├── index.ts             # parts + props types
            ├── context.ts           # TooltipProviderContext, TooltipRootContext
            ├── TooltipProvider.vue
            ├── TooltipRoot.vue
            ├── TooltipTrigger.vue
            ├── TooltipContent.vue
            ├── tooltip.css          # @layer components { .atlas-tooltip { … } }
            └── tests/
                ├── tooltip.test.ts          # AC-147-3, AC-147-4, AC-147-6 (jsdom, fake timers)
                └── tooltip.browser.test.ts  # AC-147-5 (browser)
```

**Structure Decision**: One folder per family under `packages/libs/atlas-vue/src/components/`, as the spec's Design section and the family rules require. A `context.ts` per family holds the `createContext` pair. It is internal and not exported from `index.ts`. There is no `variants.ts` or `messages.ts`: neither family has style variants or text of its own (research R-11). Both families are exported from the package root entry.

## Complexity Tracking

No Constitution Check violations.
