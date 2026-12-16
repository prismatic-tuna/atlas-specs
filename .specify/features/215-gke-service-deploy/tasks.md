---
description: "Task list for SPEC-215: Deploying services to GKE"
---

# Tasks: Deploying services to GKE

**Input**: Design documents from `.specify/features/215-gke-service-deploy/`

**Prerequisites**: plan.md, spec.md (symlink to the approved `specs/215-gke-service-deploy.md`, read-only), research.md, data-model.md, contracts/, quickstart.md

**Tests**: The spec makes its checks deliverables: `check-manifests.sh` (AC-215-2), `check-deploy-args.sh` (AC-215-3) and `shellcheck` (AC-215-4). They appear below as implementation tasks of the story they prove. No other test tasks are generated.

**Organization**: The spec has no numbered user stories. The stories below come from its four **Goals**, in the order they're listed, which is also their dependency order:

| Story | Spec goal                                                                                        | Priority  |
| ----- | ------------------------------------------------------------------------------------------------ | --------- |
| US1   | api-gateway and auth-service run on GKE, hardened by default                                     | P1 🎯 MVP |
| US2   | A deploy changes only the image digests it is given and waits until every service has rolled out | P2        |
| US3   | After every deploy, one script proves each service is up and healthy                             | P3        |
| US4   | Adding a service later means adding one manifest file, with no change to the scripts             | P4        |

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: Which user story the task belongs to (US1–US4)
- Field citations take the form `data-model.md` → `Entity.field` and point to the canonical rule. Tasks don't restate those rules. They state a constraint only when it adds to or narrows the canonical one.

## Execution rules (apply to every task)

- Write only under `infra/gcp/gke/`. Don't change `infra/gke/`, any workflow, the app code or `spec.md`.
- **Don't run builds, tests, linters, `kubectl` or `kubeconform` on agent compute or against the shared GKE cluster.** All checks run on GitHub-hosted Actions runners (constitution G-1, `AGENTS.md`). If hosted Actions isn't available, queue or escalate.
- No GCP configuration change is planned. If one turns out to be needed (for example a Workload Identity binding), stop and follow `infra/atlas-terraform/AGENTS.md`.
- Never put a version, checksum or Kubernetes version into the repo unless it comes from an official source or from the owner (research R1, R6).
- This task list grants no merge or deploy authority (G-5).

## Path Conventions

Everything is delivered under `infra/gcp/gke/` at the repository root (plan.md → Project Structure).

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Directory layout and pinned tool versions

- [ ] T001 Create the directories `infra/gcp/gke/`, `infra/gcp/gke/manifests/` and `infra/gcp/gke/checks/`, plus an empty, non-executable `infra/gcp/gke/checks/.gitkeep` (spec Design → Files)
- [ ] T002 [P] Create `infra/gcp/gke/tools.env` with exactly the six keys in `contracts/tools-env.md`: `KUBECTL_VERSION`, `KUBECTL_SHA256`, `KUBECONFORM_VERSION`, `KUBECONFORM_SHA256`, `KUBERNETES_VERSION` and `KUBECONFORM_SCHEMA_LOCATION`. Use plain `KEY=value` lines with no expansions. Take the values from the official checksum files (`dl.k8s.io` `.sha256`, kubeconform release `CHECKSUMS`), read in a GitHub-hosted job or supplied by the owner. `KUBERNETES_VERSION` comes from the owner, from approved-deploy output (research R1). Pin `KUBECONFORM_SCHEMA_LOCATION` to a commit SHA. If any value isn't available yet, leave this task open and escalate. Don't guess.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The namespace and identities that every service manifest, `deploy.sh` and `verify.sh` depend on

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T003 Create `infra/gcp/gke/manifests/namespace.yaml` with a `v1` Namespace and two `v1` ServiceAccounts in it, per `data-model.md` → `Namespace.metadata.name`, `Namespace.labels[pod-security.kubernetes.io/enforce]`, `Namespace.labels[pod-security.kubernetes.io/warn]`, `ServiceAccount.atlas-gateway.automountServiceAccountToken` and `ServiceAccount.atlas-auth.automountServiceAccountToken`. Add no `istio-injection` label and no Workload Identity annotation (research R7; data-model ServiceAccount note).

**Checkpoint**: Namespace and identities defined. User story work can begin.

---

## Phase 3: User Story 1 - Hardened service manifests (Priority: P1) 🎯 MVP

**Goal**: One hardened, single-replica, `Recreate` Deployment and one `ClusterIP` Service per service. Each uses `${IMAGE}`, and a CI policy check proves it (R-215-1 to R-215-5, R-215-8 to R-215-10).

**Independent Test**: On a GitHub-hosted runner, `infra/gcp/gke/check-manifests.sh` exits 0 with a kubeconform summary of 0 invalid and 0 errors, and prints a `PASS` line per policy. In a scratch branch, changing one Deployment to `replicas: 2` makes it exit non-zero with `FAIL` (quickstart §1, AC-215-1, AC-215-2).

### Implementation for User Story 1

- [ ] T004 [P] [US1] Create `infra/gcp/gke/manifests/api-gateway.yaml` with one `apps/v1` Deployment and one `v1` Service, both named `api-gateway` in namespace `atlas`, following the spec's Design manifest and `contracts/manifest-contract.md`. Field rules: `data-model.md` → `Deployment.spec.replicas`, `Deployment.spec.strategy.type`, `Deployment.spec.selector.matchLabels.app`, `Deployment.template.spec.serviceAccountName`, `Deployment.template.spec.automountServiceAccountToken`, `Deployment.template.spec.securityContext.runAsNonRoot`, `Deployment.template.spec.securityContext.seccompProfile.type`, `Deployment.containers[app].image`, `Deployment.containers[app].securityContext`, `Deployment.containers[app].resources`, `Deployment.volume tmp`, `Service.spec.type`, `Service.spec.selector.app`, and the `api-gateway` row of `Per-service values` (SA, port, env, probes, requests/limit). Task-specific: the file contains no `${` other than the single `${IMAGE}`, and no tag or digest.
- [ ] T005 [P] [US1] Create `infra/gcp/gke/manifests/auth-service.yaml` with one `apps/v1` Deployment and one `v1` Service, both named `auth-service` in namespace `atlas`. It has the same field citations as T004 (`data-model.md` → `Deployment.*`, `Deployment.volume tmp`, `Service.spec.type`, `Service.spec.selector.app`), plus the `auth-service` row of `Per-service values` and `data-model.md` → `Secret auth-dev-seed.password` for the `DevSeed__Password` env var (`secretKeyRef` with `optional: true`). Add no readiness or liveness probe (D-215-3). Task-specific: the Service port carries `appProtocol: grpc`, and the file contains no `${` other than `${IMAGE}`.
- [ ] T006 [US1] Create `infra/gcp/gke/check-manifests.sh` (no arguments; `set -euo pipefail`; resolve paths from the script's own directory) per `contracts/ci-checks.md` step 1. It sources `tools.env`, exits non-zero if any key is empty (G-3), then runs `kubeconform -strict -summary -kubernetes-version "$KUBERNETES_VERSION" -schema-location "$KUBECONFORM_SCHEMA_LOCATION"` on `manifests/*.yaml`. It also sets up the YAML→JSON reader for steps 2–3. The default is `kubectl create --dry-run=client -o json -f … | jq`. If the pinned `kubectl` needs API discovery for that, which can only be confirmed on a hosted runner, switch to the contract's fallback: a pinned `yq`, adding its version and SHA-256 keys to both `infra/gcp/gke/tools.env` and `contracts/tools-env.md`. Record the choice for the README (T018).
- [ ] T007 [US1] Add the per-Deployment policy checks to `infra/gcp/gke/check-manifests.sh` (`contracts/ci-checks.md` step 2). Each check enforces the rule cited in `data-model.md` → `Deployment.spec.replicas`, `Deployment.spec.strategy.type`, `Deployment.template.spec.automountServiceAccountToken`, `Deployment.template.spec.securityContext.runAsNonRoot`, `Deployment.template.spec.securityContext.seccompProfile.type`, `Deployment.containers[app].image`, `Deployment.containers[app].securityContext` and `Deployment.containers[app].resources`, applied to every container, and prints one `PASS`/`FAIL <policy> <object>` line per check, exiting on the first `FAIL`.
- [ ] T008 [US1] Add the cross-file policy checks to `infra/gcp/gke/check-manifests.sh` (`contracts/ci-checks.md` step 3). It fails on any `kind: Ingress` or `kind: Gateway`, and on any Service whose `data-model.md` → `Service.spec.type` is `LoadBalancer` or `NodePort`. It also fails on any `@sha256:` or image tag in any file. Each non-namespace manifest must define exactly one Deployment and one Service, both named by the file basename, per `contracts/manifest-contract.md`, and no `${` may appear other than `${IMAGE}`.

**Checkpoint**: US1 is complete when `check-manifests.sh` and its negative case pass on a hosted runner.

---

## Phase 4: User Story 2 - Digest-only deploy that waits for rollout (Priority: P2)

**Goal**: `deploy.sh KUBE_CONTEXT <service>=<image> ...` refuses any bad argument before calling `kubectl`. It then applies the namespace and each manifest with its digest and waits up to 180 s per rollout (R-215-5 to R-215-7, R-215-13, R-215-14).

**Independent Test**: On a GitHub-hosted runner, `infra/gcp/gke/check-deploy-args.sh` exits 0. Every case in `contracts/ci-checks.md` reports `PASS`, and the `kubectl` stub's marker file never appears (quickstart §2, AC-215-3). The live idempotency check (AC-215-6) is covered in T021.

### Implementation for User Story 2

- [ ] T009 [US2] Create `infra/gcp/gke/deploy.sh` (`set -euo pipefail`, never `set -x`) with only the argument-validation phase from `contracts/deploy-cli.md` and research R2 so far. It derives the service set from the sorted basenames of `manifests/*.yaml` other than `namespace.yaml`, relative to the script's own directory. It then validates every argument against `data-model.md` → `Deploy argument.service`, `Deploy argument.image` and `Deploy argument.set`, in the contract's order and with its exact stderr messages: usage, `Malformed argument:`, `Unknown service:`, `Repeated service:`, `Not a digest-pinned image for`, `Missing image for:`. All validation finishes before any `kubectl` call.
- [ ] T010 [US2] Complete `infra/gcp/gke/deploy.sh` with the effects from `contracts/deploy-cli.md`, after validation:
  - Source `tools.env` from the script's own directory and fail if it's missing or empty.
  - Compare `kubectl version --client -o json` `.clientVersion.gitVersion` with `v$KUBECTL_VERSION`.
  - `kubectl apply -f manifests/namespace.yaml`.
  - For each service in sorted order, replace `${IMAGE}` with a fixed-string Bash parameter expansion (not `sed`), refuse the result if it still contains `${`, and pipe it to `kubectl apply -f -`.
  - For each service, run `kubectl -n atlas rollout status deployment/<service> --timeout=180s`.
  - Every `kubectl` call passes `--context "$KUBE_CONTEXT"`.
  - Add no per-run annotations, so a re-run with the same digests is a no-op (AC-215-6).
  - Print only object names, digests and rollout lines, never rendered manifests (R-215-13).
- [ ] T011 [P] [US2] Create `infra/gcp/gke/check-deploy-args.sh` (no arguments; `set -euo pipefail`) per `contracts/ci-checks.md`. It puts a stub `kubectl` in a `mktemp -d` directory first on `PATH`; the stub writes a marker file and exits 99. It runs `deploy.sh ctx …` for each case (tagged image, tag + digest, missing service, unknown service, repeated service, malformed) and asserts a non-zero exit with no marker file. It builds the valid argument set from `manifests/` instead of hard-coding it, and uses fake registries and digests (for example `r.example`, 64 × `a`). It prints a `PASS`/`FAIL <case>` line per case and cleans up through a `trap`. It depends only on T009's validation phase.

**Checkpoint**: US2 is complete when `check-deploy-args.sh` passes on a hosted runner. A live deploy still waits on T021.

---

## Phase 5: User Story 3 - Post-deploy verification (Priority: P3)

**Goal**: After every deploy, `verify.sh KUBE_CONTEXT` proves availability, digests, Pod Security, health over `port-forward` and no exposure. It then runs `checks/*.sh` (R-215-11 to R-215-14).

**Independent Test**: `shellcheck` passes on `verify.sh` on a hosted runner (AC-215-4). The functional proof is AC-215-5: `verify.sh` prints `PASS` for checks 0–7 inside an approved deploy (quickstart §4, T021). That is blocked until plan Open dependencies 1, 3 and 4 are resolved.

### Implementation for User Story 3

- [ ] T012 [US3] Create `infra/gcp/gke/verify.sh` (`set -euo pipefail`, never `set -x`; the only argument is `KUBE_CONTEXT`, which must be non-empty) with its shared parts:
  - `PASS`/`FAIL <check-id> <object>` output helpers that exit on the first `FAIL`.
  - One `trap` that kills every background `port-forward` on any exit.
  - Every `kubectl` call passes `--context "$KUBE_CONTEXT"`.
  - Check 0 from `contracts/verify-cli.md`: the `kubectl` client equals `v$KUBECTL_VERSION`, and the server minor version equals the minor of `KUBERNETES_VERSION`, read from `tools.env` in the script's directory (research R1).
- [ ] T013 [US3] Add checks 1–3 from `contracts/verify-cli.md` to `infra/gcp/gke/verify.sh`, covering everything in namespace `atlas` (research R5):
  - Check 1: every service in `manifests/` has a Deployment, and every Deployment has `status.availableReplicas == spec.replicas`. An empty or unreadable namespace fails.
  - Check 2: every container and init container of every Running pod reports an image containing `@sha256:`.
  - Check 3: the namespace label matches `data-model.md` → `Namespace.labels[pod-security.kubernetes.io/enforce]`.
- [ ] T014 [US3] Add the health checks 4–5 from `contracts/verify-cli.md` and research R4 to `infra/gcp/gke/verify.sh`. Each check starts `kubectl port-forward --address 127.0.0.1 deploy/<name> :<port>` in the background, reads the chosen local port from its output, and waits with bounded retries. The ports come from `data-model.md` → `Per-service values`.
  - api-gateway: `curl -fsS` `/healthz`, and the body must equal `{"status":"ok"}` after whitespace is removed.
  - auth-service: `curl -fsS --http2-prior-knowledge -o /dev/null -w '%{http_version} %{http_code}'` must equal `2 200`.
  - Print no response bodies other than the expected payload.
- [ ] T015 [US3] Add the final checks to `infra/gcp/gke/verify.sh`:
  - Check 6: fail if any Service in `atlas` has a `data-model.md` → `Service.spec.type` of `LoadBalancer` or `NodePort`.
  - Check 7: run each file from `find checks -maxdepth 1 -name '*.sh' -type f -perm -u+x`, sorted with `LC_ALL=C`, as `"$check" "$KUBE_CONTEXT"`, and fail on the first non-zero exit. Ignore non-executable files such as `.gitkeep` (R-215-12, `contracts/verify-cli.md` extra-check contract).

**Checkpoint**: US3 is complete when it is lint-clean on a hosted runner. Live proof waits on T021.

---

## Phase 6: User Story 4 - Add a service with one manifest file (Priority: P4)

**Goal**: Adding `manifests/<new>.yaml` makes `deploy.sh` require `<new>=<image>`, and `verify.sh` covers its Deployment and digests, with no script edit (D-215-4, D-215-6).

**Independent Test**: On a hosted runner, the extra case in `check-deploy-args.sh` passes: in a temporary copy that has one extra manifest, `deploy.sh` refuses to run without that service's image and never calls `kubectl`.

### Implementation for User Story 4

- [ ] T016 [US4] Extend `infra/gcp/gke/check-deploy-args.sh` with an "added service" case. It copies `deploy.sh`, `tools.env` and `manifests/` into a `mktemp -d` tree and adds `manifests/zz-probe.yaml`, a copy of `api-gateway.yaml` renamed to `zz-probe`. It then asserts that `deploy.sh` with only the existing services fails with `Missing image for: zz-probe` and that the `kubectl` stub's marker is absent. This adds to the cases in `contracts/ci-checks.md`; it doesn't replace any.
- [ ] T017 [P] [US4] Review `infra/gcp/gke/deploy.sh` and `infra/gcp/gke/verify.sh` for hard-coded service names or counts. The only service names allowed are those in `verify.sh` checks 4–5, which R-215-11 requires. Replace any other occurrence with the set derived from `manifests/` (`contracts/manifest-contract.md`).

**Checkpoint**: All four stories are implemented and their CI-level checks are defined.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Documentation, hygiene, hosted-CI validation and the owner-gated live acceptance

- [ ] T018 [P] Create `infra/gcp/gke/README.md` covering:
  - What runs, and how to reach it with `port-forward` (spec Usage).
  - How the owner creates the optional Secret, per `data-model.md` → `Secret auth-dev-seed.password`. It never goes in Git.
  - How to add a service: one manifest, its ServiceAccount in `namespace.yaml`, and an optional `checks/NN-<service>.sh`.
  - The YAML reader chosen in T006.
  - The `tools.env` install pattern (research R6).
  - A **"Do not run against the live cluster before cutover"** section listing the research R7 conflicts, and the plan's Open dependencies 1–4.
- [ ] T019 Audit `infra/gcp/gke/deploy.sh`, `infra/gcp/gke/verify.sh`, `infra/gcp/gke/check-manifests.sh` and `infra/gcp/gke/check-deploy-args.sh` for R-215-13 output hygiene and fail-closed behavior. Look for:
  - `set -x`
  - `kubectl config view`, `get secret` or `env`/`printenv` output
  - unquoted variables
  - a missing `--context`
  - a `tools.env` key that is used without first being checked as non-empty

  Fix what you find by reading the code. Don't run anything locally.

- [ ] T020 Hand quickstart §1–3 (`.specify/features/215-gke-service-deploy/quickstart.md`) to hosted CI. No workflow runs the new scripts yet, and changing workflows is out of scope (plan Open dependency 3). Ask the workflow owner for a GitHub-hosted job that installs the tools from `infra/gcp/gke/tools.env` and runs `check-manifests.sh`, `check-deploy-args.sh`, and `shellcheck` v0.11.0 on `infra/gcp/gke/*.sh` and `infra/gcp/gke/checks/*.sh`. Record the run links. If hosted Actions isn't available, queue or escalate. Never use agent compute instead.
- [ ] T021 Owner-gated live acceptance of `infra/gcp/gke/deploy.sh` and `infra/gcp/gke/verify.sh` (quickstart §4–5, AC-215-5, AC-215-6), run only inside the approved `GKE deploy` workflow, after these are resolved:
  - Open dependency 1: api-gateway serves `GET /readyz`.
  - Open dependency 2: images are pushed by digest from the owner's chosen build path.
  - Open dependency 4: the owner approves the cutover from `infra/gke/`.

  Record the `verify.sh` output, then the Deployment generations before and after a second deploy with the same digests, which must be unchanged. This task grants no deploy or merge authority. If it isn't approved, it stays open.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies. T002 is blocked on official values or the owner supplying them.
- **Foundational (Phase 2)**: Depends on T001. Blocks all user stories.
- **US1 (Phase 3)**: Depends on Phase 2. T006 also needs T002 for `tools.env`.
- **US2 (Phase 4)**: Depends on Phase 2. Its independent test needs US1's manifest **files** (T004, T005) so the service set exists, and T010 needs T002.
- **US3 (Phase 5)**: Depends on Phase 2 and T002. It can be written in parallel with US1 and US2. Its live proof (T021) needs US1 and US2.
- **US4 (Phase 6)**: Depends on US2 (T009 to T011) and US3 (T015, for the T017 review).
- **Polish (Phase 7)**: T018 and T019 come after US1 to US4. T020 comes after T019. T021 comes after T020 and the external Open dependencies.

### User Story Dependencies

```text
Setup ─▶ Foundational ─▶ US1 (P1) ─▶ US2 (P2) ─▶ US4 (P4)
                     └──▶ US3 (P3) ───────────────▲
US1 + US2 + US3 ─▶ T021 live acceptance (owner-gated)
```

### Within Each Story

- US1: manifests (T004, T005) ─▶ T006 ─▶ T007 ─▶ T008 (all three edit the same file)
- US2: T009 ─▶ T010; T011 needs only T009
- US3: T012 ─▶ T013 ─▶ T014 ─▶ T015 (same file)
- US4: T016 needs T011; T017 needs T010 and T015

### Parallel Opportunities

- T002 runs alongside T001's follow-on work, since `tools.env` is independent of the manifests.
- T004 and T005 are separate manifest files.
- T010 and T011: `deploy.sh` effects and the argument-refusal check are separate files.
- US3 (T012 to T015) can run alongside US1 and US2, since `verify.sh` is its own file.
- T017 and T018 are a review and the README.

---

## Parallel Example: User Story 1

```bash
# After T003, write both service manifests together:
Task: "Create infra/gcp/gke/manifests/api-gateway.yaml (T004)"
Task: "Create infra/gcp/gke/manifests/auth-service.yaml (T005)"
```

## Parallel Example: User Story 2

```bash
# After T009 (validation phase of deploy.sh):
Task: "Complete apply and rollout in infra/gcp/gke/deploy.sh (T010)"
Task: "Create infra/gcp/gke/check-deploy-args.sh (T011)"
```

## Parallel Example: User Story 3 alongside US1 and US2

```bash
# verify.sh is independent of the deploy and manifest files:
Task: "Create infra/gcp/gke/verify.sh shared parts and check 0 (T012)"   # while US1/US2 proceed
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Phase 1 (T001, T002) and Phase 2 (T003).
2. Phase 3: the hardened manifests and `check-manifests.sh`.
3. **STOP and VALIDATE** on a hosted runner (T020, §1 only): the manifests validate and meet policy. Nothing touches the cluster.

### Incremental Delivery

1. US1: the manifests pass policy in CI (AC-215-1, AC-215-2).
2. US2: `deploy.sh` and the refusal check pass in CI (AC-215-3).
3. US3: `verify.sh` is lint-clean (AC-215-4).
4. US4: the added-service case passes in CI.
5. Polish: README, hygiene audit, and the hosted CI job (T020).
6. Owner-gated: an approved deploy proves AC-215-5 and AC-215-6 (T021).

### Known blockers (from plan.md → Open dependencies)

| Blocks | Dependency                                                                                                       | Owner                    |
| ------ | ---------------------------------------------------------------------------------------------------------------- | ------------------------ |
| T002   | Official `kubectl`/`kubeconform` versions and SHA-256, and the cluster's Kubernetes version                      | owner / hosted job       |
| T020   | No workflow job runs the new CI scripts                                                                          | workflow owner           |
| T021   | api-gateway `GET /readyz` is missing; build paths differ from the spec; cutover from `infra/gke/` isn't approved | api-gateway owner, owner |

---

## Notes

- [P] tasks touch different files and have no dependencies on incomplete tasks.
- Every task's file path is under `infra/gcp/gke/`. T006 may also update `contracts/tools-env.md` in this feature folder, and T020/T021 refer to `quickstart.md`.
- `spec.md` is the approved spec. Don't edit it. If implementation finds a conflict with it, escalate.
- Don't commit or merge without explicit owner authorization.
