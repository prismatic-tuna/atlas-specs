# Implementation Plan: atlas-vue Toast

**Branch**: `150-atlas-vue-toast` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/150-atlas-vue-toast/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Bring the `atlas-vue` Toast family to the spec. `useToast().toast({...})` queues a
short notification under an `AtlasToastProvider`. `AtlasToastViewport` shows up to
`max` of them in the top layer. Each `AtlasToastRoot` runs a state machine
(`open` → `closing` → `closed`) so its exit animation finishes before removal. Its
timer pauses while the viewport is hovered or focused, or the window is blurred.
Danger toasts are announced through an assertive region the viewport owns; other
variants go through the shared polite announcer. Focus never moves for an
announcement.

A Toast family **already exists** in `packages/libs/atlas-vue/src/components/Toast/`
and covers most behaviour. This plan is a **migration in place**:

- Add the `closing` state and move the machine into `machine.ts`.
- Move `useToast` into the family, with a named error outside a provider.
- Move polite announcements to the shared announcer.
- Fold `ToastViewportItem.vue` into the viewport.
- Add `toast.css`, `variants.ts`, `messages.ts` and family-local tests, as the
  Design requires.

Details: [research.md](./research.md).

## Technical Context

**Language/Version**: TypeScript 7; Vue 3.5 single-file components (`<script setup lang="ts">`)

**Primary Dependencies**: Vue 3.5, Tailwind CSS 4, class-variance-authority 0.7. From the package: `AtlasPrimitive` (`@atlas-vue/primitive`); `createContext`, `useControllable`, `useTopLayer`, `createMachine`, `useMachine`, `useAnnouncer`, `useAtlasId`, `useDescribedByParts`, `useDisabledControl` (`@atlas-vue/composables`); `useLocale` (`@atlas-vue/locale`); `AtlasIcon` (Icon family). No new runtime dependencies.

**Storage**: N/A (in-memory queue only)

**Testing**: Vitest 5; jsdom 27 per file (`// @vitest-environment jsdom`); fake timers; the shared axe-core accessibility helper from the family rules; a `vue-tsc` type test for AC-150-4. Run through `npm run test` and `npm run typecheck` in `packages/libs/atlas-vue/`, on GitHub-hosted Actions only.

**Target Platform**: Browsers `atlas-vue` already supports. Uses `popover="manual"` where available, with a Teleport to the top-layer host otherwise. SSR-safe (no `window`/`document` access at setup).

**Project Type**: Library (Vue component package in the monorepo)

**Performance Goals**: One timeout per running toast; none while paused or when `duration` is `Infinity`. No layout reads except reading title and description text once per announcement.

**Constraints**: Announcements must not move focus (R-150-6). Exit animations must finish before removal, and reduced motion must work (R-150-4). The viewport must be in the top layer (R-150-3). Fixed bundle-size caps must not be raised. Hosted CI only (G-1).

**Scale/Scope**: 1 family, 7 public components plus `useToast`, 1 CSS file, 1 machine, about 6 test files (AC-150-1 … AC-150-5).

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Applies  | Status | Notes                                                                                                                                                                                                         |
| -------------------------- | -------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | Yes      | PASS   | All checks in [quickstart.md](./quickstart.md) run on GitHub-hosted Actions. No local, VM or GKE runs. The package guide's "local checks are the gate" line conflicts; the constitution wins (research R-14). |
| G-2 No secrets in Git      | Marginal | PASS   | No credentials or env files.                                                                                                                                                                                  |
| G-3 Fail closed            | Yes      | PASS   | `useToast()` and every part throw a named error outside their provider or root (R-12). Missing preconditions stop the work instead of being stubbed (R-0).                                                    |
| G-4 Additive cloud IAM     | No       | N/A    | No infrastructure.                                                                                                                                                                                            |
| G-5 Approval gates         | Marginal | PASS   | Library change; no deploy. Existing review, spend and merge gates stay.                                                                                                                                       |
| G-6 One owner per contract | Yes      | PASS   | `atlas-vue` owns the Toast API ([contracts/toast.md](./contracts/toast.md)). Shared code is used only through `@atlas-vue/*` exports (`domain-imports`).                                                      |
| G-7 Reproducible builds    | Yes      | PASS   | No new dependencies here. jsdom and axe-core arrive pinned with the family-rules precondition.                                                                                                                |
| G-8 One spec, one concern  | Yes      | PASS   | This plan builds only the Toast family. Locale, lint and test-helper infrastructure are preconditions, not built here. No other spec is referenced.                                                           |
| Atlas execution and merge  | Yes      | PASS   | No agent-compute runs. Merge needs explicit owner authorisation and all gates.                                                                                                                                |

**Post-design re-check (after Phase 1)**: PASS. The design adds no dependencies or
infrastructure and keeps all validation on hosted CI. Moving `useToast` out of
`@atlas-vue/composables` changes an internal alias only; the root-entry export is
unchanged. No violations, so Complexity Tracking is empty.

## Project Structure

### Documentation (this feature)

```text
.specify/features/150-atlas-vue-toast/
├── spec.md              # Symlink to the approved spec (read-only)
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   └── toast.md         # Public API of the Toast family
└── tasks.md             # Phase 2 output (/speckit-tasks, not created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
└── src/
    ├── index.ts                     # root entry: useToast now from the Toast family
    ├── composables/
    │   ├── index.ts                 # drop useToast / inject/provideToastContext
    │   └── useToast.ts              # removed (moved into the family)
    ├── types/toast.ts               # removed or reduced; types move to the family (R-1)
    ├── styles/atlas-vue.css         # .atlas-toast-* rules removed (moved to toast.css)
    ├── tests/components/Toast/      # removed; tests move into the family
    └── components/Toast/
        ├── index.ts                 # parts, props types, useToast, toastVariants
        ├── context.ts               # internal root context (createContext)
        ├── ToastProvider.vue        # queue, window focus, announce routing
        ├── ToastViewport.vue        # top layer, ol/li, assertive region, pause inputs
        ├── ToastRoot.vue            # machine, timer, Escape, data-* state
        ├── ToastTitle.vue
        ├── ToastDescription.vue
        ├── ToastAction.vue          # altText required, ignoreBusy on
        ├── ToastClose.vue           # button, toast.closeLabel, X icon
        ├── ToastViewportItem.vue    # removed (folded into ToastViewport.vue)
        ├── useToast.ts              # provider context, toast(), dismiss(), named error
        ├── machine.ts               # visibility: open/closing/closed; timer region
        ├── toast.css                # @layer components { .atlas-toast { … } }
        ├── variants.ts              # toastVariants = cva(…)
        ├── messages.ts              # toast.label, toast.closeLabel on AtlasMessages
        └── tests/
            ├── queue.test.ts        # AC-150-1
            ├── timers.test.ts       # AC-150-2 (fake timers)
            ├── announce.test.ts     # AC-150-3
            ├── action.types.test.ts # AC-150-4 (vue-tsc)
            ├── a11y.test.ts         # AC-150-5
            ├── machine.test.ts      # R-150-4 transitions
            ├── ToastRoot.test.ts    # moved (SSR defaultOpen)
            └── ToastViewport.test.ts # moved (hidden when empty)

docs/components/Toast.md             # updated in the same PR
```

**Structure Decision**: One folder per family under
`packages/libs/atlas-vue/src/components/`, matching the spec's Design tree.
`context.ts` stays as an internal file, as in the other families. Tests sit in the
family's `tests/` folder as the Design shows; this needs owner confirmation against
the package guide (research R-13). The family is exported from the package root
entry.

## Implementation order (input for `/speckit-tasks`)

1. **Precondition check** (R-0). Stop and escalate if anything is missing.
2. Add `machine.ts` and `machine.test.ts`, with no UI wiring yet.
3. Move `useToast` and the provider context into the family; add the named error;
   update the composables and root exports.
4. Update `ToastRoot` to use the machine, the `closing` exit wait, and `data-state`.
5. Change the provider queue to `ToastRecord` with `open`; implement `dismiss`
   semantics (R-3).
6. Viewport: fold in the item, keep only the assertive region, route polite
   announcements to `useAnnouncer`.
7. Action and Close: `altText` dev warning, type test, defaults.
8. Add `variants.ts`, `toast.css` (move rules, add closing animation, reduced
   motion) and `messages.ts`.
9. Write the tests for AC-150-1 … AC-150-5; move the existing tests.
10. Update `docs/components/Toast.md`. Run all checks on hosted CI and record the
    results and head SHA in the PR.

## Open items for the owner

See the end of [research.md](./research.md): test location, the package guide's CI
wording, the central types barrel, and the R-0 preconditions.

## Complexity Tracking

No Constitution Check violations.
