# Implementation Plan: atlas-vue locale

**Branch**: `114-atlas-vue-locale` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `.specify/features/114-atlas-vue-locale/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

The locale module lives in `packages/libs/atlas-vue/src/locale/` and is reached
through the alias `@atlas-vue/locale`. It gives components `t(key, defaultMessage,
params?)`. Apps can replace any built-in string with a `messages` map, a
`resolveMessage` function, or both. They can set these for the whole app with
`installLocale` or for one subtree with `provideAtlasLocale`.

**This is a migration, not a new module.** `src/locale/` already exists and its
runtime behaviour already meets R-114-1 to R-114-5 (see [research.md](./research.md)
R1). It breaks R-114-6 and D-114-1, though: `types.ts` holds one central
`atlasMessageKeys` array of 34 keys from 7 families, and `AtlasMessageKey` is built
from that array. The plan:

1. Replace the central list with an empty, augmentable `interface AtlasMessages {}`.
   `t` accepts only `Extract<keyof AtlasMessages, string>` (R2).
2. Have each family that calls `t` declare its own keys by module augmentation, in
   its own folder (R3).
3. Split `installLocale` and `provideAtlasLocale` into `install.ts`, as the spec's
   file layout requires. Resolution logic stays as it is (R1, R4).
4. Rewrite the key coverage test so it reads each family's own declaration instead
   of the central array. Add the R-114-7 name check (R5).
5. Add the AC-114-3 type test (`t("unknown.key", "x")` must not compile) (R6).
6. Remove `atlasMessageKeys` from `@atlas-vue/locale` and from the public
   `atlas-vue/testing` entry. This is a **breaking change** for
   `apps/storybook-vue`, which the owner must accept (R7).

## Technical Context

**Language/Version**: TypeScript 7 (spec Stack), strict (`@tsconfig/strictest`), ES modules, `moduleResolution: bundler`

**Primary Dependencies**: Vue 3.5 (`inject`, `provide`, `App`, `InjectionKey`), as a peer dependency. No new runtime or dev dependencies.

**Storage**: N/A. Options live in Vue's provide/inject tree, one object per app or per provider.

**Testing**: Vitest 5 runtime tests (`environment: "node"`; SSR apps and `app.runWithContext`, following the existing locale tests). Type tests are checked by `vue-tsc --noEmit -p tsconfig.test.json` (the package's `typecheck` script). jsdom 27 is in the spec Stack but is not needed here and is not installed today (R8). Everything runs on GitHub-hosted Actions only (`.github/workflows/ci.yml`).

**Target Platform**: Browsers through consumer bundlers, plus Node for SSR and tests.

**Project Type**: Library (internal module of the `atlas-vue` package)

**Performance Goals**: `t` does one `inject` per `useLocale()` call, plus one map lookup and one regex replace per call. Each nested provider adds one wrapper. This is unchanged from today.

**Constraints**: The locale module must not name any key (R-114-6). It must not import any component family (D-114-1). With no options, `t` returns the English default (R-114-5). The augmentation must also hold in the emitted `.d.ts` (R3, a verification task).

**Scale/Scope**: 5 source files in `src/locale/`. 7 families declare keys (`builder`, `busy`, `checkbox`, `header`, `navbar`, `sidebar`, `toast`), 34 keys in total. 3 test files. 2 consumer updates (`src/testing.ts`, `apps/storybook-vue/.../I18n.stories.ts`).

No item is left as NEEDS CLARIFICATION. One decision needs the owner's sign-off before implementation: removing `atlasMessageKeys` from `atlas-vue/testing` (R7).

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Applies?         | Assessment                                                                                                                                                                                                                    | Status |
| -------------------------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| G-1 Hosted CI only         | Yes              | Typecheck, unit tests, type tests, key coverage and `lint:package` run only in `ci.yml` on GitHub-hosted runners. [quickstart.md](./quickstart.md) describes CI jobs, not local or VM runs.                                   | PASS   |
| G-2 No secrets in Git      | No               | No configuration or credentials involved.                                                                                                                                                                                     | PASS   |
| G-3 Fail closed            | Yes, weakly      | A missing locale gives the English default (R-114-5). That is the spec's required behaviour for UI text and grants no access. An undeclared key is a compile error (R-114-6), not a silent pass.                              | PASS   |
| G-4 Additive cloud IAM     | No               | No infrastructure.                                                                                                                                                                                                            | N/A    |
| G-5 Approval gates         | Yes              | Library code only, no deploy. The breaking change to `atlas-vue/testing` is flagged for owner approval (R7). No merge authority is implied.                                                                                   | PASS   |
| G-6 One owner per contract | Yes              | `atlas-vue` owns the locale API ([contracts/locale-api.md](./contracts/locale-api.md)). Each family owns its keys ([contracts/message-keys.md](./contracts/message-keys.md)). The locale module owns no key.                  | PASS   |
| G-7 Reproducible builds    | Yes              | No dependency added. jsdom is deliberately not added (R8). The lockfile is unchanged.                                                                                                                                         | PASS   |
| G-8 One spec, one concern  | Yes, with a note | The plan names files, not other specs. Moving each family's keys into an augmentation block in that family's folder is the minimum edit needed to keep the package compiling. It changes no component text or behaviour (R3). | PASS   |
| Execution & merge          | Yes              | No agent-compute or cluster checks. Merging needs explicit owner authorization and all gates.                                                                                                                                 | PASS   |

**Post-design re-check (after Phase 1)**: PASS. The design adds no dependency, service or infrastructure. The one external effect, the removed `atlas-vue/testing` export, is disclosed and gated on owner sign-off (R7).

## Project Structure

### Documentation (this feature)

```text
.specify/features/114-atlas-vue-locale/
├── spec.md              # Symlink to the approved spec (read-only)
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   ├── locale-api.md    # Public TypeScript API and resolution order
│   └── message-keys.md  # How a family declares, names and tests its keys
└── tasks.md             # Phase 2 output (/speckit-tasks, NOT created here)
```

### Source Code (repository root)

```text
packages/libs/atlas-vue/
├── src/locale/
│   ├── index.ts           # alias @atlas-vue/locale (barrel; drops atlasMessageKeys)
│   ├── types.ts           # AtlasMessages (empty), AtlasMessageKey, MessageParams, LocaleOptions
│   ├── useLocale.ts       # useLocale, ATLAS_LOCALE_KEY, interpolate/translate (internal)
│   ├── install.ts         # NEW: installLocale, provideAtlasLocale (moved from useLocale.ts)
│   └── tests/             # NEW location (R5)
│       ├── useLocale.test.ts        # moved from src/tests/locale/, AC-114-1/2/5
│       ├── useLocale.types.test.ts  # moved; + AC-114-3 @ts-expect-error cases
│       └── keys.test.ts             # rewritten from useLocale.keys.test.ts, AC-114-4 + R-114-7
├── src/<family>/…/messages.ts       # NEW per family: `declare module "@atlas-vue/locale"`
│   #   builder/messages.ts, composables/useBusy.messages.ts,
│   #   components/{Checkbox,Headers,Navbar,Sidebar,Toast}/messages.ts
├── src/testing.ts         # drop atlasMessageKeys re-export (R7)
├── vitest.config.ts       # include src/**/tests/**/*.test.ts (R5)
├── tsconfig.json          # exclude src/**/tests (R5)
└── tsconfig.build.json    # exclude src/**/tests (R5)

apps/storybook-vue/src/stories/I18n.stories.ts   # replace atlasMessageKeys import (R7)
```

**Structure Decision**: Keep the module in place under
`packages/libs/atlas-vue/src/locale/`. Its layout now matches the spec's Design
section exactly. The `@atlas-vue/locale` alias already exists in `tsconfig.json`
`paths`, and `vite.config.ts` reads it from there, so no alias change is needed.
The `src/locale/` chunk rule in `vite.config.ts` (`manualChunks` → `composables`)
also stays as it is.

## Complexity Tracking

No constitution violations. Nothing to justify.
