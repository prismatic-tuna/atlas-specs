# Implementation Plan: Service-to-service mTLS

**Branch**: `250-mtls` (feature folder; branch not read, no git run) | **Date**: 2026-12-14 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/250-mtls.md` (via the `spec.md` symlink; read-only). User input: "Use the Stack field and Design section of spec.md as the technical context."

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

Encrypt and mutually authenticate every call inside namespace `atlas`, issue
every workload identity from Google Certificate Authority Service (CAS), and
authorise api-gateway → auth-service by workload identity and exact RPC path.
Applications keep speaking plaintext HTTP/2 on loopback to their own sidecar;
the sidecars do mTLS. The feature has four parts:

- **CAS (Terraform)**: `infra/gcp/terraform/cas.tf` adds, to the existing
  Terraform root, the Private CA API, one `DEVOPS`-tier pool with a 24 h
  maximum lifetime and a CEL constraint that only admits SPIFFE URIs under
  `spiffe://cluster.local/ns/` and `*.svc` DNS names, one self-signed EC P-256
  root CA (deletion safeguards on), a Google service account for the
  in-cluster issuer, and two additive IAM members (pool
  `certificateRequester`, Workload Identity user). Outputs `cas_pool`,
  `cas_root_ca`, `cas_issuer_service_account` feed the install.
- **Mesh install**: `infra/gcp/gke/install-mesh.sh KUBE_CONTEXT` installs,
  with Helm and pinned chart versions and image digests, cert-manager v1.21.3,
  google-cas-issuer v0.15.0, istio-csr v0.20.0 and Istio 1.32.1 (`base`,
  `cni`, `istiod`) with `ENABLE_CA_SERVER=false` and `caAddress` pointing at
  istio-csr. It applies `mesh/istio-system-quota.yaml` (lets `istio-cni-node`
  run outside `kube-system` on GKE) and `mesh/cas-issuer.yaml`, creates the
  trust bundle once from the CAS root (never overwrites it), labels
  namespace `atlas` for injection and applies `mesh/mesh-policy.yaml`, all
  before the workload deploy runs.
- **Policy**: `mesh/mesh-policy.yaml` holds `PeerAuthentication` STRICT,
  a namespace-wide default-deny `AuthorizationPolicy`, one ALLOW policy on
  `app: auth-service` for principal `cluster.local/ns/atlas/sa/atlas-gateway`
  on `POST` to the ten exact `/atlas.auth.v1.AuthService/<Method>` paths, and
  two `Sidecar` resources: auth-service's sidecar forwards inbound port 5001
  to `127.0.0.1:5001`; api-gateway's sidecar listens on `127.0.0.1:5001` and
  carries the call to auth-service over mTLS (R-250-5).
- **Proof and production mode**: `infra/gcp/gke/checks/mesh.sh KUBE_CONTEXT`,
  run by `verify.sh` after every deploy, performs twelve checks (the eight of
  R-250-7, the trust-bundle check of R-250-8, AC-250-3, and two configuration
  checks). AuthService gains a `Mesh` transport mode that requires the
  sidecar's forwarded peer identity on every RPC and a `Production`
  environment that only starts in that mode; it is switched on only after
  `checks/mesh.sh` has passed with the mode enabled in Development.

Static checks (AC-250-1, shellcheck, Terraform validation, AuthService
tests) run on GitHub-hosted Actions. Live checks (AC-250-2, AC-250-3,
AC-250-4) run only inside owner-approved deploys (G-5).

## Technical Context

Source: the spec's **Stack** field and **Design** section, narrowed by its
**Out of scope** list. Resolutions are in [research.md](research.md).

**Language/Version**: Bash (GNU bash 5 on GitHub-hosted Ubuntu runners); Kubernetes and Istio YAML (`security.istio.io/v1`, `networking.istio.io/v1`, `cas-issuer.jetstack.io/v1beta1`, `v1`); Terraform 1.13.5 with `hashicorp/google` 6.50.0 (the existing root's pins); C# on .NET 10 for the AuthService change.

**Primary Dependencies**:

- Istio 1.32.1 (`base`, `cni`, `istiod` charts), cert-manager v1.21.3, istio-csr v0.20.0, google-cas-issuer v0.15.0 (R-250-1). Installed with `helm` (pinned on the deploy runner); every image pinned by digest through chart values (research R-3).
- Google CAS (`privateca.googleapis.com`), DevOps tier (R-250-2).
- `istioctl` 1.32.1 for `analyze` (AC-250-1) and `proxy-config secret` (certificate checks).
- `kubectl`, `gcloud`, `jq`, `openssl` on the deploy runner, pinned by version (research R-11, open item O-1).
- `kubeconform` with a pinned CRD schema catalog (AC-250-1), `shellcheck` on hosted CI.
- ASP.NET Core gRPC interceptor and options validation in AuthService; xUnit with `WebApplicationFactory` for its tests.

**Storage**: N/A in the cluster. Terraform state lives in the existing GCS backend. CAS keeps the root key in a Google-managed HSM-backed key; DevOps tier stores no issued certificates.

**Testing**: `infra/gcp/gke/check-mesh.sh` (AC-250-1 plus shellcheck) on the `repo` job; `terraform validate` and the existing additive-IAM check on `infra/gcp/terraform/`; new AuthService transport tests in the existing .NET test job. Live: `checks/mesh.sh` through `verify.sh` in the approval-gated deploy (AC-250-2, AC-250-3), and one owner-approved negative run (AC-250-4). Scenarios in [quickstart.md](quickstart.md).

**Target Platform**: The existing private GKE Standard cluster (Workload Identity, Dataplane V2) and its Terraform root `infra/gcp/terraform/`; namespace `atlas` with service accounts `atlas-gateway` and `atlas-auth`.

**Project Type**: Infrastructure configuration, operational scripts, and one service code change.

**Performance Goals**: `install-mesh.sh` waits at most 5 min per Helm release and 180 s per rollout. `checks/mesh.sh` finishes in under 10 min, bounds every RPC with a 3 s deadline, and fails itself after 45 min so probes are never swept under a running check (research R-8).

**Constraints**:

- R-250-1 to R-250-8; D-250-1 (mesh-level mTLS, no app TLS); D-250-2 (CAS, not Istio's CA).
- No privileged init containers: Istio CNI, never `istio-init` (R-250-1, AC-250-3); fits the namespace's Pod Security `baseline`.
- Certificates: SPIFFE `spiffe://cluster.local/ns/<ns>/sa/<sa>`, ≤ 24 h (R-250-2).
- Fail closed: missing inputs, tools or objects exit non-zero; AuthService refuses to start in Production unless the mesh mode is configured (G-3).
- Never print Secrets, tokens, private keys or kubeconfig; certificate checks print SAN URIs and fingerprints only (G-2).
- Images by digest, tools and charts by version (G-7).
- Additive IAM only; no Google-managed identity named (G-4).
- Root CA rotation is out of band; install never overwrites the trust bundle (R-250-8).

**Scale/Scope**:

- 1 Terraform file (6 resources, 3 outputs).
- 3 mesh manifests (1 issuer, 1 quota, 6 policy objects), 1 install script, 1 post-deploy check (12 checks), 1 CI check script.
- 2 AuthService source files changed or added, 1 test file.
- 2 meshed workloads now; 1 allowed caller, 10 allowed RPC paths.

All items resolved; no NEEDS CLARIFICATION remains (see [research.md](research.md)). Cross-artifact dependencies are recorded for the owner under _Open items_.

## Constitution Check

_GATE: Must pass before Phase 0 research. Re-check after Phase 1 design._

| Rule                       | Pre-research           | Post-design            | Notes                                                                                                                                                                                                                                                                                                                                                                                          |
| -------------------------- | ---------------------- | ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G-1 Hosted CI only         | ⚠ Pass with dependency | ⚠ Pass with dependency | AC-250-1, shellcheck, `terraform validate` and AuthService tests run on GitHub-hosted Actions. `check-mesh.sh` needs pinned `kubeconform`, `istioctl` and `shellcheck` on the `repo` job (O-1). Live checks run on the deploy runner, never on local compute or inside the cluster by hand.                                                                                                    |
| G-2 No secrets in Git      | Pass                   | Pass                   | No keys exist in Git or the cluster: the root key stays in CAS; workload keys are generated in each sidecar. The issuer uses Workload Identity, not a key. The trust bundle holds only the public root. Scripts print fingerprints and SAN URIs, never Secret contents.                                                                                                                        |
| G-3 Fail closed            | Pass                   | Pass                   | STRICT mTLS plus default deny; only one ALLOW rule. Scripts exit `2` on missing env or tools, `1` on any failed check. `install-mesh.sh` refuses to continue if the bundle lacks the CAS root. AuthService refuses Production without `AuthTransport:Mode=Mesh`, and in Mesh mode rejects any RPC without an allowed peer identity.                                                            |
| G-4 Additive cloud IAM     | Pass                   | Pass                   | `cas.tf` uses `google_privateca_ca_pool_iam_member` and `google_service_account_iam_member` only. No Google-managed identity is named. The deployer needs CAS admin rights through the bootstrap (O-2).                                                                                                                                                                                        |
| G-5 Approval gates         | Pass                   | Pass                   | `install-mesh.sh`, Terraform apply and `checks/mesh.sh` run only inside the approval-gated deploy. The AC-250-4 negative run and the Production switch are separate owner-approved runs. No task applies anything by hand.                                                                                                                                                                     |
| G-6 One owner per contract | ⚠ Pass with dependency | ⚠ Pass with dependency | This feature owns `cas.tf`, `install-mesh.sh`, `mesh/`, `checks/mesh.sh`, `check-mesh.sh` and the AuthService transport mode. It adds one label to namespace `atlas` under its own server-side-apply field manager, without editing `manifests/namespace.yaml` (research R-6). The deploy workflow, the deployer's roles and the AuthService manifest env are owned elsewhere (O-1, O-2, O-4). |
| G-7 Reproducible builds    | ⚠ Pass with dependency | ⚠ Pass with dependency | Chart versions are pinned constants; every component image, including the injected `istio-proxy`, is set by digest (research R-3). Digests are read from the upstream releases at implementation time (O-3). Tools pinned on both runners (O-1). Terraform uses the root's lockfile.                                                                                                           |
| G-8 One spec, one concern  | Pass                   | Pass                   | The plan names artifacts (paths, objects, RPC paths), never other specs.                                                                                                                                                                                                                                                                                                                       |
| Execution & merge          | Pass                   | Pass                   | No builds, tests, cluster or cloud calls were run while planning. No merge authority is assumed.                                                                                                                                                                                                                                                                                               |

**Gate result**: PASS with four recorded dependencies and no unjustified violations.

## Open items (owner decision; do not block this plan)

- **O-1 Runner tools.** The `repo` job must install `kubeconform`, `istioctl`
  1.32.1 and `shellcheck`, pinned by version and checksum, so
  `check-mesh.sh` runs by the `check-*.sh` convention. The deploy runner
  must have `kubectl`, `helm`, `istioctl` 1.32.1, `gcloud`, `jq` and
  `openssl` pinned the same way, and call `install-mesh.sh` before the
  workload deploy with the `MESH_*` variables from the Terraform outputs.
  Both workflows are owned elsewhere; until the tools exist the scripts exit
  `2`.
- **O-2 Deployer rights.** The deploy identity needs to create CAS pools and
  CAs and set the pool's IAM (`roles/privateca.admin` on the project, as an
  additive member) and to enable `privateca.googleapis.com` (it already
  has `serviceusage.serviceUsageAdmin`). The bootstrap that grants deployer
  roles is owned elsewhere. The planner's `roles/viewer` must be confirmed to
  read CAS for `terraform plan`.
- **O-3 Image digests.** The digests for cert-manager (controller,
  webhook, cainjector, startupapicheck), google-cas-issuer, istio-csr,
  `istio/pilot`, `istio/proxyv2` and `istio/install-cni` at the pinned
  versions are filled in at implementation from the upstream release
  registries, in a hosted job, and recorded in `install-mesh.sh`.
- **O-4 AuthService manifest.** The auth-service Deployment manifest is owned
  elsewhere. The staged switch needs two changes there, each after a passing
  `checks/mesh.sh`: first `AuthTransport__Mode=Mesh` and
  `AuthTransport__AllowedPeers__0=spiffe://cluster.local/ns/atlas/sa/atlas-gateway`
  in Development, then `ASPNETCORE_ENVIRONMENT=Production` with the optional
  `DevSeed__Password` reference removed (research R-10).
- **O-5 Gateway in production.** The gateway's AuthService client refuses a
  plaintext channel when `NODE_ENV=production`, even on loopback. R-250-5
  needs app-level TLS settings unset, so the gateway's own production switch
  must allow plaintext to the loopback sidecar. That client is not in this
  feature; the gateway stays in Development here.
- **O-6 Other callers.** Default deny blocks every in-namespace call that has
  no ALLOW rule, including future services, scrapes and ingress. Each new
  caller needs its own reviewed ALLOW policy. Probes keep working because
  Istio rewrites HTTP probes to the sidecar agent.
- **O-7 AC-250-4 run.** The negative run briefly removes the gateway from the
  ALLOW policy in the live namespace, so gateway → auth calls fail for its
  duration (under 5 min). It needs an owner-approved window and a dispatch
  path in the deploy workflow (quickstart _Scenario 5_).
- **O-8 Gateway image runtime.** The RPC checks run Node's built-in `http2`
  module inside the gateway container and probe pods (research R-9). The
  plan assumes a distroless Node image with the binary at
  `/nodejs/bin/node`; the constant `GATEWAY_NODE` in `checks/mesh.sh` is
  confirmed against the image at implementation.

## Project Structure

### Documentation (this feature)

```text
.specify/features/250-mtls/
├── spec.md              # symlink → specs/250-mtls.md (read-only)
├── plan.md              # this file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── terraform-cas.md     # cas.tf resources, inputs, outputs
│   ├── install-mesh-cli.md  # install-mesh.sh environment, steps, exit codes
│   ├── mesh-check-cli.md    # checks/mesh.sh check IDs, method, output
│   ├── ci-check.md          # check-mesh.sh (AC-250-1)
│   └── auth-transport.md    # AuthService transport and production mode
└── tasks.md             # Phase 2 (/speckit-tasks; not created here)
```

### Source Code (repository root of the target workspace)

```text
infra/gcp/
├── terraform/
│   └── cas.tf                   # Private CA API, pool, root CA, issuer GSA, 2 IAM members, 3 outputs
└── gke/
    ├── install-mesh.sh          # env check → CAS root → cert-manager → issuer → bundle → istio-csr → Istio + CNI → namespace label → policy
    ├── check-mesh.sh            # CI: kubeconform + istioctl analyze on mesh/ (AC-250-1), shellcheck on both scripts
    ├── checks/
    │   └── mesh.sh              # 12 post-deploy checks, run by verify.sh
    └── mesh/
        ├── cas-issuer.yaml      # GoogleCASIssuer istio-ca (placeholders filled at install)
        ├── istio-system-quota.yaml  # ResourceQuota for system-node-critical pods
        └── mesh-policy.yaml     # PeerAuthentication, 2 AuthorizationPolicies, 2 Sidecars

apps/atlas-services/auth-service/
├── src/auth-service/
│   ├── Program.cs               # environment gate: Development, or Production only with Mesh mode
│   └── MeshTransport.cs         # AuthTransport options, validation, peer-identity interceptor
└── tests/auth-service-tests/
    └── MeshTransportTests.cs    # startup refusals and interceptor cases
```

**Structure Decision**: Use the spec's _Design → Files_ tree, plus two
additions recorded in Complexity Tracking: `check-mesh.sh` (AC-250-1 needs a
hosted check, and the `check-*.sh` convention is how CI finds one) and the
AuthService files the _Delivers_ row names as "AuthService production mode".
The current checkout has a legacy `infra/gke/` tree (with an earlier mesh
install and policy) and `infra/atlas-terraform/environments/gke/cas.tf`, and
a flat `apps/<name>/` layout; the target paths are `infra/gcp/` and
`apps/atlas-services/` (tasks T001). The legacy files are reference only and
are not edited.

## Complexity Tracking

| Violation                                                   | Why Needed                                                                                                                              | Simpler Alternative Rejected Because                                                                                                                         |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `infra/gcp/gke/check-mesh.sh`, outside the spec's file tree | AC-250-1 must run on hosted CI (G-1) and the `repo` job finds checks by the `check-*.sh` name                                           | A script inside `mesh/` would be picked up by kubeconform as input and isn't found by the convention; editing the workflow is outside this feature (G-6).    |
| Helm as the installer                                       | The four pinned components ship as Helm charts; cert-manager, istio-csr and the CAS issuer have no other supported install              | Raw rendered manifests in Git would add thousands of generated lines outside the tree and drift from the pinned chart; `istioctl install` covers Istio only. |
| `jq` and `openssl` on the deploy runner                     | Certificate SANs, lifetimes and chain checks, and CertificateRequest issuer refs, are JSON and X.509                                    | `kubectl -o jsonpath` cannot filter arrays with conditions or decode certificates; parsing PEM in Bash is brittle.                                           |
| `AuthTransport` peer check inside AuthService               | R-250-6 says Production runs only when the mesh enforces R-250-3/R-250-4; the app cannot read cluster policy (no service-account token) | A startup flag alone would let a misconfigured mesh pass unnoticed; reading policy from the Kubernetes API needs a token and RBAC the service must not have. |
