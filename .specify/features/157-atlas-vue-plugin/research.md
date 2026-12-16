# Research: atlas-vue app plugin (`createAtlas`)

**Feature**: 157-atlas-vue-plugin | **Spec**: [spec.md](./spec.md) | **Plan**: [plan.md](./plan.md)

Source of technical context: the spec's **Stack** field (Vue 3.5, TypeScript 7,
Vite 8, Vitest 5, Vue Router 5) and its **Design** section. No code was built,
run or fetched while producing this document; every item below is a design
decision made from the spec and the constitution.

---

## R1. Shape of the returned plugin

- **Decision**: `createAtlas(options = {})` returns a plain object plugin
  `{ install(app: App): void }`, typed as Vue's `Plugin`. The options are
  captured in a closure when `createAtlas` is called; `install` takes no extra
  arguments.
- **Rationale**: Matches the usage in the spec (`app.use(createAtlas({...}))`).
  An object plugin is the most common Vue form and lets a test call
  `plugin.install(app)` directly. Capturing options at creation keeps
  `app.use` calls free of extra arguments.
- **Alternatives considered**: a function plugin (`(app) => void`) works the
  same but is less readable in stack traces and tests; passing options as a
  second `app.use` argument was rejected because the spec's usage passes them
  to `createAtlas`.

## R2. How `flags` and `policy` are installed

- **Decision**: install them with `app.use(options.flags)` and
  `app.use(options.policy)`. Do not call `.install` directly.
- **Rationale**: `app.use` is the standard Vue entry point for a plugin with
  `install(app)` (as the spec assumes). It also gives Vue's built-in guard
  against applying the same plugin object twice, which partly addresses the
  spec's risk "apps install a piece both through `createAtlas` and directly".
  Spy plugins in the order test (AC-157-2) still see `install(app)` called.
- **Alternatives considered**: calling `options.flags.install(app)` directly
  skips Vue's duplicate guard, so it was rejected.

## R3. How `locale` and `builder` are installed

- **Decision**: call `installLocale(app, options.locale)` and
  `installBuilder(app, options.builder)` directly, imported as values from
  `@atlas-vue/locale` and `@atlas-vue/registry`.
- **Rationale**: The spec's Assumes field gives these as installer functions
  with that signature, not as plugins. They are part of the root entry, so a
  value import is expected.
- **Alternatives considered**: wrapping them in small plugins just to use
  `app.use` adds code without benefit.

## R4. Keeping flag and policy code out of the root entry (R-157-3, AC-157-3)

- **Decision**:
  1. `plugin.ts` uses `import type { FlagsPlugin } …` and
     `import type { PolicyPlugin } …` only. It never imports a value from the
     flags or policy modules.
  2. The package's TypeScript config keeps (or turns on)
     `verbatimModuleSyntax`, so any non-type import of these modules is a type
     error and cannot slip in later.
  3. A bundle test runs after the build and checks the built root entry and
     everything it statically imports: none of those modules may come from the
     flags or policy source folders, and no flag or policy adapter names
     (for example `unleash`, `policies`, `jwtClaims`) may appear in that code.
- **Rationale**: `import type` is always removed by Vite's transpiler, so the
  root entry cannot pull in flag or policy code through `plugin.ts`. The
  compiler setting stops regressions at type-check time; the bundle test proves
  the result on the real build output, as AC-157-3 asks.
- **Alternatives considered**: a lint rule alone (only warns, can be
  disabled); checking bundle size (too indirect to prove "no flag or policy
  code").
- **Implementation note**: the exact module paths that export `FlagsPlugin`
  and `PolicyPlugin`, and the folder names the bundle test should forbid, are
  taken from the flags and policy modules' own entries when tasks are written.
  Per G-6 these types are owned by those modules and are imported, not
  redefined here.

## R5. Install order and the "only when given" rule (R-157-2, R-157-4)

- **Decision**: one `install` body with four guarded steps in fixed order:
  `flags` → `policy` → `locale` → `builder`. Each step runs only when its
  option is not `undefined`. `createAtlas()` and `createAtlas({})` therefore
  do nothing on install.
- **Rationale**: D-157-2 says stores must exist before locale/builder code
  reads them during the first render. One fixed list in one function keeps the
  order in one place, as the spec's Context asks.
- **Alternatives considered**: a table of `[key, installer]` pairs looped over
  in order. It is shorter but hides the order behind data and mixes two
  install styles (R2, R3); the explicit four steps were preferred.

## R6. Errors during install (constitution G-3, fail closed)

- **Decision**: `createAtlas` catches nothing. If a piece's installer throws,
  the error goes to the caller and the pieces after it are not installed.
  There is no runtime check of option shapes beyond TypeScript types.
- **Rationale**: Hiding an install error would leave the app running without
  its flag or policy store, which is a silent default. Letting the error through
  is the fail-closed behaviour G-3 requires. What happens when a component
  needs a store that was never installed is owned by that piece (spec: Out of
  scope).
- **Alternatives considered**: try/catch per piece with a log. Rejected
  because it breaks G-3.

## R7. Server rendering (R-157-5, AC-157-4)

- **Decision**: `plugin.ts` reads no `window`, `document`, `navigator`,
  `localStorage` or other browser global, at module load or during `install`.
  AC-157-4 is proven by a Vitest test in the Node environment that creates an
  app with `createSSRApp`, installs `createAtlas({...})` with all four pieces
  (test doubles for flags and policy), and renders it with `renderToString`
  from `vue/server-renderer`.
- **Rationale**: The Node test environment has no browser globals, so any read
  of one fails the test. This also covers the spec goal "the same setup on the
  server and on the hydrating client": the same `createAtlas(...)` call is used
  for both.
- **Alternatives considered**: a jsdom environment would hide browser-global
  reads, so it cannot prove R-157-5.

## R8. Test approach for each acceptance criterion

| AC       | Approach                                                                                                                                                                                                                                                                                                                             |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| AC-157-1 | Vitest unit tests. Mock `@atlas-vue/locale` and `@atlas-vue/registry` with `vi.mock`; use spy plugins `{ install: vi.fn() }` for flags and policy. For each option alone, check that only that piece is installed and receives the given options. Check that `createAtlas()` and `createAtlas({})` install nothing and do not throw. |
| AC-157-2 | One unit test with all four given. Every spy writes its name to a shared list; expect `["flags", "policy", "locale", "builder"]`.                                                                                                                                                                                                    |
| AC-157-3 | Bundle test, run after the package build (see R4).                                                                                                                                                                                                                                                                                   |
| AC-157-4 | Server-render test in the Node environment (see R7).                                                                                                                                                                                                                                                                                 |

All of these run through `npm run test` in `packages/libs/atlas-vue/` on
GitHub-hosted Actions runners only (constitution G-1). They are not run on local
compute, a VM or the shared cluster.

## R9. Toolchain (constitution G-7)

- **Decision**: no new dependencies. The work uses Vue 3.5, TypeScript 7,
  Vite 8, Vitest 5 and `vue/server-renderer` (part of Vue), all at the versions
  already pinned in the package and its committed lockfile.
- **Rationale**: Keeps builds reproducible; no lockfile change is expected.
- **Note**: Vue Router 5 is part of the Stack but is not used by this feature;
  the spec puts router guards out of scope.

---

**Open NEEDS CLARIFICATION items**: none.
