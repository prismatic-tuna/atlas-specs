# ATLAS-12 fixture lifecycle: synthetic review only

The [first-window decision sheet](decision.md) still says **no-go**. This
fixture-specific guard checks synthetic action summaries, reconciliations and
authorization bindings. It does not take input files or credentials, read
real plans, generate manifests, or run any operation. Its successful verdict
is `SYNTHETIC_MATCH`, always with `liveReady=false` and live runtime evidence
`UNMEASURED`. The one-node option is the only modeled capacity scenario.

## What the guard checks

- **Precreate:** exact target and namespace scope; authoritative synthetic
  coverage and absence of every candidate name; standing baseline; distinct
  operator and backup; bounded clock, traffic, and teardown reserve; upper
  costs for issuance and replacements, node/storage, logs/egress, and
  teardown. A separate synthetic cleanup rehearsal receipt binds the
  contract, bounds, full resource catalogue, exact retirement targets, and
  requirement for observed IDs. An empty list or an inaccessible inventory
  is not evidence of absence.
- **Capacity create:** one create at
  `google_container_node_pool.atlas12_g1_g3[0]`. No change to other Terraform
  addresses. Reconcile the pool identity, separate state-address record,
  instance group, instance, boot disk and Kubernetes Node. A created record
  must bind both to the current creation receipt and to its expected
  ancestry. A name match alone is not ownership.
- **Fixture create:** zero changes to Terraform; exactly the 28 direct
  fixture objects from the contract, with namespace and isolation policies
  before any workload. Bind the projected create specs to the reviewed
  contract. Reconcile the prior capacity identities and all fixture IDs,
  including ReplicaSets, Pods, EndpointSlices, the default KSA and the two
  expected controller ConfigMaps. Generated names in this model are
  synthetic; real discovery and proof of ownership are not implemented.
- **Fixture retire:** require inventory-bound logical retirement evidence
  before accepting an exact delete list for the 27 explicit namespaced
  objects. Check traffic and writers have stopped, the owned tenant,
  assignment and session are absent, stale authorization is denied and the
  family is unusable, account/device dispositions are recorded, the control
  is unchanged and credential/leaf tails are accounted for. Reconcile object
  and generated child name/UID absence before allowing namespace retirement.
  An unaccounted child blocks the next phase.
- **Namespace retire:** require a fresh, independently bound synthetic
  approval for the exact namespace UID. The prior observation may contain
  only the namespace and its three known generated platform objects, in
  addition to capacity. Reconcile absence of the namespace and all three;
  never use an unexamined namespace deletion to clean up workloads.
- **Capacity retire:** only after fixture and namespace absence, the sole
  Terraform delta may be delete at the original node-pool address with its
  original immutable identity. Verify exact name and UID absence across
  the entire ledger, including Terraform state and provider boot disk. A
  delete request, changed identity, pending release or expired observation
  is not closeout.

Each phase needs its own synthetic owner approval receipt bound to the
contract, rehearsal, bounds, exact actions and preceding observation. A
creation receipt cannot authorize retirement. The modeled release path
fails closed on an extra address/action, replacement, same-address spec
change, malformed or reused receipt, unresolved inventory, shared drift,
wrong ancestor, or missing UID absence. No observation is `UNMEASURED`;
an observed contradiction or unsafe request is `BLOCKED`. The result shows
only the matched prefix; it never advances through a partial or unknown
phase. No automatic retry, rollback or escalation to a broader delete.

## Live path is still blocked

`GKE deploy` with owner-approved `gke-production` is the mandatory boundary
for any future GCP write. The [fixture routes](../../docs/sync-workflow.md#atlas-12-fixture-operations-are-disabled)
accept explicit manual create and retire selections for denial only; they
cannot run the standing planner, request protected approval, or write. A
preflight verifies no live evidence and always denies before any credential
step. Separate, currently unreachable protected jobs are reserved for each
operation, and both deny even if reached.

The standing rollout mutates standing mesh/apps even with zero Terraform
changes; GetMe operations reject a nonempty Terraform plan. Neither is a
fixture lifecycle. The standing Terraform action guard rejects **every
delete**, including exactly the temporary pool retirement above. The
standing job steps, permissions, environment protection, trust and trigger
types are unchanged. Fixture requests do not share standing workflow concurrency.

Before any live create could be proposed, a separately authorized design
must supply a fixture-only create **and** scoped retirement within the same
protected boundary, while keeping the standing workflow's delete guard
intact. The first enabling dependency is a trusted planner/verifier: project
and target identity from authoritative sources, exact reviewed action and
spec bindings to a fresh source/target/inventory snapshot, and independently
authenticated owner approval for each operation at that boundary. It must
revalidate immediately before any write, not accept a dispatch user's
receipt, digest or assertion. The provider must also supply non-reusable
generation IDs and a race-safe exact deletion precondition; a Terraform
address or a reused pool name is insufficient. No bypass may substitute for
these missing guarantees.

Enabling either route also requires genuine ownership and ancestry
receipts, a complete inventory after partial failure, mutual exclusion on
the relevant target, exact namespace and UID barriers, bounded cleanup and
verified provider/state/disk absence, and standing preservation. Creation
stays blocked until that independently protected retirement path and its
fixture-only deletion policy are approved and proven. An owner emergency
exception is not the design for routine fixture retirement.

Only the existing credential-free Terraform PR validation job calls this
guard, using repository-defined synthetic cases. No real state, plan,
authority receipt, billing, workload or cluster evidence was used.
