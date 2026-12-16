# atlas-vue agent guide

Use this guide when changing the standalone Vue component library.

## Contents

- [Build and test](#build-and-test)
- [Where the docs live](#where-the-docs-live)
- [Core beliefs](#core-beliefs)
- [Pointers](#pointers)
- [Before you open a PR](#before-you-open-a-pr)
- [After opening the PR](#after-opening-the-pr)
- [Worked example: add a component part](#worked-example-add-a-component-part)

## Build and test

Run these from the repository root on the final PR head:

```sh
npm ci
npm run lint
npm run format:check
npm run test:lint-rules
npm run typecheck -w atlas-vue
npm run build -w atlas-vue
npm test -w atlas-vue
npm test -w atlas-vue -- src/tests/builder/bundleSize.test.ts src/tests/flags/bundleSize.test.ts
npm run lint:package -w atlas-vue
npm test -w @atlas/storybook-vue
```

The last command runs the Storybook stories in headless Chromium and needs
Playwright's Chromium browser and system libraries. CI is currently disabled;
these local checks are the gate. Include every result and the tested head SHA
in the PR body, including failures or unavailable prerequisites.

## Where the docs live

- Component families: [docs/components](../../../docs/components), e.g.
  [Button.md](../../../docs/components/Button.md).
- [Feature flags](../../../docs/feature-flags.md),
  [builders](../../../docs/builders.md),
  [state management](../../../docs/state-management.md), and
  [i18n](../../../docs/i18n.md).
- Update the relevant documentation in the same PR as every behavior or API
  change (GUIDE 11; D58).

## Core beliefs

- Keep the library lightweight and standalone. Adopt Reka UI concepts, but
  never vendor, copy, or wrap Reka UI (GUIDE 1.0).
- Parts must not know another family's internals, their own rendered tag, or
  the public barrel; lint enforces the boundaries (GUIDE 1.0).
- Do not import via `../`; use `@atlas-vue/...` aliases (GUIDE 1.1,
  `eslint-rules/domain-imports.test.js`).
- Follow Tailwind concepts: CSS-variable theme tokens, utility-first
  composition, paired font-size and line-height scales, and data/state
  variants (STYLE).
- Runtime dependencies are Vue, class-variance-authority and clsx, plus
  ts-pattern as house style. Never remove ts-pattern (D7, D8).
- Size caps are fixed; only Tuan changes them (D59). Measure unminified bytes
  and gzip level 9, without a build-only minify step. Caps are raw / gzip:
  - Builder plus exclusive chunks: 27,860 / 10,690 bytes.
  - No-array consumer, one field: 56,990 / 17,110 bytes.
  - No-array consumer, nine fields: 57,380 / 17,200 bytes.
  - Unleash: 1,010 / 605 bytes; Flagsmith: 1,360 / 770 bytes (D62).
- If a size test exceeds a cap, bring the exact bytes to the owner; never
  raise a cap yourself (D59 amendment, 2026-12-01).
- Form-array row keys derive from rendered values: immutable `rowKey`, else
  object identity, else array-scoped index. Never predict operations. Retained
  row actions resolve at run time; stale actions do nothing (D111,
  FORM-ARRAY-KEYS).
- Add JSDoc to every public export, avoid `any`, and put tests in `src/tests`
  (`eslint-rules/exported-jsdoc.js`).
- CodeRabbit's automatic review of the current head must finish; fix or answer
  every finding. Do not post commands to trigger its review (Tuan's review
  rule, 2026-11-29; no manual triggers since 2026-12-01).

## Pointers

Capy Drive, project location: `architecture/DECISIONS.md`,
`architecture/GUIDE.md`, `architecture/STYLE.md`, and
`specs/FORM-ARRAY-KEYS.md`.

## Before you open a PR

- Run the local checks above on the final head.
- Record their results and the head SHA in the PR body.
- Update documentation alongside behavior and API changes.
- Run both builder and flags size tests; never raise caps yourself.
- Check JSDoc on public exports and avoid `any`.
- Check imports use aliases rather than `../`.

## After opening the PR

- Wait for automatic CodeRabbit review of the current head and address every
  finding before the review gate is complete.

## Worked example: add a component part

1. Add a part to `src/components/Dialog/`, alongside `DialogTrigger.vue`.
2. Use `@atlas-vue/...` aliases for cross-domain imports and document public
   exports with JSDoc.
3. Add coverage under `src/tests/components/`, then update
   [Dialog.md](../../../docs/components/Dialog.md) in the same PR.
4. Run the builder and flags size-test command above as well as the other gates.
