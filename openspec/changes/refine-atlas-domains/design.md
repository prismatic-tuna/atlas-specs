# Design

## Context

The [first hosted run](https://github.com/prismatic-tuna/atlas-monorepo/actions/runs/49346837466) rejected 55 long bodies in 22 domains. Governance passed. Atlas groups 465 numbered clauses under 55 technical requirements, with 12 more for governance. Splitting each clause into its own scenario would give fragments such as a prop name the same status as a user-visible outcome.

## Goals / Non-Goals

Keep 23 independent domains, readable contracts and traceability to every numbered rule and acceptance ID. Use domain-specific boundary examples. Preserve the draft sources and avoid application, deployment and permanent CI changes.

## Decisions

Keep each rule set, prerequisites and tables in a normative section within its domain. Each concise requirement identifies the applicable local range. Preserve original scenario names and improve vague outcomes. Review the full Markdown alongside CLI output because structured views can omit supporting sections.

| Decision            | Responsible boundary                                                                                                            | Evidence                                                   |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| Tenant isolation    | Portal rejects stale epochs. Gateway rechecks the session. Flag service verifies live membership.                               | A to B to A, expired validators and revoked membership     |
| Contract migration  | AuthService publishes identity contracts. The flag service publishes tenant settings contracts. Shared blocks remain technical. | Remove transitional copies only after consumer migration   |
| Settings writes     | The operator uses separate credentials and the same atomic audit obligation. Read-only service credentials remain read-only.    | Failed audit rolls back logo references and appearance     |
| Production startup  | AuthService requires verified mesh protection. Cloud tooling owns enforcement.                                                  | Test both protected and unverified production startup      |
| Flag degradation    | A display default cannot authorize a protected operation.                                                                       | Permission denial despite a visible flag                   |
| Component ownership | A family exposes its public entry within a library. Nx controls dependencies between packages.                                  | Reject private imports and sideways workspace dependencies |
| Acceptance          | Hosted fixtures establish PR evidence. Approved deployment verifies live infrastructure.                                        | Keep cluster access out of PR tests                        |

## Risks / Trade-offs

Contract ownership and operator auditing are proposed policy decisions requiring owner review. Session-free assets still fall under the existing device-proof rule. Confirm how a browser obtains the protected bytes before shipping direct image loads. An empty or failed verification must never authorize production startup.

The source index and layout editor remain historical drafts. Reconcile them separately. The paused data-contract job, missing aggregate CI gate and permanent strict workflow remain delivery work. The 478 historical formatting findings were absent from PR 25's passing quality run.

## Migration

Review the paired domain files and deltas together. Retain local rule sections during sync. Run strict checks on both the baseline and proposed change. Roll back the documentation commit as one unit if traceability is lost.
