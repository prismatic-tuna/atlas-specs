# Data model: GKE platform

The entities are cloud resources and GitHub settings. Each entry gives who
owns it (`TF` = `infra/gcp/terraform/`, `BOOT` = `bootstrap-ci.sh`,
`OWNER` = created by hand by the owner, `VERIFY` = only read and checked).
Decisions are in [research.md](research.md).

## Terraform root

| Field     | Value                                                  | Rule                                  |
| --------- | ------------------------------------------------------ | ------------------------------------- |
| Terraform | `= 1.13.5`                                             | exact pin (R-240-1)                   |
| Provider  | `hashicorp/google = 6.50.0`, lockfile committed        | exact pin (G-7)                       |
| Backend   | GCS, bucket from `-backend-config`, prefix `atlas/gke` | no state, plan or tfvars in Git (G-2) |

## State bucket — BOOT

| Field    | Value                                                                                              |
| -------- | -------------------------------------------------------------------------------------------------- |
| Name     | `<project>-atlas-tfstate`                                                                          |
| Location | `var.region`                                                                                       |
| Settings | versioning on, uniform bucket-level access, public access prevention enforced                      |
| Members  | planner `objectViewer`, deployer `objectAdmin` (additive)                                          |
| Seed     | an empty `atlas/gke/default.tfstate`, written once if absent, because the planner cannot create it |

## Project services — TF (`apis.tf`)

`compute`, `container`, `artifactregistry`, `iam`, `iamcredentials`, `sts`,
`cloudresourcemanager` (`*.googleapis.com`), all with `disable_on_destroy = false`.
BOOT also enables `serviceusage`, `storage`, `iam`, `iamcredentials`, `sts`,
`cloudresourcemanager` and `billingbudgets` before Terraform can run.

## Network — TF (`network.tf`)

| Entity      | Address                           | Key fields                                                                              |
| ----------- | --------------------------------- | --------------------------------------------------------------------------------------- |
| VPC         | `google_compute_network.gke`      | `<cluster>-gke`, custom subnets, REGIONAL routing                                       |
| Node subnet | `google_compute_subnetwork.nodes` | `10.10.0.0/20`; `pods` `10.16.0.0/14`; `services` `10.32.0.0/20`; Private Google Access |
| Router      | `google_compute_router.nat`       | `<cluster>-gke-nat`                                                                     |
| NAT         | `google_compute_router_nat.nat`   | AUTO_ONLY IPs, only the node subnet, ERRORS_ONLY logs                                   |

Validation: the ranges must not overlap each other or `172.16.0.0/28`.

## Node identity — TF (`cluster.tf`, `registry.tf`)

| Entity          | Address                                                     | Rule                                                           |
| --------------- | ----------------------------------------------------------- | -------------------------------------------------------------- |
| Service account | `google_service_account.nodes`                              | `<cluster>-gke-nodes`                                          |
| Project member  | `google_project_iam_member.nodes_default`                   | `roles/container.defaultNodeServiceAccount` only               |
| Registry member | `google_artifact_registry_repository_iam_member.nodes_pull` | `roles/artifactregistry.reader` on `atlas-repo` only (R-240-4) |

## Cluster — TF (`cluster.tf`)

| Field               | Value                                                      | Requirement       |
| ------------------- | ---------------------------------------------------------- | ----------------- |
| Address             | `google_container_cluster.atlas`                           |                   |
| Location            | `var.zone` (zonal)                                         | R-240-2, D-240-1  |
| Private nodes       | `enable_private_nodes = true`, master CIDR `172.16.0.0/28` | R-240-2, AC-240-3 |
| Datapath            | `ADVANCED_DATAPATH`                                        | R-240-2           |
| Workload Identity   | `<project>.svc.id.goog`, `GKE_METADATA`                    | R-240-2, AC-240-3 |
| Deletion protection | `var.deletion_protection`, default `true`                  |                   |

**Node pool** `google_container_node_pool.default` is the only pool. It runs
as the node account, with auto-repair and auto-upgrade, shielded nodes and a
fixed `node_count`.

## Registry — TF (`registry.tf`)

`google_artifact_registry_repository.atlas`: id `atlas-repo`, `DOCKER`,
location `var.region` (the cluster's region, R-240-4). There is exactly one.

## CI identity — BOOT creates, TF adopts (`ci-identity.tf`)

| Entity               | Address                                                          | Key fields                                                                                                                                                            |
| -------------------- | ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| WIF pool             | `google_iam_workload_identity_pool.github`                       | id `github`                                                                                                                                                           |
| OIDC provider        | `google_iam_workload_identity_pool_provider.github`              | condition `assertion.repository_id == '<var.github_repository_id>'`; mapping in [research R-6](research.md#r-6-ci-identities-and-the-bootstrap-split-r-240-5-r-240-6) |
| Planner              | `google_service_account.planner`                                 | `atlas-planner`; read-only roles                                                                                                                                      |
| Deployer             | `google_service_account.deployer`                                | `atlas-deployer`; apply roles                                                                                                                                         |
| Role members         | `google_project_iam_member.planner[role]`, `.deployer[role]`     | additive members (R-240-3)                                                                                                                                            |
| Environment bindings | `google_service_account_iam_member.planner_wif`, `.deployer_wif` | `roles/iam.workloadIdentityUser` → `…/attribute.repo_env/<repo_id>:gke-plan` or `:gke-production`                                                                     |

**Lifecycle of one CI identity**

```text
absent ──BOOT create──▶ created, unbound ──BOOT verify envs ✔ + bind──▶ bound
   bound ──first approved apply (import)──▶ managed by TF
   created, unbound ──verify ✘──▶ stays unbound (script exits 1)
```

Rules:

- No service-account key ever exists (R-240-5).
- A binding names exactly one environment.
- The planner never has a write role.

## GitHub environment — VERIFY (owner-created)

| Field                       | Required value                                            |
| --------------------------- | --------------------------------------------------------- |
| Names                       | `gke-plan`, `gke-production`                              |
| `deployment_branch_policy`  | `protected_branches=false`, `custom_branch_policies=true` |
| Branch policies             | exactly `[{name: "main", type: "branch"}]`                |
| `gke-production` protection | `required_reviewers` with ≥ 1 reviewer                    |

## Budget — OWNER, VERIFY

The budget lives on billing account `ATLAS_BILLING_ACCOUNT`. Its
`budgetFilter.projects` must include `projects/<project number>`, with at
least one threshold rule. It must exist before the bootstrap binds anything
(R-240-7).

## Tool pin — `tools.env`

One entry per tool (`SHELLCHECK`, `JQ`, `CLOUD_SDK`), each with a `_VERSION`
(exact, no ranges) and a `_SHA256` (64 lowercase hex characters). See
[contracts/tools-env.md](contracts/tools-env.md).
