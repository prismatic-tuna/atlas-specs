# Data Model: Deploying services to GKE

This feature has no application data. Its "entities" are the Kubernetes objects
and script inputs it owns. Field rules map to the spec's requirements.

## Namespace `atlas`

Defined in `manifests/namespace.yaml`.

| Field                                      | Value / rule | Source  |
| ------------------------------------------ | ------------ | ------- |
| `metadata.name`                            | `atlas`      | R-215-1 |
| label `pod-security.kubernetes.io/enforce` | `baseline`   | R-215-1 |
| label `pod-security.kubernetes.io/warn`    | `restricted` | R-215-1 |

Relationships: it contains every ServiceAccount, Deployment and Service
below.

## ServiceAccount

Defined in `manifests/namespace.yaml`.

| Name            | Used by      | Rule                                            |
| --------------- | ------------ | ----------------------------------------------- |
| `atlas-gateway` | api-gateway  | `automountServiceAccountToken: false` (R-215-2) |
| `atlas-auth`    | auth-service | `automountServiceAccountToken: false` (R-215-2) |

Neither has a Workload Identity annotation, since there's no GCP access in
scope. The pod spec also sets `automountServiceAccountToken: false`.

## Service manifest (one file per service)

Path: `manifests/<service>.yaml`. The file basename is the service name, and
it is also the Deployment name, the Service name and the `app` label.

### Deployment

| Field                                               | Rule                                                                                            | Source      |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------- |
| `spec.replicas`                                     | `1`                                                                                             | R-215-8     |
| `spec.strategy.type`                                | `Recreate`                                                                                      | R-215-8     |
| `spec.selector.matchLabels.app`                     | equals `metadata.name`                                                                          | D-215-4     |
| `template.spec.serviceAccountName`                  | the service's own ServiceAccount                                                                | R-215-2     |
| `template.spec.automountServiceAccountToken`        | `false`                                                                                         | R-215-2     |
| `template.spec.securityContext.runAsNonRoot`        | `true`                                                                                          | R-215-3     |
| `template.spec.securityContext.seccompProfile.type` | `RuntimeDefault`                                                                                | R-215-3     |
| `containers[app].image`                             | the literal `${IMAGE}`, never a tag or digest in Git                                            | R-215-5     |
| `containers[app].securityContext`                   | `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]` | R-215-3     |
| `containers[app].resources`                         | `requests.cpu`, `requests.memory` and `limits.memory` all set                                   | R-215-3     |
| volume `tmp`                                        | `emptyDir {medium: Memory, sizeLimit: 16Mi}` mounted at `/tmp`                                  | research R3 |

### Service

| Field               | Rule                         | Source  |
| ------------------- | ---------------------------- | ------- |
| `spec.type`         | `ClusterIP` (set explicitly) | R-215-4 |
| `spec.selector.app` | the service name             | —       |

### Per-service values

| Service        | SA              | Port (name)                        | Env                                                                                                                               | Probes                                                               | Requests / limit    |
| -------------- | --------------- | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- | ------------------- |
| `api-gateway`  | `atlas-gateway` | 3000 (`http`)                      | `NODE_ENV=development`                                                                                                            | readiness `GET /readyz:3000`, liveness `GET /healthz:3000` (R-215-9) | 100m, 128Mi / 256Mi |
| `auth-service` | `atlas-auth`    | 5001 (`grpc`, `appProtocol: grpc`) | `ASPNETCORE_ENVIRONMENT=Development`; `DevSeed__Password` from Secret `auth-dev-seed` key `password`, `optional: true` (R-215-10) | none (D-215-3)                                                       | 100m, 256Mi / 512Mi |

## Secret `auth-dev-seed` (referenced, not owned)

The owner creates it on the cluster. It is never in Git (R-215-10, G-2). It
has one key, `password`. If it is missing, auth-service starts without a
seed user. No script reads or prints it.

## Deploy argument `<service>=<image>`

| Part      | Rule                                                                                      |
| --------- | ----------------------------------------------------------------------------------------- |
| `service` | must equal one manifest basename other than `namespace` and appear exactly once (R-215-6) |
| `image`   | `registry/path@sha256:<64 lowercase hex>`, with no tag (R-215-5)                          |
| set       | must be exactly the set of service manifests; anything else fails before `kubectl` runs   |

## `tools.env`

See [contracts/tools-env.md](contracts/tools-env.md).

## Deployment lifecycle (state transitions)

```text
args parsed ──invalid──▶ exit 1 (nothing applied)
     │ valid
     ▼
kubectl client version == pinned ──no──▶ exit 1 (nothing applied)
     │ yes
     ▼
namespace applied ─▶ service manifests applied (Recreate: old pod Terminated → new pod Pending)
     ▼
rollout status ≤180 s each ──timeout/fail──▶ exit 1 (partial apply; rerun with the same digests is safe)
     │ all complete
     ▼
verify.sh: built-in checks ─▶ checks/*.sh ──any fail──▶ exit 1
     │ all pass
     ▼
deployed and verified
```
