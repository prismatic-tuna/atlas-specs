# Data model: Frontend toolchain

This feature has no runtime data. Its "entities" are the config files and the
records they contain. Each one below lists its fields, the rules a reviewer or
check enforces, and where those rules come from.

## E-1 Workspace manifest: `apps/atlas-monorepo/package.json`

| Field             | Value / rule                                                                                                                                 | Source                |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| `name`            | `atlas-monorepo`                                                                                                                             | Design                |
| `private`         | `true` (the root is never published)                                                                                                         | R-105-1               |
| `type`            | `"module"` (ESM config files)                                                                                                                | research R-6          |
| `workspaces`      | exactly `["packages/*/*", "*"]`                                                                                                              | R-105-1, research R-4 |
| `engines.node`    | `">=24.0.0 <25"`                                                                                                                             | R-105-2               |
| `scripts`         | the set in [contracts/workspace-scripts.md](contracts/workspace-scripts.md). Each one goes through `nx` (except `prepare` and `test:hooks`). | R-105-3               |
| `devDependencies` | exact versions (no `^` or `~`): the tools in plan.md › Primary Dependencies                                                                  | G-7, research R-1/R-2 |
| `lint-staged`     | the glob → commands map in [contracts/pre-commit-hook.md](contracts/pre-commit-hook.md)                                                      | R-105-6               |

**Rules.**

- No `dependencies` at the root. Runtime dependencies belong to projects.
- No `typescript` 7 at the root. The root `typescript` must be 6.0.x
  (research R-1).
- No `@nx/*` plugins (research R-2).
- `package-lock.json` sits next to this file and is committed, with
  `lockfileVersion` 3.

## E-2 Node pin: `.nvmrc`

A single line, `24`. It must agree with `engines.node`. CI reads it through
`node-version-file`.

## E-3 Nx workspace: `nx.json`

| Field                                        | Rule                                                                      |
| -------------------------------------------- | ------------------------------------------------------------------------- |
| `namedInputs.default`                        | `["{projectRoot}/**/*", "sharedGlobals"]`                                 |
| `namedInputs.sharedGlobals`                  | `tsconfig.base.json`, `eslint.config.js`, `.prettierrc.json`, `.nvmrc`    |
| `namedInputs.production`                     | `default` minus `*.test.*` and `*.spec.*`                                 |
| `targetDefaults.build`                       | `dependsOn: ["^build"]`, `outputs: ["{projectRoot}/dist"]`, `cache: true` |
| `targetDefaults.typecheck` / `test` / `lint` | `cache: true`. `lint` and `test` also take `sharedGlobals`                |
| `plugins`                                    | absent or empty                                                           |
| `defaultBase`                                | `main`                                                                    |

There is no `release` block. Versioning between projects is out of scope.

## E-4 TypeScript base: `tsconfig.base.json`

| Option                                           | Value                                          | Why                                                                                                                                     |
| ------------------------------------------------ | ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `strict`                                         | `true`                                         | R-105-4                                                                                                                                 |
| `noUncheckedIndexedAccess`, `noImplicitOverride` | `true`                                         | strict family. Every project inherits them. `exactOptionalPropertyTypes` is left to projects, because it often breaks Vue prop typings. |
| `target` / `lib`                                 | `ES2023` / `["ES2023", "DOM", "DOM.Iterable"]` | Node 24 and evergreen browsers                                                                                                          |
| `module` / `moduleResolution`                    | `ESNext` / `bundler`                           | Vite 8. Valid in both TS 6 and TS 7.                                                                                                    |
| `verbatimModuleSyntax`, `isolatedModules`        | `true`                                         | bundler-safe emit                                                                                                                       |
| `skipLibCheck`                                   | `true`                                         | —                                                                                                                                       |

**Rules.**

- No `files`, `include` or `references`. Projects add their own.
- No options that TS 7 removed (`baseUrl`, `moduleResolution: node`/`node10`,
  `target: ES5`).
- Every project tsconfig must `extends` this file. A later project check can
  verify that. This feature has no TS project of its own.

## E-5 Lint config: `eslint.config.js`

An ordered array of flat-config objects:

1. `ignores`: `**/dist`, `**/coverage`, `.nx`, `**/node_modules`
2. `@eslint/js` `configs.recommended`
3. `typescript-eslint` `configs.strict` (not type-checked)
4. `eslint-plugin-vue` `configs["flat/essential"]`, with
   `typescript-eslint`'s parser as the `<script>` parser for `*.vue`
5. `{ plugins: { atlas: <tools/eslint-rules plugin> } }`. Rules are enabled by
   the spec that adds them.

**Rule.** It contains no formatting rules. Prettier owns formatting
(research R-6).

## E-6 Format config: `.prettierrc.json`, `.prettierignore`

`.prettierrc.json`:

| Option                    | Value                          |
| ------------------------- | ------------------------------ |
| `semi`                    | `true`                         |
| `trailingComma`           | `all`                          |
| `singleQuote`             | `false`                        |
| `printWidth`              | 80                             |
| `tabWidth`                | 2                              |
| `endOfLine`               | `lf`                           |
| `arrowParens`             | `always`                       |
| `vueIndentScriptAndStyle` | `false`                        |
| `overrides`               | `*.svg` uses the `html` parser |

`.prettierignore` lists `package-lock.json`, `dist/`, `coverage/`, `.nx/`,
`.env`, `.env.*` and `!.env.example`.

## E-7 Custom-rule plugin: `tools/eslint-rules/`

| Item             | Rule                                                                                                 |
| ---------------- | ---------------------------------------------------------------------------------------------------- |
| `index.js`       | Default export is `{ meta: { name: "atlas" }, rules: Record<string, RuleModule> }`. It starts empty. |
| `<rule>.js`      | One rule per file, with `meta.type`, `meta.docs.description` and `meta.schema`                       |
| `<rule>.test.js` | Required for every exported rule. Uses `RuleTester` under Vitest.                                    |
| `plugin.test.js` | Self-test, see [contracts/eslint-rules-plugin.md](contracts/eslint-rules-plugin.md)                  |
| `project.json`   | Nx project `eslint-rules`. `lint` and `test` targets. Tags `["scope:tooling"]`.                      |

**State transition.** An "empty plugin" becomes a "plugin with rule X" only
when `index.js`, `X.js` and `X.test.js` are added together. If one is missing,
the self-test fails.

## E-8 Hook: `.husky/pre-commit`

**Input:** the staged file list.

**Decision:**

- If any staged path matches `apps/atlas-monorepo/**` (added, copied, modified
  or renamed), run `lint-staged`.
- Otherwise, run nothing and exit 0.

**Output:** the exit code from `lint-staged`. Details are in
[contracts/pre-commit-hook.md](contracts/pre-commit-hook.md).

## E-9 `.env.example`

It holds comments only (what this file is for and that `.env` is never
committed) and no variables. Packages add their own keys later. G-2 holds: no
values, ever.
