# SPEC-260: feature-flag-service flag model and evaluation

| Field    | Value                                                                                                                                                                                                                                                                                                                                                                                                  |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Status   | Draft                                                                                                                                                                                                                                                                                                                                                                                                  |
| Phase    | Services                                                                                                                                                                                                                                                                                                                                                                                               |
| Assumes  | A .NET 10 service project at `apps/atlas-services/feature-flag-service/src/`; `Atlas.Data.Abstractions` (`IRepository<T>`, versioned documents, Memory and Mongo providers, tenant access only after admission); a platform tenant registry row per tenant with an optional `commercialPlan` and a storage version; a per-tenant `tenant_settings` collection whose `flags` document holds `overrides` |
| Delivers | `FlagEngine.cs`, `FlagDefaults.cs`, `FlagSnapshotCache` and the `PlatformFlags` / `FlagDefinition` / `FlagRule` document types in the service; their unit tests                                                                                                                                                                                                                                        |

## Context

A **feature flag** decides, per tenant and user, whether a feature is on
and, for experiments, which **variant** to show. Flag definitions are
platform data that operators write as one document; the service only
reads them. Evaluation must be deterministic (the same user always lands in
the same variant), cheap, and must fail closed: when anything is missing or
malformed, flags are off.

This spec is the pure decision logic: the stored model, the order of
precedence and the rollout hash. How callers are authenticated and how
results leave the service are separate concerns.

## Goals

- One atomic platform snapshot with a revision, so rules never mix
  versions.
- A clear precedence: kill switch, tenant override, commercial plan,
  global rule.
- A stable rollout bucket any other implementation can reproduce.

## Out of scope

- Authoring flags (operators replace the snapshot directly).
- Caller authentication, membership checks and transport.
- Per-user overrides (v1 has none).

## Requirements

| ID       | Requirement                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-260-1  | The platform collection `feature_flags` MUST hold one document with id `snapshot`: `{ id, schemaVersion: 1, revision, definitions }`. A definition MUST have `key` (1–128 chars, unique), `type` (`boolean` or `variant`), `globalDefault` (a rule), `tenantEditable`, `clientVisible`, and MAY have `plans` (plan key → rule), `killSwitch` and, for variant flags, `variants` (1–128 chars each, unique). At most 256 definitions.                                                                      |
| R-260-2  | A rule MUST be either `{ value }` (a boolean for boolean flags, a listed variant for variant flags) or, for variant flags only, `{ rollout: { version: 1, subjectKind: "tenant" \| "user", weights: [{ variant, weight }] } }` with positive integer weights totalling 10,000 and each variant at most once.                                                                                                                                                                                              |
| R-260-3  | A snapshot that breaks any rule above MUST be rejected as a whole and never supply evaluated values.                                                                                                                                                                                                                                                                                                                                                                                                      |
| R-260-4  | The service MUST cache only validated snapshots, for at most 15 seconds, and MUST NOT extend an expired snapshot when a read fails. Tenant overrides MUST be read on every evaluation.                                                                                                                                                                                                                                                                                                                    |
| R-260-5  | Only flags with `clientVisible` MUST be evaluated and returned.                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| R-260-6  | Precedence per flag MUST be: (1) `killSwitch` → the code-registered safe default; (2) tenant has no recognised plan → disabled; (3) a valid tenant override, if `tenantEditable`; (4) the rule for the tenant's plan; (5) `globalDefault`.                                                                                                                                                                                                                                                                |
| R-260-7  | A plan key MUST be 1–64 lowercase ASCII letters, digits or hyphens, and is recognised only when at least one definition's `plans` names it. A missing, invalid or unrecognised plan MUST give disabled values for every flag except active kill switches.                                                                                                                                                                                                                                                 |
| R-260-8  | A tenant override MUST be a value valid for its flag's type. An invalid stored override, or a `flags` settings document of the wrong shape, MUST make the whole evaluation unavailable.                                                                                                                                                                                                                                                                                                                   |
| R-260-9  | The v1 rollout bucket MUST be computed as: for the fields flag key, tenant id, subject kind, subject id, in order, append each UTF-8 byte string prefixed by its four-byte unsigned big-endian length; hash with SHA-256; read the first four bytes as an unsigned big-endian integer `v`; bucket = `floor(v * 10000 / 2^32)`. The bucket selects the variant whose half-open interval contains it, in weight order. Tenant rollouts use the tenant id as subject id; user rollouts the verified user id. |
| R-260-10 | Safe defaults MUST be registered in code (`FlagDefaults`), never seeded. An unregistered flag's default MUST be disabled with no variant. When evaluation is unavailable, the result MUST be only the registered public defaults with no revision.                                                                                                                                                                                                                                                        |
| R-260-11 | Every evaluation MUST also return a cache revision: SHA-256 over the snapshot revision and the storage versions of the snapshot, the tenant registry row and the tenant's `flags` settings document.                                                                                                                                                                                                                                                                                                      |
| R-260-12 | Each stored definition SHOULD keep a type-valid `safeDefault` for older readers; the evaluator MUST ignore it.                                                                                                                                                                                                                                                                                                                                                                                            |

## Design

```json
{
  "id": "snapshot",
  "schemaVersion": 1,
  "revision": "2026-12-09.1",
  "definitions": [
    {
      "key": "new-billing",
      "type": "boolean",
      "globalDefault": { "value": false },
      "plans": { "pro": { "value": true } },
      "tenantEditable": true,
      "clientVisible": true
    },
    {
      "key": "checkout",
      "type": "variant",
      "variants": ["control", "b"],
      "clientVisible": true,
      "globalDefault": {
        "rollout": {
          "version": 1,
          "subjectKind": "user",
          "weights": [
            { "variant": "control", "weight": 9000 },
            { "variant": "b", "weight": 1000 }
          ]
        }
      }
    }
  ]
}
```

> **D-260-1** One snapshot document per platform. _Reason:_ replacing it
> with its storage version makes revision and rules change atomically.
> Rejected: one document per flag.

> **D-260-2** An unrecognised plan disables everything. _Reason:_ fail
> closed; a tenant must never get paid features because its plan was
> mistyped.

> **D-260-3** The bucket hash is fully specified. _Reason:_ the gateway,
> tests or a future service must reproduce the same assignment.

## Acceptance criteria

| ID       | Check                                                                                          | How it runs                                                  |
| -------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| AC-260-1 | Every invalid snapshot case in R-260-1 to R-260-3 is rejected and returns only defaults        | `dotnet test` in `apps/atlas-services/feature-flag-service/` |
| AC-260-2 | Precedence follows R-260-6 for each combination of kill switch, plan, override and global rule | engine tests                                                 |
| AC-260-3 | Fixed vectors for `BucketV1` match the documented algorithm                                    | engine tests                                                 |
| AC-260-4 | An expired cached snapshot is not served after a failed read                                   | engine tests with a fake clock                               |
| AC-260-5 | The cache revision changes when any of its four inputs changes                                 | engine tests                                                 |

## Risks

| Risk                                                | Mitigation                                                         |
| --------------------------------------------------- | ------------------------------------------------------------------ |
| An operator replaces the snapshot with a stale copy | Writes use the observed storage version, so a stale replace fails. |
| Flags used for access control                       | Service docs state flags are not authorisation decisions.          |
