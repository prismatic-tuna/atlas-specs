# Research: feature-flag-service evaluation RPC

Phase 0 output for [plan.md](plan.md). Sources: the spec's Stack field and
Design section, the Atlas constitution, the `Atlas.Data` and
`Atlas.TenantSettings.Contracts` public surfaces, the two `.proto` files, and
the existing `apps/feature-flag-service/` tree, used as a reference
implementation only. No network lookups were made. Version-specific API
details must be confirmed against the pinned packages when the lock files are
regenerated on hosted CI.

## R-1 Stack entries and the proto location

- **Decision**: Reference Grpc.AspNetCore 2.76.0 (server + generated client),
  Microsoft.IdentityModel.JsonWebTokens 8.23.x and the existing `Atlas.Data`
  building blocks (MongoDB.Driver 3.14 transitively), all pinned exactly.
  Compile `apps/atlas-services/proto/atlas/featureflag/v1/featureflag.proto`
  with `GrpcServices="Server"` and `apps/atlas-services/proto/atlas/auth/v1/auth.proto`
  with `GrpcServices="Client"`. buf 1.60 stays the module's lint/breaking tool
  and is not run here, because no `.proto` file changes.
- **Rationale**: The spec's Assumes path `proto/atlas/featureflag/v1/...`
  matches the buf module rooted at `apps/atlas-services/proto/`. Server-only
  and client-only generation keeps unused stubs out of the assembly.
- **Alternatives considered**: `GrpcServices="Both"` for both files (the
  reference). Rejected: it generates an AuthService server base and a
  FeatureFlag client nobody uses. A copy of the protos inside the service.
  Rejected: forks the contract (G-6).

## R-2 Host shape and testability

- **Decision**: `Program` is a static class with
  `Main(args) => CreateApp(WebApplication.CreateBuilder(args)).RunAsync()` and
  `internal static WebApplication CreateApp(WebApplicationBuilder builder)`.
  Tests build the app with `builder.WebHost.UseTestServer()`, replace the
  AuthService client with a fake, and call it through
  `GrpcChannel.ForAddress(server.BaseAddress, new() { HttpHandler = server.CreateHandler() })`.
- **Rationale**: Exercises the real gRPC pipeline, interceptors and status
  serialisation in-process, with no ports, so tests are deterministic on a
  hosted runner.
- **Alternatives considered**: `WebApplicationFactory<Program>`. Viable, but
  `CreateApp` lets startup-refusal tests observe `StartAsync` failures
  without a process boundary. Calling `FlagEvaluation` methods directly.
  Rejected: skips metadata parsing, which is the boundary under test.

## R-3 Outcome model

- **Decision**: Every checked outcome is returned as gRPC status `OK` with the
  `EvaluationStatus` in the response body; the body carries no flags or
  revisions unless the status is `OK` (or `EVALUATION_UNAVAILABLE` with
  defaults for `Evaluate`). Only an unexpected exception becomes gRPC
  `INTERNAL` with a fixed message and no detail; caller cancellation surfaces
  as `CANCELLED`. The pipeline order is fixed (plan Summary), and the first
  failing step decides the status.
- **Rationale**: The contract defines `EvaluationStatus`, and Goal 3 asks the
  gateway to tell unauthenticated, denied and unavailable apart. A single
  ordered pipeline makes each status reachable by exactly one cause and lets
  tests prove "no tenant data read before membership" by step.
- **Alternatives considered**: Map statuses to gRPC codes
  (`UNAUTHENTICATED`, `PERMISSION_DENIED`, `UNAVAILABLE`). Rejected: loses
  the finer statuses the contract already has, and the gateway would have to
  parse trailers.

## R-4 Token validation (R-261-1, R-261-3)

- **Decision**:
  - Header: `RequestHeaders.GetAll("authorization")` must have exactly one
    entry, matching `^Bearer [^ ]+$` with the scheme compared
    case-insensitively (RFC 7235) and the token being a readable compact JWS
    of at most 8 192 characters. Anything else → `INVALID_TOKEN`, before any
    AuthService call.
  - `JsonWebTokenHandler.ValidateTokenAsync` with `ValidIssuer = "atlas-auth"`,
    `ValidAlgorithms = [RS256]`, `IssuerSigningKeys` = filtered JWKS,
    `TryAllIssuerSigningKeys = false` (the `kid` must name a key),
    `RequireExpirationTime = true`, `RequireSignedTokens = true`,
    `ClockSkew = 0`, and an `AudienceValidator` that accepts only the exact
    audience list `["atlas-feature-flag-service"]` (a single string or a
    one-element array).
  - Status mapping: `SecurityTokenInvalidAudienceException` →
    `WRONG_AUDIENCE`; `SecurityTokenExpiredException` → `EXPIRED_TOKEN`;
    everything else → `INVALID_TOKEN`. Because the handler's check order is an
    implementation detail, `AccessTokens` reports `WRONG_AUDIENCE` or
    `EXPIRED_TOKEN` only after confirming the signature verifies against a
    usable key (signature-only validation pass); a forged token always yields
    `INVALID_TOKEN`.
  - After validation: `iat` present and `≤ now`; `exp − iat ≤ 600 s`; `sub`
    1–128 chars and not whitespace; `tenantId` a string accepted by
    `TenantId.Validate`; `roles` a JSON array whose items are non-empty,
    non-whitespace strings. Failures → `INVALID_TOKEN`.
- **Rationale**: Encodes R-261-3 exactly. Refusing to label forged tokens as
  expired or wrong-audience removes a probing oracle and keeps "expired"
  meaning "a real token that aged out", which is what the gateway acts on.
- **Alternatives considered**: Trust the handler's exception for every case
  (the reference). Kept as the primary mechanism, guarded by the
  signature-first rule and a test (forged + wrong audience → `INVALID_TOKEN`).

## R-5 JWKS per request (R-261-2, D-261-1)

- **Decision**: `AuthService.AuthServiceClient` is registered through
  `AddGrpcClient` with the address from `FeatureFlags:AuthServiceAddress`
  (an absolute `http` URI; the mesh sidecar provides mTLS). Each call does
  `GetJwksAsync(new(), deadline: now + 2 s, cancellationToken: call token)`.
  Any `RpcException` (including `DeadlineExceeded`, `Unavailable`,
  `Cancelled`) → `TRANSPORT_UNAVAILABLE`. A response that is not a parseable
  JWKS, or that has no key with `kty = RSA`, `use = sig`, `alg = RS256`, a
  non-empty `kid`, `n` and `e`, → `DEPENDENCY_UNAVAILABLE`. Keys are never
  cached between calls. No retry.
- **Rationale**: Directly encodes D-261-1. No retry keeps the two-second
  bound; the gateway decides whether to retry.
- **Alternatives considered**: Cache the JWKS for its token lifetime.
  Rejected by D-261-1. Default the address to loopback outside Development.
  Rejected: fail closed (G-3); only Development gets `http://127.0.0.1:5001`.

## R-6 Identity match and membership (R-261-4, R-261-5, D-261-2)

- **Decision**:
  - Identity: non-empty `request.tenant_id` must equal `tenantId`; each of
    `x-tenant-id` / `x-user-id` may appear at most once and, if present, must
    equal `tenantId` / `sub` (ordinal). Two copies of either header, or any
    `x-roles` header (even empty), → `IDENTITY_MISMATCH`.
  - Membership: `IRepository<MembershipDoc>.GetAsync(sub)` on every call.
    `NotFound` → `MEMBERSHIP_DENIED`. Any other non-`Ok`, a document whose
    `Id ≠ sub`, a `null` `Memberships` array or a `null` entry →
    `DEPENDENCY_UNAVAILABLE`. Entries with `TenantId == tenantId`: zero or two
    or more → `MEMBERSHIP_DENIED`; exactly one with roles that are not the same
    ordinal set as the token's → `MEMBERSHIP_DENIED`.
- **Rationale**: "A removed member keeps a valid token for up to ten minutes"
  (D-261-2); the live read closes that. Duplicate entries are ambiguous, so
  they deny. Set equality is the reasonable reading of "exactly the token's
  roles" (open item O-4).
- **Alternatives considered**: Use AuthService's membership RPC. Rejected: an
  extra network hop, and the spec names the platform document.

## R-7 Admission and the registry row (R-261-6)

- **Decision**: Only after membership passes, set the scoped `VerifiedTenant`
  (`ITenantContext`) to the token tenant (bind once; a second bind to another
  tenant fails), then `TenantAdmission.AdmitDetailedAsync`. Any non-`Ok` →
  `TENANT_NOT_ADMITTED`. Then read `IRepository<TenantRegistration>` for the
  tenant; it must be `Ok`, have `Id == tenantId` and a version equal to the
  admission's `RegistryVersion`, else `TENANT_NOT_ADMITTED`. The engine gets
  that versioned row (plan and storage version for the cache revision).
  Logs distinguish "not admitted" (`NotFound`) from "registry unavailable"
  at Debug/Warning without the tenant id.
- **Rationale**: R-261-6 names one status for every failed admission. The
  version check stops an engine read against a registry row that changed
  after admission. Distinguishing in logs keeps operations able to see
  outages (open item O-6).
- **Alternatives considered**: Map an unreadable registry to
  `DEPENDENCY_UNAVAILABLE`. More useful to the gateway but contradicts
  R-261-6's wording; flagged as O-6.

## R-8 Port, protocols and health (R-261-10)

- **Decision**: Kestrel listens on `0.0.0.0:8080` with `HttpProtocols.Http2`
  (h2c). `AddHealthChecks()` with no dependency checks; `MapHealthChecks("/healthz")`
  on the same endpoint returns `200 Healthy`. `Kestrel` configuration
  sections from appsettings/env are ignored so the port cannot drift; the
  test host replaces Kestrel with `TestServer`.
- **Rationale**: One port as the spec says. Without TLS there is no ALPN,
  so `Http1AndHttp2` would serve HTTP/1.1 only and break gRPC.
- **Consequence**: `/healthz` is HTTP/2-only (open item O-2). A startup
  smoke test binds 8080 for real and calls `/healthz` with
  `HttpVersion.Version20` / `RequestVersionExact`.
- **Alternatives considered**: A second HTTP/1.1 health port. Not in the
  spec; offered to the deploy owner.

## R-9 Environment and transport posture

- **Decision**: No Development-only guard. The host trusts the mesh for
  transport (spec Out of scope) and its own token checks for authorisation.
  The README and [contracts/configuration.md](contracts/configuration.md)
  state that traffic must not be routed until the mesh admits gateway →
  flags and flags → AuthService `GetJwks`.
- **Rationale**: The spec names port 8080 and a mesh, not Development. Keeping
  the reference guard would make AC-261-5 and R-261-10 untestable in the
  deployed shape.
- **Risk**: Without mesh rules the gateway is denied and every call fails
  closed (`TRANSPORT_UNAVAILABLE` for JWKS), so the failure mode is safe but
  total. Recorded as O-1.

## R-10 Activation plan and read-only data (R-261-9)

- **Decision**: `builder.Services.AddTenantSettingsReader(configuration, typeof(MembershipDoc))`
  (read-only admission with the shared manifest and plan; engine entities in
  the host assembly are discovered). Before `Build()`, `Program` refuses to
  start when `ATLAS_DATA__TenantActivationPlan` is unset or differs from
  `TenantSettingsPolicy.Plan.GetId(TenantSettingsPolicy.Manifest)`; the
  shared `VerifyPolicy` hosted service then refuses when the stored
  `tenant_activation_authority/current` plan differs or cannot be read. Set
  `ATLAS_DATA__RunTenantWork=false` is not needed because read-only admission
  registers no tenant work; a startup test asserts no
  `TenantProvisioningCoordinator`, `ITenantIndexManifest` writer or tenant
  work hosted service is resolvable.
- **Rationale**: The shared `VerifyPolicy` returns early when no plan is
  configured, which would let the service start without the check R-261-9
  requires. The explicit guard closes that.
- **Alternatives considered**: Change `VerifyPolicy` in building blocks.
  Rejected: another owner's code (G-6, G-8).

## R-11 Logging (R-261-10)

- **Decision**: `FlagEvaluation` and `AccessTokens` log only fixed messages
  with an `EventId` and the resulting `EvaluationStatus`; never the token,
  header values, `sub`, tenant id, roles, membership entries or flag
  keys/values. gRPC's built-in request logging stays at its default (no
  message bodies). A test captures all log output at `Trace` through an
  in-memory `ILoggerProvider` and asserts it contains none of the token,
  role names, user id, tenant id or flag keys used by the fixture.
- **Rationale**: Tenant and user ids are not secrets but are personal/tenant
  data and appear in the spec's "membership lists" concern; leaving them out
  is the simplest testable rule.
- **Alternatives considered**: Redacting formatters. Rejected: easy to bypass
  with a new log call; the absence test is stronger.

## R-12 Test strategy (AC-261-1…6)

- **Decision**: `FlagHost` builds the app per test with Memory or Mongo.
  `MembershipAdmissionTests` and `EvaluationResultTests` are abstract suites
  with `Memory` (`[Fact]`) and `Mongo` (`[ProviderFact]` +
  `[RequiresProviderEnvironment("ATLAS_TEST_MONGO_URL")]`) subclasses; each
  Mongo test uses a fresh database `flags_test_<guid>` seeded with the
  activation authority, a tenant registration, a membership document and a
  `feature_flags/snapshot`, and drops it afterwards. Token tests use Memory
  only (no storage behaviour). Time-dependent cases use `FakeTimeProvider`
  where the handler allows, and otherwise tokens minted relative to
  `DateTime.UtcNow` with margins of at least 60 s. CI runs
  `assert-dotnet-no-skips.py` over the TRX files.
- **Rationale**: Matches the `Atlas.Data` contract-test pattern and the
  spec's AC-261-6.
