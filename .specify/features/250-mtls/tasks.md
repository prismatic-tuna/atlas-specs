---
description: "Task list for 250-mtls: Service-to-service mTLS"
---

# Tasks: Service-to-service mTLS

**Input**: Design documents from `.specify/features/250-mtls/` (`spec.md` → `specs/250-mtls.md`, read-only)

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/ (`terraform-cas.md`, `install-mesh-cli.md`, `mesh-check-cli.md`, `ci-check.md`, `auth-transport.md`), quickstart.md

**Tests**: The spec does not ask for TDD. Its acceptance criteria are delivered as scripts (`check-mesh.sh`, `checks/mesh.sh`), so those are implementation tasks. The AuthService change gets unit tests in its existing suite (T032) because production mode is a fail-closed startup rule that has no other hosted check. Live checks run only inside owner-approved deploys.

**Organization**: The spec has no user stories. Its three Goals plus the AuthService deliverable map to four stories:

| Story | Goal                                                                               | Priority  | Independent test                                                                                                                                |
| ----- | ---------------------------------------------------------------------------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| US1   | Every internal call encrypted and mutually authenticated, identities issued by CAS | P1 🎯 MVP | `terraform validate` + additive-IAM check on `cas.tf`; `check-mesh.sh` green for `cas-issuer.yaml`, the quota and `install-mesh.sh` (hosted CI) |
| US2   | Authorisation by workload identity down to the exact RPC path                      | P2        | `check-mesh.sh` green including the policy rules and every negative case in quickstart.md _Scenario 1_ (AC-250-1)                               |
| US3   | Proof of these properties after every deploy                                       | P3        | `checks/mesh.sh` passes in an approved deploy (AC-250-2, AC-250-3) and fails as required in the negative run (AC-250-4)                         |
| US4   | AuthService production mode, only behind the enforcing mesh                        | P4        | `MeshTransportTests` green on hosted CI; staged switch passes `checks/mesh.sh` (quickstart.md _Scenario 4_)                                     |

US1 and US2 are validated statically. The first live deploy carries US1, US2 and US3 together, so the mesh never goes live without STRICT, default deny and the post-deploy proof.

## Execution rules (apply to every task)

- **Hosted CI only (G-1, AGENTS.md)**: kubeconform, istioctl analyze, shellcheck, Terraform validation and .NET tests run on GitHub-hosted Actions. Never on agent compute, the retired `atlas-sandbox` VM or the shared GKE cluster. If hosted Actions is unavailable, queue or escalate.
- **Gates (G-5, `infra/atlas-terraform/AGENTS.md`)**: never run Terraform apply, `install-mesh.sh` or `checks/mesh.sh` against live GCP or the cluster by hand. Live runs happen only through the approval-gated deploy, started and approved by the owner. No merges without explicit owner authorization.
- **Ownership (G-6)**: do not edit `.github/workflows/**`, the bootstrap, the root's other Terraform files, `infra/gcp/gke/manifests/**`, `verify.sh` or the gateway. Hand requests to their owners (T002–T005).
- **Secrets (G-2)**: never commit or print keys, tokens, PEM bodies, Secret data or kubeconfig. Certificate output is limited to SAN URIs, validity dates and fingerprints (research R-13).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: The user story the task belongs to (US1–US4)

## Path Conventions

Infrastructure paths are under `infra/gcp/` and the service under `apps/atlas-services/auth-service/` in the target workspace layout (plan _Project Structure_). See T001.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Confirm the preconditions and hand off the parts this feature does not own.

- [ ] T001 Confirm the checkout has the target layout: `infra/gcp/terraform/` (root with `project_id`, `region`, `cluster_name`, `deletion_protection` variables), `infra/gcp/gke/` with `verify.sh` running `checks/*.sh`, and `apps/atlas-services/auth-service/`. The current checkout has legacy `infra/gke/`, `infra/atlas-terraform/environments/gke/` and flat `apps/<name>/`; use their mesh files as reference only. If the target layout is missing, stop and escalate; do not remap paths or edit the legacy trees.
- [ ] T002 [P] Send the CI tool request to the owner of `.github/workflows/ci.yml` without editing it (plan O-1, research R-11): the `repo` job installs `kubeconform`, `istioctl` 1.32.1 and `shellcheck`, pinned by version and checksum, so `infra/gcp/gke/check-mesh.sh` runs by the `check-*.sh` convention.
- [ ] T003 [P] Send the deploy hand-off to the owner of `.github/workflows/gke-deploy.yml` without editing it (plan O-1, O-7): pinned `kubectl`, `helm`, `istioctl` 1.32.1, `gcloud`, `jq`, `openssl`; order Terraform apply → `infra/gcp/gke/install-mesh.sh "$KUBE_CONTEXT"` → workload deploy → `verify.sh`; the `MESH_*` variables (data-model.md `MeshEnv.MESH_PROJECT_ID`, `MeshEnv.MESH_REGION`, `MeshEnv.MESH_CA_POOL`, `MeshEnv.MESH_ROOT_CA`, `MeshEnv.MESH_CAS_ISSUER_SA`) from the Terraform outputs (data-model.md `CasOutputs.cas_pool`, `CasOutputs.cas_root_ca`, `CasOutputs.cas_issuer_service_account`) exported to both scripts; and a dispatch path for the AC-250-4 negative run (quickstart.md _Scenario 5_).
- [ ] T004 [P] Send the deployer-rights request to the bootstrap owner (plan O-2): an additive `roles/privateca.admin` member for the deployer identity, and confirmation that the planner's `roles/viewer` can read CAS for `terraform plan`.
- [ ] T005 [P] Send the manifest hand-off to the owner of `infra/gcp/gke/manifests/auth-service.yaml` (plan O-4) describing the two staged env changes from contracts/auth-transport.md; and note plan O-5 (gateway production client) and O-6 (default deny blocks new callers) to the gateway and platform owners. Record answers in the PR description.
- [ ] T006 Create the folder skeleton `infra/gcp/gke/mesh/` and confirm `infra/gcp/gke/checks/` exists.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The hosted static check that every manifest and script story extends.

**⚠️ CRITICAL**: No mesh manifest or script can be validated until this phase is complete.

- [ ] T007 Create `infra/gcp/gke/check-mesh.sh` skeleton per contracts/ci-check.md: `set -euo pipefail`, run from repo root, tool checks for `kubeconform`, `istioctl`, `shellcheck` (exit `2`), constant `CRD_CATALOG_REF` (catalog commit), finding format `<AC-id|policy|shellcheck> <file> <reason>`, exit codes `0`/`1`/`2`; a layout step that fails on any file in `infra/gcp/gke/mesh/` other than `cas-issuer.yaml`, `istio-system-quota.yaml`, `mesh-policy.yaml`; and a shellcheck step over `install-mesh.sh`, `check-mesh.sh` and `checks/mesh.sh` (each once it exists).
- [ ] T008 Add the AC-250-1 passes to `infra/gcp/gke/check-mesh.sh`: `kubeconform -strict -summary` over `infra/gcp/gke/mesh/*.yaml` with the default schemas plus the CRD catalog at `CRD_CATALOG_REF`, no `-ignore-missing-schemas`; then `istioctl analyze --use-kube=false` over the same files, failing on any `Error` or `Warning`.

**Checkpoint**: the hosted check exists; story manifests can be added and validated.

---

## Phase 3: User Story 1 — CAS-issued identities and mesh install (Priority: P1) 🎯 MVP

**Goal**: A CAS pool and root exist as Terraform resources, and one install script puts Istio with CNI, cert-manager, the CAS issuer and istio-csr on the cluster so every sidecar and istiod certificate comes from CAS.

**Independent Test**: on hosted CI, `terraform validate` and the root's additive-IAM check pass with `cas.tf`, and `infra/gcp/gke/check-mesh.sh` exits `0` with `cas-issuer.yaml`, `istio-system-quota.yaml` and a shellcheck-clean `install-mesh.sh`.

- [ ] T009 [P] [US1] Create `infra/gcp/terraform/cas.tf` per contracts/terraform-cas.md: `google_project_service.privateca`; `google_privateca_ca_pool.mesh` (data-model.md `CasPool.name`, `CasPool.location`, `CasPool.tier`, `CasPool.publishing_options.publish_ca_cert`, `CasPool.publishing_options.publish_crl`, `CasPool.issuance_policy.maximum_lifetime`, `CasPool.issuance_policy.allowed_key_types`, `CasPool.issuance_policy.baseline_values`, `CasPool.issuance_policy.identity_constraints.cel_expression`); `google_privateca_certificate_authority.mesh_root` (data-model.md `RootCa.pool`, `RootCa.certificate_authority_id`, `RootCa.type`, `RootCa.lifetime`, `RootCa.key_spec.algorithm`, `RootCa.config.x509_config.ca_options`, `RootCa.deletion_protection`, `RootCa.skip_grace_period`, `RootCa.ignore_active_certificates_on_deletion`), with a comment that the safeguards change only with owner approval.
- [ ] T010 [US1] Add the issuer identity and outputs to `infra/gcp/terraform/cas.tf`: `google_service_account.cas_issuer` (data-model.md `CasIssuerIdentity.google_service_account.cas_issuer.account_id`), `google_privateca_ca_pool_iam_member.cas_issuer_requester` (data-model.md `CasIssuerIdentity.pool_member.role`), `google_service_account_iam_member.cas_issuer_workload_identity` (data-model.md `CasIssuerIdentity.wi_member.role`, `CasIssuerIdentity.wi_member.member`) depending on the cluster resource; outputs `cas_pool`, `cas_root_ca`, `cas_issuer_service_account` (data-model.md `CasOutputs.cas_pool`, `CasOutputs.cas_root_ca`, `CasOutputs.cas_issuer_service_account`). Only `*_iam_member` resources (G-4).
- [ ] T011 [P] [US1] Create `infra/gcp/gke/mesh/cas-issuer.yaml`: GoogleCASIssuer (data-model.md `GoogleCASIssuer.metadata.name`, `GoogleCASIssuer.metadata.namespace`, `GoogleCASIssuer.spec.project`, `GoogleCASIssuer.spec.location`, `GoogleCASIssuer.spec.caPoolId`, `GoogleCASIssuer.credentials`) with a header comment that the placeholders are filled at install and the controller uses Workload Identity.
- [ ] T012 [P] [US1] Create `infra/gcp/gke/mesh/istio-system-quota.yaml`: ResourceQuota (data-model.md `IstioSystemQuota.metadata.name`, `IstioSystemQuota.metadata.namespace`, `IstioSystemQuota.spec.scopeSelector`, `IstioSystemQuota.spec.hard.pods`) with a comment explaining the GKE `system-node-critical` admission rule.
- [ ] T013 [P] [US1] Create `infra/gcp/gke/install-mesh.sh` skeleton per contracts/install-mesh-cli.md: `set -euo pipefail`, one argument `KUBE_CONTEXT` (data-model.md `MeshEnv.KUBE_CONTEXT`), required env with no defaults (data-model.md `MeshEnv.MESH_PROJECT_ID`, `MeshEnv.MESH_REGION`, `MeshEnv.MESH_CA_POOL`, `MeshEnv.MESH_ROOT_CA`, `MeshEnv.MESH_CAS_ISSUER_SA`), tool checks for `kubectl`, `helm`, `gcloud`, exit `2` before any call; `k()`/`h()` wrappers that always pass the context; version and digest constants (data-model.md `MeshVersions.ISTIO_VERSION`, `MeshVersions.CERT_MANAGER_VERSION`, `MeshVersions.ISTIO_CSR_VERSION`, `MeshVersions.CAS_ISSUER_VERSION`, `MeshVersions.*_DIGEST`; digests from plan O-3); and the runbook header comment from contracts/install-mesh-cli.md _Runbook notes_.
- [ ] T014 [US1] Add steps 1–6 to `infra/gcp/gke/install-mesh.sh` per contracts/install-mesh-cli.md: cluster reachability, CAS root read (fail if not PEM, never print it), namespaces and quota, cert-manager and google-cas-issuer Helm releases with images by digest and the Workload Identity annotation, and `cas-issuer.yaml` with the three placeholders replaced by Bash parameter expansion (fail on any other `${…}` token), then wait for Ready (data-model.md `GoogleCASIssuer.status.conditions[Ready]`).
- [ ] T015 [US1] Add step 7 (trust bundle) to `infra/gcp/gke/install-mesh.sh` per research R-7: create Secret `istio-root-ca` key `ca.pem` only when absent; when present, compare fingerprints and fail if the CAS root is missing; never overwrite (data-model.md `TrustBundle.secret`, `TrustBundle.containsRoot`).
- [ ] T016 [US1] Add steps 8–10 to `infra/gcp/gke/install-mesh.sh`: istio-csr (data-model.md `IstioCsrConfig.app.certmanager.issuer.name` / `.kind` / `.group`, `IstioCsrConfig.app.server.maxCertificateDuration`, `IstioCsrConfig.app.tls.rootCAFile`) and wait for `certificate/istiod`; `istio/base`, `istio/cni`, `istio/istiod` (data-model.md `IstiodConfig.env.ENABLE_CA_SERVER`, `IstiodConfig.global.caAddress`, `IstiodConfig.cni.enabled`, `IstiodConfig.global.platform`, `IstiodConfig.global.proxy.image`); rollouts of `istio-cni-node` and `istiod` (180 s); final summary line.
- [ ] T017 [US1] Validate on hosted CI: the PR's `repo` job runs `infra/gcp/gke/check-mesh.sh` (exit `0`, shellcheck clean on `install-mesh.sh`) and the existing Terraform validation and additive-IAM check pass with `infra/gcp/terraform/cas.tf`. Requires T002.

**Checkpoint**: CAS and installer are reviewable and statically proven; nothing is live yet.

---

## Phase 4: User Story 2 — Identity- and RPC-level authorisation (Priority: P2)

**Goal**: Namespace `atlas` is meshed, STRICT and default-deny before any workload starts, and only the gateway's identity may call the ten exact AuthService paths, through loopback sidecars.

**Independent Test**: `infra/gcp/gke/check-mesh.sh` exits `0` on hosted CI including the policy step, and each negative case in quickstart.md _Scenario 1_ exits `1` (AC-250-1).

- [ ] T018 [P] [US2] Create `infra/gcp/gke/mesh/mesh-policy.yaml` with: PeerAuthentication (data-model.md `PeerAuthentication.metadata.name`, `PeerAuthentication.metadata.namespace`, `PeerAuthentication.spec.mtls.mode`); default deny (data-model.md `AuthorizationPolicy default-deny.metadata.name`, `AuthorizationPolicy default-deny.metadata.namespace`, `AuthorizationPolicy default-deny.spec`); the allow rule (data-model.md `AuthorizationPolicy gateway-to-auth.metadata.name`, `AuthorizationPolicy gateway-to-auth.metadata.namespace`, `AuthorizationPolicy gateway-to-auth.spec.selector.matchLabels.app`, `AuthorizationPolicy gateway-to-auth.spec.action`, `AuthorizationPolicy gateway-to-auth.spec.rules`, `AuthorizationPolicy gateway-to-auth.spec.rules[0].from[0].source.principals`, `AuthorizationPolicy gateway-to-auth.spec.rules[0].to[0].operation.methods`, `AuthorizationPolicy gateway-to-auth.spec.rules[0].to[0].operation.ports`, `AuthorizationPolicy gateway-to-auth.spec.rules[0].to[0].operation.paths`); and both Sidecars (data-model.md `Sidecar auth-service.spec.workloadSelector.labels.app`, `Sidecar auth-service.spec.ingress[0].port`, `Sidecar auth-service.spec.ingress[0].defaultEndpoint`, `Sidecar api-gateway.spec.workloadSelector.labels.app`, `Sidecar api-gateway.spec.egress[0].port`, `Sidecar api-gateway.spec.egress[0].bind`, `Sidecar api-gateway.spec.egress[0].captureMode`, `Sidecar api-gateway.spec.egress[0].hosts`), with comments on loopback forwarding (R-250-5).
- [ ] T019 [US2] Add steps 11–12 to `infra/gcp/gke/install-mesh.sh` per research R-6: server-side apply of Namespace `atlas` with only the injection label, field manager `atlas-mesh` (data-model.md `MeshNamespaceLabel.Namespace.metadata.name`, `MeshNamespaceLabel.Namespace.metadata.labels["istio-injection"]`), then `kubectl apply -f mesh/mesh-policy.yaml`. Both run after Istio is ready and before the script returns, so the workload deploy that follows never starts a pod without them (R-250-3).
- [ ] T020 [US2] Add the policy step to `infra/gcp/gke/check-mesh.sh` per contracts/ci-check.md: from `kubeconform -output json` and fixed-string matching, fail unless `mesh-policy.yaml` matches data-model.md `PeerAuthentication.spec.mtls.mode`, `AuthorizationPolicy default-deny.spec`, `AuthorizationPolicy gateway-to-auth.spec.rules[0].from[0].source.principals` (exactly one), `AuthorizationPolicy gateway-to-auth.spec.rules[0].to[0].operation.paths` (exactly the ten, no `*`); and fail if `cas-issuer.yaml` has a `${…}` token other than the three in data-model.md `GoogleCASIssuer.spec.project` / `.spec.location` / `.spec.caPoolId`, or any credential field.
- [ ] T021 [US2] Validate on hosted CI: `infra/gcp/gke/check-mesh.sh` exits `0`, then run each negative case of quickstart.md _Scenario 1_ on a throwaway branch and record each finding in the PR. Requires T002.

**Checkpoint**: policy and installer are complete and statically proven; ready to be proven live by US3.

---

## Phase 5: User Story 3 — Proof after every deploy (Priority: P3)

**Goal**: One check script, run by `verify.sh` after every deploy, proves CAS issuance, the trust bundle, STRICT and default deny, the gateway's exact identity, the RPC allow-list, AuthService's own JWT check, and plaintext refusal.

**Independent Test**: `checks/mesh.sh` prints twelve `PASS` lines in an approved deploy, twice (AC-250-2, AC-250-3); in the negative run it exits `1` with `FAIL allowed-rpc` (AC-250-4).

- [ ] T022 [US3] Create `infra/gcp/gke/checks/mesh.sh` skeleton per contracts/mesh-check-cli.md (executable): `set -euo pipefail`, argument and env (data-model.md `MeshEnv.KUBE_CONTEXT`, `MeshEnv.MESH_PROJECT_ID`, `MeshEnv.MESH_REGION`, `MeshEnv.MESH_CA_POOL`, `MeshEnv.MESH_ROOT_CA`), tool checks for `kubectl`, `istioctl`, `gcloud`, `jq`, `openssl` (exit `2`), `k()` wrapper, `pass`/`fail` helpers and exit codes (data-model.md `MeshCheck.id`, `MeshCheck.line`, `MeshCheck.exit`), and the 2700 s self-timeout (research R-8).
- [ ] T023 [US3] Add checks 1–2 to `infra/gcp/gke/checks/mesh.sh`: `cas-issuer-ready` (data-model.md `GoogleCASIssuer.status.conditions[Ready]`) and `istio-ca-disabled` (data-model.md `IstiodConfig.env.ENABLE_CA_SERVER`, `IstiodConfig.global.caAddress`) from the istiod Deployment and mesh config.
- [ ] T024 [US3] Add a certificate helper and checks 3–4 to `infra/gcp/gke/checks/mesh.sh`: fetch the CAS root once with `gcloud privateca roots describe` into a `mktemp` file removed by `trap`; read each sidecar leaf with `istioctl proxy-config secret -o json` and `jq`; `certs-from-cas` (every CertificateRequest in `istio-system` and `cert-manager` uses `GoogleCASIssuer`/`cas-issuer.jetstack.io`, at least one exists; every leaf in `atlas` verifies with `openssl verify` against the root alone and satisfies data-model.md `WorkloadCertificate.lifetime` and `WorkloadCertificate.chain`); `trust-bundle-root` (data-model.md `TrustBundle.secret`, `TrustBundle.configMap`, `TrustBundle.containsRoot`), comparing SHA-256 fingerprints only (research R-13).
- [ ] T025 [US3] Add checks 5–7 to `infra/gcp/gke/checks/mesh.sh`: `namespace-mesh` (data-model.md `MeshNamespaceLabel.Namespace.metadata.labels["istio-injection"]`, `PeerAuthentication.spec.mtls.mode`, `AuthorizationPolicy default-deny.spec`); `sidecars-no-istio-init` over every non-probe pod's containers and init containers (AC-250-3); `gateway-spiffe-id` on a Ready, non-terminating api-gateway pod whose `app` container runs the deployed image, requiring data-model.md `WorkloadCertificate.uriSan` to be exactly the gateway's ID and the only URI SAN.
- [ ] T026 [US3] Add the RPC helper to `infra/gcp/gke/checks/mesh.sh` per research R-9: constant `GATEWAY_NODE` (plan O-8); `kubectl exec <pod> -c app -- "$GATEWAY_NODE" -e '<http2 script>' <address> <method>` sending an empty gRPC frame with a 3 s deadline and printing `grpc-status` or `conn-error`; read the gateway image from Deployment `api-gateway` and fail if it is not a digest. Then checks 8–10: `allowed-rpc` (`GetJwks`, up to 10 tries 3 s apart, expect `0`), `unlisted-rpc-denied` (`ListDevices`, expect `7`), `missing-jwt-rejected` (`GetMe`, expect `16`).
- [ ] T027 [US3] Add probes and checks 11–12 to `infra/gcp/gke/checks/mesh.sh`: per-run suffix, sweep of probe objects older than 1 h, creation of a throwaway ServiceAccount, a meshed probe pod with its own `Sidecar` (loopback egress to auth-service) and an unmeshed probe pod (`sidecar.istio.io/inject: "false"`), both with the gateway image and a Node keep-alive command, non-root and Pod Security `baseline`-compliant (data-model.md `ProbeObject.metadata.name`, `ProbeObject.metadata.labels["atlas.dev/verify-probe"]`, `ProbeObject.image`, `ProbeObject.lifetime`); wait Ready 180 s; `wrong-identity-denied` (expect `7`) and `plaintext-refused` (expect `conn-error`); `trap` cleanup; final line `All mesh checks passed.`
- [ ] T028 [US3] Re-run `infra/gcp/gke/check-mesh.sh` on hosted CI so shellcheck covers `checks/mesh.sh`; confirm `verify.sh` will pick it up (executable bit, `.sh` name).
- [ ] T029 [US3] Ask the owner to run and approve the deploy from `main` (quickstart.md _Scenario 3_) and record the `install-mesh.sh` summary and the twelve `PASS` lines in the PR (AC-250-2, AC-250-3); then a second approved deploy with no change. Requires T003, T004, a merged PR and owner approval; do not start the workflow without the owner.
- [ ] T030 [US3] Ask the owner to run the AC-250-4 negative run in an approved window (quickstart.md _Scenario 5_, research R-12, plan O-7) and record that `checks/mesh.sh` fails with `FAIL allowed-rpc` under the test policy and passes after `mesh-policy.yaml` is restored. Requires T003 and T029.

**Checkpoint**: the mesh is live and proven after every deploy.

---

## Phase 6: User Story 4 — AuthService production mode (Priority: P4)

**Goal**: AuthService can run in Production only in Mesh mode, where every RPC must carry an allowed peer identity forwarded by its sidecar; it is switched on only after the mesh checks pass.

**Independent Test**: `MeshTransportTests` pass on hosted CI; the staged switch in quickstart.md _Scenario 4_ passes `checks/mesh.sh` at each step.

- [ ] T031 [US4] Create `apps/atlas-services/auth-service/src/auth-service/MeshTransport.cs` per contracts/auth-transport.md: options class and startup validation (data-model.md `AuthTransportOptions.Mode`, `AuthTransportOptions.AllowedPeers`, `AuthTransportOptions.environment`, `AuthTransportOptions.Production extras`) throwing `InvalidOperationException` that names the key, never the value; and a gRPC server interceptor implementing data-model.md `AuthTransportOptions.per-call rule (Mode=Mesh)` (last `x-forwarded-client-cert` element, `URI=` quoted or bare, `PermissionDenied` before the handler, no header value logged).
- [ ] T032 [P] [US4] Create `apps/atlas-services/auth-service/tests/auth-service-tests/MeshTransportTests.cs` covering every startup row and per-call case in contracts/auth-transport.md _Tests_, using the suite's existing `WebApplicationFactory` pattern and in-memory data provider.
- [ ] T033 [US4] Update `apps/atlas-services/auth-service/src/auth-service/Program.cs`: replace the Development-only throw with the startup validation from T031 (Development any valid mode; Production only Mesh; others refused), register the interceptor with `AddGrpc` when `Mode=Mesh`, keep `ListenLocalhost(5001)` with HTTP/2, and refuse `DevSeed:Password` in Production before seeding.
- [ ] T034 [US4] Validate on hosted CI: the existing .NET test job passes with `MeshTransportTests` and every existing AuthService suite unchanged (quickstart.md _Scenario 2_).
- [ ] T035 [US4] Ask the manifest owner and the deploy owner to run the staged switch (quickstart.md _Scenario 4_, plan O-4): Mesh mode in Development, approved deploy, `checks/mesh.sh` passes; then Production, approved deploy, `checks/mesh.sh` passes. Record both outputs. Requires T005, T029 and T034.

**Checkpoint**: AuthService runs in Production behind the enforcing mesh.

---

## Phase 7: Polish & Cross-Cutting Concerns

- [ ] T036 [P] Review `infra/gcp/gke/install-mesh.sh`, `infra/gcp/gke/checks/mesh.sh` and `infra/gcp/gke/check-mesh.sh` for research R-13: no `set -x`, no `kubectl get secret -o yaml`, `describe` or `config view`, no PEM or Secret data printed; errors name objects only.
- [ ] T037 [P] Check `infra/gcp/terraform/cas.tf`, the `infra/gcp/gke/mesh/` files, scripts and AuthService comments name no other spec and contain no credential (G-2, G-8), and that every image in `install-mesh.sh` is a digest (G-7).
- [ ] T038 Run quickstart.md _Scenarios 1–2_ once more on hosted CI on the final PR head and link the runs in the PR; request owner review. No merge without explicit owner authorization.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: T001 first; T002–T005 are hand-offs in parallel; T006 after T001.
- **Foundational (Phase 2)**: T007 → T008 after T006; blocks US1 and US2 validation.
- **US1 (Phase 3)**: after Phase 2. T009 → T010 (same file); T011, T012 in parallel; T013 → T014 → T015 → T016 (same file). T017 needs T002.
- **US2 (Phase 4)**: T018 can start after Phase 2; T019 needs T016 (same file, after Istio steps); T020 needs T018. T021 needs T002.
- **US3 (Phase 5)**: script tasks T022–T027 in order (same file) after US2's manifests exist; T029 needs US1–US3 merged plus T003, T004; T030 needs T029.
- **US4 (Phase 6)**: T031–T034 can start after Phase 1 (code only); T035 needs T029 and T005.
- **Polish (Phase 7)**: after the stories in scope.

### User Story Dependencies

- US1 → US2 → US3 for the first live deploy: install, then policy applied by the same install, then proof. US1 and US2 are each statically testable on their own.
- US4 code is independent; its live switch depends on US3 passing.

### Within Each User Story

- Terraform and manifests before the scripts that read them; script skeleton before its steps; hosted validation before any live run.

### Parallel Opportunities

- Phase 1: T002, T003, T004, T005.
- US1: T009, T011, T012 together; T013 alongside them.
- US2: T018 alongside US1's script tasks.
- US4: T031 and T032 together, in parallel with US1–US3.
- Polish: T036 and T037.

---

## Parallel Example: User Story 1

```bash
# After T008, launch together:
Task: "Create infra/gcp/terraform/cas.tf pool and root (T009)"
Task: "Create infra/gcp/gke/mesh/cas-issuer.yaml (T011)"
Task: "Create infra/gcp/gke/mesh/istio-system-quota.yaml (T012)"
Task: "Create infra/gcp/gke/install-mesh.sh skeleton (T013)"
# Then: T010; T014 → T015 → T016; T017 (hosted validation)
```

## Parallel Example: User Story 4

```bash
Task: "Create MeshTransport.cs options, validation, interceptor (T031)"
Task: "Create MeshTransportTests.cs (T032)"
# Then: T033 → T034 (hosted) → T035 (owner-approved staged switch)
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. T001, hand-offs T002–T005, T006.
2. T007–T008 hosted check.
3. US1: `cas.tf`, issuer, quota, `install-mesh.sh`.
4. **STOP and VALIDATE** on hosted Actions (T017). Do not deploy US1 alone: a mesh without STRICT and default deny must not go live.
5. Ask for review; merge only with explicit owner authorization.

### Incremental Delivery

US1 (CAS and installer, static) → US2 (policy, static) → US3 (proof; first live deploy through the approval gate carries US1–US3) → US4 (AuthService code any time; live switch after US3). Each PR keeps earlier checks green.

### Parallel Team Strategy

One worker on Terraform and the installer, one on `mesh-policy.yaml` and the `check-mesh.sh` policy step, one on `checks/mesh.sh`, one on AuthService. Coordinate edits to `install-mesh.sh` (T013–T016, T019) and `check-mesh.sh` (T007, T008, T020).

---

## Notes

- **Layout mismatch (T001)**: the spec's paths assume `infra/gcp/` and `apps/atlas-services/`; the current checkout has legacy trees. Do not adapt paths; escalate.
- **Open items** O-1 to O-8 in plan.md are owner decisions; tasks T002–T005 carry them.
- [P] = different files and no dependency on an unfinished task. [USn] = traceability to the Goal-derived story.
- No task authorizes merging, deploying, applying Terraform or changing live GCP.
