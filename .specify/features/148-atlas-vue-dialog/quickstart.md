# Quickstart: validating atlas-vue Dialog

All checks run on **GitHub-hosted Actions** (constitution G-1; root
repository policy). Do not run them on local compute, the retired `atlas-sandbox`
VM, or the shared GKE cluster. If hosted Actions is unavailable, queue the
run or escalate.

## Prerequisites

- A PR on the task branch that contains the changes listed in
  [plan.md](plan.md#source-code-repository-root).
- The `quality` job in `.github/workflows/ci.yml` (`ubuntu-latest`). It runs
  `npm ci`, lint, `test:lint-rules`, format check, typecheck, build,
  `lint:package -w atlas-vue`, installs Playwright Chromium, then runs
  `npm test`.
- If research R5 is approved, the browser-mode dev dependency is pinned in
  `package-lock.json` (G-7).

## Scenarios

| #   | Scenario                                           | Test file (under `packages/libs/atlas-vue/src/tests/components/Dialog/`) | Expected                                                                                                                                            |
| --- | -------------------------------------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Trigger click opens the dialog                     | `dialog.test.ts`                                                         | `showModal` called once; content `data-state="open"`; trigger `aria-expanded="true"` (AC-148-1)                                                     |
| 2   | Escape / backdrop press, uncontrolled              | `dialog.test.ts`                                                         | `cancel`, and a click outside the dialog's box, move it to `closing`, then `closed` (AC-148-1)                                                      |
| 3   | Escape / backdrop press, controlled parent refuses | `dialog.test.ts`                                                         | Model stays `true`; `data-state` stays `open`; the element stays open (AC-148-1)                                                                    |
| 4   | Exit animation                                     | `dialog.test.ts` with a stubbed `getAnimations`                          | `data-state="closing"` until `.finished` resolves; then `close()` and `data-state="closed"` (AC-148-2)                                              |
| 5   | Reduced motion                                     | `dialog.test.ts` with `matchMedia` returning reduce                      | Closes at once, with no `closing` step visible after the tick (AC-148-2)                                                                            |
| 6   | Reopen while closing                               | `dialogMachine.test.ts`                                                  | `closing --OPEN--> open`; a stale `SETTLED` is ignored                                                                                              |
| 7   | Focus returns to the trigger                       | `dialogFocus.browser.test.ts` (Chromium)                                 | After closing from inside the dialog, `document.activeElement` is the trigger. When focus moved outside the dialog first, it stays there (AC-148-3) |
| 8   | Non-`dialog` element / missing name                | `dialog.test.ts`                                                         | `console.warn` is called exactly once for each, across two mounts (AC-148-4)                                                                        |
| 9   | Accessibility, dialog and drawer                   | `dialog.test.ts`                                                         | The research R6 assertions pass for `side` unset and `side="end"` (AC-148-5)                                                                        |
| 10  | Side aliases                                       | `src/tests/components/dialogSide.test.ts` (exists)                       | Still passes                                                                                                                                        |

## Running

Push the branch and open or update the PR. The `quality` job runs the suite.
The commands it uses, for reference only (do not run them outside hosted
Actions):

```sh
npm ci
npm run typecheck
npm run build
npm test                 # includes atlas-vue Vitest and @atlas/storybook-vue
```

Also confirm in the same CI run that the builder and flags bundle-size tests
pass (`src/tests/builder/bundleSize.test.ts`,
`src/tests/flags/bundleSize.test.ts`), and record the head SHA and results in
the PR body.

## Done when

- Scenarios 1–10 pass in the hosted `quality` job on the PR head.
- `docs/components/Dialog.md` describes `closing`, reduced motion, the
  refusal behaviour and the two warnings.
- The CodeRabbit review of the head is complete with every finding addressed,
  and the existing review and merge gates are untouched.
