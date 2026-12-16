# ATLAS-12 disposable GKE and CAS fixture

**Review only. No cloud execution is authorized or wired.** This child module
has no provider configuration, backend, target defaults, or deployment
caller. The existing credential-free `Terraform validate / validate` job
supplies unset target variables in a temporary root, initializes with the
standing provider lock and no backend, validates the actual module, and
renders the issuer chart using a mocked plan. It does not use GCP APIs or
exercise live IAM. The
[shared-pool proposal](../decision.md) is a different, unadopted target.
Do not apply this module in standing Atlas's project. The
[same-project review](../same-project.md) still governs the unresolved
workload identity and resource-level retirement boundaries.

## What the module owns

One zonal Standard GKE cluster in `asia-southeast1-a`, with no retained
default pool; the fixture pool has two fixed private `e2-standard-2` nodes
with 100-GiB `pd-standard` disks. GKE provisions a temporary default pool
during bootstrap and can repair or upgrade nodes. Count and surge settings
are not a hard billing cap or evidence of placement. Require admitted fit
and separate Gateway/Auth nodes before accepting cross-node results.

The dedicated VPC has Private Google Access and no configured public control
plane access, NAT, public workload entry, Shared VPC, or route to standing
systems. User traffic on the DNS endpoint is disabled and the private endpoint
has no additional authorized CIDR configured. The only explicit ingress
rule is from the GKE control-plane CIDR to Istio's webhook port on fixture
nodes. Generated GKE rules, effective reachability and organization policies
still need verification. The dedicated registry is empty: all approved image
digests, including install dependencies, must be staged privately before
workload setup. No fallback to public pulls or a shared registry.

A separate DevOps CAS pool and root allow CSR-based leaves up to 24 hours.
The pool limits SAN sets to the two fixture workload SPIFFE IDs and the
istio-csr v0.20.0 default-revision serving identities. The pool policy is a
ceiling, not proof of who requested a certificate; issuer RBAC and KSA
custody must enforce which caller can request each allowed identity. No
standing CA/root, store TLS, alternate signer, Enterprise tier or second
project is part of this module. There is no mesh installer, store
bootstrap, or HTTP entry in it; those are separately reviewed dependencies
of the [cloud suite](../cloud-e2e.md).

## Fixture issuer

`issuer_config` ties the pinned CAS issuer chart's `atlas12-issuer/atlas12-cas-issuer`
KSA to the fixture GSA annotation, and emits `istio-system/atlas12-istio-ca`
using the same CAS pool resource as the fixture's certificate requester
grant. This output is not an installer. There are no pool or issuer identity
override inputs, no chart grant to the standing cert-manager approver, and
no KSA-to-GSA delegation in the module.

The annotation expresses the intended GSA, not authorization. Standard GKE
still uses the same `PROJECT_ID.svc.id.goog` pool in this project; choosing
distinct workload names does not prevent identity sameness. Before any
create, require independent evidence of an enforced credential source and
effective grants that exclude standing identities in both directions,
including inherited grants and shared-pool or node credential fallback.
Do not restore the name-based binding as a workaround. A future protected
installer must also bind istio-csr to the fixture issuer and constrain who
can create and approve requests.

## Bootstrap handoff and pre-plan gates

1. **Protect retirement first.** The owner must approve distinct, protected
   bootstrap, project-scoped delivery and retirement roles and bind them to
   the authorized fixture workflow/revision. A named cleanup operator and
   backup, an independent read-only verifier, and a preauthorized stop and
   cleanup path must remain available if delivery or its state fails. Keep
   the standing writer, state, WIF trust and delete guard untouched. Deny
   self-approval and bypass, constrain who can assume each role, and require
   independently authenticated, expiring decisions tied to the exact
   operation, source, run/attempt, target and inventory. GitHub approval
   plus an operator-supplied hash or retrospective self-check is not that
   binding. Prove protected retirement from partial bootstrap before admitting
   any fixture create. If the prerequisites cannot be enforced, do not start.
2. **Bootstrap outside this module.** An independently approved process in a
   controlled parent reserves a fresh disposable project ID, issues a bounded
   create, retains the Resource Manager operation and independently confirms
   project ID, immutable number, parent, lifecycle, creation/audit record and
   exclusive ownership. No adoption, imports, shared assets, move or restore
   path outside that control. The bootstrap owner provides private state and
   evidence custody outside the disposable project; does not connect standing
   state, identities or services; prevents a default network and public
   exposure; and enables Compute, GKE, Artifact Registry and Private CA APIs
   and their required service agents without taking over Google-managed IAM.
   Bootstrap also owns the keyless `atlas12-nodes` service account, its
   additive `roles/container.defaultNodeServiceAccount` grant, and a narrowly
   scoped act-as grant for the fixture delivery identity. The module consumes
   the account in that same project; it neither creates it nor grants project
   IAM. Billing attachment and limits require separate owner approval.
3. **Admit a real plan only after independent readback.** The verifier must
   check the bootstrap record, provider target and credentials against the
   immutable project number (Terraform receives the actual project ID, not
   an approval receipt), verify the expected bootstrap inventory and absence
   of colliding resource names or unowned assets/bindings, and
   confirm isolated state lineage/locking and the effective restrictions on
   IAM, APIs, regions, public access, images, egress and instrumentation.
   An approved, restricted private management and caller path must be
   feasible without public exceptions. The owner and cost/security operators
   must approve concrete UTC deadlines, cleanup reserve and enforceable
   exposure limits for node repairs, disk, CAS issuances and grace tails,
   registry/image storage, logs, and data transfer. Billing alerts, Terraform
   count and a calendar reminder are not enforcement.
4. **Review a separate creation decision.** An authenticated reviewer must
   authorize the exact saved plan and allowed actions/configuration, source,
   inventory, project number, time/budget envelope and run. Retain the plan
   privately and revalidate approval, snapshot and target immediately before
   a write under exclusive mutation control. Initial module admission allows
   only the declared creates, never an update, delete, replacement, import or
   unexpected action. Protect against out-of-band writes; a Terraform state
   lock alone does not bind live cloud resource ownership. Workload/trust
   installation and test traffic require subsequent approvals and evidence.

## Inventory and retirement handoff

Relative addresses below are the full direct module inventory. The verifier
must join each address to observed resource identity, ancestry and creation
record while it is visible. Neither `targets` outputs nor state addresses
are independent evidence. Do not print plans, state, credentials, IAM
member exports, kubeconfigs, key or certificate material.

| Scope                        | Declared resource addresses or external owner                                                                                                                           | Independent observation and retirement evidence                                                                                                                                                                                                                                                                                                                        |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Project foundation           | **Bootstrap:** project, billing/API attachments, node identity and grant, generated service agents; outside-project state, IAM, logs/evidence and any private connector | Resource Manager operation and Project record (`name=projects/{number}`, `projectId`, `parent`, `createTime`, `state`), parent/audit records and billing/API status. IAM account `uniqueId` plus reviewed additive bindings and logs. Require explicit disposition of every external attachment under its own approved identity and retention policy.                  |
| VPC                          | `google_compute_network.fixture`, `google_compute_subnetwork.nodes`, `google_compute_firewall.istio_webhooks`                                                           | Compute service readback with numeric IDs and network references. Inventory generated routes, GKE firewall rules, private control-plane attachment/peering and any other connections, forwarding/address assets. No assumption that an empty declared NAT list proves no generated or external resources.                                                              |
| Capacity                     | `google_container_cluster.fixture`, `google_container_node_pool.fixture`                                                                                                | GKE canonical paths, creation/operation records and observed cluster identity. Include temporary/partial pools, MIGs, VM and boot-disk numeric IDs/disk `users`, and Kubernetes Nodes. A node-pool path, operation response or name match is not a generation precondition.                                                                                            |
| Registry                     | `google_artifact_registry_repository.images`, `google_artifact_registry_repository_iam_member.node_pull`                                                                | Canonical repository and creation record, exact additive grant, images by digest/tags, and any staging copies or external retention.                                                                                                                                                                                                                                   |
| Trust                        | `google_privateca_ca_pool.mesh`, `google_privateca_certificate_authority.root`, `google_service_account.issuer`, `google_privateca_ca_pool_iam_member.issuer_requester` | CAS service paths, creation/audit observations and CA state; account `uniqueId`, exact pool grant and any separately admitted issuer trust, and any generated storage or retained assets. Record issuance stop, leaf lifetime/drain and CA recovery tail. DevOps CAS has no retained per-leaf records; inventory does not attest leaf provenance or immediate absence. |
| Kubernetes and logical state | **Future workload owner:** admitted mesh/app/store resources and their children; credentials, logical fixtures, control and evidence                                    | Kubernetes metadata-only (`uid`, owner references, resource version, deletion timestamp/finalizers), including CRs and storage, not Secret values. Verify logical account/device/tenant/session/revocation disposition and the unaffected control before resource retirement.                                                                                          |

Use service readback plus [supported Cloud Asset Inventory types](https://cloud.google.com/asset-inventory/docs/asset-types)
and audit evidence. Record scope, successful enumeration/pagination and
freshness; errors or missing permissions are not evidence of absence. Keep
the inventory external and reconcile partial operations even if Terraform
died before writing state. Never broaden deletion to compensate for an
unknown asset or identity.

The retirement proposal is separately approved
[project shutdown by immutable number](https://cloud.google.com/resource-manager/reference/rest/v3/projects/delete),
not `terraform destroy`, per-pool deletion, a standing deploy, or a
protection bypass. Retire only the verified, wholly owned project under
exclusive control after stopping traffic/writers and reconciling inventory
and cleanup authority. Terraform provider deletion protection on the
cluster and CA is retained; it does not protect or authorize project
shutdown. Unavailability of protected, scoped retirement means **NO-GO
before create**. Record shutdown, scoped absence, and charges reconciled as
of a date as three distinct observations. `DELETE_REQUESTED` is reversible
and not final absence. Require independent direct-parent visibility including
deleted projects and a visible control, no unaccounted move/restore, service
and external asset dispositions, dated billing reconciliation and standing
preservation. Keep any unverified tail open, not passed.
