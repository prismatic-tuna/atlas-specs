# Atlas on GKE

The cluster comes from [`infra/atlas-terraform/environments/gke`](../atlas-terraform/README.md).
This directory installs the mesh and deploys Atlas into the `atlas` namespace.

## What runs

| Component         | Version | Role                                                                                                                           |
| ----------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------ |
| cert-manager      | v1.21.3 | Runs certificate requests.                                                                                                     |
| google-cas-issuer | v0.15.0 | cert-manager issuer (`mesh/cas-issuer.yaml`) that sends requests to the Google CAS pool `atlas-mesh`, using Workload Identity. |
| istio-csr         | v0.20.0 | Replaces istiod's built-in CA, so every sidecar and istiod certificate is signed by CAS. Workload certificates last 24 h.      |
| Istio + Istio CNI | 1.32.1  | Sidecar mode, `global.platform=gke`. Namespace-wide STRICT mTLS and default deny.                                              |

Workload keys are generated in each sidecar and never stored in Secrets. The
root CA key is held by Google CAS and never enters the cluster. The issuer's
Google service account can only request certificates from the mesh pool, and
the pool only signs SPIFFE IDs under `spiffe://cluster.local/ns/` and `*.svc`
DNS names.

The only allowed mesh call is `api-gateway` → `auth-service` on the ten
AuthService RPC paths (`apps/mesh-policy.yaml`). Both apps keep plaintext on
the pod's loopback and the sidecars carry it across pods over mTLS, as in the
[kind trial](../dev-mesh/README.md).

## Limits of the current apps

- `auth-service` and the gateway start only in Development mode, with
  in-memory data. Restarting a pod loses accounts and sessions. Run one
  replica each.
- `feature-flag-service` is not deployed: it needs a shared Mongo database
  with Auth. Gateway routes that use it (`/api/flags`, `/api/tenant/config`)
  will fail until it is.
- Nothing is exposed publicly. There is no Gateway, Ingress or LoadBalancer.
  Use `kubectl port-forward` to reach a service.
- `auth-service` has no readiness probe: it listens only on loopback over
  HTTP/2, which kubelet probes cannot reach.

## Deploy

The `GKE deploy` workflow (`.github/workflows/gke-deploy.yml`) only plans on a
push to `main` or a default manual run. A manual `main` run with `apply`
checked, a successful eligible plan and owner approval can apply Terraform,
run `install-mesh.sh`, build images, run `deploy.sh` by digest, and run
`verify.sh`. See the [runbook](../atlas-terraform/docs/sync-workflow.md) for
bootstrap and plan review. The workflow's smoke checks are not the full mTLS
acceptance suite or production validation.

The standing CAS issuer defaults to GSA impersonation. See the
[staged direct WIF migration](../atlas-terraform/docs/cas-issuer-migration.md)
for the separate owner approvals and renewal evidence required before legacy
access can be retired.

| Script                                      | Purpose                                                                                                            |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `bootstrap-ci.sh PROJECT_ID OWNER/REPO`     | One-time: APIs, state bucket, pipeline identities, Workload Identity Federation, GitHub environments and variables |
| `install-mesh.sh CONTEXT PROJECT_ID`        | cert-manager, google-cas-issuer, istio-csr, Istio and CNI                                                          |
| `deploy.sh CONTEXT AUTH GATEWAY ADMIN DOCS` | Namespace, mesh policy and workloads, by image digest                                                              |
| `verify.sh CONTEXT GATEWAY_IMAGE`           | CAS issuer and certificate checks, allowed and denied RPCs, plaintext rejection                                    |

To seed the demo account for manual testing, create the optional dev seed
password once:

```bash
kubectl create namespace atlas --dry-run=client -o yaml | kubectl apply -f - && kubectl -n atlas create secret generic auth-dev-seed --from-literal=password="$(openssl rand -base64 18)"
```

`cloudbuild-build.yaml` remains for building a single image with Cloud Build
outside the workflow; the workflow builds on GitHub-hosted runners.

## Check mTLS

```bash
kubectl -n atlas exec deploy/api-gateway -c istio-proxy -- pilot-agent request GET certs
```

The certificate chain should end at the CAS root `atlas-mesh-root` with a SPIFFE URI
`spiffe://cluster.local/ns/atlas/sa/atlas-gateway`. For the full acceptance
checklist, use G1–G9 in the
[ATLAS-215 gates](../atlas-terraform/docs/atlas-215-staging-procedure.md).

## Root rotation

The CAS root CA is valid for ten years, and rotating it is not automated
here. Plan it as its own approved, multi-day change that follows the order of
checks in ATLAS-215 G8 (dual trust, canary, signer cutoff, old-leaf hold and
retirement; see
[the staging procedure](../atlas-terraform/docs/atlas-215-staging-procedure.md)).
G8's time budget does not apply: define the old-leaf hold in that change to
cover the 24 h workload certificate lifetime plus a drain reserve and the
declared clock skew. That change must also cover what this setup
assumes:

- `install-mesh.sh` creates the `istio-root-ca` trust bundle only once and
  never overwrites it; bundle edits during rotation are made directly.
- Each deploy checks that the bundle contains the root named by the
  repository variable `MESH_ROOT_CA` (default `atlas-mesh-root`), passed to
  `install-mesh.sh` as `ROOT_CA`. Point it at the new root before the old root
  leaves the bundle.
- Terraform manages only `atlas-mesh-root`. The change must say how Terraform
  state and `cas.tf` follow the new CA, and how CAs left outside Terraform are
  retired (see teardown in `sync-workflow.md`).

## CAS limits

- DevOps tier keeps no record of issued certificates and publishes no
  revocation lists. Certificates are short-lived instead.
- If CAS is unreachable, existing certificates keep working until they
  expire (up to 24 h), but new pods cannot join the mesh.
- A deleted CA stays pending deletion for a grace period, and its ID cannot
  be reused during that time.
