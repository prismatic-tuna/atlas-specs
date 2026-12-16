# Implementation Plan: atlas-vue file upload

**Branch**: `145-atlas-vue-file-upload` | **Date**: 2026-12-11 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/145-atlas-vue-file-upload/spec.md` (symlink to `specs/145-atlas-vue-file-upload.md`, approved; not edited by this plan)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Deliver the `FileUpload` family in `packages/libs/atlas-vue/src/components/FileUpload/`: Root, Trigger, Dropzone, List and Item. These parts pick files by button, by keyboard on the drop zone, or by drop. They check files against `accept`, `maxSize` and `maxFiles`, emit one `reject` per selection, and keep a hidden native `input type="file"` in sync with a `File[]` `v-model`.

**This is a gap-closing change, not a new build.** The family already exists in the repo and meets most of R-145-1 to R-145-6 and R-145-8. Research ([research.md](research.md)) found these gaps:

1. **R-145-7 is not met.** The context's `disabled` reflects only the hard disabled state. A busy scope does not block dropping or removing, and nothing blocks `remove`.
2. **Locale is not used.** The Item's default size text is hard-coded English and does not go through `useLocale().t`.
3. **Styles are not in the family folder.** They live in `src/styles/atlas-vue.css`, not in the family's `file-upload.css`.
4. **The family `index.ts` exports no props types.**
5. **AC-145-1 to AC-145-5 have almost no coverage.** Only the labelling SSR tests exist.

The technical approach follows the spec's Stack field and Design section. Where the Design or the "Assumes" field differs from the code as it stands, the research records the decision taken.

## Technical Context

**Language/Version**: TypeScript 7 (`typescript` 7.0.2 in the lockfile), Vue 3.5 SFCs with `<script setup lang="ts">`

**Primary Dependencies**:

- Runtime: Vue 3.5, class-variance-authority 0.7 (not needed by this family; see research R-6), `AtlasPrimitive` / `resolveElement` from `@atlas-vue/primitive`, and `useFieldControl`, `useDisabledControl`, `injectBusyScopeOptional` and `createContext` from `@atlas-vue/composables`.
- Build: Vite 8 (8.3.8) and Tailwind CSS 4.
- No new runtime dependencies.

**Storage**: N/A. Files are held in memory as `File[]`. Nothing is sent.

**Testing**:

- Vitest 5 (`src/tests/**/*.test.ts`), using jsdom 27 per test file (`// @vitest-environment jsdom`) and `axe-core` for accessibility checks.
- The existing headless-Chromium Storybook run (`apps/storybook-vue`) checks the real native-input sync (research R-3).

**Target Platform**: Evergreen browsers that have the `DataTransfer` constructor, plus Vue SSR (`renderToString`) for markup.

**Project Type**: Library (one component family in the `atlas-vue` package of the npm-workspaces monorepo).

**Performance Goals**: No new runtime dependency. No change to `useDisabledControl` or other shared composables, so the builder and flags bundle-size caps (D59) are not affected (research R-2).

**Constraints**:

- Imports use `@atlas-vue/...` aliases only (`domain-imports` lint).
- Every public export has JSDoc.
- No `any`.
- Tests go in `src/tests`.
- Docs are updated in the same PR (`docs/components/FileUpload.md`).
- All builds, tests and checks run on GitHub-hosted Actions only (G-1).

**Scale/Scope**:

- Changes in the family: 5 SFCs, `context.ts`, `index.ts`, plus a new `file-upload.css`.
- Changes elsewhere: 1 types file, the locale key list, the stylesheet entry, about 5 test files, 1 docs page and 1 story file.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                           | Status                | Evidence                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ------------------------------ | --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only             | PASS (conflict noted) | All checks run in `.github/workflows/ci.yml` on `ubuntu-latest`. That workflow already runs `npm test` and `lint:package -w atlas-vue`. `packages/libs/atlas-vue/AGENTS.md` says "CI is currently disabled; these local checks are the gate". The constitution and root `AGENTS.md` override that: no checks run on agent compute, Capy compute, the retired `atlas-sandbox` VM or the GKE cluster. If hosted Actions is unavailable, queue or escalate. No checks were run while writing this plan. |
| G-2 No secrets in Git          | PASS                  | No credentials or env files are involved.                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| G-3 Fail closed                | PASS                  | Disabled or busy state blocks picking, dropping and removing; if in doubt, the action is refused. Client limits are a convenience only, and the server must re-check (D-145-1, D-145-2). Parts used outside a Root get no context and fail; they do not act on a default.                                                                                                                                                                                                                            |
| G-4 Additive cloud IAM         | N/A                   | No GCP change, so `infra/atlas-terraform/AGENTS.md` is not triggered.                                                                                                                                                                                                                                                                                                                                                                                                                                |
| G-5 Approval gates             | PASS                  | Library code only; no deploy. The merge needs explicit owner authorisation and the review gates, including the CodeRabbit review of the head.                                                                                                                                                                                                                                                                                                                                                        |
| G-6 One owner per contract     | PASS                  | `atlas-vue` owns the FileUpload API and its types (`src/types/file-upload.ts`). Consumers use the published entry.                                                                                                                                                                                                                                                                                                                                                                                   |
| G-7 Reproducible builds        | PASS (action)         | The new devDependencies `jsdom` and `axe-core` are pinned to the exact versions already in `package-lock.json` (27.4.0 and 4.14.1). The updated lockfile is committed.                                                                                                                                                                                                                                                                                                                               |
| G-8 One spec, one concern      | PASS                  | The plan names concrete artifacts only. It references no other spec.                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Execution & merge requirements | PASS                  | No merge authority is assumed. Workers follow root `AGENTS.md` (pinned SHA and `agents/worker.md`).                                                                                                                                                                                                                                                                                                                                                                                                  |

**Gate result (pre-research):** PASS, with no unjustified violations.

**Re-check after Phase 1 design:** PASS. The design adds no runtime dependency and no shared-composable change. It does not touch infrastructure, and all validation is on hosted Actions ([quickstart.md](quickstart.md)). The deviations from the spec text are listed under Complexity Tracking for owner sign-off. None of them breaks a constitution rule.

## Project Structure

### Documentation (this feature)

```text
.specify/features/145-atlas-vue-file-upload/
├── spec.md              # symlink → specs/145-atlas-vue-file-upload.md (approved, read-only)
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   └── file-upload.md   # Phase 1: public component, event, slot, locale and CSS contract
└── tasks.md             # Phase 2 (/speckit-tasks; not created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
├── package.json                          # + devDependencies jsdom 27.4.0, axe-core 4.14.1 (exact)
├── src/
│   ├── components/FileUpload/
│   │   ├── index.ts                      # parts + type re-exports (FileUploadRootProps, FileUploadItemProps, FileRejection)
│   │   ├── context.ts                    # unchanged API; context type gains `blocked`
│   │   ├── FileUploadRoot.vue            # blocked = disabled || busy; guard open/addFiles/remove
│   │   ├── FileUploadTrigger.vue         # (behaviour unchanged; verify against contract)
│   │   ├── FileUploadDropzone.vue        # no data-dragging/open while blocked
│   │   ├── FileUploadList.vue            # (unchanged)
│   │   ├── FileUploadItem.vue            # size text via useLocale().t
│   │   └── file-upload.css               # NEW: @layer components { .atlas-file-upload … } moved from styles/atlas-vue.css
│   ├── types/file-upload.ts              # FileUploadRootContext + `blocked`
│   ├── locale/types.ts                   # + fileUpload.* keys in atlasMessageKeys
│   ├── styles/atlas-vue.css              # FileUpload block removed; @import of family stylesheet
│   └── tests/
│       ├── components/FileUpload/
│       │   ├── FileUploadRoot.test.ts    # existing labelling tests (kept)
│       │   ├── accept.test.ts            # R-145-2
│       │   ├── limits.test.ts            # AC-145-1, AC-145-2 (model side)
│       │   ├── dropzone.test.ts          # AC-145-3
│       │   ├── blocking.test.ts          # AC-145-4
│       │   └── a11y.test.ts              # AC-145-5
│       └── locale/useLocale.keys.test.ts # + folderOf.fileUpload
apps/storybook-vue/src/stories/FileUpload.stories.ts  # play fn asserts input.files ≡ model (AC-145-2, real Chromium)
docs/components/FileUpload.md                          # API, locale keys, CSS source path, busy behaviour, sibling-not-nested guidance
```

**Structure Decision**:

- Use the single-library layout above in `packages/libs/atlas-vue`.
- Tests go in `src/tests/components/FileUpload/`, not in the `src/components/FileUpload/tests/` folder shown in the spec Design. Vitest only collects `src/tests/**/*.test.ts`, and the package rules require tests in `src/tests` (research R-7).
- Every other file follows the spec Design.

## Complexity Tracking

These are deviations from the approved spec's text, not constitution violations. They need owner sign-off when the PR is reviewed.

| Deviation                                                                                                                   | Why Needed                                                                                                              | Simpler Alternative Rejected Because                                                                 |
| --------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Tests go in `src/tests/components/FileUpload/`, not `src/components/FileUpload/tests/`                                      | The Vitest `include` covers only `src/tests/**`. The package `AGENTS.md` and the lint rules require tests there.        | Widening `include` and the lint scope for one family would break the package convention.             |
| `useFieldControl` and `useDisabledControl` are imported from `@atlas-vue/composables`, not from the Field and Busy families | The code exports them from there, and every family uses them that way. The spec's "Assumes" field is out of date.       | Re-exporting them from the families would add cross-family coupling that the lint boundaries forbid. |
| Message keys go in `atlasMessageKeys` (`src/locale/types.ts`), not on an `AtlasMessages` interface                          | No `AtlasMessages` type exists. The key list is the declared registry, and `useLocale.keys.test.ts` enforces it.        | Adding a parallel interface would split the registry.                                                |
| No `variants.ts` or `messages.ts`                                                                                           | The family has no CVA variants. Messages belong in the shared key list. The spec says to add these files "when needed". | —                                                                                                    |
