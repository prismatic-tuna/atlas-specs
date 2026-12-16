# Proposal: recover the GKE deployer after partial apply

**Status: proposal only.** This document records a recovery path for review; it
does not authorize or perform an IAM change, a Terraform operation, or a retry.
It changes no Terraform, application code, workflow, GitHub setting, or live
configuration.

## Evidence and limits

The owner-reported failed run `48872276591` was denied while attempting
`compute.networks.create`, `privateca.caPools.create`, and
`artifactregistry.repositories.create`, and while reading project IAM. The
later run `48950733692` passed plan and failed apply with verified
`container.clusters.create` and `compute.firewalls.create` 403 denials. Its
mesh and mTLS checks were skipped. The owner reports a targeted direct project
policy query returned no rows for `roles/container.admin` and
`roles/compute.securityAdmin` on the intended deployer.

These are observations, not a complete effective-policy evaluation. The
missing direct bindings do not establish whether permissions are inherited,
conditioned, denied, or available through another grant. The run's error names
are not sufficient to infer exact missing IAM permission strings or to prove
that any role below is sufficient. The direct-policy query establishes only
that the queried roles were absent as direct bindings; it does not establish
an effective permission gap or rule out other access paths.

## Resource-creation permissions: reconcile narrowly

The Terraform GKE root declares a GKE cluster and a Compute firewall rule.
The bootstrap script documents `roles/container.admin` and
`roles/compute.securityAdmin` for the deployer. The verified create denials and
the direct-policy query make these documented grants candidates for an
authorized admin to investigate. This is not evidence that either whole role
is the minimum sufficient scope, or that these are the only permissions still
needed.

Before proposing any binding change, an authorized project administrator
should reconcile the two verified denials against the exact Terraform targets,
required permissions, applicable resource/project scopes, effective policy
(including inheritance, conditions, and deny policies), and the deployer's
existing access. Consider only the minimum necessary, bounded reconciliation
for an authorized administrator to review. Prefer narrower additive
permissions/scopes where they can support the provider operations; do not
assume the documented project roles are necessary or sufficient. Do not infer
or publish exact permission strings from error names alone.

As a separate read-only prerequisite check, compare documented bootstrap
requirements against current configuration and available evidence. Other
potential blockers include required API enablement, state-bucket access,
Workload Identity Federation trust and repository/environment claims, service
account use/creation, billing and organization policy, the `gke-production`
approval gate, and preflight node identity setup. The config and runbook
document these requirements, but this failure report does not show that they
failed. Do not add grants for them to this proposal without specific failure
evidence and separate least-privilege review.

Any exact IAM membership change that survives that review is a separate
proposal and owner decision. Prefer an authorized administrator making that
specific change outside CI, reconciled with the additive Terraform ownership
model, rather than giving the CI deployer broad permanent authority to grant
project IAM. No direct binding edit, role grant, or command to mutate live IAM
is included here.

## Project IAM read/update is a separate high-risk decision

The project-IAM read denial is distinct from the resource-creation failures.
The bootstrap currently documents `roles/resourcemanager.projectIamAdmin` for
the deployer, a highly privileged project-level grant that can change access.
Do not treat the read failure as proof that the deployer must receive that
role, nor bundle it with network, CAS, or registry access. First identify the
specific Terraform operation, why project IAM access is needed, and whether
that operation can be removed, scoped to a resource, or handled by an
authorized administrator. Any proposed CI project-IAM write authority needs
its own explicit security review and owner approval. The preferred default is
to keep project IAM administration out of permanent CI access.

## Partial apply and existing guardrails

Before any authorized recovery, an operator must inventory partial resources
and Terraform state effects from the failed run without exposing state,
plans, credentials, or IAM member exports. Do not assume the failure was
atomic or that a rerun is safe. Resolve drift and ownership deliberately;
never import, delete, recreate, or change ownership of resources by inference.

Existing deployment controls remain in force: the workflow is plan-only by
default, the production environment requires owner approval, and the workflow
checks a reviewed plan summary and allowed action policy before applying.
Those controls are not permission to approve a deployment or bypass a failed
check. A proposal or merged documentation PR is not deployment approval.

After any separately authorized access or drift change, require a fresh
successful plan from the intended `main` revision. Review the exact resource
address/action change list, investigate every unexpected create, update,
delete, or replacement, and obtain the existing owner approval for that exact
run before any apply. If the plan changes, fails, or is no longer current,
stop and review a newly generated plan; never rely on an earlier plan or
approve a stale summary. This documentation does not dispatch or authorize a
workflow run.

Treat any eventual deployment as acceptance work, not production readiness;
existing GKE/CAS acceptance gates remain required.

No cloud access, settings change, provisioning, workflow dispatch, spend,
apply, rollback, or merge is authorized by this proposal.
