# Contract: Terraform root `infra/gcp/terraform/`

Consumers: the deploy workflow (plan and apply), offline validation, and
whatever deploys workloads and reads the outputs.

## Backend and init

```bash
terraform init -backend-config="bucket=<project>-atlas-tfstate"   # deploy
terraform init -backend=false -lockfile=readonly                   # offline validation
```

The prefix is fixed at `atlas/gke` in `backend.tf`.

## Inputs

All inputs are supplied outside Git, as workflow variables or `TF_VAR_*`.
There is no tfvars file in Git.

| Variable                     | Type        | Default             | Validation                           |
| ---------------------------- | ----------- | ------------------- | ------------------------------------ |
| `project_id`                 | string      | **required**        | `^[a-z][a-z0-9-]{4,28}[a-z0-9]$`     |
| `github_repository_id`       | string      | **required**        | `^[0-9]+$` (immutable repository ID) |
| `region`                     | string      | `asia-southeast1`   |                                      |
| `zone`                       | string      | `asia-southeast1-a` | starts with `"<region>-"`            |
| `cluster_name`               | string      | `atlas`             |                                      |
| `master_authorized_networks` | map(string) | `{}`                | each a CIDR, never `0.0.0.0/0`       |
| `node_count`                 | number      | `2`                 | ≥ 1                                  |
| `machine_type`               | string      | `e2-standard-2`     |                                      |
| `node_disk_size_gb`          | number      | `100`               |                                      |
| `release_channel`            | string      | `REGULAR`           | one of RAPID, REGULAR, STABLE        |
| `deletion_protection`        | bool        | `true`              |                                      |

A missing required input fails at plan (G-3).

## Outputs

None of the outputs is secret.

| Output                       | Value                                                                              |
| ---------------------------- | ---------------------------------------------------------------------------------- |
| `cluster_name`               | cluster name                                                                       |
| `cluster_location`           | zone                                                                               |
| `registry`                   | `<region>-docker.pkg.dev/<project>/atlas-repo`                                     |
| `get_credentials`            | `gcloud container clusters get-credentials …` command                              |
| `node_service_account`       | node account email                                                                 |
| `workload_identity_provider` | `projects/<number>/locations/global/workloadIdentityPools/github/providers/github` |
| `planner_service_account`    | `atlas-planner@<project>.iam.gserviceaccount.com`                                  |
| `deployer_service_account`   | `atlas-deployer@<project>.iam.gserviceaccount.com`                                 |

## Resource addresses (stable)

These addresses must not change, because live state uses them (research R-1):

- `google_project_service.required[*]`
- `google_compute_network.gke`
- `google_compute_subnetwork.nodes`
- `google_compute_router.nat`
- `google_compute_router_nat.nat`
- `google_service_account.nodes`
- `google_project_iam_member.nodes_default`
- `google_container_cluster.atlas`
- `google_container_node_pool.default`
- `google_artifact_registry_repository.atlas`
- `google_artifact_registry_repository_iam_member.nodes_pull`

These addresses are new and adopted through `import`:

- `google_iam_workload_identity_pool.github`
- `google_iam_workload_identity_pool_provider.github`
- `google_service_account.planner`
- `google_service_account.deployer`

These addresses are new and created as additive members (no-op if already
present):

- `google_project_iam_member.planner[*]`
- `google_project_iam_member.deployer[*]`
- `google_service_account_iam_member.planner_wif`
- `google_service_account_iam_member.deployer_wif`

## Invariants

- Only `*_iam_member` resources are used. No `*_iam_policy`, `*_iam_binding`
  or `*_iam_audit_config` resource, and no Google-managed default identity is
  named (R-240-3, enforced by [check-iam](check-iam-cli.md)).
- No `google_service_account_key` resource (R-240-5).
- No `google_storage_bucket` for the backend; the root does not manage its own
  state bucket.
