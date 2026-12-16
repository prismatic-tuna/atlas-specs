# Research: auth-service skeleton and identity model

Phase 0 output for [plan.md](plan.md). Sources: the spec's Stack field and
Design section, the Atlas constitution, the `Atlas.Data` public surface, and
the existing `apps/auth-service/` tree, used as a reference implementation
only. No network lookups were made. Version-specific API details must be
confirmed against the pinned packages when the lock files are generated on
hosted CI.

## R-1 Stack entries outside this feature's scope

- **Decision**: Reference .NET 10 / ASP.NET Core (Web SDK), the `Atlas.Data`
  building blocks (which bring MongoDB.Driver 3.14 transitively),
  Microsoft.IdentityModel.JsonWebTokens 8.23.x, an Argon2id package (R-2) and
  xUnit 2.9.x. Do **not** reference Grpc.AspNetCore 2.76 or any proto files.
- **Rationale**: The spec excludes "gRPC endpoints and proto contracts".
  Without endpoints, an unused package only enlarges the lock file and the
  audit surface (G-7).
- **Alternatives considered**: Add Grpc.AspNetCore now so that later work only
  adds services. Rejected: it is dead weight, and the Kestrel protocol choice
  (R-9) differs once gRPC exists. Flagged as O-1.

## R-2 Argon2id implementation and cost

- **Decision**: Use Konscious.Security.Cryptography.Argon2 1.3.1, pinned
  exactly. Parameters: m = 65 536 KiB, t = 3, p = 4, a 16-byte random salt per
  hash and a 32-byte digest. Each `PasswordHash` stores its parameters with the
  salt and digest. Verification derives with the stored parameters and compares
  using `CryptographicOperations.FixedTimeEquals`. Password bytes are zeroed
  after use. Passwords longer than 1 024 characters are rejected before
  hashing.
- **Concurrency**: A process-wide `SemaphoreSlim(2)` (`HashLimiter`) bounds
  concurrent derivations to about 128 MiB of peak KDF memory. A wait longer
  than 5 s returns `Unavailable`, not an unbounded queue.
- **Unknown accounts**: Verification runs against a precomputed dummy hash with
  the same parameters, so "no such user" costs the same time as "wrong
  password" (R-210-2, constant time).
- **Rationale**: These are the RFC 9106 second recommended option, per D-210-4.
  Konscious is a managed implementation with no native dependency, and it is
  already proven in the existing service, so the port changes only the
  parameters.
- **Alternatives considered**: libsodium through NSec or Sodium.Core. Rejected:
  native binaries complicate reproducible container builds, and there is no
  managed fallback. Isopoh.Cryptography.Argon2 is viable but less widely used.
  Flagged as O-2.

## R-3 Lockout table (R-210-3)

- **Decision**: An in-process `LoginThrottle` with two key spaces,
  `email:<lower-case email>` and `ip:<source address>`, in one table. Each
  failure increments the counter and resets its expiry to `now + 5 min`. A key
  is locked while `failures ≥ 5` and the counter has not expired. Capacity is
  10 000 entries. When the table is full, inserting a new key evicts the entry
  with the oldest last update (a linked list ordered by update time). Success
  clears only the email counter. All access is serialised by one lock, and the
  time source is an injectable `TimeProvider`.
- **Check order** (`CredentialCheck`): (1) if locked, return `Locked` before
  any hashing; (2) look up the user; (3) verify against the stored hash or the
  dummy hash; (4) record a failure or a success.
- **Rationale**: Matches the spec's numbers exactly. Evicting the oldest entry
  keeps the table bounded without refusing unrelated logins.
- **Known limit**: The table is per process. With more than one replica, each
  replica counts separately. That is acceptable while the service is
  Development-only and Memory-default, and it is recorded in the data model.
  Flooding the table with 10 000 new keys can evict a victim's counter early.
  That is a known trade-off of the bounded design the spec chose.
- **Alternatives considered**: A persistent counter collection. Rejected: it
  adds a write on every failure and is not asked for.

## R-4 Domain results instead of transport errors

- **Decision**: Domain services return `AuthResult<T>` with an `AuthStatus` of
  `Ok`, `Rejected`, `Locked`, `NotFound`, `Conflict`, `ResourceExhausted` or
  `Unavailable`. The `Atlas.Data` `DataStatus` maps as follows: `Ok` → `Ok`,
  `NotFound` → `NotFound`, `DuplicateKey`/`ConcurrencyConflict` → `Conflict`,
  and every other status → `Unavailable`. Rejections never say why (wrong
  password, unknown user and revoked device all look the same).
- **Rationale**: The existing code throws `Grpc.Core.RpcException` from
  stores, and Grpc is not referenced here (R-1). A closed result set also lets
  the later network layer map each status to exactly one gRPC code.
- **Alternatives considered**: Exceptions for every failure. Rejected: harder to
  test exhaustively, and easy to swallow into a default.

## R-5 Refresh-token families (R-210-5)

- **Decision**:
  - A token is 32 random bytes encoded as base64url (43 characters). The family
    id is the hex SHA-256 of the first 16 bytes. The stored `ActiveHash` is the
    hex SHA-256 of all 32 bytes. Rotation keeps the first 16 bytes and
    re-randomises the last 16, so every token of a family resolves to the same
    document.
  - `ExpiresAt` is set once at issue to `issuedAt + 7 days`. Rotation never
    changes it.
  - **Rotate**: read the family at version `v`. If the presented hash equals
    `ActiveHash`, the family is `Active`, it has not expired and the bound
    device is still active, then replace it at version `v` with a new
    `ActiveHash` and the old hash appended to `UsedHashes`. A
    `ConcurrencyConflict` returns `Conflict` and does **not** revoke.
  - **Reuse**: if the presented hash is in `UsedHashes`, set
    `State = Revoked`, retrying on conflict until the family is revoked or
    gone, and return `Rejected`. Every later presentation of any token in that
    family is `Rejected`.
  - **Revoke** (logout or device revocation): set `State = Revoked`.
  - Hash comparisons use `FixedTimeEquals`.
  - Rotation and revocation writes go through `AuthFence` (R-8).
- **Rationale**: Optimistic concurrency gives the required "one use" guarantee
  without the source's `Processing`/`RevokePending` claim protocol, its
  recovery worker and its logout-intent collection. Those protected
  cross-service side effects in the gRPC handlers, which are out of scope. A
  conflict is not treated as reuse, so two racing legitimate retries don't
  revoke a family. Serialising refresh calls per session is the caller's job.
- **Alternatives considered**: Port the claim protocol unchanged. Rejected:
  about 400 lines of code plus two workers for behaviour the spec does not
  require, and a stuck `Processing` state would need the worker. One document
  per token: reuse detection would then need a family index and extra reads.

## R-6 Storage registration (R-210-1)

- **Decision**: `builder.Services.AddAtlasPlatformData(builder.Configuration,
typeof(MembershipDoc))`. Service-owned entities (`Account`, `DeviceDoc`,
  `DeviceProofDoc`, `RefreshFamilyDoc`, `AuthStoreVersion`) are discovered from
  the application assembly. `MembershipDoc` comes from the transitional
  `Atlas.Auth.Contracts` and is passed as an external entity. No tenant
  manifest, migration plan, registry or admission is registered.
  `migrations.lock` is empty. A test asserts that the host resolves no
  `TenantMigrationPlan`, `ITenantIndexManifest`, `TenantRegistry`,
  `TenantAdmission` or tenant-work hosted service.
- **Mongo**: When `ATLAS_DATA__PROVIDER=Mongo`, `Program` calls
  `MongoDatabaseRegistry.InitializeAsync([], …)` before the store-version
  check, so unique and due indexes exist before any request. That is the
  "no request-time DDL" guarantee of `Atlas.Data`.
- **Rationale**: "Platform entities only" is the platform-only overload. The
  external-entity parameter is how `Atlas.Data` admits an entity defined in
  another assembly, and the stored shape stays identical for the other readers
  (G-6 exception, plan Complexity Tracking).
- **Alternatives considered**: Declare a private copy of `MembershipDoc`.
  Rejected: it forks a shared stored contract.

## R-7 Memberships (R-210-8)

- **Decision**: `MembershipReader.ListAsync(userId)` reads `memberships/<userId>`
  from the repository on every call, with no cache. `NotFound` gives an empty
  list (`Ok`). More than 100 entries returns `ResourceExhausted` with no list.
  Any other non-`Ok` status returns `Unavailable` with no list. An entry with
  an empty tenant id also fails the read (`Unavailable`), so data is never
  partly returned. `MembershipReader` is registered as scoped, so nothing is
  held between requests.
- **Rationale**: Directly encodes "fresh per request, never truncate, fail
  whole read".
- **Alternatives considered**: Filter by tenant admission and add labels and
  logos, as the existing service does. Deferred to the network-contract work
  (O-3), because it needs tenant-settings readers that this spec does not
  assume.

## R-8 Store-version fence (`AuthFence.cs`)

- **Decision**: A platform document `auth_store_version/auth` holds
  `Version = 1`. At startup it is created if absent, and the service refuses to
  start if the stored version differs or the read fails (G-3). Family rotation
  and revocation commit through `IUnitOfWork` together with a compare-and-swap
  of the marker, so a writer built for another store version cannot land a
  write after the marker changes. On Mongo this uses a replica-set
  transaction. On Memory the unit of work is atomic in-process.
- **Rationale**: Keeps the spec-listed `AuthFence.cs` meaningful without the
  workers. It also gives a safe upgrade path when the stored shape changes
  later.
- **Alternatives considered**: Drop the fence and the marker. Rejected: the
  spec lists `AuthFence.cs`, and an unfenced writer of an older version could
  corrupt families during a future migration.

## R-9 Host, environment guard and health (R-210-9)

- **Decision**: The first statement after `WebApplication.CreateBuilder(args)`
  checks `builder.Environment.IsDevelopment()`. Any other environment,
  including the ASP.NET default `Production` when the variable is unset,
  writes one line to stderr: `AuthService refuses to start in '<env>': only
Development is supported until a mutual-TLS production mode exists.` It then
  exits with code 2, before any configuration, key, seed or storage access.
  Kestrel listens only on `127.0.0.1:5001` with HTTP/1.1. `GET /healthz` maps
  `AddHealthChecks()` with no dependency checks and returns `200 Healthy`.
- **Rationale**: AC-210-3 needs a non-zero exit and a clear reason. Exiting
  before reading configuration means a misconfigured production pod can never
  touch data. Without gRPC, plaintext HTTP/2 is not needed. HTTP/1.1 keeps
  `curl` health probes simple.
- **Alternatives considered**: Throw `InvalidOperationException` (the source's
  behaviour). That also exits non-zero, but with a stack trace instead of a
  one-line reason. The thrown form is still used inside
  `WebApplicationFactory` tests, through a shared `EnvironmentGuard.Check`
  that both paths call.

## R-10 Signing keys and access tokens (R-210-6, R-210-7)

- **Decision**:
  - `DevelopmentKeyProvider` loads `Signing__CurrentPemPath` (PKCS#8/PKCS#1
    private PEM) or generates an RSA-3072 key in memory. It refuses any key
    that is not 3072-bit, and proves the current key is private by
    test-signing with it.
  - Optional `Signing__PreviousPemPath` (a public PEM is sufficient) **and**
    `Signing__PreviousUntil` (UTC). Both must be set or neither. `PreviousUntil`
    may be at most `startup + 10 min`, otherwise startup fails. A value already
    in the past drops the previous key.
  - `kid` is the base64url RFC 7638 thumbprint.
  - The JWKS lists `{kty, kid, use:"sig", alg:"RS256", n, e}` for the current
    key and, while `now < PreviousUntil`, the previous key.
  - Validation accepts only keys currently in the JWKS.
  - `AccessTokens.Issue(session, membership, audience)` requires `audience` to
    be `auth-service` or `atlas-feature-flag-service`, and sets `iss`
    `atlas-auth`, `sub`, a single `aud`, `iat`/`nbf`, `exp = iat + 600 s`,
    `jti`, `tenantId`, `roles` and `cnf.jkt`.
  - `Validate(token, expectedAudience)` requires RS256, a known `kid`, issuer,
    lifetime with no clock skew, and the audience claim being exactly
    `[expectedAudience]`.
- **Rationale**: Directly encodes R-210-6/7 and D-210-3. Sign-time locking
  around `RSA` matches the source's thread-safety approach.
- **Alternatives considered**: Persist the keys in Mongo. Rejected: R-210-7
  forbids committing private keys and storing them adds a secret store. A
  secret-mount provider is a production concern, deferred until R-210-9's
  production mode exists.

## R-11 Test strategy and provider matrix (AC-210-2)

- **Decision**: Storage-backed suites (`DeviceStoreTests`, `RefreshTokenTests`,
  `MembershipTests`, store-version/fence cases) are abstract classes run twice:
  a `Memory` subclass using plain `[Fact]`, and a `Mongo` subclass using
  `[ProviderFact]` with `[RequiresProviderEnvironment("ATLAS_TEST_MONGO_URL")]`.
  Each Mongo test gets a fresh database name (`auth_test_<guid>`) on the
  disposable replica set and drops it afterwards. Time-dependent cases
  (lockout expiry, proof freshness, absolute expiry, key retirement) use
  `FakeTimeProvider`. Argon2 tests use the real parameters but at most a
  handful of hashes, and they assert the stored parameters instead of
  measuring timing. Constant-time behaviour is checked structurally:
  `FixedTimeEquals` is used, and unknown users still hash against the dummy.
- **Zero skips**: CI sets `ATLAS_TEST_MONGO_URL` and runs
  `assert-dotnet-no-skips.py` over the TRX output.
- **Rationale**: Matches the `Atlas.Data` contract test approach, and keeps the
  suite deterministic.

## R-12 Development seed (R-210-10)

- **Decision**: The seed runs only when `IsDevelopment()` is true **and**
  `DevSeed__Password` is set. The password must be 12–1 024 characters, or
  startup fails without echoing it. The seed creates `Account("atlas-dev-demo",
"demo@example.test", "Atlas Demo", hash)` and
  `MembershipDoc("atlas-dev-demo", [atlas-demo: admin {account:read,
devices:manage}, atlas-sandbox: member {account:read}])`. It is idempotent:
  `DuplicateKey` is accepted when the existing document reads back `Ok`, and
  any other status fails startup. The seed writes no tenant-registry rows. The
  environment check is repeated inside the seed (defence in depth), even though
  R-9 already blocks other environments.
- **Rationale**: Encodes R-210-10. Writing no registry rows keeps the host
  platform-only (R-6).

## R-13 CI execution (G-1)

- **Decision**: All checks run on GitHub-hosted Actions:
  - `setup-dotnet` 10.0.x
  - `dotnet restore --locked-mode`
  - `dotnet build Atlas.Services.slnx` (warnings as errors)
  - `dotnet test Atlas.Services.slnx --logger trx`, with a `mongo` service
    container initialised as single-node `rs0` and
    `ATLAS_TEST_MONGO_URL=mongodb://127.0.0.1:27017/?replicaSet=rs0`
  - `assert-dotnet-no-skips.py`

  The workflow itself belongs to the workflows owner.

- **Rationale**: Constitution G-1 and the repository instructions: no agent
  compute, retired VM or shared GKE cluster.
- **Alternatives considered**: None permitted.
