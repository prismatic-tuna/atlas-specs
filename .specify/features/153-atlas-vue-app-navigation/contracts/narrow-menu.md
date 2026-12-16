# Contract: narrow-screen menu (shared by all three frames)

**Feature**: `153-atlas-vue-app-navigation` | Requirements: R-153-3, R-153-4, R-153-6 | ACs: AC-153-1, -2, -3, -5, -6

## State machine

Built with `createMachine` / `useMachine` from `@atlas-vue/composables`.
`state` is exposed as `data-state` on the frame root and the panel.

```
            OPEN | TOGGLE
   ┌────────┐ ───────────────▶ ┌──────┐
   │ closed │                  │ open │
   └────────┘ ◀─────────────── └──────┘
        CLOSE{reason} | TOGGLE
```

| From     | Event                                    | To       | Notes                                                                                                                  |
| -------- | ---------------------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------- |
| `closed` | `OPEN`, `TOGGLE`                         | `open`   | Toggle click, or `menuOpen` set to `true` from outside                                                                 |
| `open`   | `TOGGLE`                                 | `closed` | Programmatic only (the toggle is inert while the modal is open); handled like reason `external`                        |
| `open`   | `CLOSE { reason: "escape" }`             | `closed` | Native `cancel` event, `preventDefault`ed and forwarded                                                                |
| `open`   | `CLOSE { reason: "close-button" }`       | `closed` | Close button inside the panel                                                                                          |
| `open`   | `CLOSE { reason: "link" }`               | `closed` | Activation of an enabled `a[href]` in the panel's navigation/products region. The default navigation is not prevented. |
| `open`   | `CLOSE { reason: "breakpoint" }`         | `closed` | Viewport crossed to `≥ md` while open                                                                                  |
| `open`   | `CLOSE { reason: "external" }`           | `closed` | `menuOpen` set to `false` from outside                                                                                 |
| any      | an event that leaves the state unchanged | —        | ignored                                                                                                                |

### Effects

| Hook          | Effect                                                                                                                                                                                                                                                         |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| entry `open`  | Emit `update:menuOpen(true)`. Mount panel contents. After the next DOM update: `useTopLayer().push(dialog)`, `dialog.showModal()`, focus the close button. Add the `md` `matchMedia` listener.                                                                 |
| exit `open`   | Remove the `matchMedia` listener. `dialog.close()`, `useTopLayer().pop(dialog)`. Unmount panel contents. Emit `update:menuOpen(false)`. Return focus to the toggle. For reason `external`, only return focus if `document.activeElement` was inside the panel. |
| scope dispose | Exit runs: the dialog is closed and the top layer is popped, so nothing is left behind.                                                                                                                                                                        |

### Invariants (checked in tests)

1. The page outside the open panel is inert (native modal), so Tab and
   Shift+Tab cycle inside the panel (AC-153-2, browser).
2. Escape closes and focus returns to the toggle (AC-153-2, browser).
3. Clicking a link closes the menu. Clicking a disabled item does not
   (AC-153-3).
4. The toggle's `aria-expanded` always equals `state === "open"`.
   `aria-controls` always points at the `dialog` id, which is always in the
   DOM.
5. Ids on the panel surface never equal ids on the wide surface (R-153-6).
6. `defaultMenuOpen: true` opens once after mount. Later changes to it are
   ignored.
7. Locale or prop changes to `menuLabel`/`closeLabel` show up right away
   (AC-153-4).
8. Accessibility checks pass in all four combinations: 360 px and 1280 px,
   each with the menu open and closed (AC-153-5).
