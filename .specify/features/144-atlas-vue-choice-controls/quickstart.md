# Quickstart: validating atlas-vue choice controls

## Where checks run

All builds, tests and checks run on **GitHub-hosted Actions** (G-1). Push the
task branch and open or update its PR. The package's CI job runs:

```bash
# executed by the hosted runner, in packages/libs/atlas-vue/
npm run test
```

Do not run these checks on local compute, the retired `atlas-sandbox` VM, or
the shared GKE cluster. If hosted Actions is unavailable, queue the run or
escalate.

## Prerequisites

- The `atlas-vue` package builds on CI as it does today.
- The Field (`useFieldControl`) and Busy (`useDisabledControl`) families, and
  `@atlas-vue/primitive` and `@atlas-vue/composables`, are available.
- The test setup provides an accessibility-check helper (research R-9).

## Validation scenarios

Each scenario is a component test under the family's `tests/` folder. The pass
condition for an AC is a green hosted CI run with these tests present.

| #   | Scenario                                                                                                           | Expected                                                                                                                                                                                    | AC                 |
| --- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| 1   | Mount each control with `v-model`, change it through the DOM                                                       | The model updates. Changing the model updates the DOM                                                                                                                                       | AC-144-1           |
| 2   | Mount each control uncontrolled with `defaultChecked`/`defaultValue`, then change the prop                         | The initial state matches the default. A later prop change is ignored (read once)                                                                                                           | AC-144-1           |
| 3   | Soft-disable (busy) each control, then click the checkbox/switch/radio or change the select                        | No `update:*` is emitted. Native `checked`/`value` equals the model                                                                                                                         | AC-144-2           |
| 4   | Set the checkbox model to `"indeterminate"`                                                                        | `el.indeterminate === true`, `aria-checked="mixed"`, `data-state="indeterminate"`                                                                                                           | AC-144-3           |
| 5   | Required checkbox group with nothing checked inside a `<form>`                                                     | `form.checkValidity() === false`. The first enabled box's `validationMessage` is the localised `checkbox.requiredMessage` (or `requiredMessage`). After checking one box, the form is valid | AC-144-3           |
| 6   | Radio group of A, B (disabled), C (soft disabled), D. Focus A and press `ArrowDown`                                | D is focused and selected. `ArrowDown` again wraps to A. `ArrowUp` from A selects D                                                                                                         | AC-144-4           |
| 7   | Checkbox group `name="topics"` with two boxes checked, inside a `<form>`                                           | `new FormData(form).getAll("topics")` equals the checked values in DOM order                                                                                                                | AC-144-5           |
| 8   | Radio group and select inside a form                                                                               | `FormData.get(name)` equals the selected value                                                                                                                                              | AC-144-5           |
| 9   | Run the accessibility helper over every documented state in [data-model.md](./data-model.md) for all four families | No violations. A control without an accessible name fails the check                                                                                                                         | AC-144-6           |
| 10  | Select with `placeholder` and `required`, no model                                                                 | The first option is `disabled` + `hidden` + selected, and the form is invalid                                                                                                               | R-144-8            |
| 11  | Use a radio item or a group label outside its root                                                                 | Mounting throws a descriptive error                                                                                                                                                         | G-3 (research R-8) |
| 12  | `form.reset()` after changes                                                                                       | Native state returns to the defaults and the model follows                                                                                                                                  | research R-11      |

Contracts for the asserted attributes and events are in [contracts/](./contracts/).
