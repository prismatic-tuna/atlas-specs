# Data Model: atlas-vue app navigation

**Feature**: `153-atlas-vue-app-navigation` | **Date**: 2026-12-11 | **Plan**: [plan.md](plan.md)

This is a UI library feature, so it has no stored data. The "entities" are
the data the frames take in, their internal state, and the ids and landmarks
they produce. The public API surface is in
[contracts/app-frame-api.md](contracts/app-frame-api.md). The machine is in
[contracts/narrow-menu.md](contracts/narrow-menu.md).

## 1. Consumed types (owned elsewhere, not redefined)

These come from the Navigation family (navigation-lists work, see research
R1). The frames only read them.

### `NavigationItem`

| Field         | Type                | Used by the frames for                                                                                                    |
| ------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `label`       | `string`            | Visible text                                                                                                              |
| `href`        | `string?`           | Link target. Activating a link closes the narrow menu.                                                                    |
| `active`      | `boolean?`          | `aria-current="page"` (rendered by `AtlasNavigationItem`). The app sets this; the frames never compute it (out of scope). |
| `disabled`    | `boolean?`          | Not activatable. Does **not** close the menu.                                                                             |
| `key`         | `string?`           | List key (falls back to `label`)                                                                                          |
| `badge`       | `string \| number?` | Rendered **after** the label (R-153-5)                                                                                    |
| `description` | `string?`           | Header product items only (R-153-8). Other frames ignore it.                                                              |
| `icon`        | `string?`           | Rendered through `AtlasIcon` before the label (Header products; others may pass it through)                               |

### `NavigationGroup`

| Field   | Type               | Used by the frames for                                                                                                                                            |
| ------- | ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `label` | `string?`          | Group heading at `headingLevel`. The group's list is labelled by that heading. Without a label, no heading is rendered and the list stays in the surface's `nav`. |
| `items` | `NavigationItem[]` | Group content                                                                                                                                                     |

## 2. Frame content resolution

```
content = groups?.length ? groups            # R-153-1: groups wins
        : items?.length  ? [{ items }]       # one unlabelled group
        : []
```

- When the `navigation` slot is given, it replaces `content` on **every**
  surface (wide and narrow).
- Empty content with no `navigation` slot renders no `nav` element, so there
  is no empty landmark.
- Header only: `products` is a separate `NavigationGroup[]`. It is not merged
  into `content` on wide screens. On narrow screens it renders after
  `content` inside the panel.

## 3. Shared frame props (all three frames)

| Prop                 | Type                    | Default                    | Rule                                                 |
| -------------------- | ----------------------- | -------------------------- | ---------------------------------------------------- |
| `items`              | `NavigationItem[]`      | `undefined`                | R-153-1                                              |
| `groups`             | `NavigationGroup[]`     | `undefined`                | R-153-1, wins over `items`                           |
| `menuOpen` (v-model) | `boolean`               | uncontrolled               | R-153-3                                              |
| `defaultMenuOpen`    | `boolean`               | `false`                    | Read once at setup                                   |
| `menuLabel`          | `string`                | `t("<family>.menuLabel")`  | R-153-3                                              |
| `closeLabel`         | `string`                | `t("<family>.closeLabel")` | R-153-3                                              |
| `navLabel`           | `string`                | `t("<family>.navLabel")`   | Names `nav` landmarks and the `dialog` (research R8) |
| `headingLevel`       | `2 \| 3 \| 4 \| 5 \| 6` | `2`                        | R-153-5                                              |

There are **no** brand props (R-153-2, D-153-3).

**Header-only additions** (R-153-8):

| Prop                     | Type                | Default                                    |
| ------------------------ | ------------------- | ------------------------------------------ |
| `products`               | `NavigationGroup[]` | `undefined` (no product button when empty) |
| `productLabel`           | `string`            | `t("header.productLabel")`                 |
| `productsOpen` (v-model) | `boolean`           | uncontrolled                               |
| `defaultProductsOpen`    | `boolean`           | `false`, read once                         |

**Validation rules**

- `headingLevel` outside 2–6 is a type error. At runtime it is clamped to
  2–6, with a dev-only `warnOnce`.
- `defaultMenuOpen`/`defaultProductsOpen` changes after setup are ignored, as
  the props contract says.
- If `defaultMenuOpen` is `true` during server rendering, the panel is marked
  open, and `showModal()` runs on the client after mount.

## 4. Narrow menu state (one per frame instance)

| State    | `data-state` | Panel contents | `dialog`                               | Toggle `aria-expanded` |
| -------- | ------------ | -------------- | -------------------------------------- | ---------------------- |
| `closed` | `closed`     | unmounted      | closed (not modal)                     | `false`                |
| `open`   | `open`       | mounted        | `showModal()`, registered in top layer | `true`                 |

Events: `OPEN`, `TOGGLE`, `CLOSE { reason }` with
`reason ∈ escape | close-button | link | breakpoint | external`. The
transition table, effects and focus rules are in
[contracts/narrow-menu.md](contracts/narrow-menu.md).

Sync with `menuOpen`: when the machine enters `open`, it emits
`update:menuOpen` with `true`; when it leaves `open`, with `false`. An
external change to `menuOpen` sends `OPEN` or `CLOSE { external }`. Repeated
events that would not change the state do nothing.

## 5. Products disclosure state (Header only)

A controllable boolean (`productsOpen`). The disclosure button reflects it
with `aria-expanded` and `data-state`. The products panel has `hidden` when
closed. It is independent of the narrow menu, and on narrow screens the
products appear inside the panel whatever its value.

## 6. Surfaces, landmarks and ids

| Surface | Shown             | Landmarks and elements                                                                                                                                   | Generated ids (from one `useAtlasId` base `b`)                                           |
| ------- | ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Wide    | `≥ md` (CSS)      | Navbar/Header: `header` › `nav[aria-label=navLabel]`. Sidebar: `aside` › `nav[aria-label=navLabel]`.                                                     | `b-wide-nav`, group headings `b-wide-g<n>`, Header products panel `b-products`           |
| Toggle  | `< md` (CSS)      | `button[aria-expanded][aria-controls=b-panel]`, accessible name `menuLabel`                                                                              | —                                                                                        |
| Panel   | `< md` and `open` | `dialog#b-panel[aria-label=navLabel]` › brand, `nav[aria-label=navLabel]`, products groups (Header), actions, footer, close `button` (name `closeLabel`) | `b-panel`, `b-panel-nav`, group headings `b-panel-g<n>`, product headings `b-panel-p<n>` |

Invariants:

- Exactly one visible `nav` per visible surface (R-153-5).
- No generated id repeats across surfaces (R-153-6).
- Slot content may appear on two surfaces, so docs warn against fixed ids
  (R-153-6).
- Slot render order per layout:
  - Navbar/Header wide: `brand`, `navigation`, `actions`, then `footer` if
    given (after actions, visually de-emphasised).
  - Sidebar wide: `brand` top; `navigation`; `actions` and `footer` bottom.
  - Panel (all): `brand`, `navigation`, (Header products), `actions`,
    `footer`.

## 7. Locale keys (declared on `AtlasMessages` in each family's `messages.ts`)

| Key                   | Default (en)                            |
| --------------------- | --------------------------------------- |
| `navbar.menuLabel`    | `Open main menu` (unchanged from today) |
| `navbar.closeLabel`   | `Close menu`                            |
| `navbar.navLabel`     | `Main`                                  |
| `header.menuLabel`    | `Open menu`                             |
| `header.closeLabel`   | `Close menu`                            |
| `header.navLabel`     | `Main`                                  |
| `header.productLabel` | `Products`                              |
| `sidebar.menuLabel`   | `Open sidebar`                          |
| `sidebar.closeLabel`  | `Close sidebar`                         |
| `sidebar.navLabel`    | `Sidebar`                               |

Retired keys, removed from `atlasMessageKeys` and the docs: `header.dialogLabel`,
`header.mobileNavLabel`, `sidebar.label`.
