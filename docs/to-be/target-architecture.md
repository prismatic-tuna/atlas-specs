# Atlas modernization proposal · Gate 4

**Approved at Gate 4.** Retain the six current application surfaces and strengthen their integration contracts. Start with reproducible runtime profiles and regression evidence. Defer physical moves until the same application contracts pass on both sides of each move.

The [accepted behavior](../as-is/openspec/README.md) covers 27 examples at a5450f3. The [risk register](../as-is/quality/technical-debt.md) explains the constraints. This directory describes the approved design. Implementation remains pending. The [OpenSpec change](../../openspec/changes/modernize-atlas-boundaries/proposal.md) holds the new obligations. Existing target clauses remain subject to their own review.

## Runtime and ownership

```mermaid
flowchart LR
  Admin[Admin portal] --> Gateway[Fastify gateway]
  Gateway --> Sessions[(Session store and revocation work)]
  Gateway --> Auth[Auth service]
  Gateway --> Reader[Flag and configuration reader]
  Reader --> Auth
  Auth --> Identity[(Identity and memberships)]
  Reader --> Identity
  Reader --> Settings[(Tenant registry and settings)]
  Ops[Authorized operations] --> Writer[Versioned settings commands]
  Writer --> Settings
  Lifecycle[Tenant lifecycle worker] --> Settings
  Admin --> Vue[Vue toolkit]
  Storybook --> Vue
  Docs[Docs portal] --> Stories[Editorial content]
```

Arrows indicate calls or dependencies. Database symbols denote logical ownership, not a mandate for new databases. The writer is an internal module invoked by an authorized host. The lifecycle worker is conditional. Neither requires a new network service.

| Boundary | Owns | Constraint |
|---|---|---|
| Portal | Browser state, request cancellation, routing and presentation | One coordinator observes the session generation and commits only the latest eligible tenant selection. UI visibility cannot authorize data. |
| Gateway | Public REST and health surfaces, proof validation, cookie lifecycle and scoped RPC translation | Maintain wire compatibility. Keep local liveness independent from store readiness. Request distinct token audiences through their designated RPCs. |
| Auth | Identity, device binding, refresh families, membership decisions and signing keys | Own all identity writes. Preserve absolute expiry and rotation confirmation. A gateway cache cannot confer membership. |
| Tenant and flags | Separate evaluation, configuration projection, publication and audited mutation modules inside today's service boundary | A reader uses verified identity and read-only grants. Commands require explicit operator authority and expected versions. Keep published assets separate from private settings. |
| Data and operations | Tenant admission, schema compatibility, version checks and adapter implementations | The lifecycle process alone advances schema state. Publish the exact provider and manifest identity to deployment checks without disclosing credentials. |
| Libraries and documentation | Framework-free request helpers, Vue presentation, interactive examples and editorial content | Consumers import package exports. Publishing a story does not establish a backend capability. |

## Availability and growth

Offer an account profile for login, session and membership, and an integrated profile that adds the flag/config host and shared tenant data. Report omitted features explicitly. Use authenticated synthetic fixtures to check the integrated path. A dependency failure should affect readiness for the selected profile without turning a local health check into a restart loop.

Keep development in-memory deployments single-instance. Before adding replicas, verify shared sessions and proofs, cross-process membership visibility, tenant consistency, worker ownership and restart recovery. Keep both service startup guards until the production transport and workload identity checks described by the target design are proven. No production enablement is authorized here.

Measure readiness failures by dependency, pending revocation age and count, rejected stale selections, migration conflicts and audit confirmation failures. Use bounded labels and opaque correlation IDs. Exclude tokens, payloads and tenant identifiers from metric labels. Establish observed baselines before choosing alert thresholds. No capacity or recovery target is assumed.

## Review package

- [Decisions and alternatives](architecture-decisions.md)
- [Proposed layout and dependencies](proposed-repository-structure.md)
- [Coding conventions](coding-standards.md)
- [Incremental roadmap](refactoring-roadmap.md)
- [Migration and rollback](migration-strategy.md)
- [Regression strategy](regression-prevention.md)
