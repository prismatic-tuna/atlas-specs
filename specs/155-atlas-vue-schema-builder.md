# SPEC-155: atlas-vue schema builder

| Field    | Value                                                                                                                                                                                                                                                                       |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                       |
| Phase    | Monorepo                                                                                                                                                                                                                                                                    |
| Assumes  | The `atlas-vue` package builds with a way to add a public entry and per-entry size budgets; `warnOnce` and `isDev` from `@atlas-vue/utils`                                                                                                                                  |
| Delivers | Entry `atlas-vue/builder` with `AtlasBuilder`, `defineRegistry`, `defineSchema`, `provideAtlasBuilder`, the condition evaluator and types `BuilderNode`, `BuilderActions`, `Condition`; internal alias `@atlas-vue/registry` with `installBuilder` and `useBuilderRegistry` |

## Context

Some screens are described by data instead of templates: a settings page
whose layout comes from a server, or a dashboard a user composes. The
**schema builder** renders such a description. A schema is a tree of nodes;
each node names a component by a **registry key** (`"Button"`), not by a Vue
component name or HTML tag, and the app decides which components those keys
mean.

A schema may come from outside the app, so the builder treats it as data:
it never runs code from a schema in untrusted mode, and blocks dangerous
props in every mode.

## Goals

- Render any registered component tree from a JSON-like schema.
- Bind node props to app state by path, and node events to app-owned
  actions.
- Safe defaults for schemas the app did not write.

## Out of scope

- Forms with validation and submission: a form builder renders forms on
  top of this registry.
- Fetching or storing schemas.

## Requirements

| ID       | Requirement                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-155-1  | A node MUST be `{ type, key?, props?, children?, slots?, if?, bind?, on? }`. `children` fills the default slot; `slots` maps slot names to child arrays; strings in children render as text. A schema MAY be one node or an array.                                                                                                                                                                                                                                            |
| R-155-2  | `type` MUST resolve in this order: the `allow` list (a key outside it is skipped), the instance's `components`, the nearest `provideAtlasBuilder`, the app registry installed with `installBuilder`. An unknown key MUST skip the node, warn once in development, and render the `#fallback="{ node }"` slot when given.                                                                                                                                                      |
| R-155-3  | Registry lookups MUST use own keys only, so `__proto__`, `constructor` and inherited names never resolve.                                                                                                                                                                                                                                                                                                                                                                     |
| R-155-4  | State MUST be controlled with `v-model:state` or seeded with `defaultState`. `bind: "a.b"` MUST bind `modelValue` to that path; `bind: { open: "a.b" }` MUST bind named models. Updates MUST write by path without mutating shared objects.                                                                                                                                                                                                                                   |
| R-155-5  | `on: { click: "save" }` MUST call the named action from `actions` with `{ state, update, args, node }`. An unknown action name MUST warn once and do nothing.                                                                                                                                                                                                                                                                                                                 |
| R-155-6  | `if` MUST accept a boolean or a JSON condition: `eq`, `ne`, `in`, `gt`, `gte`, `lt`, `lte`, `filled`, `empty`, `all`, `any`, `not`. Ordered comparisons MUST be false for non-numbers. A malformed condition MUST be false. Trusted schemas MAY use a function of state.                                                                                                                                                                                                      |
| R-155-7  | Every mode MUST drop props named `innerHTML`, `outerHTML`, `srcdoc`, `is`, `key`, `constructor` or `prototype` (any case), any prop starting with `on` or `ref`, and any prop name that is not a plain identifier. URL props (`href`, `src`, `action`, `formaction`, `poster`, `ping`, `xlink:href`) MUST keep only `http`, `https`, `mailto` and `tel` URLs (relative URLs resolve as `https`). Paths containing `__proto__`, `prototype` or `constructor` MUST be rejected. |
| R-155-8  | With `untrusted`, the builder MUST also strip `as`, `asChild`, `style` and function-valued props, and reject function conditions.                                                                                                                                                                                                                                                                                                                                             |
| R-155-9  | Traversal MUST be bounded: rendering at depth 32 and 2,000 nodes, conditions at depth 16 and 2,000 terms. A schema past a bound MUST stop rendering there and warn once; a condition past a bound MUST be false.                                                                                                                                                                                                                                                              |
| R-155-10 | Keyed nodes MUST offer a `#node-<key>="{ node, state, update, children }"` slot that replaces that node, where `children()` renders its planned children.                                                                                                                                                                                                                                                                                                                     |
| R-155-11 | `defineRegistry` and `defineSchema` MUST be identity functions that give TypeScript checking of node types and props against the registry; they MUST NOT validate at runtime.                                                                                                                                                                                                                                                                                                 |
| R-155-12 | Rendering MUST be deterministic for the same schema, state and registry, so server and client render the same output.                                                                                                                                                                                                                                                                                                                                                         |

## Design

```ts
const registry = defineRegistry({
  Disclosure: AtlasDisclosureRoot,
  Trigger: AtlasDisclosureTrigger,
  Content: AtlasDisclosureContent,
  Button: AtlasButton,
});
const schema = defineSchema(registry, [
  {
    type: "Disclosure",
    bind: { open: "detailsOpen" },
    children: [
      { type: "Trigger", children: ["Show details"] },
      { type: "Content", children: ["All regions healthy."] },
    ],
  },
  { type: "Button", on: { click: "close" }, children: ["Close details"] },
]);
const actions: BuilderActions = {
  close: ({ update }) => update("detailsOpen", false),
};
```

```vue
<AtlasBuilder
  v-model:state="state"
  :schema="schema"
  :components="registry"
  :actions="actions"
/>
```

> **D-155-1** Keys, not component names. _Reason:_ a schema from a server
> can only reach what the app chose to register. Rejected: resolving global
> components by name.

> **D-155-2** Actions are named, never code. _Reason:_ the schema says what
> happened; the app owns what to do. This keeps schemas JSON and safe to
> store.

> **D-155-3** Fail closed on bad input. _Reason:_ a malformed condition
> hides content and an unknown key renders nothing, rather than showing
> something the author did not intend.

## Acceptance criteria

| ID       | Check                                                                                                                              | How it runs                                       |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| AC-155-1 | Resolution order and `allow` are honoured; prototype keys never resolve                                                            | `npm run test` in `packages/libs/atlas-vue/`      |
| AC-155-2 | `bind` reads and writes by path; `on` calls the named action                                                                       | component tests                                   |
| AC-155-3 | Every condition operator, including malformed input, evaluates as specified                                                        | unit tests                                        |
| AC-155-4 | Each blocked prop, URL scheme and path is removed in both modes; untrusted mode also strips `as`, `asChild`, `style` and functions | unit tests                                        |
| AC-155-5 | A schema past depth or node limits stops rendering and warns                                                                       | unit tests                                        |
| AC-155-6 | A wrong prop type in `defineSchema` fails type checking                                                                            | `npm run typecheck` in `packages/libs/atlas-vue/` |
| AC-155-7 | Server-rendered output hydrates without mismatch                                                                                   | server-render test                                |
| AC-155-8 | The builder entry stays inside its size budget                                                                                     | size test after build                             |

## Risks

| Risk                                                          | Mitigation                                                      |
| ------------------------------------------------------------- | --------------------------------------------------------------- |
| A registered component itself renders unsafe HTML from a prop | Docs say to register only components that escape their content. |
| Schemas grow into a programming language                      | New condition operators need a revision of this spec.           |
