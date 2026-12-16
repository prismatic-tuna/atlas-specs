# Research: atlas-vue schema builder

**Feature**: `155-atlas-vue-schema-builder` | **Date**: 2026-12-11 | **Plan**: [plan.md](plan.md)

Sources: the spec's Stack field and Design section only. No network, package,
or build tooling was consulted; anything that depends on existing package
configuration is called out as such.

Each entry: **Decision / Rationale / Alternatives considered**.

---

## R1. Per-entry size budget value (Technical Context: Performance Goals — was NEEDS CLARIFICATION)

- **Decision**: Do not invent a number in the plan. The first CI build of
  `atlas-vue/builder` measures the entry's minified+gzipped size; the
  implementation PR sets the budget in the package's existing per-entry budget
  mechanism (assumed by the spec) to that measurement plus ≤10 % headroom,
  and the reviewer approves the value as part of normal PR review.
  The budget must exclude `vue` (peer/external).
- **Rationale**: The spec requires a budget (AC-155-8) but gives no figure.
  A guessed figure is either meaningless or blocks the build for no reason.
  Measuring in CI satisfies G-1. Reviewing the number in the PR keeps the
  existing approval gates.
- **Alternatives considered**: Hard-coding a guess such as 8 kB gz was
  rejected because it is unfounded. Having no budget was rejected because it
  violates AC-155-8.
- **Owner flag**: If a fixed budget is expected before implementation, the
  package owner must supply it; the plan does not.

## R2. Rendering approach

- **Decision**: `AtlasBuilder` is a `defineComponent` with a `setup` render
  function (`AtlasBuilder.ts`, not an SFC). Rendering happens in two passes:
  1. `render.ts` **plans** the tree into an immutable plan. It applies
     traversal limits, `if`, resolution, policy and binding, and is pure over
     `(schema, state, registry, mode)`.
  2. The render function turns the plan into VNodes with `h()`.
- **Rationale**: A pure planner can be unit-tested without the DOM (AC-155-3/4/5).
  It is deterministic for SSR (R-155-12), and it makes `children()` in
  `#node-<key>` slots trivial (R-155-10). Using a `.ts` render function avoids
  any dependency on SFC tooling for type checks under TypeScript 7.
- **Alternatives considered**: A recursive SFC with `<component :is>` was
  rejected. It is harder to bound, mixes policy with templates, and
  `<component :is="string">` risks resolving global components, which D-155-1
  rejects.

## R3. Component resolution (R-155-2, R-155-3)

- **Decision**: `resolve(type)` does the following, in order:
  1. If `allow` is given and the key is not in it, return _unknown_.
  2. Otherwise check, in order: the instance `components` prop, the nearest
     `provideAtlasBuilder` (injected), then the app registry from
     `installBuilder` (`app.provide`).
  3. Every lookup is `Object.hasOwn(map, key) ? map[key] : undefined` with a
     `typeof key === "string"` guard.
  4. An _unknown_ result skips the node, calls `warnOnce` (only when `isDev`),
     and renders `#fallback({ node })` if it was provided.

  A key outside `allow` is handled exactly like an unknown key.

- **Rationale**: Own-key lookup blocks `__proto__`, `constructor` and
  `toString`, as R-155-3 requires. Treating disallowed keys like unknown keys
  gives one fail-closed path (D-155-3).
- **Alternatives considered**: `Map`-only registries were rejected because the
  spec's `defineRegistry` takes a plain object. `Object.create(null)` copies
  were rejected because they still need own-key checks on user-supplied maps.

## R4. Prop policy details (R-155-7, R-155-8)

- **Decision**: Props are filtered in `policy.ts` in this order:
  1. Drop any name that is not a plain identifier, i.e. that fails
     `/^[A-Za-z_][A-Za-z0-9_]*$/`. `$` is excluded because Vue reserves the
     `$` prefix.
  2. Lowercase the name. Drop it if it is one of `innerhtml`, `outerhtml`,
     `srcdoc`, `is`, `key`, `constructor`, `prototype`, or if it starts with
     `on` or `ref`.
  3. For a URL prop (`href`, `src`, `action`, `formaction`, `poster`, `ping`,
     compared case-insensitively):
     - drop the prop unless the value is a string;
     - parse it with `new URL(value.trim(), "https://atlas.invalid/")`;
     - keep the original value only if `protocol` is one of `http:`, `https:`,
       `mailto:` or `tel:`.
  4. In untrusted mode, also drop `as`, `aschild`, `style`, and any prop whose
     value is a function. The value check is shallow and applies to top-level
     prop values only.

  These are the consequences of applying the spec literally:
  - `xlink:href` and every kebab-case or `aria-*`/`data-*` name fail the
    identifier rule and are always dropped.
  - Names such as `online`, `only` and `refresh` are dropped by the
    prefix rule.

  Registered components must expose camelCase props for anything a schema
  should set.

- **Rationale**:
  - Applying the prefix rules case-insensitively fails closed, so `OnClick`
    and `REF` are caught.
  - A fixed, non-window base URL keeps URL resolution deterministic on server
    and client (R-155-12).
  - Relative and protocol-relative URLs therefore count as `https`, as the
    spec states.
- **Alternatives considered**: An allow-list of props per component was
  rejected as out of spec. Case-sensitive prefix matching was rejected because
  it lets `OnClick` through. `location.href` as the base was rejected because
  it is non-deterministic and unavailable during SSR.
- **Owner flag**: The literal rule drops `aria-*`/`data-*`. This is intended
  by the spec's wording, but reviewers should confirm it.

## R5. Paths (R-155-4, R-155-7)

- **Decision**: `path.ts` handles paths as follows:
  - A path is a non-empty dot-separated string of non-empty segments. A
    segment is rejected if it is `__proto__`, `prototype` or `constructor`;
    any rejected segment rejects the whole path.
  - `get` reads own properties only. A numeric segment indexes arrays.
  - `set(root, path, value)` returns a new root. It shallow-copies every
    container along the path: arrays stay arrays, everything else becomes a
    plain object. Missing intermediate values become `{}`. Values that are
    not on the path are shared, never mutated.
  - If a path is rejected, `get` returns `undefined`, `set` returns `root`
    unchanged, and in dev it warns once.
- **Rationale**: This meets "write by path without mutating shared objects"
  and blocks prototype pollution.
- **Alternatives considered**: Bracket syntax (`a[0]`) was rejected because it
  makes the grammar larger with no requirement for it. Adding a dependency on
  a deep-set library was rejected for bundle size and G-7 surface.

## R6. State and binding (R-155-4)

- **Decision**: Props: `state` (with `update:state` → `v-model:state`) and
  `defaultState`.
  - **Controlled mode** (`state !== undefined`): `update` emits
    `update:state` with the new root.
  - **Uncontrolled mode**: an internal `shallowRef` is seeded once from
    `defaultState`, then replaced on each update. Each update also emits
    `update:state`.

  Binding rules:
  - `bind: "a.b"` adds `modelValue` and `onUpdate:modelValue`.
  - `bind: { open: "a.b" }` adds `open` and `onUpdate:open`.
  - Model names must pass the R4 name rules. These builder-generated
    `onUpdate:*` handlers are added **after** the policy filter, so the `on`
    prefix rule does not remove them.
  - Bound values override a static prop of the same name.

- **Rationale**: This is the standard Vue model protocol, and it works with any
  component that supports `v-model`.
- **Alternatives considered**: A reactive store that the builder mutates
  directly was rejected because it breaks the "no mutation of shared objects"
  rule.

## R7. Actions (R-155-5)

- **Decision**: `on: { click: "save" }` adds the listener `onClick` after the
  policy filter. The event name must be a plain identifier; it is capitalised
  to build the listener name.
  - The handler is looked up with `Object.hasOwn(actions, name)` and
    `typeof === "function"`, and is called as
    `action({ state, update, args, node })`, where `args` is the event's
    argument array.
  - An unknown name produces a no-op listener and `warnOnce` in dev.
- **Rationale**: Own-key lookup stops `"constructor"` or `"toString"` from
  resolving to `Object.prototype` members. This applies R-155-3's reasoning to
  actions.
- **Alternatives considered**: Silently not attaching the listener was
  rejected because the spec requires a warning.

## R8. Condition grammar and evaluation (R-155-6, R-155-9)

- **Decision**: The full grammar is in
  [contracts/schema-format.md](contracts/schema-format.md).
  - A condition is a JSON object with **exactly one** operator key; the left
    operand is always a state path.
    - Comparisons: `{ eq: [path, value] }` (same shape for `ne`, `gt`, `gte`,
      `lt`, `lte`).
    - Membership: `{ in: [path, value[]] }`.
    - Presence: `{ filled: path }` and `{ empty: path }`.
    - Combinators: `{ all: Condition[] }`, `{ any: Condition[] }`,
      `{ not: Condition }`.
  - The evaluator works internally with three results: `true`, `false` and
    `invalid`. `invalid` (from a malformed node, a rejected path, or a passed
    bound) moves up through `not`, `all` and `any`, and the top level maps it
    to `false`. As a result, `not` of a malformed condition is **false**, not
    true.
  - Comparison rules:
    - `eq` compares only primitives, using `===` (so `NaN` never equals
      anything). A non-primitive operand makes the condition `invalid`.
    - `ne` is the negation of a valid `eq`.
    - Ordered comparisons return `false` unless both sides are finite
      numbers.
  - Presence rules:
    - `filled` is false for `null`, `undefined`, `""`, `[]` and `{}`.
      `empty` is its negation for a valid path.
  - Bounds: nesting depth is at most 16 and the total number of operator
    terms evaluated is at most 2,000. Exceeding either makes the result
    `invalid`, which becomes `false`.
  - `if` handling:
    - A boolean `if` is used as is.
    - A function `if` is allowed only when trusted. It is called with
      `state`; a result renders the node only if it is `=== true`, and a
      thrown error counts as `false`. In untrusted mode a function `if` is
      `false`.
- **Rationale**:
  - One shape (a path on the left, a literal on the right) keeps schemas from
    becoming a language, as the spec's Risks section asks.
  - Treating invalid input as a separate result is the only way to keep
    "malformed → false" true under `not` (D-155-3).
- **Alternatives considered**: A generic `{ op, left, right }` form was
  rejected because it allows path-to-path comparisons and grows the grammar.
  JSONLogic was rejected as an external dependency that is too expressive.
  Deep equality for `eq` was rejected because it is unbounded work and is not
  required.

## R9. Traversal bounds (R-155-9)

- **Decision**: Root nodes are at depth 1. A node at depth > 32 is not planned.
  - The node counter counts every planned entry, both node objects and text
    strings, across the whole schema. Entry 2,001 and every later entry are
    not planned.
  - On the first breach, the planner calls `warnOnce` in dev. Output already
    planned stays; the bound stops further work, it does not abort the
    whole render.
  - Children of skipped, unknown or `if:false` nodes are not traversed and are
    not counted.
- **Rationale**: "Stop rendering there" means the work done so far stays, and
  the check is deterministic.
- **Alternatives considered**: Throwing an error on a breach was rejected
  because it breaks the whole page and the spec says the builder should warn.

## R10. Node slots and keys (R-155-10, R-155-12)

- **Decision**: For a node with a string `key`, if the slot `node-<key>`
  exists, the builder renders
  `slot({ node, state, update, children: () => renderPlanned(children) })`
  in place of the node.
  - The VNode key is `node.key` when present; otherwise it is the index path,
    for example `"0.2.1"`.
  - `key` is a top-level node field, so the prop policy does not apply to it.
    A `key` inside `props` is dropped.
- **Rationale**: Index-path keys are stable and the same on server and
  client. They do not depend on random or time values.
- **Alternatives considered**: Generated IDs (`useId`) were rejected because
  they are not needed and add an SSR coupling.

## R11. Trust mode default

- **Decision**: The spec gives no default, so the plan chooses one:
  `untrusted` is a boolean prop on `AtlasBuilder` that defaults to **`true`**.
  Trusted mode is only on when the app passes `:untrusted="false"`.
  `provideAtlasBuilder` and `installBuilder` do **not** accept a trust
  setting, so trust is decided at each instance.
- **Rationale**:
  - **Goals** asks for "safe defaults for schemas the app did not write", and
    D-155-3 and constitution G-3 ask the builder to fail closed. With a `true`
    default, forgetting the prop gives the safe behaviour.
  - The spec's phrase "With `untrusted`" still describes how the mode behaves,
    and the Usage example does not rely on trusted-only features, so it works
    unchanged.
  - Trusted mode only adds function conditions and the `as`/`asChild`/`style`
    and function props. An app that writes its own schema in code can turn it
    on explicitly.
- **Alternatives considered**: Defaulting to `false` was rejected. Every
  instance would then be trusted unless the app remembered to opt in, which
  contradicts the Goals and G-3. Setting trust globally in `installBuilder`
  was rejected because it is too broad: one setting would make every instance
  trusted.
- **Owner flag**: The spec does not fix the default. Defaulting to `true`
  follows its Goals, but reviewers should confirm it.

## R12. Types (R-155-11, AC-155-6)

- **Decision**:
  - `defineRegistry<R extends Record<string, Component>>(r: R): R`.
  - `defineSchema<R>(registry: R, schema: SchemaFor<R> | SchemaFor<R>[])`
    returns its input unchanged.
  - `SchemaFor<R>` is a distributive union over `keyof R & string`: each
    member has `type: K` and `props?: Partial<PropsOf<R[K]>>`, with recursive
    children and slots.
  - `PropsOf` is a local helper that extracts props from Vue 3.5 component
    types (`InstanceType<C>["$props"]` for constructor components and the
    props parameter for functional components). It falls back to
    `Record<string, unknown>`.
  - Type tests are a `.ts` file with `// @ts-expect-error` lines checked by
    `npm run typecheck`.
- **Rationale**: This needs no new dependency. Because the type tests live in
  a `.ts` file, they do not depend on SFC type-check tooling support for
  TypeScript 7.
- **Alternatives considered**: `vue-component-type-helpers` was rejected
  because it is a new dependency. Runtime validation with zod or similar was
  rejected because R-155-11 forbids it.
- **Risk**: TypeScript 7 instantiation limits on deep recursive unions. To
  mitigate, keep `SchemaFor` one level generic per node, with no tuple
  recursion.

## R13. Registry wiring

- **Decision**: `registry/` (internal alias `@atlas-vue/registry`) exports:
  - `installBuilder(app, components)`: an `app.provide` under a private
    `InjectionKey`.
  - `provideAtlasBuilder({ components })`: a `provide` call inside setup.
  - `useBuilderRegistry()`: returns the `{ provided, app }` lookup chain.

  `atlas-vue/builder` re-exports `provideAtlasBuilder`. `installBuilder` and
  `useBuilderRegistry` stay internal, as the spec's Delivers field says.

- **Rationale**: A future form builder can reuse the registry without
  importing the builder (spec Out of scope).
- **Alternatives considered**: Putting all of this in `builder/` was rejected
  because it couples a later form builder to the renderer.

## R14. Testing approach (Stack: Vitest 5)

- **Decision**:
  - Pure unit tests cover `condition.ts`, `policy.ts`, `path.ts` and the
    planner in `render.ts`.
  - Component tests mount `AtlasBuilder` in the package's existing Vitest DOM
    environment.
  - The SSR test renders with `vue/server-renderer`, hydrates with
    `createSSRApp` in a DOM environment, and asserts that no hydration
    mismatch warning was logged.
  - The size test runs after the build.

  Every command runs on GitHub-hosted Actions (G-1). Agents and developers do
  not run them on agent compute.

- **Rationale**: This maps one-to-one onto AC-155-1 to AC-155-8.
- **Alternatives considered**: Browser e2e tests were rejected as unnecessary
  for a library entry.
