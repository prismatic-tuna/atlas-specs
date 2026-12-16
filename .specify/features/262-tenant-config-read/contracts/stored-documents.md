# Contract: stored documents read by the tenant config RPCs

All access is through `IRepository<T>` from `Atlas.Data`. This feature
**writes nothing** and owns no collection. Field rules are in
[../data-model.md](../data-model.md).

| Collection                    | Scope             | Entity (contract assembly)                                                | Key read     | Read by                       | Writer / owner of the shape                  |
| ----------------------------- | ----------------- | ------------------------------------------------------------------------- | ------------ | ----------------------------- | -------------------------------------------- |
| `memberships`                 | platform          | `MembershipDoc` (`Atlas.Auth.Contracts`, transitional)                    | `<sub>`      | `GetConfig` step 2            | AuthService                                  |
| `tenants`                     | platform          | `TenantRegistration` (`Atlas.Data.Abstractions`)                          | `<tenantId>` | admission; `GetConfig` step 6 | `Atlas.Data` registry / operators            |
| `tenant_activation_authority` | platform          | `TenantActivationAuthority` (`Atlas.Data`)                                | registry id  | admission                     | `Atlas.Data` / operators                     |
| `tenant_settings`             | tenant (admitted) | `TenantSettingsDocument` (`Atlas.TenantSettings.Contracts`, transitional) | `appearance` | `GetConfig` step 5            | settings writer and appearance operator tool |
| `published_tenant_logos`      | platform          | `PublishedTenantLogo` (`Atlas.TenantSettings.Contracts`)                  | `<tenantId>` | `GetConfig` step 7            | appearance operator tool                     |
| `published_logo_assets`       | platform          | `PublishedLogoAsset` (`Atlas.TenantSettings.Contracts`)                   | `<asset id>` | `GetPublishedLogo`            | appearance operator tool                     |

## Privileges

The service's database role needs only `find` on the platform collections
above and `find`/`listIndexes` on `tenant_settings` in admitted tenant
databases. No write, index-creation or tenant-lifecycle privilege is needed.

## Shape assumptions this reader relies on

- `tenant_settings/appearance`: `{ id, schemaVersion: 1, appearance: { locale, currency, branding: {…}, timeZone?, logo?: { url, alt } } }` with no `overrides`. Unknown extra fields are tolerated and ignored.
- `published_tenant_logos/<tenantId>`: `{ Id, AssetId }`, updated in the same fenced transaction as `appearance.logo`.
- `published_logo_assets/<id>`: `{ Id, Content, References }`, immutable content keyed by its SHA-256 and extension.

A writer that changes any of these shapes must bump `schemaVersion` or the
contract assembly; this reader then fails closed with `UNAVAILABLE`.
