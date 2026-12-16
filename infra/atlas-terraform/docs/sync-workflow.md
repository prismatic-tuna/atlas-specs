# Atlas GKE runbook

The **GKE deploy** workflow (`.github/workflows/gke-deploy.yml`) is for
internal GKE/CAS mTLS acceptance, not production readiness. It logs in to GCP
through Workload Identity Federation, with no stored keys.

## How planning works

Every push to `main` and every standing operation on `main` with the `apply`
checkbox left off (the default) is plan-only. The `plan` job uses `gke-plan`
and the read-only `atlas-planner` identity. It lists resource addresses and actions in
the job summary, flags deletes and replacements, and never prints or uploads
plans. It refuses UID-bearing legacy requests before authentication; the
[stage-one planner](cas-issuer-migration.md#stage-one-configuration-check-and-plan-only)
is a separate manual check and read-only plan, not a deploy path. Manual runs
on other refs cannot plan or deploy.

## Owner-reviewed acceptance deploy

For standing operations, only a manual run on `main` with `apply` checked and a successful, eligible
plan can request a `gke-production` deployment. Before dispatching, confirm
that environment still allows only `main` and requires owner approval. Do not
use administrator bypass. A merge, a successful plan, or checking `apply` is
not deployment approval.

Review the plan job summary before approving the pending deployment. The
workflow blocks deletes, replacements, Terraform forget actions, and unknown
resource actions even if deployment was requested. Only creates, reads, and
in-place updates are allowed; the owner must still review whether those
changes are expected. If the plan is blocked, investigate and resolve the
unexpected changes through a separately reviewed change. Do not bypass the
block.

After approval, `atlas-deployer` makes a fresh plan and checks the same action
policy and the hash of the original resource changes (addresses, actions,
before/after and unknown values). A mismatch stops the run before apply or
workload changes. Rerun from planning and review the new summary. Even an empty
matching plan still runs the mesh and workload steps after approval. The
workflow installs the mesh, builds and pushes images, deploys by digest, and
runs `verify.sh`. Treat that as smoke evidence only, not acceptance of the
full [GKE/CAS gates](atlas-215-staging-procedure.md) such as all ten RPCs,
renewal, outage recovery, and rotation.

## ATLAS-12 fixture operations are disabled

`fixture-create` and `fixture-retire` are separate explicit manual selections.
Neither enters the standing planner, rollout, evidence jobs or concurrency
queue. An explicit fixture request on `main` hits a credential-free denial
regardless of `apply`; it produces no plan and does not request environment
approval. The separate creation and retirement jobs each reserve the
`gke-production` approval boundary for their own run, but are unreachable
because preflight fails and never sets admission to true. Both jobs also
deny if reached and contain no credential or writer step. Do not dispatch
either to check readiness.

The [fixture lifecycle guard](../proposals/atlas12-first-window/lifecycle.md)
validates synthetic evidence only. Its receipts, checksums and identities
cannot establish a live target or authorization. The workflow accepts no
caller-provided plan, target, resource ID, approval or inventory.

The separate [database-free app pair installation](../proposals/atlas12-first-window/run-only.md#protected-app-pair-install)
only creates the reviewed Kubernetes objects for Gateway and Auth on the existing
cluster, after an exact-revision manifest plan and explicit `gke-production`
approval. It does not change either denial or authorize fixture retirement.
For an install dispatch or an unrecognized operation, `app_pair_install_routing`
reports true/false comparisons in the run summary even if the install plan is
skipped. The diagnostic neither grants admission nor requests approval.

## One-time bootstrap

Run once, as a project Owner with `gcloud`, and with `gh` logged in as a
repository admin. Billing must be enabled on the project.

```bash
bash infra/gke/bootstrap-ci.sh "$ATLAS_PROJECT_ID" prismatic-tuna/atlas-monorepo
```

Pass the intended GitHub repository explicitly as `OWNER/REPO`; the script
fails before external calls if it is omitted or malformed. The script is safe
to re-run. It:

- enables the APIs, including `iamcredentials` and `sts` for federation;
- creates the versioned state bucket `gs://<project>-atlas-tfstate` and seeds an empty
  state there once, because the read-only planner cannot create it;
- creates `atlas-planner` (viewer, security reviewer, state read) and
  `atlas-deployer` (the roles listed below, state write);
- creates the Workload Identity pool `github` with a provider that accepts
  tokens only from this repository's immutable ID;
- stops if an existing provider trusts another repository. Changing that
  provider's trust is a separate, reviewed owner action; bootstrap never
  retargets it;
- creates both GitHub environments (deployments from `main` only;
  `gke-production` requires your approval), then reads them back and stops if
  either rule is missing;
- only after that check, lets `atlas-planner` be used by jobs in environment
  `gke-plan` and `atlas-deployer` only by jobs in `gke-production`, so a failed
  run never leaves the deploy identity usable without your approval;
- sets the repository variables the workflow reads.

Bootstrap grants `atlas-deployer` `serviceUsageAdmin`, `compute.networkAdmin`,
`compute.securityAdmin`, `container.admin`, `iam.serviceAccountAdmin`,
`iam.serviceAccountUser`, `artifactregistry.admin` and `privateca.admin`.
These are powerful roles; `serviceAccountAdmin` can grant further access.
Keep the `gke-production` approval gate, `main`-only branch rule and branch
protection in place. Bootstrap neither grants Project IAM Admin nor removes
any existing grants. Review any existing direct or inherited deployer access
separately with the authorized IAM administrator.

If an organization policy blocks Workload Identity pools or providers, the
script stops at that step; ask an organization admin to allow it.

## First run

Complete the [node identity preflight](node-iam-handoff.md) before requesting
an apply, including on a fresh project. A successful plan does not verify the
administrator-owned node role or prove that partial state is reconciled.

Open **Actions → GKE deploy → Run workflow** on `main` and leave `apply`
unchecked to review the first plan without creating resources. An approved
apply can start billing: the cluster (the management fee may be
covered by the GKE free-tier credit for one zonal cluster per billing account),
two `e2-standard-2` nodes with 100 GiB disks, Cloud NAT, and a DevOps-tier CAS
CA (a monthly per-CA fee plus per-certificate charges; with 24 h certificates,
about one certificate per pod per day). Check current prices on the GKE and
CAS pricing pages.

## Manual access and fallback

The control plane accepts requests from any IP by default, because
GitHub-hosted runners have no fixed IPs. Every request still needs Google IAM
authentication and Kubernetes RBAC. To look at the cluster yourself:

```bash
gcloud container clusters get-credentials atlas --zone asia-southeast1-a --project "$ATLAS_PROJECT_ID"
```

```bash
infra/gke/verify.sh "$(kubectl config current-context)" "$GATEWAY_IMAGE"
```

Do not use a plan-only or blocked run as a reason to apply by hand. Only the
owner may use the manual fallback, and only as an authorized emergency change
(below). Use
`infra/atlas-terraform/environments/gke` (`terraform init
-backend-config="bucket=<project>-atlas-tfstate"`, `plan -out`, review, `apply`),
then `infra/gke/install-mesh.sh` and `infra/gke/deploy.sh`. After a root
rotation, run `install-mesh.sh` with `ROOT_CA` set to the current root (the
value of the `MESH_ROOT_CA` repository variable).

## Teardown

Delete workloads first (`kubectl delete namespace atlas`). Then, by hand, set
`deletion_protection = false` in a private tfvars file, apply, and run
`terraform destroy`. Verify in the console that the cluster, nodes, disks, NAT,
registry and CAS pool are gone. `destroy` deletes `atlas-repo` and its images.
The CAS root CA goes into pending deletion for a grace period (its ID cannot
be reused), and the pool can only be deleted once no CA in it remains; if
`destroy` fails on the pool, rerun it after the grace period. Any CA in the
pool that Terraform does not manage (for example one left by a root
rotation) also keeps the pool from being deleted: disable it, wait until its
last leaf has expired, delete it, and rerun `destroy` after its grace period. `destroy` can
also fail on the root CA step while mesh leaf certificates it issued are still
unexpired (DevOps-tier certificates cannot be revoked; leaves live up to 24
hours). The CA is then left disabled, not pending deletion: wait until the last
leaf has expired (24 hours after the mesh was stopped) and rerun
`terraform destroy`. Do not change `ignore_active_certificates_on_deletion`
during teardown without a separate approved change. Remove the
pipeline identities, pool and environments separately if they are no longer
needed.

## Emergency changes

Only the incident owner can authorize a live change outside the workflow.
Record the incident, exact change, reason, owner and rollback decision without
private values. Open a follow-up PR that brings the Terraform configuration in
line, and confirm with a workflow plan that no drift remains.
