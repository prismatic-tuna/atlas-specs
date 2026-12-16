# Data Model: audited tenant settings writer

Phase 1 output for [plan.md](plan.md). Collection ownership and privileges are
in [contracts/stored-documents.md](contracts/stored-documents.md); the C#
surface is in [contracts/writer-api.md](contracts/writer-api.md); the startup
guard is in [contracts/registration.md](contracts/registration.md). Results
named below are `SettingsWriteStatus` values.

## WriterConfiguration (host configuration; not stored)

| Field                             | Type   | Rule                                                                                                                                                                        |
| --------------------------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ATLAS_DATA:RunTenantWork`        | bool   | Must be present and parse to `false`; missing, `true` or unparseable → registration throws `InvalidOperationException` before any service is added (R-264-1; research R-2). |
| `ATLAS_DATA:TenantActivationPlan` | string | Required by `AddTenantSettingsStorage`; must equal `TenantSettingsPolicy.Plan.GetId(TenantSettingsPolicy.Manifest)`. Validated by `Atlas.Data`, unchanged.                  |

## Identity (actor; from the trusted caller; not stored)

| Field      | Type     | Rule                                                                                 |
| ---------- | -------- | ------------------------------------------------------------------------------------ |
| `TenantId` | string   | The only tenant the write may target. Verified by the caller (O-9).                  |
| `UserId`   | string   | Key of the actor's `memberships` document; recorded as `SettingsAuditEvent.ActorId`. |
| `Roles`    | string[] | Compared as an ordinal set with the membership entry's roles.                        |

## SettingsWrite (request)

| Field             | Type         | Rule                                                                                                                    |
| ----------------- | ------------ | ----------------------------------------------------------------------------------------------------------------------- |
| `TenantSelector`  | string?      | `null` or ordinal-equal to `Identity.TenantId`; otherwise `Denied`.                                                     |
| `Namespace`       | string       | `flags` or `appearance` (ordinal); anything else `Denied`. Selects the required permission and the validator.           |
| `Path`            | string       | Not null/empty/whitespace, else `Invalid`. For `flags`: a `FlagDefinition.Key`.                                         |
| `Value`           | JsonElement? | Optional. Missing means "remove the override" (flags). When present, must be valid for the flag's type, else `Invalid`. |
| `Reason`          | string       | Not null/empty/whitespace; at most 512 UTF-16 code units; else `Invalid`.                                               |
| `ExpectedVersion` | long         | `> 0`, else `Invalid`. Must equal the stored version, else `Conflict`.                                                  |

## MembershipDoc / TenantMembership (`memberships`, platform; read only)

| Field                          | Type                 | Rule                                                                                                                   |
| ------------------------------ | -------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `MembershipDoc.Id`             | string               | Must equal `Identity.UserId`, else `Unavailable`. Read `NotFound` → `Denied`; other non-`Ok` → `Unavailable`.          |
| `MembershipDoc.Memberships`    | `TenantMembership[]` | Non-null, else `Unavailable`. Exactly one non-null entry with `TenantId == Identity.TenantId`; zero or ≥ 2 → `Denied`. |
| `TenantMembership.Roles`       | string[]             | Non-null; ordinal set equal to `Identity.Roles`; else `Denied`.                                                        |
| `TenantMembership.Permissions` | string[]             | Non-null; contains `settings.flags.write` (flags) or `settings.appearance.write` (appearance), ordinal; else `Denied`. |

## TenantSettingsDocument (`tenant_settings`, tenant scope; replaced)

| Field                            | Type                      | Rule                                                                                            |
| -------------------------------- | ------------------------- | ----------------------------------------------------------------------------------------------- |
| `Id`                             | string                    | Equals `SettingsWrite.Namespace`. A replacement with another id → `Unavailable`.                |
| `SchemaVersion`                  | int                       | Must be `1` when read and unchanged in the replacement, else `Unavailable`.                     |
| `Overrides`                      | map<string, JsonElement>? | For `flags`: non-null when read, else `Unavailable`; replaced by the edited map (ordinal keys). |
| `Appearance`                     | `TenantAppearance?`       | For `flags`: must be `null`, else `Unavailable`. Not edited by this feature.                    |
| version (`Versioned<T>.Version`) | long                      | Must equal `SettingsWrite.ExpectedVersion` before and inside the commit, else `Conflict`.       |

Read non-`Ok` (including `NotFound`) → `Unavailable`; the writer never inserts.

## PlatformFlags / FlagDefinition (`feature_flags`, platform; read only)

| Field                           | Type               | Rule                                                                                                                                          |
| ------------------------------- | ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `PlatformFlags.Id`              | string             | Must be `snapshot`.                                                                                                                           |
| `PlatformFlags.SchemaVersion`   | int                | Must be `1`.                                                                                                                                  |
| `PlatformFlags.Revision`        | string             | Non-empty.                                                                                                                                    |
| `PlatformFlags.Definitions`     | `FlagDefinition[]` | Non-null and `FlagEngine.Validate` true. Any failure in this table → `Unavailable`.                                                           |
| `FlagDefinition.Key`            | string             | Matched ordinal to `SettingsWrite.Path`; no match → `Denied`.                                                                                 |
| `FlagDefinition.TenantEditable` | bool               | Must be `true`, else `Denied`.                                                                                                                |
| `FlagDefinition.Type`           | string             | `boolean`: value must be a JSON boolean. `variant`: value must be a string in `Variants`. Else `Invalid` (`FlagEngine.Value` returns `null`). |
| `FlagDefinition.Variants`       | string[]?          | Allowed variant values for `variant` flags.                                                                                                   |

Read on every write, never from the evaluation cache (research R-6).

## SettingsEdit (validator output; not stored)

| Field         | Type                     | Rule                                                |
| ------------- | ------------------------ | --------------------------------------------------- |
| `Replacement` | `TenantSettingsDocument` | Same `Id` and `SchemaVersion` as the read document. |
| `OldValue`    | JsonElement?             | Previous override, or `null` when none existed.     |
| `NewValue`    | JsonElement?             | `SettingsWrite.Value` (`null` for removal).         |

## SettingsAuditEvent (`tenant_settings_audit`, tenant scope; insert only)

| Field                   | Type           | Rule                                                                              |
| ----------------------- | -------------- | --------------------------------------------------------------------------------- |
| `Id`                    | string         | Audit id: `Guid.CreateVersion7()` as 32 lower-case hex chars. Unique per attempt. |
| `TenantId`              | string         | `Identity.TenantId` (from the admitted scope).                                    |
| `ActorId`               | string         | `Identity.UserId`.                                                                |
| `Namespace`             | string         | `TenantSettingsDocument.Id`.                                                      |
| `Path`                  | string         | `SettingsWrite.Path`.                                                             |
| `OldValue` / `NewValue` | JsonElement?   | From `SettingsEdit`.                                                              |
| `Reason`                | string         | `SettingsWrite.Reason`.                                                           |
| `OccurredAt`            | DateTimeOffset | `TimeProvider.GetUtcNow()` at commit.                                             |
| `Outcome`               | string         | Constant `success`.                                                               |

Inserted only by `SettingsAuditCommit` in the same batch as the replacement
(D-264-1).

## SettingsWriteResult (response)

| Field     | Type                  | Rule                                                                                 |
| --------- | --------------------- | ------------------------------------------------------------------------------------ |
| `Status`  | `SettingsWriteStatus` | `Committed`, `Conflict`, `Invalid`, `Denied` or `Unavailable` (R-264-9).             |
| `AuditId` | string?               | Set for `Committed`, and for `Unavailable` after a commit attempt; otherwise `null`. |

## Write sequence (state flow of one `WriteAsync`)

```text
Start → Authorised → InputValid → ValidatorSelected → TenantAdmitted → DocumentRead
      → EditBuilt → VersionMatched → CommitAttempted
CommitAttempted ─ok──────────────────────────────→ Committed → Notified (best effort)
CommitAttempted ─version moved──────────────────→ Conflict
CommitAttempted ─ambiguous→ ConfirmRead ─found──→ Committed → Notified
                                        └missing→ Unavailable(auditId)
CommitAttempted ─definite failure───────────────→ Unavailable(auditId)
Earlier failure → Denied | Invalid | Conflict | Unavailable (no write, no audit, no notice)
```
