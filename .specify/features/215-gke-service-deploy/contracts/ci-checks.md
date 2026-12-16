# Contract: CI check scripts

Both scripts need no cloud credentials and no cluster, and run on a
GitHub-hosted runner (G-1). They exit 0 on pass and non-zero on the first
failure, printing `PASS`/`FAIL` lines.

## `infra/gcp/gke/check-manifests.sh` (AC-215-1, AC-215-2)

```text
check-manifests.sh            # no arguments; operates on its own manifests/ directory
```

1. Runs `kubeconform -strict -summary -kubernetes-version "$KUBERNETES_VERSION" -schema-location "$KUBECONFORM_SCHEMA_LOCATION"`
   on `manifests/*.yaml`. The `${IMAGE}` string is valid in a string field,
   so the files are validated as committed.
2. Policy, for every Deployment:
   - `replicas: 1`, `strategy.type: Recreate`;
   - pod `runAsNonRoot: true` and `seccompProfile.type: RuntimeDefault`;
   - `automountServiceAccountToken: false`;
   - every container has `image: ${IMAGE}` exactly,
     `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`,
     `capabilities.drop` containing `ALL`, `requests.cpu`, `requests.memory`
     and `limits.memory`.
3. Policy across all files:
   - no `kind: Ingress`, `kind: Gateway` or `type: LoadBalancer`/`NodePort`;
   - no `@sha256:` or image tag anywhere;
   - every non-namespace manifest defines exactly one Deployment and one
     Service, both named by the file basename.
4. Reads YAML with `kubectl create --dry-run=client -o json -f` (local, no
   cluster contact) piped to `jq`, so no new YAML tool is needed.
   **Implementation note:** if client-side dry-run needs API discovery in the
   pinned `kubectl`, use `kubeconform -output json` or `yq` pinned in
   `tools.env` instead. Decide in implementation and record the choice in
   the README.

## `infra/gcp/gke/check-deploy-args.sh` (AC-215-3)

```text
check-deploy-args.sh          # no arguments
```

- Puts a stub `kubectl` first on `PATH` in a temp directory. The stub writes
  a marker file and exits 99.
- Runs `deploy.sh ctx …` for each case below and asserts a non-zero exit and
  that the marker file does not exist:

| Case             | Arguments after `ctx`                                                        |
| ---------------- | ---------------------------------------------------------------------------- |
| tagged image     | `api-gateway=r.example/a:1.0 auth-service=r.example/b@sha256:<64 hex>`       |
| tag + digest     | `api-gateway=r.example/a:1.0@sha256:<64 hex> auth-service=…@sha256:<64 hex>` |
| missing service  | `api-gateway=…@sha256:<64 hex>` only                                         |
| unknown service  | both valid + `billing=…@sha256:<64 hex>`                                     |
| repeated service | `api-gateway=…` twice + `auth-service=…`                                     |
| malformed        | `api-gateway` (no `=`)                                                       |

- Builds the expected service set from `manifests/`, so the check keeps
  working when a service is added.
- Uses obviously fake registries and digests. It contacts no network.

## `shellcheck` (AC-215-4)

`shellcheck` v0.11.0 (the existing pin) on `deploy.sh`, `verify.sh`,
`check-manifests.sh`, `check-deploy-args.sh` and `checks/*.sh`.
