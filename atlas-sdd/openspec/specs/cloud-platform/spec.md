# Cloud Platform Specification

## Purpose

Provision private GKE infrastructure and verify workload identities and encrypted service traffic.

## Contract

### Rules 240

**GKE platform** · [Acceptance](#requirement-240-gke-platform)

**Scope** — `infra/gcp/terraform/` (cluster, network, registry, CI identities), `infra/gcp/bootstrap-ci.sh`, `infra/gcp/gke/manifests/` (workloads)

**Prerequisites** — A Google Cloud project with billing; a GitHub repository

- **R-240-1** Infrastructure MUST be Terraform with a GCS state backend, pinned Terraform and provider versions, and no tfvars, state or plans in Git.
- **R-240-2** The cluster MUST be zonal GKE Standard with private nodes, Cloud NAT, Dataplane V2, Workload Identity and a dedicated least-privilege node service account.
- **R-240-3** IAM MUST be additive members only; Terraform MUST NOT manage authoritative policies or Google-managed default identities.
- **R-240-4** Images MUST be stored in one Artifact Registry Docker repository in the cluster's region; nodes MAY only read it.
- **R-240-5** CI MUST use two service accounts through Workload Identity Federation bound to the repository ID: a planner (read-only) usable only from environment `gke-plan`, and a deployer usable only from environment `gke-production`. No service account keys MAY exist.
- **R-240-6** `bootstrap-ci.sh` MUST bind the CI identities only after verifying that GitHub environments `gke-plan` and `gke-production` exist and allow only branch `main`, and that `gke-production` has a required reviewer; it MUST stop otherwise.
- **R-240-7** Each service MUST run as a Deployment with its own Kubernetes service account, `runAsNonRoot`, read-only root file system, all capabilities dropped, `seccompProfile: RuntimeDefault`, resource requests and limits, and service-specific probes. Gateway liveness MUST use `/healthz` and readiness MUST use `/readyz`. Auth loopback HTTP/2 health is a separate verification step. It does not establish kubelet readiness.
- **R-240-8** Workload manifests MUST reference images by digest only; the deploy fills in digests and never a tag.
- **R-240-9** The application namespace MUST meet Pod Security level `baseline` and be labelled to enforce it.
- **R-240-10** A budget alert MUST exist on the project before the first apply.

### Rules 250

**Service-to-service mTLS** · [Acceptance](#requirement-250-service-transport)

**Scope** — `infra/gcp/terraform/cas.tf`, `infra/gcp/gke/mesh/` (install, CAS issuer, policies), `infra/gcp/gke/verify.sh`, AuthService production mode

**Prerequisites** — A GKE cluster with Workload Identity and per-service Kubernetes service accounts; gateway and AuthService talking gRPC over plaintext HTTP/2

- **R-250-1** The mesh MUST be Istio with the CNI plugin (no privileged init containers), with Istio's built-in CA disabled. Versions are pinned: Istio 1.32.1, cert-manager v1.21.3, istio-csr v0.20.0, google-cas-issuer v0.15.0.
- **R-250-2** Workload certificates MUST come from a CAS DevOps pool through `GoogleCASIssuer`, with SPIFFE identities `spiffe://cluster.local/ns/<ns>/sa/<sa>` and a 24-hour lifetime. The pool and root CA are Terraform resources.
- **R-250-3** The application namespace MUST enforce `PeerAuthentication` STRICT and a default-deny `AuthorizationPolicy` before any workload starts.
- **R-250-4** For the account profile, AuthService MUST allow only the gateway service account and the exact Auth method paths for `Login`, `Logout`, `Refresh`, `ExchangeToken`, `ExchangeFlagsToken`, `MintMembershipToken`, `GetJwks`, `GetMe`, `ListMyMemberships` and `GetPermissions`. The integrated profile additionally needs a separately reviewed reader identity restricted to `GetJwks`. Until approved, deny that path and block integrated promotion.
- **R-250-5** Applications MUST reach peers through the local sidecar on loopback, so app-level TLS settings stay unset; a plaintext connection from outside the mesh MUST be refused.
- **R-250-6** AuthService MUST gain a production mode (it otherwise refuses to start outside Development) that runs only when the mesh enforces R-250-3 and R-250-4; verification MUST pass before it is switched on.
- **R-250-7** `verify.sh` MUST prove: CAS issuer ready; all mesh certificate requests issued by CAS; the gateway's certificate carries its exact SPIFFE ID; the allowed RPC succeeds; an unlisted RPC is denied; a wrong identity is denied; a missing JWT is rejected by AuthService; plaintext from outside the mesh is refused.
- **R-250-8** Root CA rotation is a separate, approved, multi-day change; `verify.sh` MUST check the trust bundle contains the configured root and fail otherwise.

### Standing acceptance

These are evidence requirements for the private gateway and Auth pair. The G numbers here identify infrastructure tests. A hosted simulation, a successful deployment smoke check and a production authorization are three distinct results. Retain a separate verdict for each gate, revision and target. An unrun gate has no observation. Incomplete or ambiguous evidence is inconclusive. Any contradictory observation fails the gate.

| Gate | Required observation | Fail or withhold acceptance if… |
| --- | --- | --- |
| G1 · Enrollment | For each peer, bind workload, service account and image to the approved CAS chain. Record SPIFFE URI SAN, issuer, fingerprint, validity, key type, key usage and both client and server extended key usages. | Only issuer readiness or certificate metadata is available, the chain is unverifiable or the identity differs. |
| G2 · Isolation | Record the effective STRICT and default-deny policies, injected sidecars, intended positive call, and denied plaintext, wrong principal and unlisted method. | A workload misses interception or an unauthorized path succeeds. |
| G3 · Application | Record results for all ten provisional gateway methods, including positive calls and relevant JWT, device and tenant rejection cases. | A proxy denial is counted as an application rejection, or a missing-token response substitutes for an authorized call. |
| G4 · Renewal | For both peers, record before and after leaf fingerprints, actual validity and issuance and adoption times without restarting the workload. | A new certificate exists but its use by either proxy is unproven. |
| G5 · Cooperative client | Join the real gateway's existing HTTP/2 connection to its retirement and a verified successor under the approved age bound. | Only new requests on the old channel were observed. |
| G6 · Held connection | Independently observe a long-held connection aging out within its approved bound and a secure successor carrying a synthetic request. | The G5 sample is reused, timing is unbounded or successor identity is missing. |
| G7 · Issuer outage | In an independently approved safe evaluation, record behavior during issuer loss, expiry and CAS recovery. | New connections requiring unavailable credentials succeed, expired trust is accepted or any fallback issuer or plaintext path is used. |
| G8 · Trust transition | Record approved old and new root fingerprints, overlapping trust, canary outcomes and demonstrated rollback while STRICT remains active. | Any peer or control-plane trust distribution is uncertain. |
| G9 · Retirement | Record signer cutoff, old leaf and connection retirement, final approved trust set and rejection of retired trust. | A retired signer remains usable or the final state cannot be established. |
| G10 · Closeout | Reconcile test-only fixtures, standing cluster and CA inventory, and dated residual cost with the owner. | A cleanup log is the only evidence or costs and resource changes remain unaccounted for. |

**Operational constraints.** The DevOps pool has a 24-hour workload ceiling. It does not provide an issued-certificate inventory or a revocation list. Monitor renewal and connection lifetimes separately. The source's 12-hour control-plane serving certificate proposal concerns istiod and istio-csr only. Its issuance-rate estimates are not measurements. Shorter test lifetimes require their own approval. Preserve the standing cluster, root deletion safeguards and owner-set monthly budget. The retired disposable trial is outside this procedure.

**Issuer identity.** The documented default uses the issuer Kubernetes service account, Workload Identity and Google service account impersonation. Restrict the requester role to the mesh pool. Direct federation keyed by the existing Kubernetes account UID is a staged proposal. It requires separate permission review and a proven rollback path. A same-name replacement account cannot establish continuity.

**Evidence handling.** Record synthetic results, fingerprints and timestamps with the reviewed policy revision. Keep raw headers, tokens, private keys, payloads, plans and credential material out of logs. Before production, assign on-call owners and test alerts for expiry, renewal, enrollment, CAS errors, failed TLS, denied calls and missing policy. Require separately approved production transport, RPC allowlist, recovery procedure and budget.

## Requirements

### Requirement: 240 GKE platform

The platform MUST provision private GKE nodes with workload identity and grant access through additive members only. PR checks MUST use isolated hosted fixtures. Cluster observations are post-approval deployment evidence only.

Apply [the GKE platform rules](#rules-240).

#### Scenario: AC-240-1 — Terraform runs without credentials

- **WHEN** Terraform runs without credentials
- **THEN** `terraform fmt -check` and `terraform validate` pass without cloud credentials.

_Verification_ — in `infra/gcp/terraform/`

#### Scenario: AC-240-2 — An IAM grant is proposed

- **WHEN** an IAM grant is proposed
- **THEN** A policy check confirms no `google_*_iam_policy` or `*_iam_binding` resource exists, only `*_iam_member`.

_Verification_ — IAM check script

#### Scenario: AC-240-3 — Workload manifests are validated

- **WHEN** workload manifests are validated
- **THEN** `kubeconform` passes and a policy check confirms every Deployment meets R-240-7 and uses an image digest.

_Verification_ — in `infra/gcp/gke/manifests/`

#### Scenario: AC-240-4 — An approved apply completes

- **WHEN** an approved apply completes
- **THEN** After an approved apply, the cluster has private nodes and Workload Identity enabled.

_Verification_ — read-only `gcloud container clusters describe` in the deploy

#### Scenario: EX-240-1 — Role replacement

- **WHEN** a Terraform plan grants the correct principal through an authoritative role binding
- **THEN** policy review rejects the binding before apply.

### Requirement: 250 Service transport

Production workloads MUST enforce authenticated encryption and deny unlisted identities and methods before serving requests. PR evidence MUST use isolated hosted fixtures. Live verification belongs only to the approved deployment.

Apply [the Service-to-service mTLS rules](#rules-250).

#### Scenario: AC-250-1 — Mesh policies are rendered

- **WHEN** mesh policies are rendered
- **THEN** Mesh and policy manifests validate.

_Verification_ — `kubeconform` and `istioctl analyze` on `infra/gcp/gke/mesh/`

#### Scenario: AC-250-2 — An approved deployment verifies the mesh

- **WHEN** an approved deployment verifies the mesh
- **THEN** All eight outcomes in R-250-7 pass for the deployed digest. Separately verify the disabled built-in CA, approved root bundle, namespace policy and sidecar injection.

_Verification_ — `infra/gcp/gke/verify.sh`

#### Scenario: AC-250-3 — Application pods start

- **WHEN** application pods start
- **THEN** Pods in the application namespace have no `istio-init` container.

_Verification_ — `verify.sh`

#### Scenario: AC-250-4 — A test policy excludes the gateway

- **WHEN** an isolated test policy excludes the gateway
- **THEN** Removing the gateway from the AuthService policy makes the allowed-RPC check fail.

_Verification_ — isolated policy fixture with no modification of standing service access

#### Scenario: AC-MESH-READER — A reader needs signing keys

- **GIVEN** only the account policy is installed
- **WHEN** the flag reader requests Auth signing keys
- **THEN** the call is denied and integrated promotion stops. After explicit approval of the reader grant, only GetJwks succeeds for that identity and GetMe is still denied.

#### Scenario: EX-250-1 — Correct identity and wrong method

- **WHEN** the gateway identity requests an unlisted RPC over a valid encrypted connection
- **THEN** authorization rejects the method despite the valid certificate.

### Requirement: Mesh lifecycle assurance

The platform MUST verify issuance, effective policy, peer identity, certificate renewal and connection turnover independently. Promotion requires [standing acceptance](#standing-acceptance) evidence. A smoke result alone MUST NOT authorize production.

#### Scenario: AC-MESH-ENROLL — Existing deployment lacks injection

- **GIVEN** namespace policy has changed but the deployed image digest has not
- **WHEN** any intended workload lacks a functioning sidecar
- **THEN** block promotion until every workload is admitted under the reviewed policy and both leaf chains verify.

#### Scenario: AC-MESH-PEER — Peer provenance is uncertain

- **WHEN** a request provides identity metadata without a trusted authenticated proxy path
- **THEN** deny the call regardless of the claimed identity. Production startup stays blocked until the listener and proxy trust assumptions are verified.

#### Scenario: AC-MESH-AGE — Renewed leaf with an old connection

- **WHEN** both peers have renewed but a prior HTTP/2 connection remains usable beyond its approved lifetime
- **THEN** the connection-age check fails even if new connections succeed.

#### Scenario: AC-MESH-OUTAGE — No new certificate can be obtained

- **WHEN** a new connection requires a fresh certificate while the issuer is unavailable
- **THEN** connection establishment fails closed until a valid CAS chain is available. There is no fallback to another issuer or to plaintext.

#### Scenario: AC-MESH-ROOT — Trust changes without retirement evidence

- **WHEN** a canary succeeds under overlapping trust but old signer cutoff or peer retirement is unverified
- **THEN** withhold rollover completion and preserve the approved recovery path.

#### Scenario: AC-MESH-CLOSE — Cleanup evidence is incomplete

- **WHEN** a test job reports cleanup but standing resource inventory or residual cost is missing
- **THEN** keep closeout pending and require owner reconciliation without deleting standing resources.
