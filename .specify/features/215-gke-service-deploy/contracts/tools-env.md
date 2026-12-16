# Contract: `infra/gcp/gke/tools.env`

A sourceable file of plain `KEY=value` lines. No command substitution, no
expansions, no secrets.

| Key                           | Format                                                 | Used by                                               |
| ----------------------------- | ------------------------------------------------------ | ----------------------------------------------------- |
| `KUBECTL_VERSION`             | `X.Y.Z` (no `v`)                                       | installer; `deploy.sh`/`verify.sh` client check       |
| `KUBECTL_SHA256`              | 64 lowercase hex, for `linux/amd64` `kubectl`          | installer                                             |
| `KUBECONFORM_VERSION`         | `X.Y.Z`                                                | installer                                             |
| `KUBECONFORM_SHA256`          | 64 lowercase hex, for `kubeconform-linux-amd64.tar.gz` | installer                                             |
| `KUBERNETES_VERSION`          | `X.Y.Z`, the cluster's control-plane version           | `check-manifests.sh`; `verify.sh` minor-version check |
| `KUBECONFORM_SCHEMA_LOCATION` | URL template pinned to a commit SHA                    | `check-manifests.sh`                                  |

Rules:

- `KUBECTL_VERSION` is within one minor version of `KUBERNETES_VERSION`.
- Values are set at implementation time from official checksum files (see
  research R6). They are never guessed, and never left empty: an empty value
  makes every consumer exit non-zero (G-3).
- Installers download over HTTPS only, verify with `sha256sum --check`, and
  install to a private bin directory with mode 700.
