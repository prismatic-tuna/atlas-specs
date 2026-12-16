# ATLAS-12: isolated fixture in the existing Atlas project

**Decision: NO-GO for cloud writes.** In the current project, start with one
fixture-owned GKE cluster, one private VPC, one private image repository and
one test-only DevOps CAS pool/root. Do not use or modify standing `atlas` or
`atlas-mesh`, and never create or delete a project. This is a review proposal,
not a Terraform root, deployment request or change to IAM or protections.

Reviewed `main` at `6c8371992fa5dd2141d1ef5b853a138a7b8aac58`. The prior
[ATLA-62 inventory](drive://captain-atlas-squad/reports/ATLA-62.md) found only
standing `atlas`/`default` in `asia-southeast1-a` and `atlas-mesh` in
`asia-southeast1`. That was a scoped inventory, not an audit of this project's
IAM, network, quota or all assets. This review made no cloud calls.

## Reuse the fixture shape, not its ownership assumptions

- [atlas-monorepo#37](https://github.com/prismatic-tuna/atlas-monorepo/pull/37)
  supplies the review-only [fixture module](fixture/README.md): two fixed
  private `e2-standard-2` nodes with 100-GiB standard boot disks in one zonal
  Standard cluster, dedicated VPC/subnet and registry, and a DevOps pool/root
  with short-lived CSR-based leaves. Keep that shape. A future change needs
  one never-reused attempt reservation for **all** mutation targets (the
  module hard-codes infrastructure names), an attempt-scoped backend and
  credentials separate from standing state, and a different issuer identity
  boundary. A fresh backend key, Terraform lock and workload namespace are
  not cloud authorization.
- [atlas-monorepo#38](https://github.com/prismatic-tuna/atlas-monorepo/pull/38)
  supplies the [private Gateway HTTP caller](../../../../apps/api-gateway/docs/private-fixture-http.md)
  and Mongo/Redis assertions, not a deployment. Keep the caller on loopback
  in the Gateway network namespace. Use a fixture-only management path from
  hosted CI to the private cluster with scoped RBAC; do not turn on a public
  endpoint, use a standing connector or give CI unrestricted Pod exec. Stage
  approved images by digest in the fixture registry and admit real Gateway,
  Auth, Mongo and Redis with test data only, app/store TLS and matched Istio
  policy. Keep the Gateway and Auth on different nodes; prove admitted fit,
  actual images and the app-to-sidecar transport before traffic. The existing
  test launcher and standing smoke script are not cloud executors. The
  [cloud evidence contract](cloud-e2e.md) still requires G1 issuance and
  leaf provenance, G2 attributable mTLS allow/deny and G3 all ten RPC
  outcomes; the eight HTTP cases do not establish those results.
- **Identity collision in the pinned source.** The [fixture](fixture/cas.tf)
  and [standing issuer](../../environments/gke/cas.tf) both authorize
  `cert-manager/cert-manager-google-cas-issuer` through the same
  `PROJECT_ID.svc.id.goog` pool in a same-project deployment. Under GKE
  [identity sameness](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/workload-identity#identity_sameness),
  that KSA in the fixture could impersonate the standing issuer, and the
  standing KSA could impersonate the fixture issuer. Separate roots, VPCs,
  GSA names, and renaming the fixture KSA do not prevent a fixture from
  recreating an identity trusted by standing IAM. The whole workload
  identity source must be isolated in **both** directions. CAS SAN restrictions
  limit what a pool can sign, not who can impersonate its requester.

The [fixture issuer configuration](fixture/README.md#fixture-issuer) removes
the fixture's name-based delegation and renders a distinct issuer and pool
target. It does not remove the cluster's shared workload identity pool or
close the standing grant. The launch decision remains NO-GO.

The [issuer identity proposal](issuer-identity.md) documents a same-project
replacement for both issuer roles. It does not authorize a standing change or
enable the fixture.

## Where an enforceable boundary can and cannot exist

| Surface                            | Documented capability and limit                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Required containment                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bootstrap                          | [Cluster create](https://docs.cloud.google.com/kubernetes-engine/docs/reference/rest/v1/projects.locations.clusters/create) and [pool create](https://docs.cloud.google.com/certificate-authority-service/docs/reference/rest/v1/projects.locations.caPools/create) authorize on the parent, not the proposed child name. Omitting deletes from a role helps, but does not constrain its create payload.                                                                                                                                                                                                                                                                                          | CI gets no parent create permission or general Terraform writer. A separately controlled executor must admit only the bound create payloads, exact prerequisites and dependencies; it cannot accept arbitrary names, network/service-account references, flags, provider inputs or credentials from the job. No standing `gke-deploy` identity, backend, API toggles or project IAM admin.                                                                                                                                                                                                                                        |
| Existing resources                 | [IAM Conditions](https://docs.cloud.google.com/iam/docs/conditions-resource-attributes) support resource type/name on supported GKE and Compute types. [CAS IAM](https://docs.cloud.google.com/certificate-authority-service/docs/configuring-iam) supports binding to an existing CA pool and its CAs; use repository-level access for images. These are service-specific, not universal name-prefix controls. Inherited grants still count.                                                                                                                                                                                                                                                     | Separate bootstrap, runtime, retirement and read-only verifier. Verify effective permissions per method: only fixture cluster connect plus restricted Kubernetes RBAC for delivery; registry pull on the one repo and minimum node telemetry; issuer requests only against the test pool, never issuer management; cleanup only the confirmed resources and bindings. No standing `actAs`, token minting, mutable IAM, project delete, or infrastructure credentials exposed to CI. Retain a separately protected recovery path for resources that fail before child-scoped bindings exist; no general fallback credential in CI. |
| Workload federation                | GKE supports UID-based KSA principals and cluster-aware conditions; GKE also documents [self-managed pools for fleet namespaces](https://docs.cloud.google.com/kubernetes-engine/fleet-management/docs/authenticate-mixed-trust-workloads). Scoping **fixture** grants alone does not close existing standing name-based grants, and a fleet namespace pool is not proof that all fixture pods lose access to the default pool.                                                                                                                                                                                                                                                                   | Before any fixture workload or installer runs, prove no fixture workload, including an installer able to mint a KSA token, can present a standing-authorized identity, and vice versa. Require a disjoint credential source with evidence of no fallback to the shared pool, or equivalent enforced controls over token origination and effective grants. Prove the actual CAS issuer client works with it. The current module proves neither.                                                                                                                                                                                    |
| Managed side effects               | [GKE service agents](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/service-accounts) are shared at project level and manage nodes, disks and load balancers on behalf of GKE. Private GKE can create [PSC resources](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/private-service-connect) and [firewall rules](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/firewall-rules); [Compute quota](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/planning-large-workloads) is shared in the project/region. [Private Google Access](https://docs.cloud.google.com/vpc/docs/configure-private-google-access) still reaches Google APIs. | Allow only approved fixture parent references and generated side effects; no Shared VPC, peering to standing, fleet attachment, standing DNS/registry/stores, public IP, NAT, workload load balancer, persistent volumes or export destination outside the admitted set. Enforce workload admission and egress, budget shared quota headroom for standing repair and the fixture's bootstrap/repair, and leave shared API settings, agents, IAM and log sinks alone. No isolation from quota contention is implied by VPC separation.                                                                                             |
| Recreation between read and delete | GKE [returns a unique cluster ID](https://docs.cloud.google.com/kubernetes-engine/docs/reference/rest/v1/projects.locations.clusters), but cluster [delete](https://docs.cloud.google.com/kubernetes-engine/docs/reference/rest/v1/projects.locations.clusters/delete) takes a path, not an ID/etag precondition. [CAS pool delete](https://docs.cloud.google.com/certificate-authority-service/docs/reference/rest/v1/projects.locations.caPools/delete) and [CA delete](https://docs.cloud.google.com/certificate-authority-service/docs/reference/rest/v1/projects.locations.caPools.certificateAuthorities/delete) take names; `requestId` deduplicates retries, not ownership.               | Birth records, unique names, and a fresh ID check are necessary but do not close the race. Require exclusive mutation of reserved fixture paths (including implicit children) through closeout, enforced against competing automation, existing writers and restore/recreate paths. If concurrent replacement or dependency changes cannot be fenced, do not create and do not automate deletion. No imports, adoption, replacement, blind retries or stale-plan deletes.                                                                                                                                                         |

## Inventory, recovery and resource-level retirement

Before create, the verifier must capture an authenticated baseline and
reserved path set in an independently held journal: project number for
context, reservation and generation evidence, exact actions and dependency
edges, approved source/run/attempt, UTC cutoffs, and standing controls.
Record the intent **before** each write, its operation and authorization when
available, and reconcile by direct service readback and audit evidence.
Use [Cloud Asset Inventory](https://docs.cloud.google.com/asset-inventory/docs/asset-inventory-overview)
for corroboration, not authoritative real-time absence. Keep secrets, IAM
member exports, plans, state and kubeconfigs out of review artifacts.

| Owned scope                        | Observable result and retirement boundary                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Kubernetes and logical data        | Verify namespace and object UIDs, Pod/KSA and admitted image revisions, node placement, effective allow/deny, and the tested Mongo/Redis state plus an unchanged synthetic control. Deny persistent volumes, snapshots and cloud load balancers by admission for the first window. Stop callers and capture required evidence before losing cluster access. Delete only owned Kubernetes objects, using UID preconditions where supported; verify finalizers and descendants. If disks or load balancers nevertheless appear, reconcile their actual ownership and disposition rather than assuming the cluster delete removed them.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Cluster, pool and network          | Record canonical cluster path, unique cluster ID and create operation; reconcile initial/failed node pools, MIGs, VMs, boot disks, PSC forwarding/address resources or control-plane peering, routes and generated firewall rules to the fixture VPC and creation records. Use Compute numeric IDs and parent links where provided. After scoped cluster retirement, check every child and then retire only owned network, subnet and rule assets. GKE [retains persistent disks and can leave load balancer resources](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/deleting-a-cluster); do not force through an unknown dependency or delete a shared service agent.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| CAS and workload identity          | Record pool and CA paths, create operations/audit and root fingerprint, issuer service-account unique ID, and binding scope. Prove issuance provenance at the issuer/leaf/mesh join; [DevOps](https://docs.cloud.google.com/certificate-authority-service/docs/tiers) does not retain a revocable per-leaf inventory. Stop issuance, remove only owned access, verify disablement and drain/expiry of already-issued leaves. Disabled CAs are billable. With normal [CA retirement](https://docs.cloud.google.com/certificate-authority-service/docs/deleting-certificate-authorities), record `DELETED` separately from permanent absence; the CA is unbilled during the 30-day grace unless restored. The [pool cannot be deleted until its CAs are permanently gone](https://docs.cloud.google.com/certificate-authority-service/docs/operations-ca-pool). Hold the reservation through this tail. Track Google-managed CA artifacts through provider lifecycle; don't delete a shared bucket or KMS key. Do not use force/dependency overrides, skip grace, or turn off the checked-in Terraform deletion protections. A distinct supported and approved retirement mechanism remains missing. |
| Registry, credentials and evidence | Record repo path and creation record, exact image digests, copies, fixture grants and staging custody. Remove only owned images/repo and grants/identities after stopping pulls and token issuance, and account for outstanding credential lifetime. Preserve reviewed evidence and normal project audit/log retention; do not delete standing sinks or shared log buckets. Track connector, external state and billing/export retention separately.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Standing control                   | Independent before/after readback of `atlas` cluster ID and pool, network and policy baselines, and `atlas-mesh` root/authority state, trust and IAM projections, plus audit evidence of no fixture-induced standing mutations. Use a visible standing read-only control to distinguish absence from permission loss, not standing workload probes. Allow unrelated legitimate standing changes only when attributable in independent audit.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |

If creation collides, refuse; a resource already at the path is not owned.
If the worker dies or loses a response before writing state, the independent
custodian stops new operations, reconciles the pre-write journal with all
in-flight and terminal operations, service inventory and audit, and uses
the separately authorized retirement path only for positively identified
assets. Do not retry a timed-out GKE create or delete based only on the path,
import into Terraform to manufacture ownership, or reinterpret a failed list
or `403` as absence. Unknown ownership, unexplained inventory, weakened
permissions or a failed fence means stop and escalate to the independent
custodian, not broaden cleanup.

This replaces the old whole-project retirement **for this target only**:
there is no project bootstrap, billing attachment, project shutdown or
project-absence verdict. A project number identifies the context, not which
resources are safe to remove. Close out separately: **traffic/issuance
stopped**, **scoped inventory absent or explicitly retained**, **standing
unchanged by the fixture**, and **incremental charges reconciled as of a
date**. `DELETED` in CAS is a tracked tail, not a clean pool verdict.

## Cost and the one first-window decision

Same rates as the earlier [estimate](drive://captain-atlas-squad/plans/atlas-12-dedicated-project-option.md):
the fixture keeps the **$0.277388/cluster-hour** steady-state estimate, or
**$1.11** for four total billable cluster-hours, without credits. Budget one
full [DevOps CA-month](https://cloud.google.com/certificate-authority-service/pricing)
at **$20** plus **$0.30** per first-tier issuance under that pricing
assumption; same-project aggregate volume can affect marginal rates. As an
illustration, with 14 issuances, 6 GiB non-vended logs and 20 GiB image
storage at the earlier conservative one-month charge, no NAT or egress:
**$30.31** for that model. This is a G1–G3 example, not a lower-priced quote for
the same work as the previous full-suite **$119.69 expected** model (two
clusters, three CAs and longer windows). The same-project choice avoids
project lifecycle work, not the cluster or CA fees. Allow extra bootstrap,
repair, failed teardown, registry, connectivity, logging, issuance and
billing/retention tails. Neither node count, four hours, a quota nor a
billing alert is a spend cap.

**External requirement before asking for launch:** the Atlas platform,
security and cost owners must supply one authenticated, non-secret readiness
record identifying the independent admission/recovery custodian and backup,
the enforceable controls above (method/target scope, both-direction
credential isolation, exclusion of competing writes, private access, managed
side effects and standing quota reserve), and positive checks and refusal
evidence for collision, wrong target, timeout before state, and cancellation.
Show how the custodian stops issuance and retires a partial fixture without
the originating job and without a standing or project-wide cleanup grant to
CI. Include UTC cutoffs, independently enforceable exposure bounds and a
priced cleanup reserve including the CAS tail; no projected hard cap without
evidence. Supply sanitized verdicts and evidence references, not policies,
tokens, keys or state. If any control cannot be demonstrated within this
project, keep the fixture routes disabled.

Only then ask the owner whether to authorize **one G1–G3 window for the exact
reviewed fixture and exposure envelope**, separately from protected create
and retirement approvals. A first window would not authorize G4–G9 or count
as the full managed-cloud suite. The existing credential-free hosted checks
can verify the repo remains review-only, not that the cloud boundary exists.
