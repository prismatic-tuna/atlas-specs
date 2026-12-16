# Implementation Plan: GKE platform

**Branch**: `240-gke-platform` (feature folder; branch not read, no git run) | **Date**: 2026-12-14 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/240-gke-platform.md`, through the
`spec.md` symlink (read-only). User input: "Use the Stack field and Design
section of spec.md as the technical context."

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Define Atlas's one GKE Standard cluster and everything around it as code, in
the Terraform root `infra/gcp/terraform/` with a GCS backend and exact version
pins. The root holds:

- a custom VPC with private nodes and Cloud NAT;
- a zonal Dataplane V2 cluster with Workload Identity and a dedicated
  least-privilege node service account;
- one `atlas-repo` Docker registry that nodes can only read;
- two CI service accounts reached through Workload Identity Federation, bound
  to the repository ID: `atlas-planner` (read-only, `gke-plan`) and
  `atlas-deployer` (`gke-production`).

`infra/gcp/bootstrap-ci.sh`, run once by the owner, creates what must exist
before any workflow can run. It binds the CI identities only after checking:

- the GitHub environments' branch and reviewer rules;
- that a budget exists;
- that the installed tools match `infra/gcp/tools.env`.

After that first run, Terraform adopts those identities through `import`
blocks, so later changes are reviewed diffs.

`infra/gcp/check-iam.sh` enforces additive IAM (AC-240-2). Validation runs
offline on hosted CI (AC-240-1). The cluster property check runs inside the
approval-gated deploy (AC-240-3).

## Technical Context

Source: the spec's **Stack** field and **Design** section, narrowed by **Out
of scope**. The resolutions are in [research.md](research.md).

**Language/Version**: Terraform `= 1.13.5` (HCL); Bash 5 for `bootstrap-ci.sh` and `check-iam.sh`.

**Primary Dependencies**: `hashicorp/google` `= 6.50.0`; Google Cloud SDK (`gcloud`), `jq` and `shellcheck` pinned by version and SHA-256 in `tools.env` (research R-9); `curl` for the GitHub REST API in the bootstrap (research R-7).

**Storage**: Terraform state in GCS bucket `<project>-atlas-tfstate`, prefix `atlas/gke` (versioned, UBLA, public access prevented; created by the bootstrap). Nothing else.

**Testing**: hosted and offline: `terraform fmt -check`, `init -backend=false`, `validate` (AC-240-1); `check-iam.sh` with a built-in negative self-test (AC-240-2); `shellcheck`. Live: a read-only `gcloud … describe` assertion in the deploy (AC-240-3). Scenarios are in [quickstart.md](quickstart.md).

**Target Platform**: one Google Cloud project, `asia-southeast1` / `asia-southeast1-a` by default; GitHub-hosted Ubuntu x86-64 runners.

**Project Type**: infrastructure as code plus two operational scripts.

**Performance Goals**: N/A (no runtime component). Cost goal: zonal cluster, one fixed pool of 2 × `e2-standard-2`, and a budget alert.

**Constraints**:

- R-240-1 to R-240-7, D-240-1, D-240-2.
- Additive members only, and no Google-managed identity (G-4).
- No keys, tfvars, state or plans in Git or logs (G-2).
- Fail closed on missing input, version drift or unverified environments (G-3).
- Keep the live root's backend prefix and resource addresses (research R-1).

**Scale/Scope**:

- 9 Terraform files: about 20 resources, 4 `import` blocks, 11 inputs and
  8 outputs.
- 3 files in `infra/gcp/`: the bootstrap, `tools.env` and `check-iam.sh`.
- 2 CI identities and 2 GitHub environments verified.

All items are resolved. No NEEDS CLARIFICATION remains; values that need the
network (jq and Cloud SDK checksums) have a recorded procedure (research R-9).

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Pre-research           | Post-design            | Notes                                                                                                                                                                                                                                                                                                                                                                                                                          |
| -------------------------- | ---------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| G-1 Hosted CI only         | Pass                   | Pass                   | AC-240-1, AC-240-2 and shellcheck run on GitHub-hosted runners with no credentials. AC-240-3 runs in the deploy. Nothing depends on the retired `atlas-sandbox` VM, agent compute or the cluster.                                                                                                                                                                                                                              |
| G-2 No secrets in Git      | Pass                   | Pass                   | Partial backend config. Inputs come from workflow variables. No tfvars, state or plan is tracked. The bootstrap reads `GH_TOKEN` from the environment and never prints it. Outputs are non-secret.                                                                                                                                                                                                                             |
| G-3 Fail closed            | Pass                   | Pass                   | Required inputs have no defaults. The bootstrap exits on version drift, a missing budget, environment mismatches and a provider condition mismatch. `check-iam.sh` fails on an empty tree and self-tests.                                                                                                                                                                                                                      |
| G-4 Additive cloud IAM     | Pass                   | Pass                   | Only `*_iam_member`. The node account replaces the Compute default account, and no Google-managed identity is named. Checked by `check-iam.sh`.                                                                                                                                                                                                                                                                                |
| G-5 Approval gates         | ⚠ Pass with note       | ⚠ Pass with note       | Every apply goes through the `gke-production`-gated deploy. **Note**: `bootstrap-ci.sh` changes live GCP outside the workflow, because it creates the workflow's own identities. The spec's _Usage_ makes it a one-time owner action, and agents never run it. The infra rules name only the workflow or an owner emergency change as paths to live GCP, so the owner should confirm the bootstrap is a sanctioned path (O-2). |
| G-6 One owner per contract | ⚠ Pass with dependency | ⚠ Pass with dependency | This feature owns the root, the bootstrap, `tools.env` and `check-iam.sh`. The deploy workflow, its plan flags, tool installs and the AC-240-3 step are owned elsewhere (O-3). The mesh firewall and the CAS resources in live state are owned elsewhere (O-1, O-4).                                                                                                                                                           |
| G-7 Reproducible builds    | Pass                   | Pass                   | Exact Terraform and provider pins with a committed lockfile. Tools are pinned by version and SHA-256 in `tools.env`.                                                                                                                                                                                                                                                                                                           |
| G-8 One spec, one concern  | Pass                   | Pass                   | Artifacts are named by path and address, never by another spec.                                                                                                                                                                                                                                                                                                                                                                |
| Execution & merge          | Pass                   | Pass                   | No git, build, test, cloud or network command was run while planning. No merge or apply authority is assumed.                                                                                                                                                                                                                                                                                                                  |

**Gate result**: PASS. There are no unjustified violations. Two notes and four
recorded dependencies are listed below.

## Open items (owner decision; do not block this plan)

- **O-1 Live-state migration.** The running cluster is managed by
  `infra/atlas-terraform/environments/gke` (prefix `atlas/gke`), and
  `infra/atlas-terraform/AGENTS.md` names that path as the GKE root. The new
  root keeps the same prefix and addresses (research R-1). Live state also
  holds CAS resources and the `privateca` service that this root does not
  declare, so pointing the deploy at `infra/gcp/terraform/` alone would plan
  their **destruction**. Before the switch:
  - those resources must be declared in the new root by their owning concern;
  - the infra AGENTS.md and README must be updated to name the new root.
    Until then, the new root is validated only, and any plan with a destroy or
    replace must not be approved.
- **O-2 Bootstrap as a live-change path.** Confirm that the one-time,
  owner-run `bootstrap-ci.sh` is a sanctioned path to live GCP. The existing
  runbook treats the legacy bootstrap that way.
- **O-3 Workflow-owned pieces.** The deploy workflow must:
  - pass `TF_VAR_project_id` and `TF_VAR_github_repository_id`;
  - run the planner's plan with `-lock=false` (the planner has read-only
    state access);
  - install tools from `infra/gcp/tools.env`;
  - run the AC-240-3 assertion in [quickstart.md](quickstart.md#scenario-6--cluster-properties-ac-240-3--deploy-after-an-approved-apply).
    Hosted CI must run `check-iam.sh` and `terraform-validate` on `infra/gcp/terraform/`.
- **O-4 Istio webhook firewall.** The live root has a tcp/15017 rule from the
  master CIDR to the nodes for istiod's webhooks. The mesh is out of scope
  here, so this root omits it, and the mesh's owner must add it before the
  switch in O-1.
- **O-5 Tool versions.** jq and Cloud SDK versions and checksums are filled in
  at implementation from the upstream releases in a hosted job. They are not
  recorded here.
- **O-6 Spec status.** The spec header says `Status: Draft`, while the task
  calls it approved. This plan treats it as approved.

## Project Structure

### Documentation (this feature)

```text
.specify/features/240-gke-platform/
├── spec.md              # symlink → specs/240-gke-platform.md (read-only)
├── plan.md              # this file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── terraform-root.md    # backend, inputs, outputs, stable addresses, invariants
│   ├── bootstrap-ci-cli.md  # bootstrap inputs, ordered steps, guarantees, exit codes
│   ├── tools-env.md         # tools.env format and version-check behaviour
│   └── check-iam-cli.md     # AC-240-2 rules, self-test, exit codes
└── tasks.md             # Phase 2 (/speckit-tasks; not created here)
```

### Source Code (repository root of the target workspace)

```text
infra/gcp/
├── bootstrap-ci.sh      # owner-run: tools → billing → budget → envs → bucket → SAs → WIF → re-verify → bind
├── tools.env            # exact shellcheck, jq, Cloud SDK versions + SHA-256
├── check-iam.sh         # AC-240-2 (addition; see Complexity Tracking)
└── terraform/
    ├── versions.tf      # Terraform = 1.13.5, google = 6.50.0
    ├── backend.tf       # gcs, prefix atlas/gke, bucket at init
    ├── variables.tf     # inputs + provider "google"
    ├── outputs.tf       # 8 non-secret outputs
    ├── apis.tf          # google_project_service.required
    ├── network.tf       # VPC, subnet + secondary ranges, router, NAT
    ├── cluster.tf       # node SA + member, zonal cluster, one node pool
    ├── registry.tf      # atlas-repo + node reader member
    ├── ci-identity.tf   # WIF pool/provider, planner/deployer, members, env bindings, imports
    └── .terraform.lock.hcl
```

**Structure Decision**: use the spec's _Design → Files_ tree, plus
`check-iam.sh` and the lockfile. The legacy `infra/atlas-terraform/` and
`infra/gke/` trees are reference only and are not edited by this feature. The
cutover is O-1.

## Complexity Tracking

| Violation                                              | Why Needed                                                                                                             | Simpler Alternative Rejected Because                                                                  |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `infra/gcp/check-iam.sh`, outside the spec's file tree | AC-240-2 needs an "IAM check script" that hosted CI runs, and the `repo` job finds checks by the `check-*.sh` name     | Putting it inside `terraform/` mixes scripts into the root, and tfsec or OPA are not in the Stack     |
| `import` blocks in `ci-identity.tf`                    | The CI identities must exist before the first workflow run, but should be reviewed Terraform afterwards (research R-6) | Terraform-only is circular. Bootstrap-only leaves CI access outside review                            |
| Budget checked, not created (R-240-7)                  | Creating a budget needs billing-account rights, which span every project on the account                                | A Terraform budget would give the deployer those rights, and could not exist "before the first apply" |
