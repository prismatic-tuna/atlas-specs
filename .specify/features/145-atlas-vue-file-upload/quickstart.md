# Quickstart: validating atlas-vue file upload

**Where this runs**: only on GitHub-hosted Actions (`.github/workflows/ci.yml`, `ubuntu-latest`), against the PR head (G-1).

- Do not run these commands on agent compute, Capy compute, the retired `atlas-sandbox` VM or the shared GKE cluster.
- If hosted Actions is unavailable, queue the run or escalate it.
- If the workflow lacks a step below, add the step to `ci.yml` in the same PR. It goes through review like any other change.
- Record each result and the head SHA in the PR body.

## Prerequisites

- The PR head contains the changes listed in [plan.md](plan.md) → Project Structure.
- `package-lock.json` is committed and lists `jsdom` 27.4.0 and `axe-core` 4.14.1 as exact devDependencies of `atlas-vue` (G-7).
- The Storybook job has Playwright's Chromium and its system libraries installed.

## Check sequence

These are the package gate commands from `packages/libs/atlas-vue/AGENTS.md`, run as CI steps from the repository root:

```sh
npm ci
npm run lint                     # includes domain-imports and exported-jsdoc rules
npm run format:check
npm run test:lint-rules
npm run typecheck -w atlas-vue
npm run build -w atlas-vue
npm test -w atlas-vue
npm test -w atlas-vue -- src/tests/builder/bundleSize.test.ts src/tests/flags/bundleSize.test.ts
npm run lint:package -w atlas-vue
npm test -w @atlas/storybook-vue
```

**Expected**: every step exits 0.

- The bundle-size tests stay under their caps with no cap edits. If a cap is exceeded, report the exact bytes to the owner and do not raise the cap.
- After CI passes, the CodeRabbit automatic review of the head must finish, and every finding must be fixed or answered.

## Validation scenarios

The scenarios follow the acceptance criteria. Behaviour details are in [contracts/file-upload.md](contracts/file-upload.md) and [data-model.md](data-model.md).

| #   | AC                | Scenario                                                                                                                                                                                         | Expected outcome                                                                                                                                                        | Where                                                     |
| --- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| 1   | AC-145-1          | Root with `accept="image/*,.pdf"`, `maxSize=1000`, `multiple` and `maxFiles=2`. Select `a.PNG` (`image/png`, 10 B), `b.txt` (`text/plain`), `c.pdf` (5000 B), `d.pdf` (10 B) and `e.pdf` (10 B). | The model is `[a.PNG, d.pdf]`. `reject` fires **once** with `[{b.txt,"type"},{c.pdf,"size"},{e.pdf,"count"}]`.                                                          | `src/tests/components/FileUpload/limits.test.ts` (jsdom)  |
| 2   | R-145-2           | `accept` values `.PDF`, `IMAGE/PNG` and `image/*` against mixed-case names and types.                                                                                                            | Matching ignores case for extensions, exact MIME types and wildcards. An empty `accept` admits every file.                                                              | `accept.test.ts` (jsdom)                                  |
| 3   | AC-145-2          | Single mode: select `x`, then `y`. Multiple mode: select `x`, then `y`.                                                                                                                          | Single mode gives `[y]`; multiple mode gives `[x, y]`.                                                                                                                  | `limits.test.ts` (jsdom, model)                           |
| 4   | AC-145-2          | Storybook Basic story: select two files, then remove one.                                                                                                                                        | The play function asserts that the native `input.files` names equal the model after each step.                                                                          | `apps/storybook-vue/.../FileUpload.stories.ts` (Chromium) |
| 5   | AC-145-3          | Focus the Dropzone and press Enter, then Space. Then dispatch `dragenter` → `drop` with files.                                                                                                   | The picker opens once per key, which shows as a `click` on the hidden input. `data-dragging` is set during the drag and cleared on drop. Dropped files enter the model. | `dropzone.test.ts` (jsdom)                                |
| 6   | AC-145-4          | Call `remove(file)` from an Item slot.                                                                                                                                                           | The model no longer holds that file.                                                                                                                                    | `blocking.test.ts` (jsdom)                                |
| 7   | AC-145-4, R-145-7 | Repeat picking, dropping and removing with `disabled`, then inside a busy `AtlasBusyScope`.                                                                                                      | None of them changes the model or emits `reject`. No `data-dragging` is set and no picker click reaches the input.                                                      | `blocking.test.ts` (jsdom)                                |
| 8   | AC-145-5          | Run axe over four states: empty, with files, invalid and disabled (Field-labelled Root, Dropzone, Trigger as a sibling, List).                                                                   | 0 violations in every state.                                                                                                                                            | `a11y.test.ts` (jsdom + axe-core)                         |
| 9   | Risk              | The same fixture with the Trigger **nested** inside the Dropzone.                                                                                                                                | axe reports `nested-interactive`, and the test asserts that violation.                                                                                                  | `a11y.test.ts`                                            |
| 10  | R-145-6, R-5      | An Item for a 2048-byte file, with and without `provideAtlasLocale({ messages: { "fileUpload.sizeKilobytes": "{size} Ko" } })`.                                                                  | Shows `2.0 KB` without the override and `2.0 Ko` with it. `useLocale.keys.test.ts` passes.                                                                              | `limits.test.ts` or an item test; `src/tests/locale/`     |
| 11  | Labelling         | The existing SSR tests.                                                                                                                                                                          | They still pass unchanged.                                                                                                                                              | `FileUploadRoot.test.ts`                                  |

## Manual smoke check (optional, after CI)

Open the hosted Storybook build's `components-fileupload--basic` story. It is served by CI, not by a local dev server. Check:

- Drag files over the drop zone: the dashed border changes colour.
- Tab to the drop zone and press Space: the file dialog opens.
- In `components-fileupload--disabled`, none of these work.
