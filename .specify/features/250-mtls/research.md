# Research: Service-to-service mTLS

Phase 0 output for [plan.md](plan.md). Sources: the spec's Stack field and
Design section, the Atlas constitution, the repository's infrastructure
instructions (`infra/atlas-terraform/AGENTS.md`), the legacy mesh files in
the current checkout (`infra/gke/install-mesh.sh`, `infra/gke/verify.sh`,
`infra/gke/apps/mesh-policy.yaml`, `infra/atlas-terraform/environments/gke/cas.tf`,
read as prior art only), the AuthService and gateway sources, and general
knowledge of Istio, cert-manager, istio-csr, google-cas-issuer and CAS. No
network, cluster, build or git command was run. Image digests are resolved at
implementation time (R-3).

## R-1 CAS pool and root CA (R-250-2, D-250-2)

- **Decision**: In `infra/gcp/terraform/cas.tf`:
  `google_project_service.privateca` (`disable_on_destroy = false`);
  `google_privateca_ca_pool.mesh` named `${var.cluster_name}-mesh`, tier
  `DEVOPS`, `publish_ca_cert = false`, `publish_crl = false`, issuance policy
  `maximum_lifetime = "86400s"`, RSA ≥ 2048 or ECDSA P-256 keys, baseline
  `is_ca = false` with `digital_signature`, `key_encipherment`,
  `server_auth`, `client_auth`, and a CEL identity constraint admitting only
  `URI` SANs starting `spiffe://cluster.local/ns/` and `DNS` SANs ending
  `.svc`; `google_privateca_certificate_authority.mesh_root`,
  `SELF_SIGNED`, 10-year lifetime, `EC_P256_SHA256`, `max_issuer_path_length = 0`,
  `deletion_protection = var.deletion_protection`, `skip_grace_period = false`,
  `ignore_active_certificates_on_deletion = false`.
- **Rationale**: DevOps tier fits short-lived certificates (no issuance
  records, no CRLs). The CEL constraint makes the pool unable to sign
  anything but mesh identities, even if the issuer's account is misused. The
  root key is a Google-managed HSM-backed key with audit logs (D-250-2).
  Deletion safeguards stay on (spec Risks).
- **Alternatives considered**: Enterprise tier (records and CRLs unneeded for
  24 h leaves, higher cost); a subordinate CA under an offline root (adds a
  rotation layer the spec doesn't ask for); Istio's self-signed CA (rejected
  by D-250-2).

## R-2 Issuer identity and IAM (G-4)

- **Decision**: `google_service_account.cas_issuer`
  (`${var.cluster_name}-cas-issuer`); `google_privateca_ca_pool_iam_member`
  granting `roles/privateca.certificateRequester` on the pool only;
  `google_service_account_iam_member` granting
  `roles/iam.workloadIdentityUser` to
  `serviceAccount:${var.project_id}.svc.id.goog[cert-manager/cert-manager-google-cas-issuer]`.
  Outputs `cas_pool`, `cas_root_ca`, `cas_issuer_service_account` are declared
  in `cas.tf`. No new input variables.
- **Rationale**: Least privilege at pool scope, additive members only, no
  key. Keeping outputs in `cas.tf` keeps the change in one delivered file.
- **Alternatives considered**: Project-level requester role (too broad);
  a JSON key in a Secret (forbidden by G-2); editing the root's
  `outputs.tf` (a file this feature doesn't deliver).

## R-3 Installer and version pinning (R-250-1, G-7)

- **Decision**: `install-mesh.sh` uses `helm upgrade --install` with
  constants `CERT_MANAGER_VERSION=v1.21.3`, `CAS_ISSUER_VERSION=v0.15.0`,
  `ISTIO_CSR_VERSION=v0.20.0`, `ISTIO_VERSION=1.32.1`, OCI charts from
  `quay.io/jetstack/charts` and Istio charts from the official Istio chart
  repository. Every component image is set by digest through chart values
  (`image.digest` for the Jetstack charts; full image references for
  `pilot`, `global.proxy.image` and the CNI image). Digests are constants
  next to the versions (plan O-3).
- **Rationale**: Charts are the supported install for all four components.
  The injected `istio-proxy` must be by digest too, or the namespace's
  digest-only image rule fails after injection.
- **Alternatives considered**: `istioctl install` (covers Istio only);
  committed rendered manifests (large, drift from charts); tag-only images
  (violates G-7).

## R-4 Istio with CNI and CAS through istio-csr (R-250-1, R-250-2)

- **Decision**: Order: namespaces `cert-manager` and `istio-system`;
  `mesh/istio-system-quota.yaml`; cert-manager (`crds.enabled=true`);
  google-cas-issuer with the Workload Identity annotation; `mesh/cas-issuer.yaml`
  with `${PROJECT_ID}`, `${REGION}`, `${CA_POOL}` substituted by Bash
  parameter expansion; wait `GoogleCASIssuer istio-ca` Ready (120 s); trust
  bundle (R-7); istio-csr with issuer `istio-ca`/`GoogleCASIssuer`/
  `cas-issuer.jetstack.io`, `app.server.maxCertificateDuration=24h`, root CA
  file from the bundle; wait `certificate/istiod` Ready; `istio/base`;
  `istio/cni` with `global.platform=gke`; `istio/istiod` with
  `global.platform=gke`, `cni.enabled=true`,
  `global.caAddress=cert-manager-istio-csr.cert-manager.svc:443`,
  `env.ENABLE_CA_SERVER=false` (top-level istiod chart values); rollouts of `istio-cni-node` and
  `istiod` (180 s).
- **Rationale**: With CNI, pods need no `istio-init` with `NET_ADMIN`, which
  the namespace's Pod Security `baseline` would refuse (AC-250-3). Disabling
  the CA server makes istio-csr the only signer, so every sidecar and
  istiod certificate comes from CAS. The quota is required on GKE for
  `system-node-critical` pods outside `kube-system`. Istio's default
  workload certificate TTL is 24 h; istio-csr caps at 24 h; the CAS pool
  caps at 24 h.
- **Alternatives considered**: Ambient mode (no per-pod sidecar, but the
  spec's design is sidecar-based and RPC-path policy would need waypoints);
  `istio-init` (privileged, refused by R-250-1).

## R-5 Policy objects (R-250-3, R-250-4, R-250-5)

- **Decision**: `mesh/mesh-policy.yaml` in namespace `atlas`:
  `PeerAuthentication default` (`mtls.mode: STRICT`);
  `AuthorizationPolicy default-deny` (`spec: {}`);
  `AuthorizationPolicy gateway-to-auth` (selector `app: auth-service`,
  `ALLOW`, `from.source.principals: [cluster.local/ns/atlas/sa/atlas-gateway]`,
  `to.operation.methods: [POST]`, `ports: ["5001"]`, `paths:` the ten exact
  paths); `Sidecar auth-service` (ingress port 5001 `GRPC`,
  `defaultEndpoint: 127.0.0.1:5001`); `Sidecar api-gateway` (egress port 5001,
  `bind: 127.0.0.1`, `captureMode: NONE`, hosts
  `./auth-service.atlas.svc.cluster.local`).
- **Rationale**: Exact paths, not prefixes, so `Register`, `ListDevices` and
  `RevokeDevice` stay denied. AuthService listens on loopback only, so its
  sidecar must forward inbound traffic to loopback. The gateway already
  dials `127.0.0.1:5001` with plaintext credentials allowed only on
  loopback, so the gateway's sidecar listens there and no app TLS setting is
  needed (R-250-5). Istio principals omit the `spiffe://` prefix. The egress
  rule adds a listener only; it does not restrict the gateway's other
  outbound traffic, which no requirement covers.
- **Alternatives considered**: Path prefix `/atlas.auth.v1.AuthService/*`
  (admits unlisted RPCs); `DENY` rules for unlisted paths (allow-list is
  simpler and fails closed); app listening on `0.0.0.0` (widens exposure).

## R-6 Namespace label ownership (R-250-3, G-6)

- **Decision**: `install-mesh.sh` server-side-applies a Namespace `atlas`
  object containing only `metadata.labels.istio-injection: enabled`, with
  field manager `atlas-mesh`, then applies `mesh/mesh-policy.yaml`. The
  deploy calls `install-mesh.sh` before the workload deploy, so the label,
  STRICT and default deny exist before any workload pod is created.
- **Rationale**: Server-side apply records the label under its own manager,
  so the workload deploy's client-side apply of the namespace file neither
  owns nor removes it. The namespace file stays with its owner.
- **Alternatives considered**: Editing the namespace manifest (another
  owner's file); `kubectl label` (works, but leaves ownership unrecorded).

## R-7 Trust bundle and root rotation (R-250-8)

- **Decision**: The bundle is Secret `istio-root-ca` (key `ca.pem`) in
  `cert-manager`, created once by `install-mesh.sh` from
  `gcloud privateca roots describe "$MESH_ROOT_CA" --pool "$MESH_CA_POOL"`
  (public certificate only). Later runs never overwrite it; they fail if it
  lacks the configured root. istio-csr publishes it to ConfigMap
  `istio-ca-root-cert` in each namespace. `checks/mesh.sh` compares SHA-256
  fingerprints: the configured CAS root must appear in both the Secret and
  the ConfigMap in `atlas`.
- **Rationale**: A dual-root bundle written during an approved rotation must
  survive redeploys. Comparing fingerprints avoids printing PEM bodies.
- **Alternatives considered**: Rewriting the bundle each deploy (breaks
  rotation); trusting CAS's published CA cert URL (publishing is off).

## R-8 Check script structure (R-250-7)

- **Decision**: `checks/mesh.sh KUBE_CONTEXT`, `set -euo pipefail`, needs
  `MESH_PROJECT_ID`, `MESH_REGION`, `MESH_CA_POOL`, `MESH_ROOT_CA` in the
  environment (exit `2` if any is missing or a tool is absent). Twelve
  checks in fixed order, stop at the first failure, one `PASS <id>` or
  `FAIL <id>: <reason>` line each. Probe objects carry a per-run suffix and
  label `atlas.dev/verify-probe=true`, are deleted by a `trap`, and
  leftovers older than 1 h are swept at start; the script fails itself after
  45 min.
- **Rationale**: Same output and exit conventions as `verify.sh`, which runs
  it. Overlapping or interrupted runs never share or delete each other's
  probes.
- **Alternatives considered**: One check per script (harder to share probe
  setup); a long-lived probe deployment (a standing extra identity in the
  namespace).

## R-9 Making gRPC calls from the check

- **Decision**: RPCs are made with Node's built-in `http2` module inside a
  container running the gateway's image (read from Deployment `api-gateway`,
  container `app`, which must be a digest): `POST` to
  `/atlas.auth.v1.AuthService/<Method>` with `content-type: application/grpc`,
  `te: trailers`, a 5-byte empty gRPC frame and a 3 s deadline; the result is
  the `grpc-status` value, or `conn-error` when the connection is refused or
  reset. Allowed, unlisted and missing-JWT calls run in a Ready gateway pod
  of the current image (`kubectl exec -c app`, binary `GATEWAY_NODE`, plan
  O-8). Wrong-identity and plaintext calls run in two probe pods with the same
  image: one meshed with a throwaway service account and its own `Sidecar`,
  one with `sidecar.istio.io/inject: "false"` calling
  `auth-service.atlas.svc.cluster.local:5001`.
- **Rationale**: No dependency on the gateway's source layout or generated
  code, no extra image, and the allowed call comes from the real gateway
  identity. Envoy answers RBAC denials to gRPC requests with
  `grpc-status: 7`, while AuthService answers a missing JWT with `16`, so
  the two sources are told apart.
- **Alternatives considered**: `grpcurl` image (an extra image to pin, and no
  server reflection); ephemeral debug containers (cannot be removed from the
  gateway pod); importing the gateway's generated client (couples to the
  image's file layout).

## R-10 AuthService production mode (R-250-6, G-3)

- **Decision**: New options section `AuthTransport`: `Mode` (`Loopback` or
  `Mesh`) and `AllowedPeers` (SPIFFE URIs). Startup rules: Development
  allows either mode (default `Loopback`); Production starts only with
  `Mode=Mesh` and at least one allowed peer, refuses `DevSeed:Password`, and
  refuses any configured listener that is not loopback; every other
  environment is refused as today. In `Mesh` mode a gRPC interceptor rejects,
  with `PermissionDenied` and before any handler, every call whose
  `x-forwarded-client-cert` header is missing or whose last element's `URI=`
  is not an allowed peer. `/healthz` is unaffected. The switch is staged
  (plan O-4): Mesh mode in Development first, `checks/mesh.sh` passes
  (proving the sidecar forwards the peer identity), then Production.
- **Rationale**: The app cannot read cluster policy, but the sidecar is the
  only thing that can reach its loopback listener from another pod, and it
  sets the forwarded client-certificate header from the verified mTLS peer.
  Requiring that header means AuthService refuses work whenever the mesh is
  not in front of it. The staged switch satisfies "verification MUST pass
  before it is switched on".
- **Alternatives considered**: A boolean flag only (trusts configuration, not
  the mesh); reading `PeerAuthentication` via the Kubernetes API (needs a
  token and RBAC); app-level TLS (rejected by D-250-1).

## R-11 Tools and where they run (G-1, G-5, G-7)

- **Decision**: Hosted `repo` job: `kubeconform` (with a CRD schema catalog
  pinned to a commit, no `-ignore-missing-schemas`), `istioctl` 1.32.1
  (`analyze --use-kube=false`), `shellcheck`. Deploy runner: `kubectl`,
  `helm`, `istioctl` 1.32.1, `gcloud`, `jq`, `openssl`. All pinned by version
  and checksum by the workflow owners (plan O-1).
- **Rationale**: Static checks need no cluster; live steps need the deploy
  identity and run only after approval.
- **Alternatives considered**: Scripts downloading their own tools (hidden,
  unpinned downloads).

## R-12 AC-250-4 negative run

- **Decision**: In an owner-approved run, render `gateway-to-auth` with the
  principal replaced by `cluster.local/ns/atlas/sa/atlas-nobody`, apply it,
  run `checks/mesh.sh` and require exit `1` with `FAIL allowed-rpc`, then
  re-apply `mesh/mesh-policy.yaml` and require `checks/mesh.sh` to pass. The
  restore runs from a `trap`, so it happens even if the check is interrupted.
- **Rationale**: Proves the allowed-RPC check depends on the policy, not on a
  side path. Restoring through the same apply matches the spec's runbook.
- **Alternatives considered**: A copy of the namespace for tests (needs
  copies of both workloads, and proves a different policy object).

## R-13 Output hygiene (G-2)

- **Decision**: Scripts never run `set -x`, `kubectl get secret -o yaml`,
  `kubectl describe`, or print PEM, tokens or kubeconfig. Certificate output
  is limited to SAN URIs, `notBefore`/`notAfter` and SHA-256 fingerprints.
  The bundle Secret is read only to compute fingerprints.
- **Rationale**: Deploy logs are visible to repository readers.
- **Alternatives considered**: None.
