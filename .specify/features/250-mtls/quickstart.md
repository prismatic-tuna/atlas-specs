# Quickstart: validating service-to-service mTLS

Static checks run **only on GitHub-hosted Actions** (G-1). Cluster and cloud
steps run **only inside the approval-gated deploy** (G-5); nobody runs
`install-mesh.sh`, `checks/mesh.sh` or Terraform apply by hand. Interfaces
are in [contracts/](contracts/); object rules are in
[data-model.md](data-model.md).

## Prerequisites

- The `repo` job installs `kubeconform`, `istioctl` 1.32.1 and `shellcheck`,
  pinned, and runs every tracked `check-*.sh` (plan O-1).
- The deploy runner has `kubectl`, `helm`, `istioctl` 1.32.1, `gcloud`, `jq`
  and `openssl`, pinned; the deploy calls Terraform apply →
  `install-mesh.sh` → workload deploy → `verify.sh` (which runs
  `checks/mesh.sh`), passing the `MESH_*` variables from the Terraform
  outputs (plan O-1).
- The deployer can administer CAS (plan O-2).
- Image digests are filled in `install-mesh.sh` (plan O-3).

## Scenario 1: static checks (AC-250-1)

On any PR touching `infra/gcp/gke/`, the `repo` job runs:

```bash
infra/gcp/gke/check-mesh.sh
```

**Expected**: exit `0`; kubeconform reports every resource in `mesh/` valid;
`istioctl analyze` reports no errors or warnings; shellcheck is clean.

Negative cases (throwaway PR, then reverted); each exits `1` naming the file:

| Change                                                    | Expected finding         |
| --------------------------------------------------------- | ------------------------ |
| `mode: STRICT` → `PERMISSIVE`                             | policy                   |
| Add `/atlas.auth.v1.AuthService/ListDevices` to the paths | policy                   |
| Path `/atlas.auth.v1.AuthService/*`                       | policy                   |
| Add principal `cluster.local/ns/atlas/sa/atlas-auth`      | policy                   |
| Misspell `principals` as `principal`                      | AC-250-1 (strict schema) |
| `caPoolId: atlas-mesh` (literal instead of placeholder)   | policy                   |

Terraform: the existing hosted validation (`terraform validate`, offline
init) and the additive-IAM check pass with `cas.tf`.

## Scenario 2: AuthService transport (R-250-6)

The existing .NET test job on hosted CI runs `MeshTransportTests`.
**Expected**: every case in contracts/auth-transport.md _Tests_ passes; the
existing AuthService suites still pass unchanged.

## Scenario 3: first meshed deploy (AC-250-2, AC-250-3)

The owner runs and approves the deploy from `main`. **Expected** in the log:

1. Terraform changes list only the six `cas.tf` resources (first run).
2. `install-mesh.sh` ends with `Mesh installed on context … with CAS pool …`.
3. The workload deploy rolls out both services with sidecars.
4. `verify.sh` passes its own checks, then `checks/mesh.sh` prints twelve
   `PASS` lines in contract order and `All mesh checks passed.`

A second approved deploy with no change must pass the same way; install
reports no Helm changes and leaves the trust bundle untouched.

## Scenario 4: staged production switch (R-250-6, plan O-4)

1. Manifest owner sets `AuthTransport__Mode=Mesh` and the gateway peer in
   Development; approved deploy; `checks/mesh.sh` passes (proves the sidecar
   forwards the peer identity, because `allowed-rpc` would otherwise get
   `PermissionDenied`).
2. Manifest owner sets `ASPNETCORE_ENVIRONMENT=Production` and removes the
   dev seed reference; approved deploy; `checks/mesh.sh` passes again.

## Scenario 5: negative run (AC-250-4, plan O-7)

In an owner-approved window, the deploy workflow's dispatch path:

1. Applies `gateway-to-auth` rendered with principal
   `cluster.local/ns/atlas/sa/atlas-nobody`, with a `trap` that re-applies
   `infra/gcp/gke/mesh/mesh-policy.yaml` on exit.
2. Runs `checks/mesh.sh`. **Expected**: exit `1` and `FAIL allowed-rpc`.
3. Re-applies `mesh-policy.yaml` and runs `checks/mesh.sh`. **Expected**:
   exit `0`.

Record both outputs in the PR or change record.

## Failure handling

- Any `FAIL` stops the deploy. Recovery is redeploying the last good commit
  through the gate; the owner may re-apply the last known-good
  `mesh-policy.yaml` in an emergency.
- `trust-bundle-root` failing means the bundle and `MESH_ROOT_CA` disagree:
  stop and follow the approved rotation change; never overwrite the bundle
  from the deploy.
