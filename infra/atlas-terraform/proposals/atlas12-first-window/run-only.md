# ATLAS-12 run-only Gateway integration

This entrypoint runs the existing eight-case private HTTP caller against an
**already installed, owner-managed fixture**. No target is assumed to exist.
It does not provision, install, seed, obtain credentials, exec into a pod,
modify cloud resources, or delete anything. The standing workflows and
fixture create/retire denials are unchanged.

## Manual hosted job

[GKE fixture run-only](../../../../.github/workflows/gke-run-only.yml) accepts
only the exact approved `main` SHA on a first-attempt manual dispatch. The
repository variable `ATLAS_RUN_ONLY_APPROVED_SHA` is unset by default. Before
enabling it, the owner must confirm both of these separately:

- **Protected delivery:** `gke-fixture-run-only` is a dedicated GitHub
  environment restricted to `main`, with a required independent reviewer,
  self-review prevented and administrator bypass disabled. The job verifies
  those controls before requesting review. The reviewer must independently
  confirm the exact current project (including its immutable project number),
  canonical `atlas` cluster in `asia-southeast1-a`, control of the separate
  fixture namespace and the external API/CA pin, effective workload configuration,
  scoped identity, source SHA, run and expiry before approval.
- **Pinned Kubernetes API route:** the standard `ubuntu-24.04` runner uses
  only the already-enabled external control-plane IP of the exact project's
  `asia-southeast1-a/atlas`. Confirm the canonical project and project number,
  endpoint, trusted GKE CA and existing route with the authorized custodian;
  `GCP_PROJECT_ID` must name that same project. If existing network policy
  does not admit these runners, stop. Do not widen access or use any alternate
  endpoint, proxy, self-hosted runner, or added paid capacity. Gateway and
  Auth have no public workload address.

Use these compact, single-line values **only** as secrets on that environment:

| Secret                       | Value                                                                        |
| ---------------------------- | ---------------------------------------------------------------------------- |
| `ATLAS_RUN_ONLY_API_TARGET`  | Independently approved route: JSON `project_id`, `server`, `ca_sha256` |
| `ATLAS_RUN_ONLY_BINDING`      | Independently approved binding below, with `stores: "database-free"`          |
| `ATLAS_RUN_ONLY_API_AUTH`     | JSON with `ca_data` (base64 API CA bundle) and `token` (short-lived bearer)     |
| `ATLAS_RUN_ONLY_ACCOUNTS`     | The caller's two fixture accounts, with no real account data                  |

Use `https://` followed by the exact external IPv4 address (implicit port
443) for `server` and the lower-case hex SHA-256 of the decoded cluster CA
bundle for `ca_sha256`. The route pin must come from the custodian, not be
copied from untrusted kubeconfig, a job's discovery output or dispatch inputs.
The hosted job requires the fixture binding to match this separate route pin
and expire within 30 minutes. It constructs a temporary kubeconfig with only
the pinned server, verified CA and supplied scoped bearer; normal server
certificate checks stay enabled. There is no credential acquisition or
kubeconfig plugin execution. Make the token no broader or longer-lived than
the admitted window. Disable the approval variable and clear the window's
secrets after use. Never include raw binding, endpoint, CA, credentials or
accounts in dispatch inputs, logs, or reports. A matching pin does not prove
reachability or authorize an install.

## Owner handoff before any traffic

- **Dedicated workloads:** use an `fx-g3-<10 hex>` test-only namespace with
  the admitted Gateway/Auth images. Hosted mode admits the current cluster
  only, for the application subset. The original file-based CLI still
  requires a non-standing `atlas12-fixture-<10 hex>` or
  `atlas12-e2e-<10 hex>` cluster and independent fixture-only trust.
  Gateway must serve HTTP on pod port `3000`, allow the exact caller origin
  `http://127.0.0.1:3000`, and reach Auth through the admitted
  loopback-to-Istio transport. This caller is not an ingress or mTLS test.
  It cannot make an existing standing deployment test-only.
- **Dedicated data:** supply two pre-seeded synthetic accounts: an unassigned
  fixture subject and the fixture-only control with the `atlas-demo`
  registry/membership. The admitted installation must contain no standing or
  customer data. Independently confirm effective startup configuration for the
  exact admitted pods and images: both providers are in process for
  `database-free`, or both persistent stores are isolated, fixture-scoped and
  use TLS for the store-backed modes. Use existing admission/startup evidence
  rather than probing a database. Pod readiness, successful HTTP, and a
  manifest projection cannot establish effective startup configuration.
  Do not supply database credentials or connection strings to the runner.
  The run-only path does not change the [Mongo rollout boundary](../../../../docs/data-layer.md#auth-maintenance-rollout).
- **Scoped runner access:** use short-lived authentication for reads of the
  exact namespace and pods and forwarding to the one Gateway Pod. The API's
  `pods/portforward` subresource must be scoped to that Pod; no broad
  forwarding or `pods/exec`. Do not expose a public HTTP endpoint or reuse
  the standing deploy identity for the test.
- **Trusted binding:** pass the independently approved fixture binding and API
  auth to the protected hosted job. The legacy file-based driver instead takes
  its own private binding and kubeconfig. A binding is a comparison input, not
  proof of authorization or a credential source. Only the owner or the
  approved delivery custodian can supply the binding; untrusted PRs or
  dispatch inputs cannot authorize the target or supply its credentials.

The binding JSON has `context` (the exact `gke_<project>_<location>_<cluster>`
context), `server` (exact HTTPS Kubernetes API address), `ca_sha256` (hex
SHA-256 of the decoded kubeconfig CA bundle), `namespace`, `namespace_uid`,
`revision` (exact runner checkout Git SHA), and `expires_utc`
(`YYYY-MM-DDTHH:MM:SSZ`). Set `stores` to `in-cluster` for `gateway`, `auth`,
`mongo`, and `redis` pod bindings, or to `externally-attested` for `gateway`
and `auth` only, with independent evidence that both external stores are
fixture-only. For `database-free`, bind only `gateway` and `auth`; no
database Pods or external stores are required. Each role under `pods` specifies
`name`, `uid`, `container` and `image_digest` (`sha256:…`). The runner checks
exact namespace/pod UIDs, app container digests, fixture service accounts and
readiness before forwarding, again before accepting test input, and after
the caller exits. On the shared cluster it requires a running, ready and
unrestarted app and Istio proxy, whether the proxy is a regular container or a
restartable init container. Store-backed modes still require
`ATLAS_DATA__PROVIDER=Mongo` and a `MONGODB_URI` Secret reference, and `ATLAS_SESSION_STORE=redis` and a
`REDIS_URL` Secret reference. `database-free` instead requires the literal
selectors `ATLAS_DATA__PROVIDER=Memory` and `ATLAS_SESSION_STORE=memory`, with
no connection variables of those names, duplicate provider declarations
or `envFrom` in either app container. Defaults are not an attestation.
No Secret values are read. Independently confirm the effective process args,
image configuration, and mounted or injected settings for those exact pods,
and that they cannot fall back to standing/external data. The runner does not
verify CAS, network policy, sidecar images or store isolation. Run from an
isolated, trusted CI checkout with
Python 3, Kubectl, Node and the repository dependencies already installed:

```bash
python3 -B infra/atlas-terraform/proposals/atlas12-first-window/run-gateway-fixture.py \
  --binding "$PRIVATE_BINDING_FILE" --kubeconfig "$FIXTURE_KUBECONFIG" < "$SYNTHETIC_ACCOUNTS_FILE"
```

The account JSON is the [existing bounded stdin format](../../../../apps/api-gateway/docs/private-fixture-http.md#caller-contract).
Use protected, short-lived secret material; do not put it in Git, arguments
or logs. The runner binds the tunnel on a dynamically chosen IPv4 loopback
port and closes it on completion. It reports only fixed case labels. It
does **not** print addresses, accounts, connection strings, bodies, cookies,
proofs or credentials.

## Minimum installed pair on the current cluster

Hosted mode admits only `gke_<approved-project>_asia-southeast1-a_atlas` and
only a named test namespace marked `atlas.io/fixture: database-free`. The
standing namespace/pods and all other cluster contexts are refused. A context
name and marker are not proof of ownership; independently verify the canonical
cluster, trusted external API identity, and exact namespace/Pod UIDs.

[The app pair template](shared-cluster-app-pair.yaml) defines two
single-replica workloads with service accounts `<namespace>-gateway` and
`<namespace>-auth` and no stores, public ingress or standing workload
identities. The separate [protected app pair install](#protected-app-pair-install)
renders it for a fresh `fx-g3-<10 hex>` using two image digests recovered from the
[prior publication run](https://github.com/prismatic-tuna/atlas-monorepo/actions/runs/49230514680).
Its checked-in app runtime sources match the reviewed revision; that receipt
does not prove current digest availability or pull permission. Gateway needs `ATLAS_SESSION_STORE=memory`,
`PORT=3000`, and `AUTH_ALLOWED_ORIGINS=http://127.0.0.1:3000`. Auth needs
`ATLAS_DATA__PROVIDER=Memory`. The existing Development transport uses
`AUTH_GRPC_ADDRESS=127.0.0.1:5001` on Gateway, routed by the fixture's sidecars
to Auth's `127.0.0.1:5001` via a private Auth Service. Confirm node headroom,
the active DNS/Istiod/CSR endpoints and labels for the fixture policy, and
that inherited policies do not give fixture identities access to Atlas apps
or data. The namespace uses the existing signer unchanged for ordinary
workload certificates; it is not an isolated signer experiment.

The Auth image's Development seed reads the fixture-only `fixture-control-seed`
Secret and supplies only the control account and its in-memory tenant records.
The protected installer calls `Register` once on the exact Auth Pod via a
short-lived IPv4 loopback forward and closes it before handing off.
`Register` is not exposed through the mesh allowlist or the Gateway, and the
run-only identity cannot seed it. A Pod restart invalidates the in-memory
preparation and requires readmission.

The caller identity needs only named `get` on the Namespace (cluster-scoped)
and both Pods, plus named `pods/portforward` on Gateway (upgrade verb as required
by the supported client/server versions). Verify effective restrictions
independently; no namespace-wide forwarding, Secret reads, exec, or workload
writes are needed. See the [review-only proposal for the installed pair](run-only-rbac.md);
it does not provision or authorize access. The driver checks exact identity
before opening the forward and before and after the HTTP caller. This is not
a substitute for enforced scope or exclusive control of the admitted target
during the window.

Login creates fixture state. A successful run asserts owned logout and
preserves the control; it does not verify the backend records or revoke all
test sessions. The owner must account for both accounts, devices, proof
records, sessions and token families even if the run fails or is interrupted,
and arrange approved scoped disposition or expiry. A runner failure is not
evidence that no writes occurred. There is no retry or automatic data cleanup.

### Protected app pair install

Keep `ATLAS_APP_PAIR_APPROVED_SHA` unset until the owner confirms the standard
GitHub-hosted runner's existing route to the pinned external API and that the
existing `gke-production` deployer can create the exact fixture resources and
open the one Auth Pod forward. Confirm image pull, capacity, mesh selectors
and owner-controlled cleanup before enabling. Do not add a public route, grant
new access, substitute a self-hosted runner or enable paid capacity.

Set `ATLAS_APP_PAIR_API_TARGET` in `gke-production` to the independently approved
route in the same format as `ATLAS_RUN_ONLY_API_TARGET`. After approval the
installer reads metadata for the exact project and zonal cluster using its
existing deploy identity. It checks that IP access and the public endpoint
are enabled, and matches the explicitly reported public IP and cluster CA to
the protected pin before any Kubernetes request. It does not take the default
GKE endpoint or fall back to a private, DNS or gateway address. If metadata or
the CA is missing or changed, stop for fresh approval.

Set `ATLAS_APP_PAIR_APPROVED_SHA` to the reviewed full `main` revision for this
window. Put the two synthetic accounts, with distinct 12–128 character
printable ASCII passwords, in `ATLAS_APP_PAIR_ACCOUNTS` on `gke-production`.
Set `ATLAS_RUN_ONLY_ACCOUNTS` on the separate run-only environment to the same
pair through the protected secret store, not via an output or artifact. Only
the control's password becomes a Secret in the fresh namespace; the owned
password is sent to the loopback RPC. No workflow output or artifact contains
either value.

Use **GKE deploy → install-database-free-app-pair** on `main` with `apply` and
the fresh `fixture_namespace`. Review the target and manifest hash in the
credential-free job summary and explicitly approve the `gke-production`
deployment as that environment’s configured owner reviewer. The installer
requires an approval record from that reviewer before cloud auth; an admin
bypass alone is not accepted. This operation does not enter the Terraform
plan/apply path, install the mesh, republish images or run the standing rollout.

After the install reports both Pods ready, injection present, control
configured and the owned account created, use existing authorized private
access to record the namespace UID and both running Pod names, UIDs and image
digests, and independently match the external API and CA to the current cluster. Confirm the
Pods have not restarted. Then supply the run-only binding and scoped,
short-lived bearer separately as described above. The install credential
does not transfer to the run-only job. The install checks injected and ready
Pods and the Auth RPC over the temporary forward; only the separate run
verifies the joined Gateway → Auth application path.

If installation is interrupted or fails after starting creation, do not
re-dispatch or adopt the same namespace. Confirm and reconcile only the exact
namespace the owner approved, under the separate cleanup approval. No job
deletes it. Clear the install SHA and window secrets after the window.

## Result boundaries

The standing `atlas` manifests use single-replica Development defaults and
private ClusterIP Services. Auth's configured default is Memory; Gateway's
default is in-process sessions. Gateway health could be reachable via an
authorized port-forward, but the standing manifest does not configure the
fixture's caller origin or Mongo/Redis. A ready Pod is not proof of that
runtime configuration, isolated test data or permission to probe it.

The run-only result is the eight joined HTTP cases, not all ten Auth RPCs,
managed CAS provenance, mesh allow/deny attribution, renewal, held
connections, forced expiry, dual trust, rollback or retirement. The latter
need separately timed observations and approved fixture trust operations.
Existing credential-free hosted validation exercises the new orchestration
with a synthetic Kubernetes and loopback peer. Hosted Gateway CI exercises
the real caller in both store-backed and database-free modes. Neither is a
managed-cloud result. The manual workflow does not collect deployed mesh/CAS
evidence. Correlated Istio allow/deny and signer provenance, as well as
renewal, expiry, dual trust and rollback, need separate reviewed collection
and trust-operation windows. A namespace alone cannot isolate those changes
from a shared signer.
