# Research: atlas-vue Indicator (SPEC-151)

**Date**: 2026-12-11 | **Plan**: [plan.md](plan.md)

## Starting point

The family already exists in `packages/libs/atlas-vue` and covers most of the
behaviour in the spec. This feature brings the existing code in line with the
spec. It is not a new build.

| Spec item                                                                           | Current state                                                                                                             | Gap                                                                   |
| ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| R-151-1 root positions child                                                        | `IndicatorRoot.vue`, `.atlas-indicator-root { position: relative }` and absolute child                                    | None in behaviour; no tests                                           |
| R-151-2 props and defaults                                                          | `src/types/indicator.ts` + cva `defaultVariants`; `max: 99`; `as: "span"` on both parts                                   | Props/variants live in `@atlas-vue/types`, not in the family (see D2) |
| R-151-3 slot > count > dot, `max+`, zero                                            | `Indicator.vue` `v-if` / `displayCount`                                                                                   | None found by reading the code; no tests                              |
| R-151-4 hidden unless labelled                                                      | `aria-hidden="true"` without label; content `aria-hidden` + `.atlas-sr-only` label                                        | None found by reading the code; no tests                              |
| R-151-5 pulse stops under reduced motion                                            | `.atlas-indicator-ping` uses `ping` keyframes, `display: none` under `prefers-reduced-motion: reduce`                     | No style test                                                         |
| R-151-6 RTL mirroring                                                               | `inset-inline-*` plus `:dir(rtl)` transform flips                                                                         | No style test                                                         |
| Design: `variants.ts`, `indicator.css`, `index.ts` exports props types and variants | Variants in `src/types/indicator.ts`; CSS in `src/styles/atlas-vue.css` (lines ~2401–2559); `index.ts` exports parts only | Files need to move (D2, D3)                                           |
| AC-151-4 accessibility checks                                                       | No a11y tool declared in `atlas-vue/package.json`                                                                         | Tooling needed (D5)                                                   |
| Risk mitigation: docs                                                               | `docs/components/Indicator.md` exists                                                                                     | Needs a "not a live region" statement (D7)                            |

## Decisions

### D1 — Technical context comes from the spec's Stack field

- **Decision**: Vue 3.5, TypeScript 7, Vite 8, Vitest 5, Tailwind CSS 4,
  class-variance-authority 0.7, jsdom 27.
- **Rationale**: The user asked for this. It matches `atlas-vue/package.json`
  (vue ^3.5.45, vite 8.3.8, vitest ^5.1.2, tailwindcss ^4.3.3, cva ^0.7.1).
  The lockfile resolves jsdom 27.4.0, but atlas-vue does not declare it.
- **Alternatives considered**: None. The spec fixes the stack.

### D2 — Move variants and props types into the family folder

- **Decision**: Create `src/components/Indicator/variants.ts` holding
  `IndicatorVariants`, `IndicatorVariantProps`, `IndicatorProps` and
  `IndicatorRootProps`. Delete `src/types/indicator.ts` and its re-exports in
  `src/types/index.ts` (lines 84–88). `Indicator/index.ts` exports parts,
  props types and variants.
- **Rationale**: The spec's Design and the family rules in its Assumes field
  require it. The public names stay the same because the root entry exports
  both `./components` and `./types`, and the package exposes no `types`
  subpath. The names must be _moved_, not copied. Two `export *` sources with
  the same name would make the root export ambiguous, and TypeScript reports
  TS2308.
- **Alternatives considered**: Keep the types in `@atlas-vue/types` and
  re-export them from the family. Rejected because the family must own its
  variants, and a duplicate re-export through the root barrel conflicts. Keep
  the props in `types/` and move only the variants. Rejected because the props
  depend on the variants, and `types → components` imports risk breaking the
  `domain-imports` lint.
- **Note**: No other family has a `variants.ts` yet. Indicator would be the
  first, so the `domain-imports` lint must accept
  `@atlas-vue/components/Indicator/variants` imports. Check this in CI.

### D3 — Move the Indicator CSS into `indicator.css`

- **Decision**: Move the `@layer components { … }` Indicator block from
  `src/styles/atlas-vue.css` into `src/components/Indicator/indicator.css`,
  still wrapped in `@layer components`. Keep the shared `@keyframes ping`,
  `--atlas-indicator-ring-width` and `.atlas-sr-only` in `atlas-vue.css`
  because other families use them. Include the family file from
  `atlas-vue.css` with `@import`, so `style.css` and `tailwind.css` output
  stays the same and the layer order (`theme, base, components, utilities`)
  holds.
- **Rationale**: This is the spec's file layout. A single CSS entry point
  avoids a second stylesheet that consumers would have to load.
- **Alternatives considered**: Importing the CSS from `Indicator/index.ts`.
  Rejected because it ties the CSS to JS tree-shaking and splits
  `dist/atlas-vue.css`. Leaving the CSS where it is was also rejected because
  it contradicts the Design section.
- **Follow-up**: `src/tests/styles/logicalProperties.test.ts` reads only
  `atlas-vue.css`. Extend it, or the new style test, to cover
  `indicator.css` so the RTL rule (R-151-6) stays guarded.

### D4 — Tests go in `src/tests/components/Indicator/`, not `Indicator/tests/`

- **Decision**: Put the tests in
  `packages/libs/atlas-vue/src/tests/components/Indicator/` and
  `src/tests/styles/indicator.test.ts`.
- **Rationale**: `vitest.config.ts` only includes `src/tests/**/*.test.ts`,
  and the package guide requires tests in `src/tests`. Tests under
  `src/components/Indicator/tests/` would never run, so AC-151-1 ("`npm run
test`") could not pass. The spec's tree shows a `tests/` folder, but its
  acceptance criteria depend on the tests actually running.
- **Alternatives considered**: Widening the vitest `include`. Rejected because
  it changes a package convention for one family. **Flag for the spec owner**:
  this is a deliberate departure from the Design tree. The spec itself is not
  edited.

### D5 — Accessibility checks with axe-core in jsdom

- **Decision**: Declare pinned devDependencies `jsdom@27.4.0` and
  `axe-core@4.14.1` in `atlas-vue/package.json`. Both versions are already
  resolved in the root `package-lock.json`. The a11y test file opts in with
  `// @vitest-environment jsdom`, mounts each tone × placement, and runs
  `axe.run`. The other tests keep the default `node` environment and use the
  existing SSR `renderToString` pattern (see `Avatar.test.ts`).
- **Rationale**: AC-151-4 needs automated checks, and jsdom 27 is in the
  Stack. Exact pins and the committed lockfile satisfy G-7.
- **Limitation**: jsdom has no layout, so axe's `color-contrast` rule cannot
  run. The checks cover ARIA rules such as `aria-hidden-focus`,
  `aria-allowed-attr`, empty labels and nested interactive content. Tone
  contrast relies on the theme tokens, and the reviewer checks it in
  Storybook.
- **Alternatives considered**: `vitest-axe` or `@vue/test-utils`. Rejected
  because they add dependencies that are not in the lockfile, and plain
  `createApp().mount()` is enough. Running in a browser was also rejected:
  the stack uses jsdom, and Playwright belongs to the Storybook package.
- **Spend/approval**: Adding devDependencies is a reviewable `package.json`
  change. No new external service is involved.

### D6 — Keep the "pulse" as the existing `ping` halo

- **Decision**: Keep `.atlas-indicator-ping` with the `ping` keyframes and
  `display: none` under `prefers-reduced-motion: reduce`.
- **Rationale**: R-151-5 asks for "a pulse that stops". Hiding the layer
  stops it fully, and the indicator itself never animates. A style test
  (AC-151-3) asserts that the reduced-motion rule exists inside the
  `.atlas-indicator-ping` rule.
- **Alternatives considered**: Switching to `--animate-atlas-pulse` (an
  opacity fade). Rejected because the visible behaviour would change with no
  requirement asking for it.

### D7 — No `messages.ts`; document that the indicator is not a live region

- **Decision**: The family has no built-in text. The `label` prop is
  app-provided and `max+` is numeric, so there are no `useLocale().t` keys and
  no `messages.ts`. Update `docs/components/Indicator.md` in the same PR to
  say the indicator is not a live region. Link the `useHasText` live-region
  pattern that `src/composables/useHasText.ts` already documents.
- **Rationale**: The family rules require `messages.ts` only "when needed".
  The spec's Risks table and the package guide require the docs update.

### D8 — Where checks run

- **Decision**: All builds, tests and checks for this feature run on
  GitHub-hosted Actions runners.
- **Rationale**: Constitution G-1, the root `AGENTS.md` and the Atlas
  Execution Requirements all require hosted runners. The package guide
  (`packages/libs/atlas-vue/AGENTS.md`) says "CI is currently disabled; these
  local checks are the gate", which conflicts. The constitution and root
  instructions take precedence. If hosted Actions is unavailable, queue the
  work or escalate. Do not run the checks on agent compute or the shared GKE
  cluster.

## Edge cases settled for implementation

- `count` defined and `> max` → `"<max>+"`. `count === max` → `"<max>"`.
- `count === 0` with a slot → the slot renders as a pill, because the slot
  wins (R-151-3).
- `count === 0` with `showZero` → the pill shows `0`.
- `label` with a dot → the root is not `aria-hidden` and contains only the
  `.atlas-sr-only` label.
- The `processing` ping is always `aria-hidden`.
- Negative or non-integer counts are not specified. Render them as given and
  do not clamp. This is recorded here and not added as a requirement.

All Technical Context items are resolved. No `NEEDS CLARIFICATION` remains.
