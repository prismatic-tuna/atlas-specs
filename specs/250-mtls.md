# SPEC-250: Service-to-service mTLS

| Field    | Value                                                                                                                                        |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Status   | Draft                                                                                                                                        |
| Phase    | Services                                                                                                                                     |
| Assumes  | A GKE cluster with Workload Identity and per-service Kubernetes service accounts; gateway and AuthService talking gRPC over plaintext HTTP/2 |
| Delivers | `infra/gcp/terraform/cas.tf`, `infra/gcp/gke/mesh/` (install, CAS issuer, policies), `infra/gcp/gke/verify.sh`, AuthService production mode  |

## Context

Services must authenticate each other and encrypt every internal call. Atlas
uses a service mesh (Istio), with workload certificates issued by Google
Certificate Authority Service (CAS) through cert-manager. Applications keep
speaking plaintext HTTP/2 to their local sidecar; the sidecars do mutual TLS
and enforce which identity may call which RPC. The cluster itself is out
of scope.

## Goals

- Every internal call encrypted and mutually authenticated, with identities
  issued by CAS.
- Authorisation by workload identity down to the exact RPC path.
- Proof of these properties after every deploy.

## Out of scope

- The cluster, network and workloads.
- Running the deploy and its approval gate.
- Public ingress TLS.

## Requirements

| ID      | Requirement                                                                                                                                                                                                                                                                                                          |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-250-1 | The mesh MUST be Istio with the CNI plugin (no privileged init containers), with Istio's built-in CA disabled. Versions are pinned: Istio 1.32.1, cert-manager v1.21.3, istio-csr v0.20.0, google-cas-issuer v0.15.0.                                                                                                |
| R-250-2 | Workload certificates MUST come from a CAS DevOps pool through `GoogleCASIssuer`, with SPIFFE identities `spiffe://cluster.local/ns/<ns>/sa/<sa>` and a 24-hour lifetime. The pool and root CA are Terraform resources.                                                                                              |
| R-250-3 | The application namespace MUST enforce `PeerAuthentication` STRICT and a default-deny `AuthorizationPolicy` before any workload starts.                                                                                                                                                                              |
| R-250-4 | AuthService MUST accept calls only from the gateway's service account, and only on the exact RPC paths the gateway uses (`Login`, `Logout`, `Refresh`, `ExchangeToken`, `ExchangeFlagsToken`, `MintMembershipToken`, `GetJwks`, `GetMe`, `ListMyMemberships`, `GetPermissions`).                                     |
| R-250-5 | Applications MUST reach peers through the local sidecar on loopback, so app-level TLS settings stay unset; a plaintext connection from outside the mesh MUST be refused.                                                                                                                                             |
| R-250-6 | AuthService MUST gain a production mode (it otherwise refuses to start outside Development) that runs only when the mesh enforces R-250-3 and R-250-4; verification MUST pass before it is switched on.                                                                                                              |
| R-250-7 | `verify.sh` MUST prove: CAS issuer ready; all mesh certificate requests issued by CAS; the gateway's certificate carries its exact SPIFFE ID; the allowed RPC succeeds; an unlisted RPC is denied; a wrong identity is denied; a missing JWT is rejected by AuthService; plaintext from outside the mesh is refused. |
| R-250-8 | Root CA rotation is a separate, approved, multi-day change; `verify.sh` MUST check the trust bundle contains the configured root and fail otherwise.                                                                                                                                                                 |

## Design

```mermaid
flowchart LR
  subgraph NS["atlas namespace: STRICT mTLS, default deny"]
    G[api-gateway] --> GS[gateway sidecar]
    GS -- "mTLS, SPIFFE sa/atlas-gateway" --> AS[auth sidecar]
    AS --> A[auth-service]
  end
  CM["cert-manager + istio-csr"] -- CSR --> CAS[("Google CAS pool")]
  GS -. certificate .- CM
  AS -. certificate .- CM
```

> **D-250-1** Mesh-level mTLS, not in-app TLS. _Reason:_ one consistent
> policy for every service, certificates rotated without app changes,
> authorisation by identity and RPC path. Rejected: app-level mTLS per
> service (each stack re-implements rotation and policy).

> **D-250-2** CAS as the issuing CA through cert-manager, not Istio's own CA.
> _Reason:_ the root key lives in a Google-managed HSM-backed service with
> audit logs; Istio's CA would keep it in a cluster secret.

## Acceptance criteria

| ID       | Check                                                                             | How it runs                                                   |
| -------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| AC-250-1 | Mesh and policy manifests validate                                                | `kubeconform` and `istioctl analyze` on `infra/gcp/gke/mesh/` |
| AC-250-2 | All eight checks in R-250-7 pass after a deploy                                   | `infra/gcp/gke/verify.sh`                                     |
| AC-250-3 | Pods in the application namespace have no `istio-init` container                  | `verify.sh`                                                   |
| AC-250-4 | Removing the gateway from the AuthService policy makes the allowed-RPC check fail | negative run of `verify.sh` against a test policy             |

## Risks

| Risk                                                      | Mitigation                                                                                                                  |
| --------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| A failed release leaves a rejected policy live            | Runbook: redeploy the last good commit through the same gate; manual restore of the last known-good policy for emergencies. |
| CAS root deletion blocked by unexpired leaves on teardown | Documented wait-and-retry; never change deletion safeguards without approval.                                               |
