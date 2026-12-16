# Contract: Dropdown family

**Folder**: `packages/libs/atlas-vue/src/components/Dropdown/` (renamed from
`Dropdowns/`, [research R-6](../research.md#r-6-dropdown-folder-rename-and-lint-boundaries))
**Owner**: `atlas-vue` (G-6). It is a layer-2 composite (D9): it may import
`@atlas-vue/components/Disclosure` and `@atlas-vue/components/Navigation`
through the `eslint.config.js` override.

## Public exports (`Dropdown/index.ts`, re-exported by the root entry)

```ts
/** A disclosure of navigation links (not an ARIA menu). */
export { default as AtlasDropdown } from "./Dropdown.vue";
/** Props for AtlasDropdown. */
export type { DropdownProps } from "@atlas-vue/types";
```

## `AtlasDropdown`

- **Pattern**: A disclosure of links, not `role="menu"` (D-152-1). There is
  no roving focus and no arrow-key handling. Tab moves through the links.
- **Renders**:
  ```text
  div.atlas-dropdown[data-state]                        AtlasDisclosureRoot
  ├── button.atlas-dropdown-toggle[aria-expanded][aria-controls]
  └── .atlas-dropdown-content#<contentId>               AtlasDisclosureContent
      └── ul.atlas-navigation-items[data-orientation=vertical] > li > a
  ```
- **Props**: `text`, `items`, `defaultOpen`, `disabled`, `v-model:open`.
- **Slots**:
  - `trigger` replaces `text`.
  - `default({ close })` replaces the list.
- **Closes on**:
  - Escape, with focus returned to the trigger (via `useDismiss`);
  - a `pointerdown` outside the trigger and the content;
  - a click on any enabled `a[href]` inside the content, including links from
    the default slot, unless `event.defaultPrevented`;
  - `close()` called from the slot.
- **Does not close on**: a click on a disabled item. The capture-phase
  blocker prevents the default.
- **Disabled**: the trigger does not toggle.

## Behavioural checks

| Check                                                                                                       | AC                |
| ----------------------------------------------------------------------------------------------------------- | ----------------- |
| The trigger has `aria-expanded` (`false`, then `true`) and `aria-controls` = content `id`                   | R-152-6           |
| Clicking the trigger opens the dropdown. Escape closes it, and `document.activeElement` is then the trigger | AC-152-3          |
| A `pointerdown` on `document.body` closes it                                                                | AC-152-3          |
| Clicking a generated link closes it. Clicking a slot-provided link closes it                                | AC-152-3, R-152-7 |
| Clicking a disabled item keeps it open                                                                      | AC-152-2          |
| `v-model:open` is two-way, and `defaultOpen` starts it open                                                 | R-152-6           |
| axe passes with the dropdown open                                                                           | AC-152-4          |
