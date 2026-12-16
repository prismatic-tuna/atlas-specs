# Implementation Plan: feature-flag-service evaluation RPC

**Branch**: `261-flag-evaluation-rpc` (feature folder; branch not read, no git run) | **Date**: 2026-12-14 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/261-flag-evaluation-rpc.md` (via the `spec.md` symlink; read-only). User input: "Use the Stack field and Design section of spec.md as the technical context."

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Put the trust boundary in front of the existing flag engine. The
feature-flag-service at `apps/atlas-services/feature-flag-service/` gains a
gRPC host (`Program.cs`), a token verifier (`AccessTokens.cs`) and the
`atlas.featureflag.v1.FeatureFlagService` server (`FlagEvaluation.cs`).

Every `Evaluate` and `GetRevision` call goes through one fixed pipeline, and
each step has exactly one failure status (research R-3):

1. **Header**: exactly one `authorization: Bearer <token>` → else `INVALID_TOKEN` (R-261-1). No AuthService call is made for a malformed header.
2. **Keys**: `AuthService.GetJwks` with a two-second deadline on every call, keeping only RSA `sig` RS256 keys → `TRANSPORT_UNAVAILABLE` on RPC failure, `DEPENDENCY_UNAVAILABLE` when no usable key or the set is unreadable (R-261-2, D-261-1).
3. **Token**: issuer `atlas-auth`, sole audience `atlas-feature-flag-service`, RS256, zero skew, `iat` not in the future, lifetime ≤ 600 s, `sub` 1–128, valid `tenantId`, `roles` of non-empty strings → `WRONG_AUDIENCE` / `EXPIRED_TOKEN` / `INVALID_TOKEN` (R-261-3). Audience and expiry statuses are reported only for tokens whose signature verified (research R-4).
4. **Identity**: request `tenant_id`, `x-tenant-id`, `x-user-id` must equal the signed identity, and any `x-roles` header is refused → `IDENTITY_MISMATCH` (R-261-4).
5. **Membership**: a live read of `memberships/<sub>`; exactly one entry for the token tenant with exactly the token roles → else `MEMBERSHIP_DENIED`; unreadable → `DEPENDENCY_UNAVAILABLE` (R-261-5, D-261-2).
6. **Admission**: only now is the verified tenant bound and admitted through read-only `Atlas.Data` admission → else `TENANT_NOT_ADMITTED` (R-261-6).
7. **Result**: the flag engine produces `OK` with client-visible values, `revision` and `cache_revision`, or `EVALUATION_UNAVAILABLE` with registered defaults only. `GetRevision` returns only `cache_revision` (R-261-7, R-261-8).

The host serves gRPC (h2c) and `GET /healthz` on port 8080, registers storage
through the read-only tenant-settings reader, refuses to start unless
`ATLAS_DATA__TenantActivationPlan` is set and equals the active registry plan
(R-261-9), and logs no tokens, membership lists or flag values (R-261-10).
Trust-boundary tests drive the real gRPC server in-process against a fake
AuthService and run on Memory and on Mongo (disposable replica set) with zero
skips (AC-261-6).

## Technical Context

Source: the spec's **Stack** field and **Design** section, narrowed by its **Out of scope** list. Resolutions are in [research.md](research.md).

**Language/Version**: C# on .NET 10 (`net10.0`), SDK 10.0.x. Nullable, warnings as errors and lock-file restore are inherited from `apps/atlas-services/Directory.Build.props`.

**Primary Dependencies**: ASP.NET Core (Web SDK, health checks), Grpc.AspNetCore 2.76.0 (server, and the generated AuthService client through Grpc.Net.ClientFactory/Grpc.Net.Client that it brings), Microsoft.IdentityModel.JsonWebTokens 8.23.x, `Atlas.Data` + `Atlas.Data.Abstractions` (read-only admission), `Atlas.TenantSettings.Contracts` (`AddTenantSettingsReader`, policy plan id), `Atlas.Auth.Contracts` (`MembershipDoc`), MongoDB.Driver 3.14 (transitively through `Atlas.Data.MongoDb`). Protocol Buffers are compiled with Grpc.Tools `<Protobuf>` items from `apps/atlas-services/proto/` (`featureflag.proto` as server, `auth.proto` as client). buf 1.60 is not run by this feature: no `.proto` file changes (research R-1).

**Storage**: Read only. Platform: `memberships`, `tenants`, `tenant_activation_authority`, `feature_flags`. Tenant: `tenant_settings` in admitted tenant databases. Memory is the Development/test default; Mongo needs a replica set for the contract cases (AC-261-6).

**Testing**: xUnit 2.9.x, `Microsoft.AspNetCore.TestHost` (in-process gRPC over `TestServer`), `Grpc.Net.Client`, `Microsoft.Extensions.TimeProvider.Testing`, runtime-generated RSA keys, a fake `AuthService.AuthServiceClient`, and the provider attributes from `Atlas.Data.Contracts.Tests` (`ProviderFact`/`ProviderTheory`, `RequiresProviderEnvironment("ATLAS_TEST_MONGO_URL")`). The zero-skip guard `building-blocks/tools/assert-dotnet-no-skips.py` checks the TRX output.

**Target Platform**: Linux, .NET 10 runtime, behind the service mesh in the `atlas` namespace (mesh mTLS is out of scope). CI runs on GitHub-hosted `ubuntu-latest` with a single-node Mongo replica set.

**Project Type**: web-service (gRPC server inside an existing .NET service project, plus its existing xUnit test project)

**Performance Goals**: The spec sets no throughput target. Every call costs one `GetJwks` RPC (≤ 2 s, D-261-1), one membership read, one admission and the engine's reads. Results are not cached here; the gateway caches briefly (spec Risks).

**Constraints**: Fail closed (G-3): every failed or uncertain step returns a non-`OK` status and never reaches tenant data. Tenant and user come only from the signed token. No secrets in Git (G-2): tests generate keys at runtime. No tokens, membership lists or flag values in logs (R-261-10). Read-only data access (R-261-9).

**Scale/Scope**: 3 source files from the spec's Design list (`Program.cs`, `AccessTokens.cs`, `FlagEvaluation.cs`), edits to the existing `Atlas.FeatureFlagService.csproj`, and about 6 test classes plus 3 fixtures in the existing test project.

No NEEDS CLARIFICATION remains (see [research.md](research.md)). Six owner-facing open items are listed below. None blocks the plan; O-1 blocks production routing.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Pre-design                     | Post-design                    | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| -------------------------- | ------------------------------ | ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | ⚠ Pass with dependency         | ⚠ Pass with dependency         | AC-261-1…6 are designed for GitHub-hosted Actions: `dotnet test` in `apps/atlas-services/feature-flag-service/` with `ATLAS_TEST_MONGO_URL` pointing at a Mongo service container, then the zero-skip guard ([quickstart.md](quickstart.md)). The services job belongs to the workflows owner. Acceptance waits for that job and never falls back to local compute, the retired VM or the cluster.                                                                                                              |
| G-2 No secrets in Git      | Pass                           | Pass                           | No key material: AuthService signs, this service only reads the public JWKS. Test RSA keys are generated at runtime. Bearer tokens are never logged ([contracts/configuration.md](contracts/configuration.md#logging)).                                                                                                                                                                                                                                                                                         |
| G-3 Fail closed            | Pass                           | Pass                           | One status per failed step; transport or data failures are never `OK` (AC-261-4). Startup refuses a missing or mismatched activation plan (AC-261-5). Admission happens only after membership. Degraded evaluation returns registered defaults only.                                                                                                                                                                                                                                                            |
| G-4 Additive cloud IAM     | N/A                            | N/A                            | No cloud resources. The least-privilege Mongo role (R-261-9) is a deployment grant, documented in [contracts/configuration.md](contracts/configuration.md#data-access) (open item O-3).                                                                                                                                                                                                                                                                                                                         |
| G-5 Approval gates         | Pass                           | Pass                           | No deploy and no image here.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| G-6 One owner per contract | ⚠ Pass with recorded exception | ⚠ Pass with recorded exception | This service owns the `FeatureFlagService` behaviour ([contracts/rpc.md](contracts/rpc.md)); the `.proto` file is consumed, not changed. The token format and JWKS are AuthService's; this plan only consumes them ([contracts/access-token.md](contracts/access-token.md)). `memberships` is read through the transitional `Atlas.Auth.Contracts.MembershipDoc` and the tenant-settings types through `Atlas.TenantSettings.Contracts`, both recorded exceptions in building blocks. No types are added there. |
| G-7 Reproducible builds    | ⚠ Pass with dependency         | ⚠ Pass with dependency         | New packages are pinned exactly and the existing `packages.lock.json` files are regenerated on a hosted run (open item O-5).                                                                                                                                                                                                                                                                                                                                                                                    |
| G-8 One spec, one concern  | Pass                           | Pass                           | Concern: the trust boundary for `Evaluate`/`GetRevision`. The flag engine, transport security and the public route are consumed as concrete artifacts (`FlagEngine`, the mesh, the gateway) and not re-specified.                                                                                                                                                                                                                                                                                               |
| Execution & merge          | Pass                           | Pass                           | Builds and tests run only on hosted runners. No merge authority is assumed.                                                                                                                                                                                                                                                                                                                                                                                                                                     |

**Gate result**: PASS. Two CI-owner dependencies (G-1, G-7) and inherited G-6 exceptions. No unjustified violations.

## Project Structure

### Documentation (this feature)

```text
.specify/features/261-flag-evaluation-rpc/
├── spec.md              # symlink → specs/261-flag-evaluation-rpc.md (read-only)
├── plan.md              # this file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── rpc.md               # Evaluate / GetRevision: check order, status table, response shapes
│   ├── access-token.md      # consumer-side token, header and JWKS rules
│   └── configuration.md     # settings, startup refusals, port/health, data privileges, logging
└── tasks.md             # Phase 2 (/speckit-tasks; not created here)
```

### Source Code (repository root)

```text
apps/atlas-services/
├── proto/atlas/
│   ├── auth/v1/auth.proto                     # consumed (GetJwks client); unchanged
│   └── featureflag/v1/featureflag.proto       # consumed (server); unchanged
└── feature-flag-service/
    ├── README.md                              # + "Evaluation RPC" section: run, configure, data grants
    ├── src/
    │   ├── Atlas.FeatureFlagService.csproj    # + Grpc.AspNetCore, JsonWebTokens, Protobuf items, contracts refs
    │   ├── packages.lock.json                 # regenerated on hosted CI
    │   ├── Program.cs           # NEW: host, data registration, plan check, Kestrel 8080 h2c, /healthz, AuthService client
    │   ├── AccessTokens.cs      # NEW: header parse, JWKS fetch/filter, token validation → Identity | status
    │   ├── FlagEvaluation.cs    # NEW: FeatureFlagServiceBase: identity match, membership, admission, engine
    │   ├── FlagEngine.cs        # existing (consumed): EvaluateAsync / GetRevisionAsync, FlagSnapshotCache
    │   └── FlagDefaults.cs      # existing (consumed)
    └── tests/
        ├── Atlas.FeatureFlagService.Tests.csproj   # + TestHost, Grpc.Net.Client, Contracts.Tests reference
        ├── packages.lock.json
        ├── Fixtures/FlagHost.cs        # builds Program.CreateApp on TestServer; Memory/Mongo; gRPC client
        ├── Fixtures/FakeAuthService.cs # JWKS responses, outages, deadline capture, call count
        ├── Fixtures/TestTokens.cs      # runtime RSA keys; token builder with every claim overridable
        ├── AccessTokenTests.cs         # AC-261-1, AC-261-4 (R-261-1..3)
        ├── IdentityTests.cs            # AC-261-2 (R-261-4)
        ├── MembershipAdmissionTests.cs # AC-261-3 (R-261-5, R-261-6), Memory + Mongo
        ├── EvaluationResultTests.cs    # R-261-7, R-261-8, Memory + Mongo
        ├── StartupTests.cs             # AC-261-5, R-261-9, R-261-10 (port, health, read-only)
        └── LoggingTests.cs             # R-261-10 (no tokens, memberships, flag values)
```

**Structure Decision**: Use the spec's Design tree as given: the three new
files sit directly in `feature-flag-service/src/` next to the engine files.
The service project, the test project and the engine already exist (spec
Assumes); this feature edits the two project files and adds test files. The
proto path in the spec's Assumes (`proto/atlas/...`) is read relative to
`apps/atlas-services/`, where the buf module lives (research R-1).

## Port map (source → target)

The existing `apps/feature-flag-service/` tree is a reference implementation. The spec alone defines what "done" means.

| Source (existing tree)                                  | Target              | Change                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------------------------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `src/Program.cs`                                        | `Program.cs`        | The Development-only guard and the `localhost:5002` listener are **dropped**; the host listens on `0.0.0.0:8080` h2c (R-261-10) and relies on the mesh (spec Out of scope, open item O-1). Adds `/healthz`, an explicit refusal when `ATLAS_DATA__TenantActivationPlan` is unset (the shared `VerifyPolicy` skips its check in that case), and a configured AuthService address instead of the hard-coded `127.0.0.1:5001`. `TenantConfigRead` and logo registrations are **not ported** (separate concern). |
| `src/AccessTokens.cs`                                   | `AccessTokens.cs`   | Logic kept. The `Bearer` parse, key filter and claim checks become small testable functions. Audience/expiry statuses are reported only after the signature verified (research R-4).                                                                                                                                                                                                                                                                                                                         |
| `src/FlagEvaluation.cs`                                 | `FlagEvaluation.cs` | Logic kept. Logging narrowed to fixed event ids with no identity, membership or flag data (R-261-10).                                                                                                                                                                                                                                                                                                                                                                                                        |
| `tests/TrustBoundaryTests.cs`                           | `tests/*Tests.cs`   | Split by requirement. The non-Development refusal test is replaced by the plan-mismatch test (AC-261-5).                                                                                                                                                                                                                                                                                                                                                                                                     |
| `src/TenantConfigRead.cs`, `SettingsWriter*.cs`, `ops/` | —                   | Not ported (other concerns).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |

## Open items for the owner (non-blocking)

- **O-1 (mesh authorisation for this workload)**: The spec leaves mTLS to the
  mesh, but no artifact grants the gateway → feature-flag-service path or the
  feature-flag-service → AuthService `GetJwks` path. The mesh's default-deny
  policy and AuthService's gateway-only allow-list in
  `infra/gcp/gke/mesh/mesh-policy.yaml` would deny both. This plan drops the
  reference host's Development-only guard as the spec implies, so the service
  must not receive traffic until those mesh rules exist (research R-9).
- **O-2 (health probe protocol)**: Port 8080 is h2c only, because cleartext
  Kestrel cannot negotiate HTTP/1.1 and HTTP/2 on one port. `GET /healthz`
  therefore answers over HTTP/2 only. A kubelet `httpGet` probe (HTTP/1.1)
  cannot use it; the deploy owner picks a gRPC/exec probe or asks for a second
  HTTP/1.1 port (research R-8).
- **O-3 (Mongo role)**: R-261-9's privileges are a database grant owned by
  the deployment. This feature enforces read-only use in code (no writable
  registration, no tenant work) and documents the role; it cannot create it.
- **O-4 (role comparison)**: "Exactly the token's roles" is implemented as
  ordinal set equality (order and duplicates ignored). An empty `roles` array
  is valid only if the membership's roles are also empty (research R-6).
- **O-5 (lock files)**: The regenerated `packages.lock.json` files must come
  from a hosted run (G-1, G-7).
- **O-6 (admission vs unavailable)**: R-261-6 maps every failed admission to
  `TENANT_NOT_ADMITTED`, including an unreadable registry. The gateway cannot
  tell "not admitted" from "registry down" there; logs can (research R-7).

## Complexity Tracking

| Violation                                                                               | Why Needed                                                                  | Simpler Alternative Rejected Because                                                            |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| G-6: `memberships` and tenant-settings types read through shared transitional contracts | The stored shapes are shared with AuthService and the settings owner        | Redefining them here would fork stored contracts; moving them is the building-blocks follow-up. |
| G-1 / G-7 dependency on CI configuration owned elsewhere                                | ACs need hosted Actions with a Mongo service; lock files come from that run | Adding workflow files here would break G-8 and the workflows owner's ownership.                 |
