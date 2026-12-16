# Disposable service mTLS trial

This is a single-node Linux kind trial, not a deployment recipe or production security claim. Run only on an explicitly authorized disposable-dev host with existing `sudo -n` access to Docker, kind v0.33.0 and kubectl. Rendering also requires Helm, Git, and registry access. The trial uses a private kubeconfig, a one-day local CA, an in-memory AuthService, and no public listener. Never run it against a shared Kubernetes context or connect it to real application data.

From a clean Git checkout, render the trial from the checkout's **committed HEAD** and run it on the authorized host:

```sh
umask 077
trial=$(mktemp)
trap 'rm -f -- "$trial"' EXIT
bash infra/dev-mesh/render-full.sh > "$trial" &&
  bash -n "$trial" &&
  bash "$trial"
```

The rendered runner embeds Git-tracked source files, not local untracked files; keep it private. It builds the real AuthService and imports the real Gateway `AuthClient` in an in-pod test process (not the Gateway HTTP server). Auth listens on loopback. The client connects to an explicit loopback Envoy egress listener; cross-pod traffic uses mesh TLS. Namespace-wide STRICT and default deny are applied before creating workloads. The Auth allowlist is limited to the Gateway service account and the seven exact RPC paths from SERVICE-MTLS.md.

- Node: Kubernetes v1.36.4, official image digest pinned in `mesh-prefix.sh`.
- Mesh: Istio and CNI 1.32.1, cert-manager v1.21.3, istio-csr v0.20.0. Workload leaf lifetime capped at three minutes.
- Controls: JWT-free JWKS, denied wrong principal and unlisted RPC, missing-JWT rejection at Auth, rejected unmeshed plaintext, leaf serial changes on both Envoys, fresh and reused client calls, issuer outage past the leaf lifetime, plaintext denial during outage, and fresh client recovery.
- Not covered: a guarantee that one TLS socket survives rotation, forced connection drain, dual-root rollover or rollback, the full JWT/device/tenant matrix, CNI failure injection, or multi-node behavior.

The runner deletes its named kind cluster, temporary work directory, and explicitly tagged trial application images on exit. It leaves shared image/build caches alone. It does not create or manage VM access. Transient readiness and resource measurements are diagnostic only; they are not peak memory or capacity results.

After a failed or interrupted cleanup, use the printed trial name on the same authorized host to retry `sudo -n kind delete cluster --name "$name"`. If image cleanup is unverified, restore Docker access, list the exact printed tag with `sudo -n docker image ls --filter "reference=$tag"`, and run `sudo -n docker image rm "$tag"` only if it is present. The only trial tags are `$name-auth:trial` and `$name-gateway:trial`. On interruption, also remove only the printed private work directory under `$HOME` (which may contain the disposable CA and kubeconfig). Do not copy its contents into logs or prune shared resources.
