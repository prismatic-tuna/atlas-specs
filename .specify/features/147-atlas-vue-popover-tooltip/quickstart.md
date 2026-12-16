# Quickstart: validating Popover and Tooltip

Every command below runs on **GitHub-hosted Actions runners** (constitution G-1). Do not run them on agent compute, a developer VM or the shared GKE cluster. If hosted Actions is unavailable, queue the run or escalate.

## Prerequisites

- The `atlas-vue` package builds, with its lockfile committed and unchanged (G-7).
- The CI job for `packages/libs/atlas-vue/` runs `npm ci` and `npm run test`, including the Vitest browser project (see research, assumption 3).

## Validation scenarios

| #   | Scenario                                                    | Expected outcome                                                                                                                  | AC       | Test file                              |
| --- | ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | -------- | -------------------------------------- |
| 1   | Press the popover trigger                                   | Content is shown with `role="dialog"`. Focus is on the first checkbox. The trigger has `aria-expanded="true"` and `aria-controls` | AC-147-1 | `Popover/tests/popover.test.ts`        |
| 2   | Press Escape while the popover is open                      | It closes and focus is on the trigger                                                                                             | AC-147-1 | same                                   |
| 3   | Press outside; separately, Tab out past the last control    | It closes and focus is not moved back                                                                                             | AC-147-1 | same                                   |
| 4   | Mount the popover inside an open shadow root and open it    | Focus lands on the first focusable element inside the shadow tree (`shadowRoot.activeElement`)                                    | AC-147-2 | `Popover/tests/popover.shadow.test.ts` |
| 5   | Hover the tooltip trigger with fake timers                  | Closed at 699 ms, open at 700 ms                                                                                                  | AC-147-3 | `Tooltip/tests/tooltip.test.ts`        |
| 6   | Close one tooltip, then hover another within 300 ms         | It opens at once. After 300 ms has passed, the delay applies again                                                                | AC-147-3 | same                                   |
| 7   | Keyboard focus on the trigger                               | It opens at once. Touch `pointerdown` followed by focus does not open it                                                          | AC-147-3 | same                                   |
| 8   | Pointer leave, then pointer enter the content within 150 ms | Stays open. It closes 150 ms after leaving, but not while the trigger has `:focus-visible`                                        | AC-147-4 | same                                   |
| 9   | Content near the viewport edge                              | `data-side` flips (for example `bottom` to `top`) and the content stays inside the viewport                                       | AC-147-5 | `*/tests/*.browser.test.ts`            |
| 10  | Accessibility checks, open and closed, for both families    | No violations. The tooltip trigger has `aria-describedby` only while open                                                         | AC-147-6 | `popover.test.ts`, `tooltip.test.ts`   |

Interfaces under test: [contracts/popover.md](./contracts/popover.md), [contracts/tooltip.md](./contracts/tooltip.md). State machines: [data-model.md](./data-model.md).

## Command executed by CI

```bash
# In packages/libs/atlas-vue/, on a GitHub-hosted runner
npm run test
```

A run passes when every scenario above is green in the CI job's results and the package's existing lint (`domain-imports`) and type checks pass in the same workflow.
