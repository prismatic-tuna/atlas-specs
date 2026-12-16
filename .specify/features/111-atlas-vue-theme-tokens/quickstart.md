# Quickstart: validating atlas-vue theme tokens

**Where this runs**: only on GitHub-hosted Actions runners (constitution G-1). Do not run
these checks on a developer machine, agent compute, the retired `atlas-sandbox` VM or
the shared GKE cluster. If hosted Actions is unavailable, queue or escalate.

## Prerequisites

- A PR head that contains the changes in [plan.md](./plan.md#source-code-repository-root).
- A hosted workflow job on the PR head that runs `npm ci` from the repository root.

## Scenarios

| #   | Proves                                                                                                                  | Command (in the hosted job, from the repo root)                                                                                                     | Expected                                                                                                    |
| --- | ----------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| 1   | AC-111-1: every branding token and reference is declared                                                                | `npm test -w atlas-vue -- src/tests/styles/branding.test.ts`                                                                                        | Pass. Removing any `brandingTokens` key from `tokens.css` makes it fail.                                    |
| 2   | AC-111-2: the app's `--spacing: 0.3rem` survives both import orders, for `style.css` and `tailwind.css`                 | `npm test -w atlas-vue -- src/tests/styles/themeOrder.test.ts`                                                                                      | Pass. The only `--spacing` is `0.3rem`.                                                                     |
| 3   | AC-111-3: no physical properties in token CSS                                                                           | `npm test -w atlas-vue -- src/tests/styles/logicalProperties.test.ts`                                                                               | Pass for `tokens.css`, `tailwind.css` and `atlas-vue.css` (the existing positioning-engine exemption only). |
| 4   | AC-111-4, plus R-111-1/3/5/8: bridge ⊆ tokens, naming grammar, `oklch()` rule, no literals in bridge, line-height pairs | `npm test -w atlas-vue -- src/tests/styles/tokenCrossCheck.test.ts`                                                                                 | Pass. Each rule has its own `it`.                                                                           |
| 5   | The published `style.css` contains the tokens                                                                           | `npm run build -w atlas-vue`, then check that `dist/atlas-vue.css` begins with the layer order and contains `--atlas-color-bg-fill-primary-default` | Layer statement first. Tokens are present inside `@layer theme`.                                            |
| 6   | The package still publishes correctly                                                                                   | `npm run lint:package -w atlas-vue`                                                                                                                 | Pass (exports unchanged).                                                                                   |
| 7   | Nothing else regressed                                                                                                  | The full gate list in `packages/libs/atlas-vue/AGENTS.md` ("Build and test"), run in hosted Actions                                                 | All pass. Bundle-size tests are unchanged, because no JS changed.                                           |

## Reviewer checks (manual)

- The 2xs line-height change (`1rem` → `0.875rem`, research R2) is called out in the PR
  body. The owner has confirmed it or asked for it to be reverted.
- The `#fff` reference exemption (research R1) is called out, and the owner has confirmed it.

Contracts: [tokens-css.md](./contracts/tokens-css.md),
[tailwind-bridge.md](./contracts/tailwind-bridge.md). Entities and rules:
[data-model.md](./data-model.md).
