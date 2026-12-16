# Data Model: atlas-vue schema builder

**Feature**: `155-atlas-vue-schema-builder` | **Date**: 2026-12-11 | **Plan**: [plan.md](plan.md)

This library has no persistent storage. The entities below are in-memory
types and runtime structures. Exact grammar and public signatures:
[contracts/schema-format.md](contracts/schema-format.md),
[contracts/public-api.md](contracts/public-api.md).

## BuilderNode (schema input — R-155-1)

| Field      | Type                                            | Rules                                                                       |
| ---------- | ----------------------------------------------- | --------------------------------------------------------------------------- |
| `type`     | `string`                                        | Registry key. Resolved per R3 in research.md; must be an own key.           |
| `key`      | `string?`                                       | Used as the VNode key and enables the `#node-<key>` slot. It is not a prop. |
| `props`    | `Record<string, unknown>?`                      | Filtered by the security policy before the render.                          |
| `children` | `(BuilderNode \| string)[]?`                    | Fills the default slot; strings render as text.                             |
| `slots`    | `Record<string, (BuilderNode \| string)[]>?`    | Maps a slot name to its children. Slot names use own keys only.             |
| `if`       | `boolean \| Condition \| ((state) => boolean)?` | A function form is accepted in trusted mode only.                           |
| `bind`     | `string \| Record<string, string>?`             | A model path, or a map from model name to path.                             |
| `on`       | `Record<string, string>?`                       | Maps an event name to an action name.                                       |

**Schema** = `BuilderNode | BuilderNode[]`. A node is a plain object; any
value that is not a plain object and is not a string inside `children` or
`slots` is invalid and is skipped (fail closed).

Relationships: a node owns its children and slot children, forming a tree.
Traversal is limited to depth 32 and 2,000 entries in total.

## Condition (R-155-6)

A tagged union, where each object has exactly one key:

| Operator              | Operand shape         | Result rule                                             |
| --------------------- | --------------------- | ------------------------------------------------------- |
| `eq` / `ne`           | `[path, primitive]`   | `===` on primitives. A non-primitive operand → invalid. |
| `gt` `gte` `lt` `lte` | `[path, number]`      | False unless both sides are finite numbers.             |
| `in`                  | `[path, primitive[]]` | `===` membership.                                       |
| `filled` / `empty`    | `path`                | Empty means `null`, `undefined`, `""`, `[]` or `{}`.    |
| `all` / `any`         | `Condition[]`         | `all([])` = true, `any([])` = false.                    |
| `not`                 | `Condition`           | Negates a valid result only.                            |

Evaluation result (internal): `true | false | invalid`. At the top level,
`invalid` becomes `false`. Bounds: depth ≤ 16 and ≤ 2,000 terms.

## Path

A dot-separated string of non-empty segments. A segment of `__proto__`,
`prototype` or `constructor` rejects the whole path. `get` reads own
properties only; `set` copies each container along the path and returns a
new root.

## BuilderState

An opaque app object (`Record<string, unknown>`).

| State        | Source                                           | Update                                                                         |
| ------------ | ------------------------------------------------ | ------------------------------------------------------------------------------ |
| Controlled   | `state` prop                                     | `update` emits `update:state` with the new root; the builder does not store it |
| Uncontrolled | Seeded once from `defaultState` (otherwise `{}`) | Internal `shallowRef` is replaced and `update:state` is emitted                |

Transition: the instance is controlled when `state !== undefined`. Switching
modes after mount is not supported; dev mode warns once.

## BuilderActions (R-155-5)

`Record<string, (ctx: ActionContext) => void>`.

`ActionContext` = `{ state, update(path, value), args: unknown[], node }`.

Lookup uses own keys only, and the value must be a function.

## Registry

`Record<string, Component>`, created with `defineRegistry`, which is an
identity function. There are three sources, listed by priority: the instance
`components` prop, `provideAtlasBuilder`, and `installBuilder`. The `allow`
list (`string[]`) filters keys before any source is checked.

## Mode

`untrusted: boolean` is a prop on `AtlasBuilder` and defaults to `true`, so
trusted mode must be chosen explicitly with `:untrusted="false"`.

| Behaviour                      | Trusted   | Untrusted |
| ------------------------------ | --------- | --------- |
| Base policy (R-155-7)          | applied   | applied   |
| `as`, `asChild`, `style` props | allowed   | stripped  |
| Function-valued props          | allowed   | stripped  |
| Function `if`                  | evaluated | `false`   |

## PlannedNode (internal, output of `render.ts`)

| Field                | Type                                              | Notes                                                |
| -------------------- | ------------------------------------------------- | ---------------------------------------------------- |
| `kind`               | `"component" \| "text" \| "fallback" \| "slot"`   |                                                      |
| `vnodeKey`           | `string`                                          | `node.key` or the index path.                        |
| `component`          | `Component?`                                      | The resolved component.                              |
| `props`              | `Record<string, unknown>`                         | After policy, then bindings and listeners are added. |
| `children` / `slots` | `PlannedNode[]` / `Record<string, PlannedNode[]>` | Already bounded.                                     |
| `source`             | `BuilderNode`                                     | Passed to the `#fallback` and `#node-<key>` slots.   |

The planner is pure: the same `(schema, state, registry, mode)` always
produces the same plan (R-155-12).

## Diagnostics

`warnOnce` from `@atlas-vue/utils`, enabled only when `isDev`. Messages are
keyed so each one fires at most once per message:

| Message        | Key         |
| -------------- | ----------- |
| Unknown key    | `type`      |
| Unknown action | action name |
| Rejected path  | path        |
| Bound reached  | bound name  |
