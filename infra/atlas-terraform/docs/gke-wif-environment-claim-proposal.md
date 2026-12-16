# Proposal: map the GitHub environment claim for GKE federation

**Status: proposal only.** This document does not change Terraform, IAM, GitHub
configuration, or live infrastructure. Any implementation requires review and
the existing deployment gates.

## Observed mismatch

The failed plan run (workflow run `48836708015`) received nonempty project and
planner inputs but failed at `iam.serviceAccounts.getAccessToken`, before
reading the Terraform state bucket. The owner verified that the planner service
account exists and is enabled, and that its Workload Identity User grant is the
expected principal set scoped to `attribute.environment/gke-plan`.

The active GitHub Workload Identity provider is already restricted to the
connected repository. Its current attribute mapping includes `actor`,
`repository`, and `subject`, but omits `attribute.environment`. The bootstrap
source already maps `assertion.environment` and uses per-environment service
account grants. Consequently the environment-scoped planner principal cannot
match the active provider's mapped attributes during service-account
impersonation. This is consistent with the observed token-creation failure;
it is not evidence of a bucket-read failure.

## Minimal proposed reconciliation

In a separately reviewed infrastructure change, add exactly this mapping to
the existing provider while preserving its existing mappings and repository
restriction:

```hcl
"attribute.environment" = "assertion.environment"
```

Do not broaden provider trust, change service-account grants, make IAM
authoritative, or alter GitHub environments or approvals as part of this
proposal. Preserve the existing per-environment service-account bindings and
the `gke-production` deployment approval gate.

## Validation and rollout gates

Before any live change or automatic plan trigger, the owner must verify the
deployment protection and confirm that `gke-production` still requires the
intended approval. Mapping the environment claim could also make the existing
deployer binding effective for a job presenting the deploy environment claim;
that effect and the deployer's scope must be explicitly reviewed first.

If implementation is separately authorized, validate on GitHub-hosted Actions
with the Terraform validation workflow, inspect the reviewed plan's resource
change list, and confirm the provider mapping is additive and no trust,
bindings, or approval controls changed. After the owner-reviewed deployment,
verify planner impersonation and state-bucket read using the approved `gke-plan`
environment. Do not dispatch or rerun a workflow merely to test this proposal.

## Execution path and rollback

The ordinary GKE deploy path authenticates through this provider before it can
plan or apply Terraform. Because that authentication is currently failing, it
cannot be assumed capable of applying a provider fix. The documented bootstrap
is the only existing setup path described here; the repository's infrastructure
instructions separately reserve emergency live changes to the incident owner.
The owner must establish a policy-compliant execution path and authority before
any live change. Do not improvise an ad hoc credential, identity, or bypass.

Rollback is also an owner-reviewed gate: prepare and review the exact
provider-mapping reversal, verify its impact on both planner and deployer
bindings, and use only the separately approved execution path. Do not
automatically revert or remove mappings or grants.
