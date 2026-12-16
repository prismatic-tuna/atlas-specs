# Quickstart: validating the GKE service deploy

Every scenario below runs on **GitHub-hosted Actions**, either in a PR job
or in the approval-gated `GKE deploy` workflow. Don't run any of it on agent
compute, on a developer machine as acceptance evidence, or against the
shared cluster outside an approved deploy (G-1, G-5).

## Prerequisites

- `infra/gcp/gke/tools.env` is filled in, and `kubectl`, `kubeconform` and
  `shellcheck` are installed from their pins ([contracts/tools-env.md](contracts/tools-env.md)).
- These are needed for the live scenarios (4 and 5) only:
  - api-gateway serves `GET /readyz` (plan, Open dependency 1);
  - a workflow calls the new scripts, and the owner has approved the cutover
    from `infra/gke/` (plan, Open dependencies 3 and 4);
  - optional: the owner has created Secret `auth-dev-seed` on the cluster.

## 1. Manifests validate and meet policy (AC-215-1, AC-215-2)

```bash
infra/gcp/gke/check-manifests.sh
```

Expected: exit 0, with a kubeconform summary showing 0 invalid and 0 errors,
and a `PASS` line for each policy.
Negative check: change one Deployment to `replicas: 2` in a scratch branch.
The script should exit non-zero with `FAIL`.

## 2. Deploy refuses bad arguments before touching the cluster (AC-215-3)

```bash
infra/gcp/gke/check-deploy-args.sh
```

Expected: exit 0. Every case in [contracts/ci-checks.md](contracts/ci-checks.md)
reports `PASS`, meaning `deploy.sh` failed and the `kubectl` stub never ran.

## 3. Scripts are lint-clean (AC-215-4)

```bash
shellcheck infra/gcp/gke/*.sh infra/gcp/gke/checks/*.sh
```

Expected: no findings. A shell glob that matches no files under `checks/` is
handled by the job, for example by running it only when such files exist.

## 4. Approved deploy and verification (AC-215-5)

Run inside the approved `GKE deploy` job, after the images are pushed by
digest:

```bash
infra/gcp/gke/deploy.sh "$KUBE_CONTEXT" \
  api-gateway="$REGISTRY/api-gateway@sha256:$GATEWAY_DIGEST" \
  auth-service="$REGISTRY/auth-service@sha256:$AUTH_DIGEST"
infra/gcp/gke/verify.sh "$KUBE_CONTEXT"
```

Expected: both rollouts complete within 180 s each, and `verify.sh` prints
`PASS` for checks 0–7 ([contracts/verify-cli.md](contracts/verify-cli.md))
and exits 0. The log contains no Secret values or kubeconfig contents.

## 5. Re-deploy with the same digests is a no-op (AC-215-6)

In a second approved run with the same digests, record
`kubectl -n atlas get deploy -o jsonpath='{range .items[*]}{.metadata.name}={.metadata.generation}{"\n"}{end}'`
before and after `deploy.sh`.

Expected: the generations are identical, and `verify.sh` passes again.

## 6. Manual reach (owner only, after an approved deploy)

These are the Usage steps from the spec (`port-forward` to
`deploy/api-gateway` on 3000, then `curl /healthz`). Expected response:
`{"status":"ok"}`. For auth-service, use
`curl --http2-prior-knowledge http://127.0.0.1:<port>/healthz`.
