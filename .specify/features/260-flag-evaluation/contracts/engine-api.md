# Engine API contract (internal)

The in-process C# surface the RPC host and the settings writer call. All
types live in namespace `Atlas.FeatureFlagService`. Stored document records
are `public` (required by `Atlas.Data` entity discovery); everything else is
`internal`, with `InternalsVisibleTo Atlas.FeatureFlagService.Tests`. Every
async member takes a `CancellationToken` (omitted below). No member throws for
an expected failure (research R-12).

## Registration (done by the host, not by this feature)

| Service             | Lifetime  | Notes                                                                                     |
| ------------------- | --------- | ----------------------------------------------------------------------------------------- |
| `TimeProvider`      | singleton | `TimeProvider.System` in production; `FakeTimeProvider` in tests                          |
| `FlagDefaults`      | singleton | `FlagDefaults.BuiltIn`                                                                    |
| `FlagSnapshotCache` | singleton | one per process                                                                           |
| `FlagEngine`        | scoped    | needs the tenant-scoped `IRepository<TenantSettingsDocument>`, valid only after admission |

## FlagEngine.cs

| Member                                                                                                                                                                      | Result                                 | Notes                                                                                                                                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `FlagEngine(IRepository<PlatformFlags> platform, IRepository<TenantSettingsDocument> settings, FlagSnapshotCache cache, FlagDefaults defaults, ILogger<FlagEngine> logger)` | —                                      | —                                                                                                                                                                                 |
| `EvaluateAsync(FlagSubject subject, Versioned<TenantRegistration> registration)`                                                                                            | `FlagEvaluation`                       | Precondition: the caller verified the subject and admitted the tenant, and `registration` is the admitted row. `Ok` per precedence (research R-5), else `defaults.Unavailable()`. |
| `GetCacheRevisionAsync(string tenantId, Versioned<TenantRegistration> registration)`                                                                                        | `FlagRevision(Status, CacheRevision?)` | Same reads and checks as `EvaluateAsync`, without per-flag rules. Returns the same `CacheRevision` that `EvaluateAsync` would.                                                    |
| `static Validate(PlatformFlags snapshot)`                                                                                                                                   | `SnapshotCheck`                        | `Valid` or the first failing reason. Pure.                                                                                                                                        |
| `static ValueFor(FlagDefinition definition, JsonElement value)`                                                                                                             | `FlagValue?`                           | Type check for a value rule or an override; `null` when invalid. Reused by the settings writer.                                                                                   |
| `static IsPlanKey(string? key)`                                                                                                                                             | bool                                   | R-260-7 pattern only (not recognition)                                                                                                                                            |
| `static BucketV1(string flagKey, string tenantId, string subjectKind, string subjectId)`                                                                                    | int in `[0, 10000)`                    | See [bucket-v1.md](bucket-v1.md)                                                                                                                                                  |
| `static CacheRevision(string revision, long snapshotVersion, long registryVersion, long? settingsVersion)`                                                                  | string (64 lowercase hex)              | research R-10                                                                                                                                                                     |

## FlagSnapshotCache (in FlagEngine.cs)

| Member                                           | Result                      | Notes                                                                                      |
| ------------------------------------------------ | --------------------------- | ------------------------------------------------------------------------------------------ |
| `FlagSnapshotCache(TimeProvider clock)`          | —                           | TTL fixed at 15 s (`FlagSnapshotCache.MaxAge`)                                             |
| `ReadAsync(IRepository<PlatformFlags> platform)` | `Versioned<PlatformFlags>?` | `null` = unavailable. Never returns an entry aged ≥ 15 s. Caches only validated snapshots. |

## FlagDefaults.cs

| Member                                                                  | Result           | Notes                                                              |
| ----------------------------------------------------------------------- | ---------------- | ------------------------------------------------------------------ |
| `FlagDefault(string Key, bool Enabled = false, string? Variant = null)` | record           | data-model.md → FlagDefault                                        |
| `FlagDefaults(IEnumerable<FlagDefault>)`                                | —                | Throws `ArgumentException` on an invalid or duplicate registration |
| `FlagDefaults.BuiltIn`                                                  | `FlagDefaults`   | Empty in v1                                                        |
| `Get(string key)`                                                       | `FlagValue`      | Registered value, or disabled with no variant                      |
| `Unavailable()`                                                         | `FlagEvaluation` | `Status = Unavailable`, registered defaults only, no revisions     |

## Result types

| Type                   | Shape                                                                                                                        |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `FlagEvaluationStatus` | `Ok`, `Unavailable`                                                                                                          |
| `FlagValue`            | `record(bool Enabled, string? Variant = null)`                                                                               |
| `FlagEvaluation`       | `record(FlagEvaluationStatus Status, IReadOnlyDictionary<string, FlagValue> Flags, string? Revision, string? CacheRevision)` |
| `FlagRevision`         | `record(FlagEvaluationStatus Status, string? CacheRevision)`                                                                 |
| `FlagSubject`          | `record(string TenantId, string UserId)`                                                                                     |
| `SnapshotCheck`        | enum, see research R-4                                                                                                       |

Mapping these to `EvaluateResponse` / `GetRevisionResponse` belongs to the
RPC host. Flags are not authorisation decisions (spec Risks).
