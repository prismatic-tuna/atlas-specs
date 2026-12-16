## Context

Gateway login and tenant reads have different dependencies. A local health response cannot attest to either full workflow. Logout deletes a local session before upstream revocation. Current retries are process-local. Appearance operations and the optional audited writer use separate entry points.

## Goals / Non-Goals

Preserve observable account and tenant behavior during incremental migration. Make partial startup, lost work and unconfirmed writes visible. Service proliferation, live deployment, production activation and replacement of the existing target proposal are excluded.

## Decisions

Keep the existing hosts and inject the tenant route adapter during portal composition. Separate the integrated profile from account-only startup. Use protected, expiring work records in the persistent session store so deletion and enqueue share an atomic boundary. For operator changes, use versioned receipts with an operation identifier and restricted audit access. Compare public consumers before each path move.

A broker would add delivery and atomicity concerns. A synchronous upstream logout dependency would couple local removal to remote availability. Moving every project together would make path regressions hard to isolate. The [decision record](../../../docs/to-be/architecture-decisions.md) compares these alternatives.

## Risks / Trade-offs

Durable retry data introduces key custody and capacity concerns. Restricted receipts add retention obligations. Independent build roots require reliable packaging. Keep bounded work and preserve the existing retry cadence and credential expiry. Reconcile root target clauses and pending refinement before any overlapping implementation.

## Migration Plan

Follow the [incremental roadmap](../../../docs/to-be/refactoring-roadmap.md) and [rollback plan](../../../docs/to-be/migration-strategy.md). Keep a compatible worker until work drains. Reject an incompatible downgrade or destructive infrastructure plan.

## Open Questions

Who owns permission freshness, revocation delay, protected storage limits and receipt retention? Which approved artifact channel can serve standalone gateway builds?
