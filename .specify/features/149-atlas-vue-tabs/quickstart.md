# Quickstart: validating atlas-vue Tabs

This guide shows how to prove the feature works. The API is in [contracts/tabs-component-api.md](./contracts/tabs-component-api.md). The state rules are in [data-model.md](./data-model.md).

## Where this runs

All builds, tests and checks run **only** on GitHub-hosted Actions, in the `quality` job of `.github/workflows/ci.yml`. That job runs on every `pull_request` (constitution G-1, root `AGENTS.md`).

- Do not run these checks on a developer machine, agent (Capy) compute, the retired `atlas-sandbox` VM or the shared GKE cluster.
- If hosted Actions is unavailable, queue or escalate. Do not fall back to another runner.
- `packages/libs/atlas-vue/AGENTS.md` says local checks are the gate. That guidance is out of date and overridden here (research R11).

## Prerequisites

- A PR from the task branch containing the implementation tasks, which `/speckit-tasks` generates from this plan.
- `packages/libs/atlas-vue/package.json` declares the exact-pinned devDependencies `jsdom@27.4.0` and `axe-core@4.14.1`, and the updated `package-lock.json` is committed (G-7).

## What the hosted `quality` job runs

These are the steps already in `ci.yml`. They are listed so reviewers know which result covers which check.

| Step                                      | Covers                                                                                                                              |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `npm ci`                                  | Lockfile is consistent with the new devDependencies                                                                                 |
| `npm run lint`, `npm run test:lint-rules` | `domain-imports` (no `../`), `exported-jsdoc`, Vue lint                                                                             |
| `npm run format:check`                    | Prettier, including `tabs.css`                                                                                                      |
| `npm run typecheck`                       | `vue-tsc` for src and tests, and the type re-exports                                                                                |
| `npm run build`                           | `dist/atlas-vue.css` contains the tab rules imported from `tabs.css`                                                                |
| `npm run lint:package -w atlas-vue`       | publint and attw on the package exports                                                                                             |
| `npm test`                                | All Vitest suites, including `src/tests/tabs/*`, the style tests and both bundle-size tests, plus the Storybook stories in Chromium |

## Validation scenarios

Each scenario maps to a test file in `packages/libs/atlas-vue/src/tests/tabs/`. Check the matching test names in the `npm test` log of the hosted run.

| #   | Scenario                                                                                                               | Expected result                                                                                                                                                      | Test file                                                                    | Spec                |
| --- | ---------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ------------------- |
| 1   | Horizontal LTR, 4 tabs with the 3rd disabled. Focus the 2nd tab and press ArrowRight, ArrowRight, Home, End, ArrowLeft | Focus goes to the 4th, then the 1st (wrap), 1st, 4th, then the 2nd (skips the 3rd)                                                                                   | `tabsKeyboard.test.ts`                                                       | AC-149-1, R-149-4   |
| 2   | Same as 1 with `dir="rtl"`, and again with `<html dir="rtl">` and no prop                                              | ArrowLeft moves to the next tab                                                                                                                                      | `tabsKeyboard.test.ts`                                                       | AC-149-1            |
| 3   | `orientation="vertical"`: ArrowDown and ArrowUp work, ArrowLeft and ArrowRight do nothing                              | As described                                                                                                                                                         | `tabsKeyboard.test.ts`                                                       | AC-149-1            |
| 4   | `loop=false` on the last tab, press ArrowRight                                                                         | Focus stays on the last tab                                                                                                                                          | `tabsKeyboard.test.ts`                                                       | R-149-2/4           |
| 5   | Automatic mode: an arrow key moves focus                                                                               | `v-model` updates and the panel switches                                                                                                                             | `tabsActivation.test.ts`                                                     | AC-149-2            |
| 6   | Manual mode: an arrow key moves focus, then Enter is pressed. Repeat with Space.                                       | Value is unchanged after the arrow and changes on Enter or Space                                                                                                     | `tabsActivation.test.ts`                                                     | AC-149-2            |
| 7   | Render and inspect the tabindex of every trigger                                                                       | Exactly one `tabindex="0"`, on the selected tab. Triggers are `<button role="tab">` with correct `aria-selected` and `data-state`.                                   | `tabsSemantics.test.ts`                                                      | AC-149-3, R-149-3   |
| 8   | Check the links between triggers and panels                                                                            | `trigger.aria-controls === panel.id` and `panel.aria-labelledby === trigger.id`. The panel has `tabindex="0"`. The list has `role="tablist"` and `aria-orientation`. | `tabsSemantics.test.ts`                                                      | AC-149-3, R-149-2/5 |
| 9   | Panel visibility matrix (selected × `forceMount` × `unmountOnHide`)                                                    | Matches the table in [data-model.md](./data-model.md#state-transitions), including a force-mounted panel keeping its content under `unmountOnHide`                   | `tabsPanels.test.ts`                                                         | R-149-5             |
| 10  | Server render, then hydrate in jsdom, with and without `baseId`                                                        | No hydration-mismatch warning. Ids are unchanged. `aria-controls` is present after `nextTick`.                                                                       | `tabsHydration.test.ts`                                                      | AC-149-4, R-149-6   |
| 11  | Distinct unicode values                                                                                                | Distinct ids (existing test)                                                                                                                                         | `tabsIds.test.ts`                                                            | R-149-6             |
| 12  | Run axe-core on horizontal, vertical and disabled-tab states                                                           | Zero violations. Only layout-dependent rules are disabled, by name.                                                                                                  | `tabsAccessibility.test.ts`                                                  | AC-149-5            |
| 13  | Run the style tests on `atlas-vue.css` together with `components/**/*.css`                                             | No physical inline properties. Branding and theme-order tests pass.                                                                                                  | `src/tests/styles/*`                                                         | Design (`tabs.css`) |
| 14  | Bundle-size tests                                                                                                      | Within the fixed caps. If a cap is exceeded, report the exact bytes to the owner and never raise the cap.                                                            | `src/tests/builder/bundleSize.test.ts`, `src/tests/flags/bundleSize.test.ts` | Package rule D59    |

## Done when

- The hosted `quality` job is green on the PR's final head. The PR body records that run's URL and the head SHA.
- `docs/components/Tabs.md` names `components/Tabs/tabs.css` as the source of the styles and documents how `forceMount` interacts with `unmountOnHide`.
- CodeRabbit's automatic review of the final head has finished and every finding is addressed.
- Merging needs explicit owner authorisation and every gate passing. This plan does not authorise a merge.
