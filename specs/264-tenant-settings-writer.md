# SPEC-264: audited tenant settings writer

| Field    | Value                                                                                                                                                                                                                                                                                             |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                                                                                                                                                                             |
| Phase    | Services                                                                                                                                                                                                                                                                                          |
| Assumes  | The feature-flag-service project; `Atlas.Data` with tenant admission, `IUnitOfWork` and per-tenant `tenant_settings` (documents `flags` and `appearance`) with an audit collection; the platform `memberships` document with roles and permissions per tenant; a validated platform flag snapshot |
| Delivers | `SettingsWriter.cs`, `SettingsWriterRegistration.cs` (`AddAuditedSettingsWriter`), `FlagOverrideValidator.cs` and their tests                                                                                                                                                                     |

## Context

Tenant administrators will be able to change their own settings, starting
with **flag overrides** (turning a tenant-editable flag on or off for their
tenant). Every change must be authorised against live membership, checked
against the current flag definitions, written with optimistic concurrency,
and recorded in an audit log in the same transaction.

The writer is a library inside the service that a trusted, writable host
opts into. The read-only service host does not register it.

## Goals

- One write path with authorisation, validation, concurrency and audit.
- An audit id the caller can use to confirm an ambiguous write.
- Readers told about changes, without relying on that notice.

## Out of scope

- A public endpoint or UI for writing settings.
- Appearance validation beyond routing to its validator.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                           |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-264-1 | `AddAuditedSettingsWriter` MUST refuse to register unless tenant lifecycle work is disabled (`ATLAS_DATA__RunTenantWork=false`).                                                                                                                                      |
| R-264-2 | A write MUST be `{ tenantSelector?, namespace, path, value?, reason, expectedVersion }` from a verified actor. Namespace `flags` MUST need permission `settings.flags.write`; `appearance` MUST need `settings.appearance.write`; any other namespace MUST be denied. |
| R-264-3 | The actor's live membership MUST have exactly one entry for the tenant with the actor's exact roles and the required permission; a selector for another tenant MUST be denied.                                                                                        |
| R-264-4 | `path` and `reason` (at most 512 chars) MUST be non-empty and `expectedVersion` positive, else `Invalid`. Exactly one validator MUST be registered for the namespace.                                                                                                 |
| R-264-5 | The flag override validator MUST read a valid platform snapshot, deny a path that is not a `tenantEditable` flag, reject a value invalid for the flag's type, and treat a missing value as removing the override.                                                     |
| R-264-6 | The replacement and its audit record (audit id, actor, path, old value, new value, reason, time) MUST be committed in one transaction conditioned on `expectedVersion`; a version mismatch MUST return `Conflict`.                                                    |
| R-264-7 | After an ambiguous commit, the writer MUST make one bounded read for the audit id, even if the request was cancelled. Unconfirmed MUST return `Unavailable` with the audit id; it MUST NOT be treated as a rollback.                                                  |
| R-264-8 | After a confirmed commit, the writer MUST call the invalidation hook with a two-second deadline; a failed notice MUST be logged and MUST NOT fail the write. Readers MUST still honour their cache lifetime.                                                          |
| R-264-9 | Results MUST be `Committed` (with audit id), `Conflict`, `Invalid`, `Denied` or `Unavailable`.                                                                                                                                                                        |

## Design

```mermaid
flowchart LR
  W[write] --> P{permission + live membership}
  P -->|no| D[Denied]
  P --> V{validator}
  V -->|bad value| I[Invalid]
  V --> C{"commit with audit, expected version"}
  C -->|version moved| X[Conflict]
  C -->|ambiguous| R{audit id confirmed?}
  R -->|no| U["Unavailable + audit id"]
  R -->|yes| OK[Committed]
  C -->|ok| OK
  OK --> N["notify readers, best effort"]
```

> **D-264-1** Audit in the same transaction. _Reason:_ a change without an
> audit record, or an audit record without a change, must be impossible.

> **D-264-2** Callers reconcile by audit id, never by replay. _Reason:_ a
> replay after an ambiguous success would apply the change twice or
> overwrite a newer one.

## Acceptance criteria

| ID       | Check                                                                           | How it runs                                                  |
| -------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| AC-264-1 | Registration fails when tenant lifecycle work is enabled                        | `dotnet test` in `apps/atlas-services/feature-flag-service/` |
| AC-264-2 | Missing permission, changed roles or another tenant are denied                  | writer tests                                                 |
| AC-264-3 | Non-editable flags and invalid values are denied or invalid                     | writer tests                                                 |
| AC-264-4 | A stale `expectedVersion` returns `Conflict` and writes no audit record         | writer tests against a disposable Mongo replica set          |
| AC-264-5 | An ambiguous commit is confirmed by audit id; an unconfirmed one returns the id | writer tests with a faulting store                           |
| AC-264-6 | A failing invalidation hook still returns `Committed`                           | writer tests                                                 |

## Risks

| Risk                                                      | Mitigation                                                          |
| --------------------------------------------------------- | ------------------------------------------------------------------- |
| The writer is registered on the read-only host by mistake | The read-only host's tests assert that no write path is registered. |
