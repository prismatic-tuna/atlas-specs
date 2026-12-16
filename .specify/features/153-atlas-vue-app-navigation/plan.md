# Implementation Plan: atlas-vue app navigation: Navbar, Header, Sidebar

**Branch**: `153-atlas-vue-app-navigation` | **Date**: 2026-12-11 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/153-atlas-vue-app-navigation/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Give `AtlasNavbar`, `AtlasHeader` and `AtlasSidebar` **one shared contract**
(D-153-1). They take the same content props (`items`/`groups`), the same four
slots (`brand`, `navigation`, `actions`, `footer`), the same
`v-model:menuOpen`, and the same narrow-screen modal panel built on a native
`dialog` and a `useMachine` state machine. They differ only in their
wide-screen layout: a horizontal bar, a horizontal bar plus a product
disclosure, or a vertical `aside`.

All three families **already exist with different APIs** (`items` vs
`navigation` vs `groups`, brand props vs slots, `mobileOpen` vs `open`,
disclosure vs drawer). So this is a **contract-unification rewrite**, with
breaking changes, the `Headers/` → `Header/` folder move, and removal of
`AtlasHeaderItem(s)` (research R0, R3).

Two upstream pieces the spec assumes are **not yet in the code**: the
component family contract (`<family>.css`, `messages.ts`/`AtlasMessages`,
the `domain-imports` rule, family `tests/`) and the Navigation family's
`NavigationItem` (`label`, `badge`, …) / `NavigationGroup` types.
Implementation is **gated** on both landing first (research R1, G-3, G-6).
The design below targets the contracts as those pieces define them.

## Technical Context

**Language/Version**: TypeScript 7, Vue 3.5 SFCs (`<script setup lang="ts">`)

**Primary Dependencies**: Vue 3.5, Vite 8, Tailwind CSS 4, class-variance-authority 0.7
(only if a family needs variants; none are planned). Internal:
`AtlasPrimitive` (`@atlas-vue/primitive`); `useControllable`, `useMachine`/`createMachine`,
`useTopLayer`, `useAtlasId` (`@atlas-vue/composables`); `useLocale` (`@atlas-vue/locale`);
`AtlasNavigationItems`, `NavigationItem`, `NavigationGroup` (Navigation family);
`AtlasIcon` (Icon family)

**Storage**: N/A

**Testing**: Vitest 5 + jsdom 27 for component tests, with the family contract's
accessibility-check helper. Vitest browser mode (`@vitest/browser-playwright`, Chromium,
pinned to the version `apps/storybook-vue` uses) for AC-153-1/-2. A shared contract suite
runs against all three frames (research R9).

**Target Platform**: Evergreen browsers with native `<dialog>`/`showModal()`; server
rendering safe (CSS-only breakpoint switching, research R4)

**Project Type**: Library (three component families inside `packages/libs/atlas-vue`)

**Performance Goals**: No regression of the fixed bundle-size caps (builder and flags
consumers). Never raise a cap (research R11).

**Constraints**: One SFC per family as in the Design; no cross-family internals; `@atlas-vue/...`
aliases only; JSDoc on every public export; no `any`; no literal user-facing text (locale
keys only); state exposed through `data-*`; colours from `--atlas-*` tokens; checks run
on GitHub-hosted Actions only (research R10)

**Scale/Scope**: 3 families (3 SFCs, 3 `index.ts`, 3 CSS, 3 `messages.ts`); 1 folder move;
~10 locale keys added, 3 retired; type cleanup in `src/types/`; 1 shared contract suite +
per-family component and browser tests; 3 docs pages + `docs/i18n.md`; 4 Storybook story files

All items are resolved in [research.md](research.md). No `NEEDS CLARIFICATION` remains.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                                   | Pre-research | Post-design  | How the plan complies                                                                                                                                                                                 |
| -------------------------------------- | ------------ | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only                     | ✅           | ✅           | All validation runs in the `quality` job on GitHub-hosted runners ([quickstart](quickstart.md)). The package guide's "local checks are the gate" line is superseded and reported, not followed (R10). |
| G-2 No secrets in Git                  | ✅           | ✅           | No credentials or configuration involved                                                                                                                                                              |
| G-3 Fail closed                        | ⚠️ gate      | ✅ with gate | Missing upstream contracts are a **hard stop**, not stand-ins (R1). The first task re-checks the R0 table.                                                                                            |
| G-4 Additive cloud IAM                 | N/A          | N/A          | No cloud changes. No `infra/atlas-terraform` change is needed.                                                                                                                                        |
| G-5 Approval gates                     | ✅           | ✅           | No deploy. Review, CodeRabbit, spend and merge gates stay as they are. This plan grants no merge authority.                                                                                           |
| G-6 One owner per contract             | ⚠️ gate      | ✅           | `NavigationItem`/`NavigationGroup`, `AtlasMessages` and the family layout are consumed, not redefined (R1, R2). Frame props have one owner each (their family).                                       |
| G-7 Reproducible builds                | ✅           | ✅           | Any new dev dependency (browser provider, jsdom) is pinned and the lockfile committed (R9)                                                                                                            |
| G-8 One spec, one concern              | ✅           | ✅           | The work covers app frames only. Plan artifacts name concrete files, not other specs. Upstream ordering comes from `specs/README.md`.                                                                 |
| Atlas Execution and Merge Requirements | ✅           | ✅           | Hosted runners only. Merge needs explicit owner authorisation and all gates.                                                                                                                          |

**Gate result**: PASS for planning. **Implementation is blocked** until the R1
prerequisites are on the pinned task commit. This is a sequencing condition,
not a violation, so Complexity Tracking is empty.

## Project Structure

### Documentation (this feature)

```text
.specify/features/153-atlas-vue-app-navigation/
├── spec.md              # symlink to specs/153-atlas-vue-app-navigation.md (read-only)
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── app-frame-api.md # props, emits, slots, exports, locale keys
│   └── narrow-menu.md   # state machine, effects, invariants
└── tasks.md             # Phase 2 (/speckit-tasks, not created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
├── src/components/
│   ├── Navbar/                  # rewritten in place
│   │   ├── index.ts             # AtlasNavbar + NavbarProps/Emits/Slots
│   │   ├── Navbar.vue
│   │   ├── navbar.css           # @layer components { .atlas-navbar { … } }
│   │   ├── messages.ts          # navbar.menuLabel/closeLabel/navLabel
│   │   └── tests/               # Navbar.test.ts, Navbar.browser.test.ts
│   ├── Header/                  # NEW; replaces Headers/ (deleted)
│   │   ├── index.ts             # AtlasHeader + HeaderProps/Emits/Slots
│   │   ├── Header.vue
│   │   ├── header.css
│   │   ├── messages.ts          # header.menuLabel/closeLabel/navLabel/productLabel
│   │   └── tests/
│   ├── Sidebar/                 # rewritten in place (SidebarContent*.vue removed)
│   │   ├── index.ts
│   │   ├── Sidebar.vue
│   │   ├── sidebar.css
│   │   ├── messages.ts          # sidebar.menuLabel/closeLabel/navLabel
│   │   └── tests/
│   └── index.ts                 # export * from "./Header" (was "./Headers")
├── src/types/                   # remove navbar.ts / header.ts / sidebar.ts frame types (moved to families)
├── src/locale/types.ts          # retire header.dialogLabel, header.mobileNavLabel, sidebar.label
├── src/styles/atlas-vue.css     # remove old navbar/header/sidebar rules, if any
├── src/tests/contracts/appFrame.test.ts   # shared contract suite (AC-153-6)
├── src/tests/components/{Navbar,Headers,Sidebar}/   # old tests, deleted
└── vitest.config.ts             # browser project, only if the family contract has not added one
apps/storybook-vue/src/stories/{Navbar,Header,Sidebar,I18n}.stories.ts   # updated to new API
docs/components/{Navbar,Header,Sidebar}.md   # Headers.md → Header.md; shared contract + id warning
docs/i18n.md                                 # key changes
```

**Structure Decision**: One library package, three family folders, laid out
exactly as in the spec's Design. Shared behaviour is repeated in each SFC on
purpose and kept in line by the shared contract suite (research R2), not by
a cross-family module.

## Phase 0 / Phase 1 outputs

- [research.md](research.md): R0 evidence table; R1–R11 decisions
  (prerequisite gate, file ownership, migration, breakpoint switching,
  dialog machine, product menu, ids, locale keys, testing, CI, size caps).
- [data-model.md](data-model.md): consumed types, content resolution, props,
  machine and disclosure state, surfaces/landmarks/ids, locale keys.
- [contracts/app-frame-api.md](contracts/app-frame-api.md) and
  [contracts/narrow-menu.md](contracts/narrow-menu.md).
- [quickstart.md](quickstart.md): hosted-only validation scenarios V1–V10
  mapped to AC-153-1…6.

## Risks carried into tasks

| Risk                                                               | Mitigation                                                                                                              |
| ------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| Upstream contracts land with different names or shapes             | The R1 gate re-checks them on the pinned commit. The contracts here are adjusted before coding starts.                  |
| Breaking changes surprise consumers                                | The PR body lists the removals (contracts/app-frame-api.md). Stories and docs are updated in the same change.           |
| The three SFCs drift apart                                         | The shared contract suite (V6) runs against all three                                                                   |
| Duplicate ids from twice-rendered slots                            | Panel contents mount only while open. Generated ids differ per surface. Docs warning. a11y checks (V5).                 |
| The package guide contradicts the constitution on where checks run | Follow the constitution. Report the stale line in `packages/libs/atlas-vue/AGENTS.md` to the owner (out of scope here). |

## Complexity Tracking

No constitution violations. Nothing to justify.
