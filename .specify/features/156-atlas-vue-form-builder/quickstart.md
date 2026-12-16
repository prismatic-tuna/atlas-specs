# Quickstart: validating the atlas-vue form builder

These scenarios prove that SPEC-156 works end to end. Per constitution G-1,
**every command below runs on GitHub-hosted Actions runners**, never on a
developer machine, local compute, a VM or the shared GKE cluster. If hosted
Actions is unavailable, queue the run or escalate it.

References: [contracts/form-builder-api.md](./contracts/form-builder-api.md) and
[data-model.md](./data-model.md).

## Prerequisites (in the Actions job)

- Node and npm at the repo's pinned versions; `npm ci` from the committed lockfile (G-7).
- Zod, Valibot and ArkType installed as **dev** dependencies only (AC-2 fixtures).
- jsdom 27 environment configured in `packages/libs/atlas-vue/vitest.config.ts`.

## Job steps

```sh
npm ci
npm run lint
npm run typecheck -w atlas-vue
npm run build -w atlas-vue
npm test -w atlas-vue
npm test -w atlas-vue -- src/tests/builder/bundleSize.test.ts
npm run lint:package -w atlas-vue
```

## Scenarios and expected outcomes

| #   | Scenario                                                                            | Test location                             | Expected                                                                                                                                                              |
| --- | ----------------------------------------------------------------------------------- | ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Render one field of each of the 9 preset types                                      | `src/tests/builder/FormBuilder.test.ts`   | Each control sits inside a labelled `AtlasField`; a registry override for `input` replaces the preset (AC-1).                                                         |
| 2   | `required` + `minLength` + a field `validate` + a validator (Zod, Valibot, ArkType) | `FormBuilder.test.ts`, `validate.test.ts` | One message per field, from the earliest failing layer; switching locale updates the shown text (AC-2).                                                               |
| 3   | Hide a field via `visible`, disable another                                         | `FormBuilder.test.ts`                     | Neither is validated nor present in `output`; both are present in `context.input` (AC-3).                                                                             |
| 4   | Submit returns a pending promise, then `{ errors: { email }, formError }`           | `FormBuilder.test.ts`                     | Second submit ignored while busy; `aria-busy` set and announced; errors on `email` and at form level (AC-4).                                                          |
| 5   | Array with `min: 1`, `max: 3`, `rowKey: "id"`; add/remove/move                      | `formArray.test.ts`                       | Add disabled at 3, Remove disabled at 1; focused input keeps focus after move; without registration the field is skipped with a warning (AC-5).                       |
| 6   | Two-step form; invalid step 1; server error on a step-1 field from step 2           | `FormStepsWrapper.test.ts`                | Next blocked on errors; on server error the view returns to step 1 and focuses the field (AC-6).                                                                      |
| 7   | Same schema with `untrusted`                                                        | `validate.test.ts`                        | `validate` callback never invoked, `pattern` ignored (AC-7).                                                                                                          |
| 8   | Built consumer importing only `AtlasFormBuilder`                                    | `bundleSize.test.ts` (after build)        | No `formArray`/`AtlasFormSteps` code in output; within the package size caps (AC-8). If a cap is exceeded, report the exact bytes to the owner. Do not raise the cap. |
| 9   | Accessibility checks on valid form, invalid form, rows, steps                       | component tests above                     | No violations (AC-9).                                                                                                                                                 |
| 10  | `FormValues<typeof schema>`                                                         | `builder.types.test.ts`                   | `email: string`, `seats: string`, an array of row objects, a checkbox as `boolean`.                                                                                   |

## Done when

Every step in the hosted Actions job passes on the PR head. The job URL and
head SHA are recorded in the PR body, and `docs/builders.md` and `docs/i18n.md`
are updated in the same PR.
