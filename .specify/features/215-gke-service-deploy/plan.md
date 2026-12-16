# Implementation Plan: Deploying services to GKE

**Branch**: `215-gke-service-deploy` | **Date**: 2026-12-14 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/features/215-gke-service-deploy/spec.md`
(a symlink to `specs/215-gke-service-deploy.md`, the approved spec; not edited by this plan)

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Run api-gateway and auth-service in the `atlas` namespace on the existing
private GKE Standard cluster: one hardened, single-replica, `Recreate`
Deployment and one `ClusterIP` Service per service. Expose nothing publicly.
Deliver everything under `infra/gcp/gke/`:

- Plain manifests, one file per service, each with a single `${IMAGE}`
  placeholder.
- `deploy.sh`, which takes `service=image@sha256:…` pairs. It derives the
  service set from the manifest file names, validates every argument before
  any `kubectl` call, applies the namespace and then each service, and waits
  up to 180 s for each rollout.
- `verify.sh`, which checks availability, digests, Pod Security, and health
  over `kubectl port-forward`, then runs `checks/*.sh`.
- `tools.env` with pinned `kubectl` and `kubeconform`.
- Two CI check scripts: a manifest policy check and an argument-refusal check
  with a stubbed `kubectl`.

This adds no Terraform or other GCP configuration change.

## Technical Context

Source: the spec's **Stack** field and **Design** section, checked against the
repository as it is today (see [research.md](research.md)).

**Language/Version**: Bash 5 (`set -euo pipefail`) for the scripts, Kubernetes YAML (`apps/v1`, `v1`) for the manifests

**Primary Dependencies**: `kubectl` and `kubeconform`, pinned with SHA-256 in `infra/gcp/gke/tools.env` (R-215-14); `curl` with HTTP/2 support; `shellcheck`, already pinned in `infra/atlas-terraform/scripts/install-tooling.sh`; coreutils, `sed` and `grep` from the hosted runner

**Storage**: N/A. Both services keep their state in memory; persistence is out of scope.

**Testing**:

- `kubeconform -strict` against the cluster's Kubernetes minor version (AC-215-1)
- `check-manifests.sh` (AC-215-2)
- `check-deploy-args.sh` with a `kubectl` stub that fails if called (AC-215-3)
- `shellcheck` (AC-215-4)
- `verify.sh` in the approval-gated deploy (AC-215-5, AC-215-6)

**Target Platform**: The private GKE Standard cluster `atlas` (REGULAR release channel, Workload Identity on). Scripts run on GitHub-hosted `ubuntu-24.04` runners (Linux x86-64).

**Project Type**: Infrastructure delivery: deployment manifests plus CLI scripts

**Performance Goals**: Each rollout finishes within its 180 s `rollout status` timeout (R-215-7). No throughput target: nothing is public.

**Constraints**:

- No `LoadBalancer`, `NodePort`, `Ingress` or `Gateway` objects.
- Images by digest only.
- Pod Security `baseline` enforced and `restricted` warned.
- Read-only root filesystem.
- Scripts print object names and check results only, never Secrets, tokens or kubeconfig contents.
- No secrets in Git.
- All checks run on hosted Actions only.

**Scale/Scope**: 2 services, 1 replica each, 3 manifests, 4 scripts, and one empty `checks/` directory. Adding a service means adding one manifest file.

**Resolved during Phase 0** (formerly NEEDS CLARIFICATION; see [research.md](research.md)):

- R1: The Kubernetes version kubeconform validates against
- R2: How `deploy.sh` finds the service set and substitutes `${IMAGE}`
- R3: Writable scratch space under a read-only root filesystem
- R4: Reaching a loopback-only HTTP/2 health endpoint
- R5: Which objects `verify.sh` checks
- R6: How CI installs the pinned tools
- R7: Living alongside the existing `infra/gke/` deploy path

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                              | Status                | How the design complies                                                                                                                                                                                                                                                                                                                                     |
| --------------------------------- | --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only                | PASS, with dependency | All checks are scripts that hosted runners execute. AC-215-5 and AC-215-6 run inside the approval-gated deploy. Nothing here depends on agent compute, the retired `atlas-sandbox` VM or the shared cluster for acceptance. **Dependency:** the spec delivers the two CI scripts but no workflow job that runs them; see research R6 and Open dependencies. |
| G-2 No secrets in Git             | PASS                  | The owner creates `auth-dev-seed` on the cluster; manifests only reference it, marked `optional: true`. Scripts print names and results only (R-215-13). `verify.sh` never reads Secret data.                                                                                                                                                               |
| G-3 Fail closed                   | PASS                  | `deploy.sh` refuses a missing, unknown, repeated or non-digest image before any apply. Both scripts stop on a `kubectl` client version mismatch. `verify.sh` stops at the first failure, and an empty or unreadable namespace counts as a failure. The optional seed Secret grants no access when it is missing: no seed user is created.                   |
| G-4 Additive cloud IAM            | PASS                  | No IAM change. Kubernetes service accounts carry no Workload Identity binding annotation in this feature.                                                                                                                                                                                                                                                   |
| G-5 Approval gates                | PASS                  | Live changes happen only when the approval-gated deploy calls `deploy.sh`. Merging this work deploys nothing.                                                                                                                                                                                                                                               |
| G-6 One owner per contract        | PASS                  | `/healthz` and `/readyz` belong to the service apps; this feature only consumes them. The deploy CLI contract belongs to `infra/gcp/gke/`.                                                                                                                                                                                                                  |
| G-7 Reproducible builds           | PASS                  | Images go in by digest (R-215-5). `kubectl` and `kubeconform` are pinned with checksums (R-215-14). The kubeconform schema source is pinned in `tools.env` (research R1).                                                                                                                                                                                   |
| G-8 One spec, one concern         | PASS                  | One concern: deploying services onto the cluster. The plan names artifacts, not other specs.                                                                                                                                                                                                                                                                |
| Atlas Execution and Merge         | PASS                  | Nothing runs on agent compute or against the shared cluster outside the approved deploy. This plan grants no merge or deploy authority.                                                                                                                                                                                                                     |
| `infra/atlas-terraform/AGENTS.md` | N/A, guarded          | No GCP API, IAM, network, cluster, CAS or registry change. If implementation finds one is needed (for example, a Workload Identity binding), it must be proposed in a PR under `infra/atlas-terraform/` and applied only through the `GKE deploy` workflow.                                                                                                 |

**Post-design re-check (after Phase 1)**: PASS. The contracts and data model
add no new exposure, identity or secret handling. Complexity Tracking stays
empty.

## Project Structure

### Documentation (this feature)

```text
.specify/features/215-gke-service-deploy/
├── spec.md              # symlink to specs/215-gke-service-deploy.md (approved, read-only)
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output
│   ├── deploy-cli.md
│   ├── verify-cli.md
│   ├── ci-checks.md
│   ├── manifest-contract.md
│   └── tools-env.md
└── tasks.md             # Phase 2 output (/speckit-tasks; NOT created here)
```

### Source Code (repository root)

```text
infra/gcp/gke/
├── README.md                # what runs, how to reach it, the seed Secret
├── tools.env                # KUBECTL_VERSION/SHA256, KUBECONFORM_VERSION/SHA256, KUBERNETES_VERSION, schema source
├── deploy.sh                # deploy.sh KUBE_CONTEXT <service>=<image@sha256:…> ...
├── verify.sh                # verify.sh KUBE_CONTEXT
├── check-manifests.sh       # CI: kubeconform + hardening/exposure policy
├── check-deploy-args.sh     # CI: deploy.sh refusals with a failing kubectl stub
├── checks/
│   └── .gitkeep
└── manifests/
    ├── namespace.yaml       # Namespace atlas (PSS labels), ServiceAccounts atlas-gateway, atlas-auth
    ├── api-gateway.yaml     # Deployment + ClusterIP Service, port 3000, probes /readyz and /healthz
    └── auth-service.yaml    # Deployment + ClusterIP Service, port 5001, no kubelet probe
```

**Structure Decision**: Use the spec's `infra/gcp/gke/` layout, which also
matches the target layout in `specs/README.md`. Leave the existing
`infra/gke/` directory, and the `GKE deploy` workflow that calls it, unchanged.
Switching the workflow over is out of scope for this spec (see research R7).

## Open dependencies (not resolvable inside this feature)

These sit outside this feature's write scope or outside the spec. The plan
records them and does not work around them.

1. **api-gateway has no `GET /readyz`.** `apps/api-gateway/src/server.ts`
   serves only `/healthz`. The spec assumes both routes exist. Until
   `/readyz` exists, the R-215-9 readiness probe never passes, the rollout
   times out and AC-215-5 cannot pass. The fix belongs to the api-gateway
   app.
2. **The image build paths differ from the spec's assumptions.** The spec
   expects `apps/atlas-services/{api-gateway,auth-service}/Dockerfile`, but
   today the images build from `infra/gke/images/*.Dockerfile`. Building
   images is out of scope, and this feature only consumes digests.
3. **No workflow runs the new scripts yet.** The `GKE deploy` workflow calls
   `infra/gke/deploy.sh` with four positional images, including the portals.
   It does not run the CI check scripts on pull requests either. AC-215-1 to
   AC-215-6 run only once a workflow calls the new scripts. The spec excludes
   the deploy workflow, so the owner must decide who changes it.
4. **Cutover from `infra/gke/` is a deliberate owner step.** It shares the
   `atlas` namespace and the Deployment names. See research R7 for the
   specific conflicts: the mesh injection label, sidecar image tags and the
   portal Deployments. Do not run the new scripts against the live cluster
   until that cutover is approved.

## Complexity Tracking

No Constitution Check violations; nothing to justify.
