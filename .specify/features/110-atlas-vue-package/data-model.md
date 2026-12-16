# Data model: atlas-vue package shell

**Feature**: `110-atlas-vue-package` | **Plan**: [plan.md](./plan.md)

This package shell stores no runtime data. Its "entities" are the configuration records
that must agree across `package.json`, `vite.config.ts`, the budget table and lint. Paths
are relative to `packages/libs/atlas-vue/`.

## Entry

A public JavaScript entry point of the package.

| Field       | Source                                 | Rule                                                                                      |
| ----------- | -------------------------------------- | ----------------------------------------------------------------------------------------- |
| `name`      | `vite.config.ts` `build.lib.entry` key | `atlas-vue` for the root, otherwise the export subpath without `./` (e.g. `flags/router`) |
| `exportKey` | `package.json` `exports` key           | `.` for the root, otherwise `./<name>`                                                    |
| `source`    | `lib.entry` value                      | `src/index.ts` for the root, otherwise `src/<name>.ts`                                    |
| `distJs`    | `exports[key].import`                  | `./dist/<name>.js`                                                                        |
| `distDts`   | `exports[key].types`                   | `./dist/src/<source without .ts>.d.ts`                                                    |
| `budget`    | `src/tests/package/budgets.ts`         | Exactly one [Budget](#budget)                                                             |

**Validation** (checked by `entries.test.ts` before any build, see research R9):

- The sets of `exportKey` (JS only), `lib.entry` keys and budget keys are equal.
- Every `exports[key]` has both `types` and `import` (R-110-1), with `types` listed first.
- `source` exists, and the [TSDoc lint](./contracts/build-and-checks.md#lint) covers it
  because the file list is derived from `exports`.

**Current set** (11 after this feature): `atlas-vue`, `builder`, `flags`, `flags/router`,
`flags/unleash`, `flags/flagsmith`, `policy`, `policy/router`, `router`, `testing`,
`css-target` (new).

**Lifecycle**: added → (budget approved) → published in the workspace. Removing an entry
is a breaking change for consumers and is out of scope here.

## Asset export

A non-JavaScript export: `./style.css` → `./dist/atlas-vue.css`, and `./tailwind.css` →
`./src/styles/tailwind.css`. It has no `types`/`import` conditions and no budget, is
excluded from `attw`, and is matched by `sideEffects` (research R11).

## Budget

| Field    | Type             | Rule                                                                                              |
| -------- | ---------------- | ------------------------------------------------------------------------------------------------- |
| `raw`    | integer bytes    | > 0. Upper bound on the unminified size of the entry file plus its exclusive chunks               |
| `gzip`   | integer bytes    | > 0, ≤ `raw`. The same files, gzip level 9, summed per file                                       |
| `reason` | non-empty string | Where the number came from (measurement plus margin, or a decision ID) and, if it was raised, why |

**Exclusive chunks** of entry _E_: the files reachable from `dist/<E>.js` through
relative `import`/`import()`, minus the files reachable from `dist/atlas-vue.js`. For the
root entry, it is every reachable file.

**State transitions**:

- `proposed` (measured on hosted CI plus about 5%) → `approved` (package owner) →
  `enforced` (committed in the table).
- `enforced` → `raised` only with a new `reason` and owner approval. Lowering is
  allowed with a reason.
- A missing budget is a test failure (G-3).

**Initial values**: existing caps carried over unchanged (research R8). `atlas-vue`,
`testing` and `css-target` are `proposed` until approved.

## CssTarget

| Field       | Type                                                          | Rule                                                                                               |
| ----------- | ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `cssTarget` | `readonly ["chrome120", "edge120", "firefox115", "safari17"]` | Exported from `src/css-target.ts` with TSDoc. Same values for `build.target` and `build.cssTarget` |

**Consumers**: the library's own `vite.config.ts`, external builds through
`atlas-vue/css-target`, and (transitionally) storybook through the root re-export shim.

## Dependency policy

| Kind                      | Allowed set                                                               | Version rule                |
| ------------------------- | ------------------------------------------------------------------------- | --------------------------- |
| `peerDependencies`        | `vue` (`^3.5`, required), `vue-router` (optional, `peerDependenciesMeta`) | Range                       |
| `dependencies`            | exactly `clsx`, `class-variance-authority`, `ts-pattern`                  | Range                       |
| `devDependencies` (tools) | See [research R4](./research.md#r4-exact-devdependency-pins-r-110-11-g-7) | Exact (no `^`/`~`)          |
| Build externals           | every peer and dependency name **and** `name/…` subpath                   | Derived from `package.json` |

**Validation**: `entries.test.ts` also asserts the exact `dependencies` key set, that
`vue` is a peer, and that no listed tool has a `^`/`~` specifier.

## Path alias

| Field        | Source                                  | Rule                                                                                                                                    |
| ------------ | --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| alias → path | `tsconfig.json` `compilerOptions.paths` | The only declaration. `vite.config.ts` reads it, Vitest inherits it through `mergeConfig`, and `tsc-alias` rewrites it in `.d.ts` files |

**Validation**: lint rejects `(^|/)\.\./` in `src/**` (AC-110-4). After the build,
`dts-extensions.mjs` fails if any `@atlas-vue/` specifier remains in `dist/**/*.d.ts`.
