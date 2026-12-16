# Contract: settings writer library API

In-process C# API in namespace `Atlas.FeatureFlagService`, all types
`internal` to the service assembly (the test project has
`InternalsVisibleTo`). There is no network endpoint (Out of scope). Field
rules are in [../data-model.md](../data-model.md).

## Types

```csharp
enum SettingsWriteStatus { Denied, Invalid, Conflict, Unavailable, Committed }

sealed record SettingsWrite(string? TenantSelector, string Namespace, string Path,
    JsonElement? Value, string Reason, long ExpectedVersion);

sealed record SettingsWriteResult(SettingsWriteStatus Status, string? AuditId = null);

sealed record SettingsEdit(TenantSettingsDocument Replacement, JsonElement? OldValue, JsonElement? NewValue);

interface ISettingsValidator            // one per namespace on a host
{
    string Namespace { get; }
    Task<(SettingsWriteStatus Status, SettingsEdit? Edit)> ApplyAsync(
        TenantSettingsDocument document, SettingsWrite write, CancellationToken ct);
}

interface ISettingsInvalidation         // host-supplied; default is a no-op
{
    Task NotifyAsync(string tenantId, string settingsNamespace, CancellationToken ct);
}

sealed class SettingsWriter            // scoped; one call per DI scope
{
    const string FlagsPermission = "settings.flags.write";
    const string AppearancePermission = "settings.appearance.write";
    Task<SettingsWriteResult> WriteAsync(Identity actor, SettingsWrite write, CancellationToken ct);
}

sealed class FlagOverrideValidator : ISettingsValidator   // Namespace = "flags"
```

A validator returns `(status, null)` to stop with that status, or
`(Committed, edit)` to proceed. It must not write.

## Outcome table

| Situation                                                                     | Result                  | AuditId | Audit written | Notice |
| ----------------------------------------------------------------------------- | ----------------------- | ------- | ------------- | ------ |
| Unknown namespace, selector for another tenant, scope bound to another tenant | `Denied`                | —       | no            | no     |
| No membership document, no/duplicate entry, roles differ, permission missing  | `Denied`                | —       | no            | no     |
| Membership read fails or is malformed                                         | `Unavailable`           | —       | no            | no     |
| Blank path/reason, reason > 512, `ExpectedVersion ≤ 0`                        | `Invalid`               | —       | no            | no     |
| Zero or several validators for the namespace                                  | `Denied`                | —       | no            | no     |
| Admission fails; settings document missing, unreadable or schema ≠ 1          | `Unavailable`           | —       | no            | no     |
| Flags: snapshot missing/invalid, or document shape wrong                      | `Unavailable`           | —       | no            | no     |
| Flags: path not a `tenantEditable` flag                                       | `Denied`                | —       | no            | no     |
| Flags: value invalid for the flag's type                                      | `Invalid`               | —       | no            | no     |
| Stored version ≠ `ExpectedVersion` (before or during commit)                  | `Conflict`              | —       | no            | no     |
| Commit `Ok`                                                                   | `Committed`             | yes     | yes           | yes    |
| Commit ambiguous, audit id found by the confirmation read                     | `Committed`             | yes     | yes           | yes    |
| Commit ambiguous, not confirmed                                               | `Unavailable`           | yes     | unknown       | no     |
| Commit failed definitely (other status)                                       | `Unavailable`           | yes     | no            | no     |
| Notice throws or exceeds 2 s                                                  | unchanged (`Committed`) | yes     | yes           | logged |

Checks run top to bottom; the first match wins.

## Caller obligations

- Verify the actor's token before calling (the writer re-checks membership,
  not the token).
- Create a new DI scope per write; `VerifiedTenant` binds once per scope.
- On `Unavailable` with an `AuditId`, reconcile by reading
  `tenant_settings_audit/<AuditId>` in the admitted tenant. **Never replay**
  the write (D-264-2). An unconfirmed result is not a rollback.
- On `Conflict`, re-read the document and decide again with its new version.

## Cancellation

Cancellation before the commit attempt surfaces as
`OperationCanceledException` and writes nothing. Once the commit is attempted,
cancellation is an ambiguous outcome: the writer still makes its confirmation
read with its own 2-second deadline and returns a result.
