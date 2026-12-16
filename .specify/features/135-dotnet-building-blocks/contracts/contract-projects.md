# Contract: published contract projects (R-135-5, D-135-1, G-6)

## Required markers

| Project                          | `.csproj`                                                                                                                                                            | README first line after the title |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| `Atlas.Auth.Contracts`           | `<AtlasContractOwner>auth-service</AtlasContractOwner>` and `<Description>Stored-document contract published by auth-service.</Description>`                         | `Owner: \`auth-service\``         |
| `Atlas.TenantSettings.Contracts` | `<AtlasContractOwner>feature-flag-service</AtlasContractOwner>` and `<Description>Tenant settings storage contract published by feature-flag-service.</Description>` | `Owner: \`feature-flag-service\`` |

## README sections (both projects)

1. **Owner**: the owning service id, as above.
2. **Change rule**: only the owner changes this project. Changes are
   additive. A breaking change adds a new `V<n>` namespace. Other services
   reference this project, never the owner's source.
3. **What it publishes**: the types and collections from
   [data-model.md E3](../data-model.md#e3-contract-ownership).
4. **Follow-up**: other services currently read these documents directly.
   Replacing those reads with calls to the owner is a separate design. After
   that change, this project carries only RPC types.

`Atlas.TenantSettings.Contracts` keeps its existing usage text: registration
helpers, CAS rules, audited writes. Links to the data-layer guide point to
`../Atlas.Data/README.md`. `Atlas.Auth.Contracts` gets a new README with the
four sections.

## Public surface

This is the V1 surface, ported unchanged. A namespace move or rename is a
breaking change and is not allowed in this port.

- `Atlas.Auth.Contracts.V1`: `TenantMembership(string TenantId, string[] Roles, string[] Permissions)`,
  `MembershipDoc(string Id, TenantMembership[] Memberships)` with
  `[Entity("memberships", Scope.Platform)]`.
- `Atlas.TenantSettings.Contracts.V1`: `TenantSettingsDocument`,
  `SettingsAuditEvent`, `SettingsAuditCommit`, `PublishedLogo`,
  `TenantSettingsPolicy` (`Manifest`, `Plan`, `AddTenantSettingsStorage`,
  `AddTenantSettingsReader`, `AddTenantSettingsRegistryReader`),
  `TenantSettingsRegistryReader.ResolveAsync`.
