# Contract: public API of the static families

Consumers import from the `atlas-vue` root entry. Inside the package, other families import from `@atlas-vue/components/<Family>` (never through `../` or the root barrel). Every export below needs JSDoc.

## Root entry exports (`atlas-vue`)

| Export                                                                    | Kind                              | Source                                 |
| ------------------------------------------------------------------------- | --------------------------------- | -------------------------------------- |
| `AtlasIcon`                                                               | component                         | `src/components/Icon/Icon.vue`         |
| `AtlasIconKey`                                                            | `InjectionKey<AtlasIconResolver>` | `src/components/Icon/iconKey.ts`       |
| `AtlasIconProps`, `AtlasIconResolver`, `IconSize`                         | types                             | `src/components/Icon/iconKey.ts`       |
| `iconVariants`                                                            | cva function                      | `src/components/Icon/variants.ts`      |
| `AtlasSkeleton`                                                           | component                         | `src/components/Skeleton/Skeleton.vue` |
| `AtlasAvatar`                                                             | component                         | `src/components/Avatar/Avatar.vue`     |
| `AvatarProps`, `AvatarSize`, `AvatarVariantProps`                         | types                             | `src/components/Avatar/`               |
| `AvatarVariants`                                                          | cva function                      | `src/components/Avatar/variants.ts`    |
| `AtlasCardRoot`, `AtlasCardHeader`, `AtlasCardContent`, `AtlasCardFooter` | components                        | `src/components/Card/`                 |

These names were already public. `AtlasIconKey`, `AtlasIconProps` and the `Avatar*` names now come from the families instead of `src/types`; the names don't change, so consumers see no break. `AtlasIconResolver` and `iconVariants` are new. The `asChild` prop on `AtlasIcon` is removed (research R-6).

## Icon

```ts
type IconSize = "sm" | "md" | "lg" | "xl";
interface AtlasIconProps {
  name: string;
  size?: IconSize;
} // size default "md"
type AtlasIconResolver = (props: {
  name: string;
  size: IconSize;
}) => Component | null | undefined;
declare const AtlasIconKey: InjectionKey<AtlasIconResolver>;
```

App setup:

```ts
app.provide(AtlasIconKey, ({ name }) => lucideIcons[name]);
```

Rendered output:

```html
<svg
  class="atlas-icon atlas-icon--lg"
  aria-hidden="true"
  focusable="false"
  data-name="Settings"
  data-size="lg"
  …
>
  …
</svg>
```

Guarantees:

- `AtlasIcon` doesn't pass `name` or `size` to the resolved component.
- `AtlasIcon` never has an accessible name. Icon-only controls must name themselves (R-117-3).
- Fallback and warning behaviour follows the resolution table in [data-model.md](../data-model.md#resolution-rules).
- The warning is dev-only, fires once per name, and reads exactly: `[AtlasIcon] no icon is registered for "<name>".`

## Skeleton

```vue
<AtlasSkeleton class="h-4 w-32" />
<!-- <div class="atlas-skeleton h-4 w-32" aria-hidden="true"> -->
<AtlasSkeleton as="span" />
<AtlasSkeleton as-child><li /></AtlasSkeleton>
```

The element pulses. Under `prefers-reduced-motion: reduce`, the computed `animation` is `none`.

## Avatar

```vue
<AtlasAvatar src="/u/42.png" alt="Ana Silva" size="12" />
<!-- <div class="atlas-avatar atlas-avatar--12" data-size="12"><img class="atlas-avatar-image" src="/u/42.png" alt="Ana Silva"></div> -->
<AtlasAvatar size="10"><span>AS</span></AtlasAvatar>
<!-- slot replaces <img>, same round fixed box -->
<AtlasAvatar as="span" … />
<AtlasAvatar as-child><a href="/u/42">…</a></AtlasAvatar>
```

- `alt` defaults to `""`, which makes the image decorative (D-117-2).
- `size` is one of `8 | 10 | 12 | 14 | 16 | 20`, default `8`.

## Card

```vue
<AtlasCardRoot>
  <AtlasCardHeader>Billing</AtlasCardHeader>
  <AtlasCardContent>…</AtlasCardContent>
  <AtlasCardFooter as="footer">…</AtlasCardFooter>
</AtlasCardRoot>
```

- Every part defaults to `div` and accepts `as` and `asChild`.
- Root has a border, rounded corners and a surface background from `--atlas-*` tokens.
- Header has a bottom border and Footer a top border. Each section has padding of 4 spacing units.

## CSS contract

| Family   | File                                   | Layer        | Root class        |
| -------- | -------------------------------------- | ------------ | ----------------- |
| Icon     | `src/components/Icon/icon.css`         | `components` | `.atlas-icon`     |
| Skeleton | `src/components/Skeleton/skeleton.css` | `components` | `.atlas-skeleton` |
| Avatar   | `src/components/Avatar/avatar.css`     | `components` | `.atlas-avatar`   |
| Card     | `src/components/Card/card.css`         | `components` | `.atlas-card`     |

All four files ship inside the existing `atlas-vue/style.css` export. The package `exports` map doesn't change.
