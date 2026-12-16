# Contract: `AddAuditedSettingsWriter` registration

```csharp
static IServiceCollection AddAuditedSettingsWriter(this IServiceCollection services, IConfiguration configuration);
```

Called only by a trusted, writable host. The read-only service host
(`Program.CreateApp`) does not call it.

## Guard (R-264-1)

| `ATLAS_DATA:RunTenantWork` (env `ATLAS_DATA__RunTenantWork`) | Outcome                                                          |
| ------------------------------------------------------------ | ---------------------------------------------------------------- |
| `false`                                                      | Registers (below).                                               |
| missing                                                      | Throws `InvalidOperationException`.                              |
| `true`                                                       | Throws `InvalidOperationException`.                              |
| not a boolean                                                | Throws `InvalidOperationException` (from configuration binding). |

The message is fixed: `An audited settings writer requires tenant lifecycle
work to be disabled.` It names the setting's meaning, never a value. The guard
runs before any service is added, so a refused call leaves the collection
unchanged.

## Registrations on success

| Service                                                                                                                   | Lifetime  | How                                                      |
| ------------------------------------------------------------------------------------------------------------------------- | --------- | -------------------------------------------------------- |
| `TimeProvider`                                                                                                            | singleton | `TryAdd` (`TimeProvider.System`)                         |
| `VerifiedTenant`, `ITenantContext` → `VerifiedTenant`                                                                     | scoped    | `TryAdd`                                                 |
| Atlas.Data writable storage with the shared tenant settings policy, platform entities `MembershipDoc` and `PlatformFlags` | —         | `AddTenantSettingsStorage`                               |
| `ISettingsValidator` → `FlagOverrideValidator`                                                                            | scoped    | `Add`                                                    |
| `ISettingsInvalidation` → no-op                                                                                           | singleton | `TryAdd` (host may register its own first or replace it) |
| `SettingsWriter`                                                                                                          | scoped    | `Add`                                                    |

With `RunTenantWork=false`, `Atlas.Data` adds no tenant lifecycle
`BackgroundService`. Combining this registration with the read-only
`AddTenantSettingsReader` is rejected by `Atlas.Data`.

## Host requirements (documented, not enforced here)

- A dedicated database role with `find` on `memberships`, `feature_flags`,
  `tenants`, `tenant_activation_authority`; `find`/`update` on
  `tenant_settings` and `find`/`insert` on `tenant_settings_audit` in admitted
  tenant databases; no tenant control-plane write privileges.
- Mongo deployments must be replica sets (transactions).
- An appearance validator must be registered before `appearance` writes can
  succeed (research R-4).
