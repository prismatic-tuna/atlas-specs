# Review-only access for the installed ATLAS-12 pair

This proposal covers only `fx-g3-30f8172216` on the approved project's
`asia-southeast1-a/atlas`. The [install receipt][install] confirms the
in-memory pair was ready and seeded at the installer revision. It does not
provide a fresh binding to the Namespace UID and exact Gateway/Auth Pod names
and UIDs. No live manifest is checked in or rendered by CI. The earlier partial
fixture `fx-g3-a147a4860c` is out of scope. Nothing wires this proposal into
installation, deployment, Terraform apply, or the run-only workflow.

## Permission boundary

The renderer produces a dedicated, non-automounting Kubernetes
ServiceAccount, a Role and RoleBinding in the fixture, and a ClusterRole and
ClusterRoleBinding. Each binding names only that ServiceAccount. Neither
application account nor the deployer is the runner. The bundle contains no
token, IAM grant, Secret, or workload changes.

| Request | Rule | Scope |
| --- | --- | --- |
| `GET /api/v1/namespaces/<fixture>` | `get namespaces` | ClusterRole/ClusterRoleBinding, exact fixture name |
| `GET /api/v1/namespaces/<fixture>/pods/<pod>` | `get pods` | Fixture Role/RoleBinding, exact Gateway and Auth Pod names |
| `GET` or `POST /api/v1/namespaces/<fixture>/pods/<gateway>/portforward` | `get`, `create` on `pods/portforward` | Same Role/RoleBinding, exact Gateway Pod name only |

The [driver](run-gateway-fixture.py) reads the named resources and calls
[`port-forward pod/<name>`](fixture_tunnel.py), not a Deployment or Service
selector. Kubectl's [Pod path][client-pod] does not need to list or watch Pods
for that target. Its [dialer][client-dialer] attempts WebSocket `GET` and can
fall back to SPDY `POST` (`create`); upstream API servers with
`AuthorizePodWebsocketUpgradeCreatePermission` enabled also
[check `create`][server] on the WebSocket request, [keeping the original
name and subresource][attributes]. Neither verb authorizes top-level Pod creation. The
API server extracts the [name and subresource][request] from the path, and
[RBAC checks both][rbac], including for named `create` on a subresource.
A namespaced RoleBinding cannot authorize the cluster-scoped Namespace read.
There are no grants for list/watch, Auth forwarding, exec, other Pod
subresources, Secrets, or writes. Before authorization, verify the actual
hosted kubectl and GKE version/streaming behavior and supported version skew;
the upstream source does not establish the target's live configuration.

## Private inputs to the offline renderer

Supply the independently approved GCP project ID and two private JSON files.
Neither file contains API addresses, CA material, credentials, or account
data. Do not publish the files or rendered bundle in Git, PR artifacts, or
logs. The renderer writes a new owner-only output file and refuses to replace
an existing file.

- **Reviewed binding:** `context`, `revision`, `namespace`, `namespace_uid`,
  `stores` (`database-free`), and `pods` with exactly `gateway` and `auth`.
  Each Pod has `name`, `uid`, `container`, and `image_digest`. Supply observed
  Pod identities, not generated names, workload names, or install-template
  guesses. `revision` must match the checked-out commit. This is the
  non-secret subset of the [driver's separate protected binding](run-only.md#owner-handoff-before-any-traffic),
  not a run-window input.
- **Fresh custodian readback:** `context`, `observed_utc`
  (`YYYY-MM-DDTHH:MM:SSZ`), `namespace` with `name`, `uid`, `fixture` (the
  value of `atlas.io/fixture`), `phase`, and `deleting`, and `pods` keyed by
  the same two roles. Each Pod includes the same identity fields plus
  `namespace`, `service_account`, `ready_unrestarted`, `deleting`, and
  `host_network`. `ready_unrestarted` must reflect the running/Ready Pod and
  both Ready app and Istio proxy containers with zero restarts, under the
  exact installed release. The readback must come from the authorized
  custodian's verified canonical cluster and project, not from copying the
  binding or from a context label alone.

The renderer matches the two records, requires the active, marked Namespace
and two distinct Pods, checks both app digests against the reviewed installer
pins, and refuses a readback from the future or older than five minutes.
That is an input freshness check, not an access or test window. The bundle
records the binding SHA-256 on the dedicated ServiceAccount; the API server
does not enforce it. The renderer cannot authenticate the origin of JSON or
observe Kubernetes; the independent readback and approval are mandatory
trust inputs. Credential-free hosted CI renders with synthetic Pod names,
UIDs and project, checks the actual objects and their entire permission set,
and exercises input refusals. This is not live RBAC proof.

## Before any separate authorization

The next authorized step would be an exact-`main`-SHA review of a dedicated
RBAC plan under the existing GKE deploy approval policy. A separate
reviewed protected path must obtain and verify the fresh binding, review the
five-object plan and its binding/manifest hashes, and recheck both immediately
before any independently approved create. Use the required independent
`gke-production` reviewer, with no bypass or unrelated operations. Refuse
name collisions or drift; do not adopt pre-existing identities or grant
additional access to the standing deployer. There is no approved RBAC writer
in this change. Do not use an ad hoc live command in its place.

Before any later run-only approval, independently verify effective rights of
the dedicated subject on the actual API, including named positive and
negative checks and all inherited grants. Kubernetes authorization is
additive; default authenticated discovery for kubectl and any group, other
binding, or GKE authorization are outside this bundle. Refuse if effective
access is broader than intended. No credential, dispatch, retry or test
window is authorized here. The independent `gke-fixture-run-only` protection
is unchanged.

RBAC filters by Pod name, not port, UID, marker, or content of the Pod read.
The driver selects port `3000` and checks UIDs/digests before and after
forwarding/traffic; a permitted client can still forward to another port in
the same Pod, and those checks cannot close a same-name replacement race.
Stop on replacement, restart, or ownership drift. The ServiceAccount is not
a short-lived credential by itself: future token lifetime, revocation and
tunnel closure need separate controls. Disabling default automount does not
prevent explicitly assigning the account to a workload or requesting a token;
the custodian must rule out both outside the protected runner path. Remove
grants and retire the dedicated identity through a protected disposition path;
the cluster-scoped binding/role do not disappear with the Namespace. A
recreated ServiceAccount of the same name can inherit a surviving binding.

[install]: https://github.com/prismatic-tuna/atlas-monorepo/actions/runs/49770745886
[client-pod]: https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/kubectl/pkg/polymorphichelpers/attachablepodforobject.go#L32-L54
[client-dialer]: https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/kubectl/pkg/cmd/portforward/portforward.go#L139-L155
[server]: https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/registry/core/pod/rest/subresources.go#L270-L283
[attributes]: https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/registry/core/pod/rest/authorize.go#L37-L69
[request]: https://github.com/kubernetes/kubernetes/blob/v1.37.3/staging/src/k8s.io/apiserver/pkg/endpoints/request/requestinfo.go#L200-L219
[rbac]: https://kubernetes.io/docs/reference/access-authn-authz/rbac/#referring-to-resources
