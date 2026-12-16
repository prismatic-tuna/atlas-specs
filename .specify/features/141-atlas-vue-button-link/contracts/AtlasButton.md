# Contract: `AtlasButton`

Exported from `src/components/Button/index.ts` and from the root entry.

```ts
export { default as AtlasButton } from "./Button.vue";
export { ButtonVariants } from "./variants";
export type {
  BaseButtonProps,
  ButtonIntent,
  ButtonSize,
} from "@atlas-vue/types";
```

## Props, slots, emits

See [data-model.md § AtlasButton](../data-model.md#atlasbutton). Emits: none.
Native listeners such as `@click` and `@keydown` fall through to the rendered
element.

## Guarantees

| #    | Given                                       | Then                                                                                                                      | Req               |
| ---- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| B-1  | No props                                    | `<button type="button" class="atlas-button atlas-button--primary atlas-button--md" data-intent="primary" data-size="md">` | R-141-1, D-141-1  |
| B-2  | `as="a"` or `asChild`                       | No `type` attribute                                                                                                       | R-141-1           |
| B-3  | `loading` becomes `true`                    | Clicks are blocked in the same tick. `aria-busy="true"`, `aria-disabled="true"`, still focusable, no `disabled` attribute | R-141-2, D-141-2  |
| B-4  | `loading` stays `true` for `showDelay`      | `data-loading` and the spinner span (`aria-hidden="true"`) appear                                                         | R-141-2           |
| B-5  | `loading` clears before `showDelay`         | `data-loading` never appears                                                                                              | R-141-2           |
| B-6  | `data-loading` shown, then `loading` clears | `data-loading` stays until `minDuration` has elapsed since it appeared                                                    | R-141-2           |
| B-7  | Any loading phase                           | The accessible name equals the label                                                                                      | R-141-2           |
| B-8  | `#loading` slot                             | Replaces the default arc inside the `aria-hidden` span                                                                    | R-141-3           |
| B-9  | `asChild` + `loading`                       | No spinner element. Child gets `data-loading`                                                                             | R-141-3           |
| B-10 | `#icon` / `#trailing`                       | `data-icon` / `data-trailing` present                                                                                     | R-141-3           |
| B-11 | Inside a blocking `AtlasBusyScope`          | Blocked (`data-busy`). With `ignoreBusy`, not blocked                                                                     | R-141-7, AC-141-3 |
| B-12 | `disabled`                                  | Native `disabled`, `data-disabled`, no `click` reaches listeners                                                          | R-141-7           |

## Non-goals

- The button does not announce work (see the spec's Out of scope). The
  component JSDoc and `docs/components/Button.md` point to `AtlasBusyScope`
  for announcements.
