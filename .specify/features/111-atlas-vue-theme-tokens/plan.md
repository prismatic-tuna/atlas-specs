# Implementation Plan: atlas-vue theme tokens

**Branch**: `111-atlas-vue-theme-tokens` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/111-atlas-vue-theme-tokens/spec.md`
(symlink to `specs/111-atlas-vue-theme-tokens.md`; read-only)

**Note**: This plan was produced by `/speckit-plan` without running git, builds,
tests or network commands. Everything about the current code comes from reading it.

## Summary

Move the `--atlas-*` design tokens out of the `@layer theme` block in
`packages/libs/atlas-vue/src/styles/atlas-vue.css` into a new
`src/styles/tokens.css`. Make that block meet R-111-1…R-111-8: `oklch()` colours,
the four categories `color`, `radius`, `text` and `z`, and paired line-heights.
`atlas-vue.css` imports `tokens.css`, so the published `atlas-vue/style.css`
still carries the tokens. `src/styles/tailwind.css` stays a values-free `@theme inline`
bridge. It is extended to every bridgeable token (colours, radii, font sizes with
line-heights). The four existing style tests are pointed at `tokens.css` and extended
so that each acceptance criterion AC-111-1…AC-111-4 has an automated check.

## Technical Context

**Language/Version**: CSS (cascade layers, custom properties, `oklch()`,
`color-mix()`), compiled by Tailwind CSS 4. The tests are TypeScript on Vitest.

**Primary Dependencies**: `tailwindcss` ^4.3.3, `@tailwindcss/vite` ^4.3.5 (library
build), `@tailwindcss/node` ^4.3.5 (test-time compile), `@atlas/pure-utils/branding`
(`brandingTokens`, `brandingReferences`). These are existing devDependencies, so no new
packages are needed.

**Storage**: N/A

**Testing**: Vitest in `packages/libs/atlas-vue/src/tests/styles/`. The tests are
`branding.test.ts`, `themeOrder.test.ts`, `logicalProperties.test.ts` and a new
`tokenCrossCheck.test.ts`.

**Target Platform**: Browsers in `css-target.ts` (`chrome120`, `edge120`,
`firefox115`, `safari17`). All of them support `@layer`, `oklch()`, `color-mix()`
and logical properties.

**Project Type**: Library (Vue component library that ships CSS)

**Performance Goals**: N/A. The CSS size change is negligible. The JS bundle-size caps
are unaffected because no JS changes.

**Constraints**: Tokens only declare values. Precedence comes from layer order, never
`!important`. No physical `left`/`right` in token CSS. The bridge redefines no value.
The app's Tailwind theme stays untouched in either import order.

**Scale/Scope**: About 60 colour tokens, plus 1 radius, 1 text size (with its line-height) and
1 z-index token. There are two CSS files and four test files.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Applies | Status           | Notes                                                                                                                                                                                                                                                                                                                                                                     |
| -------------------------- | ------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | Yes     | PASS (with note) | All checks in [quickstart.md](./quickstart.md) run on GitHub-hosted Actions. `packages/libs/atlas-vue/AGENTS.md` says "CI is currently disabled; these local checks are the gate". That conflicts with G-1 and the root `AGENTS.md`, and the constitution wins. If hosted Actions is unavailable, queue or escalate. Do not fall back to local, agent or cluster compute. |
| G-2 No secrets in Git      | No      | PASS             | Only CSS and tests change.                                                                                                                                                                                                                                                                                                                                                |
| G-3 Fail closed            | Yes     | PASS             | Tests fail, never skip, when an input is missing (a branding token, a referenced token, a compiled CSS output).                                                                                                                                                                                                                                                           |
| G-4 Additive cloud IAM     | No      | N/A              | No GCP change, so `infra/atlas-terraform/AGENTS.md` is not triggered.                                                                                                                                                                                                                                                                                                     |
| G-5 Approval gates         | Yes     | PASS             | No deploy. Merge needs explicit owner authorisation and all gates.                                                                                                                                                                                                                                                                                                        |
| G-6 One owner per contract | Yes     | PASS             | `@atlas/pure-utils/branding` owns the branding contract, and atlas-vue only consumes it. atlas-vue owns the token names and the `./style.css` / `./tailwind.css` exports.                                                                                                                                                                                                 |
| G-7 Reproducible builds    | Yes     | PASS             | No dependency or lockfile changes.                                                                                                                                                                                                                                                                                                                                        |
| G-8 One spec, one concern  | Yes     | PASS             | Tokens only. Component styles, keyframes and `--animate-*` stay where they are.                                                                                                                                                                                                                                                                                           |
| Execution & merge reqs     | Yes     | PASS             | Same as G-1 and G-5.                                                                                                                                                                                                                                                                                                                                                      |

**Gate result: PASS.** Research resolved two contradictions inside the approved spec
(R1 and R2 in [research.md](./research.md)). The spec owner should confirm both resolutions
before `/speckit-tasks`, because the spec itself must not be edited here.

**Post-design re-check: PASS.** The design adds no dependencies, infrastructure, secrets or
cross-project contracts.

## Project Structure

### Documentation (this feature)

```text
.specify/features/111-atlas-vue-theme-tokens/
├── spec.md              # Symlink to specs/111-atlas-vue-theme-tokens.md (never edit)
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   ├── tokens-css.md    # Public contract for atlas-vue/style.css tokens
│   └── tailwind-bridge.md  # Public contract for atlas-vue/tailwind.css
└── tasks.md             # Phase 2 output (/speckit-tasks; not created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
├── package.json                     # exports ./style.css → dist/atlas-vue.css,
│                                    #         ./tailwind.css → src/styles/tailwind.css (unchanged)
├── vite.config.ts                   # injects ./styles/atlas-vue.css (unchanged)
└── src/
    ├── styles/
    │   ├── tokens.css               # NEW: layer order + @layer theme { :root, :host { --atlas-* } }
    │   ├── atlas-vue.css            # CHANGED: @import "./tokens.css"; theme block removed;
    │   │                            #          Indicator ring width moved to its family
    │   └── tailwind.css             # CHANGED: @theme inline bridge extended to radius/text
    └── tests/styles/
        ├── branding.test.ts         # CHANGED: reads compiled tokens.css (AC-111-1)
        ├── themeOrder.test.ts       # CHANGED: also compiles tailwind.css bridge (AC-111-2)
        ├── logicalProperties.test.ts# CHANGED: also scans tokens.css + tailwind.css (AC-111-3)
        └── tokenCrossCheck.test.ts  # NEW: bridge ⊆ tokens, naming, oklch, line-height pairs (AC-111-4)
```

**Structure Decision**: This is a single library package. The spec names `tokens.css`
as the source of `atlas-vue/style.css`. The build already turns `atlas-vue.css` into
`dist/atlas-vue.css` (`vite.config.ts` plus the `assetFileNames` rename), so `atlas-vue.css`
imports `tokens.css`. That leaves the export map, the Vite entry and the publish
`files` list unchanged ([research.md](./research.md) R3).

## Complexity Tracking

No constitution violations to justify.

| Spec tension                                                                                       | Resolution                                                                                                                                                                    | See         |
| -------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| R-111-3 (`oklch()` only) vs R-111-4 (`brandingReferences` declared exactly, two values are `#fff`) | Declare the two reference pairs exactly as given (`#fff`) as the only colours exempt from `oklch()`, and enforce the exemption by an allowlist in the test. Owner to confirm. | research R1 |
| Design example `--atlas-text-2xs--line-height: 0.875rem` vs current `calc(1 / 0.625)` (= 1rem)     | Adopt the spec Design value `0.875rem`. This is a visible change to 2xs line-height (Indicator badge).                                                                        | research R2 |
