# SPEC-141: atlas-vue actions: Button and Link

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Phase    | Monorepo                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Assumes  | The `atlas-vue` package builds; the component family rules (one folder per family holding `index.ts`, its part components, `<family>.css` in `@layer components`, and `variants.ts` and `messages.ts` when needed; `Atlas<Family><Part>` names; `data-*` state; text through `useLocale().t` with keys declared on `AtlasMessages`; `domain-imports` lint); `AtlasPrimitive` from `@atlas-vue/primitive`; `useDelayedFlag` from `@atlas-vue/composables`; `useDisabledControl` (hard and soft disabled state, busy scope opt-out) exported by the Busy family |
| Delivers | `src/components/Button/`: `AtlasButton`; `src/components/Link/`: `AtlasLink`; each family exported from the root entry                                                                                                                                                                                                                                                                                                                                                                                                                                        |

## Context

A **button** runs an action or submits a form. A **link** goes somewhere.
Both are the most common controls in an app, and both must respect a
surrounding busy or disabled state: a button inside a submitting form must
not submit twice, and a disabled link must not navigate.

## Goals

- One button with four visual intents and four sizes.
- A loading state that blocks at once but shows a spinner only for slow work.
- A link that can be marked current or disabled without breaking semantics.

## Out of scope

- Router integration: `AtlasLink` renders a plain anchor, or the app's
  router link through `as` or `asChild`.
- Announcing work: a busy scope announces; a button does not.
- Menus and navigation lists.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                                                                                                   |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-141-1 | `AtlasButton` MUST take `intent` (`primary`, `secondary`, `outline`, `ghost`; default `primary`), `size` (`sm`, `md`, `lg`, `xl`; default `md`), `type` (default `button`, applied only to a native `button`), `disabled`, `loading`, `showDelay` (150 ms), `minDuration` (400 ms) and `ignoreBusy`, and render a native `button` by default. |
| R-141-2 | `loading` MUST block activation at once as a soft disabled state, and show the spinner and `data-loading` only after `showDelay`, for at least `minDuration`. The accessible name MUST not change while loading.                                                                                                                              |
| R-141-3 | The button MUST have slots `default` (label), `icon` (leading, sets `data-icon`), `trailing` (sets `data-trailing`) and `loading` (custom spinner, inside an `aria-hidden` span). With `asChild`, no spinner is rendered.                                                                                                                     |
| R-141-4 | The button MUST declare no emits; native events fall through to the rendered element.                                                                                                                                                                                                                                                         |
| R-141-5 | `AtlasLink` MUST take `href`, `active` and `disabled`, render an anchor by default, and emit `select(MouseEvent)` on an enabled click.                                                                                                                                                                                                        |
| R-141-6 | `active` MUST set `aria-current="page"`. `disabled` MUST remove `href`, set `aria-disabled="true"`, take the link out of the tab order and block the click.                                                                                                                                                                                   |
| R-141-7 | Both families MUST read hard and soft disabled state through `useDisabledControl` and not compute it themselves.                                                                                                                                                                                                                              |

## Design

**Files**

```
src/components/Button/
├── index.ts     # exports parts, props types, variants
├── Button.vue
├── button.css   # @layer components { .atlas-button { … } }
├── variants.ts  # cva(…)
└── tests/

src/components/Link/
├── index.ts  # exports parts, props types
├── Link.vue
├── link.css  # @layer components { .atlas-link { … } }
└── tests/
```

**Usage**

```vue
<AtlasButton intent="primary" :loading="saving" @click="save">
  <template #icon><AtlasIcon name="Save" /></template>
  Save
</AtlasButton>

<AtlasButton as-child intent="outline">
  <RouterLink to="/billing">Billing</RouterLink>
</AtlasButton>

<AtlasLink href="/docs" :active="route.path === '/docs'">Docs</AtlasLink>
```

> **D-141-1** `type` defaults to `button`, not the HTML default `submit`.
> _Reason:_ an accidental submit is a common bug; a submit button is
> declared on purpose.

> **D-141-2** A loading button stays focusable. _Reason:_ focus must not
> jump away from a control the user just pressed.

> **D-141-3** Button and Link are separate families. _Reason:_ they have
> different roles and keyboard models; a button styled as a link, or the
> reverse, is done with `asChild`.

## Acceptance criteria

| ID       | Check                                                                                                              | How it runs                                  |
| -------- | ------------------------------------------------------------------------------------------------------------------ | -------------------------------------------- |
| AC-141-1 | Every intent and size renders its class and `data-*` state                                                         | `npm run test` in `packages/libs/atlas-vue/` |
| AC-141-2 | A loading button ignores clicks at once; `data-loading` appears only after `showDelay` and stays for `minDuration` | component tests with fake timers             |
| AC-141-3 | Inside a busy scope a button is blocked; with `ignoreBusy` it is not                                               | component tests                              |
| AC-141-4 | A disabled link has no `href`, has `aria-disabled` and emits no `select`                                           | component tests                              |
| AC-141-5 | Accessibility checks pass for default, loading, disabled and active states                                         | component tests with accessibility checks    |

## Risks

| Risk                                                             | Mitigation                                                                   |
| ---------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Teams rely on the spinner to tell screen-reader users about work | Docs and the button's description say to use a busy scope for announcements. |
