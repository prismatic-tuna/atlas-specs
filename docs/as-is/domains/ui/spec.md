# DOM-UI · Current behavior

Vue components, router integration and the shared palette filter. These local helpers require no roles. Only the router delegates permission decisions to configured gates. Story assertions specify the example, not a guarantee about every host. UI-004 maps to counter tests only. Announcement coverage remains unverified.

Evidence at a5450f3. VERIFIED means directly observed in source. Test paths identify related static evidence only. Actors and purposes describe likely use.

## FEAT-UI-001 · Validate form fields

- **Purpose and actors.** Form authors give users immediate feedback before submission.
- **Preconditions and trigger.** The builder supplies a value, trust mode and field constraints to checkFieldRules.
- **Main flow.** Check emptiness first, then length, numeric bounds and trusted patterns. Map schema paths against active names.
- **Alternative.** An optional empty field returns without an error. Invalid regular expressions are ignored.
- **Failure.** The first failed check returns a translatable error. An untrusted pattern triggers a warning and is skipped.
- **Postconditions, state and side effects.** Returns one local error or undefined. Persistence and server validation belong to the caller.

```text
ID: REQ-UI-001
Title: Validate form fields
Status: VERIFIED
Confidence: HIGH

Description:
  BR-UI-001 — A required empty value yields builder.required. Pattern enforcement depends on schema trust.

Acceptance Criteria:
  Given a required field
  When the input is an empty string
  Then the result identifies builder.required.

Evidence:
  - File: packages/libs/atlas-vue/src/builder/validate.ts
    Symbol: checkFieldRules, issuePathToFieldName
    Lines: 68-154

Test: packages/libs/atlas-vue/src/tests/builder/validate.test.ts

Related Requirements:
  - REQ-UI-005

Open Questions:
  - Which consumers supply untrusted schemas?
```

## FEAT-UI-002 · Decide guarded navigation

- **Purpose and actors.** Application developers limit route visibility according to session, permission and flag gates.
- **Preconditions and trigger.** An installed atlasGuard receives navigation matching route or component rules.
- **Main flow.** Evaluate checks across matched records. Allow when none deny or wait. Await readiness once for pending gates and evaluate again.
- **Alternative.** Concurrent denials prioritize unauthenticated, then forbidden, then flag-off.
- **Failure.** A thrown check or residual wait yields forbidden. A rejected readiness promise still leads to reevaluation.
- **Postconditions, state and side effects.** The guard may call onDenied to cancel or redirect. This decision grants no server access.

```text
ID: REQ-UI-002
Title: Decide guarded navigation
Status: VERIFIED
Confidence: HIGH

Description:
  BR-UI-002 — The navigation decision fails closed on a second wait. Gate logic comes from application factories.

Acceptance Criteria:
  Given a gate returning wait
  When readiness settles and the gate still returns wait
  Then decide returns forbidden.

Evidence:
  - File: packages/libs/atlas-vue/src/router/index.ts
    Symbol: REASONS, ask, evaluate, decide, atlasGuard
    Lines: 9-154

Test: packages/libs/atlas-vue/src/tests/router/router.test.ts

Related Requirements:
  - REQ-ACCESS-002

Open Questions:
  - Which portals install these gates separately from custom session guards?
```

## FEAT-UI-003 · Display a button with an icon

- **Purpose and actors.** Component authors check accessible labeling of a decorated action.
- **Preconditions and trigger.** Storybook mounts WithIcon with a Plus icon and an Add item text slot.
- **Main flow.** AtlasButton renders the icon before the text. The play function locates the button by role and text and checks the decorative SVG.
- **Alternative.** Without the icon slot the marker is undefined. A trailing slot uses a separate marker.
- **Failure.** Missing accessible name, icon marker or expected SVG attributes fail the play assertions.
- **Postconditions, state and side effects.** Slot presence sets DOM attributes. The play checks read rendered state without sending a form.

```text
ID: REQ-UI-003
Title: Display a button with an icon
Status: VERIFIED
Confidence: HIGH

Description:
  BR-UI-003 — WithIcon expects the accessible name Add item and an aria-hidden large SVG.

Acceptance Criteria:
  Given the WithIcon story
  When its play assertions run
  Then the Add item button has data-icon and its SVG has aria-hidden=true and data-size=lg.

Evidence:
  - File: packages/libs/atlas-vue/src/components/Buttons/Button.vue
    Symbol: AtlasButton
    Lines: 36-62
  - File: apps/storybook-vue/src/stories/Button.stories.ts
    Symbol: WithIcon
    Lines: 196-224

Test: apps/storybook-vue/src/stories/Button.stories.ts

Related Requirements:
  - REQ-UI-004

Open Questions:
  - Does browser CI currently execute this play function?
```

## FEAT-UI-004 · Report busy state

- **Purpose and actors.** Users of asynchronous controls receive loading feedback while operations settle.
- **Preconditions and trigger.** A component creates useBusyScope and tracks pending work or supplies an explicit busy state.
- **Main flow.** Local work activates busy. Delayed visibility drives a throttled start announcement. Completion may announce the configured done label.
- **Alternative.** A blocked parent propagates blocking even when local busy is false.
- **Failure.** A tracked rejection suppresses the completion announcement for that cycle.
- **Postconditions, state and side effects.** Reactive busy and loading attributes update separately. The rejection flag resets on idle and unmount disposes the counter.

```text
ID: REQ-UI-004
Title: Report busy state
Status: VERIFIED
Confidence: HIGH

Description:
  BR-UI-004 — A done announcement requires a previously announced start, a done label and no recorded rejection.

Acceptance Criteria:
  Given an announced busy cycle with a done label
  When one tracked promise rejects before the scope returns to idle
  Then the done label is suppressed.

Evidence:
  - File: packages/libs/atlas-vue/src/composables/useBusy.ts
    Symbol: useBusyScope
    Lines: 78-151

Test: packages/libs/atlas-vue/src/tests/composables/useBusy.test.ts

Related Requirements:
  - REQ-UI-005

Open Questions:
  - Which host components expose completion announcements?
```

## FEAT-UI-005 · Resolve localized messages

- **Purpose and actors.** Vue application authors adapt component messages for a subtree.
- **Preconditions and trigger.** The component invokes t with a message key, default and optional parameters.
- **Main flow.** Vue injection selects the nearest options. Translate the parent answer first and use that result as the child default.
- **Alternative.** A custom resolver can replace the fallback. A nullish result retains it.
- **Failure.** Missing parameters leave their placeholders intact. Resolver exceptions have no local catch.
- **Postconditions, state and side effects.** The provider changes descendant lookup. Translation returns text without modifying the parent dictionary.

```text
ID: REQ-UI-005
Title: Resolve localized messages
Status: VERIFIED
Confidence: HIGH

Description:
  BR-UI-005 — Interpolation uses only own parameter properties. A missing child translation can retain the parent result.

Acceptance Criteria:
  Given a parent translation, no child message for that key and no child resolver
  When a descendant requests that key
  Then the descendant receives the parent translation.

Evidence:
  - File: packages/libs/atlas-vue/src/locale/useLocale.ts
    Symbol: interpolate, translate, provideAtlasLocale, useLocale
    Lines: 10-69

Test: packages/libs/atlas-vue/src/tests/locale/useLocale.test.ts

Related Requirements:
  - REQ-UI-001

Open Questions:
  - Which locales are actually provisioned by applications?
```

## FEAT-UI-006 · Filter tenant palette values

- **Purpose and actors.** Gateway and portal developers limit which tenant-defined colors reach the presentation layer.
- **Preconditions and trigger.** The caller passes an object to sanitizeBranding.
- **Main flow.** Check allowed names, string shape, length, whitespace, parseability and contrast against the selected references. Keep accepted values trimmed.
- **Alternative.** Null, arrays and nonobjects return empty tokens and rejection lists.
- **Failure.** Unsupported entries add their keys to rejected while valid siblings remain eligible.
- **Postconditions, state and side effects.** The function returns tokens and rejected keys. The gateway reads both and the portal extracts tokens. No direct persistence occurs.

```text
ID: REQ-UI-006
Title: Filter tenant palette values
Status: VERIFIED
Confidence: HIGH

Description:
  BR-UI-006 — The maximum input length is 64. Border tokens require contrast of at least 3 and other supported tokens require 4.5.

Acceptance Criteria:
  Given an unsupported token key
  When sanitizeBranding scans the input
  Then the key is rejected and absent from tokens.

Evidence:
  - File: packages/utils/pure-utils/src/branding.ts
    Symbol: sanitizeBranding
    Lines: 175-221
  - File: apps/admin-portal/src/tenants/presentation.ts
    Symbol: sanitizeBranding call
    Lines: 38-38
  - File: apps/api-gateway/src/tenant-config/appearance.ts
    Symbol: sanitizeBranding call
    Lines: 49-49

Test: packages/utils/pure-utils/src/tests/branding.test.ts

Related Requirements:
  - REQ-TENANT-002

Open Questions:
  - Are custom application backgrounds represented by the fixed contrast references?
```
