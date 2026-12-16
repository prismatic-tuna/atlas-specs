# Contract: `infra/gcp/gke/verify.sh`

## Synopsis

```text
verify.sh KUBE_CONTEXT
```

## Checks (in order; the first failure exits non-zero)

| #   | Check               | Pass condition                                                                                                                             |
| --- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| 0   | Tool pin            | the `kubectl` client equals `v$KUBECTL_VERSION`; the server minor version equals the `KUBERNETES_VERSION` minor version                    |
| 1   | Deployments         | every service in `manifests/` has a Deployment in `atlas`, and every Deployment in `atlas` has `status.availableReplicas == spec.replicas` |
| 2   | Digests             | every container and init container of every Running pod in `atlas` reports an image containing `@sha256:`                                  |
| 3   | Pod Security        | namespace `atlas` label `pod-security.kubernetes.io/enforce` = `baseline`                                                                  |
| 4   | api-gateway health  | through `port-forward deploy/api-gateway`, `GET /healthz` returns 200 with body `{"status":"ok"}` (whitespace ignored)                     |
| 5   | auth-service health | through `port-forward deploy/auth-service`, `GET /healthz` over h2c (prior knowledge) returns HTTP version 2, status 200                   |
| 6   | Exposure            | no Service in `atlas` has `spec.type` `LoadBalancer` or `NodePort`                                                                         |
| 7   | Extra checks        | each executable `checks/*.sh`, in `LC_ALL=C` name order, run as `<check> "$KUBE_CONTEXT"` and exiting 0                                    |

## Output

One line per check:

```text
PASS <check-id> <object>
FAIL <check-id> <object>
```

The script prints no Secret data, tokens, kubeconfig contents or response
bodies other than the expected health payload.

## Extra-check contract (`checks/*.sh`)

- Argument: `KUBE_CONTEXT` as `$1`. Nothing else is passed.
- It must be executable to run. Non-executable files such as `.gitkeep` are
  ignored.
- Exit 0 means pass. Anything else fails `verify.sh`.
- The same output-hygiene rules apply (R-215-13).

## Resources

Every `kubectl port-forward` is bound to `127.0.0.1` and killed on exit by a
`trap`, including on failure.
