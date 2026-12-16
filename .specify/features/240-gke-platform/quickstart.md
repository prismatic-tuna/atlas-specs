# Quickstart: validating the GKE platform

Where each scenario runs:

- **Hosted**: on GitHub-hosted Actions, with no cloud credentials.
- **Owner**: by the project owner only.
- **Deploy**: inside the approval-gated deploy.

Agents do not run these commands against the cloud, the shared cluster or
agent compute (G-1, G-5). Interfaces: [terraform-root](contracts/terraform-root.md),
[bootstrap-ci](contracts/bootstrap-ci-cli.md), [tools.env](contracts/tools-env.md),
[check-iam](contracts/check-iam-cli.md).

## Prerequisites

- Hosted: Terraform `1.13.5` and the tools in `infra/gcp/tools.env`, installed
  by checksum.
- Owner: a GCP project with billing and a budget on it; GitHub environments
  `gke-plan` and `gke-production` set up as in
  [data-model](data-model.md#github-environment--verify-owner-created).

## Scenario 1 — Offline validation (AC-240-1) · Hosted

```bash
cd infra/gcp/terraform
terraform fmt -check
terraform init -backend=false -lockfile=readonly -input=false
terraform validate
```

**Expected**: all three exit 0, and no credentials or `id-token` are present.

## Scenario 2 — Additive IAM only (AC-240-2) · Hosted

```bash
infra/gcp/check-iam.sh
```

**Expected**: exit 0, with the self-test passing.

**Negative case**: on a scratch branch, add a `google_project_iam_binding`. The
check exits 1 and prints `file:line`.

## Scenario 3 — Script and pin hygiene (R-240-1) · Hosted

```bash
shellcheck infra/gcp/bootstrap-ci.sh infra/gcp/check-iam.sh
```

Also check that `tools.env` matches its contract: exact versions and 64-hex
SHA-256 values.

**Expected**: no findings. No `*.tfvars`, `*.tfstate*`, `*.tfplan` or key file
is tracked.

## Scenario 4 — Bootstrap gates (R-240-6, R-240-7) · Owner

```bash
GH_TOKEN=… ATLAS_BILLING_ACCOUNT=… infra/gcp/bootstrap-ci.sh "$ATLAS_PROJECT_ID" OWNER/REPO
```

**Expected**: exit 0, and the output lists the provider, both accounts, the
bucket and the repository ID.

Negative checks, each run before the real bootstrap. Each must exit 1 and add
no `workloadIdentityUser` member:

| Change                                             | Expected                       |
| -------------------------------------------------- | ------------------------------ |
| remove the required reviewer from `gke-production` | stops at the environment check |
| add a second branch policy (e.g. `release/*`)      | stops at the environment check |
| no budget on the project                           | stops at the budget check      |
| installed `jq` differs from `tools.env`            | stops at the tool check        |

## Scenario 5 — First plan through the workflow · Deploy

Run the deploy on `main`. In the plan job's change list, check:

- on a fresh project: creates for network, cluster, node pool, registry and
  members; imports for the pool, provider and two accounts;
- against the live project: **no destroy or replace**. Any destroy (for
  example CAS resources or the istiod firewall, which this root does not
  declare) means the plan must not be approved (open items O-1 and O-4).

## Scenario 6 — Cluster properties (AC-240-3) · Deploy, after an approved apply

```bash
gcloud container clusters describe "$CLUSTER" --zone "$ZONE" --project "$PROJECT" --format=json \
  | jq -e '.privateClusterConfig.enablePrivateNodes == true
           and .workloadIdentityConfig.workloadPool == ("'"$PROJECT"'" + ".svc.id.goog")'
```

**Expected**: `true` and exit 0. The step is read-only.
