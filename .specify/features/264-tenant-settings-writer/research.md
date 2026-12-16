# Research: audited tenant settings writer

Phase 0 output for [plan.md](plan.md). Sources: the spec's Stack field and
Design section, the Atlas constitution, the public surface of `Atlas.Data` /
`Atlas.Data.Abstractions` (`IUnitOfWork`, `TenantAdmission`, `DataStatus`,
`DataSettings.Section = "ATLAS_DATA"`), `Atlas.TenantSettings.Contracts`
(`TenantSettingsDocument`, `SettingsAuditEvent`, `SettingsAuditCommit`,
`TenantSettingsPolicy`), `Atlas.Auth.Contracts` (`MembershipDoc`,
`TenantMembership`), and the existing `apps/feature-flag-service/` tree
(`src/SettingsWriter.cs`, `src/SettingsWriterRegistration.cs`,
`src/FlagOverrideValidator.cs`, `src/FlagEngine.cs`, `src/Program.cs`,
`tests/SettingsWriterTests.cs`, `README.md`), used as a reference
implementation only. The spec alone defines "done". No network lookups were
made.

The Technical Context had no NEEDS CLARIFICATION entries: every Stack item is
already pinned by the service project. The decisions below resolve the places
where the spec's wording leaves more than one reasonable implementation, and
the places where the reference implementation falls short of the spec.

## R-1 Target location and reference implementation

- **Decision**: Deliver the three source files at
  `apps/atlas-services/feature-flag-service/src/` and their tests at
  `apps/atlas-services/feature-flag-service/tests/`, as the spec's Delivers
  field and Design → Files say. The current files under
  `apps/feature-flag-service/` are ported with the changes in the plan's port
  map; they are not edited in place.
- **Rationale**: The reference already implements most of R-264-1 to
  R-264-9 (authorisation order, the shared `SettingsAuditCommit`, the
  confirmation read) and has a passing Memory + Mongo test. Porting keeps that
  behaviour and limits the change to the gaps listed below.
- **Alternatives considered**: Edit `apps/feature-flag-service/` in place.
  Rejected: it contradicts the Delivers path. If the host has not moved when
  this feature is implemented, implementation waits (open item O-1) rather
  than writing to two trees.

## R-2 Registration guard (R-264-1)

- **Decision**: `AddAuditedSettingsWriter(IServiceCollection, IConfiguration)`
  first reads `configuration.GetValue<bool?>("ATLAS_DATA:RunTenantWork")`
  (the env form is `ATLAS_DATA__RunTenantWork`). Unless the value is exactly
  `false` it throws `InvalidOperationException("An audited settings writer
requires tenant lifecycle work to be disabled.")` **before adding any
  service**. A missing key, `true`, or a value that does not parse as a
  boolean (which makes `GetValue` throw) all refuse.
- **Rationale**: `Atlas.Data` defaults `RunTenantWork` to `true`
  (`section.GetValue("RunTenantWork", true)`), so treating a missing key as
  "disabled" would start tenant migration/provisioning workers inside a
  settings writer. G-3 requires missing configuration to be an error.
- **What it then registers** (all in `SettingsWriterRegistration.cs`):
  `TryAddSingleton(TimeProvider.System)`, `TryAddScoped<VerifiedTenant>()`,
  `TryAddScoped<ITenantContext>(→ VerifiedTenant)`,
  `AddTenantSettingsStorage(configuration, typeof(MembershipDoc),
typeof(PlatformFlags))`, `AddScoped<ISettingsValidator,
FlagOverrideValidator>()`, `TryAddSingleton<ISettingsInvalidation,
NoSettingsInvalidation>()` (R-9) and `AddScoped<SettingsWriter>()`.
- **Read-only host**: `AddTenantSettingsStorage` is a writable `Atlas.Data`
  registration; `Atlas.Data` already throws "read-only admission cannot be
  combined with a writable registration" if the read-only host's
  `AddTenantSettingsReader` is also present. The spec's Risks row is covered
  additionally by a test that builds the read-only host and asserts that
  neither `SettingsWriter` nor any `ISettingsValidator` resolves (R-11,
  open item O-8).
- **Alternatives considered**: Force `RunTenantWork=false` into the
  configuration from inside the method. Rejected: it hides a host
  misconfiguration and would change behaviour of other registrations sharing
  the same configuration.

## R-3 Authorisation order (R-264-2, R-264-3)

- **Decision**: `WriteAsync(Identity actor, SettingsWrite write, ct)` checks,
  in order, stopping at the first failure. No tenant database is opened before
  step 5 of R-5.

  | Step | Check                                                                                                                                                                      | Failure                                                                                    |
  | ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
  | 1    | `Namespace` is `flags` → permission `settings.flags.write`; `appearance` → `settings.appearance.write`; anything else (ordinal, case-sensitive)                            | `Denied`                                                                                   |
  | 2    | `TenantSelector` is `null` or ordinal-equal to `actor.TenantId`                                                                                                            | `Denied`                                                                                   |
  | 3    | The scope's `VerifiedTenant` is unbound or already bound to `actor.TenantId`                                                                                               | `Denied`                                                                                   |
  | 4    | Read `memberships/<actor.UserId>`                                                                                                                                          | `NotFound` → `Denied`; other non-`Ok`, `null` entry list, or `Id ≠ UserId` → `Unavailable` |
  | 5    | Exactly one non-null entry with `TenantId == actor.TenantId`; its `Roles` as an ordinal set equal `actor.Roles`; its `Permissions` contain the step-1 permission (ordinal) | `Denied`                                                                                   |

- **"Verified actor"**: the writer takes the host's `Identity(TenantId,
UserId, Roles)` record and trusts the caller to have verified the token
  (README: "The trusted caller verifies the actor token before invoking the
  writer"). The writer re-checks live membership on every call; it does not
  verify tokens itself. Open item O-9.
- **Role equality**: ordinal set equality, so order and duplicates do not
  matter but case does; the same rule as the evaluation and config RPCs.
- **Alternatives considered**: Check input validity (R-4) first. Rejected:
  an unauthorised caller would learn which inputs are well-formed; denial
  first reveals nothing.

## R-4 Input validation and validator routing (R-264-4)

- **Decision**: After authorisation, return `Invalid` when `Path` is null,
  empty or whitespace; `Reason` is null, empty, whitespace or longer than
  512 UTF-16 code units (`string.Length`); or `ExpectedVersion <= 0`.
  Then select validators whose `Namespace` equals `write.Namespace`
  (ordinal); zero or two or more → `Denied`.
- **Rationale**: "non-empty" is read as "not blank": a whitespace path or
  reason carries no audit meaning. The UTF-16 unit matches the rest of the
  service's length checks.
- **Validator count failure code**: the spec requires exactly one validator
  but names no result. `Denied` is used, as in the reference: the namespace is
  not writable on this host. It fails closed (G-3) and keeps
  `Unavailable` for transient conditions a caller may retry. Open item O-2.
- **Appearance**: this feature delivers no appearance validator (Out of
  scope). On a host that registers none, every `appearance` write is
  `Denied` after authorisation. The tests register a test-only appearance
  validator to prove the routing. Open item O-3.

## R-5 Admission and current document

- **Decision**: Bind `VerifiedTenant` to `actor.TenantId` (`TryBind`; a
  failed bind → `Denied`), then `TenantAdmission.AdmitAsync(ct)`. Any non-`Ok`
  result, or an admitted scope whose `TenantId ≠ actor.TenantId` →
  `Unavailable`. Then resolve `IRepository<TenantSettingsDocument>` from the
  request scope (it must be resolved after binding) and read
  `tenant_settings/<namespace>`. Any non-`Ok` (including `NotFound`), a
  `SchemaVersion ≠ 1`, or `Id ≠ namespace` → `Unavailable`.
- **Rationale**: The writer only replaces existing documents; tenant
  provisioning or the operator tool creates them. A missing document is a
  provisioning gap, not a caller error. Open item O-5.
- **Alternatives considered**: Insert the `flags` document when absent.
  Rejected: insert has no `expectedVersion` to condition on, so it would
  break R-264-6's optimistic concurrency.

## R-6 Flag override validator (R-264-5)

- **Decision**: `FlagOverrideValidator : ISettingsValidator` with
  `Namespace = "flags"`:
  1. Read `feature_flags/snapshot` through `IRepository<PlatformFlags>`.
     Non-`Ok`, `Id ≠ "snapshot"`, `SchemaVersion ≠ 1`, empty `Revision`,
     `null` definitions, or `FlagEngine.Validate(snapshot) == false` →
     `Unavailable`. The snapshot is read directly on each write, never from
     the 15-second `FlagSnapshotCache`, so a definition change is honoured
     immediately.
  2. The current document must have non-null `Overrides` and null
     `Appearance`, else `Unavailable`.
  3. Find the definition with `Key == write.Path` (ordinal). None, or
     `TenantEditable == false` → `Denied`.
  4. If `Value` is present and `FlagEngine.Value(definition, value)` is
     `null` (not a JSON boolean for `boolean`, not a listed variant string for
     `variant`) → `Invalid`.
  5. Copy `Overrides` into an ordinal dictionary; remove the path (old value
     = removed element or `null`); if `Value` is present add it. Return the
     replacement `document with { Overrides = updated }` plus old and new
     values.
- **Kill switch**: a `tenantEditable` flag with `killSwitch: true` may still
  receive an override; the evaluator ignores overrides while the kill switch
  is on. The writer does not second-guess evaluation.
- **Removing an absent override** (`Value` missing, no current override) is a
  committed, audited no-op (old `null`, new `null`) that still bumps the
  document version. Open item O-6.
- **Alternatives considered**: Use `FlagSnapshotCache`. Rejected: it can be
  up to 15 s stale, and a just-locked flag must not accept a write.

## R-7 Transactional commit with audit (R-264-6, D-264-1)

- **Decision**: After the validator returns an edit:
  - The replacement must keep the snapshot's `Id` and `SchemaVersion`, else
    `Unavailable` (guards a buggy validator).
  - If the read version ≠ `ExpectedVersion` → `Conflict` with no commit.
  - Generate `auditId = Guid.CreateVersion7().ToString("N")` and call
    `SettingsAuditCommit.ReplaceAsync(replacement, ExpectedVersion, auditId,
actor.UserId, write.Path, old, new, write.Reason,
TimeProvider.GetUtcNow(), ct)` with a fresh `IUnitOfWork` from the scope.
    The shared commit stages `Replace(document, expectedVersion)` and
    `Insert(SettingsAuditEvent)` in one batch and commits atomically.
  - `ConcurrencyConflict` → `Conflict`. `Ok` → confirmed (R-9).
- **Rationale**: The shared commit is the only code that writes the audit
  collection (`EntityWrites.InsertOnly`), so the audit shape stays owned by
  `Atlas.TenantSettings.Contracts`. The early version check avoids a
  transaction that is certain to fail; the conditioned replace inside the
  transaction still catches a race. On Mongo the batch is a multi-document
  transaction, which needs a replica set (AC-264-4).
- **Alternatives considered**: Write the audit after the replace, or through
  an outbox. Rejected by D-264-1.

## R-8 Ambiguous outcomes and confirmation (R-264-7, D-264-2)

- **Decision**: A commit outcome is **ambiguous** when `CommitAsync` returns
  `Unavailable` or `Failed`, **or throws** `OperationCanceledException`,
  `TimeoutException` or a `MongoException` (port change: the reference lets
  exceptions escape, so a cancelled request skips the confirmation read and
  breaks R-264-7). For an ambiguous outcome the writer makes **one** read of
  `tenant_settings_audit/<auditId>` through `IRepository<SettingsAuditEvent>`
  with its own 2-second `CancellationTokenSource` that is **not** linked to
  the request token. Confirmed (read `Ok` and `Id == auditId`) → continue as
  committed. Anything else → `Unavailable` with `AuditId`.
- Any other non-`Ok` status (for example `DuplicateKey`, `InvalidTenant`) is a
  definite failure: `Unavailable` with `AuditId`, no confirmation read.
- **Never replay**: the writer does not retry the commit. The returned audit
  id lets the caller reconcile later in the admitted tenant (D-264-2). An
  unconfirmed result is not reported as a rollback.
- **Rationale**: The request token may already be cancelled when the
  acknowledgement is lost, which is exactly when confirmation is needed.
- **Alternatives considered**: Re-read the settings document and compare
  versions. Rejected: a later writer may have moved the version; the audit id
  is unique to this attempt.

## R-9 Invalidation notice (R-264-8)

- **Decision**: `ISettingsInvalidation.NotifyAsync(tenantId, namespace, ct)`
  is called once after every confirmed commit (direct or via R-8), with a
  2-second token and `.WaitAsync(TimeSpan.FromSeconds(2))` so a hook that
  ignores its token is still bounded. Any exception except
  `OutOfMemoryException`/`StackOverflowException` is logged as a warning
  without values, reason or actor, and the result stays `Committed`.
- **Default hook** (port change): the reference takes a nullable hook and
  silently skips the call when none is registered. Registration instead
  `TryAdd`s an internal no-op `NoSettingsInvalidation`, so the writer always
  calls a hook and a writable host replaces it with a real one. Open item O-4.
- **Readers**: this feature changes no reader. Existing readers keep their
  cache lifetimes (15-second platform snapshot cache, gateway 15-second
  flags cache), so a lost notice delays visibility by at most that lifetime.
- **Alternatives considered**: Fail the write when the notice fails.
  Rejected by R-264-8: the change is already committed.

## R-10 Result shape (R-264-9)

- **Decision**: `enum SettingsWriteStatus { Denied, Invalid, Conflict,
Unavailable, Committed }` and `record SettingsWriteResult(Status,
AuditId?)`. `AuditId` is set for `Committed` and for `Unavailable` returned
  after a commit attempt; it is `null` for every other result.
- **Exceptions**: the writer does not throw for data, storage or
  authorisation outcomes. Cancellation **before** the commit attempt
  propagates as `OperationCanceledException` (nothing was written);
  programming errors propagate.

## R-11 Test approach (AC-264-1 … AC-264-6)

- **Decision**: xUnit tests in the service's existing test project, ported
  from `tests/SettingsWriterTests.cs` and split by concern:
  - `SettingsWriterFixture.cs`: a generic host (`EnvironmentName = "Test"`)
    with `AddAuditedSettingsWriter`, a recording `ISettingsInvalidation`
    (can throw or hang), a test-only appearance validator, and a
    `FaultBatch : IUnitOfWork` decorator that can (a) duplicate the audit
    insert, (b) commit then cancel the request and return `Unavailable`
    (lost acknowledgement), (c) fail without committing and return
    `Unavailable`, (d) throw `OperationCanceledException` after committing.
    Seeds the activation authority, memberships, a platform snapshot with
    editable/locked/variant flags, and provisions tenants `alpha` and `beta`.
  - `SettingsWriterRegistrationTests.cs`: AC-264-1 and the read-only host
    assertion.
  - `FlagOverrideValidatorTests.cs`: AC-264-3.
  - `SettingsWriterTests.cs`: AC-264-2, AC-264-4, AC-264-5, AC-264-6.
- **Providers**: every writer case runs on Memory. AC-264-4 and AC-264-5 also
  run on Mongo against a disposable replica set given by
  `ATLAS_TEST_MONGODB_URI`, with per-run database names, dropped afterwards.
  Those cases carry `[Trait("Provider", "Mongo")]` and **fail** (not skip)
  when the variable is missing, so a CI job without Mongo cannot pass
  silently. The URI is a CI service-container address, not a secret (G-2).
- **Packages**: none added (xUnit 2.9, `Atlas.Data.InMemory`,
  `Atlas.Data.MongoDb` are already referenced).
- **Alternatives considered**: Keep the single parameterised test. Rejected:
  one failure hides the remaining ACs and the run time grows with every case.

## R-12 Logging and data handling

- **Decision**: The writer logs only the invalidation failure, with a fixed
  message. It never logs override values, reasons, actor ids or audit
  contents. The audit record is the only place these are kept.
- **Rationale**: G-2 (nothing sensitive in logs) and the audit collection is
  the system of record.
