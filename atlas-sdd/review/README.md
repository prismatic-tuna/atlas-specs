# Consolidation review

**Verdict: the draft preserves the numbered inventory. Full behavioral equivalence remains unverified.** The earlier consolidation used OpenSpec as its backbone. Several operational procedures, design rationales, review findings and UI examples existed only outside that backbone. This review makes them discoverable and identifies the decisions that still need evidence.

Use the [system views](../plan.md#boundaries) to understand Atlas. Use this page to challenge the draft. The comparison starts at the [840-file documentation snapshot](https://github.com/prismatic-tuna/atlas-specs/tree/f1012942581b86bbce4704dfa8528166e99abad8). It cannot establish that the original import captured every file in the live application repository.

## Three ways to inspect the reduction

| Review question | Record | How to use it |
| --- | --- | --- |
| Where did a file go? | [Source inventory](sources.csv) | Search by original path. The pinned link and Git blob identify the original bytes. The destination is the first place to check coverage. |
| What changed in the numbered requirements? | [Side-by-side differences](differences.csv) | Compare the original numbered text, earlier OpenSpec and current draft. Review the entire owning section for conditions, exclusions and negative cases. |
| Why was a choice made? | [133 decision records](decisions.csv) | Search by decision ID or capability. Historical rationale includes rejected alternatives. It does not authorize adoption. |

All three files are review records. Only the [capabilities](../README.md#capability-index) define the target. Evidence and comparison files should never become a second set of requirements.

### What was checked

| Check | Result at this review | Limit |
| --- | --- | --- |
| Source inventory | 840 unique paths matched to Git blobs. Four byte-identical files and one OpenAPI file with documentation references updated. | Most sources were condensed or retained in history. A destination alone makes no claim that every statement survived. |
| Numbered rules | All 464 original IDs have definitions. 441 match the numbered wording after normalization. 23 differ. Against earlier target OpenSpec, 20 differ. | Differences include deliberate changes, new exceptions and terminology. Matching words can still inherit a different scope. |
| Numbered acceptance | All 263 original case IDs have scenarios. 24 rows need comparison across the three versions, including seven changed OpenSpec scenario bodies. | A more specific example can narrow a broad obligation. Review the original outcome and verification column before closing it. |
| Current-state examples | All 27 requirement statements and their Given/When/Then bodies match the earlier static baseline. | A static trace to a test is distinct from a passing run. See [test locations and limitations](../evidence.md). |
| New scope | 25 additional numbered rules, including 14 reconstructed for group 215. The draft also incorporates nine modernization scenarios. | The deployment pointer is broken in the source. Its reconstruction requires platform review. New lifecycle scenarios lack live results. |
| Design and examples | Extracted the 133 numbered decision blocks. All 64 visual references have source links. | Screenshots, integration guides, implementation recipes and research are historical inputs. Their detailed semantics were not all compared. |

The inventory includes 55 valid feature pointers, one missing destination, 306 feature planning records and 127 feature contract notes. This is why 840 files do not represent 840 independent specifications. The remaining material includes original and revised specs, reports, data and diagrams. A row marked **review** identifies a review queue. **Archive** retains the original in Git. **Proposal only** identifies unapproved alternatives. **Retirement review** requires a consumer check. Never infer obsolescence from omission.

### How the comparison works

1. In the repository root, run `git ls-tree -r f101294` and compare the path and blob ID with the inventory. Recover an individual input without restoring the previous layout, for example `git show f101294:docs/mtls-spec-status.md`.
2. For each numbered Markdown table in the old `specs/`, pair each R row with the bullet of the same ID and each AC row with the scenario of that ID. Normalize escaped table pipes and collapse whitespace. For AC outcome and verification comparisons ignore case and a final period. Compare the original OpenSpec scenario body separately including WHEN, THEN and verification, excluding the heading. Include a difference if either test differs.
3. For compatibility, pair the old `docs/as-is/openspec/specs/` REQ statements and scenario bodies by ID. For rationale, extract the numbered D block through the last consecutive quoted line. Follow its source link for surrounding exceptions.
4. Run the [structural checks](../README.md#verification). For each changed behavior, identify callers, compare the historical happy path and rejection paths, and attach tests to the relevant [backlog item](../implementation.md). Record any intentional break, accepted exception or still-open gap in the change review. Refresh the comparison when the baseline changes.

## Worked review · workload trust

The former boundary diagram stopped at service calls. It omitted the two sidecars, certificate issuance path, trust distribution and controls for long-lived connections. The short platform spec mentioned mTLS and CAS but a smoke test could not establish the standing acceptance gates.

| Original evidence at the pinned snapshot | What must survive | Destination or remaining decision |
| --- | --- | --- |
| [mTLS requirements R1–R6 and N1–N4](https://github.com/prismatic-tuna/atlas-specs/blob/f1012942581b86bbce4704dfa8528166e99abad8/docs/mtls-spec-status.md#L42) | Workload authentication, rotation, exact method grants, application checks, fail-closed behavior, trust overlap, connection age, alerts, redaction and budget | [Trust paths](../plan.md#2-workload-trust-and-certificate-issuance) and [standing gates](../openspec/specs/cloud-platform/spec.md#standing-acceptance). Time limits, on-call owners and budget need approval. |
| [Private workload guide](https://github.com/prismatic-tuna/atlas-specs/blob/f1012942581b86bbce4704dfa8528166e99abad8/infra/gke/README.md) | Development pair, no public exposure, no reader, Auth loopback-only health | R-240-7 now distinguishes gateway readiness from local liveness. Approve an Auth readiness mechanism before production. |
| [Mesh check contract](https://github.com/prismatic-tuna/atlas-specs/blob/f1012942581b86bbce4704dfa8528166e99abad8/.specify/features/250-mtls/contracts/mesh-check-cli.md) | Eight core outcomes plus CA disablement, bundle, namespace and injection checks | AC-250-2 and AC-MESH-ENROLL. GetJwks success, method or principal denial, missing JWT and plaintext refusal are different assertions. |
| [Standing procedure](https://github.com/prismatic-tuna/atlas-specs/blob/f1012942581b86bbce4704dfa8528166e99abad8/infra/atlas-terraform/docs/gke-cas-mtls-acceptance.md) and [synthetic validator](https://github.com/prismatic-tuna/atlas-specs/blob/f1012942581b86bbce4704dfa8528166e99abad8/scripts/g4-g6-offline/README.md) | G1–G10 require scoped observations, including two connection cohorts | All standing gates were unrun in the supplied report. Model conformance and the smoke run do not close them. |
| [Issuer migration](https://github.com/prismatic-tuna/atlas-specs/blob/f1012942581b86bbce4704dfa8528166e99abad8/infra/atlas-terraform/docs/cas-issuer-migration.md) and [serving certificate proposal](https://github.com/prismatic-tuna/atlas-specs/blob/f1012942581b86bbce4704dfa8528166e99abad8/infra/atlas-terraform/docs/gke-control-plane-renewal.md) | Separate identity changes, workload lifetime and control-plane renewal | B29 must retain rollback and distinguish modeled rates from measured issuance. Direct federation remains a proposal. |
| [Disposable target decision](https://github.com/prismatic-tuna/atlas-specs/blob/f1012942581b86bbce4704dfa8528166e99abad8/infra/atlas-terraform/proposals/atlas12-first-window/decision.md) | A possible separate fixture was explicitly no-go for a live window | No transfer of fixture evidence or approval to the standing cluster. |

## Historical findings

The inventory records **174 HIGH and 5 CRITICAL rows** from the 51 feature analysis tables. These counts reflect labels in the older plans. They may overlap, refer to removed tasks or have been resolved later. Filter the historical analysis column for IDs and source line numbers. These are not counts of confirmed defects.

| Critical source finding | Draft treatment | Accountable review |
| --- | --- | --- |
| 152 D1 · Navigation plan relied on cross-spec instructions | Put sequencing in the implementation map. Keep individual UI contracts standalone. | B19 · UI reviews navigation prerequisites. |
| 225 C1 · Wire and error ownership conflicted | Gateway owns the public wire contract. The portable client owns its typed API and must interoperate with the gateway. | B06 and B10 · Test real client serialization, error mapping and unknown-key behavior. |
| 240 C1 · Bootstrapping could mutate resources outside approval | No implicit exception to the live-change gate. | B29 · Platform identifies an approved bootstrap authority and protected execution path. |
| 240 C2 · Two roots could claim the same Terraform state | One state writer during migration. | B29 · Confirm backend ownership, lock, rollback and reviewed plan before moving any root. |
| 265 I1 · Routes treated as new despite existing implementations | Prove existing behavior in the current application root before moving it. | B14 and B28 · Compare routes and tests on the selected application revision. |

**Additional mesh blockers from [250 H1–H4](https://github.com/prismatic-tuna/atlas-specs/blob/f1012942581b86bbce4704dfa8528166e99abad8/.specify/features/250-mtls/analysis.md).** An unchanged deployment may lack injection. Forwarded identity metadata alone cannot establish a trusted peer. The proposed loopback transport needs explicit gateway production support. Run denial tests in isolation. B29 and B30 must resolve these before any production recommendation.

## Remaining review by owner

- **Identity and gateway, B09–B11, B20–B21.** Compare login cleanup after membership failure, interrupted rotation, expiry, logout and recovery across stores. Verify throttle grouping when the peer is a gateway or proxy. Review the public-logo exception, empty-session behavior and structured error migration.
- **Data and tenant operations, B07, B13–B14, B23–B24.** Reconcile the historical adoption ledger, plan authority, migration locks, index permissions and restore rehearsal. Validate media normalization, operator permissions and receipt retention. The condensed rules cannot replace a reviewed operating procedure.
- **Client and UI, B06, B12, B16–B19, B22, B25.** Verify the request error vocabulary against consumers, including partial GraphQL. Compare each affected component with its guide, visual states, input semantics, keyboard behavior and browser stories. Confirm package budgets against the current build.
- **Delivery and platform, B01–B08, B26–B30.** Triage each flagged row against the selected revision. Require an owner, disposition, evidence and retest trigger before relying on a disputed behavior. Explicitly review the dedicated node identity grant, state ownership, issuer authority and recovery plan.

A reviewer can accept a scoped capability once the relevant differences, findings and contract tests have dispositions. Leave the rest marked pending. This review does not certify the application or authorize any deployment.
