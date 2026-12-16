# Phase 0 Research: Deploying services to GKE

Inputs: the spec's Stack field and Design section, and the repository as it
is today. Per the run constraints, this research used no network, git, build
or test commands. Values that can only come from upstream release pages or
from the live cluster are marked **implementation-time** and come with the
procedure that fixes them.

---

## R1. The Kubernetes version kubeconform validates against

- **Decision**: `tools.env` sets `KUBERNETES_VERSION` (`major.minor.patch`)
  and `KUBECONFORM_SCHEMA_LOCATION`, a schema URL template pinned to a
  commit, not a branch. `check-manifests.sh` runs
  `kubeconform -strict -summary -kubernetes-version "$KUBERNETES_VERSION" -schema-location "$KUBECONFORM_SCHEMA_LOCATION"`.
  `verify.sh` compares `KUBERNETES_VERSION`'s minor version with the
  server's minor version and fails on a mismatch, so drift on the REGULAR
  channel gets caught at the next deploy and doesn't go stale silently.
- **Rationale**: The cluster follows `release_channel = "REGULAR"`
  (`infra/atlas-terraform/environments/gke/variables.tf`), so its version
  moves. AC-215-1 says "the cluster's Kubernetes version", which needs a
  pinned value plus a live check. A pinned schema commit keeps CI
  reproducible (G-7).
- **Implementation-time**: The owner reads the current control-plane minor
  version from the approved deploy's output (`kubectl version`), not from
  agent compute, and records it.
- **Alternatives considered**: Validating against `master` schemas is not
  reproducible and can't be tied to the cluster. Fetching the version from
  the cluster during PR CI needs cloud credentials, which
  `terraform-validate`-style jobs deliberately don't have.

## R2. How `deploy.sh` finds the service set and substitutes `${IMAGE}`

- **Decision**: The service set is the basenames of `manifests/*.yaml`,
  minus `namespace.yaml`, sorted. Argument parsing runs as its own phase
  before any `kubectl` call, and checks:
  1. The argument count is at least 2, and the context is non-empty.
  2. Each argument matches `^([a-z0-9-]+)=(.+)$`.
  3. The service is known, i.e. it has a manifest.
  4. The service is not repeated.
  5. The image matches
     `^[a-z0-9.-]+(:[0-9]+)?/[A-Za-z0-9._/-]+@sha256:[a-f0-9]{64}$`. A tag
     followed by a digest is refused, since the requirement is a full
     reference with no tag.
  6. Every known service received an image.

  Only after all of that does it run the pinned-version check, apply
  `namespace.yaml`, apply each service manifest piped through a literal
  substitution of `${IMAGE}`, and finally run
  `rollout status --timeout=180s` per Deployment. The substitution uses a
  fixed-string replacement: Bash parameter expansion on the file content,
  not `sed` with a user string, so no `|` or `&` in an image is ever
  interpreted.
  After substitution, the script refuses a rendered manifest that still
  contains `${`.

- **Rationale**: Meets R-215-5, R-215-6 and R-215-7, and D-215-4 (adding a
  service is one file). It also makes AC-215-3 testable with a `kubectl`
  stub that fails if called.
- **Alternatives considered**: `envsubst` would replace every `$VAR` in the
  manifest and needs gettext installed. Positional arguments are rejected
  by D-215-4. Helm or Kustomize are rejected by D-215-5.

## R3. Writable scratch space under a read-only root filesystem

- **Decision**: Each Deployment mounts an `emptyDir` (`medium: Memory`,
  `sizeLimit: 16Mi`) at `/tmp`. The memory-backed volume counts against the
  container's memory limit, which the sizing below allows for.
- **Rationale**: R-215-3 requires `readOnlyRootFilesystem: true`. .NET
  (`aspnet:10.0`) and Node 24 both expect a writable temp directory, for
  diagnostics sockets, `os.tmpdir()` and Kestrel temp files. The existing
  `infra/gke/apps/workloads.yaml` has no read-only root filesystem, so it is
  no evidence that the services run without one. Both images already run as
  a numeric non-root UID (`USER 1000` and `USER $APP_UID`), so
  `runAsNonRoot` is satisfied without setting `runAsUser`.
- **Resource sizing**: api-gateway as in the spec: requests 100m/128Mi,
  limit 256Mi. auth-service keeps today's working values: requests
  100m/256Mi, limit 512Mi.
- **Alternatives considered**: Leaving the root writable fails R-215-3. A
  disk-backed `emptyDir` also works, but the memory medium keeps nothing on
  the node's disk.

## R4. Reaching a loopback-only HTTP/2 health endpoint

- **Decision**: For each service, `verify.sh` starts
  `kubectl port-forward deploy/<name> <local>:<port>` in the background,
  bound to `127.0.0.1` on a free local port. It waits for the port, with a
  bounded number of retries, and always kills the forward on exit through a
  `trap`.
  - api-gateway: `curl -fsS http://127.0.0.1:<p>/healthz`, and the body
    must equal `{"status":"ok"}`, compared after removing whitespace.
  - auth-service: `curl -fsS --http2-prior-knowledge -o /dev/null -w '%{http_version} %{http_code}'`,
    which must return `2 200`.
- **Rationale**: auth-service calls
  `ListenLocalhost(5001, Http2)` (`apps/auth-service/src/auth-service/Program.cs:15`),
  so kubelet probes can't reach it (D-215-3). Port-forward dials the pod's
  own loopback, so it can. HTTP/2 without TLS needs prior knowledge. The
  `/healthz` route comes from `MapHealthChecks("/healthz")`.
- **Alternatives considered**: An exec probe using a tool inside the
  container: the aspnet image has no curl, and that would grow the image.
  Binding to `0.0.0.0` is rejected by D-215-3.

## R5. Which objects `verify.sh` checks

- **Decision**: `verify.sh` checks everything in namespace `atlas`, not only
  what the manifests define, as R-215-11 reads literally:
  - every Deployment in `atlas` has `availableReplicas == spec.replicas`;
  - every container in every Running pod in `atlas`, init containers
    included, reports an image containing `@sha256:`;
  - the namespace label `pod-security.kubernetes.io/enforce` equals
    `baseline`;
  - api-gateway health;
  - auth-service health;
  - no Service in `atlas` has type `LoadBalancer` or `NodePort`.

  It also requires every service in `manifests/` to have a Deployment, so a
  namespace with no Deployments can't pass. It then runs the extra checks:
  `find checks -maxdepth 1 -name '*.sh' -type f -perm -u+x` sorted with
  `LC_ALL=C`, each called as `"$check" "$KUBE_CONTEXT"`. It stops on the
  first failure. Output is one `PASS`/`FAIL <check> <object>` line per check.

- **Rationale**: Fail closed (G-3). Checking only the manifest objects would
  hide stray exposure or tag-pinned workloads in the same namespace.
- **Alternatives considered**: Checking only manifest-derived names is
  weaker, and R-215-11 does not say that.

## R6. How CI installs the pinned tools

- **Decision**: `tools.env` is a sourceable file of plain `KEY=value` lines
  (see [contracts/tools-env.md](contracts/tools-env.md)). The installer
  pattern is the one in `infra/atlas-terraform/scripts/install-tooling.sh`:
  `curl --proto '=https'` to a temp directory, `sha256sum --check`, then
  `install -m 700`. `deploy.sh` and `verify.sh` compare
  `kubectl version --client -o json | .clientVersion.gitVersion` with
  `v$KUBECTL_VERSION` and exit if they differ. `shellcheck` reuses the
  existing pin (v0.11.0).
- **Where the installer lives**: The spec's file list has no installer
  script. The plan keeps installing inside the calling workflow step, which
  reads `tools.env`. That workflow step belongs to whoever owns the
  workflows (plan, Open dependency 3).
- **Implementation-time**: Exact `kubectl` and `kubeconform` versions and
  checksums. Take them from the official release checksum files (`dl.k8s.io`
  `.sha256`, and the kubeconform release `CHECKSUMS`) in a hosted job, or
  have the owner supply them. Choose a `kubectl` within one minor version of
  the cluster (R1).
- **Alternatives considered**: `azure/setup-kubectl` and similar actions
  don't pin checksums from the repo. A distro `kubectl` isn't version-pinned.

## R7. Living alongside the existing `infra/gke/` deploy path

What exists today:

- `infra/gke/deploy.sh` takes four positional digests (auth-service,
  api-gateway, admin-portal, docs-portal). It applies `apps/namespace.yaml`
  and `apps/mesh-policy.yaml`. The `GKE deploy` workflow calls it after it
  installs the mesh.
- `infra/gke/apps/namespace.yaml` labels `atlas` with
  `istio-injection: enabled`, and defines ServiceAccount `atlas-portal`.
- `infra/gke/apps/workloads.yaml` defines the same Deployment and Service
  names as this feature, plus `admin-portal` and `docs-portal`.

Conflicts if the new scripts are run against today's cluster:

| Conflict                                                                          | Effect                                                                                                                                                       |
| --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `kubectl apply` of the new `namespace.yaml`, which has no `istio-injection` label | The three-way merge removes the label from the namespace, because the old `last-applied` annotation listed it. Later pods lose sidecars and the mesh breaks. |
| Injected `istio-proxy` sidecars use tag-pinned images                             | `verify.sh`'s digest check (R5) fails.                                                                                                                       |
| Portal Deployments stay in `atlas`                                                | `deploy.sh` doesn't prune, so they keep running, and `verify.sh` checks them too. That is fine only if they stay healthy and digest-pinned.                  |

- **Decision**: Deliver `infra/gcp/gke/` as specified and leave `infra/gke/`
  and the workflow alone. Record cutover as an owner-approved step outside
  this feature. Do not add mesh or portal handling to these manifests: the
  mesh and anything beyond the two services are out of scope, and D-215-6
  says later concerns arrive as `checks/*.sh` files. The README documents
  the conflicts above so nobody runs the scripts against the live cluster
  early.
- **Rationale**: G-8 (one concern), the Out of scope list, and the
  instruction to work only inside this feature.
- **Alternatives considered**: Changing `infra/gke/` or the workflow now is
  outside scope and outside the allowed write area. Adding
  `istio-injection` to the new namespace would quietly take on a mesh
  concern the spec excludes.

## Best-practice notes (technology choices)

- **kubectl apply**: Use client-side `kubectl apply -f -` from stdin, so no
  rendered manifests are written to disk. Server-side apply with a field
  manager such as `--server-side --field-manager=atlas-deploy` is
  attractive. It is left out because it changes how ownership interacts
  with legacy objects (R7), which is a cutover decision.
- **Idempotency (AC-215-6)**: Re-applying identical manifests with the same
  digests changes nothing, as long as the scripts add no per-run
  annotations (no timestamp or `kubectl.kubernetes.io/restartedAt`). The
  check: `.metadata.generation` is unchanged before and after the second
  deploy.
- **Output hygiene (R-215-13)**: Never use `set -x`. Never print
  `kubectl config view`, `get secret -o yaml` or the environment. Print
  only resource names, digests and PASS/FAIL lines.
