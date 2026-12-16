---
description: "Task list for 114-atlas-vue-locale"
---

# Tasks: atlas-vue locale

**Input**: Design documents from `.specify/features/114-atlas-vue-locale/`

**Prerequisites**: plan.md, spec.md (read-only symlink), research.md, data-model.md, contracts/locale-api.md, contracts/message-keys.md, quickstart.md

**Tests**: Requested. The spec's acceptance criteria are tests: AC-114-1 and AC-114-2 are unit tests, AC-114-3 is a type test, and AC-114-4 is a key coverage test. Test tasks come before the implementation tasks they cover.

**Organization**: The spec has no prioritized user stories. It has requirements R-114-1 to R-114-7 and acceptance criteria AC-114-1 to AC-114-4. The stories below are taken from the spec's Goals. They are ranked by how much work is still missing (research R1):

- **US1 (P1)**: Component families own their keys, and `t` rejects undeclared keys. Covers R-114-6, R-114-7, AC-114-3, AC-114-4 and D-114-1. This is the only spec requirement that is not met today.
- **US2 (P2)**: Apps can replace every built-in string, for the whole app or one subtree. Covers R-114-1 to R-114-5, AC-114-1 and AC-114-2. This works today; the tasks lock it in with tests after the file split.
- **US3 (P3)**: The published package keeps each family's keys visible to apps. Covers quickstart V5 and the research R3 risk.

**Execution rule (all phases)**: Builds, tests, type checks and `lint:package` run **only** in `.github/workflows/ci.yml` on GitHub-hosted Actions runners (constitution G-1, repository repository policy). Do not run them on local compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue the run or escalate. A "verify" step in a task means "confirm in the hosted CI run".

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: Which user story this task belongs to (US1, US2, US3)
- Paths are relative to the repository root. `atlas-vue/` below means `packages/libs/atlas-vue/`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: The approval gate and the test-location config the new `src/locale/tests/` folder needs (research R5, R7).

- [ ] T001 Get the owner's sign-off on the breaking change in research R7 before starting T022–T024. The change removes `atlasMessageKeys` from the public `atlas-vue/testing` entry (`packages/libs/atlas-vue/src/testing.ts`) and from `@atlas-vue/locale`, and needs a version bump. Record the decision and the agreed version in the PR description. `src/testing.ts` documents the entry as unstable, so the owner may rule that a non-major bump is enough. Do not choose for them. If sign-off is refused, stop: R-114-6 cannot be met while a central list is exported.
- [ ] T002 [P] In `packages/libs/atlas-vue/vitest.config.ts`, set `test.include` to `["src/**/tests/**/*.test.ts"]`. This covers both the existing `src/tests/**` and the new `src/locale/tests/` (research R5).
- [ ] T003 [P] In `packages/libs/atlas-vue/tsconfig.json`, change the `exclude` entry `"src/tests"` to `"src/**/tests"` (research R5).
- [ ] T004 [P] In `packages/libs/atlas-vue/tsconfig.build.json`, change the `exclude` entry `"src/tests"` to `"src/**/tests"`, so test files stay out of `dist` (research R5). Leave `tsconfig.test.json` unchanged; it already includes all of `src`.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Match the spec's Design file layout with no change in behaviour or types (research R4, R5). After this phase the package compiles exactly as before, and `atlasMessageKeys` still exists.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T005 Create `packages/libs/atlas-vue/src/locale/install.ts`. Move `installLocale` and `provideAtlasLocale` into it **unchanged** from `src/locale/useLocale.ts`, keeping the doc comment on `provideAtlasLocale` and the `installLocale(app, options = {})` default. It imports `ATLAS_LOCALE_KEY`, the frozen empty options and `translate` from `./useLocale`, and `App`, `inject` and `provide` from `vue`. Implements the app and subtree scopes in `data-model.md` "Locale scope (provide/inject node)" (`ATLAS_LOCALE_KEY`, app scope, subtree scope).
- [ ] T006 Edit `packages/libs/atlas-vue/src/locale/useLocale.ts` (depends on T005). Remove the two moved functions and the imports they alone used. Keep `ATLAS_LOCALE_KEY`, `interpolate` and `useLocale` as they are. Export the frozen empty options (for example as `none`) and `translate` for use **inside the module only**. `install.ts` may import them; `index.ts` must not re-export them. `useLocale.ts` must not import `install.ts`, so there is no import cycle (research R4).
- [ ] T007 Edit `packages/libs/atlas-vue/src/locale/index.ts` (depends on T005, T006). Re-export `installLocale` and `provideAtlasLocale` from `./install`, and `ATLAS_LOCALE_KEY` and `useLocale` from `./useLocale`. Keep the `atlasMessageKeys` and type re-exports for now; US1 changes them.
- [ ] T008 Move `packages/libs/atlas-vue/src/tests/locale/useLocale.test.ts` to `packages/libs/atlas-vue/src/locale/tests/useLocale.test.ts`. Change no test content. Fix only relative import paths, if there are any; imports through `@atlas-vue/locale` stay as they are.
- [ ] T009 [P] Move `packages/libs/atlas-vue/src/tests/locale/useLocale.types.test.ts` to `packages/libs/atlas-vue/src/locale/tests/useLocale.types.test.ts`. Change no content.
- [ ] T010 [P] Move `packages/libs/atlas-vue/src/tests/locale/useLocale.keys.test.ts` to `packages/libs/atlas-vue/src/locale/tests/keys.test.ts`. `srcRoot = join(import.meta.dirname, "../..")` still resolves to `src/`; confirm this and keep the content otherwise unchanged. Then delete the now-empty `packages/libs/atlas-vue/src/tests/locale/` folder.

**Checkpoint**: The layout matches the spec's Design. A hosted CI run (`typecheck`, `test`, `build`) is green with no behaviour change. User stories can now begin.

---

## Phase 3: User Story 1 - Component families own their keys (Priority: P1) 🎯 MVP

**Goal**: Replace the central `atlasMessageKeys` list with an empty, augmentable `AtlasMessages` interface. Each of the 7 families declares its own keys in its own `messages.ts`, so `t` accepts only declared keys (R-114-6, R-114-7, D-114-1).

**Independent Test**: In hosted CI, `npm run typecheck -w atlas-vue` passes, and its `@ts-expect-error` on `t("unknown.key", "x")` is used (quickstart V3). `npm test -w atlas-vue` passes `src/locale/tests/keys.test.ts` for all 7 families (V4). The existing component tests pass unchanged (V6). The storybook-vue job passes (V7). Each negative check in quickstart.md fails as described there.

**Note**: The package does not compile between T013 and T021. Changing `types.ts` empties `AtlasMessageKey` until every family declares its keys. Land T013–T023 together in one change.

### Tests for User Story 1 ⚠️

> Write these first. Before T013 they must fail: T011 because no `declare module` blocks exist yet, and T012's positive `test.sample` case because `AtlasMessages` does not exist yet.

- [ ] T011 [P] [US1] Rewrite `packages/libs/atlas-vue/src/locale/tests/keys.test.ts` to check rules 1–7 of `contracts/message-keys.md`, as research R5 describes. Remove the `atlasMessageKeys` import. Keep the `files()` scan, the `t(`/`i18nError(` call-site regex and `folderOf`, with these changes:
  - change busy's `folderOf` entry to the prefix `composables/useBusy`;
  - make `files()` skip any `tests/` folder (as well as `*.test.ts`);
  - collect **declared** keys per family folder by parsing the quoted member names inside `declare module "@atlas-vue/locale" { interface AtlasMessages { … } }` blocks;
  - group **used** keys by family folder.

  Assert, per family:
  - declared equals used, in both directions (rules 3 and 4);
  - every key has the family prefix (rule 2);
  - every key matches the name regex in `data-model.md` `AtlasMessages` (Rules), as R-114-7 requires (rule 1);
  - each key has one default text (rule 6, kept);
  - no key is declared by two families (rule 5).

  Also assert that no file under `src/locale/` outside `tests/` declares an `AtlasMessages` member (rule 7). Every assertion must name the family and key that failed, so a CI failure is easy to act on.

- [ ] T012 [P] [US1] Extend `packages/libs/atlas-vue/src/locale/tests/useLocale.types.test.ts` with the AC-114-3 cases from research R6. Keep the existing cases (they cover the open `data-model.md` `LocaleOptions.messages` and `LocaleOptions.resolveMessage` types). Add:
  - an in-file `declare module "@atlas-vue/locale" { interface AtlasMessages { "test.sample": never } }`;
  - `// @ts-expect-error` on `t("unknown.key", "x")`;
  - `// @ts-expect-error` on `t("toast.closeLabel")` (no default);
  - positive checks that `t("test.sample", "x")` and `t("toast.closeLabel", "Close")` return `string`.

  Use the `expectTypeOf` style already in the file.

### Implementation for User Story 1

- [ ] T013 [US1] Rewrite the key typing in `packages/libs/atlas-vue/src/locale/types.ts` (research R2):
  - delete `atlasMessageKeys`;
  - add the empty, exported `AtlasMessages` interface with the `eslint-disable-next-line @typescript-eslint/no-empty-interface -- augmented per family` comment, per `data-model.md` `AtlasMessages` (Owner of the interface, Rules: no members here);
  - redefine `AtlasMessageKey` per `data-model.md` `AtlasMessageKey`;
  - leave `MessageParams`, `LocaleOptions.messages` and `LocaleOptions.resolveMessage` exactly as they are; they already match `data-model.md` `MessageParams`, `LocaleOptions.messages` and `LocaleOptions.resolveMessage`.

  Update the doc comment on `AtlasMessageKey` to say that the keys come from family augmentations. Before deleting the list, check that it matches the 34 keys listed in T015–T021.

- [ ] T014 [US1] Edit `packages/libs/atlas-vue/src/locale/index.ts`. Remove the `atlasMessageKeys` re-export and add `AtlasMessages` to the type re-exports, so the barrel matches `contracts/locale-api.md` "Exports of `@atlas-vue/locale`" (depends on T013).
- [ ] T015 [P] [US1] Create `packages/libs/atlas-vue/src/builder/messages.ts` using the template in `contracts/message-keys.md` "Declaration". Each member follows `data-model.md` `AtlasMessages` (Member shape). Declare these 21 keys: `builder.submit`, `builder.schemaLimit`, `builder.required`, `builder.minLength`, `builder.maxLength`, `builder.min`, `builder.max`, `builder.pattern`, `builder.add`, `builder.remove`, `builder.moveUp`, `builder.moveDown`, `builder.rowLabel`, `builder.rowAdded`, `builder.rowRemoved`, `builder.rowMoved`, `builder.minItems`, `builder.maxItems`, `builder.next`, `builder.back`, `builder.stepOf`. Add `import "./messages";` to `packages/libs/atlas-vue/src/builder/index.ts`. `src/builder/validate.ts` keeps using `AtlasMessageKey` unchanged.
- [ ] T016 [P] [US1] Create `packages/libs/atlas-vue/src/composables/useBusy.messages.ts` the same way, with `busy.loading` (per `data-model.md` `AtlasMessages`, Member shape). Add `import "./useBusy.messages";` to `packages/libs/atlas-vue/src/composables/useBusy.ts`.
- [ ] T017 [P] [US1] Create `packages/libs/atlas-vue/src/components/Checkbox/messages.ts` the same way, with `checkbox.requiredMessage` (per `data-model.md` `AtlasMessages`, Member shape). Add `import "./messages";` to `packages/libs/atlas-vue/src/components/Checkbox/index.ts`.
- [ ] T018 [P] [US1] Create `packages/libs/atlas-vue/src/components/Headers/messages.ts` the same way, with `header.navLabel`, `header.menuLabel`, `header.dialogLabel`, `header.closeLabel` and `header.mobileNavLabel` (per `data-model.md` `AtlasMessages`, Member shape). Add `import "./messages";` to `packages/libs/atlas-vue/src/components/Headers/index.ts`.
- [ ] T019 [P] [US1] Create `packages/libs/atlas-vue/src/components/Navbar/messages.ts` the same way, with `navbar.menuLabel` (per `data-model.md` `AtlasMessages`, Member shape). Add `import "./messages";` to `packages/libs/atlas-vue/src/components/Navbar/index.ts`.
- [ ] T020 [P] [US1] Create `packages/libs/atlas-vue/src/components/Sidebar/messages.ts` the same way, with `sidebar.label`, `sidebar.menuLabel` and `sidebar.closeLabel` (per `data-model.md` `AtlasMessages`, Member shape). Add `import "./messages";` to `packages/libs/atlas-vue/src/components/Sidebar/index.ts`.
- [ ] T021 [P] [US1] Create `packages/libs/atlas-vue/src/components/Toast/messages.ts` the same way, with `toast.label` and `toast.closeLabel` (per `data-model.md` `AtlasMessages`, Member shape). Add `import "./messages";` to `packages/libs/atlas-vue/src/components/Toast/index.ts`.
- [ ] T022 [US1] Remove the `atlasMessageKeys` re-export from `packages/libs/atlas-vue/src/testing.ts`, leaving the other helpers as they are (research R7; **gated on T001**).
- [ ] T023 [US1] In `apps/storybook-vue/src/stories/I18n.stories.ts`, remove `import { atlasMessageKeys } from "atlas-vue/testing"` (line 23). Replace it with a local, app-owned `const` that lists the same 34 keys as T015–T021, and use it in the `seen` assertion near line 595: `[...builtInKeys, "storybook.controls"]`. Do not import any key list from atlas-vue (research R7; **gated on T001**).
- [ ] T024 [US1] Bump `version` in `packages/libs/atlas-vue/package.json` (currently `1.0.0`) to the version the owner agreed in T001. Do not choose the version yourself.

**Checkpoint**: R-114-6 and R-114-7 are met, and AC-114-3 and AC-114-4 pass in hosted CI. No file under `src/locale/` names a key.

---

## Phase 4: User Story 2 - Apps replace built-in text per app or per subtree (Priority: P2)

**Goal**: Show that the runtime contract in `contracts/locale-api.md` (B1–B7) and the `data-model.md` resolution order still hold after the `install.ts` split, with a test for each guarantee (AC-114-1, AC-114-2, R-114-5).

**Independent Test**: In hosted CI, `npm test -w atlas-vue` passes `src/locale/tests/useLocale.test.ts`, and every guarantee B1–B7 has at least one passing case that you can name (quickstart V1, V2). This story depends only on Phase 2, not on US1.

### Tests for User Story 2 ⚠️

> The file already covers most of these (see its `it(…)` names). Add a case only where a guarantee or rule has no case yet. All tasks edit one file, so they run in order.

- [ ] T025 [US2] Audit `packages/libs/atlas-vue/src/locale/tests/useLocale.test.ts` against B1–B7 in `contracts/locale-api.md` and against "Resolution order (one scope)" in `data-model.md`. Add a comment block at the top of the `describe` that maps each guarantee to the `it(…)` that covers it. List the guarantees that have no case; T026–T029 fill them.
- [ ] T026 [US2] In `packages/libs/atlas-vue/src/locale/tests/useLocale.test.ts`, add placeholder cases (AC-114-2, `data-model.md` `MessageParams`), unless T025 found them already covered:
  - `{missing}` and an inherited name such as `{toString}` stay literal;
  - a number param becomes text through `String`;
  - with no params, the template is returned as written (B1, B3).
- [ ] T027 [US2] In the same file, add fall-through cases for `data-model.md` `LocaleOptions.messages` (an explicit `undefined` value falls through to the default) and `LocaleOptions.resolveMessage` (a resolver that returns `undefined` or `null` at runtime gives the interpolated fallback), unless already covered (B2, B4).
- [ ] T028 [US2] In the same file, add a scope-isolation case for `data-model.md` "Locale scope" subtree scope. A `provideAtlasLocale` in one child component must not change `t` in a sibling or in the parent. The child's unset keys must still fall through to the parent's `installLocale` options (B5, B7, R-114-4).
- [ ] T029 [US2] In the same file, add a case for `data-model.md` "Locale scope" app scope, unless already covered. `installLocale(app, options)` provides the same options object it was given (check identity through `inject(ATLAS_LOCALE_KEY)` in `app.runWithContext`). `installLocale(app)` with no options gives the English defaults (R-114-5).

### Implementation for User Story 2

- [ ] T030 [US2] If any case from T026–T029 fails in hosted CI, fix the cause in `packages/libs/atlas-vue/src/locale/useLocale.ts` or `packages/libs/atlas-vue/src/locale/install.ts`. Do not change the documented resolution order or the `translate` signature. If every case passes, make no source change and note that in the PR.
- [ ] T031 [US2] Check that `packages/libs/atlas-vue/src/index.ts` and `packages/libs/atlas-vue/src/plugin.ts` still compile against the barrel with no edit. The root entry list in `contracts/locale-api.md` stays unchanged: do **not** add `AtlasMessages` or `useLocale` to `src/index.ts`.

**Checkpoint**: AC-114-1 and AC-114-2 are covered by named cases. The runtime behaviour is unchanged from before the migration.

---

## Phase 5: User Story 3 - Published types keep family keys visible to apps (Priority: P3)

**Goal**: Show that the module augmentations still work in the built `dist` package. Apps type `messages` with `AtlasMessageKey` (see `docs/i18n.md`, the `satisfies Record<AtlasMessageKey, string>` example), so if `AtlasMessageKey` from `atlas-vue` became `never`, that pattern would break (research R3 risk, quickstart V5).

**Independent Test**: In hosted CI, after `npm run build` and `npm run lint:package -w atlas-vue`, the new dist type-check step passes. It proves that `AtlasMessageKey` from `atlas-vue` is not `never` and includes `"toast.closeLabel"`. This story depends on US1 (it checks US1's augmentations).

### Tests for User Story 3 ⚠️

- [ ] T032 [P] [US3] Create `packages/libs/atlas-vue/dist-check/locale.ts`. It imports `type AtlasMessageKey` from `"atlas-vue"` (the built package, not the alias) and asserts, at type level only, that:
  - `AtlasMessageKey` is not `never`;
  - `"toast.closeLabel"` and `"builder.stepOf"` are assignable to it;
  - `"unknown.key"` is not (`@ts-expect-error`).
- [ ] T033 [P] [US3] Create `packages/libs/atlas-vue/dist-check/tsconfig.json` that extends `@tsconfig/strictest`, with `noEmit`, `module`/`moduleResolution` `NodeNext`, `skipLibCheck: false` and `include: ["locale.ts"]`. `NodeNext` is the strictest resolution apps use, so it also catches an extensionless relative import in `dist/*.d.ts`. Leave the folder out of the package's `files` and of `tsconfig*.json`.
- [ ] T034 [US3] In `.github/workflows/ci.yml`, add a step right after `npm run lint:package -w atlas-vue` (line 92): `npx tsc -p packages/libs/atlas-vue/dist-check/tsconfig.json`. Give it a clear `name:` (for example "Check atlas-vue published locale keys") (depends on T032, T033).

### Implementation for User Story 3

- [ ] T035 [US3] Only if T034 fails in hosted CI: extend `packages/libs/atlas-vue/scripts/dts-extensions.mjs` with the research R3 fallback. Rewrite `declare module "@atlas-vue/locale"` in `dist/**/*.d.ts` to the relative `dist` path of the locale module's `index.js`. The source keeps the alias form. **Beyond the plan**: today the script rewrites only `from "…"` and `import("…")`, so the bare side-effect imports `import "./messages"` added in T015–T021 also stay without a `.js` extension. If the T034 failure points at them, extend the regex to cover `import "./…"` as well. Re-run hosted CI until T034 passes.

**Checkpoint**: Apps that install the built package see every family's keys in `AtlasMessageKey`.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Documentation and final validation.

- [ ] T036 [P] Update `docs/i18n.md`, which still describes the central list (found by searching the repo; the plan does not list this file):
  - §5 "What gets exported", the `AtlasMessageKey` row: keys come from family augmentations;
  - §6 "Keys and complete translations": check that the `satisfies Record<AtlasMessageKey, string>` advice still holds (it does if T034 passes);
  - §12, the PseudoLocaleCoverage note (around line 525): the story now owns its key list;
  - §13.1 "Where the code lives": add `install.ts` and `tests/`, and change the `types.ts` contents;
  - §13.2 "Adding a message": declare the key in the family's `messages.ts`, per `contracts/message-keys.md`;
  - §13.5 "Tests": the new `src/locale/tests/` paths, `keys.test.ts` rules and the AC-114-3 type-test cases;
  - §13.6 "Review checklist": replace "the key is in `atlasMessageKeys`" with "the key is declared in the family's `messages.ts`".
- [ ] T037 [P] Search `packages/libs/atlas-vue/` and `apps/storybook-vue/` for any remaining `atlasMessageKeys`, `src/tests/locale` or `useLocale.keys.test` references and remove them. The only hits left should be in `.specify/features/114-atlas-vue-locale/` design history.
- [ ] T038 Push the branch and confirm every scenario V1–V7 in `.specify/features/114-atlas-vue-locale/quickstart.md`, plus its negative checks, in the hosted `.github/workflows/ci.yml` run only. Record the run URL in the PR. If hosted Actions is unavailable, queue the run or escalate. Do not fall back to local, VM or cluster runs.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T002–T004 have no dependencies. T001 (owner sign-off) only blocks T022–T024, but get it first, because US1 cannot merge without it.
- **Foundational (Phase 2)**: Depends on T002–T004, because the moved tests must be found by Vitest and excluded from the builds. It blocks all user stories.
- **US1 (Phase 3)**: Depends on Phase 2 and T001.
- **US2 (Phase 4)**: Depends on Phase 2 only. It can run in parallel with US1, but its edits are all in `useLocale.test.ts`, which US1 does not touch.
- **US3 (Phase 5)**: Depends on US1, because it checks US1's augmentations in `dist`.
- **Polish (Phase 6)**: Depends on US1–US3.

### User Story Dependencies

```text
Phase 1 ──► Phase 2 ──┬──► US1 (P1) ──► US3 (P3) ──┐
   T001 ─────────────►│                            ├──► Phase 6
                      └──► US2 (P2) ───────────────┘
```

### Within Each User Story

- US1: T011, T012 (tests, fail first) → T013 → T014 → T015–T021 [P] → T022, T023 (gated on T001) → T024.
- US2: T025 → T026 → T027 → T028 → T029 (one file, in order) → T030 → T031.
- US3: T032, T033 [P] → T034 → T035 (only if T034 fails).

### Parallel Opportunities

- Setup: T002, T003, T004.
- Foundational: T009 and T010, after T008 (T005 → T006 → T007 stay in order).
- US1: T011 and T012; then all seven family files T015–T021 (each touches only its own folder).
- US1 and US2 as whole stories, once Phase 2 is done.
- US3: T032 and T033.
- Polish: T036 and T037.

---

## Parallel Example: User Story 1

```bash
# Tests first, together:
Task: "T011 Rewrite keys.test.ts in packages/libs/atlas-vue/src/locale/tests/keys.test.ts"
Task: "T012 Add AC-114-3 cases in packages/libs/atlas-vue/src/locale/tests/useLocale.types.test.ts"

# After T013 and T014, all seven family declarations together:
Task: "T015 builder   → packages/libs/atlas-vue/src/builder/messages.ts"
Task: "T016 busy      → packages/libs/atlas-vue/src/composables/useBusy.messages.ts"
Task: "T017 checkbox  → packages/libs/atlas-vue/src/components/Checkbox/messages.ts"
Task: "T018 header    → packages/libs/atlas-vue/src/components/Headers/messages.ts"
Task: "T019 navbar    → packages/libs/atlas-vue/src/components/Navbar/messages.ts"
Task: "T020 sidebar   → packages/libs/atlas-vue/src/components/Sidebar/messages.ts"
Task: "T021 toast     → packages/libs/atlas-vue/src/components/Toast/messages.ts"
```

## Parallel Example: User Story 3

```bash
Task: "T032 Type assertions in packages/libs/atlas-vue/dist-check/locale.ts"
Task: "T033 Strict NodeNext config in packages/libs/atlas-vue/dist-check/tsconfig.json"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Get the owner's sign-off (T001) and make the config edits (T002–T004).
2. Phase 2: split `install.ts` and move the tests, with no behaviour change. Confirm green in hosted CI.
3. US1: tests first, then `types.ts`, the barrel, the seven family files, the testing entry, the storybook story and the version bump, all in one change.
4. **Stop and validate** in hosted CI: V3, V4, V6, V7.

### Incremental Delivery

1. Setup + Foundational → the layout matches the spec, with no behaviour change.
2. US1 → R-114-6 and R-114-7 are met (MVP).
3. US2 → AC-114-1 and AC-114-2 have explicit, named coverage.
4. US3 → the published types are proven for apps.
5. Polish → docs match the code, and V1–V7 are green.

US3 should land before any release of the package, even though it is ranked P3. Without it, a broken `dist` augmentation would only show up in apps.

---

## Notes

- `spec.md` is a read-only symlink to the approved spec; never edit it.
- Do not change any English default text or component behaviour. Families' folders are edited only to add `messages.ts` and its import (constitution G-8 note in plan.md).
- Add no dependency, and in particular not jsdom (research R8, G-7). The lockfile stays unchanged.
- Keep all review, spend, deployment and merge gates. Merge only with explicit owner authorization and with every required gate passing. Neither this file nor the plan grants merge authority.
