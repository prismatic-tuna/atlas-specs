# Research: GKE platform

Phase 0 for [plan.md](plan.md). Sources: the spec (`spec.md`, read-only), the
constitution, and the current checkout, read as reference only:
`infra/atlas-terraform/environments/gke/`, `infra/atlas-terraform/docs/sync-workflow.md`,
`infra/atlas-terraform/scripts/`. No git, build, test, cloud or network command
was run. Facts that need the network (checksums, current Cloud SDK version)
are resolved as a procedure, not guessed.

## R-1 Relationship to the live Terraform root

**Decision**: `infra/gcp/terraform/` is the target root. It keeps the live
root's backend prefix (`atlas/gke`), resource addresses and resource names
exactly, so a plan against live state shows no change for the resources both
roots declare. Identities the live root does not manage are adopted with
`import` blocks (R-6). The deploy is not pointed at the new root while live
state holds resources the new root does not declare (the CAS resources and
`google_project_service.required["privateca.googleapis.com"]`). That switch
belongs to the workflow owner and is open item O-1.

**Rationale**: the live state at prefix `atlas/gke` holds the running cluster.
A fresh prefix would try to create a second `atlas` cluster, `atlas-gke` VPC
and `atlas-repo` registry, and fail on name collisions. Changed addresses
would show as destroy-and-create. Keeping addresses identical makes the
migration a no-op for shared resources, and the reviewed plan shows any
leftover difference.

**Alternatives considered**:

- New prefix and `terraform state mv` between roots. This is a manual state
  operation outside the workflow, which only the owner may run, as an
  emergency change.
- Keep editing `infra/atlas-terraform/environments/gke`. The spec's _Delivers_
  names `infra/gcp/terraform/`, and the spec index's target layout agrees.
- `moved` blocks. These are not needed because no address changes.

## R-2 File split (spec _Design → Files_)

**Decision**: one file per concern, following the spec's tree:

| File             | Contents                                                                                                        |
| ---------------- | --------------------------------------------------------------------------------------------------------------- |
| `versions.tf`    | `required_version = "= 1.13.5"`, `hashicorp/google` `= 6.50.0`                                                  |
| `backend.tf`     | `backend "gcs" { prefix = "atlas/gke" }`; bucket passed at init (partial config)                                |
| `variables.tf`   | inputs ([contract](contracts/terraform-root.md#inputs)) and the `provider "google"` block                       |
| `apis.tf`        | `google_project_service.required` (for_each), `disable_on_destroy = false`                                      |
| `network.tf`     | VPC, node subnet with pod/service secondary ranges, router, Cloud NAT                                           |
| `cluster.tf`     | node service account and its role member, cluster, one node pool                                                |
| `registry.tf`    | `atlas-repo` Docker repository and the node reader member                                                       |
| `ci-identity.tf` | WIF pool and provider, planner and deployer accounts, their role members, environment bindings, `import` blocks |
| `outputs.tf`     | outputs ([contract](contracts/terraform-root.md#outputs))                                                       |

The provider block goes in `variables.tf` because the spec's tree has no
`providers.tf`. The node identity goes in `cluster.tf` because the tree has no
`iam.tf`. Addresses do not depend on file names, so R-1 still holds.

**Alternatives considered**: add `providers.tf` and `iam.tf` as in the live
root. Rejected because they are outside the spec's file tree.

## R-3 Cluster shape (R-240-2, D-240-1)

**Decision**: zonal `google_container_cluster.atlas` in `var.zone`, with
`remove_default_node_pool = true` and one `google_container_node_pool.default`.
Settings:

- `private_cluster_config.enable_private_nodes = true`,
  `enable_private_endpoint = false`, master CIDR `172.16.0.0/28`.
- `datapath_provider = "ADVANCED_DATAPATH"` (Dataplane V2).
- `networking_mode = "VPC_NATIVE"`.
- `workload_identity_config.workload_pool = "<project>.svc.id.goog"` and
  `GKE_METADATA` on both node configs.
- Shielded nodes with secure boot, `COS_CONTAINERD`, legacy metadata endpoints
  disabled, `deletion_protection = var.deletion_protection` (default `true`),
  REGULAR release channel, and a fixed `node_count` (default 2,
  `e2-standard-2`).

The control-plane endpoint stays public, protected by IAM and RBAC, because
GitHub-hosted runners have no fixed IPs. Use the optional
`master_authorized_networks` to narrow it.

**Rationale**: this matches R-240-2 and D-240-1 and matches the live root
value for value, so the migration is a no-op (R-1).

**Alternatives considered**:

- Private endpoint only. This blocks hosted runners and would need a
  self-hosted runner, which G-1 forbids.
- The DNS-based control-plane endpoint. A later hardening, not required here.
- Regional cluster. Deferred by D-240-1.

## R-4 Node identity (R-240-2, R-240-3, R-240-4)

**Decision**: `google_service_account.nodes` (`<cluster>-gke-nodes`) with
exactly two additive members:

- `roles/container.defaultNodeServiceAccount` on the project.
- `roles/artifactregistry.reader` on `atlas-repo` only.

The temporary default pool also runs as this account, so the Compute Engine
default service account is never used or named (G-4).

**Alternatives considered**: separate logging, monitoring and metadata roles.
`defaultNodeServiceAccount` is Google's least-privilege bundle for nodes and
is a single member.

## R-5 Network (R-240-2)

**Decision**: custom-mode VPC `<cluster>-gke` with one subnet
`<cluster>-gke-nodes`:

- Primary range `10.10.0.0/20`; secondary `pods` `10.16.0.0/14` and
  `services` `10.32.0.0/20`.
- Private Google Access on.
- Router and `google_compute_router_nat` limited to that subnet, with
  `ERRORS_ONLY` logging.

**Excluded**: the live root's firewall rule for istiod webhooks (tcp 15017
from the master CIDR). It exists only for the service mesh, which is out of
scope. If the new root becomes the deploy root without it, plan shows a
destroy (open item O-4).

## R-6 CI identities and the bootstrap split (R-240-5, R-240-6)

**Decision**:

- **`bootstrap-ci.sh` (owner, once, idempotent)** creates whatever must exist
  before any workflow can run:
  - bootstrap APIs;
  - the state bucket and its access members;
  - workload identity pool `github` and its OIDC provider;
  - service accounts `atlas-planner` and `atlas-deployer` and their project
    role members;
  - last, after re-verifying the GitHub environments, one
    `roles/iam.workloadIdentityUser` member per account, scoped to one
    environment.
- **`ci-identity.tf`** declares the same pool, provider, accounts, role members
  and environment bindings. `import` blocks adopt the pool, provider and
  accounts on the first plan (import IDs built from `var.project_id`, allowed
  since Terraform 1.6). From then on, any change to CI access is a reviewed
  Terraform diff. The state bucket and its access members stay
  bootstrap-only, because a root must not manage its own backend.

**Provider trust**:

- Issuer `https://token.actions.githubusercontent.com`.
- `attribute_condition = "assertion.repository_id == '<id>'"` (immutable
  numeric ID, not the name).
- Mapping: `google.subject = assertion.sub`,
  `attribute.repository_id = assertion.repository_id`,
  `attribute.environment = assertion.environment`,
  `attribute.repo_env = assertion.repository_id + ':' + assertion.environment`.

**Binding member**:
`principalSet://iam.googleapis.com/projects/<number>/locations/global/workloadIdentityPools/github/attribute.repo_env/<id>:<env>`.
The binding names the repository ID as well as the environment, so it does
not rely on the provider condition alone.

**Roles**:

| Account          | Project roles (additive members)                                                                                                                                                                                                                                                                              | State bucket                 |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| `atlas-planner`  | `roles/viewer`, `roles/iam.securityReviewer`                                                                                                                                                                                                                                                                  | `roles/storage.objectViewer` |
| `atlas-deployer` | `roles/serviceusage.serviceUsageAdmin`, `roles/compute.networkAdmin`, `roles/compute.securityAdmin`, `roles/container.admin`, `roles/iam.serviceAccountAdmin`, `roles/iam.serviceAccountUser`, `roles/iam.workloadIdentityPoolAdmin`, `roles/resourcemanager.projectIamAdmin`, `roles/artifactregistry.admin` | `roles/storage.objectAdmin`  |

The planner is read-only, so its plan runs with `-lock=false`. The workflow
owns that flag (open item O-3). The deployer's set is what this root needs to
apply. `projectIamAdmin` and `serviceAccountAdmin` are close to Owner. The
`gke-production` reviewer and the `main`-only rule are the controls (spec risk
table). Roles needed by other concerns (for example CAS) are added by those
concerns. Additive members not declared here are left untouched.

**Rationale**: a Terraform-only design is circular, because the identity that
applies would be created by its own first apply. A bootstrap-only design
leaves CI access outside review. The split gives one reviewed source of truth
after day one, and the bootstrap's verify-then-bind order (R-240-6) protects
day one.

**Alternatives considered**:

- Service account keys. Forbidden by R-240-5.
- Binding on `attribute.environment` alone. Weaker if the provider condition
  were ever loosened.
- Conditional `projectIamAdmin` limited to a role allow-list. A good later
  hardening; it would stop Terraform managing the deployer's own members, so
  it is not part of this design.

## R-7 GitHub environment verification (R-240-6)

**Decision**: `bootstrap-ci.sh` only reads the environments; it never creates
or edits them, because environment protection is the owner's. It uses `curl`
and `jq` against the REST API, with a token from `GH_TOKEN`. The token goes in
a curl header read from stdin, so it is never printed or put in argv. For each
of `gke-plan` and `gke-production`:

- `GET /repos/{repo}/environments/{env}` returns 200;
- `deployment_branch_policy` is `{protected_branches:false, custom_branch_policies:true}`;
- `GET …/deployment-branch-policies` lists exactly one policy,
  `{name:"main", type:"branch"}`.

For `gke-production` only, `protection_rules[]` also contains
`type:"required_reviewers"` with at least one reviewer. Any other answer,
including an HTTP error, ends the script with exit 1 before any binding. The
same check runs again immediately before the binding step, so a change made
during the run is caught.

**Alternatives considered**:

- `gh api`. Not pinned in `tools.env`, and R-240-1 pins only shellcheck, jq
  and Cloud SDK.
- Having the script create environments, as the legacy script does. That
  changes protection rules on the owner's behalf.

## R-8 Budget alert (R-240-7)

**Decision**: the owner creates the budget, which is a billing-account
resource, in the console or with `gcloud billing budgets create`.
`bootstrap-ci.sh` requires `ATLAS_BILLING_ACCOUNT` and stops (exit 1) unless
`gcloud billing budgets list` returns a budget whose
`budgetFilter.projects` contains `projects/<number>` and which has at least
one threshold rule. The bootstrap runs before the first apply, so the
requirement is enforced there.

**Rationale**: a Terraform `google_billing_budget` would need the deployer to
hold billing-account permissions. That scope spans every project on the
account and breaks least privilege. A check that stops the script satisfies
R-240-7 without that scope.

**Alternatives considered**:

- Budget in Terraform. Too much privilege, and the budget would not exist
  before the first apply.
- The bootstrap creates the budget. That needs an amount and recipients, which
  are owner choices the spec does not set.

## R-9 `tools.env` (R-240-1)

**Decision**: a sourceable `KEY=value` file with no logic:
`SHELLCHECK_VERSION`, `SHELLCHECK_SHA256`, `JQ_VERSION`, `JQ_SHA256`,
`CLOUD_SDK_VERSION`, `CLOUD_SDK_SHA256` (Linux x86-64 artifacts). Format in
[contracts/tools-env.md](contracts/tools-env.md). Sources for the values:

- shellcheck: `0.11.0`, with the SHA-256 already pinned in the repository
  (`8c3be12b05d5c177a04c29e3c78ce89ac86f1595681cab149b65b97c4e227198`).
- jq and Cloud SDK: the latest stable release when the work is done. Versions
  and checksums come from the upstream release pages in a hosted job, never
  from memory. No values are invented in this plan.

`bootstrap-ci.sh` compares installed versions with these and exits 1 on any
difference. CI and the deploy install from the file; the workflow change is
owned elsewhere (O-3).

## R-10 IAM policy check (AC-240-2)

**Decision**: `infra/gcp/check-iam.sh`, a Bash check that the hosted `repo`
job runs through the `**/check-*.sh` convention.

- It fails (exit 1) if any `resource` in `infra/gcp/terraform/*.tf` has a type
  matching `google_.*_iam_policy` or `google_.*_iam_binding`, or any
  `google_.*_iam_audit_config`.
- It also fails if any resource body names a Google-managed default identity
  (`-compute@developer.gserviceaccount.com`, `@cloudservices.gserviceaccount.com`,
  `service-<n>@…`) (G-4).
- It runs a negative self-test against a temporary fixture so the check cannot
  pass vacuously.

Contract: [contracts/check-iam-cli.md](contracts/check-iam-cli.md).

**Alternatives considered**:

- tfsec or OPA rules. Neither is in the spec's Stack.
- A check inside `terraform validate`. Not possible: validate cannot forbid
  resource types.

## R-11 Offline validation (AC-240-1)

**Decision**: in `infra/gcp/terraform/`, run `terraform fmt -check`, then
`terraform init -backend=false -lockfile=readonly`, then `terraform validate`,
on GitHub-hosted Actions with no `id-token` permission. The
`.terraform.lock.hcl` file is committed with hashes for `linux_amd64` (G-7).
`import` blocks are allowed under validate with no credentials.

## R-12 AC-240-3 post-apply check

**Decision**: the deploy runs, read-only,
`gcloud container clusters describe atlas --zone <zone> --format=json`, then
asserts with `jq` that `privateClusterConfig.enablePrivateNodes == true` and
`workloadIdentityConfig.workloadPool == "<project>.svc.id.goog"`. The command
lives in the deploy workflow, which is owned elsewhere (O-3). This feature
documents the exact assertion in [quickstart.md](quickstart.md).
