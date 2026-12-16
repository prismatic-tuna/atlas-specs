# Implementation Plan: atlas-vue Storybook

**Branch**: `158-atlas-vue-storybook` | **Date**: 2026-12-14 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/158-atlas-vue-storybook/spec.md` (symlink to `specs/158-atlas-vue-storybook.md`)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Bring the Storybook workspace `@atlas/storybook-vue` to the spec. It is the
workshop and browser test suite for `atlas-vue`. Every component family and
shared concern gets a story file. Every story runs in headless Chromium through
Vitest browser mode, and accessibility violations count as failures. A
screenshot script captures stories at three fixed viewports.

Most of this already exists in `apps/storybook-vue/`. Planning found these gaps:

1. `.storybook/main.ts` imports the CSS target through a relative path into
   library source. This breaks R-158-8. It must import `atlas-vue/css-target`,
   but the `atlas-vue` package does not export that entry yet. This is an
   upstream prerequisite (research R2).
2. There is no import check, no story coverage check, no `scripts/fixtures/`
   and no self-tests. R-158-10, AC-158-4 and AC-158-5 are unmet (R3–R6).
3. `screenshots.mjs` validates its config by hand. It should validate the
   config and viewports with zod before the browser starts, and report errors
   with a stable message (R7).
4. The workspace has no `tsconfig.json`, so `npm run typecheck` has no project
   to check (R9). Storybook package versions are not aligned to one version
   (R8).

`npm run test` becomes two Vitest projects. The `storybook` project runs every
story in Chromium. The `self-tests` project runs in Node: it runs each check
against the real tree (must pass) and against a fixture (must fail with a known
message). See [research.md](./research.md).

## Technical Context

**Language/Version**: TypeScript (stories, `.storybook/*`, `vitest.config.ts`) and Node 24 ESM JavaScript (`scripts/*.mjs`); Vue 3.5 SFC-free stories (render functions and templates in `.stories.ts`)

**Primary Dependencies**: Storybook 10 (`storybook`, `@storybook/vue3-vite`, `@storybook/addon-docs`, `-links`, `-a11y`, `-vitest`), all at one exact version; Vue 3.5; Vitest 5 with `@vitest/browser-playwright`; Playwright 1.65 (Chromium); `@lucide/vue` (icon resolver); zod 4 (screenshot config and viewport schema); `typescript` (`ts.preProcessFile` for the import check, R6); `atlas-vue` from the workspace by package name.

**Storage**: N/A. Files only: `atlas-viewports.json`, screenshot configs, and PNG output written to a path the caller gives.

**Testing**: `npm run test` runs Vitest with two projects. `storybook` covers every story in headless Chromium with play functions and the axe check (`a11y.test: "error"`). `self-tests` runs in Node and covers the import check, coverage check, screenshot config check and a11y fixture run (R3). Also `npm run typecheck` (vue-tsc) and `npm run build` (static Storybook). Everything runs on GitHub-hosted Actions only (G-1).

**Target Platform**: Chromium through Playwright, for tests and screenshots. Static Storybook output for the build.

**Project Type**: Dev/test workspace app inside the npm monorepo (`apps/*` workspace). It is not published.

**Performance Goals**: All stories share one headless Chromium instance (spec Risks). The a11y fixture self-test is the only extra browser start (R4).

**Constraints**: Import `atlas-vue` only by package name and its published `exports` keys (R-158-2, R-158-8). No new runtime dependencies. Every devDependency is pinned in the root `package-lock.json` (G-7). No builds, tests or network calls during planning.

**Scale/Scope**: 28 component families in `packages/libs/atlas-vue/src/components/`, 36 existing story files, including the story files for the 6 shared concerns (flags, policy, locale, native forms, nested layers, builders). Adds 3 check scripts, 4 fixtures, 4 self-test files, `tsconfig.json` and `story-families.json`.

All earlier unknowns are resolved in [research.md](./research.md): workspace path (R1), the CSS target entry (R2), self-test wiring (R3–R6), and versions and typecheck (R8–R9). No NEEDS CLARIFICATION remains. One prerequisite is still open: the `atlas-vue/css-target` export (R2).

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                           | Status                    | How the plan complies                                                                                                                                                                                                                                                            |
| ------------------------------ | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only             | PASS                      | `npm run test`, `build` and `typecheck` run in the existing `ci.yml` Node job on `ubuntu-latest`. That job already installs Playwright Chromium. Planning ran no commands. Screenshots are a docs tool, not an acceptance check.                                                 |
| G-2 No secrets in Git          | PASS                      | No credentials. Flags and policy are in-memory (`memoryFlags`, `fromStore`). Fixtures hold only bad code and config samples.                                                                                                                                                     |
| G-3 Fail closed                | PASS                      | Checks exit non-zero on any unknown input: an unresolvable import, a family with no mapping, an invalid config, or a missing viewport name. The coverage check fails if it finds zero families, so it cannot pass by reading nothing. The story identity defaults to signed out. |
| G-4 Additive cloud IAM         | N/A                       | No GCP or infrastructure change. `infra/atlas-terraform/AGENTS.md` does not apply.                                                                                                                                                                                               |
| G-5 Approval gates             | N/A                       | Nothing is deployed. Publishing Storybook is out of scope.                                                                                                                                                                                                                       |
| G-6 One owner per contract     | PASS, with a prerequisite | `atlas-vue` owns `createAtlas`, `memoryFlags`, policy and `cssTarget`. Storybook only consumes their published entries. The missing `atlas-vue/css-target` export is added by the `atlas-vue` package owner, not redefined here (R2).                                            |
| G-7 Reproducible builds        | PASS                      | Storybook packages are aligned to one exact version. `typescript` is added as a pinned devDependency. The root lockfile is updated and committed.                                                                                                                                |
| G-8 One spec, one concern      | PASS                      | This plan covers only the Storybook workspace. The upstream export is described as an artifact (`atlas-vue` `exports["./css-target"]`), not as a reference to another spec.                                                                                                      |
| Execution & merge requirements | PASS                      | Checks run on hosted Actions only, never on Capy compute, `atlas-sandbox` or GKE. This plan grants no merge authority.                                                                                                                                                           |

**Pre-research gate**: PASS.

**Post-design re-check**: PASS. The design adds dev-only tooling, one pinned
devDependency and no infrastructure. The R2 prerequisite is a dependency on the
library's published contract, not a violation. If it is still missing at
implementation time, `main.ts` must not fall back to a source path. The task
stays blocked (G-3).

## Project Structure

### Documentation (this feature)

```text
.specify/features/158-atlas-vue-storybook/
├── spec.md              # Symlink to specs/158-atlas-vue-storybook.md (approved; not edited)
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   ├── cli.md           # npm scripts, screenshots.mjs, check scripts: args, exit codes, messages
│   └── preview.md       # toolbar globals, viewports file, story helpers, story-families.json
└── tasks.md             # Phase 2 output (/speckit-tasks; not created here)
```

### Source Code (repository root)

```text
apps/storybook-vue/                      # workspace @atlas/storybook-vue (spec path apps/atlas-monorepo/storybook-vue, R1)
├── package.json                         # EDIT: align Storybook versions; add typescript; scripts unchanged
├── tsconfig.json                        # NEW: vue-tsc project (R9)
├── vitest.config.ts                     # EDIT: add "self-tests" Node project beside "storybook" (R3)
├── story-families.json                  # NEW: family folder → story file(s) map (R5)
├── .storybook/
│   ├── main.ts                          # EDIT: import { cssTarget } from "atlas-vue/css-target" (R2)
│   ├── preview.ts                       # keep: createAtlas, icon resolver, toolbar, viewports
│   ├── preview.css                      # keep
│   ├── atlas-viewports.json             # keep (360×800, 768×1024, 1280×800)
│   ├── storyFlags.ts | storyLocale.ts | storyPolicy.ts | StoryControls.ts | vitest.setup.ts | env.d.ts   # keep
├── src/stories/<Family>.stories.ts      # keep; add any missing family/state found by the coverage check (R5)
└── scripts/
    ├── screenshots.mjs                  # EDIT: zod-validate config + viewports before chromium.launch (R7)
    ├── screenshot-config.mjs            # NEW: zod schemas shared by the script and its self-test
    ├── check-imports.mjs                # NEW: import check (R6)
    ├── check-coverage.mjs               # NEW: story coverage check (R5)
    ├── button-captures.json             # keep (example config)
    ├── fixtures/
    │   ├── imports/LibrarySource.stories.ts      # imports packages/libs/atlas-vue/src/...
    │   ├── coverage/families/Orphan/             # family folder with no story
    │   ├── screenshots/bad-config.json           # invalid rows
    │   └── a11y/                                 # .storybook-a11y/ config + Violation.stories.ts + vitest.config.ts
    └── self-tests/
        ├── check-imports.test.mjs
        ├── check-coverage.test.mjs
        ├── screenshots-config.test.mjs
        └── a11y-violation.test.mjs
```

**Upstream prerequisite (not changed by this feature):** `packages/libs/atlas-vue/package.json`
must export `"./css-target"`, built from `css-target.ts` (R2).

**Structure Decision**: One workspace app at the existing `apps/storybook-vue/`.
Its layout follows the spec Design. Self-tests and fixtures go under `scripts/`,
outside the story glob (`src/**/*.stories.*`), so fixtures never run as real
stories.

## Complexity Tracking

No constitution violations to justify. The `atlas-vue/css-target` export is a
prerequisite, not a violation. See R2 for the rejected alternatives.
