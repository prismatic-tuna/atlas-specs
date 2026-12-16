# Quickstart: validating the atlas-vue Indicator (SPEC-151)

## Where this runs

Run every command below **on GitHub-hosted Actions runners** for the PR head
(Constitution G-1, root repository policy). Do not run them on local compute, the
retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is
unavailable, queue the work or escalate. Record the head SHA and every result,
including failures, in the PR body.

## Prerequisites

- Node and npm versions as pinned by the repository. Install with `npm ci`
  against the committed `package-lock.json`.
- `atlas-vue` devDependencies include pinned `jsdom` and `axe-core`
  (research D5).

## Commands (repository root)

```sh
npm ci
npm run lint                     # includes domain-imports, exported-jsdoc
npm run format:check
npm run typecheck -w atlas-vue   # catches duplicate/ambiguous root exports
npm run build -w atlas-vue
npm test -w atlas-vue
npm test -w atlas-vue -- src/tests/builder/bundleSize.test.ts src/tests/flags/bundleSize.test.ts
npm run lint:package -w atlas-vue
npm test -w @atlas/storybook-vue
```

## Scenarios and expected outcomes

| Scenario                | Test location                                                                     | Expected                                                                                                                                                                                |
| ----------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AC-151-1 count rules    | `src/tests/components/Indicator/Indicator.test.ts`                                | `count=5` → `5`; `count=120` → `99+`; `count=120,max=9` → `9+`; `count=0` → empty output; `count=0,showZero` → `0`; no props → `--dot`; slot `New` with `count=3` → `New` with `--pill` |
| AC-151-1 root           | same folder, `IndicatorRoot.test.ts`                                              | Default `<span class="atlas-indicator-root">`; `as`/`asChild` respected                                                                                                                 |
| AC-151-2 hidden/label   | `Indicator.test.ts`                                                               | No label → root `aria-hidden="true"`; with label → content `aria-hidden="true"` and a `.atlas-sr-only` node with the label text; empty-string label behaves as no label                 |
| AC-151-3 reduced motion | `src/tests/styles/indicator.test.ts`                                              | `indicator.css` puts `display: none` for `.atlas-indicator-ping` under `prefers-reduced-motion: reduce`                                                                                 |
| R-151-6 RTL             | `src/tests/styles/indicator.test.ts` and the extended `logicalProperties.test.ts` | No physical `left`/`right` in `indicator.css`; each placement has a `:dir(rtl)` translate flip                                                                                          |
| AC-151-4 a11y           | `src/tests/components/Indicator/a11y.test.ts` (`@vitest-environment jsdom`)       | `axe.run` has zero violations for 5 tones × 4 placements, labelled and unlabelled, inside a root wrapping a labelled button                                                             |
| Exports                 | `typecheck`, `lint:package`                                                       | Root entry exports the 6 names in [contracts/indicator-api.md](contracts/indicator-api.md) exactly once                                                                                 |
| Size caps               | bundle size tests                                                                 | Pass under the existing caps. If a cap is exceeded, report the exact bytes to the owner and never raise the cap                                                                         |
| CSS unchanged in output | `build`                                                                           | `dist/atlas-vue.css` still contains the `.atlas-indicator` rules inside `@layer components`                                                                                             |

## Manual check (reviewer, Storybook)

Contrast cannot be checked by axe in jsdom. In the Indicator stories, check
the `warning` tone (dark text on the warning fill) and the white ring against
the surface, in both LTR and `dir="rtl"`.

## Docs

`docs/components/Indicator.md` states that the indicator is not a live region
and links the live-region pattern.
