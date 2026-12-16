# Data model: .NET building blocks (SPEC-135)

**Date**: 2026-12-14 | **Plan**: [plan.md](plan.md)

This spec ports existing code, so it adds no new domain entities. This file
models the parts the plan must keep correct:

- the projects
- the references between them
- contract ownership
- the build settings
- the tenant-access rules that R-135-4 freezes
- the test runs

## E1. Building-block project

| Field               | Type                                                     | Rule                                                                       |
| ------------------- | -------------------------------------------------------- | -------------------------------------------------------------------------- |
| `name`              | string                                                   | One of the eight names in E2. Matches the folder and the `.csproj` name    |
| `path`              | path                                                     | `apps/atlas-services/building-blocks/<name>/<name>.csproj`                 |
| `kind`              | enum `library` \| `contract` \| `test-library` \| `test` | See E2                                                                     |
| `owner`             | service id \| none                                       | Required when `kind = contract` (E3). Otherwise none                       |
| `packageReferences` | list of (id, exact version)                              | Exact versions only. Fixed by `packages.lock.json`                         |
| `lockFile`          | file                                                     | `packages.lock.json` next to the `.csproj`. Must exist and be committed    |
| `overrides`         | none                                                     | Must not set `TargetFramework`, `Nullable` or `TreatWarningsAsErrors` (E4) |

**Validation**

- R-135-1: The project is technical code (data access or transport) or a
  published contract. Business logic lives in a service.
- R-135-2: Every `ProjectReference` resolves inside `building-blocks/`.
- R-135-3: The effective build settings equal E4.

## E2. Reference graph

This graph is ported unchanged from the source. An arrow means
"ProjectReference to".

```mermaid
flowchart LR
  ABS[Atlas.Data.Abstractions<br/>library]
  MEM[Atlas.Data.InMemory<br/>library] --> ABS
  MON[Atlas.Data.MongoDb<br/>library<br/>MongoDB.Driver 3.14.1] --> ABS
  DAT[Atlas.Data<br/>library<br/>+ Microsoft.AspNetCore.App] --> ABS
  DAT --> MEM
  DAT --> MON
  AUTH[Atlas.Auth.Contracts<br/>contract · auth-service] --> ABS
  TS[Atlas.TenantSettings.Contracts<br/>contract · feature-flag-service] --> DAT
  CT[Atlas.Data.Contracts.Tests<br/>test-library · xunit 2.9.3] --> ABS
  CT --> DAT
  T[Atlas.Data.Tests<br/>test] --> DAT
  T --> CT
  T --> TS
```

**InternalsVisibleTo** (unchanged):

| Project                   | Exposes internals to                                      |
| ------------------------- | --------------------------------------------------------- |
| `Atlas.Data.Abstractions` | `Atlas.Data`, `Atlas.Data.InMemory`, `Atlas.Data.MongoDb` |
| `Atlas.Data.InMemory`     | `Atlas.Data`                                              |
| `Atlas.Data.MongoDb`      | `Atlas.Data`, `Atlas.Data.Tests`                          |
| `Atlas.Data`              | `Atlas.Data.Tests`                                        |

**Allowed direction**: service → building block. A building block → service
reference is forbidden. The MSBuild guard and the check script both enforce
this ([contracts/checks.md](contracts/checks.md)).

## E3. Contract ownership

| Contract project                 | Owner                  | Published types (V1)                                                                                                                           |
| -------------------------------- | ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `Atlas.Auth.Contracts`           | `auth-service`         | `MembershipDoc`, `TenantMembership` (platform-scoped `memberships` collection)                                                                 |
| `Atlas.TenantSettings.Contracts` | `feature-flag-service` | `TenantSettingsDocument`, `SettingsAuditEvent`, `SettingsAuditCommit`, `PublishedLogo`, `TenantSettingsPolicy`, `TenantSettingsRegistryReader` |

**Rules**

- The owner is recorded in two places that must agree:
  `<AtlasContractOwner>` in the `.csproj` and the "Owner:" line in the README.
- Only the owner may change a contract. Changes are additive. A breaking
  change needs a new `V<n>` namespace.
- Other services use these types only through the contract project, never
  through the owner's source.
- Each README records the follow-up: the contracts will carry RPC types only
  once direct reads are replaced by gRPC calls. That replacement is out of
  scope here.

## E4. Build settings (effective values for every project under `apps/atlas-services/`)

| Property                      | Value                                                | Source                                                     |
| ----------------------------- | ---------------------------------------------------- | ---------------------------------------------------------- |
| `TargetFramework`             | `net10.0`                                            | `Directory.Build.props` (R-135-3)                          |
| `Nullable`                    | `enable`                                             | `Directory.Build.props` (R-135-3)                          |
| `TreatWarningsAsErrors`       | `true`                                               | `Directory.Build.props` (R-135-3)                          |
| `ImplicitUsings`              | `enable`                                             | `Directory.Build.props` (all source projects set it today) |
| `RestorePackagesWithLockFile` | `true`                                               | `Directory.Build.props` (G-7)                              |
| `RestoreLockedMode`           | `true` when `GITHUB_ACTIONS == 'true'`               | `Directory.Build.props` (G-7)                              |
| SDK                           | one exact `10.0.1xx` version, `rollForward: disable` | `global.json` (R-135-7)                                    |

## E5. Tenant access (frozen by R-135-4)

This section describes the existing behaviour. The port must not change it.

**Data result** (`DataStatus`): `Failed` (0, the default), `Ok`, `NotFound`,
`DuplicateKey`, `ConcurrencyConflict`, `TenantRequired`, `InvalidTenant`,
`Unavailable`, `InventoryLimitExceeded`. A default or zeroed result is
`Failed`, never `Ok` (fail closed). An `Ok` read always carries a non-null
`Versioned<T>` and a non-null document.

**Tenant registration state** (`TenantState`): `Provisioning`, `Active`,
`Migrating`, `Suspended`, `Deprovisioning`. The transitions belong to
`TenantProvisioningCoordinator` and the migration worker in `Atlas.Data`.
They are ported unchanged and are not redesigned here. The
`TenantProvisioningContract` and `TenantMigrationContract` suites cover them.

**Admission rule**

- A tenant repository or unit of work is bound to one tenant when it is
  created. It needs a `ResolvedTenantScope` issued by `TenantRegistry` through
  `TenantAdmission`.
- A missing tenant gives `TenantRequired`. An unknown or invalid tenant gives
  `InvalidTenant`.
- A tenant that is not admitted, or whose registry version or activation plan
  does not match, gives `Unavailable` or `InvalidTenant`. Data is never
  returned.
- Missing or mismatched tenant indexes give `Unavailable`. Tenant requests
  never repair indexes.

These rules are exercised by the provider contract suites (`RepositoryContract`
partials: repository, tenant isolation, tenant migration, tenant
provisioning) on both providers.

## E6. Test run

| Field                          | Rule                                                                                                             |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| Providers                      | `Memory` (always) and `Mongo` (needs `ATLAS_TEST_MONGO_URL` pointing at a **disposable replica set**)            |
| Missing `ATLAS_TEST_MONGO_URL` | Mongo cases **fail** (fail closed). They are never skipped                                                       |
| Report                         | TRX per test project                                                                                             |
| Pass condition                 | For every TRX: `total > 0` and `passed == executed == total` (zero skips, zero failures)                         |
| Migration lock anchor          | On GitHub Actions it needs `origin/main` to be fetched. It fails rather than skips when `origin/main` is missing |
