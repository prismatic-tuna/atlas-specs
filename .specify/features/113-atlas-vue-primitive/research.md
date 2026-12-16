# Research: atlas-vue Primitive

Phase 0 for [plan.md](./plan.md). The sources were the approved spec (its Stack
field and Design section), the constitution, the root and package repository policy
files, and the files that exist today under
`packages/libs/atlas-vue/src/components/Primitive/`. No builds, tests, git or
network commands were run.

## R1: TypeScript version (Stack says "TypeScript 7")

- **Decision**: Build and typecheck with the TypeScript version pinned in the
  repository (`typescript` 5.9.3 in `package-lock.json`). This plan does not
  upgrade TypeScript.
- **Rationale**: G-7 requires pinned tool versions, and G-8 limits a spec to one
  concern. A compiler upgrade affects the whole monorepo, and `vue-tsc`
  compatibility for it is a toolchain question. Nothing in R-113-1 to R-113-7
  needs TS 7 features: `AsTag`'s `({} & string)` autocompletion trick and
  `interface PrimitiveProps` both work on 5.9.
- **Alternatives considered**: Bumping TypeScript in this PR was rejected
  because it mixes concerns and could break `vue-tsc` and every other workspace.
  Blocking the plan until TS 7 lands was rejected because the work does not
  depend on it.
- **Follow-up**: The spec-index owner should check that the Stack field matches
  the toolchain spec. This plan does not edit the spec.

## R2: SFCs (`Primitive.vue`, `Slot.vue`) vs the existing render-function `.ts` files

- **Decision**: Follow the Design tree.
  - `Primitive.vue` uses `<script setup lang="ts">` with
    `defineOptions({ name: "AtlasPrimitive", inheritAttrs: false })` and a
    template. The template renders `AtlasSlot` when `asChild` is set, a
    childless `<component :is>` for void tags, and otherwise
    `<component :is="as" v-bind="$attrs"><slot /></component>`.
  - `Slot.vue` is an SFC with a plain `<script lang="ts">` block that exports
    `defineComponent({ name: "AtlasPrimitiveSlot", inheritAttrs: false, setup })`
    and returns a render function, with no `<template>`. Cloning a vnode with
    `cloneVNode` cannot be written in a template.
  - `index.ts` re-exports the default exports under the spec's names
    (`AtlasPrimitive`, `AtlasSlot`).
- **Rationale**: The approved spec's Delivers and Design name `.vue` files. Using
  a render function only where a template cannot express the logic keeps the
  code minimal. The component name `AtlasPrimitiveSlot` must stay, because the
  R-113-3 warning text uses it as its prefix.
- **Alternatives considered**: Keeping `Primitive.ts`/`Slot.ts` was rejected
  because it differs from the approved Design. Writing `Slot.vue` with a
  template was rejected because a template cannot clone a vnode with merged
  props.
- **Risk**: SFC compiler output can change the bundle bytes. The bundle-size
  tests in hosted CI decide. If a cap is exceeded, the exact bytes go to the
  owner, and caps are never raised.

## R3: Where `PrimitiveProps`, `AsTag` and `primitiveProps` live

- **Decision**: Move the definitions from `src/types/primitive.ts` to
  `src/components/Primitive/types.ts` and export them from
  `@atlas-vue/primitive`. Keep `src/types/primitive.ts` as a type and value
  re-export so the existing importers (`src/types/link.ts`, `navigation.ts`,
  `avatar.ts`, `radio-group.ts` and others) and `src/types/index.ts` keep
  working unchanged.
- **Rationale**: R-113-7 forbids the Primitive from importing any other module,
  and today `Primitive.ts` imports `primitiveProps` from `@atlas-vue/types`. G-6
  wants one owner, so the Primitive owns the contract and `types` only
  re-exports it.
- **Open check for implementation**: `eslint.config.js` may not allow
  `src/types/**` to import `@atlas-vue/primitive`. If lint rejects the
  re-export, point the type-only importers at `@atlas-vue/primitive` directly
  instead of adding a lint exception. Either way, the Primitive folder imports
  nothing from `src/types`.
- **Alternatives considered**: Keeping the types in `src/types` and allowing the
  Primitive to import them was rejected because it violates R-113-7. Duplicating
  the types was rejected because it violates G-6.

## R4: Test location (spec Design shows `Primitive/tests/`)

- **Decision**: Put the tests in
  `packages/libs/atlas-vue/src/tests/components/Primitive/` and move the
  existing `src/tests/components/mergeSlotProps.test.ts` there too.
- **Rationale**: `vitest.config.ts` includes only `src/tests/**/*.test.ts`, and
  the package rule says "put tests in `src/tests`". Tests placed in
  `src/components/Primitive/tests/` would silently never run, which would leave
  every acceptance criterion unchecked. AC-113-1 only requires "component tests
  in `packages/libs/atlas-vue/`", and this location meets that.
- **Alternatives considered**: Widening the Vitest include to cover component
  folders was rejected because it changes behaviour for the whole package,
  which is out of scope.

## R5: Lint enforcement of R-113-7 (AC-113-5)

- **Decision**: Add a Primitive-only `no-restricted-imports` and
  `atlas-dynamic/imports` config for `src/components/Primitive/**/*.{vue,ts}`.
  It allows only:
  - `vue`
  - `ts-pattern`
  - `@atlas-vue/utils`
  - relative `./` files in the same folder

  Every other `@atlas-vue/*` import is rejected, as are other bare packages such
  as `class-variance-authority`, `clsx` and `vue-router`, and `.css` and locale
  imports. Add negative and positive cases to
  `eslint-rules/domain-imports.test.js`.

- **Rationale**: The current Primitive block reuses `atlasComponentImports`,
  which allows `@atlas-vue/composables`, `types`, `locale`,
  `components/Icons` and `components/Link`. That is broader than R-113-7, so
  AC-113-5 would fail today.
- **Alternatives considered**: Relying on review alone was rejected because
  AC-113-5 requires a lint failure.

## R6: AtlasSlot child counting and the "warns once" wording

- **Decision**: Flatten fragments, then drop comments, `null`, `undefined` and
  booleans. Clone only when exactly one node remains and it is not a Text
  node. Every other result renders unchanged: zero nodes, text only, two or
  more nodes, or an element together with text. In development
  (`isDev()`), the slot calls `console.warn("[AtlasPrimitiveSlot] asChild needs
one element.")` once per render, and only when `attrs` is non-empty. The
  tests check that one mount produces exactly one warning, that production
  produces no warning, and that no warning appears when there are no attributes.
- **Rationale**: This matches R-113-3 and the existing `Slot.ts`. AC-113-2's
  "warns once" is read as one warning per render, with no extra warnings. A
  module-level "warn only once ever" guard would hide later misuse and is not
  required.
- **Alternatives considered**: A global once-only flag was rejected because of
  hidden state between tests and components.

## R7: `mergeSlotProps` semantics

- **Decision**: Keep the current approach. `vue`'s `mergeProps` merges `class`
  and `style` and lets the child's other attributes win. For an `on[A-Z]*` key
  that both sides provide, the result is `[...childHandlers, capture,
...parentHandlers wrapped]`. The wrapped parent handlers are skipped when the
  event was `defaultPrevented` after the child handlers ran. The child's `ref` is
  removed before merging and reapplied by `cloneVNode`.
- **Rationale**: This meets R-113-4 and D-113-1. The existing test also proves
  that a parent listener calling `preventDefault()` does not skip its sibling
  parent listeners.
- **Tests to add (AC-113-3 and the Risk row)**:
  - the child runs before the parent
  - the child calls `preventDefault()` and the parent is skipped
  - the child does not prevent and the parent runs exactly once
  - only the parent handles the event, so it runs once
  - only the child handles the event, so it runs once
  - array handlers on either side
  - non-Event payloads (for example, a component `update:` emit) still reach
    both handlers

## R8: `usePrimitiveElement` return shape

- **Decision**: Return `primitiveElement` (the ref to bind) and
  `reactiveElement` (a `ComputedRef<HTMLElement | undefined>`), as R-113-5
  requires. The existing additive `getCurrentElement()` also stays, because
  existing components may use it and removing it is outside this spec.
- **Rationale**: Adding a member does not break the requirement. Removing it
  could break consumers.
- **Limits**: `MAX_DEPTH = 50` limits component nesting and `MAX_STEPS = 1000`
  limits the scan of fragment siblings (D-113-2). When a limit is reached, the
  function returns `undefined` rather than guessing (G-3).

## R9: Where checks run (G-1 vs the package repository policy)

- **Decision**: All validation happens in the GitHub-hosted `ci.yml` job on the
  PR. That job runs `npm ci`, `lint`, `test:lint-rules`, `format:check`,
  `typecheck`, `build`, `lint:package -w atlas-vue` and `npm test`, which
  includes the atlas-vue bundle-size tests. If hosted Actions is unavailable,
  the work is queued or escalated, with no fallback to local, the
  `atlas-sandbox` VM or GKE.
- **Rationale**: The constitution (G-1, Atlas Execution) and the root
  repository policy take precedence over the package guide's "CI is currently
  disabled; these local checks are the gate". The `ci.yml` job that runs these
  checks is active for `pull_request`. Only the `data-contracts` job is paused.
- **Note**: The package guide asks for local check results and a head SHA in
  the PR body. Record the hosted run URL and its head SHA instead.

## R10: jsdom for component tests

- **Decision**: Add `jsdom` as an `atlas-vue` devDependency at the version
  already in the lockfile (27.4.0, satisfying the spec's jsdom 27). Opt in per
  file with `// @vitest-environment jsdom`. The package default stays `node`.
- **Rationale**: Today atlas-vue does not declare jsdom, so relying on it being
  installed by another workspace (hoisting) would be fragile. A per-file opt-in
  keeps the other tests unchanged.
- **Alternatives considered**: Switching the whole package to jsdom was rejected
  because it is a wider change. `happy-dom` was rejected because the spec names
  jsdom.

All Technical Context unknowns are resolved. No NEEDS CLARIFICATION remains.
