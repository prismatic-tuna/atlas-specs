# Contract: `atlas-vue/builder` public API

Owner: the `atlas-vue` package (G-6). External consumers use only this entry.
`@atlas-vue/registry` is internal.

## Exports

```ts
// values
export const AtlasBuilder: Component;                        // see Props/Slots/Emits
export function defineRegistry<R extends Record<string, Component>>(registry: R): R;
export function defineSchema<R extends Record<string, Component>>(
  registry: R, schema: SchemaFor<R> | SchemaFor<R>[]): typeof schema;  // identity, no runtime checks
export function provideAtlasBuilder(options: { components: Record<string, Component> }): void;
export function evaluateCondition(cond: unknown, state: unknown,
  options?: { untrusted?: boolean }): boolean;               // malformed / over-bound → false

// types
export type BuilderNode;     // see contracts/schema-format.md
export type Condition;       // see contracts/schema-format.md
export type BuilderActions = Record<string, (ctx: {
  state: Record<string, unknown>;
  update: (path: string, value: unknown) => void;
  args: unknown[];
  node: BuilderNode;
}) => void>;
```

The condition evaluator's export name, `evaluateCondition`, is not given in
the spec; it is set here. `evaluateCondition` defaults to `untrusted: true`,
the same as `AtlasBuilder` (research R11), so function conditions are
rejected unless the caller passes `{ untrusted: false }`.

## `AtlasBuilder`

| Prop           | Type                           | Default     | Notes                                                                           |
| -------------- | ------------------------------ | ----------- | ------------------------------------------------------------------------------- |
| `schema`       | `BuilderNode \| BuilderNode[]` | required    |                                                                                 |
| `state`        | `Record<string, unknown>`      | `undefined` | Controlled mode; use with `v-model:state`.                                      |
| `defaultState` | `Record<string, unknown>`      | `{}`        | Seeds the state in uncontrolled mode.                                           |
| `components`   | `Record<string, Component>`    | `undefined` | The highest-priority registry.                                                  |
| `allow`        | `string[]`                     | `undefined` | When set, keys outside this list are treated as unknown.                        |
| `actions`      | `BuilderActions`               | `{}`        |                                                                                 |
| `untrusted`    | `boolean`                      | `true`      | The safe mode is the default. Pass `:untrusted="false"` to enable trusted mode. |

| Emit           | Payload                                                       |
| -------------- | ------------------------------------------------------------- |
| `update:state` | The new root state object. It never mutates the previous one. |

| Slot         | Props                                              | Purpose                                                        |
| ------------ | -------------------------------------------------- | -------------------------------------------------------------- |
| `fallback`   | `{ node }`                                         | Rendered in place of a node with an unknown or disallowed key. |
| `node-<key>` | `{ node, state, update, children: () => VNode[] }` | Replaces the keyed node.                                       |

## Internal: `@atlas-vue/registry`

```ts
export function installBuilder(
  app: App,
  components: Record<string, Component>,
): void;
export function useBuilderRegistry(): {
  provided?: Record<string, Component>;
  app?: Record<string, Component>;
};
export function provideAtlasBuilder(options: {
  components: Record<string, Component>;
}): void;
```

## Guarantees

- Resolution order: `allow`, then `components`, then `provideAtlasBuilder`,
  then `installBuilder`. Every lookup uses own keys only.
- Output is deterministic for the same schema, state, registry and mode,
  which makes it SSR-safe.
- The builder never evaluates strings as code and never resolves global or
  HTML components by name.
