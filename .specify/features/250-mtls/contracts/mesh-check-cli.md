# Contract: `infra/gcp/gke/checks/mesh.sh`

## Invocation

```text
checks/mesh.sh KUBE_CONTEXT
```

Run by `verify.sh` after its own checks, in name order with the other
executable `checks/*.sh`, after every deploy. `set -euo pipefail`.
Environment `MESH_PROJECT_ID`, `MESH_REGION`, `MESH_CA_POOL`, `MESH_ROOT_CA`
(data-model.md `MeshEnv`). Needs `kubectl`, `istioctl`, `gcloud`, `jq`,
`openssl`. Exit `2` on a missing argument, variable or tool.

## Checks (in order; stop at the first failure)

| #   | ID                       | Proves               | Method                                                                                                                                | Pass when                                                                                                                                                     |
| --- | ------------------------ | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | `cas-issuer-ready`       | R-250-7 (1)          | `GoogleCASIssuer istio-ca` in `istio-system`                                                                                          | condition `Ready=True`                                                                                                                                        |
| 2   | `istio-ca-disabled`      | R-250-1              | istiod Deployment env and mesh config                                                                                                 | `ENABLE_CA_SERVER=false`; `caAddress` is the istio-csr service                                                                                                |
| 3   | `certs-from-cas`         | R-250-7 (2), R-250-2 | CertificateRequests in `istio-system` and `cert-manager`; each sidecar's leaf in `atlas` via `istioctl proxy-config secret`           | ≥ 1 request; every request's `issuerRef` is `GoogleCASIssuer`/`cas-issuer.jetstack.io`; every leaf chain verifies against the CAS root alone and lives ≤ 24 h |
| 4   | `trust-bundle-root`      | R-250-8              | `gcloud privateca roots describe "$MESH_ROOT_CA"` fingerprint vs Secret `istio-root-ca` and ConfigMap `istio-ca-root-cert` in `atlas` | Fingerprint found in both                                                                                                                                     |
| 5   | `namespace-mesh`         | R-250-3              | Namespace label; `PeerAuthentication default`; `AuthorizationPolicy default-deny`                                                     | `istio-injection=enabled`; mode `STRICT`; `spec` empty                                                                                                        |
| 6   | `sidecars-no-istio-init` | AC-250-3, R-250-1    | Every non-probe pod in `atlas`                                                                                                        | Has an `istio-proxy` container or native sidecar; no container or init container named `istio-init`                                                           |
| 7   | `gateway-spiffe-id`      | R-250-7 (3)          | Leaf of a Ready api-gateway pod running the deployed image                                                                            | URI SAN is exactly `spiffe://cluster.local/ns/atlas/sa/atlas-gateway` and the only URI SAN                                                                    |
| 8   | `allowed-rpc`            | R-250-7 (4)          | From that gateway pod: `GetJwks` to `127.0.0.1:5001`; up to 10 tries 3 s apart                                                        | `grpc-status 0`                                                                                                                                               |
| 9   | `unlisted-rpc-denied`    | R-250-7 (5)          | Gateway pod: `ListDevices`                                                                                                            | `grpc-status 7`                                                                                                                                               |
| 10  | `missing-jwt-rejected`   | R-250-7 (7)          | Gateway pod: `GetMe` without `authorization`                                                                                          | `grpc-status 16` (from AuthService, not the mesh)                                                                                                             |
| 11  | `wrong-identity-denied`  | R-250-7 (6)          | Meshed probe pod, throwaway SA, own `Sidecar` with loopback egress: `GetJwks`                                                         | `grpc-status 7`                                                                                                                                               |
| 12  | `plaintext-refused`      | R-250-7 (8), R-250-5 | Probe pod with injection off: `GetJwks` to `auth-service.atlas.svc.cluster.local:5001`                                                | `conn-error` (no gRPC status)                                                                                                                                 |

RPC method (research R-9): Node `http2` in a container of the deployed
gateway image, binary `GATEWAY_NODE`, gRPC empty frame, 3 s deadline, prints
the `grpc-status` or `conn-error`.

## Output and cleanup

`PASS <id>` per check, or `FAIL <id>: <reason>` and exit `1`; final line
`All mesh checks passed.` Probe objects (data-model.md `ProbeObject`) are
deleted by a `trap`; leftovers older than 1 h are swept at start. The run
fails itself after 2700 s. Never prints PEM, Secret data or tokens.

## Negative use (AC-250-4)

With `gateway-to-auth` replaced by a test policy whose principal is
`cluster.local/ns/atlas/sa/atlas-nobody`, the script MUST exit `1` with
`FAIL allowed-rpc`. Procedure: quickstart.md _Scenario 5_.
