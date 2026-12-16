# SPEC-240: GKE platform

| Field    | Value                                                                                                                                   |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                   |
| Phase    | Services                                                                                                                                |
| Assumes  | A Google Cloud project with billing; a GitHub repository                                                                                |
| Delivers | `infra/gcp/terraform/` (cluster, network, registry, CI identities), `infra/gcp/bootstrap-ci.sh`, `infra/gcp/gke/manifests/` (workloads) |

## Context

Atlas services run on one GKE Standard cluster in Google Cloud. This spec
defines that platform as code: the Terraform root and its state, the network,
the cluster, the image registry, the identities CI uses to plan and apply,
and the Kubernetes workloads for each service. Encryption and identity
between services are out of scope.

## Goals

- A private, least-privilege cluster created and changed only through
  Terraform.
- CI identities that can plan read-only and apply only after owner approval.
- Kubernetes workloads for each service, hardened by default.

## Out of scope

- The service mesh, certificates and authorisation policies.
- The deploy workflow and its approval gate.
- Image contents.
- Public ingress and TLS for the portal domain.

## Requirements

| ID       | Requirement                                                                                                                                                                                                                                                       |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-240-1  | Infrastructure MUST be Terraform with a GCS state backend, pinned Terraform and provider versions, and no tfvars, state or plans in Git.                                                                                                                          |
| R-240-2  | The cluster MUST be zonal GKE Standard with private nodes, Cloud NAT, Dataplane V2, Workload Identity and a dedicated least-privilege node service account.                                                                                                       |
| R-240-3  | IAM MUST be additive members only; Terraform MUST NOT manage authoritative policies or Google-managed default identities.                                                                                                                                         |
| R-240-4  | Images MUST be stored in one Artifact Registry Docker repository in the cluster's region; nodes MAY only read it.                                                                                                                                                 |
| R-240-5  | CI MUST use two service accounts through Workload Identity Federation bound to the repository ID: a planner (read-only) usable only from environment `gke-plan`, and a deployer usable only from environment `gke-production`. No service account keys MAY exist. |
| R-240-6  | `bootstrap-ci.sh` MUST bind the CI identities only after verifying that GitHub environments `gke-plan` and `gke-production` exist and allow only branch `main`, and that `gke-production` has a required reviewer; it MUST stop otherwise.                        |
| R-240-7  | Each service MUST run as a Deployment with its own Kubernetes service account, `runAsNonRoot`, read-only root file system, all capabilities dropped, `seccompProfile: RuntimeDefault`, resource requests and limits, and readiness on `/healthz`.                 |
| R-240-8  | Workload manifests MUST reference images by digest only; the deploy fills in digests and never a tag.                                                                                                                                                             |
| R-240-9  | The application namespace MUST meet Pod Security level `baseline` and be labelled to enforce it.                                                                                                                                                                  |
| R-240-10 | A budget alert MUST exist on the project before the first apply.                                                                                                                                                                                                  |

## Design

```
infra/gcp/
├── bootstrap-ci.sh
├── terraform/
│   ├── versions.tf  backend.tf  variables.tf  outputs.tf
│   └── network.tf  cluster.tf  registry.tf  ci-identity.tf  apis.tf
└── gke/manifests/
    ├── namespace.yaml
    ├── api-gateway.yaml
    └── auth-service.yaml
```

> **D-240-1** Zonal GKE Standard. _Reason:_ the lowest cost that still
> supports the mesh CNI plugin and private nodes; a regional cluster is a
> later availability change.

> **D-240-2** Workload Identity Federation instead of keys. _Reason:_ no
> long-lived credential exists to leak; access is tied to the repository and
> the approved environment.

## Acceptance criteria

| ID       | Check                                                                                                    | How it runs                                                  |
| -------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| AC-240-1 | `terraform fmt -check` and `terraform validate` pass without cloud credentials                           | in `infra/gcp/terraform/`                                    |
| AC-240-2 | A policy check confirms no `google_*_iam_policy` or `*_iam_binding` resource exists, only `*_iam_member` | IAM check script                                             |
| AC-240-3 | `kubeconform` passes and a policy check confirms every Deployment meets R-240-7 and uses an image digest | in `infra/gcp/gke/manifests/`                                |
| AC-240-4 | After an approved apply, the cluster has private nodes and Workload Identity enabled                     | read-only `gcloud container clusters describe` in the deploy |

## Risks

| Risk                                   | Mitigation                                                                |
| -------------------------------------- | ------------------------------------------------------------------------- |
| Cost                                   | Zonal cluster, one node pool, budget alert (R-240-10).                    |
| A broad identity is granted by mistake | Additive members only (R-240-3), bound to one environment each (R-240-5). |
