# Contract: `infra/gcp/gke/manifests/`

This is the interface for adding a service. Field-level rules are in
[../data-model.md](../data-model.md).

- `namespace.yaml` is reserved. It holds the Namespace `atlas` and one
  ServiceAccount per service, and is always applied first.
- Every other `<service>.yaml` is a service. Each one:
  - holds exactly one `apps/v1` Deployment and one `v1` Service, in
    namespace `atlas`, both named `<service>`, selected by `app: <service>`;
  - uses the literal `${IMAGE}` as the only placeholder, and nothing else in
    the file contains `${`;
  - references its own ServiceAccount, which is added to `namespace.yaml` in
    the same change;
  - meets every policy enforced by `check-manifests.sh`.
- Adding `<service>.yaml` makes `deploy.sh` require `<service>=<image>`.
  `verify.sh` then checks that service's Deployment availability and
  digests. A service-specific health check belongs in `checks/NN-<service>.sh`
  (D-215-6). No script edit is needed.
