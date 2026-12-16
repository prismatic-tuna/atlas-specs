# DOM-FLAGS · Feature delivery

The development reader exposes Evaluate and GetRevision. The audited writer is an internal component with a separate registration extension. All evidence below is static.

```mermaid
sequenceDiagram
  participant G as Gateway
  participant R as Flag reader
  participant D as Registry and settings
  opt Fresh gateway snapshot
    G->>R: GetRevision with scoped token
    R->>D: Recheck admission and revision inputs
    R-->>G: Status and cache revision
  end
  alt Matching revision and still valid
    G->>G: Reuse snapshot after session check
  else Miss or changed revision
    G->>R: Evaluate
    R->>D: Check membership, plan and applicable overrides
    R-->>G: Decisions and revision or failure status
  end
```

## FEAT-FLAGS-001 · Evaluate tenant features

```text
ID: REQ-FLAGS-001
Title: Resolve client-visible flags within an admitted tenant
Status: VERIFIED
Confidence: HIGH

Description:
  Purpose: Return per-tenant and per-user decisions to a client.
  Actors and permissions: Authenticated member with exactly one matching
    membership, current roles and verified identity. Reject supplied roles.
  Preconditions: Configured reader, flags token and tenant registry.
  Trigger: GET /api/flags with a tenant selector.
  Main flow: Authenticate, obtain token and check snapshot freshness.
    Evaluation verifies selectors, membership and registration version.
    Iterate client-visible definitions and return values and revisions.
  Alternative: A matching revision after reauthorization allows cache reuse.
    A missing applicable plan gives an empty FlagValue for non-killed flags.
    Weighted variants use deterministic buckets in a 10,000-unit range.
  Failure: Invalid selector yields 403. Failed inputs can produce unavailable
    defaults. A non-OK evaluation does not populate the snapshot cache.
  BR-FLAGS-001: Kill switch takes precedence. With a recognized plan, a
    valid tenant override precedes a plan rule and its global fallback.
  Validation: At most 256 unique definitions. Validate key, variant and
    rule shape. Gateway requires 64 uppercase hex digits for cache revision.
  Postcondition and state: Client response is private and no-store.
    Successful snapshots can be retained internally for up to 15 seconds,
    also bounded by the token and session expiration.
  Side effects and dependencies: Token exchange, membership and tenant
    checks, platform cache, settings read and gateway cache eviction.

Acceptance Criteria:
  Given valid inputs, a recognized plan and a client-visible killed flag
  When an admitted member requests flags with a valid override present
  Then evaluation selects the configured safe default before the override.

Evidence:
  - File: apps/api-gateway/src/flags/route.ts
    Symbol: FlagSnapshots, registerFlagsRoute
    Lines: 14-32, 103-217, 232-278
  - File: apps/feature-flag-service/src/FlagEvaluation.cs
    Symbol: Evaluate, GetRevision, AuthorizeAsync
    Lines: 13-68
  - File: apps/feature-flag-service/src/FlagEngine.cs
    Symbol: EvaluateAsync, ReadAsync, Validate, Rule
    Lines: 84-216
Test: apps/feature-flag-service/tests/FlagEngineTests.cs
Test: apps/api-gateway/src/tests/flags.test.ts
Related Requirements:
  - REQ-FLAGS-002
  - REQ-TENANT-001
Open Questions:
  - Which process owns live platform snapshot publication?
```

## FEAT-FLAGS-002 · Apply audited settings edits

```text
ID: REQ-FLAGS-002
Title: Validate and audit internal tenant flag edits
Status: VERIFIED
Confidence: HIGH

Description:
  Purpose: Record versioned changes to tenant-editable overrides.
  Actors and permissions: Internal caller provides Identity. The writer
    checks a single matching tenant assignment, equal role sets and
    settings.flags.write for flags. Supplied selectors must agree.
  Preconditions: Writer registration requires tenant work explicitly off.
    Exactly one validator must handle the namespace. An admitted scope
    and existing settings document are required.
  Trigger: Internal WriteAsync invocation with path, reason and version.
  Main flow: Check actor and request, bind tenant, admit, read snapshot,
    validate edit, compare expected version and submit a replacement plus
    audit through SettingsAuditCommit using the unit of work.
  Alternative: A missing replacement value removes the override. On an
    uncertain Failed or Unavailable result, look for the matching audit.
  Failure: Permission mismatch returns Denied. Invalid editable values
    return Invalid. Stale versions return Conflict after successful edit
    validation. Unconfirmed ambiguous commits return Unavailable and ID.
  BR-FLAGS-002: Only tenant-editable definitions accept typed overrides.
  Validation: Nonblank path and reason, reason at most 512 characters,
    positive expected version and unchanged document ID and schema.
  Postcondition and state: A confirmed commit yields Committed and audit
    ID. Audit records actor, path, values, time and reason.
  Side effects and dependencies: Membership, platform definitions, settings,
    admission and audit store. Optional invalidation gets a two-second
    cancellation token. Ordinary notification failure logs a warning.

Acceptance Criteria:
  Given an authorized actor, admitted tenant and otherwise valid edit
  When the expected version differs from the stored version
  Then the writer returns Conflict before issuing the replacement.

Evidence:
  - File: apps/feature-flag-service/src/SettingsWriter.cs
    Symbol: WriteAsync, ConfirmAsync
    Lines: 33-115
  - File: apps/feature-flag-service/src/FlagOverrideValidator.cs
    Symbol: ApplyAsync
    Lines: 11-30
  - File: apps/feature-flag-service/src/SettingsWriterRegistration.cs
    Symbol: AddAuditedSettingsWriter
    Lines: 11-21
Test: apps/feature-flag-service/tests/SettingsWriterTests.cs
Related Requirements:
  - REQ-FLAGS-001
  - REQ-TENANT-003
Open Questions:
  - Is a separate host expected to expose this writer?
```

### Reachability boundary

A tracked C# search for AddAuditedSettingsWriter located only its definition and SettingsWriterTests.cs lines 37 and 47. The service host in apps/feature-flag-service/src/Program.cs lines 33–46 registers the reader. The extension registers FlagOverrideValidator alone. An appearance permission constant therefore does not establish an audited appearance endpoint. The CLI follows a separate path. External availability of this writer remains UNKNOWN.
