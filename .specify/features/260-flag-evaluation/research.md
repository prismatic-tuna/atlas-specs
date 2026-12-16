# Research: feature-flag-service flag model and evaluation

Phase 0 output for [plan.md](plan.md). Sources: the spec's Stack field and
Design section, the Atlas constitution, the `Atlas.Data.Abstractions` public
surface (`IRepository<T>`, `DataResult<T>`, `Versioned<T>`,
`TenantRegistration.CommercialPlan`), `Atlas.TenantSettings.Contracts`
(`TenantSettingsDocument`), and the existing `apps/feature-flag-service/`
tree, used as a reference implementation only. No network lookups were made.
Version-specific API details must be confirmed against the pinned packages
when the lock files are generated on hosted CI.

## R-1 Stack entries outside this feature's scope

- **Decision**: Reference .NET 10, the ASP.NET Core shared framework (for
  `ILogger<T>` and `TimeProvider` wiring), `Atlas.Data.Abstractions`,
  `Atlas.TenantSettings.Contracts` and xUnit 2.9.x. SHA-256 comes from
  `System.Security.Cryptography` in the BCL. Do **not** reference
  Grpc.AspNetCore 2.76, `Protobuf` items or the generated
  `atlas.featureflag.v1` types. Do not reference MongoDB.Driver directly.
- **Engine output**: The engine returns its own domain types
  (`FlagEvaluation`, `FlagValue`, `FlagEvaluationStatus`), not
  `EvaluateResponse`. The RPC host maps them to the wire contract.
- **Rationale**: The spec says "How callers are authenticated and how results
  leave the service are separate concerns." The reference engine returns proto
  messages, which couples the decision logic to the transport and forces the
  proto toolchain into this feature. MongoDB.Driver 3.14 reaches the service
  only through the Mongo provider, which this feature does not register.
- **Alternatives considered**: Keep the proto types as the engine result, as
  the reference does. Rejected: it drags `buf`/`Grpc.Tools` into a pure-logic
  feature and makes the engine untestable without generated code. Flagged as
  O-1.

## R-2 Project scaffolding

- **Decision**: The spec _assumes_ a service project at
  `apps/atlas-services/feature-flag-service/src/` and delivers only files in
  it. No spec's Delivers creates that project. If it does not exist when this
  feature is implemented, create the minimum needed to build and test:
  - `src/Atlas.FeatureFlagService.csproj`: `Microsoft.NET.Sdk` (library),
    `FrameworkReference Microsoft.AspNetCore.App`, relative
    `ProjectReference`s to `building-blocks/Atlas.Data.Abstractions` and
    `building-blocks/Atlas.TenantSettings.Contracts`, and
    `InternalsVisibleTo Atlas.FeatureFlagService.Tests`. Target framework,
    nullable and warnings as errors are inherited from
    `apps/atlas-services/Directory.Build.props`.
  - `tests/Atlas.FeatureFlagService.Tests.csproj` (xUnit).
  - `Atlas.FeatureFlagService.slnx` in the service folder, so that the
    acceptance command `dotnet test` in
    `apps/atlas-services/feature-flag-service/` finds exactly one solution.
  - Two entries in `apps/atlas-services/Atlas.Services.slnx`.

  If the project already exists, add only the references above that are
  missing.

- **Rationale**: A Web SDK project needs an entry point (`Program.cs`), which
  the RPC host delivers later. A library compiles on its own. The host can
  switch the SDK to `Microsoft.NET.Sdk.Web` without touching these files.
- **Alternatives considered**: Ship a placeholder `Program.cs`. Rejected: it
  would be a file outside Delivers that the host feature then overwrites.
  Flagged as O-2.

## R-3 Stored document types and strict reading

- **Decision**: `PlatformFlags`, `FlagDefinition`, `FlagRule`,
  `FlagRollout` and `VariantWeight` are immutable records in `FlagEngine.cs`,
  annotated with `[JsonUnmappedMemberHandling(Disallow)]` and explicit
  `[JsonPropertyName]` camelCase names. `PlatformFlags` is
  `[Entity("feature_flags", Scope.Platform)]`. `tenantEditable` and
  `clientVisible` are `[JsonRequired]`. Rule values are `JsonElement?`, so a
  wrong JSON kind is caught by validation, not by a cast.
- **Consequence**: Both providers deserialise with `System.Text.Json`. An
  unknown member, a missing required member or a wrong primitive type (for
  example `weight: 1.5`) makes the repository read fail with a non-`Ok`
  status. That status is handled exactly like an unavailable read: no values
  are evaluated (R-260-3).
- **Rationale**: Fail closed (G-3). Every malformed snapshot either fails to
  read or fails validation, and both paths end in the same unavailable result.
- **Alternatives considered**: Lenient reading plus validation of a
  `JsonDocument`. Rejected: two models of the same document, and the lenient
  one silently drops unknown fields.

## R-4 Snapshot validation (R-260-1 to R-260-3, R-260-12)

- **Decision**: `FlagEngine.Validate(PlatformFlags)` returns a
  `SnapshotCheck` value: `Valid` or the first failing reason (an enum such as
  `WrongId`, `WrongSchemaVersion`, `EmptyRevision`, `TooManyDefinitions`,
  `InvalidKey`, `DuplicateKey`, `InvalidType`, `InvalidVariants`,
  `InvalidRule`, `InvalidPlanKey`, `UnexpectedVariants`). The reason is used
  by tests and by a log line; it never reaches a caller. The full rule list
  is in [data-model.md](data-model.md).
- **Interpretations** (recorded so tests can be exact):
  - "chars" means .NET `string.Length` (UTF-16 code units). A key or variant
    that is empty or only whitespace is invalid.
  - `revision` must be non-empty. The spec sets no other limit, and none is
    added.
  - A boolean flag must not carry `variants`. A variant flag must carry at
    least one.
  - `plans` may be absent or empty. Each plan key must be a valid plan key
    (R-260-7) and each plan rule a valid rule.
  - A rule with both `value` and `rollout`, or neither, is invalid.
  - The weight sum is computed in `long`, so overflow cannot wrap to 10 000.
  - `safeDefault` is read so strict reading does not reject it, and is then
    ignored. It is not validated (R-260-12 says SHOULD for writers and MUST
    ignore for the evaluator).
- **Rationale**: Validation is a pure function, so AC-260-1 can be a
  table-driven theory with one row per rule.

## R-5 Precedence (R-260-5, R-260-6)

- **Decision**: For each definition with `clientVisible = true`, in snapshot
  order:
  1. `killSwitch` → `FlagDefaults.Get(key)`.
  2. No recognised plan → disabled (`Enabled = false`, no variant).
  3. `tenantEditable` and an override exists for the key → the override's
     value.
  4. `plans[plan]` exists → that rule.
  5. `globalDefault`.

  Rules resolve as in R-8. The evaluation `Status` is `Ok` on all five paths,
  including path 2: an unrecognised plan is a restrictive answer, not an
  unavailable one, so it carries both revisions.

- **Rationale**: This is the spec's order verbatim. Step 3 uses the override
  that R-7 already validated, so an invalid override can never reach step 3.
- **Alternatives considered**: Return `Unavailable` for an unrecognised plan.
  Rejected: R-260-7 requires disabled values _except_ active kill switches,
  which `Unavailable` (public defaults only) cannot express.

## R-6 Commercial plan (R-260-7)

- **Decision**: The plan comes from the caller-supplied
  `Versioned<TenantRegistration>`. `CommercialPlan` is recognised only if it
  is a JSON string, matches `^[a-z0-9-]{1,64}$` (ASCII only), and at least
  one definition in the validated snapshot, client-visible or not, has it as
  a `plans` key. Anything else (absent, `null`, number, bad pattern, unknown
  key) means "no recognised plan". A warning is logged without the value.
- **Registry row**: The engine does not read the registry itself. The caller
  passes the row it admitted, so the plan and the registry version in the
  cache revision come from the same read. The engine returns `Unavailable` if
  `registration.Document.Id` differs from the subject's tenant id.
- **Rationale**: One registry read per call, consistent with admission.
- **Alternatives considered**: Read `tenants/<id>` inside the engine.
  Rejected: a second read can see a newer version than admission did.

## R-7 Tenant overrides (R-260-4, R-260-8)

- **Decision**: After a valid snapshot is obtained, read `tenant_settings/flags`
  through the tenant-scoped `IRepository<TenantSettingsDocument>` on **every**
  evaluation, including when the plan is not recognised.
  - `NotFound` → no overrides. The settings version is "absent".
  - Any other non-`Ok` status → `Unavailable`.
  - `Ok` with a document whose `Id` is not `flags`, whose `SchemaVersion` is
    not 1, whose `Overrides` is `null` or whose `Appearance` is not `null` →
    `Unavailable` (wrong shape).
  - Each override whose key names a definition with `tenantEditable = true`
    must be type-valid (`FlagEngine.ValueFor`), otherwise `Unavailable`.
    Overrides for unknown keys or for non-editable flags are ignored.
- **Rationale**: R-260-4 says overrides are read on every evaluation and
  R-260-11 includes their version, so the read is unconditional. The
  reference skips the read for unrecognised plans; this plan does not (O-4).
  Ignoring unknown keys means retiring a flag from the snapshot cannot take
  every tenant that once overrode it offline.
- **Alternatives considered**: Treat any override for an unknown or
  non-editable key as invalid. Rejected for v1: one operator edit would make
  evaluation unavailable for many tenants. Flagged as O-3.

## R-8 Rules and the v1 rollout bucket (R-260-2, R-260-9)

- **Decision**:
  - `{ value }` → boolean: `Enabled = value`, no variant. Variant:
    `Enabled = true`, `Variant = value`.
  - `{ rollout }` → `b = BucketV1(key, tenantId, subjectKind, subjectId)`
    where `subjectId` is the tenant id for `tenant` and the verified user id
    for `user`. Walk `weights` in stored order with a running start `s`; the
    first entry with `s ≤ b < s + weight` wins. Because weights total 10 000
    and `0 ≤ b < 10 000`, a winner always exists.
  - `BucketV1`: `IncrementalHash` SHA-256 over, for each of the four fields
    in order, `uint32` big-endian length of the UTF-8 bytes followed by the
    bytes. Read the first four digest bytes as `uint32` big-endian `v` and
    compute `(int)(((ulong)v * 10_000) >> 32)`, which equals
    `floor(v * 10000 / 2^32)` exactly.
  - An empty tenant id, or an empty user id for a `user` rollout, returns
    `Unavailable` instead of hashing.
- **Vectors**: The reference suite pins four vectors: `("weighted", "active",
"user", "fixture-user") → 2238`, `("weighted", "active", "tenant",
"active") → 6125`, `("é", "a", "user", "bc") → 1826`, `("é", "ab", "user",
"c") → 8203`. The last two differ only by the field boundary and prove the
  length prefix. They are carried into the new tests **and** checked by an
  independent in-test implementation (manual byte concatenation,
  `SHA256.HashData`, `BigInteger` arithmetic), so the vectors are not just
  re-recorded output (O-6). The algorithm and vectors are published in
  [contracts/bucket-v1.md](contracts/bucket-v1.md) for other implementations
  (D-260-3).
- **Alternatives considered**: `ulong` modulo 10 000. Rejected: not the
  documented algorithm, and biased.

## R-9 Snapshot cache (R-260-4)

- **Decision**: `FlagSnapshotCache` is a singleton holding at most one
  `(Versioned<PlatformFlags>, fetchedAt)` pair, using an injected
  `TimeProvider` timestamp.
  - A hit requires `elapsed(fetchedAt) < 15 s`.
  - On a miss, record `t0 = now` **before** the read, then read
    `feature_flags/snapshot`. Only an `Ok` result that passes `Validate` is
    published, with `fetchedAt = t0`, so the age counts the read time too. A
    read that itself took 15 s or more is not published or returned.
  - A failed, `NotFound`, malformed or invalid read returns "no snapshot".
    The expired entry is left in place but can never be served again, because
    its age only grows. There is no stale-while-error mode.
  - Publication uses `Interlocked.CompareExchange` against the entry that was
    observed, so a slower reader cannot replace a newer entry.
  - A cancelled read publishes nothing.
  - No single-flight: concurrent misses each read. At most one read per
    caller per 15 s window is acceptable for a platform document.
- **Rationale**: Encodes "cache only validated snapshots, at most 15 s, never
  extend" with a fake-clock-testable time source (AC-260-4).
- **Alternatives considered**: `IMemoryCache` with absolute expiry. Rejected:
  it measures from insertion, not from the start of the read, and is harder
  to drive with `FakeTimeProvider`.

## R-10 Cache revision (R-260-11)

- **Decision**: `CacheRevision = lowercase hex SHA-256` over the same
  length-prefixed field encoding as `BucketV1`, with five fields in order:
  the domain tag `atlas-flags-cache-v1`, the snapshot `revision`, the snapshot
  storage version, the registry row storage version, and the `flags` settings
  storage version, or the literal `-` when the document does not exist.
  Versions are written as invariant-culture decimal strings.
- **Rationale**: Deterministic, unambiguous field boundaries, and the
  "absent" marker cannot collide with a decimal version. The value is opaque
  to callers. The domain tag allows a v2 encoding without collisions.
- **Alternatives considered**: Hash a JSON serialisation of an anonymous
  object, as the reference does. Rejected: property order and number
  formatting depend on the serializer.

## R-11 Code-registered defaults (R-260-10)

- **Decision**: `FlagDefaults` holds an immutable, ordinal-keyed map of
  `FlagDefault(Key, Enabled, Variant)`. `FlagDefaults.BuiltIn` is the
  registered set, empty in v1. Construction rejects duplicate or invalid keys
  and a variant on a disabled default by throwing, so a bad registration
  fails at startup. `Get(key)` returns the registered value, or
  `{ Enabled = false, Variant = null }` for an unregistered key.
  `Unavailable()` returns `Status = Unavailable`, every registered default,
  and `Revision = CacheRevision = null`. Every registered default is public by
  definition: a private flag must not be registered (documented in
  `FlagDefaults.cs`). Nothing is ever seeded from storage.
- **Rationale**: R-260-10 verbatim. Since only client-visible flags are ever
  evaluated, kill-switch defaults are only needed for public flags.

## R-12 Failures, exceptions and logging (G-3)

- **Decision**: Every `DataStatus` other than `Ok` (and `NotFound` for the
  settings document) yields `Unavailable`. Exceptions thrown by a repository
  read, other than `OperationCanceledException` for the caller's own token,
  are caught in the engine and yield `Unavailable`. Logs carry only reason
  codes (`SnapshotCheck`, "unrecognised plan", "invalid override"). They never
  carry plan names, override values, flag values, user ids or the snapshot.
- **Rationale**: "When anything is missing or malformed, flags are off." The
  RPC host must never see a half-evaluated result.

## R-13 Test strategy and CI (AC-260-1 to AC-260-5, G-1)

- **Decision**: Pure unit tests in `tests/`, grouped one class per acceptance
  criterion. They use a scripted fake `IRepository<T>` (returns a queued
  `DataResult` and counts reads), `FakeTimeProvider` from
  `Microsoft.Extensions.TimeProvider.Testing`, and JSON fixtures built from
  the spec's Usage example. One extra test reads the Usage document through a
  real `Atlas.Data.InMemory` platform repository to prove that strict reading
  accepts it and rejects an unknown member. There are no Mongo-gated tests,
  so the zero-skip guard has nothing to skip.
- **CI**: All commands run on GitHub-hosted Actions through the services job
  owned by the workflows owner: `dotnet restore --locked-mode`, `dotnet build`
  and `dotnet test` in `apps/atlas-services/feature-flag-service/`.
- **Alternatives considered**: Run the precedence matrix against Mongo too.
  Rejected: the engine is storage-agnostic, and the provider contract suites
  already cover both providers.
