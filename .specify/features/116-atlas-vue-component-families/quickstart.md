# Quickstart: validating the family contract

> **Where to run**: Run these commands only on GitHub-hosted Actions runners, in the
> `quality` job of `.github/workflows/ci.yml` (G-1). Don't run them on agent compute,
> a VM, or the shared cluster. The commands below are the steps that job runs. To
> validate a change, open or update the PR and read the job log.

## Prerequisites

- The blocking items in [plan.md](plan.md) are resolved: the owner has confirmed the
  legacy baseline, and `PrimitiveProps`, `warnOnce` and `AtlasMessages` exist in their
  modules.
- `package-lock.json` is updated, with `jsdom`, `axe-core` and `postcss` pinned in
  `packages/libs/atlas-vue/package.json`.
- `ci.yml` `quality` runs `npm run check:families -w atlas-vue`.

## Scenarios

### 1. Import boundaries (AC-116-1)

```sh
npm run test:lint-rules     # runs eslint-rules/domain-imports.test.js
npm run lint
```

**Expected**: all [domain-imports cases](contracts/domain-imports.md#test-cases-eslint-rulesdomain-importstestjs-ac-116-1)
pass, and `npm run lint` reports no `atlas/domain-imports` errors on `main`.
`eslint.config.js` no longer contains `atlasFamilies`.

### 2. Untranslated strings (AC-116-2)

```sh
npm run test:lint-rules     # runs eslint-rules/i18n-exempt.test.js
```

**Expected**: a bare template string fails. The same line with
`i18n-exempt: <reason>` passes. A directive with no reason fails. See the
[i18n cases](contracts/i18n-lint.md#test-cases-eslint-rulesi18n-exempttestjs).

### 3. Literal colours (AC-116-3)

```sh
npm run check:families -w atlas-vue
```

**Expected**: the `node --test` fixtures for `#fff`, `oklch(…)` and `red` report
`stylesheet` failures, and the `var(--atlas-*)` fixture passes. The real tree exits `0`.

### 4. Family layout (AC-116-4)

The same command as scenario 3.

**Expected**: the fixtures with no `index.ts`, a stylesheet outside the layer, or no
`expectAccessible` call each fail. On the real tree, every non-baseline family passes,
and the baseline contains no stale entries.

### 5. Accessibility per documented state (R-116-8)

```sh
npm test -w atlas-vue
```

**Expected**: each family's `tests/*.test.ts`, running in the jsdom environment, mounts
every documented state and calls `expectAccessible`, with no WCAG 2.2 A/AA violations.
Keyboard and focus tests pass.

### 6. Adding a family touches only three places (R-116-12)

Add a throwaway `src/components/Example/` that conforms to
[family-layout](contracts/family-layout.md). Then add one export line and one `@import`
line, and push to a draft PR.

**Expected**:

- `git diff --stat` lists only `src/components/Example/**`,
  `src/components/index.ts` and `src/styles/atlas-vue.css`.
- `lint`, `check:families` and `test` all pass.
- Removing the `@import` line makes `check:families` fail with `registration`.

Close the draft PR without merging it.

### 7. Regression gates are unchanged

```sh
npm run typecheck && npm run build && npm run lint:package -w atlas-vue
npm test -w atlas-vue -- src/tests/builder/bundleSize.test.ts src/tests/flags/bundleSize.test.ts
```

**Expected**: everything passes and the fixed size caps hold. If a cap is exceeded,
report the exact bytes to the owner and never raise the cap yourself.
