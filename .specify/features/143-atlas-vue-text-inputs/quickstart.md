# Quickstart: validating the Input family

## Prerequisites

- The `atlas-vue` package builds. The Field family (`useFieldControl`), the Busy
  family (`useDisabledControl`), `@atlas-vue/primitive` and
  `@atlas-vue/composables` are available.
- **All commands run on GitHub-hosted Actions runners** (constitution G-1).
  Results from a developer machine, the shared GKE cluster or the retired
  `atlas-sandbox` VM don't count for acceptance.

## Run

On the PR's hosted Actions job, working directory `packages/libs/atlas-vue/`:

```bash
npm ci
npm run test      # Vitest 5 + jsdom 27, includes accessibility checks
```

The package's existing lint job also has to pass, including `domain-imports`.

## Scenarios → expected outcomes

| #   | Scenario                                                                              | Expected                                                                                                                                | Covers                     |
| --- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| 1   | Mount `AtlasInput` with `v-model="name"`, type "Ada"                                  | `name === "Ada"`. Setting `name = "Bo"` updates the element's value.                                                                    | AC-143-1, R-143-2          |
| 2   | Mount `AtlasInputTextarea` with `default-value="x"`, then change the prop to `"y"`    | The element shows `x` and keeps the user's edits. The prop change is ignored. `form.reset()` restores `x`.                              | AC-143-1, R-143-2          |
| 3   | Put `AtlasInput` inside `AtlasField` with a label, description and invalid state      | The input has the field's `id` and `aria-describedby`, plus `aria-invalid="true"` and `data-invalid`.                                   | AC-143-2, R-143-1, R-143-4 |
| 4   | Make a field busy while the input has focus, then type and paste                      | Focus stays, the value doesn't change, and `new FormData(form)` still contains the value.                                               | AC-143-3, R-143-5          |
| 5   | Hard-disable the field                                                                | The element has `disabled` and is absent from `FormData`.                                                                               | R-143-5                    |
| 6   | Mount `AtlasInputDate` with `min="2026-01-01"` and `v-model`, then set `"2026-03-04"` | The element has `type="date"` and `min`, and the model is the string `"2026-03-04"`.                                                    | R-143-3, D-143-2           |
| 7   | Mount `AtlasInputTime` with `step="60"`, then set `"09:30"`                           | The element has `type="time"` and the model is `"09:30"`.                                                                               | R-143-3                    |
| 8   | Pass `autocomplete`, `placeholder` and an `@focus` listener                           | Attributes and the listener land on the native element. The component declares no emits other than the model update and no named slots. | R-143-6                    |
| 9   | Run accessibility checks in default, invalid, required, disabled and busy states      | No violations.                                                                                                                          | AC-143-4                   |

The props and attributes are described in
[contracts/input-components.md](contracts/input-components.md), and the state
rules in [data-model.md](data-model.md).
