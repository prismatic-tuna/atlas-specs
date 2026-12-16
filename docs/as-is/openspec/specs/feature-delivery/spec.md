# Feature delivery

## Purpose

Define how the reader chooses flag values and how the internal settings writer handles concurrent edits.

## Requirements

### Requirement: REQ-FLAGS-001 Resolve client-visible flags within an admitted tenant

For a client-visible flag with valid inputs, evaluation SHALL apply the kill switch before any override. For a recognized plan without a kill switch, a valid tenant override SHALL take precedence over the plan rule and its global fallback.

[Evidence](#req-flags-001)

#### Scenario: REQ-FLAGS-001 Resolve client-visible flags within an admitted tenant

- **GIVEN** valid inputs, a recognized plan and a client-visible killed flag
- **WHEN** an admitted member requests flags with a valid override present
- **THEN** evaluation selects the configured safe default before the override.

### Requirement: REQ-FLAGS-002 Validate and audit internal tenant flag edits

The internal settings writer SHALL restrict typed flag overrides to tenant-editable definitions and reject an otherwise valid authorized edit with a stale expected version as Conflict before replacement.

[Evidence](#req-flags-002)

#### Scenario: REQ-FLAGS-002 Validate and audit internal tenant flag edits

- **GIVEN** an authorized actor, admitted tenant and otherwise valid edit
- **WHEN** the expected version differs from the stored version
- **THEN** the writer returns Conflict before issuing the replacement.

## Implementation evidence

### REQ-FLAGS-001

[Supporting analysis](../../../domains/flags/spec.md) · BR-FLAGS-001 · source snapshot `a5450f3`

- [`apps/api-gateway/src/flags/route.ts`](../../../../../apps/api-gateway/src/flags/route.ts#L14) · `FlagSnapshots, registerFlagsRoute` · lines 14-32, 103-217, 232-278
- [`apps/feature-flag-service/src/FlagEvaluation.cs`](../../../../../apps/feature-flag-service/src/FlagEvaluation.cs#L13) · `Evaluate, GetRevision, AuthorizeAsync` · lines 13-68
- [`apps/feature-flag-service/src/FlagEngine.cs`](../../../../../apps/feature-flag-service/src/FlagEngine.cs#L84) · `EvaluateAsync, ReadAsync, Validate, Rule` · lines 84-216

### REQ-FLAGS-002

[Supporting analysis](../../../domains/flags/spec.md) · BR-FLAGS-002 · source snapshot `a5450f3`

- [`apps/feature-flag-service/src/SettingsWriter.cs`](../../../../../apps/feature-flag-service/src/SettingsWriter.cs#L33) · `WriteAsync, ConfirmAsync` · lines 33-115
- [`apps/feature-flag-service/src/FlagOverrideValidator.cs`](../../../../../apps/feature-flag-service/src/FlagOverrideValidator.cs#L11) · `ApplyAsync` · lines 11-30
- [`apps/feature-flag-service/src/SettingsWriterRegistration.cs`](../../../../../apps/feature-flag-service/src/SettingsWriterRegistration.cs#L11) · `AddAuditedSettingsWriter` · lines 11-21
