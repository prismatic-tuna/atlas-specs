# Quickstart: validating flag model and evaluation

This is the validation guide for [plan.md](plan.md). Under the Atlas
constitution (G-1), **every command below runs on a GitHub-hosted Actions
runner**. None of them runs on agent compute, the retired `atlas-sandbox` VM or
the shared GKE cluster. Each step says what the CI job runs and what it must
observe.

## Prerequisites (CI job)

- An `ubuntu-latest` hosted runner with `actions/setup-dotnet` 10.0.x.
- The building blocks present in `apps/atlas-services/building-blocks/`.
- No database, no secrets and no network services: every test is in-process
  and uses a fake repository, `Atlas.Data.InMemory` or `FakeTimeProvider`.

## Scenario 1: Build with warnings as errors

```bash
cd apps/atlas-services/feature-flag-service
dotnet restore --locked-mode
dotnet build --no-restore
```

Expected: exit 0, no warnings (inherited `TreatWarningsAsErrors`). The build
output shows no `Grpc.*` or `Protobuf` items (research R-1).

## Scenario 2: Engine tests (AC-260-1 to AC-260-5)

```bash
dotnet test --no-build --logger "trx;LogFilePrefix=flags"
```

Expected: all tests pass and none is skipped. Each row must have at least one
named test:

| Area                      | Must show                                                                                                                                                                                                                                                                         | Criterion |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| Invalid snapshots         | One theory row per rule in data-model.md (`PlatformFlags`, `FlagDefinition`, `FlagRule`, `FlagRollout`, `VariantWeight`, plan keys), plus unknown member, absent document and a non-`Ok` read. Every row returns `Unavailable`, only registered defaults and no revisions.        | AC-260-1  |
| Usage document            | The spec's Usage snapshot with `tenantEditable` added on `checkout` reads through a real in-memory repository and validates. With an extra member it fails to read.                                                                                                               | AC-260-1  |
| Precedence matrix         | Every combination of kill switch {on, off} × plan {recognised, unrecognised, missing, invalid} × override {none, valid, invalid, on a non-editable flag} × plan rule {present, absent} gives the expected value from the data-model.md outcome table. Private flags never appear. | AC-260-2  |
| Bucket vectors            | The four vectors in contracts/bucket-v1.md match `BucketV1`, and match the independent in-test implementation. Boundaries: buckets 0, 8999, 9000 and 9999 select `control`, `control`, `b`, `b` for weights 9000/1000.                                                            | AC-260-3  |
| Cache expiry              | With `FakeTimeProvider`: a hit at 14.999 s performs no read; at 15 s a read happens; if that read fails or is invalid, the result is `Unavailable` and later calls keep reading. A read that takes ≥ 15 s is not served.                                                          | AC-260-4  |
| Cache revision            | Changing each of the four inputs alone (snapshot revision, snapshot version, registry version, settings version including absent → present) changes `CacheRevision`; unchanged inputs give the same value; `GetCacheRevisionAsync` equals `EvaluateAsync`'s value.                | AC-260-5  |
| Overrides read every time | Two evaluations inside one cache window perform one snapshot read and two settings reads.                                                                                                                                                                                         | R-260-4   |

## Scenario 3: Reproduce a bucket outside .NET (optional, on the same runner)

Any SHA-256 tool can recompute a vector from contracts/bucket-v1.md. A
mismatch with Scenario 2 means one of the two implementations is wrong; the
vectors must not be edited to make the test pass.

## Not covered here

Authentication, membership, admission and the gRPC mapping belong to the RPC
host and are validated with it.
