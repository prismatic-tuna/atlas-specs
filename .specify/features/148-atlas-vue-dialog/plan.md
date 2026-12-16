# Implementation Plan: atlas-vue Dialog

**Branch**: `148-atlas-vue-dialog` | **Date**: 2026-12-11 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/148-atlas-vue-dialog/spec.md`
(symlink to `specs/148-atlas-vue-dialog.md`; read-only)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Deliver the `AtlasDialog*` family as a modal built on the native `<dialog>` and
`showModal()` (D-148-1), with drawer sides by logical edge (D-148-2), a
`closed → open → closing → closed` state machine that waits for exit
animations, close requests routed through the `v-model:open` model, and focus
returned to the trigger.

`packages/libs/atlas-vue/src/components/Dialog/` **already exists** and meets
part of the spec. This plan is therefore a **gap plan**: it keeps the working
parts and adds what is missing. Current state, read from source:

| Requirement                                                                                                      | Today                                                                                                                                  | Gap                                                                                     |
| ---------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| R-148-1 Root props / `v-model:open`                                                                              | Met (`DialogRoot.vue`, `useControllable`, `useAtlasId`)                                                                                | None                                                                                    |
| R-148-2 Trigger ARIA                                                                                             | Met (`DialogTrigger.vue`)                                                                                                              | Tests only                                                                              |
| R-148-3 Native `dialog` + `showModal()`; non-`dialog` warns once                                                 | `showModal()` met; non-`dialog` silently does nothing                                                                                  | Add the warning (once per page load)                                                    |
| R-148-4 `side` start/end; left/right alias warns once                                                            | Met (`warnIfDeprecatedDialogSide`, CSS)                                                                                                | None (tests already exist)                                                              |
| R-148-5 Escape / backdrop request close through the model                                                        | Mostly met; a close the browser forces (Escape pressed again, which `cancel.prevent` cannot stop) does not re-check the model's answer | Re-show the dialog when a controlled parent keeps it open                               |
| R-148-6 `closed`/`open`/`closing` machine; `data-state`; close after animations, or at once under reduced motion | Two-state machine; `data-state` comes from the model, not the machine; no exit wait                                                    | Add `machine.ts` with `closing`, wait for animations, and check reduced motion          |
| R-148-7 Focus return rule                                                                                        | Met only for closes the browser starts (`syncClosed`)                                                                                  | Apply the same rule on the machine's `closing → closed` transition for every close path |
| R-148-8 Close `button`, `ignoreBusy` default on                                                                  | Met (`DialogClose.vue`)                                                                                                                | Tests only                                                                              |
| R-148-9 Accessible name warns once                                                                               | Warns on every mount (`warnIfUnnamed`)                                                                                                 | Warn once per page load                                                                 |
| Design: `dialog.css` in family folder                                                                            | Rules live in `src/styles/atlas-vue.css` (lines ~674–762)                                                                              | Move them to `Dialog/dialog.css` and add closing/drawer motion                          |
| Design: `tests/`                                                                                                 | Only `src/tests/components/dialogSide.test.ts`                                                                                         | Add component and browser tests (see research R5, R6)                                   |

## Technical Context

**Language/Version**: TypeScript 7, Vue 3.5 SFCs (`<script setup lang="ts">`)

**Primary Dependencies**: Vue 3.5; class-variance-authority 0.7 (available, not needed by this family); `@atlas-vue/primitive` (`AtlasPrimitive`, `usePrimitiveElement`, `resolveElement`); `@atlas-vue/composables` (`createContext`, `useAtlasId`, `useControllable`, `useTopLayer`, `createMachine`, `useMachine`, `useDisabledControl`); `@atlas-vue/utils` dev warnings

**Storage**: N/A

**Testing**: Vitest 5 with jsdom 27 for component tests (per-file `@vitest-environment jsdom`; the package default stays `node`); focus-return test runs in a real browser (see research R5)

**Target Platform**: Browsers in `css-target.ts`: Chrome 120, Edge 120, Firefox 115, Safari 17. All of them support `HTMLDialogElement.showModal()` and `::backdrop`.

**Project Type**: Library (one component family in the `atlas-vue` package)

**Performance Goals**: Stay inside the fixed bundle-size caps in `packages/libs/atlas-vue/AGENTS.md`. Only the owner may change those caps.

**Constraints**: No JS focus trap (D-148-1). Logical sides only (D-148-2). No `../` imports (`domain-imports` lint). JSDoc on every public export. No `any`. Tests in `src/tests`. No new runtime dependencies (allowed: Vue, cva, clsx, ts-pattern).

**Scale/Scope**: 4 public parts, 1 internal machine module, 1 stylesheet, tests, `docs/components/Dialog.md` update.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                           | Status             | Notes                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------------ | ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only             | PASS (with note)   | Acceptance runs in the `quality` job of `.github/workflows/ci.yml` (`ubuntu-latest`, `npm test`). `packages/libs/atlas-vue/AGENTS.md` says "CI is currently disabled; these local checks are the gate". That conflicts with G-1 and the root `AGENTS.md`, which take precedence. No acceptance step in this plan relies on a local machine, a VM or the shared GKE cluster. |
| G-2 No secrets in Git          | PASS               | No configuration or credentials involved.                                                                                                                                                                                                                                                                                                                                   |
| G-3 Fail closed                | PASS               | A missing root context throws (`createContext`). A non-`dialog` element never opens as a fake modal; it warns instead.                                                                                                                                                                                                                                                      |
| G-4 Additive cloud IAM         | N/A                | No cloud changes.                                                                                                                                                                                                                                                                                                                                                           |
| G-5 Approval gates             | PASS               | Library change only; no deploy.                                                                                                                                                                                                                                                                                                                                             |
| G-6 One owner per contract     | PASS               | `atlas-vue` owns the public `AtlasDialog*` API (see contracts/).                                                                                                                                                                                                                                                                                                            |
| G-7 Reproducible builds        | PASS (conditional) | No new runtime dependencies. Research R5/R6 add at most dev dependencies, pinned in the lockfile, and only after reviewer sign-off.                                                                                                                                                                                                                                         |
| G-8 One spec, one concern      | PASS               | The plan names artifacts only, not other specs.                                                                                                                                                                                                                                                                                                                             |
| Execution & merge requirements | PASS               | No merge authority is assumed. Review, CodeRabbit and size-cap gates stay in place.                                                                                                                                                                                                                                                                                         |

**Post-design re-check (after Phase 1)**: PASS. The design adds no runtime
dependencies and no cloud, deploy or secret surface. G-1 is still met because
every check in quickstart.md runs on hosted Actions.

## Project Structure

### Documentation (this feature)

```text
.specify/features/148-atlas-vue-dialog/
├── spec.md              # symlink → specs/148-atlas-vue-dialog.md (approved; never edited)
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   └── dialog-components.md
└── tasks.md             # Phase 2 (/speckit-tasks; not created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
├── src/
│   ├── components/Dialog/
│   │   ├── index.ts            # exports parts + props types; imports ./dialog.css      [edit]
│   │   ├── context.ts          # DialogRootContext provide/inject                       [keep]
│   │   ├── DialogRoot.vue                                                              [keep]
│   │   ├── DialogTrigger.vue                                                           [keep]
│   │   ├── DialogContent.vue   # drive machine.ts; data-state from machine; warnings   [edit]
│   │   ├── DialogClose.vue                                                             [keep]
│   │   ├── machine.ts          # closed | open | closing                                [new]
│   │   └── dialog.css          # @layer components { .atlas-dialog-* }                  [new]
│   ├── styles/atlas-vue.css    # remove .atlas-dialog-* rules (moved)                   [edit]
│   ├── types/dialog.ts         # add DialogState; JSDoc contentId                       [edit]
│   ├── utils/devWarnings.ts    # warnIfNotDialog, once-guard for unnamed dialog         [edit]
│   └── tests/components/Dialog/
│       ├── dialog.test.ts          # jsdom component tests (AC-148-1, -2, -4, -5)        [new]
│       ├── dialogMachine.test.ts   # pure machine transitions                            [new]
│       └── dialogFocus.browser.test.ts  # Chromium focus return (AC-148-3)               [new]
└── vitest.config.ts            # add browser project for *.browser.test.ts (research R5) [edit]

docs/components/Dialog.md       # document closing state, reduced motion, warnings     [edit]
```

**Structure Decision**: Single-library layout. Everything stays inside the
existing `Dialog` family folder, following the family rules: one folder per
family, `Atlas<Family><Part>` names, `<family>.css` in `@layer components`, and
`data-*` state. The family has no built-in text, so it needs no `messages.ts`.
Side is a data attribute, not a cva variant, so it needs no `variants.ts`.
Tests go under `src/tests/components/Dialog/` because the package rule puts
all tests in `src/tests`. That is how this plan reads the spec's `tests/`
entry; see research R7.

## Complexity Tracking

No unjustified violations. The one deviation from the spec is a test runner
that the Stack does not list (research R5). It is recorded there with a
fallback that stays inside the Stack.
