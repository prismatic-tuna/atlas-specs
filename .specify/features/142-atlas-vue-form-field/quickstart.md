# Quickstart: validating atlas-vue Form and Field (SPEC-142)

## Where checks run

Under constitution G-1 and the root repository policy, **every command below runs on
GitHub-hosted Actions runners** through `.github/workflows/ci.yml` on the PR head.
Do not run them on a developer machine, local compute, the retired
`atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable,
queue or escalate. The package repository policy says that local checks are the gate;
that is superseded by G-1 (see plan, Constitution Check).

## Prerequisites

- The Busy family exports `AtlasBusyScope`, `useBusyScope` and
  `provideDisabledScope` (plan open item 1, research R-2).
- `axe-core` is pinned exactly in `packages/libs/atlas-vue/package.json`, and the
  lockfile is committed (research R-9).
- Tests are under `packages/libs/atlas-vue/src/tests/components/{Form,Field}/`
  (plan open item 2).

## CI job steps (repository root, on the PR head)

```sh
npm ci
npm run lint                       # includes domain-imports and exported-jsdoc rules
npm run format:check
npm run test:lint-rules
npm run typecheck -w atlas-vue
npm run build -w atlas-vue
npm test -w atlas-vue              # AC-142-1 … AC-142-5
npm test -w atlas-vue -- src/tests/builder/bundleSize.test.ts src/tests/flags/bundleSize.test.ts
npm run lint:package -w atlas-vue
npm test -w @atlas/storybook-vue   # stories incl. renamed Field story, addon-a11y
```

The PR body records each result and the tested head SHA.

## Validation scenarios

The contracts are in [contracts/form.md](./contracts/form.md) and
[contracts/field.md](./contracts/field.md). The state rules are in
[data-model.md](./data-model.md).

| #   | Scenario                                                                                       | Expected outcome                                                                                                                                                                                                                                   | AC                |
| --- | ---------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| 1   | Mount `AtlasForm` with `onSubmit` returning a pending promise. Submit, then submit again       | First submit: `onSubmit` is called once with `(SubmitEvent, FormData)`, and the default slot `busy` and `aria-busy` are set. Second submit: the event is prevented and `onSubmit` is not called again. After the promise resolves, `busy` is false | AC-142-1          |
| 2   | `AtlasForm` without `onSubmit`. Dispatch a submit event                                        | `event.defaultPrevented === false`                                                                                                                                                                                                                 | AC-142-2          |
| 3   | `AtlasForm` with `disabled`, or inside a blocked `AtlasBusyScope`. Submit                      | The event is prevented and `onSubmit` is not called                                                                                                                                                                                                | R-142-3           |
| 4   | Descendant calls `useForm()`                                                                   | Gets `{ busy, blocked, track, disabled }` matching the slot props. Calling it outside a form throws                                                                                                                                                | R-142-4           |
| 5   | `AtlasField label="Email" description="Used for sign-in"` around `AtlasInput` with no message  | The input `id` equals the label `for`. `aria-describedby` equals the description id only. The message has no `id` and `data-empty`                                                                                                                 | AC-142-3          |
| 6   | The same field with `aria-describedby="hint"` on the input, then the message set to "Required" | `aria-describedby` is `"hint <descriptionId> <messageId>"`. Clearing the message removes `<messageId>` with no app code                                                                                                                            | AC-142-3, D-142-2 |
| 7   | Whitespace-only message (`"  "`)                                                               | It is not referenced and has no `id`                                                                                                                                                                                                               | R-142-6           |
| 8   | `AtlasForm disabled` with two fields. One control has `:disabled="false"`                      | The first control is disabled. The second is enabled                                                                                                                                                                                               | AC-142-4          |
| 9   | Control passes its own `id="custom"` inside `AtlasFieldRoot controlId="root"`                  | The control `id` is `custom`, and the label `for` is `custom`                                                                                                                                                                                      | R-142-7           |
| 10  | axe on valid, `invalid`, `required` and `disabled` fields (color-contrast off)                 | No violations. Invalid fields have `aria-invalid="true"`. Required fields have native `required`                                                                                                                                                   | AC-142-5          |
| 11  | Import `AtlasForm`, `useForm`, `AtlasField*` and `useFieldControl` from `atlas-vue`            | All resolve from the root entry. `lint:package` passes                                                                                                                                                                                             | Delivers          |

## Done when

Every CI step above passes on hosted runners for the PR head. No bundle-size cap
is exceeded; an exceeded cap is reported to the owner and never raised. The
`docs/components/Form.md` and `Field.md` docs are updated in the same PR.
