# Spec Delta

## MODIFIED Requirements

### Requirement: GKE platform

The platform MUST provision private GKE nodes with workload identity and grant access through additive members only. PR checks MUST use isolated hosted fixtures. Cluster observations are post-approval deployment evidence only.

The local rules R-240-1 through R-240-10 apply.

#### Scenario: AC-240-1 — Terraform runs without credentials

- **WHEN** Terraform runs without credentials
- **THEN** `terraform fmt -check` and `terraform validate` pass without cloud credentials.

_Verification_ — in `infra/gcp/terraform/`

#### Scenario: AC-240-2 — An IAM grant is proposed

- **WHEN** an IAM grant is proposed
- **THEN** A policy check confirms no `google_*_iam_policy` or `*_iam_binding` resource exists, only `*_iam_member`.

_Verification_ — IAM check script

#### Scenario: AC-240-3 — Workload manifests are validated

- **WHEN** workload manifests are validated
- **THEN** `kubeconform` passes and a policy check confirms every Deployment meets R-240-7 and uses an image digest.

_Verification_ — in `infra/gcp/gke/manifests/`

#### Scenario: AC-240-4 — An approved apply completes

- **WHEN** an approved apply completes
- **THEN** After an approved apply, the cluster has private nodes and Workload Identity enabled.

_Verification_ — read-only `gcloud container clusters describe` in the deploy

#### Scenario: Role replacement

- **WHEN** a Terraform plan grants the correct principal through an authoritative role binding
- **THEN** policy review rejects the binding before apply.

### Requirement: Service-to-service mTLS

Production workloads MUST enforce authenticated encryption and deny unlisted identities and methods before serving requests. PR evidence MUST use isolated hosted fixtures. Live verification belongs only to the approved deployment.

The local rules R-250-1 through R-250-8 apply.

#### Scenario: AC-250-1 — Mesh policies are rendered

- **WHEN** mesh policies are rendered
- **THEN** Mesh and policy manifests validate.

_Verification_ — `kubeconform` and `istioctl analyze` on `infra/gcp/gke/mesh/`

#### Scenario: AC-250-2 — An approved deployment verifies the mesh

- **WHEN** an approved deployment verifies the mesh
- **THEN** All eight checks in R-250-7 pass after a deploy.

_Verification_ — `infra/gcp/gke/verify.sh`

#### Scenario: AC-250-3 — Application pods start

- **WHEN** application pods start
- **THEN** Pods in the application namespace have no `istio-init` container.

_Verification_ — `verify.sh`

#### Scenario: AC-250-4 — A test policy excludes the gateway

- **WHEN** a test policy excludes the gateway
- **THEN** Removing the gateway from the AuthService policy makes the allowed-RPC check fail.

_Verification_ — negative run of `verify.sh` against a test policy

#### Scenario: Correct identity and wrong method

- **WHEN** the gateway identity requests an unlisted RPC over a valid encrypted connection
- **THEN** authorization rejects the method despite the valid certificate.
