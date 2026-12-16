# mTLS between api-gateway and auth-service: specification and status

Status as of 2026-12-08 (evening). State: **ready to apply, nothing live.** The
platform is defined in [ltuan246/atlas-monorepo#324](https://github.com/ltuan246/atlas-monorepo/pull/324),
which is under review. No cluster, CA or other billable resource has been
created, and none of the PR has been validated yet.

This is the spec of record. It states what the system must do, how it is
designed to do it, and where each part stands.

**What changed on 2026-12-08.** The owner retired the `atlas-sandbox` build/test
VM and replaced the one-off 12-hour staging trial with a standing GKE cluster.
The owner also chose Google Certificate Authority Service (CAS) as the mesh
issuer, in place of a disposable cert-manager CA. Builds, tests and checks
move to GitHub-hosted Actions.

---

## 1. Problem and goal

**Problem.** api-gateway calls auth-service over gRPC. Today that hop is protected only by static TLS files read once at gateway start-up (`AUTH_TLS_CA/CERT/KEY`), or by plaintext h2c on loopback outside production. Several things are missing:

- automatic certificate rotation;
- workload identity;
- per-RPC authorization of the caller.

auth-service binds HTTP/2 to `localhost:5001` and refuses to start outside Development, so it has no production transport at all.

**Goal.** As an Atlas service owner, I want the gateway to call only the auth-service RPCs it is permitted to call, over mutually authenticated, encrypted transport with automatically rotated workload certificates, so that neither a trusted service nor a valid user can act beyond its authority.

**Out of scope for this phase:**

- Services other than gateway→auth: Order and Notification are not verified.
- Browser→gateway TLS, and any public exposure of the cluster.
- Application-level TLS on top of mesh TLS.
- A universal security SDK.
- Production traffic, which needs a separate approval after acceptance evidence.

## 2. Requirements

### Functional

- **R1 Mutual authentication.** Every gateway→auth connection uses mTLS with workload identities, as SPIFFE URI SANs in one trust domain.
- **R2 Rotation.** Workload certificates are issued and renewed automatically, and both peers renew before expiry with no restart.
- **R3 Per-RPC authorization.** Default deny. Only the verified gateway principal may call the exact allowlisted RPC paths on the auth workload port (see §4).
- **R4 Application checks stay.** auth-service still validates the JWT (issuer, exact `auth-service` audience, signature, expiry), user, device and tenant on every call. Workload identity is never a user credential.
- **R5 Fail closed.** No plaintext fallback. Issuer outage, expired or untrusted certificates, injection or CNI failure, and policy errors all deny new connections.
- **R6 CA rollover.** A signing CA can be replaced and rolled back under overlapping (dual) trust without disabling STRICT mode.

### Non-functional

- **N1 Bounded connection age.** Warm HTTP/2 connections are drained within a measured, bounded lifetime, so expired or untrusted certificates cannot persist on established connections.
- **N2 Observability.** Alerts cover certificate expiry and renewal, enrollment errors, CAS issuance errors, TLS failures, denied RPCs, and missing or invalid policy. Each alert has a named owner.
- **N3 No secrets in logs.** No JWTs, private keys or secret values are logged.
- **N4 Cost.** The standing cluster and CAS run under a monthly budget set by the owner. _Changed:_ the ₫135,000 cap applied to the retired 12-hour trial and is no longer the limit. The new budget is not set yet (§6).

## 3. Technical design

### 3.1 Decisions

| ID    | Decision                                                                                                                                                                                                                                                                                                                                                                                                       | Status                                                    |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| DEC-1 | Istio sidecar mesh (Envoy per pod with Istio CNI) owns transport authentication, encryption and L7 workload→RPC authorization.                                                                                                                                                                                                                                                                                 | Accepted; implemented in #324 (not applied)               |
| DEC-2 | Dedicated JWT audience per service. Gateway requests and verifies the `auth-service` audience.                                                                                                                                                                                                                                                                                                                 | **Implemented on main**                                   |
| DEC-3 | A single named platform/PKI owner approves issuer, trust domain and rollout.                                                                                                                                                                                                                                                                                                                                   | Accepted                                                  |
| DEC-4 | Issuance path: workload agent → istio-csr → cert-manager CertificateRequest → issuer. Istio's built-in CA is **not** a drop-in alternative.                                                                                                                                                                                                                                                                    | Accepted; implemented in #324                             |
| DEC-5 | ~~Staging issuer: a disposable cert-manager CA.~~                                                                                                                                                                                                                                                                                                                                                              | **Superseded 2026-12-08** by DEC-6                        |
| DEC-6 | Issuer: Google CAS through `google-cas-issuer` v0.15.0. One DevOps-tier pool `atlas-mesh` with one self-signed root `atlas-mesh-root` (EC P-256, 10 years) signs 24 h leaves directly. The controller uses Workload Identity and may only request from that pool.                                                                                                                                              | **Decided 2026-12-08**; implemented in #324 (not applied) |
| DEC-7 | Platform: one standing zonal GKE Standard cluster in `asia-southeast1-a`, Regular channel, 2× `e2-standard-2`, private nodes with Cloud NAT, Dataplane V2, Workload Identity. Managed by Terraform with GCS state. Deployed by the `GKE deploy` GitHub workflow through Workload Identity Federation, after owner approval of each deploy; the control plane accepts any IP, with IAM and RBAC still required. | **Decided 2026-12-08**; implemented in #324 (not applied) |
| DEC-8 | Builds, tests and checks run on GitHub-hosted Actions. The `atlas-sandbox` VM is retired.                                                                                                                                                                                                                                                                                                                      | **Decided 2026-12-08**; repository rules updated in #324  |

### 3.2 Architecture

```mermaid
flowchart LR
  U[Browser] -->|HTTPS + session/device proof| G
  subgraph GP[Gateway pod]
    G[api-gateway<br/>JWT + app authz]
    GE[Envoy sidecar]
    G -->|local h2c 127.0.0.1:5001| GE
  end
  subgraph AP[Auth pod]
    AE[Envoy sidecar]
    A[auth-service<br/>JWT, user, device, tenant checks]
    AE -->|local h2c 127.0.0.1:5001| A
  end
  GE -->|gRPC over workload mTLS<br/>STRICT + AuthorizationPolicy| AE
  CP[istiod] -->|xDS config + policy| GE
  CP -->|xDS config + policy| AE
  GE -->|workload CSR| CSR[istio-csr]
  AE -->|workload CSR| CSR
  CSR -->|CertificateRequest| CM[cert-manager +<br/>google-cas-issuer]
  CM -->|CreateCertificate<br/>Workload Identity| CAS[(Google CAS<br/>pool atlas-mesh)]
  ROOT[Pinned CAS root] --> CSR
  ROOT --> CP
```

- The pod is the trust boundary. The app↔Envoy hop is plaintext inside the pod, so shared containers, exec/debug privileges and bypasses must be restricted.
- The agent delivers the leaf, key and roots to Envoy over SDS. Workload keys stay in sidecar memory; the CAS root key never enters the cluster.
- One Kubernetes service account per workload (`atlas-gateway`, `atlas-auth`). Enrollment is authorized by a bound service-account token and an exact SPIFFE SAN.
- The CAS pool only signs non-CA leaves of at most 24 h, with RSA ≥ 2048 or P-256 keys, server and client auth EKUs, and SANs limited by a CEL rule to `spiffe://cluster.local/ns/…` URIs and `*.svc` DNS names. The CEL rule has not been tested against live CAS.
- Nodes are private (no public IPs) and nothing is exposed through a Gateway, Ingress or LoadBalancer. The control-plane endpoint is public by default and accepts any IP, but every request still needs Google IAM authentication and Kubernetes RBAC; `master_authorized_networks` can optionally restrict it to listed CIDRs.

Implementation: Terraform in `infra/atlas-terraform/environments/gke/` (`cas.tf` for the issuer); cluster bootstrap and workloads in `infra/gke/`.

### 3.3 Required application change, not built yet

Current production guards forbid both the gateway's plaintext h2c to non-loopback addresses and auth-service's non-Development start-up. The design needs one **mesh-only mode** that is explicitly enabled, has no non-mesh production fallback, and is reviewed. The guards must not simply be removed.

_Interim in #324:_ both apps run in **Development mode** with in-memory data, one replica each, and the gateway dials its own sidecar on loopback (as in the kind trial). The guards are unchanged. This is acceptable for an internal development cluster only; it is not mesh-only mode and must not carry real users or data.

## 4. RPC allowlist (R3)

**Inventory re-checked 2026-12-08** against the gateway source (`apps/api-gateway/src/clients/auth.ts` and its callers). The gateway invokes **10 RPCs**: `Login, Logout, Refresh, ExchangeToken, ExchangeFlagsToken, MintMembershipToken, GetJwks, GetMe, ListMyMemberships, GetPermissions`.

Not invoked by the gateway, and therefore denied: `Register, ListDevices, RevokeDevice`.

> **Correction to the 2026-12-07 inventory.** That inventory listed `Register` as invoked and `ExchangeFlagsToken` as not called. The current code shows the reverse: `ExchangeFlagsToken` is called through `exchangeToken(…, forFlags = true)`, and the only `register(` call in the gateway is a Fastify plugin registration, not the RPC. The ATLAS-215 G3 table and the policy in #324 (`infra/gke/apps/mesh-policy.yaml`) already use the corrected list.
>
> **Still open.** The final allowlist must be approved explicitly before production (§6).

Policy shape (implemented in #324): namespace `atlas` with STRICT `PeerAuthentication` and default deny, plus one auth-service `AuthorizationPolicy` that permits only `cluster.local/ns/atlas/sa/atlas-gateway`, port 5001 and the exact HTTP/2 POST paths `/atlas.auth.v1.AuthService/<Rpc>`. No wildcards. auth-service has no health probe yet; it listens only on loopback HTTP/2, which kubelet probes cannot reach.

| RPC                                         | Application boundary on top of mesh policy                                                                                         |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Login                                       | Bootstrap without an access JWT. Validate credentials, device JWK/proof, replay, rate and size bounds.                             |
| Refresh, ExchangeToken, MintMembershipToken | Gateway-held refresh token and bound-device checks. Exchange and mint also check tenant membership and the exact allowed audience. |
| ExchangeFlagsToken                          | Read-only refresh/session, tenant and device binding; feature-flag audience only.                                                  |
| Logout                                      | Idempotent revoke. Issues no token.                                                                                                |
| GetMe, ListMyMemberships, GetPermissions    | Valid `auth-service`-audience JWT, user and tenant scoping.                                                                        |
| GetJwks                                     | Public keys only. Allowed without a JWT for bootstrap.                                                                             |

## 5. Verification plan

### 5.1 Dev (kind) reference

`infra/dev-mesh/` holds a disposable kind environment with these pins:

- kind v0.33.0
- Kubernetes v1.36.4
- Istio/CNI 1.32.1
- cert-manager v1.21.3
- istio-csr v0.20.0

It is evidence for the dev trial only. It used a disposable CA, not CAS, and it needs a host with Docker; GitHub-hosted runners are the candidate now that the VM is retired.

### 5.2 Acceptance gates on the standing GKE cluster

The gate content from `infra/atlas-terraform/docs/atlas-215-staging-procedure.md` carries over. Its one-off trial frame does not: the 12-hour clock, the H9/H12 deadlines, "no repeat" and mandatory teardown applied to a disposable cluster. That procedure needs a revision for a standing cluster before it is run (§6).

Topology now (#324):

- GKE Standard, zonal `asia-southeast1-a`, Regular channel (the exact version is chosen by the channel and must be recorded at apply).
- 2× `e2-standard-2` nodes, 100 GiB `pd-standard`.
- A dedicated VPC with **private nodes and Cloud NAT**; the control-plane endpoint is public and authenticated (IAM and RBAC), with optional CIDR restriction through `master_authorized_networks`.
- **Workload Identity enabled** (needed by google-cas-issuer).
- Issuer: **Google CAS** (DEC-6).

| Gate  | Proves                                                                                               | CAS-specific additions                                                                                                                   |
| ----- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| G1    | Cluster as specified; start-up, enrollment and fail-closed recovery (R1, R5)                         | Issuer reaches only the `atlas-mesh` pool through Workload Identity; issued leaves match the pool policy (lifetime, SAN, EKUs, not a CA) |
| G2    | Effective STRICT and default deny; interception and bypass denied (R3, R5)                           | —                                                                                                                                        |
| G3    | All 10 RPC paths positive, plus their application controls (R3, R4)                                  | —                                                                                                                                        |
| G4–G6 | Leaf renewal on both peers; bounded drain of warm HTTP/2 connections with secure successors (R2, N1) | Record actual CAS `NotBefore`/`NotAfter`; the earlier one-second lifetime shortfall must be measured, not assumed away                   |
| G7    | Issuer outage: fresh-expiry failures fail closed, then recovery (R5)                                 | Induce the outage by removing the issuer's pool grant or scaling google-cas-issuer to zero, never by disabling the CA                    |
| G8–G9 | Dual-root rotation, canary, rollback, signer cutoff, retirement, final capture (R6)                  | Second CA in the same pool; trust bundle updated first; pin `certificateAuthorityId` during cut-over                                     |
| G10   | Teardown of test-only objects and residual cost (N4)                                                 | The cluster and CAS stay; only test fixtures are removed                                                                                 |

With 24 h leaves, G4–G7 need a shorter test lifetime than production. Lowering the pool's maximum lifetime or istio-csr's maximum duration for the test window must be part of the revised procedure.

### 5.3 Production (not started)

Production requires all of the following:

- mesh-only application mode (§3.3) replacing the Development-mode interim;
- the gate matrix passed on the real topology and issuer;
- an operator runbook;
- named on-call;
- the alerts in N2;
- a separate approval.

### 5.4 Earlier Google CAS issuer trial (history)

A direct CAS issuance and handshake trial (ATLAS-253) was run before CAS was chosen. It **did not pass**:

- **Run 1:** CAS rejected the reuse of a deleted pool ID.
- **Run 2:** the CA was created and one server leaf was issued, then the run stopped without recording a reason.

All CAS resources were verified deleted. The trial harness was removed from `main` in #324 (it stays in Git history). CAS was chosen without a passing trial, so G1 and G4 carry the risk: the pool and CA in #324 use fresh IDs (`atlas-mesh`, `atlas-mesh-root`) because deleted IDs cannot be reused.

## 6. Status

### Done

- **Per-service audience (DEC-2)**, implemented on main.
- **Dev mesh reference** (`infra/dev-mesh`), accepted for the dev trial only. Bypass, drain and rollover were not proven there.
- **RPC inventory re-checked** against current code (§4): 10 invoked RPCs, `Register` not invoked, `ExchangeFlagsToken` invoked.
- **Platform and issuer decisions** (DEC-6, DEC-7, DEC-8), 2026-12-08.

### In review (#324, unmerged, not validated)

- **Terraform root** `environments/gke`: APIs, VPC with private nodes and NAT, cluster, node pool, node service account, Artifact Registry, CAS pool, root CA, issuer identity.
- **Cluster bootstrap** `infra/gke/install-mesh.sh`: cert-manager, google-cas-issuer, istio-csr, Istio and CNI.
- **Mesh policy and workloads**: STRICT, default deny, the 10-path allowlist, Development-mode Deployments, digest-pinned `deploy.sh`.
- **Removals**: the sandbox Terraform setup, drift workflow, CAS sandbox harness and records, Cloud Run deploy template.
- **Repository rules** moved from the sandbox VM to GitHub-hosted Actions.
- **Deploy pipeline** `.github/workflows/gke-deploy.yml`: read-only plan, owner-approved apply, image build, mesh install, deploy by digest and the automated checks in `infra/gke/verify.sh` (CAS issuance, SPIFFE identity, allowed RPC, unlisted RPC, wrong identity, missing JWT, plaintext). One-time access setup: `infra/gke/bootstrap-ci.sh`.

### Superseded

- **Approvals for the one-off staging trial** (GKE staging with a disposable CA, 12-hour zonal plan with a ₫135,000 stop, drain and rollover measured in staging). They apply to a trial that is no longer planned.
- **Time-boxed IAM grant** for the operator identity. The owner now runs Terraform apply directly, so no operator create rights are needed.
- **Runnable staging artifacts** (unmerged drafts). Replaced by #324.

### Pending (not started)

- **Mesh-only application mode** (§3.3) for gateway and auth-service.
- **Final RPC allowlist approval** (§4).
- **Revised acceptance procedure** for a standing cluster with CAS and 24 h leaves (§5.2), then the gate run and report.
- **Monthly cost budget** for the cluster and CAS (N4). CAS prices were not verified when #324 was written.
- **Trust domain** decision (currently `cluster.local`), operator runbook, on-call and alerting (N2).
- **feature-flag-service** on the cluster (it needs a Mongo database shared with Auth).
- **Production rollout**, which needs separate approval.

### Blocked

| Item                                        | Blocked by                                                                    | Unblocks when                                                                            |
| ------------------------------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Validation of #324 and all builds and tests | No GitHub Actions run since 2026-12-06; hosted Actions appears to be disabled | Owner enables hosted Actions and the `Terraform validate` workflow passes on the PR head |
| Merging #324                                | Validation above, and review (CodeRabbit in progress)                         | Checks pass, findings resolved, explicit merge authorization                             |
| First deploy                                | Merge, the cost budget, and the one-time `bootstrap-ci.sh`                    | Owner approves the `gke-production` deployment                                           |
| Gate run                                    | Apply, mesh install, and the revised procedure                                | Procedure reviewed                                                                       |
| Production                                  | No acceptance evidence, mesh-only mode, runbook or on-call                    | §5.3 met                                                                                 |

Before the VM is deleted, confirm it holds no Terraform state, CAS operator journal or other records still needed.

### Abandoned

- **kind drain/rollover proof.** All 3 authorized cycles stopped on the test's own timing bounds (warm-sample brackets of 680–760 ms against a 500 ms limit) before reaching a drain verdict. Its gates moved to the GKE acceptance run (G4–G9).
- **One-off 12-hour staging trial.** Replaced by the standing cluster (DEC-7).
- **Disposable cert-manager CA as issuer.** Replaced by CAS (DEC-6).

## 7. Resume order

1. Enable GitHub-hosted Actions and get `Terraform validate` green on #324; resolve review findings.
2. Set the monthly cost budget, then merge #324 with explicit authorization.
3. Run `infra/gke/bootstrap-ci.sh` once (owner).
4. Run the `GKE deploy` workflow on `main`, review the plan job's change list, and approve the deploy; `verify.sh` runs at the end.
5. Revise the acceptance procedure for the standing cluster and CAS; run G1–G10 and report.
6. Implement mesh-only mode (§3.3) and approve the final allowlist (§4).
7. Build the production runbook, on-call and alerts, and the approval package.

## 8. References (repository)

- `apps/api-gateway/docs/secure-transport.md`, `apps/api-gateway/src/clients/auth.ts`
- auth-service `Program.cs` and `SigningKeys.cs`; the proto `atlas.auth.v1.AuthService`
- `infra/dev-mesh/`
- `infra/atlas-terraform/environments/gke/` (`cas.tf`), `infra/gke/`
- `infra/atlas-terraform/docs/atlas-215-staging-procedure.md`, `infra/atlas-terraform/docs/gke-mtls-options-comparison.md`
- [ltuan246/atlas-monorepo#324](https://github.com/ltuan246/atlas-monorepo/pull/324)
