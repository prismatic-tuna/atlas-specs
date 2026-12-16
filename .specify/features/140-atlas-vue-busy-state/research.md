# Research: atlas-vue busy and disabled state

**Feature**: `140-atlas-vue-busy-state` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

Technical context comes from the spec's Stack field and Design section. This file
records how that design meets the current `packages/libs/atlas-vue` code. The
findings come from reading the code only: no builds, tests, git or network
commands were run.

## Baseline: what already exists

| Spec item              | Current location                                                                                                                                                                                                                                                                                    | Status against the spec                                                                                                                                                                                                                                                                               |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AtlasBusyScope`       | `src/components/Busy/BusyScope.vue`                                                                                                                                                                                                                                                                 | Present. Class is `atlas-busy-scope`, but the spec's Design uses `.atlas-busy`.                                                                                                                                                                                                                       |
| Busy scope logic       | `src/composables/useBusy.ts` (`useBusyScope` creates a scope, `useBusy` reads one, plus `createBusyCounter` and `isPromiseLike`)                                                                                                                                                                    | Present, but in the wrong folder (it should be under `src/components/Busy/`). Adds a 5 s start-announcement throttle that the spec does not ask for.                                                                                                                                                  |
| `useDisabledControl`   | `src/composables/useDisabledControl.ts`                                                                                                                                                                                                                                                             | Present, but in the wrong folder. Reads the **form** context directly, which breaks D-140-2. Hard-disabled non-native elements get no `tabindex="-1"` (fails R-140-7). Returns `{ primitiveElement, controlAttrs, disabled }`, but the spec's usage needs `{ controlAttrs, onActivate, hard, soft }`. |
| `provideDisabledScope` | —                                                                                                                                                                                                                                                                                                   | Missing. `AtlasForm` calls `provideForm({ disabled })` instead, which does not combine with ancestors (fails R-140-5).                                                                                                                                                                                |
| Types                  | `src/types/busy.ts` (`BusyScopeProps`, `BusyScopeContext`, `BusyControlProps`)                                                                                                                                                                                                                      | Present. They stay where they are, since `@atlas-vue/types` is the shared types domain.                                                                                                                                                                                                               |
| `busy.css`             | One rule, `[data-busy][aria-disabled] { cursor: progress }`, in `src/styles/atlas-vue.css`                                                                                                                                                                                                          | No per-family file yet.                                                                                                                                                                                                                                                                               |
| `messages.ts`          | Key `busy.loading` in the central `atlasMessageKeys` (`src/locale/types.ts`)                                                                                                                                                                                                                        | No per-family file yet. `src/tests/locale/useLocale.keys.test.ts` maps `busy` to `composables/useBusy.ts`.                                                                                                                                                                                            |
| Tests                  | `src/tests/components/Busy/BusyScope.test.ts`, `src/tests/composables/useBusy.test.ts`, `src/tests/composables/useDisabledControl.test.ts`                                                                                                                                                          | Present. These need to move or be extended.                                                                                                                                                                                                                                                           |
| Docs                   | `docs/components/Busy.md`                                                                                                                                                                                                                                                                           | Present. It needs updating in the same PR.                                                                                                                                                                                                                                                            |
| Callers                | 18 control files call `useDisabledControl`. `useFieldControl` (`src/composables/useField.ts`) wraps it for Input, Textarea, Select, Switch, Checkbox and FileUploadRoot. `AtlasForm` and `src/builder/AtlasBuilder.ts` use the busy scope. `isPromiseLike` is used by Form and three builder files. | These callers must follow the move.                                                                                                                                                                                                                                                                   |

No existing family has a per-family `<family>.css` or `messages.ts` yet, even
though the spec's Assumes field describes that convention. This feature would be
the first to use it.

---

## R1. Where the Busy family can live under the `domain-imports` lint (blocking)

**Problem.** `eslint.config.js` (`atlasComponentImports`) lets a component
family import only:

- its own folder
- `@atlas-vue/primitive`, `composables`, `types`, `utils` and `locale`
- `@atlas-vue/components/Icons` and `@atlas-vue/components/Link`

Composables may not import component families, and deep imports are banned.
The spec puts `useDisabledControl`, `useBusyScope` and `provideDisabledScope` in
`src/components/Busy/` and has every control family call them. Under the current
lint, **no other family can import `@atlas-vue/components/Busy`**. Also,
`useFieldControl` in `composables` cannot call it without creating an import
cycle: Busy imports `@atlas-vue/composables`, and that barrel re-exports `useField`.

**Decision.** Make Busy a layer-0 family, at the same level as Icons and Link:

1. In `eslint.config.js`, widen the allow-list from
   `components/(?:Icons|Link)$` to `components/(?:Icons|Link|Busy)$`, and update
   its message. Add a case to `eslint-rules/domain-imports.test.js`:
   - a family may import `@atlas-vue/components/Busy`;
   - a deep path such as `@atlas-vue/components/Busy/useDisabledControl` is still rejected.
2. Busy itself imports only `vue`, `@atlas-vue/primitive`, `@atlas-vue/composables`
   (`createContext`, `useDelayedFlag`, `useAnnouncer`), `@atlas-vue/locale`,
   `@atlas-vue/types` and `@atlas-vue/utils`. This keeps it a valid layer-0 family.
3. `useFieldControl` stops calling `useDisabledControl`. It returns field state
   only, including `disabled` and `required` as sources. The six field families
   call `useDisabledControl` from `@atlas-vue/components/Busy` themselves and merge
   the two attribute sets. This removes the only composables → Busy dependency, so
   no cycle exists.
4. `src/builder/AtlasBuilder.ts` imports `injectBusyScopeOptional` from
   `@atlas-vue/components/Busy`. The builder rule allows family entry points; verify
   this with `npm run lint` in CI.

**Rationale.** This is the smallest change that delivers the spec's file layout
and keeps the lint's purpose: families still cannot reach into one another, and
Busy depends only on layer-0 modules.

**Alternatives considered.**

- _Keep the logic in `src/composables/` and re-export it from Busy_: rejected,
  because it does not meet the spec's Delivers field (all of the code in
  `src/components/Busy/`).
- _Re-export Busy from `@atlas-vue/composables`_: rejected, because it creates a
  module cycle (Busy → composables → Busy).
- _Allow deep imports into Busy_: rejected, because the lint's deep-path ban
  applies everywhere.

**Needs owner confirmation.** This changes the repository-level lint config,
outside the package. Get the owner's agreement before implementation starts.

## R2. Public API names

**Decision.**

| Name                                    | Role                                                                                                                                                                     | Exported from               |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------- |
| `AtlasBusyScope`                        | Component                                                                                                                                                                | Family entry and root entry |
| `useBusyScope()`                        | Reads the nearest busy scope as `{ busy, blocked, track }`. Throws outside a scope (via `createContext`), so it fails closed under G-3.                                  | Family entry and root entry |
| `provideBusyScope(options)`             | Creates and provides a scope and returns `{ busy, blocked, track, loading, attrs }`. Replaces today's `useBusyScope(options)`. Used by `AtlasBusyScope` and `AtlasForm`. | Family entry only           |
| `injectBusyScopeOptional()`             | Reads the nearest scope, or `undefined`. Used by `useDisabledControl` and the builder.                                                                                   | Family entry only           |
| `provideDisabledScope(disabled)`        | Marks descendants disabled (see R4).                                                                                                                                     | Family entry and root entry |
| `useDisabledControl(disabled, options)` | Computes hard and soft state (see R3).                                                                                                                                   | Family entry and root entry |

`useBusy` is removed from the root entry, because `useBusyScope()` replaces it.
This is a breaking API rename. Record it in `docs/components/Busy.md` and in the
package changelog, if the package has one.

**Rationale.** R-140-2 requires `useBusyScope()` to _expose_ the scope. That makes
it the reader. Naming the creator `provideBusyScope` matches `provideDisabledScope`.

**Alternative considered.** Keeping `useBusyScope(options)` as the creator:
rejected, because it contradicts R-140-2.

## R3. `useDisabledControl` return shape and gaps

**Decision.** It returns `{ primitiveElement, controlAttrs, onActivate, hard, soft }`.

- `hard` replaces `disabled`. Callers that read `disabled` are updated in the
  same change: TabsTrigger, RadioGroupItem and the field families. There is no
  alias.
- `onActivate(handler)` wraps a handler so it does nothing while the control is
  `hard` or `soft`. Families with their own keyboard activation on non-native
  elements use it.
- **R-140-7 gap:** for hard state on a non-native element, add `tabindex: -1`
  next to `aria-disabled`.
- **R-140-6:** keep `hard = toValue(disabled) ?? disabledScope?.disabled.value ?? false`,
  so an explicit `false` opts the control back in.
- **R-140-9:** keep reading the rendered element in `onMounted` and `onUpdated`.

**Risk found.** `useFieldControl` passes `props.disabled ?? field?.disabled.value`.
If the field context gives `false` rather than `undefined` when a field is not
disabled, field controls would opt out of an ancestor disabled scope. Pass
`undefined` unless the field or control sets `disabled` explicitly. Add a test:
a form-disabled Input inside an unset Field must be hard-disabled.

## R4. Disabled scope (R-140-5, D-140-2)

**Decision.** Add `disabledScope.ts`, built on its own `createContext`.

```text
provideDisabledScope(disabled: MaybeRefOrGetter<boolean | undefined>)
  → { disabled: Readonly<Ref<boolean>> } = own || parent?.disabled
```

- `AtlasForm` swaps `provideForm({ disabled })` for `provideDisabledScope(() => props.disabled)`.
- `useDisabledControl` injects the disabled scope (optional) instead of the form context.
- `useForm.ts`, `provideForm`, `injectFormOptional` and `FormContext` have no
  other readers, so delete them.

**Rationale.** Nested scopes then combine with OR, and Busy never imports a form
family.

## R5. Announcement throttle (R-140-4)

**Decision.** Remove the 5 s `startAnnouncementThrottle` from the scope logic.
`busyLabel` is announced once each time the delayed flag turns on. `doneLabel`
is announced when `busy` ends, only if a start announcement was made and no
tracked promise rejected.

**Rationale.** R-140-4 and D-140-3 already prevent chatter through `showDelay`
and `minDuration`. The throttle hides real, separate busy periods from screen
reader users, and the spec does not ask for it.

**Alternative considered.** Keeping the throttle: rejected because it goes
beyond the spec. If the owner wants it, it needs a spec change.

## R6. Soft-state input matrix (R-140-8)

The current handlers already cover the matrix. Keep them, and give every row a
test:

| Element kind                                                   | How activation is blocked                                                                                                                  | Value kept |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ---------- |
| Click-like (`button`, non-native, checkbox, file, radio click) | `click` capture: `preventDefault` and `stopImmediatePropagation`. Enter and Space on native buttons fire `click`, so they are blocked too. | Yes        |
| Text (`textarea`, `input` text-like types)                     | `readonly` blocks typing and paste. Read-only inputs are still in `FormData`.                                                              | Yes        |
| `select`, `range`, `color`                                     | `mousedown` and `pointerdown` capture, plus keydown `preventDefault`, except Tab and Escape                                                | Yes        |
| Radio arrow keys                                               | Keydown `preventDefault` for arrow keys                                                                                                    | Yes        |

`aria-disabled="true"` and `data-busy` are set while soft. `aria-busy` is set
only for the control's own `busy`. This is kept behaviour and does not conflict
with the spec.

## R7. `busy.css` and the class name

**Decision.**

- Add `src/components/Busy/busy.css` containing
  `@layer components { .atlas-busy { … } [data-busy][aria-disabled] { cursor: progress } }`.
- Remove the matching rule from `src/styles/atlas-vue.css` and pull the family
  file in with `@import`, at the place where the Busy rules were.
- Rename the scope class from `atlas-busy-scope` to `atlas-busy`.

**Rationale.** This follows the spec's Design. Renaming the class breaks consumer
CSS, so document it in `docs/components/Busy.md`.

**Verify in CI.** The built CSS still contains the rule inside the `components`
layer, and no new file shows up in the package output that `lint:package` rejects.

## R8. `messages.ts` and locale keys

**Decision.**

- Add `src/components/Busy/messages.ts` holding the `busy.loading` key and its
  default `"Loading"`. The key stays in the central `atlasMessageKeys` list.
- Update `folderOf.busy` in `src/tests/locale/useLocale.keys.test.ts` from
  `composables/useBusy.ts` to `components/Busy/`.
- All `t()` calls go through `useLocale().t`.

## R9. Where tests live

**Decision.** Put the tests under `src/tests/components/Busy/`, not in the
`src/components/Busy/tests/` folder shown in the spec's Design tree. Move the
current `useBusy.test.ts` and `useDisabledControl.test.ts` there.

**Rationale.** The package rule (`packages/libs/atlas-vue/AGENTS.md`) says
"put tests in `src/tests`", and the existing Busy test is already there. The
spec's tree reads as "this family's tests", and the package's place for those is
`src/tests`.

## R10. Accessibility checks (AC-140-6)

**Finding.** There is no accessibility checker in `atlas-vue`. Neither `axe` nor
`vitest-axe` appears in `package.json` or the tests.

**Decision.** Add `axe-core` as an exact-pinned **devDependency** and commit the
updated root lockfile (G-7). Run it against the jsdom DOM for the idle, busy,
soft-blocked and hard-disabled states. Runtime dependencies stay
Vue + class-variance-authority + clsx + ts-pattern.

**Alternative considered.** Relying on Storybook a11y in `@atlas/storybook-vue`:
rejected as the only check, because AC-140-6 says these are component tests.

## R11. Where checks run

**Decision.** Every build, test, lint and size check for this feature runs on
**GitHub-hosted Actions** (constitution G-1, root `AGENTS.md`).

`packages/libs/atlas-vue/AGENTS.md` says "CI is currently disabled; these local
checks are the gate". That conflicts with the higher-priority rules, and they
win. If hosted Actions is unavailable, queue the work or escalate it. Do not
run the checks on agent compute, the retired `atlas-sandbox` VM or the shared
GKE cluster.

**Size caps.** Moving code into Busy and adding `provideDisabledScope` changes
the builder and consumer bundles. Run both size tests. If a cap is exceeded,
report the exact bytes to the owner, and never raise the cap (D59).

## Open items for the owner

1. Confirm R1, the change to the repo-level `eslint.config.js` allow-list. This
   blocks implementation.
2. Confirm R5, removing the 5 s announcement throttle.
3. Confirm R10, adding `axe-core` as a pinned devDependency.

None of these breaks the constitution. They are design choices this plan makes
where the approved spec meets the existing code.
