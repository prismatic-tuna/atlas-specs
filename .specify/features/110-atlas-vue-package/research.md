# Research: atlas-vue package shell

**Feature**: `110-atlas-vue-package` | **Date**: 2026-12-14 | **Plan**: [plan.md](./plan.md)

All facts about current code come from reading files in the working tree. No git, build,
test or network command was run, and `node_modules/` is not installed, so tool versions
come from `package-lock.json` and tool behaviour that could not be read locally is marked
as a CI verification step.

## Current state (baseline)

`packages/libs/atlas-vue/` already exists and is populated by later concerns
(components, builder, flags, policy, router, locale, registry, styles). The shell files
the spec delivers already exist. The gaps against R-110-1…R-110-11:

| Req      | Today                                                                                                                  | Gap                                                                                                                                                                                                                          |
| -------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-110-1  | `name`, `type: module`, 10 JS entries with `types` + `import`                                                          | `./css-target` entry missing                                                                                                                                                                                                 |
| R-110-2  | `vue ^3.5` peer, `vue-router ^5` optional peer, deps = `clsx`, `class-variance-authority`, `ts-pattern`                | None                                                                                                                                                                                                                         |
| R-110-3  | Lib mode, `formats: ["es"]`, `[name].js`, `manualChunks` → `chunks/composables-[hash].js`                              | `vue-router` is not in `external` (only type imports today, so nothing is bundled yet, but nothing stops it). Externals are a hand list, not derived from `package.json`. Nothing checks that shared code is not duplicated. |
| R-110-4  | `vue-tsc` → `tsc-alias` → `scripts/dts-extensions.mjs`                                                                 | `dts-extensions.mjs` leaves an unresolvable relative specifier unchanged and silently (G-3)                                                                                                                                  |
| R-110-5  | `css-target.ts` at package root, used only for `build.cssTarget`                                                       | Not in `src/`, not an entry, not exported, has no TSDoc, and JS output has no `build.target`                                                                                                                                 |
| R-110-6  | `sideEffects: ["**/*.css"]`                                                                                            | None                                                                                                                                                                                                                         |
| R-110-7  | Aliases in `tsconfig.json`, read by `vite.config.ts`, and Vitest merges the Vite config                                | None. The ESLint `(^                                                                                                                                                                                                         | /)\.\./` pattern already exists. |
| R-110-8  | `build`, `typecheck`, `test`, `lint:package`                                                                           | None                                                                                                                                                                                                                         |
| R-110-9  | Caps exist for builder, flags, unleash, flagsmith, policy, router, policy/router, flags/router, spread over four tests | No budget for `atlas-vue` (root), `testing`, `css-target`. No single table, no recorded-reason field.                                                                                                                        |
| R-110-10 | `atlas/exported-jsdoc` on a hand-written list of 10 entry files                                                        | List must grow by hand with every entry. `css-target.ts` is not covered.                                                                                                                                                     |
| R-110-11 | `vite` exact                                                                                                           | `typescript` not declared at all. `@vitejs/plugin-vue`, `vue-tsc`, `vitest`, `publint`, `@arethetypeswrong/cli`, `tailwindcss` use `^`.                                                                                      |

---

## R1 Spec text vs. existing package

**Decision**: Treat this feature as bringing the existing shell into line with the spec,
not as recreating an empty package. `src/index.ts` keeps its current exports. The
workspace root is the repository root (`/package.json` with `workspaces: ["apps/*",
"packages/*/*"]`), so the package path is `packages/libs/atlas-vue/`, not
`apps/atlas-monorepo/packages/libs/atlas-vue/`.

**Rationale**: The spec index (`specs/README.md`) lists 111–157 as building on 110, and
their content is already in the tree. Emptying `src/index.ts` would delete public API
that other specs own (G-8). The "(empty)" in _Delivers_ describes the shell at the time
it was created. AC-110-1 (build emits `dist/atlas-vue.js` and `dist/src/index.d.ts`)
holds whatever the barrel contains.

**Alternatives considered**: Empty `src/index.ts` to match the spec text literally.
Rejected because it breaks every consumer and every later spec.

**Owner confirmation needed**: yes (the spec text cannot be edited here).

## R2 `css-target` as a published entry (R-110-5)

**Decision**:

- Move the list to `src/css-target.ts` as a TSDoc-documented `readonly` tuple
  (`as const`) named `cssTarget`. The values stay the same: `chrome120`, `edge120`,
  `firefox115`, `safari17`.
- Add Vite `lib.entry["css-target"]`, `exports["./css-target"]`
  (`types: ./dist/src/css-target.d.ts`, `import: ./dist/css-target.js`) and a size budget.
- `vite.config.ts` imports from `./src/css-target.js` and sets **both**
  `build.target` and `build.cssTarget` to `[...cssTarget]`. The spread is needed because
  Vite types the target as a mutable `string[]`.
- Keep the root `css-target.ts` for now, as a one-line re-export of `./src/css-target.js`.
  `apps/storybook-vue/.storybook/main.ts` imports that path. Moving the storybook import
  to `atlas-vue/css-target` belongs to the storybook concern (R-158-8). The shim is
  deleted when that lands.

**Rationale**: One module is the single source for both the library build and external
builds, which is what the spec asks for. Setting `build.target` closes the "JavaScript
… MUST target" half of R-110-5, which is missing today.

**Alternatives considered**: (a) Leave it at the root and export it from there. Rejected:
the spec places it in `src/`, and `tsconfig.build.json` only emits declarations for
`src`. (b) Update storybook in the same change. Rejected: that crosses into another
spec's concern, and storybook would then depend on `dist/` being built first.

## R3 TypeScript 7 with vue-tsc 3 (Stack)

**Decision**: Declare `"typescript": "7.0.2"` in atlas-vue `devDependencies`. That matches
the Stack field and the version other workspace packages already lock
(`apps/*/node_modules/typescript` 7.0.2). Make `npm run typecheck` and `npm run build` on
hosted Actions the **first** verification step. If `vue-tsc` 3.3.14 cannot run against
TypeScript 7.0.2, stop and escalate to the spec owner. Do not quietly pin the hoisted
5.9.3 that atlas-vue uses today.

**Rationale**: atlas-vue declares no `typescript` today, so `vue-tsc` resolves the hoisted
root copy (5.9.3), which breaks R-110-11 and G-7. TypeScript 7 is the native compiler, and
vue-tsc relies on the TypeScript JS API. Their compatibility could not be checked offline.
Failing closed (G-3) is safer than guessing.

**Alternatives considered**: Pin 5.9.3, the version known to work. Rejected for now
because it contradicts the approved Stack. It is the owner's fallback if CI shows TS 7 is
not supported.

**Owner confirmation needed**: only if the CI check fails.

## R4 Exact devDependency pins (R-110-11, G-7)

**Decision**: Pin to the versions already resolved in `package-lock.json`, so the
dependency tree does not change:

| Package                 | Today        | Pinned                      |
| ----------------------- | ------------ | --------------------------- |
| `typescript`            | (undeclared) | `7.0.2` (R3)                |
| `vite`                  | `8.3.8`      | `8.3.8`                     |
| `@vitejs/plugin-vue`    | `^6.0.11`    | `6.0.11`                    |
| `vue-tsc`               | `^3.3.14`    | `3.3.14`                    |
| `vitest`                | `^5.1.2`     | `5.1.2`                     |
| `publint`               | `^0.3.25`    | `0.3.25`                    |
| `@arethetypeswrong/cli` | `^0.18.5`    | `0.18.5`                    |
| `tailwindcss`           | `^4.3.3`     | `4.3.5` (locked)            |
| `tsc-alias`             | `^1.9.12`    | `1.9.12` (G-7: build step)  |
| `@tailwindcss/vite`     | `^4.3.5`     | `4.3.5` (G-7: build step)   |
| `@tailwindcss/node`     | `^4.3.5`     | `4.3.5` (G-7: test step)    |
| `@tsconfig/strictest`   | `^2.0.9`     | `2.0.9` (G-7: config input) |

Runtime `dependencies` and `peerDependencies` keep their ranges. R-110-2 sets `vue` to
`^3.5`, and consumers dedupe.

**Rationale**: Locked versions are what CI tests today, so pinning them changes no
behaviour. The lockfile update (the workspace specifier for atlas-vue) is done by an
`npm install` that the implementer runs, not by this plan.

**Alternatives considered**: Pin only the eight tools R-110-11 names. Rejected because G-7
requires all tool versions to be pinned, and the four extra packages are build or check
inputs.

## R5 Externals derived from `package.json` (R-110-3)

**Decision**: `vite.config.ts` reads `peerDependencies` and `dependencies` from
`package.json` and marks each name **and its subpaths** as external
(`^(?:name)(?:/|$)`). That adds `vue-router` and covers `vue/…` subpaths. A small
in-config plugin then fails the build (`this.error`) in `generateBundle` if any chunk's
module IDs include a path under `node_modules/<peer-or-dep>/` (or `@vue/`).

**Rationale**: A hand-written list drifts. With a derived list, adding a peer or dependency
automatically makes it external, and the guard plugin enforces AC-110-6 at build time
(G-3).

**Alternatives considered**: Keep the hand-written list and add `vue-router`. Rejected
because it has already drifted once.

## R6 Shared code in named chunks, never duplicated (R-110-3)

**Decision**: Keep the existing `manualChunks` → `"composables"` grouping and
`chunkFileNames: "chunks/[name]-[hash].js"`. The same guard plugin also fails the build if
any module ID appears in more than one output chunk. If Vite 8 (Rolldown) reports
`manualChunks` as deprecated on CI, move the same grouping to Rolldown's native
chunk-group option in a follow-up. The existing size tests already prove the current
grouping.

**Rationale**: The rule must be checked, not just configured. The bundle's own
`moduleIds` are the reliable source, and `dist/` text is not.

**Alternatives considered**: Detect duplication by text comparison in `dist/`. Rejected
because bundling rewrites and hoists code, so one module is not reliably the same text in
two chunks.

## R7 Declaration pipeline (R-110-4)

**Decision**: Keep `vue-tsc -p tsconfig.build.json` → `tsc-alias -p tsconfig.build.json` →
`node scripts/dts-extensions.mjs dist`, and harden `dts-extensions.mjs`:

- Rewrite relative specifiers in `from "…"`, `import("…")` and bare `import "…"`.
- **Exit non-zero**, listing each file and specifier, if a relative specifier in a `.d.ts`
  file resolves to neither `<spec>.d.ts` nor `<spec>/index.d.ts` and does not already end
  in `.js`.
- After the run, also fail if any `@atlas-vue/` specifier is left in `dist/**/*.d.ts`,
  because that would mean `tsc-alias` missed it.

**Rationale**: Silent pass-through is how unresolved types reach consumers. `attw`
(AC-110-2) catches it later, so failing in the build step gives a clearer error sooner.

**Alternatives considered**: Rely on `attw` alone. Rejected because it reports the symptom
per entry, not the file and specifier at fault.

## R8 Size budgets (R-110-9)

**Decision**:

- One table, `src/tests/package/budgets.ts`, maps each Vite entry name to
  `{ raw, gzip, reason }`. Every field is required, and `reason` records where the number
  came from or why it was raised.
- One generic test, `src/tests/package/entrySize.test.ts`, checks each entry in that
  table. It measures the entry file plus the chunks it reaches that `atlas-vue.js` does
  not, using the same import walker as the current flags test. For the root entry it
  measures the root file plus all its chunks. Sizes are unminified bytes and gzip level 9.
- The table copies every existing cap **verbatim**: flags 3,700/1,800, unleash
  1,010/605, flagsmith 1,360/770, policy 4,420/1,960, router 1,600/800, policy/router
  555/372, flags/router 530/380, plus the builder cap. The existing per-concern tests and
  their extra checks (main-bundle leakage, no-array consumers) stay where they are,
  owned by their specs.
- Entries without a cap today (`atlas-vue`, `testing`, `css-target`) get a budget equal to
  the size measured on the first hosted CI build plus about 5%, following the house
  convention in the existing test comments. These numbers are proposed to the package
  owner, who approves them before merge. `packages/libs/atlas-vue/AGENTS.md` reserves cap
  changes to the owner.
- A missing budget for an entry is a test failure, never a skip (G-3).

**Rationale**: A single table makes "one size budget" the third line in the
add-an-entry rule. The required `reason` field records why each budget was raised.

**Alternatives considered**: Leave the caps spread across tests. Rejected because adding
an entry should not depend on finding which test to edit.

## R9 Keeping the three entry lists in step (Design: "three lines")

**Decision**: Add `src/tests/package/entries.test.ts`. Without a build, it asserts that
the following stay in step:

- the JS keys of `package.json` `exports` (excluding `*.css`),
- the keys of Vite `build.lib.entry` (with `.` ↔ `atlas-vue`),
- the keys of the budget table.

It also asserts the convention that the export `./<name>` has source `src/<name>.ts`
(root: `src/index.ts`), `import: ./dist/<name>.js` and
`types: ./dist/src/<name>.d.ts`.

`eslint.config.js` builds the `atlas/exported-jsdoc` file list from `package.json`
`exports` using the same convention, replacing the hand-written list. A new entry is
then covered by lint without a fourth edit.

**Rationale**: This keeps the spec's three-line rule true and checked by tests. R-110-10
coverage then follows from R-110-1 automatically.

**Alternatives considered**: Generate `lib.entry` from `exports`. Rejected because the spec
explicitly names one Vite `lib.entry` line per entry, and generating it would hide the
mapping from reviewers.

## R10 Meaning of AC-110-6 ("`vue` does not appear inside any file in `dist/`")

**Decision**: Read this as "no Vue source is bundled into `dist/`", not "the string `vue`
never occurs". Bare `import … from "vue"` statements are required by R-110-2/R-110-3.
It is checked in two ways:

1. The build-time guard from R5.
2. A post-build test, `src/tests/package/dist.test.ts`, that scans `dist/**/*.js`. It
   asserts that every specifier matching `vue` or `vue/…` is a bare import, and that no
   file contains Vue runtime markers (`@vue/shared`, `@vue/runtime-core`,
   `@vue/reactivity` banners or module paths, `/node_modules/`).

**Rationale**: The literal reading would contradict R-110-2.

**Owner confirmation needed**: yes, for the interpretation.

## R11 CSS exports and R-110-1

**Decision**: `./style.css` and `./tailwind.css` stay plain string exports. They are
asset entries, and `types`/`import` conditions do not apply to CSS. R-110-1's "every
public entry" is read as every JavaScript entry. `lint:package` already excludes both CSS
entries from `attw`.

**Owner confirmation needed**: yes, for the interpretation.

## R12 Where checks run (G-1)

**Decision**: Every command in [quickstart.md](./quickstart.md) runs on GitHub-hosted
Actions runners. `packages/libs/atlas-vue/AGENTS.md` says "CI is currently disabled;
these local checks are the gate". That conflicts with G-1, the constitution's execution
requirements and the root `AGENTS.md`. The constitution wins. If hosted Actions is
unavailable, queue or escalate. Do not fall back to agent compute, a developer machine,
the retired `atlas-sandbox` VM or the shared GKE cluster.

## Dependencies and best practices (summary)

| Topic                      | Practice adopted                                                                                                                                                           |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Vite library mode, ES only | `formats: ["es"]`, `fileName: (_, name) => name + ".js"`, externals derived from `package.json`                                                                            |
| Vite 8 / Rolldown options  | Keep today's `rollupOptions` keys (proven by the current build). Move them only on a CI deprecation warning (verify on CI, since `node_modules` is not installed locally). |
| vue-tsc declarations       | `--declaration --emitDeclarationOnly` from `tsconfig.build.json` (tests excluded, no declaration maps)                                                                     |
| ESM-only type checks       | `attw --pack . --profile esm-only` plus `publint`                                                                                                                          |
| Size measurement           | Unminified, gzip level 9, entry plus its exclusive chunks                                                                                                                  |
