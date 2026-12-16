# Contract: app frame public API (`AtlasNavbar`, `AtlasHeader`, `AtlasSidebar`)

**Feature**: `153-atlas-vue-app-navigation` | Consumers: apps through the `atlas-vue` root entry

All three frames implement **one** contract (D-153-1). Anything not marked
"Header only" applies to every frame. The shared contract suite
(`src/tests/contracts/appFrame.test.ts`) checks each row marked ✔ against
all three frames (AC-153-6).

## Exports (root entry)

| Family folder             | Value export   | Type exports                                   |
| ------------------------- | -------------- | ---------------------------------------------- |
| `src/components/Navbar/`  | `AtlasNavbar`  | `NavbarProps`, `NavbarEmits`, `NavbarSlots`    |
| `src/components/Header/`  | `AtlasHeader`  | `HeaderProps`, `HeaderEmits`, `HeaderSlots`    |
| `src/components/Sidebar/` | `AtlasSidebar` | `SidebarProps`, `SidebarEmits`, `SidebarSlots` |

`NavigationItem` and `NavigationGroup` are **not** re-declared here. They
stay owned and exported by the Navigation family.

**Removed** (breaking, listed in the PR body): `AtlasHeaderItem`,
`AtlasHeaderItems`, `HeaderItemProps`, `HeaderItemsProps`,
`HeaderProductItem`, `HeaderActionItem`, `SidebarItem`, `SidebarGroup`, the
`Headers/` folder, the props `brandName`/`logoHref`/`logoSrc`/`navigation`/
`productItems`/`productActions`/`loginItem`/`defaultOpen`/`defaultMobileOpen`/
`defaultMobileProductOpen`/`label`, and `v-model:open`/`v-model:mobileOpen`.

## Props

Shared (`FrameProps`):

```ts
interface FrameProps {
  items?: NavigationItem[]; // ✔ flat list
  groups?: NavigationGroup[]; // ✔ wins over items
  menuOpen?: boolean; // ✔ v-model:menuOpen
  defaultMenuOpen?: boolean; // ✔ default false, read once
  menuLabel?: string; // ✔ default t("<family>.menuLabel")
  closeLabel?: string; // ✔ default t("<family>.closeLabel")
  navLabel?: string; // ✔ default t("<family>.navLabel")
  headingLevel?: 2 | 3 | 4 | 5 | 6; // ✔ default 2
}
type NavbarProps = FrameProps;
type SidebarProps = FrameProps;
interface HeaderProps extends FrameProps {
  // Header only
  products?: NavigationGroup[];
  productLabel?: string; // default t("header.productLabel")
  productsOpen?: boolean; // v-model:productsOpen
  defaultProductsOpen?: boolean; // default false, read once
}
```

`FrameProps` is a name used in this document only. Each family declares its
own props type, so no family imports another family's types.

## Emits

| Event                          | Payload   | When                                            |
| ------------------------------ | --------- | ----------------------------------------------- |
| `update:menuOpen` ✔            | `boolean` | The narrow menu opens or closes, from any cause |
| `update:productsOpen` (Header) | `boolean` | The product disclosure toggles                  |

## Slots

| Slot ✔       | Replaces                      | Rendered on  |
| ------------ | ----------------------------- | ------------ |
| `brand`      | nothing (no default)          | wide + panel |
| `navigation` | the rendered `groups`/`items` | wide + panel |
| `actions`    | nothing                       | wide + panel |
| `footer`     | nothing                       | wide + panel |

Slots get no slot props in this version. Content may render twice, so it must
not use fixed `id`s (R-153-6, in the docs).

## Rendered structure and accessibility (✔ unless marked)

- The root element has class `atlas-<family>`, plus `data-state="open|closed"`
  for the narrow menu.
- Navbar/Header wide: `header.atlas-<family>` › brand · `nav` · actions
  (· footer). Header adds a product `button` and products panel between
  `nav` and actions.
- Sidebar wide: `aside.atlas-sidebar` › brand (top) · `nav` · actions and
  footer (bottom).
- One `nav[aria-label=navLabel]` per visible surface. Group labels are
  `h{headingLevel}`. Each group's list is `aria-labelledby` its heading.
- An item's `badge` renders after its label (through `AtlasNavigationItem`).
- Toggle: `button[type=button][aria-expanded][aria-controls=<panel id>]`,
  accessible name `menuLabel`, hidden at `≥ md`.
- Panel: `dialog[aria-label=navLabel]`, which holds brand, `nav`, (Header)
  product groups, actions, footer, and a close `button` named `closeLabel`.
  Behaviour is in [narrow-menu.md](narrow-menu.md).
- Header product button (wide only): `button[aria-expanded][aria-controls]`,
  name `productLabel`. Product items show `icon` (through `AtlasIcon`),
  `label` and `description`.
- Styles: in `<family>.css` inside `@layer components`, with classes
  `atlas-<family>[-<part>][--<modifier>]`. State is exposed only through
  `data-*`. Colours come only from `--atlas-*` tokens.

## Locale keys

| Family  | Keys                                                                              |
| ------- | --------------------------------------------------------------------------------- |
| Navbar  | `navbar.menuLabel`, `navbar.closeLabel`, `navbar.navLabel`                        |
| Header  | `header.menuLabel`, `header.closeLabel`, `header.navLabel`, `header.productLabel` |
| Sidebar | `sidebar.menuLabel`, `sidebar.closeLabel`, `sidebar.navLabel`                     |

Default strings are in [../data-model.md](../data-model.md#7-locale-keys-declared-on-atlasmessages-in-each-familys-messagests).
A prop always wins over the locale. The locale wins over the built-in
default (AC-153-4).
