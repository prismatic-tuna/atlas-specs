# Quickstart: validating the atlas-vue Primitive

All checks run on **GitHub-hosted Actions**, in the `ci.yml` job triggered by
the PR (G-1). Do not run them on local compute, a developer machine, the
retired `atlas-sandbox` VM, or the shared GKE cluster. If hosted Actions is
unavailable, queue or escalate.

## Prerequisites

- The PR branch contains the changes listed under Project Structure in
  [plan.md](./plan.md).
- `jsdom` is declared in `packages/libs/atlas-vue/package.json` devDependencies,
  and `package-lock.json` is committed (G-7).

## What the hosted job runs

These are the steps of the existing `ci.yml` job, listed for reference:

```sh
npm ci
npm run lint                 # includes the stricter Primitive import rule
npm run test:lint-rules      # AC-113-5 negative test
npm run format:check
npm run typecheck            # vue-tsc on Primitive.vue / Slot.vue
npm run build
npm run lint:package -w atlas-vue
npm test                     # atlas-vue Vitest, including the bundle-size tests
```

## Scenarios and expected outcomes

| #   | Scenario                                                                                       | Test file (under `packages/libs/atlas-vue/src/tests/components/Primitive/`)                  | Expected                                                                                                                                                                         |
| --- | ---------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Default render                                                                                 | `Primitive.test.ts`                                                                          | A `<div>` with the passed attributes and slot content                                                                                                                            |
| 2   | `as="a"` and `as=` a component                                                                 | `Primitive.test.ts`                                                                          | Renders `<a>` or the component, with the attributes and slot (AC-113-1)                                                                                                          |
| 3   | Each void tag with slot content                                                                | `Primitive.test.ts`                                                                          | Renders the element and no children for each of the 13 void tags (AC-113-1)                                                                                                      |
| 4   | `asChild` + one child with `class`, `style` and an attribute                                   | `Primitive.test.ts` / `Slot.test.ts`                                                         | The child carries the merged class and style, and the child's attribute value wins (AC-113-2)                                                                                    |
| 5   | `asChild` + two children, text only, and an `v-if` comment next to one child                   | `Slot.test.ts`                                                                               | Two children or text only render unchanged with exactly one `console.warn` in development. The comment is ignored, so the one child is cloned (AC-113-2, R-113-3).               |
| 6   | Production mode / no attributes                                                                | `Slot.test.ts`                                                                               | No warning                                                                                                                                                                       |
| 7   | Event ordering                                                                                 | `mergeSlotProps.test.ts`                                                                     | The child runs first. A `preventDefault()` in the child means the parent does not run. Without one, the parent runs exactly once. Handlers on only one side run once (AC-113-3). |
| 8   | Three nested components → `<button>`                                                           | `usePrimitiveElement.test.ts`                                                                | `reactiveElement.value` is the `<button>` (AC-113-4)                                                                                                                             |
| 9   | Multi-root component (text, `<div>`, `<span>`)                                                 | `usePrimitiveElement.test.ts`                                                                | Resolves to the `<div>` (AC-113-4)                                                                                                                                               |
| 10  | Over 50 nested components / over 1,000 fragment text siblings                                  | `usePrimitiveElement.test.ts`                                                                | Returns `undefined` and finishes without hanging (D-113-2)                                                                                                                       |
| 11  | A Primitive file imports `@atlas-vue/composables`, `@atlas-vue/types`, `clsx` or a `.css` file | `eslint-rules/domain-imports.test.js`                                                        | Lint error. Imports of `vue`, `ts-pattern`, `@atlas-vue/utils` and `./` pass (AC-113-5).                                                                                         |
| 12  | Bundle-size caps                                                                               | the existing `src/tests/builder/bundleSize.test.ts` and `src/tests/flags/bundleSize.test.ts` | Within the caps. If a cap is exceeded, report the bytes to the owner and never raise the cap.                                                                                    |

## Done when

- Every row above is green in one hosted run on the PR head.
- The PR body records the run URL and the head SHA.
- `docs/components/Primitive.md` is updated in the same PR.
