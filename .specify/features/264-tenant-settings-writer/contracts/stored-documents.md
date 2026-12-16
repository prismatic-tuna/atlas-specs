# Contract: stored documents used by the settings writer

All access is through `Atlas.Data` (`IRepository<T>`, `IUnitOfWork`). Field
rules are in [../data-model.md](../data-model.md).

| Collection                               | Scope             | Entity (assembly)                                                         | Access                                                                   | Key                   | Owner of the shape                   |
| ---------------------------------------- | ----------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------ | --------------------- | ------------------------------------ |
| `memberships`                            | platform          | `MembershipDoc` (`Atlas.Auth.Contracts`, transitional)                    | read                                                                     | `<actor.UserId>`      | AuthService                          |
| `feature_flags`                          | platform          | `PlatformFlags` (feature-flag-service, `FlagEngine.cs`)                   | read                                                                     | `snapshot`            | feature-flag-service (seeded by ops) |
| `tenants`, `tenant_activation_authority` | platform          | `TenantRegistration`, `TenantActivationAuthority` (`Atlas.Data`)          | read (admission)                                                         | registry              | `Atlas.Data` / operators             |
| `tenant_settings`                        | tenant (admitted) | `TenantSettingsDocument` (`Atlas.TenantSettings.Contracts`, transitional) | read, versioned replace                                                  | `flags`, `appearance` | `Atlas.TenantSettings.Contracts`     |
| `tenant_settings_audit`                  | tenant (admitted) | `SettingsAuditEvent` (`Atlas.TenantSettings.Contracts`)                   | insert only (via `SettingsAuditCommit`); one read by id for confirmation | `<audit id>`          | `Atlas.TenantSettings.Contracts`     |

## Write shape

One atomic batch per write:

1. `Replace(tenant_settings/<namespace>, expectedVersion)` with the edited document.
2. `Insert(tenant_settings_audit/<auditId>)` with `{ Id, TenantId, ActorId, Namespace, Path, OldValue, NewValue, Reason, OccurredAt, Outcome: "success" }`.

Both or neither are stored. A version mismatch rejects the whole batch.

## Shape assumptions

- `tenant_settings/flags`: `{ id: "flags", schemaVersion: 1, overrides: { <flagKey>: <json value> } }`, no `appearance`. Unknown extra fields are carried through the replacement unchanged (`AdditionalFields`).
- Override values are JSON booleans or variant strings, as accepted by `FlagEngine.Value`.
- Readers (flag evaluation, config read) treat `schemaVersion ≠ 1` as unavailable, so this writer never changes `schemaVersion`.
