# Research: atlas-vue Toast

Technical context comes from the spec's **Stack** field and **Design** section. The
existing code in `packages/libs/atlas-vue` was read (not run) to find the starting
point. No NEEDS CLARIFICATION items remain. Every open design point is settled
below. Preconditions that must hold before implementation starts are listed in
R-0; the items the owner should confirm are listed at the end.

## R-0 Starting point and preconditions

**Findings** (read-only survey of `packages/libs/atlas-vue/src`):

- A Toast family **already exists** in `src/components/Toast/`: `ToastProvider.vue`,
  `ToastViewport.vue`, `ToastViewportItem.vue`, `ToastRoot.vue`, `ToastTitle.vue`,
  `ToastDescription.vue`, `ToastAction.vue`, `ToastClose.vue`, `context.ts`,
  `index.ts`. It is exported from `src/components/index.ts`.
- `useToast`, `injectToastContext` and `provideToastContext` live in
  `src/composables/useToast.ts` and are exported from `@atlas-vue/composables` and
  (for `useToast`) the root `src/index.ts`.
- Props and context types live in `src/types/toast.ts`. Styles live in the shared
  `src/styles/atlas-vue.css` (`.atlas-toast-*`). Message keys `toast.label` and
  `toast.closeLabel` are in the central `atlasMessageKeys` array in
  `src/locale/types.ts`. Two tests exist in `src/tests/components/Toast/`.
- Gaps against the spec:
  - `ToastRoot` uses an inline machine whose visibility region has only `open` and
    `closed`; there is no `closing` state, so exit animations cannot finish before
    removal (R-150-4).
  - There is no `machine.ts`, `toast.css`, `variants.ts` or `messages.ts` in the
    family folder, and `useToast.ts` is not in the family folder (Design).
  - `ToastViewportItem.vue` is not in the Design file list.
  - Both live regions (polite and assertive) are rendered by the viewport; D-150-3
    gives only the assertive region to the viewport.
  - `useToast()` outside a provider throws the generic `createContext` message
    (`Use this part inside <AtlasToastProvider>: context missing`), which names a
    "part", not the hook.
- Not present in the code yet, but listed under the spec's **Assumes**: the
  `AtlasMessages` interface, per-family `<family>.css`/`variants.ts`/`messages.ts`
  conventions, the `domain-imports` lint rule, `jsdom` and `axe-core` as
  `atlas-vue` devDependencies, and an accessibility test helper. `vitest.config.ts`
  currently uses `environment: "node"`.

**Decision**: Treat this as a **migration in place** of the existing family to the
Design layout, not a rewrite. Reuse code that already meets a requirement (queue,
`max` slicing, pause inputs, Escape, top-layer viewport, `ignoreBusy` defaults).

The Assumes items are **preconditions owned elsewhere**. The first implementation
task checks that they have landed on the task branch: `AtlasMessages`, the family
layout rules, `domain-imports`, `jsdom`/`axe-core` devDependencies and the
accessibility helper. If any is missing, stop and escalate to the owner. Do not
build them inside this feature.

**Rationale**: The spec assumes them, and the constitution (G-8) gives each spec
one concern. Building the locale or lint infrastructure here would mix concerns and
race the work that owns it.

**Alternatives considered**: A greenfield rewrite (throws away working, reviewed
code for no gain). Adding the missing infrastructure here (violates G-8).

## R-1 Family layout

**Decision**: Match the Design tree exactly:

- `useToast.ts` moves from `src/composables/` into `src/components/Toast/`. It owns
  the provider `createContext` pair. `@atlas-vue/composables` stops exporting
  `useToast`, `injectToastContext` and `provideToastContext`. The root entry keeps
  exporting `useToast`, now from the Toast family.
- `context.ts` (root context) stays as an internal file. The Design's file list
  shows required files; an internal context file is the established family pattern
  (Popover, Tooltip) and is not exported.
- `ToastViewportItem.vue` is folded into `ToastViewport.vue` as the default slot
  content. The Design does not list it, and it is not a public part.
- `.atlas-toast-*` rules move from `src/styles/atlas-vue.css` into `toast.css` inside
  `@layer components`.
- Props and context types move next to the parts and are re-exported from the
  family `index.ts`. `src/types/index.ts` keeps re-exporting them only if the
  family rules require a central types barrel; otherwise the re-export is removed.

**Rationale**: The Design is the approved layout, and the family rules put a
family's code, styles, variants and messages in its folder.

**Alternatives considered**: Leaving `useToast` in composables (contradicts the
Design and makes composables import a component family's types).

## R-2 Queue and `max`

**Decision**: The provider keeps an ordered array of `ToastRecord`s
([data-model.md](./data-model.md)). The viewport shows the first `max` records;
the rest wait. `toast()` appends and returns an id (`useAtlasId("toast")` prefix
plus a counter). The id is unique per provider and SSR-stable. When a visible
toast is removed, the next queued one becomes visible and starts its own timer and
announcement at that moment, not when it was queued.

**Rationale**: R-150-1 and R-150-3. Starting the timer only when shown gives
queued toasts the full reading time.

**Alternatives considered**: Dropping toasts beyond `max` (loses messages);
starting timers on enqueue (queued toasts could expire unseen).

## R-3 `dismiss(id)` and the exit animation

**Decision**: `dismiss(id)` does different things by state:

- **Queued** (not yet visible): the record is removed at once.
- **Visible and open**: the record's `open` flag becomes `false`. Its root receives
  `CLOSE`, goes to `closing`, and goes to `closed` when the exit animation finishes.
  On `closed` the root emits `update:open(false)` and the record is removed.
- **Unknown id** or already `closing`: nothing happens.

"Exit animation finished" means: after the `closing` state is rendered
(`data-state="closing"`), wait for `Promise.allSettled(el.getAnimations().map(a =>
a.finished))`. If `getAnimations` is missing (jsdom) or returns nothing (no CSS
animation, or `prefers-reduced-motion`), go to `closed` on the next tick.

**Rationale**: R-150-4 requires the exit animation to finish before removal.
`getAnimations()` covers both CSS transitions and animations without listening for
`animationend`/`transitionend`, which never fire when there is no animation.

**Alternatives considered**: `animationend` listeners (hang when no animation runs;
need a timeout fallback); a fixed exit delay (wrong for custom styles).

## R-4 Root state machine (`machine.ts`)

**Decision**: `machine.ts` exports a factory built with `createMachine` from
`@atlas-vue/composables`. It has two parallel regions:

- `visibility`: `open` → `closing` → `closed` (`CLOSE`, `EXPIRE` go from `open` to
  `closing`; `EXITED` goes from `closing` to `closed`; `OPEN` goes from `closed` or
  `closing` back to `open`).
- `timer`: `idle`, `running`, `paused`, `expired`, with context `remaining` (ms).

`AtlasToastRoot` runs it with `useMachine`. `data-state` reflects only the
`visibility` region (`open`, `closing`, `closed`); `data-timer` reflects the timer
region. The full transition table is in [data-model.md](./data-model.md).

**Rationale**: R-150-4 names the three states. A separate timer region keeps pause
and resume independent of visibility, as the existing code already does.

**Alternatives considered**: One flat machine with states like `open-paused`
(state explosion); keeping the machine inline in `ToastRoot.vue` (Design asks for
`machine.ts`, which also makes it testable without mounting).

## R-5 Timer pause and resume

**Decision**:

- The provider tracks `windowFocused` with `window` `blur`/`focus` listeners added
  in `onMounted` and removed in `onBeforeUnmount`. The initial value is
  `document.hasFocus()` on the client and `true` during SSR.
- The viewport tracks `regionPaused` as hovered (`pointerenter`/`pointerleave`) or
  focus-within (`focusin`; `focusout` checks `relatedTarget`).
- Each root derives `paused = regionPaused || !windowFocused` and sends `PAUSE` or
  `RESUME`.
- `running` stores `startedAt = Date.now()` on entry and sets one `setTimeout` for
  `remaining`. `PAUSE` subtracts the elapsed time from `remaining` and clears the
  timeout. `RESUME` starts a new timeout with what is left.
- `duration: Infinity` (or any non-finite value) never sets a timeout. Duration
  comes from the root prop, then the record, then the provider (default 5000 ms).
- A toast that becomes visible while `paused` is true starts in `paused`.

**Rationale**: R-150-5 and AC-150-2. `Date.now()` and `setTimeout` are both driven
by Vitest fake timers, so tests are exact.

**Alternatives considered**: `document.visibilitychange` as well as `blur` (the
spec names window blur only; a hidden tab also blurs the window); a
`requestAnimationFrame` countdown (not needed, and harder to fake).

## R-6 Announcements

**Decision** (D-150-1, D-150-3):

- **Polite** (`neutral`, `success`): through the shared polite announcer,
  `useAnnouncer` from `@atlas-vue/composables`, created once by the provider.
- **Assertive** (`danger`): through a visually hidden `role="alert"` /
  `aria-live="assertive"` / `aria-atomic="true"` region that `AtlasToastViewport`
  renders inside its top-layer host. The provider holds the region's text; the
  viewport renders it.
- Text is the toast's title and description text joined with `". "`, read from the
  rendered title/description elements when the root enters `open` and is visible.
- The assertive region is cleared, then written on the next tick, then cleared
  after 1000 ms, the same pattern as `useAnnouncer`. Several danger toasts in the
  same tick are joined into one message.
- Toast roots are not live regions themselves (no `role="status"` on `li`), so text
  is never read twice.
- Nothing in the announce path calls `focus()`.

**Rationale**: R-150-6 and AC-150-3. The shared announcer is polite only, so the
viewport owns the one assertive region (D-150-3). Rendering it inside the top-layer
host keeps it audible while a modal dialog is open.

**Alternatives considered**: Keeping both regions in the viewport (duplicates the
shared announcer, against D-150-3); `aria-live` on each toast (double reading and
unreliable for nodes inserted together with the region).

## R-7 Action `altText`

**Decision**:

- `ToastActionProps.altText: string` is **required** (no `?`), so
  `<AtlasToastAction>` without it fails `vue-tsc` (AC-150-4). A type-level test uses
  `// @ts-expect-error` on a missing `altText`; `npm run typecheck` checks the test
  tsconfig as well.
- `useToast().toast({ action })` keeps `altText?` (R-150-2). When it is missing,
  the default viewport passes `label` as `altText`, so the rule "starts with its
  visible label" still holds.
- The action renders `aria-label="altText"`. In development builds the action warns
  once through the existing dev-warning utility when `altText` does not start with
  the visible label (label-in-name, WCAG 2.5.3).
- Click runs the caller's `onClick`, then closes the toast.
- Action and Close set `ignoreBusy: true` by default through `useDisabledControl`,
  as the code does today.

**Rationale**: R-150-7, D-150-2.

**Alternatives considered**: Rendering `altText` as visually hidden extra text
instead of `aria-label` (two names to keep in sync; `aria-label` with the label as
prefix is the simpler, testable rule).

## R-8 Close and Escape

**Decision**: `AtlasToastClose` renders `as: "button"`, `type="button"`, with
`aria-label` = `label` prop or `t("toast.closeLabel")` ("Close"), and the default
slot `<AtlasIcon name="X" />` (the icon is `aria-hidden`). Each root has
`tabindex="0"` and handles `keydown.escape` (prevent default, stop propagation) by
sending `CLOSE`. Escape pressed on an action or close button bubbles to the root
and also dismisses. Focus is not moved on close. If the closed toast held focus,
focus moves to the next toast in the viewport, or to the viewport itself if none
remain, so focus is never lost to `body`.

**Rationale**: R-150-8. Moving focus only when the focused element is being removed
does not break R-150-6, which is about announcements.

**Alternatives considered**: Returning focus to the element focused before the
viewport (needs tracking across the app; not asked for).

## R-9 Top layer

**Decision**: Keep the current viewport approach. Use `useTopLayer().host` with a
`<Teleport>` so the viewport follows an open modal dialog's top-layer host. Where
`showPopover` exists, the viewport sets `popover="manual"` and calls `showPopover()`,
again after a host change. The viewport is `hidden` while it has no visible toast
and no slot content.

**Rationale**: R-150-3 ("in the top layer"). The existing code already passes the
"no default box" test.

## R-10 Variants and styles

**Decision**:

- `variants.ts` exports `toastVariants = cva("atlas-toast", { variants: { variant:
{ neutral, success, danger } }, defaultVariants: { variant: "neutral" } })` and
  its `VariantProps` type.
- The root also sets `data-variant` and `data-state` so CSS and Tailwind data
  variants can target them.
- `toast.css` holds `.atlas-toast*` rules in `@layer components`, using only
  `--atlas-*` tokens, with enter and exit keyframes on `[data-state=open]` and
  `[data-state=closing]`, both off under `prefers-reduced-motion: reduce`.
- `[data-state=closed]` roots are `hidden`.

**Rationale**: Stack (class-variance-authority 0.7, Tailwind CSS 4) and the family
rules.

## R-11 Messages

**Decision**: `messages.ts` declares `toast.label` ("Notifications") and
`toast.closeLabel` ("Close") on `AtlasMessages` and exports their defaults. Parts
read them only through `useLocale().t`. The keys move out of the central list only
in the way the family rules prescribe.

**Rationale**: R-150-1, R-150-8 and the family rules. Precondition: `AtlasMessages`
exists (R-0).

## R-12 `useToast()` outside a provider

**Decision**: `useToast()` uses the optional injector and throws
`Error("useToast() must be called inside <AtlasToastProvider>")` when no provider
is found. Parts keep the standard `createContext` error.

**Rationale**: R-150-2 asks for a clear error; G-3 (fail closed).

## R-13 Tests and acceptance checks

**Decision**:

- Tests live in `src/components/Toast/tests/`, as the Design shows. The two
  existing tests move there from `src/tests/components/Toast/`.
- DOM tests opt in with `// @vitest-environment jsdom` (jsdom 27). SSR tests keep
  `renderToString`.
- Fake timers (`vi.useFakeTimers()`) cover durations, pauses and the
  announcement ticks.
- Accessibility checks use the shared helper from the family rules (axe-core,
  WCAG A/AA tags, `color-contrast` off in jsdom). They run for each variant, with and
  without an action, open and closing.
- A type test covers AC-150-4.

**Mapping**: see the AC table in [quickstart.md](./quickstart.md).

**Rationale**: The Design and the Stack field.

**Owner check**: the package guide (`packages/libs/atlas-vue/AGENTS.md`) says to put
tests in `src/tests`. The approved Design says `src/components/Toast/tests/`. This
plan follows the approved Design. If the lint rules reject that location, stop and
ask the owner; do not pick a location silently.

## R-14 Where checks run

**Decision**: Every build, test, typecheck, lint and size check runs on
**GitHub-hosted Actions runners** only (G-1, root `AGENTS.md`). If hosted Actions is
unavailable, queue or escalate. Do not run checks on agent compute, a developer
machine, the retired `atlas-sandbox` VM, or the shared GKE cluster.

**Owner check**: `packages/libs/atlas-vue/AGENTS.md` says "CI is currently disabled;
these local checks are the gate". That conflicts with the constitution and the
root `AGENTS.md`. The constitution governs, so this plan does not use local runs as
the gate. The owner should reconcile the package guide.

## R-15 Size caps and docs

**Decision**: Run both bundle-size tests on hosted CI. Toast is not in the builder
or flags chunks, so no change is expected. If a cap is exceeded, report the exact
bytes to the owner and never raise a cap. Update `docs/components/Toast.md` in the
same PR: the API, the queue and timing rules, the `altText` rule, and the Risks
mitigation (blocking errors belong in inline messages or a dialog, not toasts).

## Items for owner confirmation

1. Test location: Design (`Toast/tests/`) or package guide (`src/tests/`) (R-13).
2. Package guide "CI disabled, local checks are the gate" against G-1 (R-14).
3. Whether `src/types/index.ts` keeps re-exporting Toast types after the move (R-1).
4. The R-0 preconditions (`AtlasMessages`, family rules, `domain-imports`, jsdom,
   axe-core helper) must be on the task branch before implementation.
