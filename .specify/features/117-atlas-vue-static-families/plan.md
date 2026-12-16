# Implementation Plan: atlas-vue static families — Icon, Skeleton, Avatar, Card

**Branch**: `117-atlas-vue-static-families` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/117-atlas-vue-static-families/spec.md` (symlink to `specs/117-atlas-vue-static-families.md`, approved; read-only)

**Note**: This file was produced by `/speckit-plan`. The setup script was not run because it needed approval. This file was created from `.specify/templates/plan-template.md` by hand, with the same paths the script resolves for `SPECIFY_FEATURE_DIRECTORY=.specify/features/117-atlas-vue-static-families`.

## Summary

Bring the four static families in `packages/libs/atlas-vue` (Icon, Skeleton, Avatar, Card) into line with SPEC-117 and the component-family rules. **All four families already exist in the package but don't follow the spec's layout yet**, so this is a migration, not a new build:

- `src/components/Icons/` becomes `src/components/Icon/`. The family gets `iconKey.ts`, `builtins.ts`, `variants.ts` and `icon.css`. The resolver contract is fixed: no prop forwarding, `xl` size added, unknown and unresolved names fall back to `image-off`, and the missing icon is reported through `warnOnce` with the exact message from the spec.
- Types and variants that live in `src/types/` (`icon.ts`, `avatar.ts`) move into their families. Root export names stay the same.
- Family CSS moves out of `src/styles/atlas-vue.css` into `<family>.css` files under `@layer components`.
- Avatar gets `as` support, a component name, and sizing on the root so slot content is sized too.
- Missing component, accessibility (a11y) and style tests are added for AC-117-1 to AC-117-4.

See [research.md](./research.md) for each decision.

## Technical Context

**Language/Version**: TypeScript 7, Vue 3.5 SFCs (`<script setup lang="ts">`)

**Primary Dependencies**: Vue 3.5, class-variance-authority 0.7, clsx, `@atlas-vue/primitive` (`AtlasPrimitive`), `@atlas-vue/utils` (`warnOnce`, `isDev`), `@atlas-vue/locale` (not used: these families show no text of their own), Tailwind CSS 4 theme variables

**Storage**: N/A

**Testing**: Vitest 5. Existing SSR tests (`renderToString`) run in the `node` environment. Mount and a11y tests opt into jsdom 27 per file. The a11y checker is axe-core (research R-8). Style tests read the CSS source statically.

**Target Platform**: Browsers that consume the `atlas-vue` ESM build and `atlas-vue.css`. SSR-safe: no DOM access at setup.

**Project Type**: Library (Vue component package inside the monorepo)

**Performance Goals**: Stay under the package size caps. Never raise them. Run the builder and flags bundle-size tests (`src/tests/builder/bundleSize.test.ts`, `src/tests/flags/bundleSize.test.ts`).

**Constraints**: No runtime dependencies beyond Vue, class-variance-authority, clsx and ts-pattern. Only `--atlas-*` colour tokens. Spacing and radius come from Tailwind theme variables with fallbacks. `@atlas-vue/...` aliases, never `../` (domain-imports lint). JSDoc on every public export, no `any`. Logical CSS properties (existing `logicalProperties` style test).

**Scale/Scope**: 4 families, 8 public components (`AtlasIcon`, `AtlasSkeleton`, `AtlasAvatar`, `AtlasCardRoot|Header|Content|Footer`), 1 injection key (`AtlasIconKey`). Mechanical import-path updates in 8 consumer files (Sidebar, Toast, Headers ×5, Navbar).

All former NEEDS CLARIFICATION items are resolved in [research.md](./research.md): R-1 to R-12.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                           | Assessment                                                                                                                                                                                                                                                                                                                                                            | Status                           |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| G-1 Hosted CI only             | Every check in [quickstart.md](./quickstart.md) runs on GitHub-hosted Actions. `packages/libs/atlas-vue/AGENTS.md` says "CI is currently disabled; these local checks are the gate". The constitution and the root `AGENTS.md` take precedence, so local, Capy, VM or GKE runs never count as acceptance. If hosted Actions is unavailable, queue or escalate (R-11). | PASS (with flagged doc conflict) |
| G-2 No secrets in Git          | No credentials, env files or config involved.                                                                                                                                                                                                                                                                                                                         | PASS                             |
| G-3 Fail closed                | No access decisions. A missing icon resolver falls back to a visible `image-off` and a dev warning, never a silent success. This is a UI fallback the spec requires and grants nothing.                                                                                                                                                                               | PASS                             |
| G-4 Additive cloud IAM         | No infrastructure.                                                                                                                                                                                                                                                                                                                                                    | N/A                              |
| G-5 Approval gates             | Library change only. No deploys. Merging follows existing gates.                                                                                                                                                                                                                                                                                                      | PASS                             |
| G-6 One owner per contract     | `AtlasIconKey` and the resolver signature are owned by the Icon family (`Icon/iconKey.ts`). Other families (Headers, Navbar, Sidebar, Toast) consume `AtlasIcon` through `@atlas-vue/components/Icon`. `warnOnce` stays owned by `@atlas-vue/utils` and is consumed, not reimplemented (R-4).                                                                         | PASS                             |
| G-7 Reproducible builds        | Any dev dependency added (`jsdom` 27, `axe-core`) is pinned and committed with the lockfile (R-8).                                                                                                                                                                                                                                                                    | PASS                             |
| G-8 One spec, one concern      | Scope is the four static families. Plan artifacts name concrete files and do not cite other specs. Changes to other families are limited to import paths that the rename forces.                                                                                                                                                                                      | PASS                             |
| Execution & merge requirements | No builds or tests on agent compute. This plan grants no merge authority.                                                                                                                                                                                                                                                                                             | PASS                             |

**Post-design re-check (after Phase 1)**: PASS. The design adds no runtime dependencies, keeps one owner per contract, and the validation steps run on hosted CI only. No violations to justify.

## Project Structure

### Documentation (this feature)

```text
.specify/features/117-atlas-vue-static-families/
├── spec.md              # symlink to specs/117-atlas-vue-static-families.md (read-only)
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   └── components.md    # Phase 1 output: public component API contract
└── tasks.md             # Phase 2 output (/speckit-tasks, NOT created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
├── src/
│   ├── index.ts                         # root entry: re-exports ./components (unchanged shape)
│   ├── components/
│   │   ├── index.ts                     # `export * from "./Icon"` (was "./Icons")
│   │   ├── Icon/                        # renamed from Icons/
│   │   │   ├── index.ts                 # AtlasIcon, AtlasIconKey, AtlasIconProps, AtlasIconResolver, IconSize, iconVariants
│   │   │   ├── Icon.vue
│   │   │   ├── iconKey.ts               # moved from src/types/icon.ts
│   │   │   ├── builtins.ts              # replaces DefaultIcon.vue: Menu, X, ChevronDown, image-off
│   │   │   ├── variants.ts              # cva: size sm|md|lg|xl
│   │   │   └── icon.css                 # @layer components { .atlas-icon { … } }
│   │   ├── Skeleton/
│   │   │   ├── index.ts
│   │   │   ├── Skeleton.vue
│   │   │   └── skeleton.css
│   │   ├── Avatar/
│   │   │   ├── index.ts                 # AtlasAvatar, AvatarProps, AvatarSize, AvatarVariants, AvatarVariantProps
│   │   │   ├── Avatar.vue
│   │   │   ├── variants.ts              # moved from src/types/avatar.ts
│   │   │   └── avatar.css
│   │   ├── Card/
│   │   │   ├── index.ts
│   │   │   ├── CardRoot.vue  CardHeader.vue  CardContent.vue  CardFooter.vue
│   │   │   └── card.css
│   │   ├── Headers/*.vue, Navbar/Navbar.vue, Sidebar/Sidebar.vue, Toast/ToastClose.vue
│   │   │                                # import path Icons → Icon only
│   ├── types/
│   │   ├── index.ts                     # drop icon/avatar re-exports (now from families)
│   │   ├── icon.ts                      # deleted
│   │   └── avatar.ts                    # deleted
│   ├── styles/atlas-vue.css             # family rule blocks removed; @import of the four family CSS files
│   └── tests/
│       ├── components/Icon/             # renamed from Icons/; + resolver/builtin/warn/a11y tests
│       ├── components/Skeleton/         # new
│       ├── components/Avatar/           # extended
│       ├── components/Card/             # new
│       └── styles/                      # + reduced-motion test; existing style tests scan family CSS
└── package.json                         # devDependencies: jsdom, axe-core (pinned) if not already resolvable
docs/components/
├── Icons.md → Icon.md                   # renamed to match family; resolver docs
├── Skeleton.md  Avatar.md  Card.md      # updated in the same PR
```

**Structure Decision**: Single library package, `packages/libs/atlas-vue`. Each family folder follows the spec's Design tree, with one deliberate deviation. Tests stay under `src/tests/components/<Family>/` instead of `src/components/<Family>/tests/`, because the Vitest `include` (`src/tests/**/*.test.ts`) and the package rules put them there (R-9). This is flagged for the spec owner, not silently changed.

## Deviations from the spec's Design (for owner review)

| Spec says                                        | Plan does                                                                    | Why                                                                                                                                                                                   |
| ------------------------------------------------ | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `src/components/<Family>/tests/`                 | `src/tests/components/<Family>/`                                             | `vitest.config.ts` includes only `src/tests/**/*.test.ts`, and the package `AGENTS.md` requires tests in `src/tests`. Following the spec here would mean these tests never run. (R-9) |
| Assumes `warnOnce` exists in `@atlas-vue/utils`  | Treated as a precondition. At planning time only `warnIfUnknownIcon` exists. | `warnOnce` belongs to the utils concern (G-6, G-8). If it is still missing at implementation time, stop and escalate rather than add it under this feature. (R-4)                     |
| Validation by local checks (package `AGENTS.md`) | Hosted Actions only                                                          | G-1 and the root `AGENTS.md` take precedence. (R-11)                                                                                                                                  |

## Complexity Tracking

No constitution violations; nothing to justify.
