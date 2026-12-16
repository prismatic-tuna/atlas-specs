# Contract: `infra/gcp/gke/deploy.sh`

## Synopsis

```text
deploy.sh KUBE_CONTEXT <service>=<image> [<service>=<image> ...]
```

## Inputs

| Input          | Rule                                                                                                            |
| -------------- | --------------------------------------------------------------------------------------------------------------- |
| `KUBE_CONTEXT` | non-empty. Every `kubectl` call uses `--context "$KUBE_CONTEXT"`; the current context is never used implicitly. |
| `<service>`    | basename of a file in `manifests/` other than `namespace.yaml`. Exactly one argument per such file.             |
| `<image>`      | `^[a-z0-9.-]+(:[0-9]+)?/[A-Za-z0-9._/-]+@sha256:[a-f0-9]{64}$`, i.e. a full reference with no tag               |
| `tools.env`    | read from the script's own directory, for `KUBECTL_VERSION`                                                     |

## Order of effects

1. Validate all arguments (no `kubectl` call yet).
2. Check that the `kubectl` client version equals `v$KUBECTL_VERSION`.
3. `kubectl apply -f manifests/namespace.yaml`.
4. For each service in sorted order: substitute `${IMAGE}`, then pipe it to
   `kubectl apply -f -`.
5. For each service in sorted order:
   `kubectl -n atlas rollout status deployment/<service> --timeout=180s`.

## Exit status and output

| Case                                                    | Exit     | stderr (examples)                              | `kubectl` called?       |
| ------------------------------------------------------- | -------- | ---------------------------------------------- | ----------------------- |
| Fewer than 2 arguments                                  | 1        | usage                                          | no                      |
| Argument not `name=value`                               | 1        | `Malformed argument: <arg>`                    | no                      |
| Unknown service                                         | 1        | `Unknown service: <name>`                      | no                      |
| Repeated service                                        | 1        | `Repeated service: <name>`                     | no                      |
| Image not digest-pinned (tag, tag+digest, short digest) | 1        | `Not a digest-pinned image for <name>`         | no                      |
| Missing service                                         | 1        | `Missing image for: <name>`                    | no                      |
| `kubectl` client version mismatch                       | 1        | `kubectl <found> does not match pinned <want>` | `version --client` only |
| Apply or rollout failure                                | non-zero | the object name that failed                    | yes                     |
| Success                                                 | 0        | —                                              | yes                     |

On success, stdout lists the applied object names and one line per rollout.
The image digest may be printed, because it isn't secret. The script never
prints Secret values, tokens, kubeconfig contents or rendered manifests.

## Invariants

- Nothing is applied unless every argument is valid (R-215-6).
- Re-running with the same arguments changes no Deployment generation
  (AC-215-6).
- Adding `manifests/<new>.yaml` makes `<new>=<image>` required without any
  script change (D-215-4).
