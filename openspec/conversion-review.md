# Atlas OpenSpec conversion review

Draft based on the requirements baseline at `da00fdc` and constitution 1.2.0. Conversion does not confer approval or establish implementation coverage. The numbered specifications remain the baseline pending owner review.

## Coverage

The 55 numbered documents supply 465 normative clauses and 264 acceptance scenarios. Each capability has a requirement heading, individually identified clauses and its original acceptance IDs. Verification notes describe intended evidence, not test results. Governance adds 12 requirements and 13 scenarios.

| Domain                                                   | Source numbers                               | Clauses | Acceptance scenarios |
| -------------------------------------------------------- | -------------------------------------------- | ------: | -------------------: |
| [admin-portal](specs/admin-portal/spec.md)               | 160, 161, 162, 163                           |      36 |                   20 |
| [api-gateway](specs/api-gateway/spec.md)                 | 200, 220, 265                                |      26 |                   14 |
| [authentication](specs/authentication/spec.md)           | 210                                          |      10 |                    3 |
| [cloud-platform](specs/cloud-platform/spec.md)           | 240, 250                                     |      18 |                    8 |
| [delivery](specs/delivery/spec.md)                       | 010, 020, 030                                |      28 |                   15 |
| [docs-portal](specs/docs-portal/spec.md)                 | 170                                          |       9 |                    4 |
| [feature-flags](specs/feature-flags/spec.md)             | 260, 261                                     |      22 |                   11 |
| [frontend-workspace](specs/frontend-workspace/spec.md)   | 105, 130                                     |      11 |                    6 |
| [repository](specs/repository/spec.md)                   | 100                                          |       6 |                    4 |
| [secure-transport](specs/secure-transport/spec.md)       | 225                                          |       6 |                    3 |
| [service-foundations](specs/service-foundations/spec.md) | 135                                          |       6 |                    3 |
| [service-rpc](specs/service-rpc/spec.md)                 | 230                                          |       9 |                    4 |
| [shared-utilities](specs/shared-utilities/spec.md)       | 120                                          |       8 |                    6 |
| [tenant-settings](specs/tenant-settings/spec.md)         | 262, 263, 264                                |      24 |                   15 |
| [vue-access](specs/vue-access/spec.md)                   | 118, 119, 154                                |      32 |                   15 |
| [vue-actions](specs/vue-actions/spec.md)                 | 140, 141                                     |      16 |                   11 |
| [vue-builders](specs/vue-builders/spec.md)               | 155, 156                                     |      27 |                   17 |
| [vue-forms](specs/vue-forms/spec.md)                     | 142, 143, 144, 145                           |      30 |                   20 |
| [vue-foundations](specs/vue-foundations/spec.md)         | 110, 111, 112, 113, 114, 115, 116, 117       |      71 |                   37 |
| [vue-integration](specs/vue-integration/spec.md)         | 157, 158                                     |      14 |                    9 |
| [vue-navigation](specs/vue-navigation/spec.md)           | 149, 151, 152, 153                           |      28 |                   19 |
| [vue-overlays](specs/vue-overlays/spec.md)               | 146, 147, 148, 150                           |      28 |                   20 |
| [governance](specs/governance/spec.md)                   | Constitution G-1–G-11 and amendment controls |      12 |                   13 |

## Refinement status

The [initial strict run](https://github.com/prismatic-tuna/atlas-monorepo/actions/runs/49346837466) found 55 oversized requirement bodies. The [first refined run](https://github.com/prismatic-tuna/atlas-monorepo/actions/runs/49347681636) passed all 23 domains, validated the change and matched all 729 source identifiers. Counts in the coverage table describe the original conversion. The additional scenarios exercise boundaries and do not represent new source IDs.

Read the local normative rules alongside the concise requirements. The proposed service ownership split, atomic operator audit and isolation of writer credentials need maintainer review. Production startup, degraded permissions and post-deploy verification now have explicit boundaries. The governance change requires an owner and removal condition for temporary dependencies. Permanent CI enforcement and edits to the original draft index and layout are outside this change.

## Original decisions for owner review

1. **Contract ownership (G-6, G-10).** R-135-5 still houses `Atlas.Auth.Contracts` and `Atlas.TenantSettings.Contracts` in transitional building blocks. Name the owning service and migration condition for each published contract. Keep business logic out of the shared packages.
2. **Appearance writes (G-6, G-10).** R-263-1–3 permits versioned operator writes. R-264-6 requires atomic audits for the settings writer. Specify whether the operator path shares the writer or has a distinct bootstrap contract, who authorizes it and what audit record it must leave.
3. **Degraded flags (G-3).** R-260-10 returns public defaults on evaluation failure. Require a negative authorization case proving that a default cannot grant access when identity, membership or a dependency fails. A public display default alone is not an authorization decision.
4. **Authentication startup (G-3, G-5).** AC-210-3 expects production startup to fail. R-250-6 permits it after verified mesh enforcement. The converted negative case assumes missing protection. Confirm that condition and add a positive production-mode case with verified policy before treating both as accepted.
5. **Hosted evidence (G-1, G-5).** AC-240-4 and AC-250-2 describe post-deployment evidence. Keep live verification in the approved deployment and use isolated hosted fixtures for PR acceptance. No shared cluster may be a prerequisite for accepting a patch.
6. **Review discipline (G-8–G-11).** The original index stops at G-8. The template does not explicitly require a simplicity rationale, dependency direction or compatibility evidence. Align the authoring checklist with the constitution before approving new exceptions.

7. **Merge evidence (G-1, G-5).** R-010-6 calls for a required `ci-pass` aggregate gate. GitHub reported no required checks for PR #24 and its quality job failed on 478 formatting issues. Confirm branch rules and restore a passing baseline. Merging the document did not establish compliance.

## Source handling

The draft index supplied status and ordering. The template supplied structure only. Both layout artifacts omit `.agents/`, `.specify/` and `openspec/` from the tree despite R-100-1. Use the numbered rule pending reconciliation. Keep the Markdown tree and HTML editor seed synchronized. No application source was consulted.

Review each capability on its own merits. The conversion preserves requirements, prerequisites, deliverables and acceptance evidence. Original design alternatives and risk discussions remain in the source documents. Run `openspec validate --specs --strict` on GitHub-hosted Actions before adoption.
