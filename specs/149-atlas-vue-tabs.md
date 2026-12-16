# SPEC-149: atlas-vue Tabs

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Assumes  | The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `createContext`, `useAtlasId`, `useControllable`, `useCollection` and `useRovingFocus` from `@atlas-vue/composables` |
| Delivers | `src/components/Tabs/`: `AtlasTabsRoot`, `AtlasTabsList`, `AtlasTabsTrigger`, `AtlasTabsContent`; each family exported from the root entry                                                                                                                                                                                                                                                                                                                                                                                     |

## Context

Tabs switch between panels of related content in one view. They follow the
WAI-ARIA tabs pattern: one tab stop for the whole tab list, arrow keys to
move between tabs, and each tab linked to its panel.

## Goals

- Full WAI-ARIA tabs semantics and keyboard model.
- Horizontal and vertical lists, right-to-left aware.
- Automatic or manual activation.

## Out of scope

- Changing route or page: that is navigation, not tabs.
- Scrolling or overflow menus for many tabs.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                             |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-149-1 | `AtlasTabsRoot` MUST take `defaultValue`, `orientation` (`horizontal` default), `activationMode` (`automatic` default, or `manual`), `dir` (from the document when absent), `baseId` and `unmountOnHide` (false), and support `v-model`. Its slot MUST receive `value`. |
| R-149-2 | `AtlasTabsList` MUST have `role="tablist"` and `aria-orientation`, and take `loop` (true).                                                                                                                                                                              |
| R-149-3 | `AtlasTabsTrigger` MUST require `value`, take `disabled`, render a `button` with `role="tab"`, `aria-selected`, `aria-controls` and `data-state="active"` or `"inactive"`. Only the selected tab MUST be in the tab order.                                              |
| R-149-4 | Arrow keys along the orientation (reversed for horizontal right-to-left), Home and End MUST move focus between enabled tabs, wrapping when `loop`. In `automatic` mode focus also selects; in `manual` mode Enter or Space selects.                                     |
| R-149-5 | `AtlasTabsContent` MUST require `value`, have `role="tabpanel"`, `aria-labelledby` its tab and `tabindex="0"`. Inactive panels MUST be `hidden`, or unmounted when `unmountOnHide` is true; `forceMount` MUST keep a panel mounted.                                     |
| R-149-6 | Ids MUST be derived from `baseId` and the value, so server and client render the same ids.                                                                                                                                                                              |

## Design

**Files**

```
src/components/Tabs/
├── index.ts  # exports parts, props types
├── TabsRoot.vue  TabsList.vue  TabsTrigger.vue  TabsContent.vue
├── tabs.css  # @layer components { .atlas-tabs { … } }
└── tests/
```

**Usage**

```vue
<AtlasTabsRoot v-model="tab" activation-mode="manual">
  <AtlasTabsList aria-label="Account">
    <AtlasTabsTrigger value="profile">Profile</AtlasTabsTrigger>
    <AtlasTabsTrigger value="billing">Billing</AtlasTabsTrigger>
  </AtlasTabsList>
  <AtlasTabsContent value="profile">…</AtlasTabsContent>
  <AtlasTabsContent value="billing">…</AtlasTabsContent>
</AtlasTabsRoot>
```

> **D-149-1** Inactive panels stay mounted and `hidden` by default.
> _Reason:_ panel state (inputs, scroll) survives switching; apps opt into
> unmounting for heavy panels.

> **D-149-2** Roving focus, not `aria-activedescendant`. _Reason:_ real
> focus works with every screen reader and shows the native focus ring.

## Acceptance criteria

| ID       | Check                                                                                       | How it runs                                  |
| -------- | ------------------------------------------------------------------------------------------- | -------------------------------------------- |
| AC-149-1 | Arrow, Home and End move focus and skip disabled tabs, including right-to-left and vertical | `npm run test` in `packages/libs/atlas-vue/` |
| AC-149-2 | Automatic mode selects on focus; manual mode selects only on Enter or Space                 | component tests                              |
| AC-149-3 | Only the selected tab has `tabindex="0"`; panels link to tabs by id                         | component tests                              |
| AC-149-4 | Server-rendered and hydrated ids match                                                      | server-render test                           |
| AC-149-5 | Accessibility checks pass for horizontal, vertical and disabled-tab states                  | component tests with accessibility checks    |

## Risks

| Risk                          | Mitigation                        |
| ----------------------------- | --------------------------------- |
| Tabs used for page navigation | Docs say to use links for routes. |
