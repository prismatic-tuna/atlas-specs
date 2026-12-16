# GKE mTLS options: cert-manager internal CA vs Gateway API vs CAS vs Cloud Service Mesh

Status: **decided 2026-12-08.** The owner first chose option B (cert-manager
internal CA), then moved straight to option D the same day: Google CAS behind
istio-csr through `google-cas-issuer`, on one zonal GKE Standard cluster. The
`atlas-sandbox` VM is retired. The implementation is in
[`environments/gke`](../environments/gke) (`cas.tf`) and
[`infra/gke`](../../gke/README.md). This page records the comparison.

## 1. Question

Can Atlas switch fully to a GKE cluster with **cert-manager and a
self-signed/internal CA**, plus **GKE Gateway API with a ConfigMap CA**, and
test mTLS cheaply, instead of using **Google CAS** or **Cloud Service Mesh
(managed control plane)**?

Short answer: **yes for the test environment, with three corrections to the
suggested recipe** (§3). The recommended setup is the one already proven in
the [kind trial](../../dev-mesh/README.md) and planned in
[ATLAS-215](atlas-215-staging-procedure.md): upstream Istio with istio-csr
backed by a cert-manager internal CA. Gateway API with a ConfigMap CA solves a
different problem (load balancer to backend), not Gateway → Auth.

## 2. Verified facts and open checks

Verified from Google and Gateway API documentation on 2026-12-08 (search
results; pages listed in §8):

- **GKE free tier:** US$74.40/month credit per **billing account**, enough for
  the management fee of **one** zonal Standard **or** one Autopilot cluster.
  It does not cover regional clusters, nodes, disks, NAT, load balancers or
  logging. Unused credit does not roll over. The fee is otherwise
  US$0.10/cluster-hour.
- **Cloud Service Mesh:** billed per client (mesh-enabled pods count). Included
  in GKE Enterprise. Its built-in CA (Mesh CA) has no per-certificate charge
  but no SLA. CAS is billed separately and has an SLA. The CA must be chosen
  before provisioning the control plane; changing it later is not supported.
- **Gateway API `BackendTLSPolicy`:** upstream, a single `caCertificateRefs`
  entry pointing to a `ConfigMap` (key `ca.crt`) is **Core** support. GKE
  requires the policy and its target in the same namespace, and it does not
  apply to TLS passthrough.
- **Frontend mTLS on Google load balancers** validates client certificates
  against a Certificate Manager **TrustConfig** in the same location as the
  Gateway, not a Kubernetes ConfigMap.

**Not verified** (the docs host was unreachable from this session; check before
the phase that depends on it):

- Whether GKE's `gke-l7-*` GatewayClasses accept `BackendTLSPolicy` with a
  ConfigMap CA, and its launch stage. If not, the Google load balancer's
  backend TLS does not validate the pod certificate against that CA.
- Whether GKE maps the upstream Gateway `frontendValidation` field to a
  TrustConfig, or needs a GKE-specific policy.
- Current Cloud Service Mesh per-client price and CAS DevOps/Enterprise prices.
- Whether upstream Istio with Istio CNI runs on **Autopilot** (it needs a
  privileged node agent). ATLAS-215 chose Standard; keep that unless verified.

## 3. Corrections to the suggested free-friendly recipe

1. **"Free control plane" is not a free cluster.** The free-tier credit offsets
   only the management fee, once per billing account; if another zonal or
   Autopilot cluster already uses it, there is no offset. Nodes, disks and
   egress are billed from the first minute. Under the ATLAS-215 rules, credits
   are not subtracted from gross and ₫0 net is unverified, so budgets stay
   on gross. On Autopilot, every sidecar's resource requests are billed too.
2. **A self-signed `ClusterIssuer` must not sign the leaves directly.** A
   `SelfSigned` issuer makes every certificate its own root, so peers cannot
   verify each other. Use it only to bootstrap one CA certificate, then issue
   leaves from a `CA` issuer (example in §5).
3. **Mounting leaf Secrets into application containers makes the app own
   TLS.** Repo decisions say Istio is the only TLS termination on
   Gateway → Auth; app-owned TLS on the same hop is ruled out. It also:
   - puts private keys in Kubernetes Secrets, readable by anyone with
     `get secrets` in the namespace;
   - requires the Node Gateway and .NET Auth to reload rotated certificates
     from disk, which they do not do today (Secret volumes update eventually;
     `subPath` mounts never update);
   - gives no policy layer (STRICT, AuthorizationPolicy, RPC allowlist).

   It is true that Secrets are cluster objects, so they survive node-pool or
   machine-type changes. Pods are still drained and rescheduled when nodes
   are replaced. With istio-csr, certificates are issued in memory per pod
   and keys never reach Secrets, which also survives node changes.

## 4. Comparison

|                                   | A. cert-manager CA + app-mounted Secrets | **B. cert-manager CA + istio-csr + upstream Istio (recommended for test)** | C. GKE Gateway API + ConfigMap CA               | D. Google CAS (via `google-cas-issuer`)                                    | E. Cloud Service Mesh, managed control plane      |
| --------------------------------- | ---------------------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------- |
| Covers Gateway → Auth (east-west) | Only with app-owned TLS (ruled out)      | Yes, sidecar mTLS                                                          | **No.** Load balancer → backend only            | Yes, as issuer behind B                                                    | Yes                                               |
| CA cost                           | None                                     | None                                                                       | None for the CA; LB and forwarding rules billed | Monthly per-CA fee plus per-certificate on DevOps tier (prices unverified) | Mesh CA included; CAS extra                       |
| Other cost                        | Nodes only                               | Nodes; sidecar CPU/memory                                                  | External or internal Application LB             | Same as B                                                                  | Per-client mesh fee (unverified)                  |
| Key custody                       | Keys in Secrets (etcd)                   | Keys in sidecar memory; CA key in one Secret in `cert-manager` ns          | CA cert only (public)                           | CA key in Google HSM/managed                                               | Google-managed                                    |
| Rotation                          | Needs app reload                         | Automatic SDS hot reload                                                   | N/A                                             | Automatic (as B)                                                           | Automatic                                         |
| Authorization policy              | None                                     | AuthorizationPolicy, STRICT                                                | LB/Gateway level only                           | As B                                                                       | Istio APIs (subset; supported-features list)      |
| Fits repo decisions               | No                                       | Yes (dev-mesh, ATLAS-215)                                                  | Only for north-south, which is not approved yet | Yes, later                                                                 | Was excluded by ATLAS-215; needs new decision     |
| Production suitability            | Low                                      | Medium: CA key is in-cluster, no HSM, no SLA                               | For edge TLS/mTLS only                          | High: managed keys, SLA, audit                                             | High, with vendor coupling and CA chosen up front |
| Reversibility                     | Easy                                     | Easy                                                                       | Easy                                            | Issuer swap only                                                           | Hard: CA choice cannot change                     |

**Recommendation:** use **B** on one zonal GKE Standard cluster as the full
test switch. Keep **D** as the later production issuer swap (only the issuer
changes; workloads and policies stay). Use **C** only if a public or internal
north-south Gateway is approved, and for client mTLS there use a Certificate
Manager TrustConfig. Treat **E** as a separate evaluation, because it replaces
the reviewed Istio pins and the CA choice is permanent.

## 5. Plan for the recommended test setup

Each phase needs its own approval. Pins carry over from the kind trial:
Istio/CNI 1.32.1, cert-manager 1.21.3, istio-csr 0.20.0; reconfirm before use.

### P0 — decisions (no spend)

- Owner approves B as the test-environment design and re-sequences CAS (§6).
- Confirm whether the billing account's GKE free-tier credit is unused.
  Regardless, budget on gross.
- Resolve the "Not verified" items in §2 that later phases depend on.

### P1 — Terraform PR (no apply)

Propose in a separate PR, with plans kept private: the GKE API, one zonal Standard cluster in `asia-southeast1-a`, one
node pool of two `e2-standard-2` nodes, private nodes with Cloud NAT, no
autoscaling, no Service `LoadBalancer`, no Gateway resources. Static
validation runs in GitHub Actions.

Cheaper choices and their trade-offs:

- **Spot VMs** cut node cost but preemption invalidates the ATLAS-215 drain
  and expiry witnesses. Use them only for informal dev runs, not gated trials.
- **One node** is cheaper but hides cross-node mTLS. Keep two for gated runs.
- **Mirroring images to Artifact Registry** removes the NAT gateway and NAT IP,
  but `atlas-repo` does not exist and needs its own PR.
- Tear down after each run; never leave the cluster idle.

Rough gross for one 12-hour gated run, from the ATLAS-215 table: about
US$4.07 list, of which US$1.20 is the management fee that the free tier
might offset. Reprice before approval.

### P2 — install (after spend approval)

Bootstrap the internal CA the correct way (illustration, not applied):

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata: { name: atlas-bootstrap-selfsigned }
spec: { selfSigned: {} }
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata: { name: atlas-mesh-root, namespace: cert-manager }
spec:
  isCA: true
  commonName: atlas-mesh-root-staging
  secretName: atlas-mesh-root
  duration: 24h # disposable root for one trial
  privateKey: { algorithm: ECDSA, size: 256 }
  issuerRef: { name: atlas-bootstrap-selfsigned, kind: ClusterIssuer }
---
apiVersion: cert-manager.io/v1
kind: ClusterIssuer # reads its secret from the cert-manager namespace
metadata: { name: atlas-mesh-ca }
spec:
  ca: { secretName: atlas-mesh-root }
```

Then install istio-csr pointing at that issuer, Istio with istio-csr as the
CA address and the root distributed as the mesh trust anchor, Istio CNI,
namespace-wide STRICT and default deny, and the Gateway and Auth workloads.
This is the same sequence as `infra/dev-mesh/workload.sh`.

### P3 — verify

Run the ATLAS-215 gates G1–G10 unchanged; that procedure already assumes this
issuer. A self-signed root makes G8 (dual-root rotation) cheap to rehearse,
because a second root is just another `Certificate`.

### P4 — optional north-south test (separate approval)

Only if a Gateway is approved: one `gke-l7-rilb` (internal) Gateway to the
docs portal, a `BackendTLSPolicy` with a ConfigMap CA if §2 confirms GKE
supports it, and client mTLS through a TrustConfig. Adds load balancer cost.

### P5 — production issuer decision

Choose between D (CAS behind istio-csr), keeping B with an external
HSM-protected root, or E. B's in-cluster CA key is acceptable for a disposable
test, not for production trust.

## 6. Effect on CAS work

The earlier GKE-with-CAS proposal, the ATLAS-253 CAS sandbox harness and its
records were removed from `main`; they remain in Git history. CAS (option D)
stays the natural production upgrade: only the istio-csr issuer changes.

## 7. Out of scope

Project-wide IAM, default identities, any public
exposure, and production data or trust.

## 8. Sources

- [GKE pricing](https://cloud.google.com/kubernetes-engine/pricing)
- [Cloud Service Mesh pricing](https://cloud.google.com/service-mesh/pricing)
- [Configure CAS for managed Cloud Service Mesh](https://docs.cloud.google.com/service-mesh/docs/security/certificate-authority-service)
- [Secure a Gateway (GKE)](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/secure-gateway)
- [Gateway API BackendTLSPolicy](https://gateway-api.sigs.k8s.io/api-types/backendtlspolicy)
- [Gateway API TLS guide](https://gateway-api.sigs.k8s.io/guides/tls/)
- [Frontend mTLS with a private CA](https://docs.cloud.google.com/load-balancing/docs/https/setting-up-mtls-ca-ccm)
