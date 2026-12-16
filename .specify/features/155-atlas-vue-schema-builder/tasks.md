---
description: "Task list for the atlas-vue schema builder (SPEC-155)"
---

# Tasks: atlas-vue schema builder

**Input**: Design documents from `.specify/features/155-atlas-vue-schema-builder/`

**Prerequisites**: plan.md, spec.md (symlink to the approved spec, read-only), research.md, data-model.md, contracts/, quickstart.md

**Tests**: Included. The spec's acceptance criteria (AC-155-1 to AC-155-8) are defined as unit, component, type, server-render and size tests, so each story writes its tests first.

**Where checks run**: Every test, typecheck, build and size check runs on **GitHub-hosted Actions** only (constitution G-1, repository repository policy). Do not run them on local compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate. A green run does not authorise a merge or deploy.

**Organization**: The spec has no explicit user-story sections. The stories below are derived from its Goals and requirements, in this priority order:

| Story                                         | Priority | Derived from                                                           | Acceptance criteria                        |
| --------------------------------------------- | -------- | ---------------------------------------------------------------------- | ------------------------------------------ |
| US1 Render a registered component tree safely | P1       | Goal 1, Goal 3; R-155-1, 2, 3, 7, 8 (props), 9 (render bounds), 10, 12 | AC-155-1, AC-155-4 (render path), AC-155-5 |
| US2 Bind state and actions                    | P2       | Goal 2; R-155-4, R-155-5                                               | AC-155-2                                   |
| US3 Show nodes conditionally                  | P3       | R-155-6, R-155-8 (function `if`), R-155-9 (condition bounds)           | AC-155-3                                   |
| US4 Typed schema authoring                    | P4       | R-155-11                                                               | AC-155-6                                   |

AC-155-7 (server render) and AC-155-8 (size) are cross-cutting and sit in the final phase.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: Which user story this task belongs to (US1–US4)
- Field citations such as `data-model.md` `BuilderNode.type` point at the canonical rule; the task does not restate it.

## Path Conventions

- Package root: `packages/libs/atlas-vue/`. Source: `packages/libs/atlas-vue/src/builder/` and `packages/libs/atlas-vue/src/registry/` (spec Design, plan Project Structure).
- Test files are listed next to their source (`*.test.ts`). T001 confirms the package's convention; if it uses a separate test directory, put each test file at the equivalent path there.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create the files and wire the new entry and alias into the existing `atlas-vue` package. No new runtime dependency (plan Technical Context, G-7).

- [ ] T001 Read `packages/libs/atlas-vue/package.json` and the package's Vitest config to confirm the test file location convention, the DOM test environment, and the `test` and `typecheck` scripts; apply that convention to every test path in this file (read-only inspection, no commands run)
- [ ] T002 Create empty modules `packages/libs/atlas-vue/src/builder/index.ts`, `AtlasBuilder.ts`, `define.ts`, `render.ts`, `condition.ts`, `policy.ts`, `path.ts` and `packages/libs/atlas-vue/src/registry/index.ts`, matching the spec's Design file list exactly
- [ ] T003 Add the public entry `atlas-vue/builder` → `src/builder/index.ts` to the `exports` map in `packages/libs/atlas-vue/package.json` and to the package's existing Vite 8 multi-entry build config, keeping `vue` external (peer)
- [ ] T004 [P] Add the internal alias `@atlas-vue/registry` → `src/registry/index.ts` in the package's tsconfig `paths` and in its Vite/Vitest alias config under `packages/libs/atlas-vue/`; do not add it to the `package.json` `exports` map (contracts/public-api.md: internal)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Pure modules and shared types that every story uses: paths, the prop security policy, own-key lookup, the registry, and the public type declarations.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete. The policy is foundational because the spec requires it "in every mode", so no rendering may ship without it.

### Tests (write first, expect them to fail)

- [ ] T005 [P] Write unit tests for paths in `packages/libs/atlas-vue/src/builder/path.test.ts`: parsing of non-empty dot segments, own-property `get` (inherited names read as `undefined`), numeric segments indexing arrays, immutable `set` (new root; every container on the path copied; off-path siblings reference-equal and unmutated; missing intermediates become `{}`), and rejection of any `__proto__` / `prototype` / `constructor` segment (`get` → `undefined`, `set` → same root, one dev warning per path) per `data-model.md` Path and Diagnostics, research R5
- [ ] T006 [P] Write table-driven unit tests for the prop policy in `packages/libs/atlas-vue/src/builder/policy.test.ts`: every row of `contracts/security-policy.md` in both modes (identifier rule, blocked names in any case, `on`/`ref` prefixes in any case, each URL prop with `javascript:`, `data:`, `vbscript:`, non-string, relative `/docs`, protocol-relative, `http`, `https`, `mailto`, `tel`; kept URLs passed through unchanged), untrusted extras (`as`, `asChild`, `style`, function values) dropped only when `untrusted` is true, and own-key lookup returning `undefined` for `__proto__`, `constructor`, `toString`
- [ ] T007 [P] Write unit tests for the registry in `packages/libs/atlas-vue/src/registry/index.test.ts`: `installBuilder` makes an app registry visible to `useBuilderRegistry().app`, `provideAtlasBuilder` makes the nearest provided registry visible as `.provided`, a nested provider shadows an outer one, and neither function accepts a trust setting (research R11, R13)

### Implementation

- [ ] T008 [P] Declare the public types in `packages/libs/atlas-vue/src/builder/define.ts` (types only, no runtime code): `BuilderNode` per `data-model.md` `BuilderNode.type`, `BuilderNode.key`, `BuilderNode.props`, `BuilderNode.children`, `BuilderNode.slots`, `BuilderNode.if`, `BuilderNode.bind`, `BuilderNode.on`; `Condition` as the one-key tagged union per `data-model.md` `Condition.eq`/`ne`, `Condition.gt`/`gte`/`lt`/`lte`, `Condition.in`, `Condition.filled`/`empty`, `Condition.all`/`any`, `Condition.not` and `contracts/schema-format.md`; `BuilderActions` and its context per `data-model.md` `ActionContext.state`, `ActionContext.update`, `ActionContext.args`, `ActionContext.node`
- [ ] T009 [P] Implement `parsePath`, `getPath` and `setPath` in `packages/libs/atlas-vue/src/builder/path.ts` per `data-model.md` Path and research R5; warn once per rejected path with `warnOnce` gated by `isDev` from `@atlas-vue/utils` (`data-model.md` Diagnostics, "Rejected path")
- [ ] T010 [P] Implement the prop policy in `packages/libs/atlas-vue/src/builder/policy.ts` per `contracts/security-policy.md` and the rule order in research R4, applied to `data-model.md` `BuilderNode.props` with the mode from `data-model.md` `Mode.untrusted`. Export `filterProps(props, { untrusted })`, `isPlainIdentifier(name)` / `isAllowedName(name)` (reused for model and event names in US2) and `getOwn(map, key)` (`Object.hasOwn` + `typeof key === "string"` guard, reused for registry, action and slot lookups). Task-specific narrowing: include `xlink:href` in the URL-prop list for contract fidelity even though the identifier rule drops it first; resolve URLs against the fixed base `https://atlas.invalid/`, never `window`/`location` (R-155-12)
- [ ] T011 [P] Implement `installBuilder(app, components)`, `provideAtlasBuilder({ components })` and `useBuilderRegistry()` with private `InjectionKey`s in `packages/libs/atlas-vue/src/registry/index.ts` per `data-model.md` Registry and research R13; no trust option

**Checkpoint**: `path`, `policy` and registry tests pass on hosted CI; user stories can begin.

---

## Phase 3: User Story 1 - Render a registered component tree safely (Priority: P1) 🎯 MVP

**Goal**: `<AtlasBuilder :schema :components>` renders a static schema (one node or an array) through the registry, with fallback and `#node-<key>` slots, the prop policy in every mode, untrusted mode by default, and render traversal bounds.

**Independent Test**: Mount `AtlasBuilder` with a static schema (no `bind`, `on` or object `if`) and verify quickstart scenario 2 (resolution, `allow`, prototype keys → fallback, one warning), the policy rows on rendered props (scenario 5, first bullet), the default-untrusted `style`/function-prop stripping, and scenario 6 (40-level chain → 32 levels; 2,500 siblings → 2,000; one warning each).

### Tests for User Story 1 (write first) ⚠️

- [ ] T012 [P] [US1] Write planner unit tests in `packages/libs/atlas-vue/src/builder/render.test.ts`: single node vs array schema; string children → `text` entries; named slots via own keys only; non-object entries skipped; resolution order `allow` → `components` → provided → app, with a disallowed key treated as unknown; `type` of `__proto__` / `constructor` / `toString` → `fallback` entry; boolean `if`; an object or function `if` is not rendered yet (fail closed until US3); `vnodeKey` = `node.key` or the index path (e.g. `"0.2.1"`); a `key` inside `props` dropped; 40-level chain plans 32 levels and 2,500 siblings plan 2,000, each warning once; children of skipped / unknown / `if:false` nodes neither traversed nor counted; identical inputs give deep-equal plans
- [ ] T013 [P] [US1] Write component tests in `packages/libs/atlas-vue/src/builder/AtlasBuilder.test.ts`: the same key in `components`, `provideAtlasBuilder` and `installBuilder` resolves to `components`; `allow: ["Button"]` skips `Content` and `#fallback` receives `{ node }`; prototype keys render the fallback and the dev warning fires once; `#node-<key>` replaces the keyed node and its `children()` renders the planned children; with no `untrusted` prop, `style` and function-valued props are dropped; with `:untrusted="false"`, `style` is kept; `href: "javascript:alert(1)"` is dropped and `href: "/docs"` kept

### Implementation for User Story 1

- [ ] T014 [US1] Implement the pure planner `planSchema(schema, ctx)` in `packages/libs/atlas-vue/src/builder/render.ts` producing `PlannedNode` per `data-model.md` `PlannedNode.kind`, `PlannedNode.vnodeKey`, `PlannedNode.component`, `PlannedNode.props`, `PlannedNode.children` / `PlannedNode.slots`, `PlannedNode.source`; consume `data-model.md` `BuilderNode.type` (resolution per research R3 via `getOwn`), `BuilderNode.key`, `BuilderNode.props` (through `filterProps`), `BuilderNode.children`, `BuilderNode.slots`, and `BuilderNode.if` (task-specific narrowing for US1: only boolean `if` is evaluated; any other `if` plans nothing until T024); enforce render bounds per research R9 and warn once per bound (`data-model.md` Diagnostics, "Bound reached"; "Unknown key" keyed by `type`). No time, random values or `window` (R-155-12). Depends on T008–T011
- [ ] T015 [US1] Implement `AtlasBuilder` in `packages/libs/atlas-vue/src/builder/AtlasBuilder.ts` as `defineComponent` with a `setup` render function (research R2): props `schema`, `components`, `allow`, `untrusted` (default per `data-model.md` `Mode.untrusted`); read registries via `useBuilderRegistry()`; convert the plan to VNodes with `h()` (text, default and named slots as slot functions, VNode keys from `vnodeKey`); render `#fallback({ node })` for fallback entries; look up `node-<key>` slots with `getOwn` and call them with `{ node, children }` (US2 adds `state` and `update`). Depends on T014
- [ ] T016 [US1] Export `AtlasBuilder`, `provideAtlasBuilder` (re-exported from `@atlas-vue/registry`) and the types `BuilderNode`, `Condition`, `BuilderActions` from `packages/libs/atlas-vue/src/builder/index.ts`; do not export `installBuilder` or `useBuilderRegistry` (contracts/public-api.md)

**Checkpoint**: US1 is a working, safe, bounded static renderer, testable on its own.

---

## Phase 4: User Story 2 - Bind state and actions (Priority: P2)

**Goal**: `v-model:state` / `defaultState`, `bind` by path with immutable updates, and `on` events calling named app actions.

**Independent Test**: Quickstart scenarios 1 and 3: the spec's Usage example toggles `detailsOpen` through a new state object and the `close` action; `bind: "form.name"` reads and writes with the original state and its siblings reference-equal; `on: { click: "missing" }` and `on: { click: "constructor" }` do nothing (the first warns once).

### Tests for User Story 2 (write first) ⚠️

- [ ] T017 [P] [US2] Add planner tests for bindings and listeners to `packages/libs/atlas-vue/src/builder/render.test.ts`: `bind: "a.b"` adds `modelValue` + `onUpdate:modelValue`; `bind: { open: "a.b" }` adds `open` + `onUpdate:open`; model names failing the policy name rules are ignored; a rejected path is ignored and warns once; a bound value overrides a static prop of the same name; `on: { click: "save" }` adds `onClick` after the policy filter (so it is not stripped); a non-identifier event name is ignored
- [ ] T018 [P] [US2] Add component tests to `packages/libs/atlas-vue/src/builder/AtlasBuilder.test.ts`: the spec Usage example end to end (quickstart scenario 1); controlled mode emits `update:state` with a new root and never stores it; uncontrolled mode seeds once from `defaultState` (or `{}`), replaces its state and emits `update:state`; switching modes after mount warns once; actions receive `{ state, update, args, node }` with `args` = event arguments; unknown action → no-op + one warning; `"constructor"` / `"toString"` actions → no-op; `#node-<key>` slot receives `state` and a working `update`

### Implementation for User Story 2

- [ ] T019 [US2] Extend the planner in `packages/libs/atlas-vue/src/builder/render.ts` for `data-model.md` `BuilderNode.bind` and `BuilderNode.on` per research R6 and R7: add bound values and `onUpdate:*` / `on<Event>` listeners to `data-model.md` `PlannedNode.props` **after** `filterProps`; validate model and event names with `isAllowedName`; take `state`, `update` and `invokeAction` from the planner context so the planner stays pure
- [ ] T020 [US2] Extend `packages/libs/atlas-vue/src/builder/AtlasBuilder.ts` with props `state`, `defaultState`, `actions` and emit `update:state`; implement controlled and uncontrolled modes per `data-model.md` BuilderState (internal `shallowRef` for uncontrolled; one dev warning on mode switch); implement `update(path, value)` with `setPath`; look up actions with `getOwn` + `typeof === "function"` and call them with the context per `data-model.md` `ActionContext.state`, `ActionContext.update`, `ActionContext.args`, `ActionContext.node`; warn once per unknown action name (`data-model.md` Diagnostics, "Unknown action"); pass `state` and `update` to `#node-<key>` slots. Depends on T019

**Checkpoint**: US1 and US2 both pass; the Usage example works end to end.

---

## Phase 5: User Story 3 - Show nodes conditionally (Priority: P3)

**Goal**: `if` accepts a boolean, the JSON condition language, or (trusted only) a function; bad or over-bound conditions fail closed; `evaluateCondition` is public.

**Independent Test**: Quickstart scenario 4 (table-driven operator test including `{ not: { eq: [] } }` → false, `{ gt: ["s", 1] }` with string `s` → false, 17 levels → false, 2,001 terms → false) and the scenario 5 check that a function `if` is false when `untrusted` is not passed.

### Tests for User Story 3 (write first) ⚠️

- [ ] T021 [P] [US3] Write table-driven unit tests in `packages/libs/atlas-vue/src/builder/condition.test.ts` against `evaluateCondition`: every operator in `contracts/schema-format.md`; `eq`/`ne` on primitives with `===` (NaN never equal, non-primitive operand → false); `in` membership; ordered comparisons false unless both sides are finite numbers; `filled`/`empty` on `null`, `undefined`, `""`, `[]`, `{}`; `all([])` true, `any([])` false; malformed input (two keys, unknown operator, wrong arity, rejected path) → false, including under `not`; depth 17 → false; 2,001 terms → false; function condition false by default, called with `state` under `{ untrusted: false }`, renders only on `=== true`, and a throw → false
- [ ] T022 [P] [US3] Add component tests to `packages/libs/atlas-vue/src/builder/AtlasBuilder.test.ts`: a JSON condition shows and hides a node as state changes; a function `if` with no `untrusted` prop hides the node; with `:untrusted="false"` it is evaluated; children of an `if:false` node are not counted toward the render bound

### Implementation for User Story 3

- [ ] T023 [P] [US3] Implement the tri-state evaluator (`true` / `false` / `invalid`) and the public `evaluateCondition(cond, state, { untrusted = true } = {})` in `packages/libs/atlas-vue/src/builder/condition.ts` per `data-model.md` `Condition.eq`/`ne`, `Condition.gt`/`gte`/`lt`/`lte`, `Condition.in`, `Condition.filled`/`empty`, `Condition.all`/`any`, `Condition.not`, research R8 and `contracts/schema-format.md`; read paths with `getPath` (a rejected path → `invalid`); enforce depth and term bounds; map `invalid` to `false` at the top level only
- [ ] T024 [US3] Replace the US1 fail-closed placeholder for non-boolean `if` in `packages/libs/atlas-vue/src/builder/render.ts` with `evaluateCondition`, passing the mode, per `data-model.md` `BuilderNode.if` and `Mode.untrusted`. Depends on T023
- [ ] T025 [US3] Export `evaluateCondition` from `packages/libs/atlas-vue/src/builder/index.ts`

**Checkpoint**: US1–US3 pass; conditions fail closed in every case listed above.

---

## Phase 6: User Story 4 - Typed schema authoring (Priority: P4)

**Goal**: `defineRegistry` and `defineSchema` are runtime identity functions that type-check node `type` and `props` against the registry.

**Independent Test**: Quickstart scenario 7: `defineSchema(registry, [{ type: "Button", props: { disabled: "yes" } }])` carries `// @ts-expect-error` and the typecheck step passes on hosted CI.

### Tests for User Story 4 (write first) ⚠️

- [ ] T026 [P] [US4] Write type tests in `packages/libs/atlas-vue/src/builder/define.typetest.ts` (a `.ts` file included by `npm run typecheck`, excluded from the build): the spec Usage example compiles; `@ts-expect-error` on a wrong prop type (`disabled: "yes"`), on an unregistered `type`, and on a wrong-typed prop inside nested `children` and `slots`; `defineRegistry` returns the exact input type
- [ ] T027 [P] [US4] Write runtime tests in `packages/libs/atlas-vue/src/builder/define.test.ts`: `defineRegistry` and `defineSchema` return the same reference they receive and never throw on invalid input (no runtime validation, R-155-11)

### Implementation for User Story 4

- [ ] T028 [US4] Implement `defineRegistry`, `defineSchema`, `SchemaFor<R>` and `PropsOf<C>` in `packages/libs/atlas-vue/src/builder/define.ts` per research R12 and `contracts/public-api.md`, typing `type` and `props` per `data-model.md` `BuilderNode.type` and `BuilderNode.props`; keep `SchemaFor` one level generic per node with no tuple recursion (TypeScript 7 instantiation risk); no runtime checks
- [ ] T029 [US4] Export `defineRegistry` and `defineSchema` from `packages/libs/atlas-vue/src/builder/index.ts`

**Checkpoint**: All four stories pass on hosted CI.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Server rendering, size budget, public-surface lock, docs and the full quickstart run.

- [ ] T030 [P] Write the server-render hydration test in `packages/libs/atlas-vue/src/builder/AtlasBuilder.ssr.test.ts` (AC-155-7, R-155-12): render the Usage example plus keyed, unkeyed, slotted and conditional nodes with `vue/server-renderer`, hydrate with `createSSRApp` in the DOM environment, and assert no hydration mismatch warning is logged
- [ ] T031 [P] Write an export-surface test in `packages/libs/atlas-vue/src/builder/index.test.ts` asserting `atlas-vue/builder` exports exactly `AtlasBuilder`, `defineRegistry`, `defineSchema`, `provideAtlasBuilder`, `evaluateCondition` as values, and not `installBuilder` or `useBuilderRegistry` (contracts/public-api.md)
- [ ] T032 Make sure `*.test.ts` and `define.typetest.ts` are covered by the package's test/typecheck configs and excluded from the published build, in the package's tsconfig and Vite build config under `packages/libs/atlas-vue/`
- [ ] T033 [P] Document the builder in the `atlas-vue` package docs under `packages/libs/atlas-vue/` (existing docs location): schema and condition format, actions, `evaluateCondition`, and the plan's required statements — register only components that escape their content; `aria-*`, `data-*` and kebab-case props are always dropped (research R4); trusted mode requires `:untrusted="false"` (research R11)
- [ ] T034 After the first hosted-Actions build measures the minified+gzipped size of `atlas-vue/builder` (excluding `vue`), set its per-entry budget to that measurement plus at most 10 % in the package's existing budget config under `packages/libs/atlas-vue/`, and call out the value for reviewer approval in the PR (research R1, AC-155-8)
- [ ] T035 Validate every scenario in `.specify/features/155-atlas-vue-schema-builder/quickstart.md` through the package's CI on GitHub-hosted Actions (`npm run test`, `npm run typecheck`, build + size test in `packages/libs/atlas-vue/`); if hosted Actions is unavailable, queue or escalate; keep all review and merge gates — a green run grants no merge authority

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies. T002 before T003/T004.
- **Foundational (Phase 2)**: Depends on Setup. Blocks all stories.
- **US1 (Phase 3)**: Depends on Foundational. It creates `render.ts` and `AtlasBuilder.ts`, which later stories extend.
- **US2 (Phase 4)** and **US3 (Phase 5)**: Depend on US1. They can be built in parallel except where they touch the same file (`render.ts`, `AtlasBuilder.ts`, `index.ts`, the shared test files), which must be serialized.
- **US4 (Phase 6)**: Depends only on Foundational (T008 types); it can run in parallel with US1–US3. T029 edits `index.ts`, so serialize it with T016/T025.
- **Polish (Phase 7)**: T030 needs US1–US3; T031 needs T016, T025, T029; T034 needs a hosted build of the finished entry; T035 is last.

### User Story Dependencies

```text
Setup → Foundational ─┬─→ US1 (P1, MVP) ─┬─→ US2 (P2)
                      │                  └─→ US3 (P3)
                      └─→ US4 (P4)
US1..US4 → Polish
```

### Within Each User Story

- Tests are written first and fail before implementation (they run on hosted CI).
- Pure modules before the planner, planner before the component, component before exports.
- Builder-generated listeners are added after the policy filter (plan implementation notes).

### Parallel Opportunities

- Setup: T004 alongside T003 once T002 is done.
- Foundational: T005–T007 together, then T008–T011 together (four different files).
- US1: T012 and T013 together.
- US2: T017 and T018 together.
- US3: T021, T022 and T023 together; T023 can also overlap US2 (separate file).
- US4: T026–T028 in parallel with US1–US3.
- Polish: T030, T031 and T033 together.

---

## Parallel Example: User Story 1

```bash
# Tests for US1 together:
Task: "Write planner unit tests in packages/libs/atlas-vue/src/builder/render.test.ts"
Task: "Write component tests in packages/libs/atlas-vue/src/builder/AtlasBuilder.test.ts"
```

## Parallel Example: Foundational

```bash
Task: "Implement parsePath/getPath/setPath in packages/libs/atlas-vue/src/builder/path.ts"
Task: "Implement the prop policy in packages/libs/atlas-vue/src/builder/policy.ts"
Task: "Implement the registry in packages/libs/atlas-vue/src/registry/index.ts"
Task: "Declare the public types in packages/libs/atlas-vue/src/builder/define.ts"
```

## Parallel Example: User Story 3

```bash
Task: "Write condition unit tests in packages/libs/atlas-vue/src/builder/condition.test.ts"
Task: "Implement evaluateCondition in packages/libs/atlas-vue/src/builder/condition.ts"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1 (Setup) and Phase 2 (Foundational).
2. Complete Phase 3 (US1): a safe, bounded static renderer with registry resolution and slots.
3. **STOP and VALIDATE** on hosted CI: quickstart scenarios 2, 5 (render path) and 6.

### Incremental Delivery

1. Setup + Foundational → policy, paths and registry tested.
2. US1 → static rendering (MVP).
3. US2 → state and actions; the spec Usage example works.
4. US3 → conditions and `evaluateCondition`.
5. US4 → typed `defineSchema` (can land earlier, in parallel).
6. Polish → server render, size budget, docs, full quickstart.

### Open owner flags carried from the plan (confirm in review)

1. Size budget value is set from the CI measurement (T034, research R1).
2. The literal identifier rule drops `aria-*`, `data-*` and `xlink:href` (T010, research R4).
3. `untrusted` defaults to `true` (T015, research R11).

---

## Notes

- [P] tasks = different files, no dependencies on incomplete tasks.
- Never edit `spec.md`; it is a symlink to the approved spec.
- No new runtime dependencies; any dev dependency must be pinned with the lockfile committed (G-7).
- Do not merge on a green run: merging needs explicit authorisation and all review gates (repository policy, constitution).
