# Contract: `AtlasLink`

Exported from `src/components/Link/index.ts` and from the root entry.

```ts
export { default as AtlasLink } from "./Link.vue";
export type { LinkProps } from "@atlas-vue/types";
```

## Props, emits

See [data-model.md § AtlasLink](../data-model.md#atlaslink).

```ts
defineEmits<{ select: [event: MouseEvent] }>();
```

## Guarantees

| #   | Given                                      | Then                                                                                                                                                             | Req               |
| --- | ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| L-1 | `href="/docs"`                             | `<a href="/docs" class="atlas-link">`                                                                                                                            | R-141-5           |
| L-2 | Enabled click                              | `select` is emitted once with the `MouseEvent`; navigation is not prevented                                                                                      | R-141-5           |
| L-3 | `active`                                   | `aria-current="page"` and `data-active`                                                                                                                          | R-141-6           |
| L-4 | `disabled` + `href`                        | No `href`, `role="link"`, `aria-disabled="true"`, `tabindex="-1"`, `data-disabled`                                                                               | R-141-6, AC-141-4 |
| L-5 | `disabled`, click                          | `preventDefault()` is called, no `select`, no navigation                                                                                                         | R-141-6, AC-141-4 |
| L-6 | `asChild` around a router link, `disabled` | The click is prevented in the capture phase. Router links that honor `defaultPrevented` do not navigate. `href` removal and `tabindex` are merged onto the child | R-141-6           |
| L-7 | Inside a blocking busy scope               | Click blocked; with `ignoreBusy`, not blocked                                                                                                                    | R-141-7           |

## Non-goals

- No router dependency (Out of scope). L-6 holds only for a child that respects
  `event.defaultPrevented`. That is documented, not enforced.
