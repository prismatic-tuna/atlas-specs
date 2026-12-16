# Research: atlas-vue theme tokens

Phase 0 for [plan.md](./plan.md). The technical context comes from the spec's Stack
field and Design section. The current state comes from reading
`packages/libs/atlas-vue/src/styles/*`, `src/tests/styles/*`, `package.json`,
`vite.config.ts` and `packages/utils/pure-utils/src/branding.ts`. Nothing was built or
run.

## Current state (baseline)

- The tokens live in the `@layer theme { :root, :host { … } }` block at the top of
  `src/styles/atlas-vue.css` (lines 1–89). That file also holds about 2,500 lines of component
  styles. `tokens.css` does not exist.
- The block contains `--atlas-color-*` (about 60), `--atlas-text-2xs` plus its line-height,
  `--atlas-radius-pill`, `--atlas-indicator-ring-width`, and two Tailwind-namespace
  variables, `--animate-atlas-pulse` and `--animate-atlas-spin`.
- Some colour values are not `oklch()`: `#fff` (text-inverse, bg-surface-primary, icon-inverse) and
  `color-mix(in oklab, #fff|#000 N%, transparent)` (surface-inverse-hover,
  border-inverse-secondary, shadow-tertiary, shadow-secondary).
- `--atlas-z-popover` is read with a fallback (`var(--atlas-z-popover, 50)`) by the shared
  anchored-layer rule `[data-atlas-anchored][data-side]`, but it is never declared.
- `tailwind.css` maps only colour tokens with `@theme inline`.
- The tests read `atlas-vue.css` directly: `branding.test.ts` (AC-111-1),
  `themeOrder.test.ts` (AC-111-2) and `logicalProperties.test.ts` (AC-111-3). No test covers AC-111-4.

## R1: `#fff` branding references vs the `oklch()` requirement

- **Decision**: Declare `--atlas-color-text-inverse-default: #fff;` and
  `--atlas-color-bg-surface-primary-default: #fff;` exactly as `brandingReferences`
  gives them. These two pairs are the only colour values exempt from R-111-3. Every
  other colour, including `--atlas-color-icon-inverse-default` and the `color-mix()` mixes
  that use `#fff`/`#000`, moves to `oklch()`, e.g. `oklch(100% 0 0)` and
  `oklch(0% 0 0 / 5%)`. The cross-check test derives the exemption list from
  `brandingReferences` itself, so it cannot grow silently.
- **Rationale**: R-111-4 is the more specific rule. Its own wording ("exactly as given") and
  AC-111-1 make the literal value testable. `brandingReferences` is owned by
  `@atlas/pure-utils` (G-6), so atlas-vue may not change it. `#fff` and
  `oklch(100% 0 0)` render the same, so no colour changes.
- **Alternatives considered**: (a) Declare `oklch(100% 0 0)` for the reference tokens. This
  breaks R-111-4 and AC-111-1. (b) Change `brandingReferences` to `oklch()`. That is a
  separate concern owned by another package and outside this feature (G-6, G-8).
- **Follow-up**: The spec owner should confirm. If they would rather change
  `brandingReferences`, that is a separate pure-utils change, and the exemption can be dropped.

## R2: 2xs line-height value

- **Decision**: `--atlas-text-2xs--line-height: 0.875rem`, as in the spec Design.
- **Rationale**: The user asked for the Design section to be the technical context. The
  current `calc(1 / 0.625)` is a unitless ratio that works out to 1rem.
- **Alternatives considered**: Keep `calc(1 / 0.625)`, which follows Tailwind's ratio
  style and causes no visual change but disagrees with the Design. The change is visible
  in the Indicator badge (`src/styles/atlas-vue.css` around line 2483) and should be
  called out in the PR.

## R3: How `tokens.css` reaches `atlas-vue/style.css`

- **Decision**: `tokens.css` starts with
  `@layer theme, base, components, utilities;` followed by the `@layer theme` block.
  `atlas-vue.css` starts with `@import "./tokens.css";` and keeps its
  `@reference "tailwindcss/theme.css";` and component layers. The exports, the
  `vite.config.ts` entry injection and `files` stay unchanged.
- **Rationale**: Tailwind 4 inlines relative `@import`s, so `dist/atlas-vue.css`
  (`./style.css`) still contains the tokens. The layer-order statement must come
  first in the compiled output, and putting it at the top of `tokens.css` does that.
  Nothing outside the package needs to change.
- **Alternatives considered**: Add a separate `./tokens.css` export. The spec does not ask
  for one, and it would add a second entry point to keep in step.

## R4: Which tokens belong in `tokens.css` (R-111-1)

- **Decision**:
  - **Keep** every `--atlas-color-*`, `--atlas-radius-pill` and `--atlas-text-2xs` (plus its
    line-height).
  - **Add** `--atlas-z-popover: 50`. It is shared by every anchored family through
    `[data-atlas-anchored]`, and today it is read but never declared.
  - **Move out** `--atlas-indicator-ring-width`. It has only one family and is not
    in a token category. It goes to the Indicator rules in `atlas-vue.css` as a
    family-scoped custom property.
  - **Move out** `--animate-atlas-*`. These are Tailwind-namespace animation variables,
    not `--atlas-*` tokens, and they belong next to their `@keyframes` in `atlas-vue.css`.
    They are component styles and out of scope, so they are moved, not redesigned.
- **Rationale**: R-111-1 fixes the categories to `color|radius|text|z` and excludes
  tokens used by a single family.
- **Alternatives considered**: Keep the indicator and animate variables in the theme
  block. That breaks R-111-1 and the naming check.

## R5: Naming grammar and existing names

- **Decision**: The cross-check accepts
  `--atlas-color-<role>(-<variant>)*(-<state>)?`, `--atlas-radius-<name>`,
  `--atlas-text-<size>` / `--atlas-text-<size>--line-height` and `--atlas-z-<layer>`,
  where role ∈ {`bg-fill`, `bg-surface`, `bg-overlay`, `border`, `text`, `icon`,
  `shadow`}. Variant and state segments are optional, because existing tokens such as
  `--atlas-color-border-control`, `--atlas-color-border-subtle` and
  `--atlas-color-bg-surface-inverse-overlay` have no state, and some branding tokens
  use them. No token is renamed.
- **Rationale**: Renaming would break `brandingTokens` and `brandingReferences` (R-111-4)
  and the components that use the tokens. The spec's own example names fit this grammar.
- **Alternatives considered**: Enforce exactly four segments. That would force renames
  of branding-contract names this feature does not own.

## R6: Bridge coverage and Tailwind namespaces (R-111-5)

- **Decision**: The bridge maps
  - `--atlas-color-X` → `--color-atlas-X`
  - `--atlas-radius-X` → `--radius-atlas-X`
  - `--atlas-text-X` → `--text-atlas-X`, and `--atlas-text-X--line-height` →
    `--text-atlas-X--line-height`

  z tokens are not bridged. Tailwind 4 has no z-index theme namespace, so apps use
  `z-(--atlas-z-popover)`. Every right-hand side is `var(--atlas-…)` and never a literal.

- **Rationale**: These are Tailwind 4's documented namespaces, and they produce `bg-atlas-*`,
  `rounded-atlas-*` and `text-atlas-2xs`. With `@theme inline`, utilities emit
  `var(--atlas-…)` directly, so tenant overrides flow through.
- **Alternatives considered**: Map colours only, as today. This leaves radius and text tokens
  without matching utilities, against Goal 3.

## R7: Keeping the app theme intact (R-111-6, AC-111-2)

- **Decision**: Neither file declares any Tailwind theme variable that has a value. Only `--atlas-*`
  is declared in `tokens.css`, and `tailwind.css` has only `@theme inline` aliases in the
  `--*-atlas-*` sub-namespace. `themeOrder.test.ts` keeps its "declares no Tailwind theme
  variables" check, now run against compiled `atlas-vue.css`. A new case compiles an app
  theme with `--spacing: 0.3rem` plus `@import "atlas-vue/tailwind.css"` (via `base`), in
  both orders, and checks that `0.3rem` is the only `--spacing`.
- **Rationale**: Layer order alone cannot protect `--spacing` if atlas-vue emitted one in
  `@layer theme`. The only reliable guarantee is to never emit one.
- **Alternatives considered**: Rely on layer order. This fails when both stylesheets
  declare the same property in the same layer.

## R8: Test inputs and fail-closed behaviour (G-3)

- **Decision**: AC-111-1 compiles `tokens.css` with `@tailwindcss/node` and asserts on
  the output, which is the built CSS without a full Vite build. Each test reads files
  through `readFileSync` with no existence guard, so a missing file throws. Empty
  `brandingTokens` or an empty bridge is a failure, not a pass.
- **Rationale**: This matches the existing `themeOrder.test.ts` pattern. Tests stay
  independent of build order on the hosted runner.
- **Alternatives considered**: Read `dist/atlas-vue.css`. That makes `npm test` depend on a
  prior `npm run build`, and it skips silently or fails confusingly when dist is stale.

## R9: Where checks run (G-1)

- **Decision**: All checks run on GitHub-hosted Actions. The package-level
  repository policy statement "CI is currently disabled; these local checks are the gate"
  is superseded by the constitution (G-1) and the root repository policy. If hosted Actions is
  unavailable, queue or escalate. Do not run locally, on local compute, on the retired
  `atlas-sandbox` VM or on the shared GKE cluster.
- **Rationale**: The constitution takes precedence.
- **Follow-up**: Raise the stale package-level line with the owner. Fixing it is outside
  this feature.

No `NEEDS CLARIFICATION` items remain. R1 and R2 need owner confirmation but do not block
the design.
