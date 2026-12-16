# Contract: `infra/gcp/gke/check-mesh.sh` (AC-250-1)

Run with no arguments from the repository root by the `repo` job (the
`check-*.sh` convention) on GitHub-hosted Actions. No cloud credentials, no
cluster. `set -euo pipefail`. One line per finding:
`<AC-id|policy|shellcheck> <file> <reason>`. Exit `0` pass, `1` findings,
`2` missing tool.

**Needs**: `kubeconform`, `istioctl` 1.32.1, `shellcheck`, pinned on the
runner (plan O-1). Constant `CRD_CATALOG_REF` pins the CRD schema catalog to
a commit.

| Step             | Fails when                                                                                                                                                                                                                                                                                                    |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AC-250-1 schema  | `kubeconform -strict -summary` over `infra/gcp/gke/mesh/*.yaml`, with the default schemas plus the pinned CRD catalog and no `-ignore-missing-schemas`, reports any invalid or unknown resource                                                                                                               |
| AC-250-1 analyze | `istioctl analyze --use-kube=false` over the same files reports any `Error` or `Warning`                                                                                                                                                                                                                      |
| policy           | `mesh-policy.yaml` differs from data-model.md: STRICT missing, `default-deny` spec not empty, `gateway-to-auth` principals not exactly the gateway, paths not exactly the ten, any `*` in a path; `cas-issuer.yaml` has a token other than `${PROJECT_ID}`, `${REGION}`, `${CA_POOL}` or any credential field |
| layout           | A file other than the three in data-model.md is in `mesh/`                                                                                                                                                                                                                                                    |
| shellcheck       | `shellcheck` reports anything on `install-mesh.sh`, `check-mesh.sh`, `checks/mesh.sh`                                                                                                                                                                                                                         |

The policy step reads YAML with `kubeconform -output json` plus fixed-string
matching of the policy file's path list; it does not need `yq`.
