# Vue interactions

## Purpose

Capture the tested examples and implementation rules for form validation, navigation, accessible feedback, localization and branding.

## Requirements

### Requirement: REQ-UI-001 Validate form fields

The form builder SHALL report `builder.required` for an empty string in a required field.

[Evidence](#req-ui-001)

#### Scenario: REQ-UI-001 Validate form fields

- **GIVEN** a required field
- **WHEN** the input is an empty string
- **THEN** the result identifies builder.required.

### Requirement: REQ-UI-002 Decide guarded navigation

The navigation decision helper SHALL return forbidden if the gate still returns wait after readiness settles.

[Evidence](#req-ui-002)

#### Scenario: REQ-UI-002 Decide guarded navigation

- **GIVEN** a gate returning wait
- **WHEN** readiness settles and the gate still returns wait
- **THEN** decide returns forbidden.

### Requirement: REQ-UI-003 Display a button with an icon

In the WithIcon story, the button SHALL expose the accessible name Add item and an icon marker. Its large decorative SVG SHALL be hidden from accessibility APIs.

[Evidence](#req-ui-003)

#### Scenario: REQ-UI-003 Display a button with an icon

- **GIVEN** the WithIcon story
- **WHEN** its play assertions run
- **THEN** the Add item button has data-icon and its SVG has aria-hidden=true and data-size=lg.

### Requirement: REQ-UI-004 Report busy state

The busy scope SHALL announce completion only after an announced start, with a completion label and no recorded rejection during the cycle.

[Evidence](#req-ui-004)

#### Scenario: REQ-UI-004 Report busy state

- **GIVEN** an announced busy cycle with a done label
- **WHEN** one tracked promise rejects before the scope returns to idle
- **THEN** the done label is suppressed.

### Requirement: REQ-UI-005 Resolve localized messages

Locale lookup SHALL preserve the parent translation when the child has neither a matching message nor a resolver. Interpolation SHALL use only own parameter properties.

[Evidence](#req-ui-005)

#### Scenario: REQ-UI-005 Resolve localized messages

- **GIVEN** a parent translation, no child message for that key and no child resolver
- **WHEN** a descendant requests that key
- **THEN** the descendant receives the parent translation.

### Requirement: REQ-UI-006 Filter tenant palette values

The branding sanitizer SHALL exclude unsupported keys from accepted tokens and report them as rejected. It SHALL enforce the 64-character limit and minimum contrast ratios of 3 for border tokens and 4.5 for other supported tokens.

[Evidence](#req-ui-006)

#### Scenario: REQ-UI-006 Filter tenant palette values

- **GIVEN** an unsupported token key
- **WHEN** sanitizeBranding scans the input
- **THEN** the key is rejected and absent from tokens.

## Implementation evidence

### REQ-UI-001

[Supporting analysis](../../../domains/ui/spec.md) · BR-UI-001 · source snapshot `a5450f3`

- [`packages/libs/atlas-vue/src/builder/validate.ts`](../../../../../packages/libs/atlas-vue/src/builder/validate.ts#L68) · `checkFieldRules, issuePathToFieldName` · lines 68-154

### REQ-UI-002

[Supporting analysis](../../../domains/ui/spec.md) · BR-UI-002 · source snapshot `a5450f3`

- [`packages/libs/atlas-vue/src/router/index.ts`](../../../../../packages/libs/atlas-vue/src/router/index.ts#L9) · `REASONS, ask, evaluate, decide, atlasGuard` · lines 9-154

### REQ-UI-003

[Supporting analysis](../../../domains/ui/spec.md) · BR-UI-003 · source snapshot `a5450f3`

- [`packages/libs/atlas-vue/src/components/Buttons/Button.vue`](../../../../../packages/libs/atlas-vue/src/components/Buttons/Button.vue#L36) · `AtlasButton` · lines 36-62
- [`apps/storybook-vue/src/stories/Button.stories.ts`](../../../../../apps/storybook-vue/src/stories/Button.stories.ts#L196) · `WithIcon` · lines 196-224

### REQ-UI-004

[Supporting analysis](../../../domains/ui/spec.md) · BR-UI-004 · source snapshot `a5450f3`

- [`packages/libs/atlas-vue/src/composables/useBusy.ts`](../../../../../packages/libs/atlas-vue/src/composables/useBusy.ts#L78) · `useBusyScope` · lines 78-151

### REQ-UI-005

[Supporting analysis](../../../domains/ui/spec.md) · BR-UI-005 · source snapshot `a5450f3`

- [`packages/libs/atlas-vue/src/locale/useLocale.ts`](../../../../../packages/libs/atlas-vue/src/locale/useLocale.ts#L10) · `interpolate, translate, provideAtlasLocale, useLocale` · lines 10-69

### REQ-UI-006

[Supporting analysis](../../../domains/ui/spec.md) · BR-UI-006 · source snapshot `a5450f3`

- [`packages/utils/pure-utils/src/branding.ts`](../../../../../packages/utils/pure-utils/src/branding.ts#L175) · `sanitizeBranding` · lines 175-221
- [`apps/admin-portal/src/tenants/presentation.ts`](../../../../../apps/admin-portal/src/tenants/presentation.ts#L38) · `sanitizeBranding call` · lines 38-38
- [`apps/api-gateway/src/tenant-config/appearance.ts`](../../../../../apps/api-gateway/src/tenant-config/appearance.ts#L49) · `sanitizeBranding call` · lines 49-49
