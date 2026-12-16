# ATLAS-12 first live stage: G1–G3 decision sheet

**NO-GO for a live window.** This PR proposes an inventory, placement option
and acceptance boundary for review. Standing G1–G3 remain **UNRUN**; a future
pass here would apply only to the approved disposable target. G4–G10 are not
authorized or run by this proposal. Fixture closeout is mandatory even though
it is not full G10 acceptance.

## What this PR can do

[The contract](contract.json) and [offline checker](check-review.py) describe
and enumerate one synthetic review instance. Names beginning `fx-g3-0000000000`
are examples, not reserved live names or approved principals. The checker
reads local data and prints identifiers; it does not output manifests,
credentials or deploy inputs. No Terraform resource, module, overlay,
deployment operation, environment variable switch, runner access, cloud
credential or workflow job activates the proposal. Ordinary mesh install and
Terraform plan/apply do not consume it. The only new execution is a check in
the existing credential-free Terraform validation job.

## Capacity and placement

The candidate is **one** new private `e2-standard-2` in `asia-southeast1-a`,
with one **100-GiB `pd-standard`** boot disk, in a named pool
`atlas12-g1-g3` on the existing zonal cluster, pending exact target approval.
Use fixed size, no autoscaling or preemption. Propose the run-scoped node
label and taint `atlas.fixture/run=<id>:NoSchedule`, with required fixture
node affinity and a matching toleration on all four Pods. Keep shielded-node,
private-node and GKE workload-metadata protections; approved node identity,
existing permissions, eligible system Pods, image access and effective
admission are unverified. No identity grant or node-network change is proposed.
A taint does not exclude system DaemonSets or Pods with broad tolerations.

| One replica per role | App container request (m CPU / MiB) | Estimated effective Pod request (m CPU / MiB) |
| -------------------- | ----------------------------------: | --------------------------------------------: |
| Gateway              |                           100 / 256 |                                     250 / 512 |
| Auth                 |                           100 / 256 |                                     250 / 512 |
| Mongo                |                           400 / 896 |                                   500 / 1,024 |
| Redis                |                           100 / 192 |                                     150 / 256 |
| Total                |                         700 / 1,600 |                                 1,150 / 2,304 |

These are planning requests from ATLA-53 and the ATLA-47 sizing envelope,
not measured admission or fit. The adopted baseline had 970m free on standing
capacity before reserves. Before any creation, require a fresh approved,
target-bound fit calculation using final admitted proxy/init/Pod overhead,
system/DaemonSet requests, per-node allocatable CPU/memory, Pod slots, local
ephemeral disk, quota, topology, taints/affinity and standing reserves. No live
scheduling probe or displacement. Existing capacity is a separate zero-new-
node option only if that same evidence and isolation hold. One new node with
all four colocated cannot prove cross-node behavior. If distinct-node
Gateway/Auth placement is required, reject this proposal; do not add a node
or move a role to standing capacity as a fallback.

## Exact fixture envelope

Let `N = fx-g3-<fresh ten-hex run ID>`; the future target must verify the
namespace and pool names are absent before creation. Never adopt an existing
object. Workload, KSA and any Service share the name `N-<role>` **within** `N`,
not any standing identity. Use the exact `atlas.fixture/run=<id>` and
`atlas.fixture/role=<role>` Pod selectors within `N` for Services and network
policies; namespace or `app` label alone is insufficient. Each workload
selects its own KSA only; no cloud
service-account mapping, RBAC grants or API token by default. Prove projected
identity for the two proxies without broad auto-mounted API credentials. Use
restricted Pod Security and pinned, policy-compliant image/init/sidecar startup
without privileged init or disabling admission. An incompatibility blocks.

| Owner | Role and resources                                                                                                                                                                                                                                                                                                                                                                                               |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| App   | **Gateway:** one Recreate Deployment, no Service or inbound exception. Port 3000; require a proven private entry and bind/config delta (current server listens on `0.0.0.0`). Production mode with explicit fixture origin/key and `ATLAS_SESSION_STORE=redis`, private `REDIS_URL` (`rediss`), and `ATLAS_SESSION_KEY_PREFIX=N:session:`. Auth client dials a local sidecar listener, not the standing service. |
| App   | **Auth:** one Recreate Deployment; private ClusterIP `N-auth:5001`; h2c only on `127.0.0.1:5001` between local proxy and Auth. Explicit Mongo provider, `N-platform` DB and `fx_<id>_` tenant prefix. Current binary needs Development and generates its own in-process signing key; prove the pinned settings and no `DevSeed`, no Memory fallback, no shared config or keys.                                   |
| Data  | **Mongo:** one StatefulSet member, headless ClusterIP Service `N-mongo:27017`, `N-rs` single writable primary with exact member DNS and validated TLS. Disk-backed `emptyDir`, no PVC; cap its admitted local storage. Seed only typed synthetic registry/account/device/membership/control records; disable the bootstrap principal after seeding.                                                              |
| Data  | **Redis:** one Recreate Deployment, private ClusterIP `N-redis:6379`, TLS and a fixture-only session client ACL, no plaintext port or external replication. Disk-backed `emptyDir`, no PVC, backup or external persistence.                                                                                                                                                                                      |

The explicit inventory is **28 proposed Kubernetes objects**: one Namespace;
four KSAs, four controllers and three Services above; five NetworkPolicies
(`default-deny` and `<role>-paths`); `PeerAuthentication/strict`;
`AuthorizationPolicy/default-deny` and `gateway-to-auth`; `Sidecar/gateway`
and `auth`; and six `N-` prefixed Secret slots (`gateway-key`, `mongo-client`,
`mongo-server-tls`, `mongo-bootstrap`, `redis-client`, `redis-server-tls`).
Owners are platform for namespace/placement/policy/KSAs, app for Gateway/Auth
and encryption material, and data for both stores and their credentials.
This inventory excludes generated children, which must be reconciled by
actual IDs. No new CA, IAM, ingress/LB, NodePort, PVC/snapshot, helper Pod or
telemetry attachment. The store certificates must come from an approved
existing trust source without importing standing keys, bypassing TLS hostname
checks or changing standing trust. Exact material, bootstrap/retirement
implementation and injection are blocking; secret slots are not secrets.

At the application boundary, deny ingress and egress by default. Allow only
same-namespace, exact-role peers: Gateway → Auth TCP 5001 over STRICT mesh
mTLS (expected fixture Gateway SPIFFE principal, POST and the ten exact
`/atlas.auth.v1.AuthService/<method>` paths); Gateway → Redis TCP 6379 over
verified TLS; Auth → Mongo TCP 27017 over verified TLS. The candidate has two
injected mesh Pods and two non-injected store Pods using app TLS; prove
effective policy and xDS for both app listeners, including restricted fixture
store egress. For the two mesh Pods, derive expected SPIFFE IDs from the
approved trust domain, `N`, and their separate KSAs; no approved ID or issuer
binding is held. The `.invalid` render from merged
[atlas-monorepo#29](https://github.com/prismatic-tuna/atlas-monorepo/pull/29)
cannot be routed. Real service names, certificate SANs, and Service selectors
must match the approved namespace; do not substitute shared endpoints.
Minimum necessary DNS, mesh xDS/CSR, node image-pull and harness paths still
need exact destination, authority, policy and cost review. They are not
allowed application paths or wildcard egress. No public entry, `exec`,
port-forward, direct Pod-IP or runner exception as a workaround.

## Provenance and evidence required

The contract pins reviewed source `f08f3e0` (merged #29), [ten loopback
RPCs](https://github.com/prismatic-tuna/atlas-monorepo/pull/21),
[synthetic preflight](https://github.com/prismatic-tuna/atlas-monorepo/pull/26)
and [owned cleanup/private sessions](https://github.com/prismatic-tuna/atlas-monorepo/pull/28).
It records the RPC descriptor, Dockerfile and store driver blobs. The Gateway
and Auth digests are historical publications from checkout `e00acde` and
[hosted build job 151453310824](https://github.com/prismatic-tuna/atlas-monorepo/actions/runs/49230514680/job/151453310824);
Mongo and Redis digests are source pins from the opt-in runner driver. Neither
class is an approved fixture image or proves current pullability. Identical
Dockerfile/RPC blobs do not mean identical built bytes. Require exact approved
image references for all roles, target platform, checkout/build job/base
digests and runtime config delta, plus admitted image IDs (including sidecars
and init) and effective policy revision. No publication or lookup in this PR.

- **G1:** target-bound issuer/pool, chain validation, workload/SPIFFE binding,
  lifetime, key properties and usages from approved metadata-only evidence.
- **G2:** bind effective rules to the running target, demonstrate the Gateway
  allow path and denied nonfixture, plaintext and out-of-scope path probes
  without sending traffic to standing systems. The probes and acceptable
  evidence source are unresolved, not new access or telemetry permissions.
- **G3:** record `Login`, `Logout`, `Refresh`, `ExchangeToken`,
  `ExchangeFlagsToken`, `MintMembershipToken`, `GetJwks`, `GetMe`,
  `ListMyMemberships` and `GetPermissions` through the approved path. Pair
  each application outcome with independent mesh/mTLS evidence keyed by
  case/run/correlation reference, source/digests and timestamps; distinguish
  device/tenant/token denial from network or mesh denial. Include the
  unchanged synthetic control. Bound event volume and clock uncertainty,
  account for coverage/loss, and retain redacted metadata only; no bearer,
  key, leaf/chain export or raw payload. A gap is inconclusive, not a retry
  or automatic extension.

## Budget and clock for the decision

Dec 14 2026 public Singapore scenario rates: **$0.0826665/node-hour** plus
**$0.044/GiB-month** for Standard PD (`100 × rate / 730` per hour);
**$0.30/successful DevOps leaf** at the first pricing tier. Reuse the existing
cluster/CA only if approved: their base fees are not incremental. No new
cluster, CA, PVC, snapshot, NAT gateway or IP is requested.

| Scenario (incremental, USD, before credits) | Capacity time incl. cleanup | Successful fixture leaves | Known subtotal |
| ------------------------------------------- | --------------------------- | ------------------------: | -------------: |
| Proven existing capacity only (alternative) | No extra node/disk          |                         2 |          $0.60 |
| Candidate low                               | One node/disk × 4h          |                         2 |        $0.9548 |
| More issuance within the same time          | One node/disk × 4h          |                        20 |        $6.3548 |
| Cleanup overrun sensitivity, not permitted  | One node/disk × 6h          |                        20 |        $6.5322 |

**No guaranteed high case or all-in ceiling.** Additional successful issuances
from Pod restart, renewal or replacement bill independently; managed-group repairs,
upgrades or failed cleanup can extend or overlap node/disk billing. A fixed
one-node setting and aggregate CAS counters are not hard exposure caps.
Retained boot/local storage or orphan disks continue to cost until released.
No estimate assumes newly retained volumes or snapshots. Existing NAT,
private image pulls and runtime paths can still incur processing/data/IP
costs; residual rates and volumes require review even with private Pods.
Existing logging/retention and project-wide usage are unknown; no new sink
and no verbose logs do not mean zero charge. Price both logs/egress and a
teardown tail through verified release. Public pricing sources:
[E2 core](https://cloud.google.com/skus/?currency=USD&filter=7102-B9AA-2ACF),
[E2 RAM](https://cloud.google.com/skus/?currency=USD&filter=E277-7DC2-2C7D),
[Standard PD](https://cloud.google.com/compute/disks-image-pricing),
[CAS](https://cloud.google.com/certificate-authority-service/pricing),
[Logging](https://cloud.google.com/products/observability/pricing) and
[NAT](https://cloud.google.com/nat/pricing). Billing alerts, observed issuance
counts and the proposed deadlines do not enforce spend or guarantee deletion.

| Decision input     | Required before a later live decision                                                                                                                                                                                                                                                                                                                                         |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Target/window      | Exact target and isolated verdict scope; UTC start, traffic stop, cleanup start and deletion deadline. Planning proposal: at most **4 hours total including teardown**, at most **30 minutes** synthetic traffic, no automatic retry or extension. Establish cleanup reserve and start cleanup early enough to finish before cutoff.                                          |
| Accountable people | Named platform operator **and backup**, named app/data, security/PKI and cost owners, and evidence custodian. Prior operators are not approvals. Name the on-duty stop authority and primary/backup cleanup authority before the window; each must be able to stop traffic without waiting for a new approval and perform only the separately authorized cleanup.             |
| Prerequisites      | Resolve every null in the contract: target, exact builds/runtime/policy/issuer, private entry/control paths, scoped store TLS/bootstrap, admitted fit, budget, people/custody, exact cleanup and absence method. Prove teardown on the bounded fixture path including a partial failure/retry; agree where redacted evidence is kept, who can see it, and when it is deleted. |
| Spend decision     | Named cost owner prices adverse exposure including issuance/replacements, ancillary rates/usage and independent cleanup reserve; obtain a separate explicit all-in ceiling. A material unbounded input is a no-go.                                                                                                                                                            |
| Stop/abort         | Stop on scope/identity mismatch, standing impact risk, unexpected admission/drift, unknown ownership, evidence loss, cost/clock cutoff or cleanup failure. Stop new traffic/issuance, preserve only redacted evidence and hand off to the named backup/incident owner if needed. Never improvise deletes, extend the run, relax protections or clean up standing resources.   |

## Future plan and cleanup: currently unsupported

The [synthetic lifecycle guard](lifecycle.md) checks exact phase actions,
reconciliation and retirement barriers with review-only evidence; it does
not create a protected live operation.

| Future separately reviewed phase | Exact expected resource actions                                                                                                                                                                                                                                                                                                            |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Capacity creation, if admitted   | Sole Terraform change **create** `google_container_node_pool.atlas12_g1_g3[0]`; no other changes, replacements or state-only actions. The address is reserved in this proposal only, not declared in the standing root. For an independently approved existing-capacity alternative, expect **zero** Terraform changes.                    |
| Fixture start                    | **Zero** Terraform changes; a separate protected fixture operation may create only the explicit reconciled namespace inventory and approved generated children. Install deny policies before admitting Pods. This path does not exist. No standing mesh reinstall, app rollout, image build/push or telemetry step is part of the fixture. |
| Fixture/capacity retirement      | Delete only the verified fixture namespace inventory and discovered owned children; if the pool was created, the only Terraform stateful change is **delete** at the same address. Pending deletion, orphan disks and TTL/leaf tails are not instant absence.                                                                              |

The fixture choices in `gke-deploy.yml` [deny before cloud access](lifecycle.md#live-path-is-still-blocked).
Even a zero-change approved
`rollout` installs/upgrades the standing mesh, builds/pushes images and
deploys standing apps. Its plan guard and fresh-plan hash check are mandatory;
[`plan-safe-to-apply.jq`](../../scripts/plan-safe-to-apply.jq) blocks **all**
Terraform deletes/replacements, including the exact proposed node-pool
retirement. The GetMe operations only manage the standing evidence attachment
and are not fixture lifecycle operations. Turning off a pool after creation
would still plan a blocked delete. Manual destroy, state removal/import to
evade the guard, a wildcard exception, or the standing cluster teardown runbook
cannot stand in for a new approved lifecycle. Without a separately reviewed
protected path for isolated apply **and** exact cleanup proven before create,
do not create the pool or fixture. This PR does not change gates, deletion
protection, IAM, admission or trust. Infrastructure review and explicit merge
authorization, exact address/action-list review, protected deploy approval,
UTC live-window authorization and exact cleanup authorization remain separate.

**Absence evidence required:** the platform/data/app owners reconcile a
private exact inventory before/after each transition. Record resource
kind/name/namespace UID, actual object UIDs and ownerReferences, and provider
pool, managed-instance, VM and disk IDs; never delete merely by name prefix,
label or shared endpoint. Account for ReplicaSets/Pods, EndpointSlices, default
KSA, controller-injected ConfigMaps/attachments and any other admission effects;
an unexpected child, object replacement or ambiguous ownership blocks deletion
pending authorized reconciliation. Verify exact object UID/name absence (not
`Forbidden` or timeout), namespace out of `Terminating`, no fixture endpoints,
tokens or credential/Secret references usable, no orphan VM/disk/container
storage or fixture Terraform state address, and dated billing reconciliation.
Confirm the test tenant/assignment/session is gone, family is unusable, and
stale authorization denied **before** dismantling stores, with control still
usable and unchanged. Account/device dispositions and token/leaf expiry are
separate: store deletion is not record-level proof or token revocation.
DevOps CAS gives no individual issuance record/CRL; stop fixture writers,
verify local key retirement and track residual leaf expiry, do not claim
immediate issuer-side revocation. Compare approved standing workload, policy,
CA/trust and store baselines; retain the redacted absence and residual-cost
record. Do not delete a standing dependency to prove absence.
