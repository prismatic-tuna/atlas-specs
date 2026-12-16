# Contract: atlas-vue build and check scripts

**Owner**: atlas-vue. **Callers**: the root `nx run-many` targets and GitHub-hosted
Actions workflows. All scripts run from `packages/libs/atlas-vue/` (or with
`-w atlas-vue` from the repo root) and exit non-zero on any failure (G-3).

## Scripts (R-110-8)

| Script         | Command (shape)                                                                                                                                                                            | Produces / checks                                                                                          |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| `build`        | `vite build && vue-tsc -p tsconfig.build.json --declaration --emitDeclarationOnly --outDir dist && tsc-alias -p tsconfig.build.json --outDir dist && node scripts/dts-extensions.mjs dist` | `dist/<entry>.js`, `dist/chunks/*`, `dist/atlas-vue.css`, `dist/src/**/*.d.ts`                             |
| `typecheck`    | `vue-tsc --noEmit && vue-tsc --noEmit -p tsconfig.test.json`                                                                                                                               | Source and tests type-check (AC-110-3)                                                                     |
| `test`         | `vitest run`                                                                                                                                                                               | All `src/tests/**/*.test.ts`. The package tests in `src/tests/package/` need `dist/`, so run `build` first |
| `lint:package` | `publint && attw --pack . --profile esm-only --exclude-entrypoints style.css tailwind.css`                                                                                                 | AC-110-2                                                                                                   |

The script names and shapes stay the same. The behaviour changes are inside
`vite.config.ts` and `scripts/dts-extensions.mjs`, described below.

## `vite.config.ts` obligations

| Obligation                                                                                                                      | Requirement                 |
| ------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| Read aliases from `tsconfig.json` `compilerOptions.paths`                                                                       | R-110-7                     |
| Import `cssTarget` from `./src/css-target.js` and set `build.target` and `build.cssTarget`                                      | R-110-5                     |
| `lib.entry`: one key per [Entry](../data-model.md#entry); `formats: ["es"]`; `fileName` `<name>.js`                             | R-110-3                     |
| `external`: derived from `package.json` `peerDependencies` + `dependencies`, matching `name` and `name/…`                       | R-110-3                     |
| `chunkFileNames: "chunks/[name]-[hash].js"`, named shared-code groups                                                           | R-110-3                     |
| Guard plugin (`generateBundle`): `this.error` if a module ID is in more than one chunk, or if a module from `node_modules/<peer | dep>/`or`@vue/*` is bundled | R-110-3, AC-110-6 |
| Inject `./styles/atlas-vue.css` into the root entry, and name the CSS asset `atlas-vue.css`                                     | unchanged                   |

`vitest.config.ts` = `mergeConfig(viteConfig, { test: … })`. It must not redeclare
aliases.

## `scripts/dts-extensions.mjs`

**Input**: a directory (default `dist`).
**Effect**: for every `*.d.ts`, rewrite relative specifiers in `from "…"`, `import("…")`
and `import "…"`:

- `<spec>` → `<spec>.js` if `<spec>.d.ts` exists.
- `<spec>` → `<spec>/index.js` if `<spec>/index.d.ts` exists.
- A specifier that already ends in `.js` and resolves is left unchanged.

**Fails (exit 1, lists file:specifier)** when:

- a relative specifier resolves to neither of the above, or
- any `@atlas-vue/` specifier remains (tsc-alias missed it).

The script is idempotent: running it twice gives the same output.

## Lint

- `no-restricted-imports` in `packages/libs/atlas-vue/src/**` rejects `(^|/)\.\./`
  (exists). `eslint-rules/domain-imports.test.js` holds the negative case (AC-110-4).
- `atlas/exported-jsdoc`: the file list is **derived** from `package.json` `exports`
  (JS keys → `src/<name>.ts`, `.` → `src/index.ts`) instead of written by hand (R-110-10).

## Package tests (`src/tests/package/`, new)

| Test                | Needs `dist/` | Asserts                                                                                                                                                                                           |
| ------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `entries.test.ts`   | no            | exports ↔ `lib.entry` ↔ budgets agree; `types`+`import` on each JS export; dependency set; exact tool pins (R-110-1, -2, -9, -11)                                                                 |
| `budget.test.ts`    | no            | The budget checker passes at or under the budget and **fails** above it (raw and gzip separately), using a deliberately low budget (AC-110-5)                                                     |
| `entrySize.test.ts` | yes           | Every entry is within its budget, and a missing budget fails (R-110-9)                                                                                                                            |
| `dist.test.ts`      | yes           | `dist/atlas-vue.js` and `dist/src/index.d.ts` exist (AC-110-1); no Vue source is bundled and `vue` appears only as bare specifiers (AC-110-6); relative `.d.ts` specifiers end in `.js` (R-110-4) |
