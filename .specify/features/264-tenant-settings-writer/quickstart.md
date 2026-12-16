# Quickstart: validating the audited settings writer

Validation guide for [plan.md](plan.md). Under the Atlas constitution (G-1),
**every command below runs on a GitHub-hosted Actions runner**, never on agent
compute, the retired `atlas-sandbox` VM or the shared GKE cluster. Each step
says what the CI job runs and what it must observe.

## Prerequisites (CI job)

- `ubuntu-latest` hosted runner with `actions/setup-dotnet` 10.0.x.
- A disposable single-node MongoDB **replica set** as a job service container
  (transactions need a replica set), exposed to the tests as
  `ATLAS_TEST_MONGODB_URI` (for example
  `mongodb://localhost:27017/?replicaSet=rs0&directConnection=true`). This is
  a container address, not a secret (G-2). The job belongs to the workflows
  owner (plan O-7).
- No other secrets. Tests generate their own database names and drop them.

## Scenario 1: Build with warnings as errors

```bash
cd apps/atlas-services/feature-flag-service
dotnet build
```

Expected: exit 0, no warnings.

## Scenario 2: Writer tests on Memory (AC-264-1, -2, -3, -5, -6)

```bash
cd apps/atlas-services/feature-flag-service
dotnet test --filter "(FullyQualifiedName~SettingsWriter|FullyQualifiedName~FlagOverrideValidator)&Provider!=Mongo"
```

Expected: all pass, none skipped. The suite must show:

| Area           | Must show                                                                                                                                                                                                                                                               | Criterion                  |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| Registration   | `RunTenantWork` missing, `true` or `"yes"` → throws, no services added; `false` → `SettingsWriter` resolves and no `BackgroundService` is hosted; the read-only host resolves no `SettingsWriter` or `ISettingsValidator`                                               | AC-264-1, R-264-1, Risks   |
| Authorisation  | Unknown namespace, missing permission, permission for the other namespace, changed roles, no/duplicate entry, no membership document, selector for `beta`, actor of `beta` → `Denied`; membership read failure → `Unavailable`; no tenant document read in any of these | AC-264-2, R-264-2, R-264-3 |
| Input          | Blank path, blank reason, 513-char reason, `ExpectedVersion` 0 → `Invalid`; 512-char reason accepted                                                                                                                                                                    | R-264-4                    |
| Routing        | No validator for the namespace or two validators → `Denied`; test appearance validator receives `appearance` writes                                                                                                                                                     | R-264-4                    |
| Flag validator | `locked` flag and unknown key → `Denied`; `"yes"` for a boolean, `"c"` for a variant → `Invalid`; invalid or missing snapshot → `Unavailable`; missing value removes the override                                                                                       | AC-264-3, R-264-5          |
| Commit         | Success writes the document and one audit record with all R-264-6 fields; stale `ExpectedVersion` → `Conflict` and no audit record                                                                                                                                      | AC-264-4, R-264-6          |
| Ambiguity      | Lost acknowledgement after commit (request cancelled) → `Committed` with the same id; failure without commit → `Unavailable` with an id and no audit record; exactly one confirmation read                                                                              | AC-264-5, R-264-7          |
| Notice         | Hook called once with tenant and namespace after commit; throwing or hanging hook still returns `Committed` within ~2 s and logs one warning; no call on any non-committed result                                                                                       | AC-264-6, R-264-8          |

## Scenario 3: Writer tests on Mongo (AC-264-4, AC-264-5)

```bash
cd apps/atlas-services/feature-flag-service
dotnet test --filter "Provider=Mongo"
```

Expected: all pass with `ATLAS_TEST_MONGODB_URI` set. Without the variable the
cases **fail** with a message naming the variable. The stale-version case
leaves no audit record and no partial write.

## Scenario 4: Whole service test run

```bash
cd apps/atlas-services/feature-flag-service
dotnet test
```

Expected: exit 0 in the services CI job, with that job's prerequisites
provided by its owner.

## Usage reference

See [contracts/writer-api.md](contracts/writer-api.md) for the call shape and
outcome table, and [contracts/registration.md](contracts/registration.md) for
the host setup.
