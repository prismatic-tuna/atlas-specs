# Proposal: reconcile missing GKE deployer bootstrap grants

**Status: proposal only.** This document proposes a narrowly scoped review of
two project-level IAM grants. It changes no Terraform, IAM, workflow, or live
configuration. It is not authorization to grant roles or retry deployment.

## Evidence and limits

Owner-approved apply run `48869057952` passed the state-bucket stage and failed
on `iam.serviceAccounts.create` and `serviceusage.services.list`. Its logs
corroborate the expected deployer and project inputs. A direct project IAM role
filter for the expected deployer returned no rows for either documented
bootstrap role. The owner's Policy Troubleshooter could not access the project.

This supports a gap in direct project bindings for those two documented roles;
it does not establish the full effective policy. Inherited grants, deny
policies, conditional bindings, scope, and other policy effects remain
unverified. The error and filter results are not evidence that any proposed
grant will be sufficient.

## Minimal proposed reconciliation

Subject to incident owner approval and a GCP administrator verifying project
scope, deny policies, conditions, and least-privilege alternatives, consider
adding only these two documented project grants to the exact existing deployer
identity:

- `roles/iam.serviceAccountAdmin`
- `roles/serviceusage.serviceUsageAdmin`

These are powerful roles; assess their breadth and whether narrower permissions
can safely satisfy the bootstrap needs before proceeding. Do not grant Owner,
Editor, or any other role; do not create or trust another identity; do not
store keys; do not change runtime policy. This proposal does not prescribe an
implementation or provide a runnable live mutation.

As read-only drift review, compare other already documented bootstrap grants
with current direct bindings. Report differences for review; do not turn that
comparison into a broad batch of proposed additions.

## Preconditions for any authorized implementation

1. The incident owner explicitly approves the exact grants and scope after an
   administrator reviews effective policy limitations and least-privilege
   alternatives.
2. Confirm current branch protections and required reviewers before changes.
3. Inventory partial resources and state effects from the failed run without
   exposing state, plans, credentials, or IAM member exports.
4. Prepare a fresh reviewed plan after the authorized change; inspect the
   resource change list before any apply. Do not perform a full bootstrap rerun
   or retry from this proposal.
5. Treat acceptance as test-only, not production readiness. Preserve all
   existing approval gates.

No cloud access, settings change, provisioning, workflow dispatch, spend,
apply, or merge is authorized by this document.

## Rollback

If the incident owner authorizes rollback, remove only the bindings newly added
under that authorization, after checking they are still the exact intended
bindings and reviewing impact. Do not remove pre-existing or inherited access,
and do not automatically roll back.
