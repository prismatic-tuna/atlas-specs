# Incremental roadmap

Proposed order after Gate 5. Each row is a separate reviewable increment. Owners are suggested roles. A failed exit check blocks dependent work. Risk IDs refer to the [quality register](../as-is/quality/technical-debt.md).

| Stage and owner | Prerequisite | Scope and risk | Evidence required to advance |
|---|---|---|---|
| R0 · Delivery and contract owners | Explicit implementation authorization | Resolve CI policy and pending root specification overlap. Inventory Ping consumers and utility packaging. Q07–08 | Hosted job results tied to a commit, 27 scenario dispositions, API and entity snapshots, named exception owners. No deletion on absence of local callers. |
| R1 · Platform and gateway | R0 | Distinguish account and integrated profiles, check readiness, verify shared fixture visibility, retain production refusal. Q01–02, Q09 | Integrated profile fails when reader or store is missing. Account-only checks still run. Local health stays responsive. |
| R2 · Portal and accessibility | R0, integrated fixture from R1 for final check | Break router cycle, exercise stale responses, check role freshness and busy announcements. Q04, Q06, Q10 | No store import of router, late completions discarded, session replacement clears old presentation, rejection suppresses completion feedback. |
| R3 · Auth and gateway | R1 plus approved retry capacity, retention and secret custody | Persist revocation work, rehearse restart, check observed throttle peer grouping. Q03, Q11 | Concurrent refresh and logout converge across restart. No active removed session, lost work or raw credential in logs. |
| R4 · Tenant operations | R1 plus approved audit scope | Bind operator identity to versioned commands. Pin Node validator and .NET tooling. Q05, Q12 | Stale writes fail, valid logo survives seed replacement, uncertain outcomes reconcile to a single receipt. |
| R5 · Build and platform | R2–R4 and clean independent dependency resolution | Move one project boundary at a time. Preserve ingress policy, API identity, image inputs and Terraform addresses. Q01, Q07–08 | Consumer builds and contract comparisons pass. No unexplained infrastructure replacement. Rollback rehearsed before the next move. |

Production activation remains separate. Require owner-approved transport verification, capacity evidence, restore rehearsal and deployment authorization. No forecast dates or staffing commitments are assumed.
