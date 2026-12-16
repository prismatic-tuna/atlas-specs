# Implementation Plan: atlas-vue component family contract

**Branch**: `116-atlas-vue-component-families` | **Date**: 2026-12-11 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/116-atlas-vue-component-families/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

This plan delivers the contract that every atlas-vue component family is built against. It does not build any family itself. It covers four pieces:

1. **The `domain-imports` lint rule** (`eslint-rules/domain-imports.js`). It replaces the
   hand-written `no-restricted-imports` blocks and the hardcoded `atlasFamilies` list in
   `eslint.config.js`. The rule works out a file's family from its path and applies the
   R-116-9 rules to static and dynamic imports (AC-116-1).
2. **i18n lint hardening** (`eslint-rules/i18n-exempt.js`). Bare template strings and
   literal `t` defaults are already rejected. This rule adds one more check: a disable
   directive for those i18n rules must say `i18n-exempt: <reason>` (AC-116-2).
3. **Family checks** (`packages/libs/atlas-vue/scripts/check-families.mjs`):
   - a **layout check**: `index.ts`, `<family>.css` inside `@layer components`, and
     accessibility checks in the family's tests (AC-116-4)
   - a **stylesheet check**: colours come only from `--atlas-*` tokens, other theme values
     have fallbacks, class names follow the contract, and properties are logical
     (AC-116-3, R-116-4, R-116-11)
4. **An accessibility test helper** (axe-core in jsdom). Family tests call it for every
   documented state (R-116-8). It is wired into Vitest so that tests can live in
   `src/components/<Family>/tests/`, as the spec's Design section shows.

All checks run in the existing `quality` job of `.github/workflows/ci.yml` on
GitHub-hosted runners.

> **Blocking items before `/speckit-implement`**. The spec owner must confirm both.
>
> 1. **Existing families don't meet the contract yet** ([research R1](research.md#r1-existing-families-vs-the-contract)).
>    All 27 families keep their types in `src/types/`, and all their CSS is in
>    `src/styles/atlas-vue.css`. Migrating them is out of scope, because the spec says
>    "each is delivered against this contract". The plan therefore adds a closed
>    **legacy baseline** that can only shrink. Without it, turning on the checks would
>    break `main`.
> 2. **The spec's assumptions aren't met in code yet** ([research R2](research.md#r2-unmet-assumptions)).
>    `PrimitiveProps` is exported from `@atlas-vue/types`, not `@atlas-vue/primitive`.
>    `warnOnce` doesn't exist in `@atlas-vue/utils`. `@atlas-vue/locale` has no
>    `AtlasMessages` interface. Each of these belongs to its own module's spec and must
>    land first, or alongside this work under that module's own spec.

## Technical Context

**Language/Version**: TypeScript 7 (strictest config), Vue 3.5 SFCs, CSS (Tailwind CSS 4 layers). The lint rules and check script are Node 24 ES modules, the same runtime as CI.

**Primary Dependencies**:

- Library: Vue 3.5, class-variance-authority 0.7 and Tailwind CSS 4, all already declared.
- Build and test: Vite 8, Vitest 5 and jsdom 27. jsdom is new to `atlas-vue` and pinned to 27.4.0, the version already in the lockfile.
- Checks and lint: ESLint 10 with `eslint-plugin-vue`, already used. `postcss` parses CSS in the check script; it is already in the lockfile. `axe-core` 4.14.1 is the automated accessibility checker. It is also already in the lockfile but not declared by `atlas-vue` ([R4](research.md#r4-automated-accessibility-checker)).

**Storage**: N/A

**Testing**:

- `node --test eslint-rules/*.test.js` (`npm run test:lint-rules`) covers AC-116-1 and AC-116-2.
- `node --test` over `scripts/*.test.mjs`, followed by the check script (`npm run check:families -w atlas-vue`), covers AC-116-3 and AC-116-4.
- Vitest with per-file `@vitest-environment jsdom` runs the family accessibility tests.

**Target Platform**: The library targets browsers at the `cssTarget` floor (chrome120, edge120, firefox115, safari17). The checks run on GitHub-hosted `ubuntu-latest`.

**Project Type**: Library: a Vue component package in an npm and Nx monorepo, plus repository lint rules.

**Performance Goals**:

- The lint rules are pure path and AST checks and add no type-aware passes.
- The check script handles every family in a single pass.
- The package's fixed bundle size caps stay as they are. This feature adds no runtime code to the bundles.

**Constraints**:

- WCAG 2.2 AA (R-116-8). CSS uses logical properties only (R-116-11).
- Adding a family touches only its folder, `src/components/index.ts` and the root stylesheet (R-116-12). So no family list may exist in `eslint.config.js`, the check script, or the Vitest config.
- Checks fail closed (G-3).
- Checks run only on hosted CI (G-1).

**Scale/Scope**: 27 existing family folders under `src/components/`, not counting `Primitive`. Two new lint rules, one check script with two checks, one test helper, and edits to `eslint.config.js`, `vitest.config.ts`, `tsconfig*.json`, `package.json`, `src/styles/atlas-vue.css` and `.github/workflows/ci.yml`.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                           | Status          | Evidence                                                                                                                                                                                                                                                                                                          |
| ------------------------------ | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only             | PASS            | Every check runs in the `quality` job of `ci.yml` on `ubuntu-latest`. The package's repository policy says "CI is currently disabled; these local checks are the gate". That contradicts G-1 and `ci.yml`, so this plan does not rely on it and records it as a docs fix ([R8](research.md#r8-stale-package-guidance)). |
| G-2 No secrets in Git          | PASS (N/A)      | No credentials are involved.                                                                                                                                                                                                                                                                                      |
| G-3 Fail closed                | PASS            | The check script exits non-zero when a family has no `index.ts` or stylesheet, the stylesheet can't be parsed, the baseline is missing or malformed, or a baseline entry is stale. An unknown `@atlas-vue/*` specifier is rejected, not allowed ([contracts](contracts/)).                                        |
| G-4 Additive cloud IAM         | PASS (N/A)      | No cloud changes.                                                                                                                                                                                                                                                                                                 |
| G-5 Approval gates             | PASS            | No deploy path is touched. The baseline file can only shrink, and any change to it goes through normal review.                                                                                                                                                                                                    |
| G-6 One owner per contract     | PASS            | This feature owns the family layout contract, `domain-imports`, `i18n-exempt` and `check-families`. It only consumes `@atlas-vue/primitive`, `@atlas-vue/locale` and `@atlas-vue/utils` through their published entries.                                                                                          |
| G-7 Reproducible builds        | PASS            | `jsdom`, `axe-core` and `postcss` are pinned to exact versions and recorded in the committed `package-lock.json`.                                                                                                                                                                                                 |
| G-8 One spec, one concern      | PASS, with note | This plan stays within the family contract. Migrating families and the missing assumed exports are recorded as preconditions, not done here. Plan artifacts name code, never other specs.                                                                                                                         |
| Execution & merge requirements | PASS            | Hosted runners only. Merging needs explicit owner authorisation and all gates, including the package's CodeRabbit review gate and size tests.                                                                                                                                                                     |

**Post-design re-check (after Phase 1)**: PASS on all rules. The legacy baseline is not a
constitution violation. It is a scope decision that needs the owner's confirmation
(blocking item 1), so Complexity Tracking records it for visibility.

## Project Structure

### Documentation (this feature)

```text
.specify/features/116-atlas-vue-component-families/
├── spec.md              # symlink to specs/116-atlas-vue-component-families.md (approved; read-only)
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── family-layout.md     # the folder, naming, style, text and import contract one family must meet
│   ├── domain-imports.md    # the lint rule: inputs, decisions, messages
│   ├── i18n-lint.md         # bare-string rules + i18n-exempt directive rule
│   └── check-families.md    # CLI: layout + stylesheet checks, baseline, exit codes
└── tasks.md             # Phase 2 (/speckit-tasks, not created here)
```

### Source Code (repository root)

```text
eslint-rules/
├── domain-imports.js            # NEW  R-116-9 rule (static + dynamic imports, .ts and .vue)
├── domain-imports.test.js       # EXTEND  AC-116-1 cases
├── i18n-exempt.js               # NEW  requires "i18n-exempt: <reason>" on i18n disables
└── i18n-exempt.test.js          # NEW  AC-116-2 cases

eslint.config.js                 # EDIT  drop atlasFamilies + per-family import blocks; wire atlas/domain-imports and atlas/i18n-exempt

.github/workflows/ci.yml         # EDIT  quality job: + `npm run check:families -w atlas-vue`

packages/libs/atlas-vue/
├── package.json                 # EDIT  + check:families script; devDeps jsdom 27.4.0, axe-core 4.14.1, postcss (pinned)
├── vitest.config.ts             # EDIT  include src/components/*/tests/**/*.test.ts
├── tsconfig.json                # EDIT  exclude src/components/*/tests
├── tsconfig.test.json           # EDIT  include src/components/*/tests
├── scripts/
│   ├── check-families.mjs       # NEW  layout + stylesheet checks (CLI + exported pure functions)
│   ├── check-families.test.mjs  # NEW  node:test fixtures for AC-116-3/4
│   └── family-baseline.json     # NEW  closed, shrink-only list of legacy families and the checks they skip
└── src/
    ├── styles/atlas-vue.css     # EDIT  one `@import "../components/<Family>/<family>.css" layer(components);` per conforming family
    ├── tests/support/index.ts   # NEW  expectAccessible(el, options) on axe-core; alias @atlas-vue/testing-support (tests only)
    └── components/
        ├── index.ts             # unchanged by this feature; one export line per family
        └── <Family>/            # contract target (see contracts/family-layout.md)
            ├── index.ts
            ├── <Family><Part>.vue …
            ├── <family>.css
            ├── variants.ts      # when the family has variants
            ├── messages.ts      # when the family has text
            └── tests/
```

**Structure Decision**: The lint rules stay in the repo-level `eslint-rules/` folder,
next to the existing `exported-jsdoc` rule, and their tests run through the existing
`test:lint-rules` script. The family checks are a package script in
`packages/libs/atlas-vue/scripts/`, next to `dts-extensions.mjs`. Neither the rules nor
the script keep a family list. They find families by listing the folders in
`src/components/`, minus `Primitive`. Family tests live in each family's `tests/` folder,
as the spec's Design section shows. Vitest and tsconfig use globs to pick them up.

## Complexity Tracking

| Deviation                                                                                                                 | Why Needed                                                                                                                          | Simpler Alternative Rejected Because                                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `family-baseline.json` exempts legacy families from named checks, and `domain-imports` allows `@atlas-vue/types` for them | The 27 current families all break R-116-1 and R-116-4 (shared `src/types/`, one global stylesheet). Migrating them is out of scope. | Turning the checks on with no exemptions would fail CI on `main` straight away. Migrating every family here would break G-8 and the spec's own out-of-scope list. |
