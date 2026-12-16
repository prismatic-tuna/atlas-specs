# GKE node identity preflight and ownership handoff

Before approving any cluster or node-pool creation or update, an authorized
IAM administrator must verify the enabled dedicated node account and the
effective, additive project membership in the deployment's `project_id`:

- Role: `roles/container.defaultNodeServiceAccount`
- Member: `serviceAccount:<cluster_name>-gke-nodes@<project_id>.iam.gserviceaccount.com`

If the exact membership is missing, only an authorized IAM administrator may
add it after separate approval. Do not grant it to the deployer, the default
Compute Engine account, or another project, or replace any IAM policy.
Terraform still manages the dedicated account and its repository-scoped
`roles/artifactregistry.reader` membership. Both the temporary default pool
and managed pool reference that same Terraform service account. CI does not
manage or verify the project membership, and does not need standing Project
IAM Admin for it.

## Inventory before retrying

Have authorized operators independently check the actual account in GCP and
the resource addresses and identity in the intended `atlas/gke` backend and
workspace. Use the exact deployment inputs; never infer state from a failed
apply, or publish state, plans, IAM exports, or private values.

- **Account exists and `google_service_account.nodes` tracks it:** Verify the
  role and continue to the membership-state check.
- **Account exists but is untracked or differs from state:** Stop. Separately
  review state reconciliation (import the verified account if appropriate);
  do not create a duplicate or approve an account create on that evidence.
- **Account is confirmed absent and untracked:** Stop. Have the owner separately
  review and approve an account-only provisioning stage before approving any
  cluster or node-pool plan. Re-inventory and verify the project role once the
  account exists. Do not use the full deployment or a targeted bypass to
  create it.
- **Account is absent but tracked, or either check is inconclusive:** Stop
  and reconcile the discrepancy under separate review.

## Check legacy membership state

Terraform 1.13.5 declares `google_project_iam_member.nodes_default` removed
with `destroy = false`. If the exact legacy address is already absent from
state, no migration is needed. A `forget` action when it is present is
intentional and **ineligible for apply** in the normal GKE workflow.

If present, stop and get separate owner approval for a narrowly scoped
state-only handoff by an authorized state operator. The review must establish:

1. The exact backend/workspace, lineage and current state version, and that the
   single legacy entry identifies the verified project, role and member above.
   Confirm the binding is effective before detaching any ownership.
2. A recoverable backend version and an exclusive maintenance window with
   normal Terraform locking and no concurrent writers. Use the reviewed
   handoff configuration; stop on any unexpected address, identity, version
   change, or missing lock.
3. The approved state operation is removal of **only**
   `google_project_iam_member.nodes_default` from Terraform state (`terraform
state rm`), not from IAM. Do not apply a blocked plan, disable the workflow
   guard, or combine the state operation with provisioning. Verify privately
   that only the intended state address was detached and that the exact IAM
   grant remains effective. Escalate a mismatch; do not restore state or change
   IAM by inference.

After the preconditions are met, require a fresh normal plan on the intended
`main` revision. It must not propose any action on the legacy member; review
the full address/action summary, resolve unexpected changes, and keep the
existing `gke-production` approval and fresh-plan checks. This runbook does
not authorize any IAM change, state write, provisioning, or deployment.
