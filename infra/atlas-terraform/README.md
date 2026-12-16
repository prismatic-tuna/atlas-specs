# Atlas Terraform

Atlas runs on one zonal GKE Standard cluster in `asia-southeast1`. Service-to-
service mTLS comes from Istio sidecars, with certificates issued by Google
Certificate Authority Service (CAS) through istio-csr. The `atlas-sandbox` VM
is retired.

- `environments/gke/`: the Terraform root. It covers the required APIs, a
  dedicated VPC with private nodes and Cloud NAT, the cluster and its node pool,
  a minimal node service account, the `atlas-repo` Artifact Registry, and the
  CAS mesh pool, root CA and issuer service account (`cas.tf`).
  State lives in a GCS bucket (see the runbook).
- [`../gke/`](../gke/README.md): cluster bootstrap (cert-manager,
  google-cas-issuer, istio-csr, Istio) and the Atlas workloads and mesh policy.
- [Runbook](docs/sync-workflow.md): one-time pipeline bootstrap, how the
  `GKE deploy` workflow plans, applies and deploys, manual access, teardown and
  emergency changes.
- [Test mesh certificate renewal](docs/gke-control-plane-renewal.md): serving
  certificate settings, rollout and rollback, and issuance measurement.
- [mTLS options comparison](docs/gke-mtls-options-comparison.md): the
  options considered (internal CA, Gateway API, CAS, Cloud Service Mesh).
- [ATLAS-215 gates](docs/atlas-215-staging-procedure.md): the mTLS
  acceptance checks (G1–G10), written for a one-off trial. Reuse its checks on
  this cluster; its one-off trial limits no longer apply.
- [ATLAS-12 first-window proposal](proposals/atlas12-first-window/decision.md):
  review-only inventory, acceptance boundary and live-stage no-go.

Static validation (`scripts/validate.sh`) runs in GitHub Actions on every
push that touches this directory or `infra/gke`.
