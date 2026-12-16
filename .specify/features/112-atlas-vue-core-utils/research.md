# Research: atlas-vue core utilities

Phase 0 output for [plan.md](./plan.md). The sources are the spec's Stack field and
Design section. No network research was done. Library behaviour described here is the
documented behaviour of the pinned major versions.

## R1: Which Stack dependencies this module uses

- **Decision**: Import only `clsx`. Do not use `class-variance-authority` or `ts-pattern` in `src/utils/`.
- **Rationale**: The spec Goals ask for "dependency-free" helpers, and the Assumes field already lists `clsx` as a runtime dependency. CVA and ts-pattern are for component variants and matching elsewhere in the package. `cn` output is a plain string, so it composes with CVA output without importing CVA.
- **Alternatives considered**: `tailwind-merge`-style conflict resolution inside `cn`. Rejected because R-112-1 requires `clsx` semantics exactly, and it would add a dependency.

## R2: `cn` shape

- **Decision**: `export function cn(...inputs: ClassValue[]): string { return clsx(inputs); }` and `export type { ClassValue } from "clsx"`.
- **Rationale**: Passing the arguments straight through makes output identical to `clsx` (AC-112-1) for strings, numbers, arrays, nested arrays, objects and falsy values. Re-exporting `ClassValue` means callers never need to import `clsx` themselves.
- **Alternatives considered**: Re-exporting `clsx` as `cn` (`export { clsx as cn }`). This works, but it ties the public name to the library's export, and a wrapper can be documented on its own. Either choice passes AC-112-1. The wrapper is preferred for the cleaner contract.

## R3: `isDev` implementation that survives both "no `process`" and bundler replacement

- **Decision**:
  ```ts
  export function isDev(): boolean {
    try {
      return process.env.NODE_ENV !== "production";
    } catch {
      return false;
    }
  }
  ```
- **Rationale**:
  - Bundlers (Vite/Rollup `replace`, esbuild `define`, webpack `DefinePlugin`) match the literal expression `process.env.NODE_ENV`. The literal must stay as written: no optional chaining, no `globalThis.process` alias, no destructuring. Then production builds fold the body to `return false`.
  - A `typeof process === "undefined"` pre-check would run before the replaced expression. In a browser dev build where the bundler defined `NODE_ENV` but no `process` global exists, it would wrongly return `false`. `try/catch` avoids that: after replacement nothing throws, and without replacement the missing global throws `ReferenceError`, which returns `false` (R-112-2).
- **Edge case**: `process` exists but `process.env` is missing (non-standard runtimes). The access throws `TypeError` and the function returns `false`. Accepted: those runtimes are not targets, and the result fails safe (diagnostics off, G-3).
- **Alternatives considered**: `import.meta.env.DEV`. Rejected: it is Vite-only, and the spec defines the check in terms of `process.env.NODE_ENV`. A cached module-level constant was also rejected because tests need to change `NODE_ENV` between cases.

## R4: `warnOnce` state and testability

- **Decision**: A module-level `const warned = new Set<string>()`. The function first returns if `!isDev()`, then returns if `warned.has(id)`, otherwise it calls `warned.add(id)` and `console.warn(message)`. There is no exported reset function. Tests get a fresh registry with `vi.resetModules()` plus a dynamic `import()`.
- **Rationale**: This keeps the public surface to the three helpers in the spec. When the function exits early in production, it never records the id. So if something switches from prod to dev at runtime, which only happens in tests, the first dev warning still appears.
- **Message format (R-112-5)**: `warnOnce` does not check that messages start with `[Tag]`. R-112-4 forbids the module from knowing component names, and the spec puts warning text out of scope. The convention is documented in [contracts/utils-api.md](./contracts/utils-api.md) for components to follow. Utils tests and docs use a neutral placeholder tag (`[Example]`) and never a component name.
- **Alternatives considered**: An exported `__resetWarnings()`. Rejected because it leaks into the public API. A `WeakSet` was rejected because ids are strings. A dev-only runtime check for the `[` prefix was rejected: it adds behaviour the spec does not ask for, and it would be noise in production-like tests.

## R5: Enforcing the import boundary (AC-112-4)

- **Decision**: Add an ESLint flat-config override for `packages/libs/atlas-vue/src/utils/**` with `no-restricted-imports` patterns `vue`, `vue/*`, `@vue/*`, `@atlas-vue/*`, plus relative escapes `../*` (anything outside `src/utils/`). Allow `clsx` and imports within `./`. Use `@typescript-eslint/no-restricted-imports` if the package already uses typescript-eslint, so that `import type` is covered too. The negative test lives in `src/utils/tests/import-boundary.test.ts` and calls `new ESLint().lintText(source, { filePath: "<pkg>/src/utils/__virtual__.ts" })` for each forbidden specifier, asserting at least one `no-restricted-imports` error. A positive case (`import { clsx } from "clsx"`) must produce no errors.
- **Rationale**: With `lintText` and a virtual `filePath`, no file containing a forbidden import ever sits on disk, so the repo's own lint and typecheck stay clean. Running it in Vitest puts it in the same hosted CI job as the other acceptance tests.
- **Assumption to confirm in tasks**: The package uses ESLint with a flat config. If it uses a different linter, apply the same patterns with that linter's restricted-import rule. The acceptance check does not change.
- **Alternatives considered**: `eslint-plugin-boundaries` or dependency-cruiser. Rejected as an extra dependency for a single rule. A committed fixture file excluded from lint was rejected because it is easy to break silently when ignore globs change.
- **Note on R-112-4's "MUST NOT mention any component by name"**: lint cannot fully enforce this. Review covers it, and the utils tests use only placeholder tags.

## R6: Alias `@atlas-vue/utils` and root export

- **Decision**: Add `"@atlas-vue/utils": ["./src/utils/index.ts"]` to `compilerOptions.paths` in the package tsconfig. Add the matching `resolve.alias` in the Vite/Vitest config. Add `export { cn } from "./utils/cn";` to `src/index.ts`. `isDev` and `warnOnce` stay internal to the alias and are not exported from the root entry, matching the spec's Delivers field.
- **Rationale**: TypeScript and the bundler/test runner must agree on the alias. If only tsconfig has it, tests compile but fail to resolve at runtime.
- **TypeScript 7 note**: TS 7 (the native compiler) supports `paths` without `baseUrl`. Use paths relative to the tsconfig so it does not depend on `baseUrl`.
- **Assumption to confirm in tasks**: the exact config filenames (`vite.config.ts` and/or `vitest.config.ts`).

## R7: Testing `isDev` without breaking the Vitest worker

- **Decision**: For production, use `vi.stubEnv("NODE_ENV", "production")` and `vi.unstubAllEnvs()` in `afterEach`. For "no `process`", use `vi.stubGlobal("process", undefined)`, call `isDev()` synchronously, then call `vi.unstubAllGlobals()` in a `finally`, before any `await`.
- **Rationale**: Vitest needs `process` itself. Removing it only for one synchronous call keeps the worker stable and still makes the bare `process` reference throw `ReferenceError` inside `isDev`.
- **Alternatives considered**: A separate `edge-runtime`/browser test environment. That is heavier, and it still needs the global to be absent rather than replaced.

## R8: Production removal of warnings (spec Risks)

- **Decision**: The documented call-site pattern is `if (isDev()) warnOnce(id, "[Tag] …")`. `warnOnce` also checks `isDev()` internally, as defence in depth. Production-build verification is optional: quickstart scenario 6 runs it as a hosted-CI check when a consumer bundle exists.
- **Rationale**: Once `process.env.NODE_ENV` is replaced, `isDev()` returns a literal. Rollup and esbuild can then drop the call-site branch and its string through constant folding and inlining across modules, but how well that works depends on the bundler. The internal guard means correctness never depends on dead-code removal. Only bundle size does.
- **Alternatives considered**: Exporting a constant `__DEV__` instead of a function. It removes code more reliably, but it conflicts with the spec's `isDev()` signature and makes test toggling harder.
