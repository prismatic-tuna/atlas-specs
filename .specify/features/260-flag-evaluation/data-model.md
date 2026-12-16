# Data Model: feature-flag-service flag model and evaluation

Phase 1 output for [plan.md](plan.md). Stored shapes and ownership are in
[contracts/stored-documents.md](contracts/stored-documents.md). The in-process
surface is in [contracts/engine-api.md](contracts/engine-api.md). The hash is
in [contracts/bucket-v1.md](contracts/bucket-v1.md). This file is the
canonical source for field rules. A snapshot that breaks any rule below is
rejected as a whole (R-260-3).

## PlatformFlags (`feature_flags`, platform scope, owned by this service)

| Field           | JSON            | Type               | Rule                                                                                                            |
| --------------- | --------------- | ------------------ | --------------------------------------------------------------------------------------------------------------- |
| `Id`            | `id`            | string             | Exactly `snapshot` (`PlatformFlags.SnapshotId`).                                                                |
| `SchemaVersion` | `schemaVersion` | int                | Exactly `1`.                                                                                                    |
| `Revision`      | `revision`      | string             | Required, non-empty. Opaque operator label (for example `2026-12-09.1`).                                        |
| `Definitions`   | `definitions`   | `FlagDefinition[]` | Required, 0–256 entries, no `null` entries, `Key` unique (ordinal).                                             |
| storage version | —               | long               | From `Versioned<PlatformFlags>.Version`. Operators replace the document with the observed version (spec Risks). |

Unknown members are rejected at read time (research R-3).

## FlagDefinition (embedded)

| Field            | JSON             | Type                      | Rule                                                                                                                                            |
| ---------------- | ---------------- | ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `Key`            | `key`            | string                    | Required. 1–128 UTF-16 code units, not blank. Unique within the snapshot.                                                                       |
| `Type`           | `type`           | string enum               | Required. `boolean` or `variant`.                                                                                                               |
| `GlobalDefault`  | `globalDefault`  | `FlagRule`                | Required. A valid rule for this definition.                                                                                                     |
| `TenantEditable` | `tenantEditable` | bool                      | Required (`[JsonRequired]`).                                                                                                                    |
| `ClientVisible`  | `clientVisible`  | bool                      | Required (`[JsonRequired]`). Only `true` definitions are evaluated and returned (R-260-5).                                                      |
| `Plans`          | `plans`          | map plan key → `FlagRule` | Optional; may be empty. Every key is a valid `PlanKey`, every value a valid rule for this definition.                                           |
| `KillSwitch`     | `killSwitch`     | bool                      | Optional, default `false`.                                                                                                                      |
| `Variants`       | `variants`       | string[]                  | Required with ≥ 1 entry when `Type = variant`; must be absent when `Type = boolean`. Each 1–128 UTF-16 code units, not blank, unique (ordinal). |
| `SafeDefault`    | `safeDefault`    | JSON value                | Optional. Accepted for older readers and never used or validated by the evaluator (R-260-12).                                                   |

## FlagRule (embedded)

Exactly one of the two members is set.

| Field     | JSON      | Type          | Rule                                                                                                  |
| --------- | --------- | ------------- | ----------------------------------------------------------------------------------------------------- |
| `Value`   | `value`   | JSON value    | Boolean flag: a JSON `true`/`false`. Variant flag: a JSON string listed in `FlagDefinition.Variants`. |
| `Rollout` | `rollout` | `FlagRollout` | Only for `Type = variant`.                                                                            |

## FlagRollout (embedded)

| Field         | JSON          | Type              | Rule                                                                                                                                    |
| ------------- | ------------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `Version`     | `version`     | int               | Exactly `1`.                                                                                                                            |
| `SubjectKind` | `subjectKind` | string enum       | `tenant` or `user`.                                                                                                                     |
| `Weights`     | `weights`     | `VariantWeight[]` | ≥ 1 entry, no `null`. Each `Variant` at most once. Weights total exactly 10 000 (summed as `long`). Stored order is the interval order. |

## VariantWeight (embedded)

| Field     | JSON      | Type   | Rule                                                              |
| --------- | --------- | ------ | ----------------------------------------------------------------- |
| `Variant` | `variant` | string | Listed in the parent `FlagDefinition.Variants`.                   |
| `Weight`  | `weight`  | int    | Positive integer (≥ 1). A non-integer JSON number fails the read. |

## PlanKey (value)

| Field           | Type   | Rule                                                                           |
| --------------- | ------ | ------------------------------------------------------------------------------ |
| `PlanKey.Value` | string | 1–64 characters, each an ASCII lowercase letter, ASCII digit or `-` (R-260-7). |

A plan key is _recognised_ only when at least one definition of the validated
snapshot (client-visible or not) has it as a `Plans` key.

## TenantRegistration (`tenants`, read only; owned by `Atlas.Data`)

| Field                               | Type                              | Rule (as used here)                                                                                               |
| ----------------------------------- | --------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `TenantRegistration.Id`             | string                            | Must equal `FlagSubject.TenantId`, else the evaluation is unavailable.                                            |
| `TenantRegistration.CommercialPlan` | `JsonElement?` (`commercialPlan`) | Recognised only if a JSON string that is a valid, recognised `PlanKey`. Anything else means "no recognised plan". |
| storage version                     | long                              | `Versioned<TenantRegistration>.Version`, an input to `CacheRevision`.                                             |

## TenantSettingsDocument `flags` (`tenant_settings`, read only; owned by `Atlas.TenantSettings.Contracts`)

| Field                                  | Type                      | Rule (as used here)                                                                                                                                                                                                                                |
| -------------------------------------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TenantSettingsDocument.Id`            | string                    | Read with id `flags`. Any other id in an `Ok` result → unavailable.                                                                                                                                                                                |
| `TenantSettingsDocument.SchemaVersion` | int                       | Must be `1`, else unavailable.                                                                                                                                                                                                                     |
| `TenantSettingsDocument.Overrides`     | map flag key → JSON value | Must be non-`null`. An entry whose key names a `TenantEditable` definition must be type-valid for that definition (as `FlagRule.Value`), else the whole evaluation is unavailable (R-260-8). Entries for unknown or non-editable keys are ignored. |
| `TenantSettingsDocument.Appearance`    | object                    | Must be `null` in the `flags` document, else unavailable.                                                                                                                                                                                          |
| storage version                        | long or absent            | `Versioned<…>.Version`; "absent" when the read returns `NotFound`.                                                                                                                                                                                 |

## FlagDefault (code, `FlagDefaults.cs`)

| Field                 | Type    | Rule                                                            |
| --------------------- | ------- | --------------------------------------------------------------- |
| `FlagDefault.Key`     | string  | 1–128 UTF-16 code units, not blank, unique within the registry. |
| `FlagDefault.Enabled` | bool    | Default `false`.                                                |
| `FlagDefault.Variant` | string? | If set, 1–128 code units and `Enabled` must be `true`.          |

`FlagDefaults.BuiltIn` is empty in v1. An unregistered key's default is
`{ Enabled = false, Variant = null }`. A registered default is public by
definition.

## FlagSubject (input value)

| Field                  | Type   | Rule                                                                                          |
| ---------------------- | ------ | --------------------------------------------------------------------------------------------- |
| `FlagSubject.TenantId` | string | Non-empty; the verified tenant.                                                               |
| `FlagSubject.UserId`   | string | The verified user id. Must be non-empty when a `user` rollout is evaluated, else unavailable. |

## FlagValue (output value)

| Field               | Type    | Rule                                                                                                                      |
| ------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------- |
| `FlagValue.Enabled` | bool    | —                                                                                                                         |
| `FlagValue.Variant` | string? | Set only for variant results, and then `Enabled = true` (except a registered default, which follows `FlagDefault` rules). |

## FlagEvaluation (output)

| Field                          | Type                        | Rule                                                                                          |
| ------------------------------ | --------------------------- | --------------------------------------------------------------------------------------------- |
| `FlagEvaluation.Status`        | enum `FlagEvaluationStatus` | `Ok` or `Unavailable`.                                                                        |
| `FlagEvaluation.Flags`         | map key → `FlagValue`       | `Ok`: exactly the client-visible definitions. `Unavailable`: exactly the registered defaults. |
| `FlagEvaluation.Revision`      | string?                     | `Ok`: `PlatformFlags.Revision`. `Unavailable`: `null`.                                        |
| `FlagEvaluation.CacheRevision` | string?                     | `Ok`: 64 lowercase hex characters (research R-10). `Unavailable`: `null`.                     |

## CachedSnapshot (in process, `FlagSnapshotCache`)

| Field                      | Type                            | Rule                                                         |
| -------------------------- | ------------------------------- | ------------------------------------------------------------ |
| `CachedSnapshot.Snapshot`  | `Versioned<PlatformFlags>`      | Only a snapshot that passed `Validate`.                      |
| `CachedSnapshot.FetchedAt` | long (`TimeProvider` timestamp) | Taken before the read started. Served only while age < 15 s. |

**State transitions**

```text
Empty --read Ok + valid, read time < 15 s--> Fresh(fetchedAt = t0)
Empty --read fails / NotFound / invalid / cancelled--> Empty         (returns no snapshot)
Fresh --age < 15 s--> Fresh                                          (served, no read)
Fresh --age ≥ 15 s--> Expired                                        (never served again)
Expired --read Ok + valid--> Fresh(new t0)
Expired --read fails / invalid--> Expired                            (returns no snapshot; not extended)
```

## Evaluation outcome per flag (precedence, R-260-6)

```text
clientVisible = false             → not evaluated, not returned
killSwitch                        → FlagDefaults.Get(key)
no recognised plan                → { Enabled = false, Variant = null }
tenantEditable and override set   → override value
plans[plan] set                   → that rule
otherwise                         → globalDefault
```
