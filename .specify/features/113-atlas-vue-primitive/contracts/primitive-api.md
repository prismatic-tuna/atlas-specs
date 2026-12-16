# Contract: `@atlas-vue/primitive` public API

The owner is `packages/libs/atlas-vue/src/components/Primitive/` (G-6). The
entry point is `index.ts`, and the alias `@atlas-vue/primitive` resolves to it
through `tsconfig.json` `paths`. `vite.config.ts` derives its aliases from those
same paths. Every export carries JSDoc.

## Exports

```ts
// Components
export const AtlasPrimitive: Component; // name "AtlasPrimitive", inheritAttrs: false, props: primitiveProps
export const AtlasSlot: Component; // name "AtlasPrimitiveSlot", inheritAttrs: false

// Functions
export function mergeSlotProps(
  parentProps: Record<string, unknown>,
  childProps: Record<string, unknown>,
): Record<string, unknown>;

export function resolveElement(
  instance?: ComponentPublicInstance | Element | null,
): HTMLElement | undefined;

export function usePrimitiveElement<T extends ComponentPublicInstance>(): {
  primitiveElement: Ref<T | undefined>; // bind with ref="primitiveElement"
  reactiveElement: ComputedRef<HTMLElement | undefined>;
  getCurrentElement: () => HTMLElement | undefined; // additive, kept from the current code
};

// Types and props
export type AsTag =
  keyof HTMLElementTagNameMap | keyof SVGElementTagNameMap | ({} & string);
export interface PrimitiveProps {
  as?: AsTag | Component | undefined;
  asChild?: boolean | undefined;
}
export const primitiveProps: {
  asChild: { type: BooleanConstructor; default: false };
  as: { type: PropType<string | Component>; default: "div" };
};
```

`src/types` still re-exports `PrimitiveProps`, `AsTag` and `primitiveProps` under
the same names (research R3). Those names keep working, but the Primitive is
their source.

## Rendering contract

| Input                                                                | Output                                                                               |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `<AtlasPrimitive>`                                                   | `<div>` with all attributes and listeners, and the default slot                      |
| `<AtlasPrimitive as="a" href="/x">`                                  | `<a href="/x">…</a>`                                                                 |
| `<AtlasPrimitive :as="MyComp" foo="1">`                              | `MyComp` receives the attributes, and the slots are forwarded as slots               |
| `<AtlasPrimitive as="input" type="text">child</AtlasPrimitive>`      | `<input type="text">` with no children                                               |
| `<AtlasPrimitive as-child class="x"><a class="y"/></AtlasPrimitive>` | `<a class="x y">` (the order of classes follows Vue's `mergeProps`)                  |
| `as-child` with 0, 2 or more children, or text only                  | The children render unchanged, plus the development warning if there were attributes |

## Event contract (asChild)

```text
child handler(s)  →  if event.defaultPrevented: stop  →  parent handler(s)
```

## Dependency contract (R-113-7, AC-113-5)

Files under `src/components/Primitive/**` may import only:

- `vue`
- `ts-pattern`
- `@atlas-vue/utils`
- `./…` (files in the same folder)

`eslint.config.js` rejects any other import, and
`eslint-rules/domain-imports.test.js` contains a negative test that proves the
rejection.

## Warning contract

The text is exactly `[AtlasPrimitiveSlot] asChild needs one element.`, sent
through `console.warn`. It appears only when `isDev()` is true and the Slot
received at least one attribute.
