# Research: feature-flag-service tenant config read

Phase 0 output for [plan.md](plan.md). Sources: the spec's Stack field and
Design section, the Atlas constitution, the contract
`proto/atlas/featureflag/v1/featureflag.proto`, the public surface of
`Atlas.Data` / `Atlas.Data.Abstractions` / `Atlas.TenantSettings.Contracts` /
`Atlas.Auth.Contracts`, and the existing `apps/feature-flag-service/` tree
(`src/TenantConfigRead.cs`, `src/AccessTokens.cs`, `src/Program.cs`,
`tests/TrustBoundaryTests.cs`), used as a reference implementation only. The
spec alone defines "done". No network lookups were made.

The Technical Context had no NEEDS CLARIFICATION entries: every Stack item is
already pinned by the service project. The decisions below resolve the places
where the spec's wording leaves more than one reasonable implementation.

## R-1 Target location and reference implementation

- **Decision**: Deliver `TenantConfigRead.cs` at
  `apps/atlas-services/feature-flag-service/src/` and the tests at
  `apps/atlas-services/feature-flag-service/tests/`, as the spec's Delivers
  field and Design → Files say. The current file
  `apps/feature-flag-service/src/TenantConfigRead.cs` is ported, with the
  changes in the plan's port map; it is not edited in place.
- **Rationale**: The spec and the repository layout guide both place services
  under `apps/atlas-services/`. The existing file already implements most of
  R-262-1 to R-262-6, so porting keeps proven gating order and status mapping.
- **Alternatives considered**: Edit `apps/feature-flag-service/` in place.
  Rejected: it contradicts the spec's Delivers path. If the service host has
  not moved yet when this feature is implemented, implementation waits for
  the host (open item O-2) rather than writing to two trees.

## R-2 Host wiring outside the Delivers list

- **Decision**: The handler needs two lines in the host's `Program.cs`:
  `app.MapGrpcService<TenantConfigRead>()`, and the platform entities
  `PublishedTenantLogo` and `PublishedLogoAsset` passed to
  `AddTenantSettingsReader(configuration, typeof(MembershipDoc), …)`. This
  feature makes exactly those two edits and nothing else in `Program.cs`.
- **Rationale**: Without them the RPC is not served and the logo repositories
  cannot be resolved. `Program.cs` belongs to the host and its evaluation RPC,
  so the edit is recorded as open item O-1 for the host owner to accept.
- **Alternatives considered**: A `TenantConfigRegistration.cs` extension method
  called from `Program.cs`. Rejected: it still needs a `Program.cs` edit and
  adds a file that the spec does not list.

## R-3 Gate order and status mapping (R-262-1, D-262-1)

- **Decision**: `GetConfig` runs strictly in this order and stops at the first
  failure. Nothing tenant-scoped is resolved or read before step 4 succeeds.

  | Step | Check                                                                                                                                        | Failure → gRPC status                                                                                                                |
  | ---- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
  | 1    | `AccessTokens.VerifyAsync` (issuer `atlas-auth`, audience exactly `atlas-feature-flag-service`, RS256, ≤ 10 min, `sub`, `tenantId`, `roles`) | `InvalidToken`, `WrongAudience`, `ExpiredToken` → `UNAUTHENTICATED`; `DependencyUnavailable`, `TransportUnavailable` → `UNAVAILABLE` |
  | 2    | Read `memberships/<sub>`                                                                                                                     | `NotFound` → `PERMISSION_DENIED`; any other non-`Ok`, a `null` entry list or `Id ≠ sub` → `UNAVAILABLE`                              |
  | 3    | Exactly one entry with `TenantId == tenantId`, and its role set equals the token's role set (ordinal)                                        | zero or ≥ 2 entries, or different roles → `PERMISSION_DENIED`                                                                        |
  | 4    | Bind `VerifiedTenant.TenantId`, then `TenantAdmission.AdmitAsync`                                                                            | any non-`Ok` → `UNAVAILABLE`                                                                                                         |

- **Role equality**: set equality with `StringComparer.Ordinal`, so order and
  duplicates do not matter but case does. "Exact roles" in R-262-1 is read as
  "same set"; no role grants more than another for this read.
- **Admission failure code**: the spec names no code for a tenant that is not
  admitted (suspended, migrating, unprobed). This plan uses `UNAVAILABLE`, as
  the reference implementation does. It does not reveal tenant state to a
  caller whose membership is valid, and the portal already falls back to
  neutral presentation on failure. Open item O-3.
- **Audience**: `AccessTokens` is shared with the evaluation RPC and is not
  changed (D-262-1). Every call re-verifies membership and admission on its
  own.
- **Error detail**: every `RpcException` carries the same fixed detail,
  `"Tenant config unavailable."`, so no status reveals which check failed
  beyond its code.
- **Alternatives considered**: `FAILED_PRECONDITION` for non-admitted tenants.
  Rejected: it would be the only code that tells a caller the tenant's
  lifecycle state, and the spec groups admission with the dependencies.

## R-4 Appearance document validation (R-262-2)

- **Decision**: After admission, read `tenant_settings/appearance` through an
  `IRepository<TenantSettingsDocument>` resolved from the request scope (it
  must be resolved after the tenant is bound). Return `UNAVAILABLE` unless all
  of these hold:
  - read status `Ok` and a document is present;
  - `SchemaVersion == 1`;
  - `Overrides is null`;
  - `Appearance` is present and `Appearance.Branding` is present;
  - `Locale` and `Currency` are non-empty strings;
  - every branding key and value is a non-null string (keys non-empty).
- **Rationale**: R-262-2 lists schema, branding and overrides. The extra
  null/empty checks close a gap in the reference implementation: a stored
  document with a missing `locale` deserialises to `null`, and assigning
  `null` to a protobuf string field throws `ArgumentNullException`, which
  gRPC reports as `UNKNOWN`, not `UNAVAILABLE`. That breaks R-262-1's mapping
  and "fail closed rather than show half a brand".
- **Not checked here**: BCP 47 / ISO 4217 / IANA validity and colour contrast.
  The spec puts branding checks out of scope; the writer validates before
  storing.
- **Unknown extra fields** (`AdditionalFields` on the document, appearance or
  logo) are ignored, not rejected. The existing loopback fixture seeds an
  extra `label` field in appearance and expects the registry label to win;
  rejecting would break that consumer and is not what R-262-2 lists.
- **Alternatives considered**: A `catch (Exception)` that maps everything to
  `UNAVAILABLE`. Rejected: it would also hide programming errors and
  cancellation. Explicit guards cover every stored-shape failure.

## R-5 Registry row and label (R-262-3, R-262-4, AC-262-3)

- **Decision**: Read `tenants/<tenantId>` (platform) after the appearance
  read. Return `UNAVAILABLE` unless the status is `Ok`, the row exists,
  `row.Id == tenantId`, and the versioned row's `Version` equals
  `ResolvedTenantScope.RegistryVersion` from step 4.
- **Label**: `row.Label` when it is not null, empty or whitespace; otherwise
  the tenant id. AC-262-3 says "missing"; an empty or whitespace label shows
  nothing useful, so it counts as missing (open item O-6).
- **Rationale**: The version equality detects a registry change between
  admission and the read, so a label and an admission decision never come
  from different registry states.
- **Alternatives considered**: Read the registry before the appearance.
  Equivalent for correctness; the reference order is kept to minimise the
  port diff.

## R-6 Logo reference (R-262-5, D-262-2)

- **Decision**: When `Appearance.Logo` is `null`, the response has no
  `logo_url`/`logo_alt` and the logo index is not read. When it is present,
  read `published_tenant_logos/<tenantId>` and return `UNAVAILABLE` unless:
  - the read is `Ok` and the row exists with `row.Id == tenantId`;
  - `PublishedLogoAsset.MediaType(row.AssetId)` is not null (64 lower-case
    hex characters, `.`, then `png`, `webp` or `svg`);
  - `logo.Url == "/api/tenant/assets/" + row.AssetId` (ordinal);
  - `logo.Alt` is 1 to 160 UTF-16 code units and contains no
    `char.IsControl` character.
    Then set `logo_url = logo.Url` and `logo_alt = logo.Alt`.
- **Length unit**: UTF-16 code units (`string.Length`), the same unit the
  operator tool and the gateway's projection use, so the three never disagree
  on the boundary.
- **Empty alt**: the reference implementation accepts `""`. R-262-5 requires
  at least one character, so the port adds the lower bound.
- **Asset row**: `GetConfig` does not read `published_logo_assets`; the asset
  is fetched later through `GetPublishedLogo`, which fails on its own.
- **Stale index row without an appearance logo**: not read and not an error
  (open item O-5). It exposes nothing and the operator transaction removes it.
- **Alternatives considered**: Drop the logo on mismatch. Rejected by D-262-2.

## R-7 `GetPublishedLogo` (R-262-6)

- **Decision**:
  - No authorization metadata is read and `VerifiedTenant` is never bound.
    No tenant database is opened.
  - `MediaType(asset_id) is null` → `NOT_FOUND` before any read (covers empty,
    upper-case hex, unknown extension, path-like ids).
  - Read `published_logo_assets/<asset_id>`: `NotFound`, or a row with
    `References == 0` → `NOT_FOUND`.
  - Any other non-`Ok` status, or a row that fails
    `PublishedLogoAsset.IsValidFor(asset_id)` (id, extension, 1 byte to
    256 KiB, SHA-256 of content equals the id) → `UNAVAILABLE`.
  - Otherwise return `content` = the stored bytes.
- **Rationale**: Logos are public and immutable, and the gateway's asset route
  needs no session, so a token would add nothing. Serving bytes whose hash
  does not match the id would poison year-long caches, so corruption fails
  closed. The spec names only `NOT_FOUND`; the `UNAVAILABLE` case is open
  item O-4.
- **Alternatives considered**: Require a flags token. Rejected: there is no
  caller identity on the public asset route, and the spec says the RPC needs
  no tenant data.

## R-8 Test approach (AC-262-1 … AC-262-4)

- **Decision**: Handler-level xUnit tests in
  `tests/TenantConfigReadTests.cs`, with support code in
  `tests/TenantConfigReadFixture.cs`:
  - **Storage**: two DI containers sharing one `InMemoryStore`. A writer
    container (`AddTenantSettingsStorage`) seeds activation authority,
    memberships, provisioned tenants, appearance, logo rows and assets. A
    reader container (`AddTenantSettingsReader` with `MembershipDoc`,
    `PublishedTenantLogo`, `PublishedLogoAsset`) resolves `TenantConfigRead`
    per test scope, as the host does.
  - **Recording decorators** replace `IRepository<TenantSettingsDocument>`,
    `IRepository<TenantRegistration>`, `IRepository<PublishedTenantLogo>`,
    `IRepository<PublishedLogoAsset>` and `IRepository<MembershipDoc>` in the
    reader container. They count reads and can inject a status
    (`Unavailable`) or run a hook before returning. AC-262-1 is asserted as
    "zero appearance reads"; the registry version race in R-262-3 is produced
    by a hook on the appearance read that replaces the registry row.
  - **Tokens**: `AccessTokens` is constructed with an
    `AuthService.AuthServiceClient` over an in-process `CallInvoker` that
    returns a runtime-generated RSA-3072 JWKS, an empty key set, malformed
    JSON or an `RpcException`. No loopback port is opened, so these tests do
    not join the loopback test collection.
  - **Call context**: a small `ServerCallContext` subclass that carries
    request headers and a cancellation token.
- **Rationale**: AC-262-2 needs about thirty malformed-data cases. Driving
  them through a real host per case is slow and needs fixed ports. The handler
  is the delivered unit, and the shared `AccessTokens` and admission code are
  used unchanged.
- **Mongo**: these cases run on Memory only. The spec's acceptance does not ask
  for a provider matrix, and the host's existing loopback test exercises
  `GetConfig` on Mongo end to end. No new test environment variable is added.
- **Packages**: no new package references. `Grpc.Core.Testing` was considered
  for `TestServerCallContext` and rejected: legacy package, extra lock-file
  entry (G-7), and a 30-line subclass suffices.
- **Alternatives considered**: Extend the loopback trust-boundary test.
  Rejected: that file belongs to the host's trust-boundary tests, and its
  cases need the gateway's Node toolchain.

## R-9 Performance and limits

- **Decision**: No throughput target (the spec sets none). A successful
  `GetConfig` does at most: one JWKS fetch (2 s deadline, owned by
  `AccessTokens`), one membership read, admission, one appearance read, one
  registry read and one logo-row read. `GetPublishedLogo` does one read and
  returns at most 256 KiB, well inside gRPC's default 4 MiB message limit.
- **Rationale**: The service caches nothing for this RPC; the gateway owns
  response caching and size budgets.
