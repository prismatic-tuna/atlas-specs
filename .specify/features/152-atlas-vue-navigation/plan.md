# Implementation Plan: atlas-vue navigation lists and dropdown

**Branch**: `152-atlas-vue-navigation` | **Date**: 2026-12-14 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/152-atlas-vue-navigation/spec.md`
(a symlink to `specs/152-atlas-vue-navigation.md`; not edited)

**Note**: This plan was produced by `/speckit-plan`. `setup-plan.sh` needed
approval and was not run. Its only effect, creating this file from
`.specify/templates/plan-template.md`, was done by hand inside the feature
directory. `.specify/feature.json` was not written. No git, build, test or
network commands were run.

## Summary

Deliver the shared `NavigationItem`/`NavigationGroup` types, a labelled
`AtlasNavigation` landmark, the bare `AtlasNavigationItems` list,
`AtlasNavigationItem`, and `AtlasDropdown` (a disclosure of links) in
`packages/libs/atlas-vue`, and export all of them from the root entry.

Most of the work is conformance, not new code. `AtlasNavigationItems`,
`AtlasNavigationItem` and `AtlasDropdown` already exist, and Escape, outside
press, ARIA wiring and disabled blocking already work through Disclosure,
`useDismiss` and `useDisabledControl`. The work is:

1. **Type contract**: replace `{ name, href }` with the R-152-1 shape and add
   `NavigationGroup`. Rename `name` → `label` mechanically in the Header,
   Navbar and Sidebar types and SFCs, the stories, the admin portal and the
   docs (R-1).
2. **New `AtlasNavigation`**: a `nav` with a required `label`, wrapping the
   list (R-4).
3. **Item rendering**: icon and badge fallbacks on `AtlasNavigationItem`, and
   keys from `key ?? label` (R-3, R-5).
4. **Dropdown**: rename `Dropdowns/` → `Dropdown/`, including the two
   `eslint.config.js` entries. Close on _any_ link in the content, not just
   the generated list (R-6, R-7).
5. **Family files**: `types.ts`, `navigation.css`, `dropdown.css`, and index
   exports with JSDoc (R-2, R-8).
6. **Tests**: jsdom and axe tests for AC-152-1 to AC-152-4, plus a
   `@vue-expect-error` fixture for the required `label` (R-9).

Details are in [research.md](./research.md).

## Technical Context

**Language/Version**: TypeScript 7, Vue 3.5 SFCs (`<script setup lang="ts">`)

**Primary Dependencies**: Vue 3.5, class-variance-authority 0.7, Tailwind CSS 4
(`@layer components`), Vite 8. Internal: `@atlas-vue/primitive`
(`AtlasPrimitive`), `@atlas-vue/composables` (`useControllable`,
`useDismiss` via `AtlasDisclosureRoot`), `@atlas-vue/components/Link`
(`AtlasLink`), `@atlas-vue/components/Icons` (`AtlasIcon`),
`@atlas-vue/components/Disclosure` (Dropdown only, layer-2 override),
`@atlas-vue/types`

**Storage**: N/A

**Testing**: Vitest 5. jsdom 27 is opted into per file. axe-core runs the
accessibility checks. `vue-tsc` checks the `@vue-expect-error` fixture.
jsdom and axe-core follow feature 141's exact-pinned devDependencies.

**Target Platform**: Modern browsers through the Vite 8 library build. SSR-safe:
no DOM access before mount, and `useDismiss` already guards `document`.

**Project Type**: Library (Vue component package in a monorepo)

**Performance Goals**: The fixed bundle-size caps in `atlas-vue/AGENTS.md`
still pass. They are never raised.

**Constraints**:

- Runtime dependencies are unchanged.
- Imports use `@atlas-vue/...` aliases. There are no `../` imports and no
  deep family paths.
- Families import only the layers the lint allows. Dropdown keeps its
  layer-2 override.
- Every public export has JSDoc, and `any` is not used.
- The components contain no bare strings.
- Checks run on GitHub-hosted Actions only.

**Scale/Scope**:

- 2 families: 4 SFCs, about 10 files in `src/`.
- About 10 consumer files touched for the mechanical `label` rename.
- 2 test folders, 2 docs pages, and `eslint.config.js`.

No NEEDS CLARIFICATION remains. Every unknown is resolved in
[research.md](./research.md).

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Status             | Notes                                                                                                                                                                                                                                            |
| -------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| G-1 Hosted CI only         | PASS               | All checks run in the hosted `quality` job ([quickstart.md](./quickstart.md)). The package guide's "CI disabled, local checks are the gate" line conflicts with G-1 and is escalated, not followed (R-11)                                        |
| G-2 No secrets in Git      | PASS               | No credentials or env files involved                                                                                                                                                                                                             |
| G-3 Fail closed            | PASS               | A missing `label` is a compile error, not a silent unlabelled landmark. Disabled items block navigation and `select`, and do not close the dropdown                                                                                              |
| G-4 Additive cloud IAM     | N/A                | No GCP changes. `infra/atlas-terraform/AGENTS.md` is not triggered                                                                                                                                                                               |
| G-5 Approval gates         | PASS               | The plan makes no deploy or merge                                                                                                                                                                                                                |
| G-6 One owner per contract | PASS               | `atlas-vue` owns the Navigation and Dropdown contracts ([contracts/](./contracts/)). One declaration site per type (R-2)                                                                                                                         |
| G-7 Reproducible builds    | PASS (conditional) | If jsdom and axe-core are not already present from 141, they are exact-pinned and the lockfile is committed                                                                                                                                      |
| G-8 One spec, one concern  | PASS               | Concern: the navigation item contract and its two renderers. Header, Navbar and Sidebar edits are a mechanical rename forced by R-152-1, with no behaviour change; their redesign stays with the app-navigation concern. `Icons/` is not renamed |
| Execution & merge          | PASS               | No merge authority is assumed                                                                                                                                                                                                                    |

**Post-design re-check**: All gates still pass after Phase 1. The design adds
no services, storage or infrastructure, and no runtime dependencies.

## Project Structure

### Documentation (this feature)

```text
.specify/features/152-atlas-vue-navigation/
├── spec.md              # symlink to specs/152-atlas-vue-navigation.md (read-only)
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── Navigation.md    # Phase 1
│   └── Dropdown.md      # Phase 1
└── tasks.md             # Phase 2 (/speckit-tasks, not created here)
```

### Source Code (`packages/libs/atlas-vue/`)

```text
src/components/
├── Navigation/
│   ├── index.ts              # + AtlasNavigation, + type re-exports (JSDoc)
│   ├── Navigation.vue        # NEW: nav[aria-label] > AtlasNavigationItems
│   ├── NavigationItems.vue   # key ?? label; passes label/icon/badge
│   ├── NavigationItem.vue    # + icon/badge props with slot fallbacks
│   ├── types.ts              # NEW: re-exports NavigationItem, NavigationGroup, props types
│   └── navigation.css        # NEW: moved .atlas-navigation-items, + .atlas-navigation, .atlas-navigation-badge
├── Dropdown/                 # renamed from Dropdowns/
│   ├── index.ts              # AtlasDropdown, DropdownProps (JSDoc)
│   ├── Dropdown.vue          # link-close listener moved to content
│   └── dropdown.css          # NEW: moved .atlas-dropdown* block
├── Headers/HeaderItem.vue, HeaderItems.vue, HeaderLogin.vue   # name → label only
├── Sidebar/SidebarContentGroup.vue                            # name → label only
└── index.ts                  # export * from "./Dropdown"

src/types/navigation.ts       # NavigationItem (R-152-1), NavigationGroup, NavigationProps, NavigationItemProps (+icon, badge)
src/types/index.ts            # + NavigationGroup, NavigationProps
src/types/header.ts, sidebar.ts, navbar.ts   # follow the new NavigationItem
src/styles/atlas-vue.css      # rules removed; @import the two family files

src/tests/components/
├── Navigation/               # Navigation.test.ts, Navigation.a11y.test.ts, fixtures/MissingLabel.vue
└── Dropdown/                 # Dropdown.test.ts, Dropdown.a11y.test.ts
```

Repository root:

```text
eslint.config.js              # atlasFamilies "Dropdowns" → "Dropdown"; layer-2 override path
apps/storybook-vue/src/stories/*.stories.ts   # item literals name → label
apps/admin-portal/src/tenants/TenantDashboard.vue  # item.name → item.label
docs/components/Navigation.md, Dropdown.md    # API update (same PR)
docs/components/{Navbar,Sidebar,Headers,Link}.md, README.md  # examples name → label
```

**Structure Decision**: This follows the spec's Design tree, with two
deviations:

- Tests live in `src/tests/components/<Family>/`, not in family `tests/`
  folders (R-9).
- `Navigation/types.ts` re-exports the types from `@atlas-vue/types` instead
  of declaring them, which keeps layer 0 independent of component families
  (R-2).

## Spec deviations and owner follow-ups

These are recorded here because `spec.md` must not be edited.

1. **Design tree, `types.ts`**: it re-exports the types rather than declaring
   them (R-2).
2. **Design tree, `tests/`**: tests are in `src/tests/components/…` (R-9).
3. **"Assumes" row**:
   - The Icon family folder is `Icons/` (R-6).
   - `LinkProps` is exported by the Link family only after feature 141 lands
     (R-2).
4. **Consumers outside the concern**: the `name` → `label` rename touches
   Header, Navbar and Sidebar mechanically (R-1).
5. **Package guide vs G-1**: hosted Actions only (R-11).

## Sequencing

- Feature 141 (Link: `LinkProps` re-export, jsdom and axe-core) should land
  first. If it has not, this feature adds the same devDependency pins and
  imports `LinkProps` from `@atlas-vue/types`.
- Feature 153 (app navigation) starts only after this contract lands.

## Complexity Tracking

No constitution violations need justification.
