# Implementation Plan: feature-flag-service tenant config read

**Branch**: `262-tenant-config-read` (feature folder; no git run) | **Date**: 2026-12-14 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/262-tenant-config-read.md` (via the `spec.md` symlink; read-only). User input: "Use the Stack field and Design section of spec.md as the technical context."

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Deliver `TenantConfigRead.cs` in the feature-flag-service gRPC host: the
`atlas.featureflag.v1.TenantConfigService` implementation with two RPCs.

- **`GetConfig`** returns the appearance of the caller's own tenant. It
  verifies the access token with the shared `AccessTokens` verifier (same
  audience as flag reads, D-262-1), requires exactly one live membership entry
  for the token's tenant with the token's exact role set, admits the tenant
  read-only, and only then reads `tenant_settings/appearance`, the platform
  `tenants` row and, if a logo is set, the `published_tenant_logos` row. Any
  malformed or inconsistent data returns `UNAVAILABLE`; a broken logo fails
  the whole read (D-262-2).
- **`GetPublishedLogo`** returns the bytes of a content-addressed published
  asset. It needs no token and no tenant data, returns `NOT_FOUND` for a
  malformed, unknown or unreferenced id, and fails closed on a corrupted
  asset.

The existing `apps/feature-flag-service/src/TenantConfigRead.cs` is the
reference implementation. The port adds three hardening changes (empty
`logo_alt`, null/empty stored fields, blank label) and a dedicated
handler-level test suite on Memory (research R-8).

## Technical Context

Source: the spec's **Stack** field and **Design** section, narrowed by its **Out of scope** list. Resolutions are in [research.md](research.md).

**Language/Version**: C# on .NET 10 (`net10.0`), nullable enabled, warnings as errors (inherited from the services build settings).

**Primary Dependencies**: ASP.NET Core, Grpc.AspNetCore 2.76 (service base generated from `proto/atlas/featureflag/v1/featureflag.proto`), `Atlas.Data` / `Atlas.Data.Abstractions` (`IRepository<T>`, `TenantAdmission`, `TenantRegistration`), `Atlas.TenantSettings.Contracts` (`TenantSettingsDocument`, `TenantAppearance`, `TenantLogo`, `PublishedTenantLogo`, `PublishedLogoAsset`), `Atlas.Auth.Contracts` (`MembershipDoc`), and the host's `AccessTokens` and `VerifiedTenant`. MongoDB.Driver 3.14 comes in transitively through `Atlas.Data`. **No new package references.**

**Storage**: Read-only. Platform: `memberships`, `tenants`, `published_tenant_logos`, `published_logo_assets`. Tenant (after admission): `tenant_settings` document `appearance`. See [contracts/stored-documents.md](contracts/stored-documents.md).

**Testing**: xUnit 2.9 in the service's existing test project. Handler-level tests on the Memory provider with recording repository decorators, an in-process JWKS `CallInvoker` and a minimal `ServerCallContext` (research R-8). Run with `dotnet test` in `apps/atlas-services/feature-flag-service/` on GitHub-hosted Actions only.

**Target Platform**: Linux, .NET 10 runtime, inside the existing Development-only feature-flag-service host (loopback h2c). No transport or deployment change.

**Project Type**: web-service (one gRPC service class added to an existing host)

**Performance Goals**: None stated. At most six bounded reads per `GetConfig` and one per `GetPublishedLogo`; asset bytes ≤ 256 KiB (research R-9).

**Constraints**: Fail closed (G-3): token failure → `UNAUTHENTICATED`; dependency failure, non-admitted tenant or any malformed/inconsistent stored data → `UNAVAILABLE`; no tenant data read before membership and admission succeed. No partial brand. Error details are one fixed string. No writes.

**Scale/Scope**: 1 source file (`TenantConfigRead.cs`, ~110 lines), 2 test files (`TenantConfigReadTests.cs`, `TenantConfigReadFixture.cs`, ~50 cases), and two lines of host wiring in `Program.cs` (open item O-1).

No NEEDS CLARIFICATION remains (see [research.md](research.md)). Seven owner-facing open items are listed below; none blocks the plan.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Pre-design                     | Post-design                    | Notes                                                                                                                                                                                                                                                                                                                                                   |
| -------------------------- | ------------------------------ | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | ⚠ Pass with dependency         | ⚠ Pass with dependency         | AC-262-1 to AC-262-4 run as `dotnet test` in the service folder. That job runs on GitHub-hosted Actions and belongs to the workflows owner (O-7). The plan prescribes no local, VM or cluster runs.                                                                                                                                                     |
| G-2 No secrets in Git      | Pass                           | Pass                           | Test signing keys are generated at runtime. No configuration values or credentials are added.                                                                                                                                                                                                                                                           |
| G-3 Fail closed            | Pass                           | Pass                           | This feature's core: strict gate order, every non-`Ok` read and every shape mismatch → `UNAVAILABLE`, broken logo fails the whole read, corrupted asset bytes are never served (research R-3 to R-7).                                                                                                                                                   |
| G-4 Additive cloud IAM     | N/A                            | N/A                            | No cloud resources. The read needs only `find` on the listed collections, which the host already documents.                                                                                                                                                                                                                                             |
| G-5 Approval gates         | Pass                           | Pass                           | No deploy.                                                                                                                                                                                                                                                                                                                                              |
| G-6 One owner per contract | ⚠ Pass with recorded exception | ⚠ Pass with recorded exception | The service owns the `TenantConfigService` RPC implementation ([contracts/tenant-config-rpc.md](contracts/tenant-config-rpc.md)); the proto is consumed as-is. Stored documents are read through the shared transitional contract assemblies (`Atlas.TenantSettings.Contracts`, `Atlas.Auth.Contracts`) and are never written. See Complexity Tracking. |
| G-7 Reproducible builds    | Pass                           | Pass                           | No new packages, so no lock-file change.                                                                                                                                                                                                                                                                                                                |
| G-8 One spec, one concern  | Pass                           | Pass                           | Concern: the tenant config read RPCs. This plan names concrete artifacts only. The `Program.cs` wiring is recorded as O-1, not absorbed silently.                                                                                                                                                                                                       |
| Execution & merge          | Pass                           | Pass                           | Hosted runners only. No merge authority assumed.                                                                                                                                                                                                                                                                                                        |

**Gate result**: PASS, with one CI-owner dependency and one inherited G-6 exception. No unjustified violations.

## Project Structure

### Documentation (this feature)

```text
.specify/features/262-tenant-config-read/
├── spec.md              # symlink → specs/262-tenant-config-read.md (read-only)
├── plan.md              # this file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── tenant-config-rpc.md   # GetConfig / GetPublishedLogo: metadata, gate order, status codes, response fields
│   └── stored-documents.md    # collections read, shapes relied on, privileges, owners
└── tasks.md             # Phase 2 (/speckit-tasks; not created here)
```

### Source Code (repository root)

```text
apps/atlas-services/feature-flag-service/
├── src/
│   ├── TenantConfigRead.cs            # NEW (Delivers): GetConfig, GetPublishedLogo
│   └── Program.cs                     # EXISTING host file: + MapGrpcService<TenantConfigRead>,
│                                      #   + PublishedTenantLogo/PublishedLogoAsset in AddTenantSettingsReader (O-1)
└── tests/
    ├── TenantConfigReadFixture.cs     # NEW: shared InMemoryStore, writer + reader containers, recording
    │                                  #   repositories, JWKS CallInvoker, TestCallContext, token builder, seed helpers
    └── TenantConfigReadTests.cs       # NEW: AC-262-1 … AC-262-4
```

**Structure Decision**: Follow the spec's Design → Files: one source file in
`src/`. Tests go in the service's existing xUnit project under `tests/`,
split into a fixture file and a test file so the fixture's decorators and
fakes stay out of the assertions. The host's `Program.cs` gets the two wiring
lines and nothing else.

## Port map (source → target)

| Source (`apps/feature-flag-service/`)                                      | Target (`apps/atlas-services/feature-flag-service/`) | Change                                                                                                                                          |
| -------------------------------------------------------------------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `src/TenantConfigRead.cs` — gate order, membership and admission checks    | `src/TenantConfigRead.cs`                            | Unchanged in behaviour (research R-3).                                                                                                          |
| `src/TenantConfigRead.cs` — appearance pattern match                       | same                                                 | **Add** non-empty `Locale`/`Currency` and non-null branding entries → `UNAVAILABLE` (research R-4); avoids `ArgumentNullException` → `UNKNOWN`. |
| `src/TenantConfigRead.cs` — `Label = row.Label ?? row.Id`                  | same                                                 | Blank label (empty/whitespace) also falls back to the tenant id (research R-5, O-6).                                                            |
| `src/TenantConfigRead.cs` — logo checks                                    | same                                                 | **Add** `logo.Alt.Length == 0` → `UNAVAILABLE` (R-262-5 lower bound; research R-6).                                                             |
| `src/TenantConfigRead.cs` — `GetPublishedLogo`                             | same                                                 | Unchanged (research R-7).                                                                                                                       |
| `src/Program.cs` — `MapGrpcService<TenantConfigRead>`, entity registration | `src/Program.cs`                                     | Two lines only, if not already present (O-1).                                                                                                   |
| `tests/TrustBoundaryTests.cs` (gateway-driven `GetConfig` scenarios)       | —                                                    | Not ported here; belongs to the host's trust-boundary tests. Replaced for this feature by `TenantConfigReadTests.cs`.                           |

## Open items for the owner (non-blocking)

- **O-1 (host wiring)**: `Program.cs` is not in this spec's Delivers, but the
  RPC is unreachable without `MapGrpcService<TenantConfigRead>()` and the two
  logo entities in `AddTenantSettingsReader`. This feature adds exactly those
  lines. The host owner should confirm.
- **O-2 (layout)**: The spec delivers under
  `apps/atlas-services/feature-flag-service/`, but the repository today holds
  the service at `apps/feature-flag-service/`. Implementation targets the
  spec path and waits for the host to exist there.
- **O-3 (admission status)**: R-262-1 names no code for a tenant that fails
  admission. This plan returns `UNAVAILABLE` (research R-3).
- **O-4 (`GetPublishedLogo` failures)**: R-262-6 names only `NOT_FOUND`. A
  storage failure or an asset whose bytes do not hash to its id returns
  `UNAVAILABLE` (research R-7). The RPC reads no token.
- **O-5 (stale logo row)**: When appearance has no logo, the
  `published_tenant_logos` row is not read, so a stale row is not an error
  (research R-6).
- **O-6 (blank label)**: AC-262-3 says "missing"; this plan treats empty and
  whitespace labels as missing too (research R-5).
- **O-7 (CI job)**: `dotnet test` for the service runs in the services CI job
  owned by the workflows owner. The host's existing loopback tests in the same
  project need Mongo and the gateway's Node toolchain; this feature's tests do
  not.

## Complexity Tracking

| Violation                                                                                                                             | Why Needed                                                                                                     | Simpler Alternative Rejected Because                                                                                                  |
| ------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| G-6: stored documents read through shared transitional contract assemblies (`Atlas.TenantSettings.Contracts`, `Atlas.Auth.Contracts`) | The appearance, logo index, asset and membership shapes are written by other workloads and must stay identical | Redefining the entities in the service would fork the stored contracts. Moving them is a building-blocks concern, not this feature's. |
| G-1 dependency on CI configuration owned elsewhere                                                                                    | ACs must run on hosted Actions                                                                                 | Adding workflow files here would break G-8 and the workflows owner's single ownership.                                                |
