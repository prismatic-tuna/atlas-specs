# Contract: `infra/gcp/gke/install-mesh.sh`

## Invocation

```text
install-mesh.sh KUBE_CONTEXT
```

Called by the approval-gated deploy after Terraform apply and **before** the
workload deploy. Never run by hand. `set -euo pipefail`. Environment:
`MESH_PROJECT_ID`, `MESH_REGION`, `MESH_CA_POOL`, `MESH_ROOT_CA`,
`MESH_CAS_ISSUER_SA` (data-model.md `MeshEnv`), all required.

Needs `kubectl`, `helm`, `gcloud`; exit `2` if a tool, the argument or any
variable is missing, before any cluster or cloud call. Safe to re-run: every
step is `upgrade --install`, server-side apply or create-if-absent.

## Steps (in order; any failure exits non-zero)

| #   | Step                                                                                                                              | Waits for                               |
| --- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| 1   | Reach the cluster (`kubectl get --raw /version`)                                                                                  | —                                       |
| 2   | Read the CAS root certificate (`gcloud privateca roots describe`); fail if not a PEM certificate                                  | —                                       |
| 3   | Ensure namespaces `cert-manager`, `istio-system`; apply `mesh/istio-system-quota.yaml`                                            | —                                       |
| 4   | cert-manager `CERT_MANAGER_VERSION`, CRDs on, images by digest                                                                    | `--wait --timeout 5m`                   |
| 5   | google-cas-issuer `CAS_ISSUER_VERSION` with Workload Identity annotation `MESH_CAS_ISSUER_SA`                                     | `--wait --timeout 5m`                   |
| 6   | Apply `mesh/cas-issuer.yaml` with `${PROJECT_ID}`, `${REGION}`, `${CA_POOL}` substituted in memory                                | `googlecasissuer/istio-ca` Ready, 120 s |
| 7   | Trust bundle: create Secret `istio-root-ca` if absent; if present, fail unless it contains the root from step 2 (never overwrite) | —                                       |
| 8   | istio-csr `ISTIO_CSR_VERSION` (data-model.md `IstioCsrConfig`)                                                                    | `certificate/istiod` Ready, 180 s       |
| 9   | `istio/base`, `istio/cni`, `istio/istiod` `ISTIO_VERSION` (data-model.md `IstiodConfig`)                                          | `--wait --timeout 5m` each              |
| 10  | Rollouts `daemonset/istio-cni-node`, `deployment/istiod`                                                                          | 180 s each                              |
| 11  | Server-side apply Namespace `atlas` with label `istio-injection: enabled`, field manager `atlas-mesh`                             | —                                       |
| 12  | Apply `mesh/mesh-policy.yaml`                                                                                                     | —                                       |

Final line: `Mesh installed on context <ctx> with CAS pool <pool>`.

## Output rules

Never prints the PEM, Secret data, kubeconfig or Helm values containing
them; no `set -x`. Errors name objects and steps only.

## Runbook notes (header comment of the script)

- A failed release that leaves a rejected policy live: redeploy the last good
  commit through the same gate; in an emergency the owner re-applies the last
  known-good `mesh-policy.yaml`.
- Root rotation is a separate, approved, multi-day change; bundle edits are
  made directly and this script only checks them.
- CAS root deletion on teardown may be blocked by unexpired leaves: wait for
  them to expire (≤ 24 h) and retry; never relax deletion safeguards without
  approval.
