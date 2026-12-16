# R0 · Contract and regression evidence

Gate 5 authorizes work starting with R0. The [approved roadmap](../../to-be/refactoring-roadmap.md) asks for hosted evidence, scenario dispositions, API and entity snapshots and named exception owners. The evidence inventory is complete. Delivery approval for exceptions and the operational decisions below remain open.

## Revisions and evidence

The approved snapshot is `a5450f3765ec9b7ad77e46a852a12a47a42aa769`. Remote main was `823466343cfe30609b81e6307009fae587d8300d` at review, ten commits ahead. The checkout remains on the approved snapshot. The 29 changed paths include CI, infrastructure and three gateway fixture files. No directly cited requirement source or mapped test file changed. Workflow coverage did change.

- [Scenario dispositions](scenario-dispositions.csv) record 27 expected outcomes, a primary test location, responsibility and assessment. Nineteen have a related assertion. Eight have partial coverage in the mapped examples. The original [evidence index](../../as-is/validation/evidence.csv) preserves secondary links. No per-case result is inferred from a successful job.
- [Snapshot](snapshot.csv) records SHA-256 digests for 91 files. It includes all 61 source citations and 30 test mappings after deduplication, entity definition files, protobuf inputs, dependency manifests, the lockfile and accepted documentation. Compare each path with its digest at repository root. Gate 3 documents are workspace artifacts outside the original commit.
- [Gateway OpenAPI](../../as-is/contracts/openapi.yaml) covers 12 gateway methods on ten paths. [RPC contracts](../../as-is/contracts/api.md) cover 17 hosted methods and separate Auth health. [Entity inventory](../../as-is/contracts/entity-inventory.csv) covers 15 production entities. These are the comparison inputs for future changes.

## Hosted CI evidence

| Revision | GitHub Actions evidence | Disposition |
|---|---|---|
| Approved push a5450f3 | [Run 49599902464](https://github.com/prismatic-tuna/atlas-monorepo/actions/runs/49599902464), [quality job](https://github.com/prismatic-tuna/atlas-monorepo/actions/runs/49599902464/job/152740011652) | Quality succeeded including build and npm test. The private HTTP fixture step was PR-only and skipped. Job 152740015714 data-contracts skipped. No run artifacts were listed. |
| Later PR head c46ed1d5fc1dc7cca8922d15a42fc9e9c07c62bb | [Gateway job 153157399747](https://github.com/prismatic-tuna/atlas-monorepo/actions/runs/49718910628/job/153157399747) | Gateway and Release Auth build and database-free step succeeded. Quality and data-contracts skipped. Artifact 16963246688 was listed. This PR result cannot certify either main revision. |
| Observed main push 8234663 | [Run 49720042530](https://github.com/prismatic-tuna/atlas-monorepo/actions/runs/49720042530) | All three CI jobs skipped. Quality was paused at 7afec04. Data-contracts has a false guard. Gateway database-free runs only on PRs. |

GitHub reported CI active, main unprotected, zero applicable branch rules and no required status contexts. These are observations at review time. The README description of disabled CI is incomplete. The later PR script excludes Mongo and failover cases. The feature-flag workflow builds the service without executing its test project. The gateway tenant contract helper is invoked by TrustBoundaryTests.cs, so a gateway Vitest success alone does not prove its execution. Storage redirects denied access to job logs and the PR artifact. Exact pass, failure and skip counts remain unknown.

## Ownership and exceptions

No CODEOWNERS file was present. The collaborator listing identifies @ltuan246 as a repository administrator. Proposed escalation owner for the exceptions below is @ltuan246, subject to confirmation. Administrative access supplies no evidence of acceptance. No message or assignment was sent.

| Exception | Responsibility | Closure evidence |
|---|---|---|
| R0-01 · Paused or optional checks | Delivery | Record which checks must block promotion, who can waive them and whether to resume the paused jobs. Attach hosted results or an explicit scoped waiver. |
| R0-02 · Missing exact examples | See each partial row in the CSV | Match a directly relevant assertion or add a focused example. Capture named hosted outcomes including skipped cases. |
| R0-03 · Unknown Ping consumers | Gateway and RPC maintainers | Confirm external descriptor consumers before any removal. Keep the placeholder until resolved. |
| R0-04 · Standalone utility distribution | Build and utility maintainers | Identify an approved immutable artifact channel and demonstrate an isolated consumer build with a frozen lock. |
| R0-05 · Operational bounds | Identity and tenant operations | Confirm retry capacity, acceptable recovery delay, permission freshness and receipt retention before the relevant persistent changes. |

## Compatibility and specification ownership

The [accepted project](../../as-is/openspec/README.md) owns regression expectations. The [crosswalk](../openspec-reconciliation.md) separates them from target-only obligations. The pending root refinement changes existing capabilities. Modernization introduces four distinct capability names. Keep liveness separate from readiness, retain the 15-second retry cadence and expiry under persistent recovery, and distinguish CLI receipts from settings audit records. No change has been archived.

At both revisions, Ping appears in the descriptor and generated-client wrapper with no tracked invocation of createPingClient. Preserve the descriptor. The gateway pins @atlas/pure-utils 1.0.0. The lock resolves it as a local workspace link. The gateway imports the public branding subpath, which the package exports as JavaScript and declarations. Its preparation also builds that workspace and invokes Buf from the root. A clean standalone install therefore needs both a resolvable artifact and explicit generation inputs. Keep the workspace dependency until proven. The component library and portal package layout remain unchanged.

No workflow dispatch, push, branch policy change, deployment or application test execution occurred during R0. The hosted results above are historical observations.

## Follow-up regression patch

The working branch advanced by fast-forward to 823466343cfe30609b81e6307009fae587d8300d before editing. The snapshot CSV and scenario dispositions above preserve pre-change evidence. Test file hashes are expected to differ after the patch.

| Partial mapping | Added coverage | Hosted job |
|---|---|---|
| FLAGS-001 | Restore a valid override while the kill switch is active and require the safe variant at the current revision. | data-contracts |
| FLAGS-002 | Count staged replacements for a stale edit and require zero calls and a conflict. | data-contracts |
| TENANT-001 | Check a stale migration request leaves version and document unchanged, then queue with the current version. | data-contracts |
| TENANT-002 | Replay both strong and weak validators and check empty 304, ETag and cache policy. | data-contracts |
| TENANT-003 | Invoke the real appearance seed command against the disposable Mongo fixture. Require a new version and changed locale with the logo preserved. | data-contracts |
| TENANT-004 | Insert an existing zero-reference asset and check RPC NotFound plus HTTP 404 and no-store. | data-contracts |
| UI-002 | Resolve readiness and return wait again. Check a single readiness call and forbidden navigation. | quality |
| UI-004 | Compare rejected and fulfilled busy cycles with the same announced start and completion label. | quality |

The patch restores quality on PRs and main pushes and data contracts on PRs. The PR-only database-free gateway job remains. The .NET summary uses the existing nonzero execution and zero-skip checks. These changes do not enable branch protection. The table records proposed executable coverage pending hosted results.

## Hosted verification for [draft PR #52](https://github.com/prismatic-tuna/atlas-monorepo/pull/52)

At 2f04bee, [data contracts](https://github.com/prismatic-tuna/atlas-monorepo/actions/runs/49753806170/job/153271506390) passed, including the .NET zero-skip gate and TLS failover. The database-free gateway and feature-flag build also passed. The [quality job](https://github.com/prismatic-tuna/atlas-monorepo/actions/runs/49753806170/job/153271505746) failed at lint with 20 annotations in six unchanged files. Its fallback ran both affected Vue suites successfully. The ordinary suite was skipped. These are job and step results. Individual case totals were unavailable.
