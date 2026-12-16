# Research: atlas-vue locale

Technical context comes from the spec's Stack field (Vue 3.5, TypeScript 7, Vite 8,
Vitest 5, jsdom 27) and its Design section. Findings about the existing code come
from reading `packages/libs/atlas-vue/` only. Nothing was built or run.

## R1. Starting point: the module already exists

- **Finding**: `src/locale/{index,types,useLocale}.ts` exist, and 7 families use
  them: `builder`, `busy` (`composables/useBusy.ts`), `checkbox`, `header`,
  `navbar`, `sidebar` and `toast`. Checked against the spec:

  | Req     | Current state                                                                                                                                               |
  | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | R-114-1 | Met. `useLocale().t(key, defaultMessage, params?)`.                                                                                                         |
  | R-114-2 | Met. Uses `/\{(\w+)\}/g` with `Object.prototype.hasOwnProperty.call`, and leaves unknown placeholders in place.                                             |
  | R-114-3 | Met. `messages` and/or `resolveMessage(key, fallback, params)`. The fallback passed in is already interpolated.                                             |
  | R-114-4 | Met. `installLocale` calls `app.provide`. `provideAtlasLocale` wraps the parent: the parent's resolved text becomes the child's default.                    |
  | R-114-5 | Met. `inject(…, frozen {})`.                                                                                                                                |
  | R-114-6 | **Not met.** `types.ts` lists all 34 keys in `atlasMessageKeys`, and `AtlasMessageKey` is derived from that array.                                          |
  | R-114-7 | Met by every current key, but nothing enforces it.                                                                                                          |
  | Layout  | **Not met.** `installLocale` and `provideAtlasLocale` live in `useLocale.ts`, not `install.ts`. Tests live in `src/tests/locale/`, not `src/locale/tests/`. |

- **Decision**: Treat the work as a migration. Keep the resolution code as it is,
  and change only the typing, the layout and the tests.
- **Rationale**: The behaviour already passes the existing SSR tests. Rewriting it
  would add risk and no value.
- **Alternatives considered**: A clean rewrite. Rejected: same behaviour, more diff.

## R2. Typing keys: `AtlasMessages` interface

- **Decision**: In `types.ts`:
  ```ts
  // eslint-disable-next-line @typescript-eslint/no-empty-interface -- augmented per family
  export interface AtlasMessages {}
  export type AtlasMessageKey = Extract<keyof AtlasMessages, string>;
  ```
  `t(key: AtlasMessageKey, …)`. Member value types are `never` (spec example).
  Only the keys matter.
- **Rationale**: An interface is the only TypeScript construct that module
  augmentation can extend. That is what lets each family add keys without editing
  a shared file (D-114-1). `Extract<…, string>` keeps the type a string union.
  When no family declares anything, `AtlasMessageKey` is `never`, so every `t` call
  is rejected. That is the fail-closed direction R-114-6 asks for.
- **`AtlasMessageKey` is kept even though Delivers does not list it.** The root entry
  `src/index.ts` already exports it publicly, and `builder/validate.ts` uses it.
  Keeping it as a derived alias lists no keys, and dropping it would be a second
  breaking public change.
- **`LocaleOptions.messages` stays open**: `Partial<Record<AtlasMessageKey | (string & {}), string | undefined>>`.
  Apps may pass JSON loaded at runtime (`Record<string, string>`), and the existing
  type test relies on that. R-114-6 restricts `t`, not the app's map.
  `resolveMessage` keeps `key: string`.
- **Alternatives considered**: (a) A `const` array per family plus a union type.
  Rejected: it needs a central union, which brings back D-114-1's problem.
  (b) A template-literal type `${string}.${string}`. Rejected: it would accept
  undeclared keys and so break R-114-6.

## R3. Where families declare keys

- **Decision**: Each family adds one `messages.ts` file in its own folder.
  For busy, which lives in `composables/`, the file is
  `composables/useBusy.messages.ts`, and its `folderOf` prefix becomes
  `composables/useBusy`:
  ```ts
  export {};
  declare module "@atlas-vue/locale" {
    interface AtlasMessages {
      "toast.label": never;
      "toast.closeLabel": never;
    }
  }
  ```
  The family's entry module (its `index.ts`, or the file that calls `t`) imports it
  with `import "./messages"`. The file holds only types, so it compiles to an empty
  module, which bundlers drop because `package.json` `sideEffects` lists only CSS.
  The import keeps the augmentation reachable from
  the emitted `.d.ts` graph. The keys migrate unchanged: the same 34 keys, with the
  same defaults at the call sites.
- **Rationale**: The specifier `@atlas-vue/locale` already resolves through
  `tsconfig.json` `paths`, and the package already augments a path alias this way
  (`declare module "@atlas-vue/builder"` in `src/tests/builder/builder.types.test.ts`).
  A separate file per family keeps the declaration next to the family's code and
  out of the locale module. G-8 note: this edits family folders only to move key
  declarations. It changes no text or behaviour.
- **Verification risk (task in tasks.md)**: The build runs `vue-tsc`, then
  `tsc-alias`, then `scripts/dts-extensions.mjs`. `dts-extensions.mjs` rewrites only
  `from "…"` and `import("…")`. If `declare module "@atlas-vue/locale"` stays
  unrewritten in `dist/`, the augmentation becomes a separate ambient module for
  consumers, and the public `AtlasMessageKey` turns into `never`. A CI step after
  `build` must check the emitted `.d.ts` (see quickstart V5). **Fallback** if it
  fails: extend `dts-extensions.mjs` to rewrite `declare module "@atlas-vue/locale"`
  to the relative `dist` path. The source keeps the spec's alias form.
- **Alternatives considered**: Declarations inside each `.vue` SFC. Rejected:
  `vue-tsc` declaration emit for augmentations inside SFCs is fragile, and several
  families have no `.ts` entry that every SFC goes through.

## R4. File split: `install.ts`

- **Decision**: `useLocale.ts` keeps `ATLAS_LOCALE_KEY`, the frozen empty options,
  and the internal `interpolate` and `translate` functions (`translate` is exported
  only for use inside the module), plus `useLocale`. `install.ts` imports these and
  defines `installLocale` and `provideAtlasLocale`. `index.ts` re-exports
  `useLocale`, `installLocale`, `provideAtlasLocale`, `ATLAS_LOCALE_KEY` and the
  types.
- **Rationale**: Matches the spec's file layout. `install.ts` depends on
  `useLocale.ts` and not the other way round, so there is no import cycle.
- **`ATLAS_LOCALE_KEY` stays exported from `@atlas-vue/locale`.** It is exported
  today, it lists no key, and tests may use it. The root entry does not export it,
  and that does not change.

## R5. Test location and the key coverage test (AC-114-4, R-114-7)

- **Decision**: Move the tests to `src/locale/tests/`, as the spec's Design shows.
  That needs three config edits:
  - `vitest.config.ts` `include`: add `src/**/tests/**/*.test.ts`. This covers the
    existing `src/tests/**`.
  - `tsconfig.json` `exclude`: `src/tests` becomes `src/**/tests`.
  - `tsconfig.build.json` `exclude`: the same change, so tests do not end up in
    `dist`.

  `tsconfig.test.json` already includes all of `src`.

- **Key coverage test** (`keys.test.ts`), using the existing source scan:
  1. **Declared keys**: for each family folder (the `folderOf` map, kept), parse the
     `declare module "@atlas-vue/locale" { interface AtlasMessages { … } }` block(s)
     in that folder and collect the quoted member names.
  2. **Used keys**: the existing `t(` / `i18nError(` call-site regex, grouped by
     family folder.
  3. Assertions, per family: every declared key is used in that family's source;
     every key the family uses is declared by that family; every key has the
     family's prefix (`<family>.`); the name matches
     `^[a-z][a-zA-Z0-9]*\.[a-z][a-zA-Z0-9]*$` (R-114-7); each key has one default
     text (kept); no key is declared by two families; and no file under
     `src/locale/` (outside `tests/`) contains an `AtlasMessages` member (R-114-6:
     the locale module lists no key).
- **Rationale**: Declaring keys only in types means there is no runtime list to
  import. Reading the source is the only way to check AC-114-4 without bringing a
  central list back.
- **Alternatives considered**: Keep the tests in `src/tests/locale/`, the package
  convention. Rejected because the spec's Design names `src/locale/tests/`.
  If reviewers prefer the convention, this choice can be reversed with no effect
  on behaviour.

## R6. Type test (AC-114-3)

- **Decision**: In `useLocale.types.test.ts`:
  - `// @ts-expect-error` on `t("unknown.key", "x")`.
  - `// @ts-expect-error` on `t("toast.closeLabel")` (no default).
  - A positive check: `t("toast.closeLabel", "Close")` returns `string`.
  - An in-file augmentation `"test.sample": never` (prefix `test.`) proves a local
    declaration is accepted. The key coverage scan skips `tests/` folders, so this
    key does not count as an unused family key.

  `typecheck` runs it (`vue-tsc --noEmit -p tsconfig.test.json`). An unused
  `@ts-expect-error` fails the build, so a key that wrongly passes is caught.

- **Rationale**: Same tool and pattern as the existing type tests.

## R7. Removing `atlasMessageKeys` (breaking change, needs owner sign-off)

- **Finding**: `src/testing.ts` re-exports `atlasMessageKeys` through the public
  `atlas-vue/testing` entry. `apps/storybook-vue/src/stories/I18n.stories.ts:23,595`
  uses it to check that the pseudo-locale story saw every built-in key.
- **Decision**: Remove the export from both `@atlas-vue/locale` and
  `atlas-vue/testing`. The storybook story gets its own literal list of expected
  keys. That list belongs to the app and is not part of atlas-vue. A drifting list
  makes the story's assertion fail loudly, so drift is caught.
- **Rationale**: Any runtime list of every key exported by atlas-vue is a central
  list, which R-114-6 and D-114-1 forbid. Rebuilding it in `testing.ts` from
  per-family arrays would make each family declare its keys twice (once in the
  interface, once in an array).
- **Owner gate**: This removes a public export from a published entry point.
  Implementation must not merge without the owner accepting the breaking change and
  the version bump it requires.
- **Alternatives considered**: Keep `atlasMessageKeys` in `testing.ts` as a
  hand-maintained list. Rejected: it is a central list in everything but name.

## R8. Test environment (jsdom)

- **Decision**: Locale tests stay in `environment: "node"` and use
  `createSSRApp`/`runWithContext`/`renderToString`, as they do today. jsdom 27 is
  not added.
- **Rationale**: The locale module has no DOM access, and jsdom is not in
  `package.json` today. Adding it would mean a lockfile change (G-7) for no test
  benefit. If a later family needs DOM tests, that family adds jsdom in a pinned
  version.
- **Alternatives considered**: `// @vitest-environment jsdom` per file. Rejected
  as unnecessary.
