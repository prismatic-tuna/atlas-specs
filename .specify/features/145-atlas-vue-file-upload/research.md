# Research: atlas-vue file upload

The technical context is the spec's Stack field and Design section. This research was done by reading the repository only. No git, build, test or network commands were run.

## Starting point: what already exists

`packages/libs/atlas-vue/src/components/FileUpload/` already holds all five parts. It also has `context.ts` and an `index.ts` that exports the parts plus `injectFileUploadRootContext`. Types are in `src/types/file-upload.ts` and styles in `src/styles/atlas-vue.css`. The docs page `docs/components/FileUpload.md` and the stories in `apps/storybook-vue/src/stories/FileUpload.stories.ts` also exist. The only tests are SSR labelling tests in `src/tests/components/FileUpload/FileUploadRoot.test.ts`.

How the existing code meets each requirement:

| Req     | Status in code                                                                                                        | Gap                                                                                |
| ------- | --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| R-145-1 | Met. Root has the props, `defineModel<File[]>`, a hidden input, and `sync()` using `DataTransfer`.                    | None.                                                                              |
| R-145-2 | Met. `matchesRule` handles `.ext`, `type/sub` and `type/*`, all lowercased.                                           | Not tested.                                                                        |
| R-145-3 | Met. Rules are checked in the order type → size → count, with one `emit("reject", …)` per selection.                  | Not tested.                                                                        |
| R-145-4 | Met. Single mode uses `current = []` and `limit = 1`. Multiple mode appends up to `maxFiles`.                         | Not tested.                                                                        |
| R-145-5 | Met. The Trigger opens on click. The Dropzone opens on click, Enter or Space, sets `data-dragging` and accepts drops. | `data-dragging` still turns on during a busy scope. Not tested.                    |
| R-145-6 | Met, except for locale.                                                                                               | The default size text is hard-coded `"B"`, `"KB"` and `"MB"`, not `useLocale().t`. |
| R-145-7 | **Not met.**                                                                                                          | See R-1.                                                                           |
| R-145-8 | Met. `FileUploadRootProps` omits `asChild`.                                                                           | None.                                                                              |

## R-1: Blocking on disabled _and_ busy

- **Decision**: Root computes `blocked = disabled || busyScope?.blocked`, using `injectBusyScopeOptional()` from `@atlas-vue/composables`. It puts `blocked` on the context. `open`, `addFiles` and `remove` return early when `blocked` is true. The Dropzone does not set `data-dragging` while blocked. `disabled` stays on the context and still drives `data-disabled`.
- **Rationale**: `useDisabledControl` returns only the hard `disabled` state. Busy ("soft") state is applied only through capture handlers on the element that holds `controlAttrs`. So a drop on the Dropzone, or a `remove()` call from an Item slot, ignores a busy `AtlasBusyScope` or `AtlasForm`. Calling `remove` while hard-disabled also succeeds today. One guard in the Root covers every path into the model, which keeps the "fail closed" rule (G-3).
- **Alternatives considered**:
  - Add a `blocked` return value to `useDisabledControl`. Rejected: the shared composable is part of the builder bundle, which has fixed size caps (D59, owner-only), and the change would affect every family.
  - Guard each part separately. Rejected: it duplicates the logic and misses programmatic calls to `addFiles` or `remove` through the context.

## R-2: Bundle-size impact

- **Decision**: Do not change any shared composable or the locale runtime. The extra cost stays inside the FileUpload SFCs: one computed and two `t()` keys.
- **Rationale**: The builder and flags size tests (`src/tests/builder/bundleSize.test.ts` and `src/tests/flags/bundleSize.test.ts`) have fixed caps. A consumer that does not import FileUpload pays nothing. Both size tests still run on hosted CI as the package rules require.
- **Alternatives considered**: None that avoids touching shared code more cleanly.

## R-3: Test environment (jsdom 27) and native-input sync

- **Decision**:
  - Component tests use `// @vitest-environment jsdom` per file. The package default stays `environment: "node"`, which the existing SSR tests rely on.
  - `jsdom` 27.4.0 becomes an exact devDependency of `atlas-vue`. It is already in the lockfile through `apps/docs-portal`.
  - jsdom does not provide a usable `DataTransfer` constructor or a settable `FileList`. So the jsdom tests install a minimal `DataTransfer` stub in the test file. That covers the model, `reject` and event logic (AC-145-1, AC-145-3, AC-145-4 and the model side of AC-145-2).
  - The check that `input.files` matches the model (AC-145-2) runs in the existing headless-Chromium Storybook run (`npm test -w @atlas/storybook-vue`), as a play-function assertion in `FileUpload.stories.ts`.
- **Rationale**: The Stack field names jsdom 27. Only a real browser can prove that the native input matches the model. The Storybook run is already a required package check and runs on hosted Actions.
- **Alternatives considered**:
  - Switch the whole package to jsdom. Rejected: it changes the environment for the existing SSR and bundle tests.
  - Add a browser runner to Vitest. Rejected: it duplicates the Storybook Chromium run.
- **To confirm on the first hosted run**: whether the jsdom 27 `HTMLInputElement.files` setter accepts the stub. If it does not, the jsdom tests check the model only, and Chromium covers the input.

## R-4: Accessibility checks (AC-145-5)

- **Decision**: Run `axe-core` 4.14.1 (exact devDependency; already in the lockfile through `@storybook/addon-a11y`) in jsdom over mounted fixtures in four states: empty, with files, invalid and disabled. Use the default rule set. It includes `nested-interactive`, which enforces the spec's Risks row: a Trigger nested inside the Dropzone must fail.
- **Rationale**: This is the smallest addition that gives a deterministic, CI-friendly check, and the dependency is already resolved in the lockfile (G-7).
- **Alternatives considered**: `vitest-axe` or `jest-axe` wrappers, which are not in the lockfile and add a dependency for matchers only. Relying only on Storybook's a11y addon, which does not gate `npm test -w atlas-vue`.
- **Expected markup**:
  - The hidden input has `tabindex="-1"` and `aria-hidden="true"`, so axe's `aria-hidden-focus` rule passes.
  - The Dropzone has `role="button"` and is named by its content.
  - The Root has `role="group"` and `aria-labelledby` when it sits inside a labelled `AtlasFieldRoot`.

## R-5: Locale for the default Item text

- **Decision**:
  - Add three keys to `atlasMessageKeys` (`src/locale/types.ts`): `fileUpload.sizeBytes` = `"{size} B"`, `fileUpload.sizeKilobytes` = `"{size} KB"` and `fileUpload.sizeMegabytes` = `"{size} MB"`.
  - The Item calls `t(key, default, { size, bytes })`. `size` is the rounded number (`toFixed(1)` for KB and MB) and `bytes` is the raw byte count, so an i18n engine can do its own number formatting.
  - Add `fileUpload: "components/FileUpload/"` to `folderOf` in `src/tests/locale/useLocale.keys.test.ts`.
  - The file name is data, not translated.
- **Rationale**: The spec requires all text to go through `useLocale().t`. The keys test requires literal `t("key", "default")` calls, one default per key, and calls only from the owning family.
- **Alternatives considered**:
  - `Intl.NumberFormat` with the runtime locale. Rejected: the server and client can disagree on locale and cause an SSR hydration mismatch. The library also has no locale tag of its own.
  - One key with a `{unit}` parameter. Rejected: unit words then cannot be translated.

## R-6: Family file conventions vs the repository

The spec's "Assumes" field differs from the code:

| Assumption in spec                                          | Repository reality                                                          | Decision                                                             |
| ----------------------------------------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `useFieldControl` exported by the Field family              | Exported by `@atlas-vue/composables` (`composables/useField.ts`)            | Import from `@atlas-vue/composables`, as the existing Root does.     |
| `useDisabledControl` exported by the Busy family            | Exported by `@atlas-vue/composables`                                        | Same.                                                                |
| Keys declared on `AtlasMessages`                            | No such type; keys are in the `atlasMessageKeys` array                      | Add keys to the array (R-5).                                         |
| `<family>.css` in `@layer components` in each family folder | No family has a local CSS file; everything is in `src/styles/atlas-vue.css` | Follow the Design: create `file-upload.css` (R-8).                   |
| `variants.ts` and `messages.ts` "when needed"               | No family has them                                                          | Not needed: no CVA variants, and messages go in the shared key list. |

These assumptions are recorded under Complexity Tracking in `plan.md`. The owner should correct the spec's "Assumes" field; this plan does not edit the spec.

## R-7: Test location

- **Decision**: Put the tests in `src/tests/components/FileUpload/`.
- **Rationale**:
  - `vitest.config.ts` includes only `src/tests/**/*.test.ts`.
  - The package repository policy says to put tests in `src/tests`.
  - The existing FileUpload test is already there.
  - A `src/components/FileUpload/tests/` folder, as in the Design, would never run.
- **Alternatives considered**: Widening the Vitest `include` and lint globs for one family. Rejected as a convention break.

## R-8: Family stylesheet

- **Decision**:
  - Move the `.atlas-file-upload*` rules (about lines 1458 to 1566 today) from `src/styles/atlas-vue.css` into `src/components/FileUpload/file-upload.css`, wrapped in `@layer components { … }`.
  - Pull it into the shipped stylesheet with an `@import` from `src/styles/atlas-vue.css`, so `atlas-vue/style.css` and `tailwind.css` users get it with no JS side-effect import.
  - Extend the style tests (`themeOrder`, `logicalProperties` and `branding` under `src/tests/styles/`) to scan the family file, if they only read `atlas-vue.css` today.
  - Update the "Sources" line in `docs/components/FileUpload.md`.
- **Rationale**: This follows the spec Design while keeping a single stylesheet entry point. The package's `sideEffects` setting already allows `**/*.css`.
- **Alternatives considered**: Importing the CSS from `index.ts`. Rejected: consumers who only use the CSS entry would lose the styles, and the JS bundle would gain a side effect.
- **Risk**: The existing rules use physical properties (`width`, `height`, `text-align: center`). If `logicalProperties.test.ts` applies to the moved file, convert `width` and `height` to `inline-size` and `block-size`; `text-align: center` needs no change. Confirm on hosted CI.

## R-9: Type exports from the family index

- **Decision**: In `src/components/FileUpload/index.ts`, add `export type { FileUploadRootProps, FileUploadItemProps, FileRejection } from "@atlas-vue/types";` with JSDoc.
- **Rationale**: The Design says `index.ts` exports props types. The root entry already re-exports `./types`. The same declarations re-exported through two `export *` paths do not conflict. `@arethetypeswrong/cli` and `publint` (`lint:package`) check the result.

## R-10: Validation location (G-1)

- **Decision**: Every command in `quickstart.md` runs on the hosted Actions workflow `.github/workflows/ci.yml` against the PR head. If that workflow does not yet cover a command (for example the size tests or `@atlas/storybook-vue`), add the step to the workflow in the same PR, with review. If hosted Actions is unavailable, queue or escalate. Do not run the commands on local compute.
- **Rationale**: The constitution (G-1 and the Atlas Execution requirements) and root repository policy override the package repository policy line that says CI is disabled and local checks are the gate.

No **NEEDS CLARIFICATION** items remain open. Two points are marked "confirm on the first hosted run": the jsdom `files` setter (R-3) and the logical-properties scope (R-8). Each has a fallback that keeps the design valid.
