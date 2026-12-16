# Migration and rollback proposal

## Release sequence

1. Pin source, artifact digests, workflow inputs, manifests, schema versions and current routing. Record the previous deployable image and restore evidence in restricted release storage. Use synthetic identities and isolated stores for rehearsals.
2. Expand readers first. Keep old data readable and use additive fields. Validate old and new clients against both compatible service revisions. Introduce no new mandatory request field during transition.
3. Enable one writer per scope. For tenant migrations, pin plan and target, checkpoint batches and confirm version, index readiness and admission before activation. Pause a tenant on stale authority or conflicting progress. Never run two discovery owners over the same work.
4. Compare normalized read projections in isolated fixtures. Avoid replay of live login, rotation, logout, publication or migration commands. Promote one approved cohort at a time after checking error classes, stale writes, pending work and access denials against the recorded control.
5. Retire old readers or formats only after the rollback window, owner acceptance and verified restore. Record superseded requirements, fixtures and artifact versions. A destructive cleanup requires a separate decision.

## Recovery by failure mode

| Stop condition | Containment and rollback | Proof before resuming |
|---|---|---|
| Missing reader or dependency-sensitive readiness fails | Stop promotion. Restore the last compatible profile and application image. Keep the failed integrated profile unavailable. | Login, membership and authorized configuration succeed on their declared profiles. |
| Wrong tenant, stale presentation or permission drift | Stop affected traffic, discard client caches and restore the previous portal bundle. Revalidate sessions server-side. | Delayed and concurrent switches resolve only to the active account and tenant. |
| Persistent revocation work stalls or duplicates | Freeze rollout, retain the compatible drain worker and protect its key access. Roll back producers only if pending records remain consumable. Never restore deleted sessions. | Reconcile accepted removals against completed or expired work and verify late workers cannot invalidate a newer family. |
| Audit mismatch or uncertain commit | Pause writes and compare operation ID, receipt and stored version. Keep read-only service where safe. Avoid blind replay or deleting the audit trail. | Confirm a single committed result or a proven absence before retry. Restore through a compensating versioned operation. |
| Incompatible schema or migration checkpoint | Stop the affected tenant worker. Preserve checkpoint and records. Revert code only when the old reader can interpret the resulting state. Otherwise use a reviewed forward repair. | Verify schema, registration, indexes, logical counts and a read/write fixture in isolation. |
| Packaging drift or cloud resource replacement | Revert the path-only change and corresponding workflow references together. Block apply for unexpected destruction. | Clean builds, matching public contracts and a reviewed plan with stable backend identity. |

Do not restore a stale database snapshot over newer account or security decisions. A last-resort restore requires separate recovery authorization, isolated verification and reconciliation of revocations and audits. Recovery time and data-loss tolerances remain owner decisions.
