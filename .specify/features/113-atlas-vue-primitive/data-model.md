# Data Model: atlas-vue Primitive

The Primitive does not store anything. Its "entities" are the props, merged-prop
objects and vnode trees it works on. The public signatures are in
[contracts/primitive-api.md](./contracts/primitive-api.md).

## PrimitiveProps (interface), primitiveProps (runtime object)

| Field     | Type                 | Default | Rules                                                                          |
| --------- | -------------------- | ------- | ------------------------------------------------------------------------------ |
| `as`      | `AsTag \| Component` | `"div"` | Any string is accepted. HTML and SVG tag names autocomplete.                   |
| `asChild` | `boolean`            | `false` | When `true`, `as` is ignored and the default slot renders through `AtlasSlot`. |

- `PrimitiveProps` is an `interface` with optional fields, so component authors
  can write `defineProps<MyProps extends PrimitiveProps>()` (R-113-6).
- `primitiveProps` is the equivalent runtime `props` object (Boolean `asChild`
  with default `false`, and String or Object `as` with default `"div"`).
- **AsTag** = `keyof HTMLElementTagNameMap | keyof SVGElementTagNameMap | ({} & string)`.

## Void tag set

The fixed set is `area`, `base`, `br`, `col`, `embed`, `hr`, `img`, `input`,
`link`, `meta`, `source`, `track` and `wbr`. When `as` is a string in this set,
the element renders with its attributes and without children (R-113-1).

## Slot children (after normalisation)

The input is the result of the default slot, `VNode[] | undefined`.

Normalisation:

1. Recursively flatten `Fragment` vnodes into their children.
2. Drop `Comment` vnodes, `null`, `undefined` and booleans.

| Normalised result                                | Outcome                                                                                                                                                     |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Exactly 1 node, type ≠ `Text`                    | Clone it with `mergeSlotProps(attrs, childPropsWithoutRef)`                                                                                                 |
| 0 nodes, text only, ≥ 2 nodes, or element + text | Render the children unchanged. When `isDev()` is true and `attrs` is non-empty, warn once per render with `[AtlasPrimitiveSlot] asChild needs one element.` |

## Merged props (`mergeSlotProps(parent, child)`)

| Key kind                 | Rule                                                                                                                                                |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `class`                  | Combined from parent and child (Vue `normalizeClass`)                                                                                               |
| `style`                  | Combined from parent and child (Vue `normalizeStyle`). The child wins on the same property.                                                         |
| `on[A-Z]*` on both sides | `[...child handlers, capture, ...parent handlers]`. A parent handler is skipped for an `Event` whose `defaultPrevented` was set by a child handler. |
| `on[A-Z]*` on one side   | Passed through unchanged                                                                                                                            |
| Any other key            | The child's value wins                                                                                                                              |

The order of events is: child handler, then a check that stops here if
`defaultPrevented` is set, then the parent handler (D-113-1).

## Element resolution (`resolveElement`)

The input is a `ComponentPublicInstance`, an `Element`, `null` or `undefined`.

The steps run in order. The first one that applies decides the result.

1. If `Element` is undefined (an SSR environment), return `undefined`.
2. If the input is nullish, return `undefined`.
3. If the input is an `Element`, return it.
4. Otherwise, start from the instance's `subTree` and follow `vnode.component.subTree`,
   at most 50 times (`MAX_DEPTH`).
5. If the reached vnode is a `Fragment`, scan the siblings from the start anchor
   towards the end anchor, at most 1,000 steps (`MAX_STEPS`). Return the first
   `ELEMENT_NODE`, or `undefined` if none is found.
6. If the reached vnode's `el` is an `Element`, return it.
7. In every other case (text, comment or Teleport root), return `undefined`.

When a limit is reached, the result is `undefined`, never a guess (D-113-2, G-3).

## State

There is no persistent state. `usePrimitiveElement` holds a single `ref<T>()`.
Its `reactiveElement` is a `computed` derived from that ref.
`getCurrentElement()` reads the vnode tree again each time it is called.
