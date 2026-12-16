# Implementation Plan: atlas-vue busy and disabled state

**Branch**: `140-atlas-vue-busy-state` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/140-atlas-vue-busy-state/spec.md`
(a symlink to `specs/140-atlas-vue-busy-state.md`; read-only)

**Note**: The `/speckit-plan` command filled in this plan. Setup was done by hand:
the setup script was not approved to run. No git, build, test or network
commands were run while writing the plan. The **Branch** value is the feature
folder's name and was not read from git.

## Summary

Put all busy and disabled state for atlas-vue into one family,
`src/components/Busy/`. It delivers:

- `AtlasBusyScope`, a scope that counts promises, shows its state with a delay,
  and announces it politely;
- `useBusyScope()`, which reads the nearest scope;
- `provideDisabledScope()`, a disabled context that combines nested scopes with OR;
- `useDisabledControl()`, which every control family uses for hard state
  (native `disabled`, or `aria-disabled` plus `tabindex=-1`) and soft state
  (`aria-disabled`, still focusable, value kept, activation blocked).

Most of the behaviour already exists in `src/composables/useBusy.ts` and
`useDisabledControl.ts`. The work is to move it, close the gaps listed in
[research.md](./research.md#baseline-what-already-exists), and update the callers.

## Technical Context

These values come from the spec's Stack field and Design section.

| Field                    | Value                                                                                                                                                                                                                                                                             |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Language/Version**     | TypeScript 7; Vue 3.5 SFCs (`<script setup lang="ts">`)                                                                                                                                                                                                                           |
| **Primary Dependencies** | Vue 3.5, class-variance-authority 0.7, Tailwind CSS 4. Built with Vite 8. Internal modules: `@atlas-vue/primitive` (`AtlasPrimitive`, `usePrimitiveElement`), `@atlas-vue/composables` (`createContext`, `useDelayedFlag`, `useAnnouncer`), `@atlas-vue/locale` (`useLocale().t`) |
| **Storage**              | N/A (reactive client state only)                                                                                                                                                                                                                                                  |
| **Testing**              | Vitest 5 on jsdom 27, with fake timers for delay and announcement tests. Accessibility checks use `axe-core` as a new pinned devDependency ([R10](./research.md#r10-accessibility-checks-ac-140-6)).                                                                              |
| **Target Platform**      | Browsers, through the `atlas-vue` library build                                                                                                                                                                                                                                   |
| **Project Type**         | Library (a Vue component package in the monorepo)                                                                                                                                                                                                                                 |
| **Performance Goals**    | Fixed bundle-size caps (`packages/libs/atlas-vue/AGENTS.md`, D59). No new runtime dependencies.                                                                                                                                                                                   |
| **Constraints**          | `domain-imports` lint. Defaults: 150 ms show delay and 400 ms minimum duration. Text goes through `useLocale().t`. Every export has JSDoc and there is no `any`. Docs are updated in the same PR.                                                                                 |
| **Scale/Scope**          | 1 new family folder, about 18 control call sites, `AtlasForm`, `useFieldControl` and 6 field families, the builder, `eslint.config.js`, and `docs/components/Busy.md`                                                                                                             |

There are no unresolved NEEDS CLARIFICATION items. Three design decisions need
owner confirmation; see [Open decisions](#open-decisions).

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-checked after Phase 1 design._

| Rule                           | Pre-design | Post-design | Notes                                                                                                                                                                                                                                                            |
| ------------------------------ | ---------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only             | PASS       | PASS        | All checks run on GitHub-hosted Actions ([quickstart](./quickstart.md#where-this-runs)). The package `AGENTS.md` says "CI disabled, local checks are the gate". The constitution and root `AGENTS.md` override that ([R11](./research.md#r11-where-checks-run)). |
| G-2 No secrets in Git          | PASS       | PASS        | No credentials are involved.                                                                                                                                                                                                                                     |
| G-3 Fail closed                | PASS       | PASS        | `useBusyScope()` throws outside a scope. The optional injectors are used only where having no scope is a valid state.                                                                                                                                            |
| G-4 Additive cloud IAM         | N/A        | N/A         | No cloud changes. No GCP config, so `infra/atlas-terraform/AGENTS.md` does not apply.                                                                                                                                                                            |
| G-5 Approval gates             | PASS       | PASS        | The plan grants no deploy or merge authority.                                                                                                                                                                                                                    |
| G-6 One owner per contract     | PASS       | PASS        | `atlas-vue` owns the Busy API ([contracts/busy-api.md](./contracts/busy-api.md)).                                                                                                                                                                                |
| G-7 Reproducible builds        | PASS       | PASS        | `axe-core` is pinned to an exact version, and the lockfile is committed.                                                                                                                                                                                         |
| G-8 One spec, one concern      | PASS       | PASS        | The plan names files and artifacts only. It does not change Form's own spec concerns: Form simply calls the new providers.                                                                                                                                       |
| Execution & merge requirements | PASS       | PASS        | There is no fallback to agent compute or the GKE cluster. Merging needs explicit owner authorisation.                                                                                                                                                            |

**Result: PASS.** There are no violations, so Complexity Tracking is empty.

## Project Structure

### Documentation (this feature)

```text
.specify/features/140-atlas-vue-busy-state/
├── spec.md              # symlink to specs/140-atlas-vue-busy-state.md (read-only)
├── plan.md              # this file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   └── busy-api.md      # Phase 1
└── tasks.md             # Phase 2 (/speckit-tasks; not created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/src/
├── components/Busy/
│   ├── index.ts               # AtlasBusyScope, useBusyScope, provideBusyScope, injectBusyScopeOptional,
│   │                          # provideDisabledScope, useDisabledControl, props types
│   ├── BusyScope.vue          # class atlas-busy; uses provideBusyScope
│   ├── useBusyScope.ts        # moved from composables/useBusy.ts; throttle removed (R5)
│   ├── disabledScope.ts       # NEW: provideDisabledScope + optional injector (R4)
│   ├── useDisabledControl.ts  # moved from composables/; hard/soft/onActivate, tabindex -1 (R3)
│   ├── busy.css               # NEW: @layer components; rule moved from styles/atlas-vue.css (R7)
│   └── messages.ts            # NEW: busy.loading (R8)
├── components/Form/Form.vue   # provideDisabledScope + provideBusyScope from @atlas-vue/components/Busy
├── components/{Buttons,Link,Tabs,Popover,Dialog,Toast,Tooltip,Disclosure,
│              RadioGroup,Checkbox,FileUpload,Input,Select,Switch}/…   # import from @atlas-vue/components/Busy
├── composables/
│   ├── index.ts               # drop Busy/disabled/form exports
│   ├── useField.ts            # no longer calls useDisabledControl (R1.3, R3 risk)
│   ├── useBusy.ts             # DELETED (moved)
│   ├── useDisabledControl.ts  # DELETED (moved)
│   └── useForm.ts             # DELETED (replaced by disabled scope)
├── utils/                     # isPromiseLike moves here (used by Form, builder, Busy)
├── builder/{AtlasBuilder,FormStepsWrapper,FormBuilder,render}.ts  # update imports
├── types/busy.ts              # + DisabledScopeContext; FormContext removed from types/form.ts
├── styles/atlas-vue.css       # Busy rule replaced by an @import of busy.css
├── index.ts                   # root exports per contract; useBusy removed
└── tests/
    ├── components/Busy/       # BusyScope, useBusyScope, disabledScope, useDisabledControl, a11y tests
    └── locale/useLocale.keys.test.ts   # folderOf.busy → components/Busy/

eslint.config.js                       # allow components/Busy as layer-0 (R1; owner confirmation)
eslint-rules/domain-imports.test.js    # Busy allow + deep-path reject cases
docs/components/Busy.md                # API, class rename, disabled scope
packages/libs/atlas-vue/package.json, package-lock.json   # axe-core devDependency (R10)
```

**Structure Decision.** This is a single library package. The Busy family keeps
the spec's file layout. Tests go under `src/tests/components/Busy/`, following
the package's test location rule ([R9](./research.md#r9-where-tests-live)).
Changes outside `packages/libs/atlas-vue` are limited to the lint config, its
test, the docs and the lockfile.

## Phase 0: Research

See [research.md](./research.md). Its decisions R1–R11 cover:

- the family's place in the import layers;
- API naming;
- the gaps in `useDisabledControl`;
- the disabled scope;
- the announcement throttle;
- the soft-state matrix;
- CSS and locale files;
- test location;
- accessibility tooling;
- where checks run.

## Phase 1: Design

- [data-model.md](./data-model.md): the BusyScope, DisabledScope and
  ControlState rules and state transitions.
- [contracts/busy-api.md](./contracts/busy-api.md): the public API, the
  `controlAttrs` table, and the CSS and locale contracts.
- [quickstart.md](./quickstart.md): the hosted-CI check sequence, with
  scenarios mapped to AC-140-1 … AC-140-6.

## Open decisions

The approved spec cannot be edited, so these decisions are recorded here and
need the owner's confirmation before `/speckit-tasks` or implementation:

1. **R1 (blocking):** Add `Busy` to the layer-0 allow-list in `eslint.config.js`.
   Without it, no control family can import `useDisabledControl` from
   `src/components/Busy/` as the spec requires.
2. **R5:** Remove the 5 s start-announcement throttle so that R-140-4 is met
   exactly.
3. **R10:** Add `axe-core`, pinned, as a devDependency for AC-140-6.

## Complexity Tracking

There are no constitution violations, so this section is empty.
