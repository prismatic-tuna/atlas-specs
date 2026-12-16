# Contract: tenant switcher UI (`src/components/TenantSwitcher.vue`)

Owner: `@atlas/admin-portal`. Rendered in the authenticated header of `App.vue`.

## Rendering

| Element        | Rule                                                                                          | Req     |
| -------------- | --------------------------------------------------------------------------------------------- | ------- |
| Control        | `AtlasSelect` (native `<select>`) with accessible name `Tenant`.                              | R-161-7 |
| Options        | One per `session.memberships`, in order. Text is `label \|\| tenantId`, value is `tenantId`.  | R-161-7 |
| Current tenant | The option whose value is `tenant.currentTenantId` is `selected`.                             | R-161-7 |
| Logo           | The current tenant's `logoUrl` is shown as `<img alt="">` (decorative) and hidden on `error`. | R-161-7 |
| Disabled       | While `session.busy`.                                                                         | —       |
| Empty          | Not rendered when there are no memberships.                                                   | G-3     |

## Interaction

- Keyboard: Tab focuses the control. Arrow keys, Home, End and type-ahead
  change the selection (native behaviour). Selecting calls
  `session.selectTenant(value)`, which calls `tenant.setTenant(value)`.
- If a switch is rejected, fails or is superseded, the control shows the
  committed tenant again (`AtlasSelect` restores the native value from the
  model).

## Accessibility check (AC-161-5)

The component test mounts the switcher with two or more memberships, one with
no label and one with a logo. It runs `axe-core` against the mounted element
with `color-contrast` disabled, because jsdom has no layout, and expects
**zero violations**. It also asserts the accessible name, the option text
fallback and the `selected` current option.
