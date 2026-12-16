# Implementation Plan: atlas-vue Disclosure

**Branch**: `146-atlas-vue-disclosure` | **Date**: 2026-12-11 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/146-atlas-vue-disclosure/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Deliver the `AtlasDisclosureRoot` / `AtlasDisclosureTrigger` / `AtlasDisclosureContent`
family in `packages/libs/atlas-vue/src/components/Disclosure/` to the spec's WAI-ARIA
disclosure contract: `v-model:open` or `defaultOpen`, a `button` trigger with
`aria-expanded`/`aria-controls`/`data-state`, closed content **unmounted** by default and
kept mounted with `hidden` under `forceMount`, and `disabled` blocking toggling with
`data-disabled` on every part.

The family **already exists** and is used by `AtlasDropdown`, `AtlasHeaderProductMenu`
and `AtlasNavbar`. This plan is therefore a gap-closing plan, not a greenfield build.
The current code differs from the approved spec in four places, which drive the work
(details in [research.md](research.md)):

| Gap               | Current behaviour                                                 | Spec                                                             | Requirement        |
| ----------------- | ----------------------------------------------------------------- | ---------------------------------------------------------------- | ------------------ |
| G1 Dismissal      | Root calls `useDismiss` (outside click / Escape close)            | Only the trigger closes                                          | D-146-2            |
| G2 Closed content | Always mounted, gets `hidden`                                     | Unmounted while closed                                           | R-146-3, D-146-1   |
| G3 `forceMount`   | Suppresses `hidden`; visibility left to consumer CSS              | Stays mounted **with** `hidden` while closed, `data-force-mount` | R-146-3            |
| G4 Family files   | Rules live in `src/styles/atlas-vue.css`; no family CSS; no tests | `disclosure.css` in `@layer components`, tests                   | Design, AC-146-1…4 |

Already compliant, kept as is: R-146-1 (props, `useControllable`, `useAtlasId`),
R-146-2 (trigger attributes; `useDisabledControl` supplies native `disabled` and
`data-disabled`), R-146-4 on Root and Content, and root-entry export through
`src/components/index.ts`.

## Technical Context

**Language/Version**: TypeScript 7, Vue 3.5 SFCs (`<script setup lang="ts">`)

**Primary Dependencies**: Vue 3.5, Vite 8, Tailwind CSS 4, class-variance-authority 0.7
(not needed by this family: no variants); internal `AtlasPrimitive` (`@atlas-vue/primitive`),
`createContext`, `useAtlasId`, `useControllable`, `useDisabledControl` (`@atlas-vue/composables`)

**Storage**: N/A

**Testing**: Vitest 5 with jsdom 27 (per-file `// @vitest-environment jsdom`) and axe-core
for accessibility checks; mounted with Vue's `createApp` (no extra test library). See research R5.

**Target Platform**: Evergreen browsers; component library consumed via the `atlas-vue` root entry

**Project Type**: Library (Vue component family inside the `atlas-vue` package of the monorepo)

**Performance Goals**: No regression of the fixed bundle-size caps in
`packages/libs/atlas-vue/AGENTS.md`; removing `useDismiss` from Root should reduce, not grow, bytes

**Constraints**: `domain-imports` lint (`@atlas-vue/...` aliases, no `../`); JSDoc on every
public export; no `any`; no user-visible text (so no `messages.ts`); no variants (so no
`variants.ts`); size caps are owner-only and never raised by the implementer

**Scale/Scope**: 3 SFCs, 1 context module, 1 types module, 1 family CSS file, 1 docs page,
3 consuming families checked for regressions, ~4 test files

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Status                     | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| -------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| G-1 Hosted CI only         | PASS (with conflict noted) | All lint/typecheck/build/test/size checks run on GitHub-hosted Actions. `packages/libs/atlas-vue/AGENTS.md` says "CI is currently disabled; these local checks are the gate". That conflicts with G-1 and the root `AGENTS.md`, which take precedence. If hosted Actions is unavailable, queue or escalate. Do not run checks on agent compute, the retired `atlas-sandbox` VM, or the shared GKE cluster. Nothing was run while planning. |
| G-2 No secrets in Git      | PASS                       | No configuration, credentials or env files involved.                                                                                                                                                                                                                                                                                                                                                                                       |
| G-3 Fail closed            | PASS                       | Trigger/Content outside a Root must throw through `createContext`'s injector, not fall back to a default. A test covers this.                                                                                                                                                                                                                                                                                                              |
| G-4 Additive cloud IAM     | N/A                        | No infrastructure.                                                                                                                                                                                                                                                                                                                                                                                                                         |
| G-5 Approval gates         | PASS                       | Library change only; no deploy. Merge needs explicit owner authorisation and all review gates, including the CodeRabbit review of the final head.                                                                                                                                                                                                                                                                                          |
| G-6 One owner per contract | PASS                       | The Disclosure family owns its contract (`src/types/disclosure.ts` plus the parts). Dropdown, HeaderProductMenu and Navbar use only exported parts, slot props and `v-model`.                                                                                                                                                                                                                                                              |
| G-7 Reproducible builds    | PASS                       | jsdom and axe-core are added as exact-pinned devDependencies at the versions already in `package-lock.json`, and the updated lockfile is committed (research R5).                                                                                                                                                                                                                                                                          |
| G-8 One spec, one concern  | PASS (with note)           | The concern stays Disclosure behaviour. Changes in consuming families only preserve their existing behaviour after G1/G3 (research R3, R4). They add no new features.                                                                                                                                                                                                                                                                      |
| Execution & merge          | PASS                       | Same as G-1 and G-5.                                                                                                                                                                                                                                                                                                                                                                                                                       |

No unjustified violations, so Phase 0 can proceed.

**Post-design re-check (after Phase 1)**: unchanged, all PASS. The design adds no runtime
dependency and no cross-family internals. The contract stays owned by the family.

## Project Structure

### Documentation (this feature)

```text
.specify/features/146-atlas-vue-disclosure/
├── spec.md              # Symlink to the approved spec (read-only)
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   └── disclosure-component-api.md   # Phase 1 output
└── tasks.md             # Phase 2 output (/speckit-tasks, not created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
├── package.json                         # + jsdom, axe-core devDependencies (exact pins)
├── src/
│   ├── components/
│   │   ├── index.ts                     # already: export * from "./Disclosure"
│   │   ├── Disclosure/
│   │   │   ├── index.ts                 # parts + JSDoc (exists; add props-type re-exports)
│   │   │   ├── context.ts               # exists; createContext("AtlasDisclosureRoot")
│   │   │   ├── DisclosureRoot.vue       # G1: drop useDismiss
│   │   │   ├── DisclosureTrigger.vue    # compliant; no behavioural change
│   │   │   ├── DisclosureContent.vue    # G2/G3: v-if + forceMount/hidden semantics
│   │   │   └── disclosure.css           # G4: NEW, @layer components, moved rules
│   │   ├── Dropdowns/Dropdown.vue       # R3: keep outside-click/Escape close locally
│   │   ├── Headers/HeaderProductMenu.vue# R3: same
│   │   └── Navbar/Navbar.vue            # R4: desktop nav visible despite `hidden`
│   ├── styles/atlas-vue.css             # remove moved disclosure rules; import family CSS; navbar override
│   ├── types/disclosure.ts              # forceMount JSDoc to new semantics
│   └── tests/components/Disclosure/     # NEW (vitest include is src/tests/**)
│       ├── disclosure.toggle.test.ts    # AC-146-1, R-146-1/2
│       ├── disclosure.forceMount.test.ts# AC-146-2, R-146-3
│       ├── disclosure.disabled.test.ts  # AC-146-3, R-146-4
│       └── disclosure.a11y.test.ts      # AC-146-4
docs/components/Disclosure.md            # API/CSS sections + change history
```

**Structure Decision**: Keep the existing family folder and part file names. Add
`disclosure.css` as the spec's Design asks. Put tests under
`src/tests/components/Disclosure/`, not `src/components/Disclosure/tests/`. The package
Vitest `include` (`src/tests/**/*.test.ts`) and `packages/libs/atlas-vue/AGENTS.md`
("put tests in `src/tests`") both require it (research R6).

## Complexity Tracking

No constitution violations to justify. Two spec-vs-repository deviations are recorded in
[research.md](research.md) for reviewer awareness. Neither is a constitution violation:

| Deviation                                                                  | Why Needed                                                                      | Simpler Alternative Rejected Because                                                             |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Tests in `src/tests/components/Disclosure/` instead of `Disclosure/tests/` | Vitest only collects `src/tests/**`, and the package guide requires `src/tests` | Changing the Vitest include changes every family's test discovery, which is outside this concern |
| Consumer families touched (Dropdown, HeaderProductMenu, Navbar)            | G1/G3 would otherwise silently regress them                                     | Leaving them unchanged breaks outside-click close and the desktop navbar                         |

## Owner confirmations requested before implementation

1. **R3**: Move outside-click/Escape dismissal into Dropdown and HeaderProductMenu, so
   their behaviour does not change while Disclosure drops dismissal per D-146-2.
2. **R4**: The `forceMount` meaning flips: it now sets `hidden` while closed. The
   approved 2026-12-01 docs board and the current docs describe the old meaning, and the
   Navbar relies on it. The plan follows the spec and adds a Navbar CSS override.
