---
description: "Task list for 240-gke-platform"
---

# Tasks: GKE platform

**Input**: Design documents from `.specify/features/240-gke-platform/`

**Prerequisites**: plan.md, spec.md (symlink to `specs/240-gke-platform.md`, read-only), research.md, data-model.md, contracts/, quickstart.md

**Tests**: The spec asks for no separate test suite. Its acceptance criteria are covered by deliverables: `check-iam.sh` with its built-in self-test (AC-240-2), offline `terraform fmt`/`validate` (AC-240-1) and the deploy's read-only assertion (AC-240-3). Verification tasks run these on GitHub-hosted Actions only. There are no separate test-writing tasks.

**User stories**: The spec has Goals and Requirements but no prioritised user stories. The stories below come from the spec's two Goals and AC-240-2:

| Story                                                   | Priority  | Source                                       |
| ------------------------------------------------------- | --------- | -------------------------------------------- |
| US1 Private, least-privilege cluster as code            | P1 🎯 MVP | Goal 1; R-240-2, R-240-4; AC-240-1, AC-240-3 |
| US2 CI identities: read-only plan, apply after approval | P2        | Goal 2; R-240-5, R-240-6, R-240-7            |
| US3 Additive-IAM guardrail                              | P3        | R-240-3; AC-240-2                            |

R-240-1 (pins, backend, no secrets in Git) applies to every story, so it is in Setup and Foundational.

**Organization**: Tasks are grouped by user story so that each story can be implemented and tested on its own.

## Execution rules (apply to every task)

- **No local builds, tests or cloud calls.** Run `terraform`, `shellcheck`, `check-iam.sh`, `terraform providers lock` and every checksum lookup on **GitHub-hosted Actions** only (constitution G-1; repository `AGENTS.md`). Never use the retired `atlas-sandbox` VM, agent compute or the shared GKE cluster. If hosted Actions is unavailable, queue the task or escalate it. Do not fall back to another runner.
- **No live GCP changes.** No task applies Terraform or runs `bootstrap-ci.sh`. Live changes happen only through the `gke-production`-gated deploy, or by the owner (`infra/atlas-terraform/AGENTS.md`, G-5).
- **Do not edit** `spec.md`, the legacy `infra/atlas-terraform/` and `infra/gke/` trees, the deploy workflow, or GitHub environment protection rules. These are owned elsewhere (plan G-6, O-3). Read them as reference only.
- **Constrained fields** are defined canonically in `data-model.md` and the `contracts/`. Each task cites the field as `data-model.md` `Entity.field`. Do not restate those definitions in code comments or override them.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: The user story the task belongs to (US1, US2, US3)

## Path Conventions

Infrastructure-as-code layout from plan.md → _Project Structure_: `infra/gcp/` (scripts and `tools.env`) and `infra/gcp/terraform/` (one Terraform root). Feature notes go in `.specify/features/240-gke-platform/`.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create the root's layout, keep secrets out of Git, and record the open owner decisions.

- [ ] T001 Create `infra/gcp/terraform/` and add `infra/gcp/terraform/.gitignore` ignoring `.terraform/`, `*.tfstate`, `*.tfstate.*`, `*.tfplan`, `*.tfvars`, `*.tfvars.json`, `crash.log` and `*.json` key files, but **not** `.terraform.lock.hcl` (R-240-1, G-2, G-7). Skip any pattern the repository root `.gitignore` already covers.
- [ ] T002 [P] Create `.specify/features/240-gke-platform/decisions.md` to track owner decisions. Add a row for each of plan.md O-1 to O-6 with columns: status (open/decided), who decided, and what is blocked until then. Add **O-7**: `infra/atlas-terraform/AGENTS.md` requires every GCP change to be proposed "in a PR touching this directory", but plan.md (_Structure Decision_) says this feature does not edit `infra/atlas-terraform/`. The owner must decide how this PR meets that rule. Record which tasks each item blocks: O-1/O-4 block any deploy cutover, O-2 blocks the owner's bootstrap run, O-5 blocks completing T007, and O-7 blocks opening the PR. None of them blocks writing code.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Version pins, backend, inputs, provider, APIs and tool pins that every story needs.

**⚠️ CRITICAL**: No user story can be validated until this phase is complete.

- [ ] T003 [P] Write `infra/gcp/terraform/versions.tf` with the Terraform and provider pins from `data-model.md` `Terraform root.Terraform` and `Terraform root.Provider` (research R-2).
- [ ] T004 [P] Write `infra/gcp/terraform/backend.tf`: a partial `backend "gcs"` per `data-model.md` `Terraform root.Backend`, with the prefix fixed in the file and the bucket supplied only at `init` (contracts/terraform-root.md → _Backend and init_). It must keep the live prefix exactly (research R-1).
- [ ] T005 [P] Write `infra/gcp/terraform/variables.tf`: the 11 inputs with the types, defaults and `validation` blocks in contracts/terraform-root.md → _Inputs_. `project_id` and `github_repository_id` have no default (G-3). Also add the `provider "google"` block using `var.project_id` and `var.region` (research R-2: there is no `providers.tf`).
- [ ] T006 [P] Write `infra/gcp/terraform/apis.tf`: `google_project_service.required` as a `for_each` over the Terraform-owned service list in `data-model.md` `Project services`, with `disable_on_destroy = false`. Do not add `privateca` (plan O-1).
- [ ] T007 [P] Write `infra/gcp/tools.env` per contracts/tools-env.md → _Format_. It needs `data-model.md` `Tool pin._VERSION` and `Tool pin._SHA256` for `SHELLCHECK`, `JQ` and `CLOUD_SDK`. Copy the shellcheck values from research R-9. Get the jq and Cloud SDK versions and SHA-256 values from the upstream release pages in a **GitHub-hosted Actions job** (plan O-5), and never from memory. The task stays open until those values are in the file. Do not leave placeholders, because an invalid file must fail closed.
- [ ] T008 Generate `infra/gcp/terraform/.terraform.lock.hcl` in a GitHub-hosted Actions job with `terraform providers lock -platform=linux_amd64`, and commit the result (research R-11, G-7). Depends on T003.

**Checkpoint**: Pins, backend, inputs and APIs exist. User stories can now proceed in parallel.

---

## Phase 3: User Story 1 - Private, least-privilege cluster as code (Priority: P1) 🎯 MVP

**Goal**: Terraform declares the VPC with Cloud NAT, the zonal Dataplane V2 cluster with private nodes and Workload Identity, a dedicated node service account, and the `atlas-repo` registry that nodes can only read (R-240-2, R-240-3, R-240-4, D-240-1).

**Independent Test**: quickstart.md Scenario 1 (AC-240-1) passes on hosted Actions with no credentials. Every US1 address matches the _stable_ list in contracts/terraform-root.md. After an owner-approved apply, quickstart.md Scenario 6 (AC-240-3) returns `true`.

### Implementation for User Story 1

- [ ] T009 [P] [US1] Write `infra/gcp/terraform/network.tf`. Declare `google_compute_network.gke`, `google_compute_subnetwork.nodes`, `google_compute_router.nat` and `google_compute_router_nat.nat` per `data-model.md` `Network.VPC`, `Network.Node subnet`, `Network.Router` and `Network.NAT`. The ranges must also meet the _Validation_ rule under `data-model.md` `Network`. Do **not** add the istiod tcp/15017 firewall rule (research R-5, plan O-4).
- [ ] T010 [P] [US1] Write `infra/gcp/terraform/registry.tf`. Declare `google_artifact_registry_repository.atlas` per `data-model.md` `Registry`, and `google_artifact_registry_repository_iam_member.nodes_pull` per `data-model.md` `Node identity.Registry member`. The member references `google_service_account.nodes` from T011.
- [ ] T011 [P] [US1] Write `infra/gcp/terraform/cluster.tf`:
  - `google_service_account.nodes` per `data-model.md` `Node identity.Service account`;
  - `google_project_iam_member.nodes_default` per `data-model.md` `Node identity.Project member`;
  - `google_container_cluster.atlas` per `data-model.md` `Cluster.Address`, `Cluster.Location`, `Cluster.Private nodes`, `Cluster.Datapath`, `Cluster.Workload Identity` and `Cluster.Deletion protection`;
  - the only pool, `google_container_node_pool.default`, per `data-model.md` `Cluster` → _Node pool_.

  Apply the remaining settings in research R-3, including `remove_default_node_pool`, the temporary default pool running as the node account, and the optional `master_authorized_networks` from `var.master_authorized_networks`. The Compute Engine default service account must never be used or named (research R-4, G-4).

- [ ] T012 [US1] Write `infra/gcp/terraform/outputs.tf` with the five US1 outputs from contracts/terraform-root.md → _Outputs_: `cluster_name`, `cluster_location`, `registry`, `get_credentials` and `node_service_account`. None may expose secrets. Depends on T009–T011.
- [ ] T013 [US1] On GitHub-hosted Actions, run quickstart.md Scenario 1 against `infra/gcp/terraform/` (`fmt -check`, `init -backend=false -lockfile=readonly`, `validate`, with no `id-token` permission). Record the run URL and result in `.specify/features/240-gke-platform/validation.md`. If the existing hosted validate workflow does not cover `infra/gcp/terraform/`, record that as an O-3 request to the workflow owner in the same file instead of editing the workflow. Depends on T003–T012.
- [ ] T014 [US1] Add an AC-240-3 hand-off entry to `.specify/features/240-gke-platform/handoffs.md`. It is for the deploy workflow owner (plan O-3), who must add the read-only assertion in quickstart.md Scenario 6 (research R-12) after the approved apply. Do not edit the workflow.

**Checkpoint**: US1 passes offline validation. The cluster root is reviewable as an MVP, but it is not yet deployable by CI. Deploying needs US2 and the owner decisions O-1/O-4.

---

## Phase 4: User Story 2 - CI identities: read-only plan, apply after approval (Priority: P2)

**Goal**: Two keyless CI service accounts reached through Workload Identity Federation, bound to the repository ID. The planner is read-only and limited to `gke-plan`; the deployer is limited to `gke-production`. The owner-run `bootstrap-ci.sh` creates them only after it verifies the tool pins, billing, budget and GitHub environments. Terraform then adopts them with `import` blocks (R-240-5, R-240-6, R-240-7, D-240-2; research R-6 to R-8).

**Independent Test**: `ci-identity.tf` passes quickstart.md Scenario 1 on hosted Actions. `bootstrap-ci.sh` passes `shellcheck` (Scenario 3). In code review, the bootstrap's steps, order and exit codes match contracts/bootstrap-ci-cli.md exactly. The owner's Scenario 4 checks, including the four negative cases, are handed off and are never run by an agent.

### Implementation for User Story 2

- [ ] T015 [P] [US2] Write `infra/gcp/terraform/ci-identity.tf`:
  - `google_iam_workload_identity_pool.github` per `data-model.md` `CI identity.WIF pool`;
  - `google_iam_workload_identity_pool_provider.github` per `data-model.md` `CI identity.OIDC provider`, using the issuer, condition and attribute mapping in research R-6;
  - `google_service_account.planner` and `google_service_account.deployer` per `data-model.md` `CI identity.Planner` and `CI identity.Deployer`;
  - `google_project_iam_member.planner[role]` and `.deployer[role]` per `data-model.md` `CI identity.Role members`, using the role table in research R-6;
  - `google_service_account_iam_member.planner_wif` and `.deployer_wif` per `data-model.md` `CI identity.Environment bindings`, using the `principalSet` member format in research R-6;
  - four `import` blocks (pool, provider, two accounts) with IDs built from `var.project_id`.

  Follow the _Rules_ under `data-model.md` `CI identity`: no key, one environment per binding, and no write role for the planner. Do not declare the state bucket or its members (contracts/terraform-root.md → _Invariants_).

- [ ] T016 [US2] Add the three US2 outputs to `infra/gcp/terraform/outputs.tf` from contracts/terraform-root.md → _Outputs_: `workload_identity_provider`, `planner_service_account` and `deployer_service_account`. Depends on T012 and T015.
- [ ] T017 [P] [US2] Create `infra/gcp/bootstrap-ci.sh` (executable, `set -euo pipefail`) with the bootstrap's input handling and first two steps:
  - the invocation, inputs and exit codes in contracts/bootstrap-ci-cli.md;
  - `PROJECT_ID` validation identical to the `project_id` rule in contracts/terraform-root.md → _Inputs_;
  - step 1: check that the tools are present (exit 2), validate `infra/gcp/tools.env` against `data-model.md` `Tool pin._VERSION` and `Tool pin._SHA256`, and compare installed versions as described in contracts/tools-env.md → _Behaviour_ (exit 1 on any difference). Treat an invalid file as an error;
  - step 2: the project and billing checks.

  `GH_TOKEN` must never be echoed or placed in argv.

- [ ] T018 [US2] Add steps 3–4 to `infra/gcp/bootstrap-ci.sh`: enable the BOOT API list in `data-model.md` `Project services`, then check the budget per `data-model.md` `Budget` and research R-8 using `ATLAS_BILLING_ACCOUNT`. Exit 1 if no covering budget with a threshold rule exists. Depends on T017.
- [ ] T019 [US2] Add a reusable `verify_environments` function and step 5 to `infra/gcp/bootstrap-ci.sh`. Check `data-model.md` `GitHub environment.Names`, `GitHub environment.deployment_branch_policy`, `GitHub environment.Branch policies` and `GitHub environment.gke-production protection` through the REST calls in research R-7, using `curl` and `jq`. Pass the token in a header read from stdin. Any HTTP error or mismatch exits 1. The function only reads; it never creates or edits environments. Also resolve `OWNER/REPO` to the immutable repository ID here. Depends on T017.
- [ ] T020 [US2] Add step 6 to `infra/gcp/bootstrap-ci.sh`. Create the state bucket only if it is absent, per `data-model.md` `State bucket.Name`, `State bucket.Location` and `State bucket.Settings`. Seed the empty state per `data-model.md` `State bucket.Seed`, only if absent. Add the additive members in `data-model.md` `State bucket.Members`. Use no authoritative `set-iam-policy` calls. Depends on T019.
- [ ] T021 [US2] Add steps 7–8 to `infra/gcp/bootstrap-ci.sh`:
  - create `atlas-planner` and `atlas-deployer` if they are absent, and add their project role members (`data-model.md` `CI identity.Planner`, `CI identity.Deployer`, `CI identity.Role members`; research R-6 roles);
  - create pool `github` and provider `github` per `data-model.md` `CI identity.WIF pool` and `CI identity.OIDC provider`, or confirm that the existing ones match exactly. Exit 1 if the condition differs.

  The names, roles, condition and mapping must be identical to `ci-identity.tf` (T015), so that Terraform's import shows no change. Depends on T020.

- [ ] T022 [US2] Add steps 9–10 to `infra/gcp/bootstrap-ci.sh`. Call `verify_environments` again, then add exactly one `roles/iam.workloadIdentityUser` member per account per `data-model.md` `CI identity.Environment bindings`. Then print only the non-secret values in contracts/bootstrap-ci-cli.md step 10. Check every _Guarantee_ in that contract: no keys, no member removal, no environment edits, and no token, state or plan in the output. Depends on T021.
- [ ] T023 [US2] On GitHub-hosted Actions, run quickstart.md Scenario 1 again (now including `ci-identity.tf`) and `shellcheck infra/gcp/bootstrap-ci.sh`. Record the results in `.specify/features/240-gke-platform/validation.md`. Depends on T015, T016 and T022.
- [ ] T024 [US2] Add owner hand-offs to `.specify/features/240-gke-platform/handoffs.md`. Do not perform any of them:
  - quickstart.md Scenario 4, including all four negative cases, run by the owner before the real bootstrap and only after O-2 is decided;
  - the O-3 workflow items: `TF_VAR_project_id` and `TF_VAR_github_repository_id`, planner plan with `-lock=false`, and tool installs from `infra/gcp/tools.env`;
  - quickstart.md Scenario 5, the plan review: no destroy or replace may be approved (O-1, O-4).

**Checkpoint**: US1 and US2 both validate offline. CI identities are fully specified but stay unbound until the owner runs the bootstrap.

---

## Phase 5: User Story 3 - Additive-IAM guardrail (Priority: P3)

**Goal**: A hosted, offline check that fails on any authoritative IAM resource, service account key or Google-managed default identity in the root (R-240-3, R-240-5, G-4; AC-240-2).

**Independent Test**: quickstart.md Scenario 2 on hosted Actions. `infra/gcp/check-iam.sh` exits 0 on the real tree with a passing self-test. A scratch fixture with a `google_project_iam_binding` makes it exit 1 and print `file:line: rule`.

### Implementation for User Story 3

- [ ] T025 [P] [US3] Write `infra/gcp/check-iam.sh` (executable, Bash, offline). Implement exactly contracts/check-iam-cli.md:
  - the optional `DIR` argument, defaulting to `infra/gcp/terraform`;
  - rules 1–3;
  - the "no `*_iam_member` at all" failure;
  - the `mktemp -d` self-test with one rejecting fixture and one passing fixture, run before the real check;
  - output of `file:line: rule` only, with no resource values;
  - exit codes 0/1/2.

  The name must match the hosted `repo` job's `**/check-*.sh` convention (research R-10).

- [ ] T026 [US3] On GitHub-hosted Actions, run quickstart.md Scenario 2 (positive run plus the negative case on a scratch branch that is not merged) and `shellcheck infra/gcp/check-iam.sh`. Record the results in `.specify/features/240-gke-platform/validation.md`. Depends on T025 and on at least one `*_iam_member` in the tree (T011).

**Checkpoint**: All three stories are complete and validated on hosted Actions.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Hygiene, no-op migration evidence and a constitution check across all stories.

- [ ] T027 [P] On GitHub-hosted Actions, run quickstart.md Scenario 3. Check `infra/gcp/tools.env` against contracts/tools-env.md (`data-model.md` `Tool pin._VERSION` and `Tool pin._SHA256`), and confirm that no `*.tfvars`, `*.tfstate*`, `*.tfplan` or key file is tracked. Record the result in `.specify/features/240-gke-platform/validation.md`.
- [ ] T028 [P] Read-only comparison: check every address in contracts/terraform-root.md → _Resource addresses (stable)_ against `infra/atlas-terraform/environments/gke/`, matching addresses, names and values (research R-1, R-3). Record each difference, and every live-root resource this root does not declare (CAS, `privateca`, istiod firewall), in `.specify/features/240-gke-platform/validation.md` as expected plan destroys under O-1/O-4. Do not edit the legacy root.
- [ ] T029 Review all of `infra/gcp/` against constitution G-1 to G-8, contracts/terraform-root.md → _Invariants_, and `infra/atlas-terraform/AGENTS.md`. Confirm the O-7 status in `.specify/features/240-gke-platform/decisions.md` before any PR is opened. Record the outcome in `.specify/features/240-gke-platform/validation.md`. No merge or apply authority is implied (repository `AGENTS.md`). Depends on T001–T028.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies. T002 runs in parallel with T001.
- **Foundational (Phase 2)**: Depends on T001. T003–T007 can run in parallel. T008 depends on T003. T007 stays open until a hosted job supplies the jq and Cloud SDK values (O-5).
- **US1 (Phase 3)**: Depends on Phase 2. Validation (T013) also needs T008.
- **US2 (Phase 4)**: Depends on Phase 2. `ci-identity.tf` and the bootstrap do not depend on US1 files. T016 edits `outputs.tf` after T012, which is the only cross-story file.
- **US3 (Phase 5)**: T025 can start right after Phase 1, because the script has no Terraform dependency. Its real-tree run (T026) needs at least one `*_iam_member` resource (T011 or T015).
- **Polish (Phase 6)**: Depends on all stories.

### User Story Dependencies

```text
Setup ─▶ Foundational ─┬─▶ US1 (P1, MVP) ──┐
                       ├─▶ US2 (P2) ───────┼─▶ Polish
                       └─▶ US3 (P3) ───────┘
US2.T016 ─after─ US1.T012   (same file: outputs.tf)
US3.T026 ─needs─ any *_iam_member (US1.T011 or US2.T015)
```

### Owner gates (outside this task list; tracked in decisions.md and handoffs.md)

- O-1/O-4 must be decided before the deploy is pointed at `infra/gcp/terraform/`.
- O-2 must be decided before the owner runs `bootstrap-ci.sh`.
- O-3 workflow changes belong to the workflow owner.
- O-7 must be decided before the PR is opened.

### Within Each User Story

- Terraform files before outputs, and outputs before hosted validation.
- Bootstrap steps are added in contract order (T017 → T022), because they are all in one file.
- Hosted validation and hand-off tasks close each story.

### Parallel Opportunities

- Phase 1: T001 ∥ T002.
- Phase 2: T003 ∥ T004 ∥ T005 ∥ T006 ∥ T007.
- US1: T009 ∥ T010 ∥ T011.
- US2: T015 ∥ T017. The bootstrap chain T018–T022 runs in sequence.
- US3: T025 can be written alongside any US1 or US2 task.
- Polish: T027 ∥ T028.

---

## Parallel Example: User Story 1

```bash
Task: "Write infra/gcp/terraform/network.tf (T009)"
Task: "Write infra/gcp/terraform/registry.tf (T010)"
Task: "Write infra/gcp/terraform/cluster.tf (T011)"
# then T012 outputs.tf, then T013 hosted validation
```

## Parallel Example: User Story 2

```bash
Task: "Write infra/gcp/terraform/ci-identity.tf (T015)"
Task: "Create infra/gcp/bootstrap-ci.sh skeleton and steps 1–2 (T017)"
# then T018 → T019 → T020 → T021 → T022 in sequence; T016 after T012
```

## Parallel Example: User Story 3

```bash
Task: "Write infra/gcp/check-iam.sh (T025)"   # alongside any US1 or US2 task
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1: Setup (T001–T002).
2. Phase 2: Foundational (T003–T008). The lockfile and tool checksums come from hosted jobs.
3. Phase 3: US1 (T009–T014).
4. **STOP and VALIDATE**: quickstart.md Scenario 1 on hosted Actions. The MVP is a validated, reviewable root. It is **not** deployed: deployment waits for US2, the owner's bootstrap and O-1/O-4.

### Incremental Delivery

1. Setup + Foundational → pins and backend ready.
2. US1 → offline-valid cluster root (MVP).
3. US2 → CI identities in Terraform, plus the owner bootstrap script and hand-offs.
4. US3 → the AC-240-2 guardrail running in the hosted `repo` job.
5. Polish → hygiene, no-op migration evidence and the compliance review.

Every increment is offline and validated on hosted runners. Live changes happen only through the owner and the gated deploy.

---

## Notes

- [P] tasks touch different files and have no dependencies on incomplete tasks.
- The [Story] label maps each task to US1–US3 above.
- `validation.md`, `decisions.md` and `handoffs.md` are feature notes in this folder. Do not put secrets, plan contents, state or IAM member exports in them (G-2).
- Commit only when the user or coordinator asks. Merge only with explicit owner authorisation and after all gates pass (repository `AGENTS.md`).
