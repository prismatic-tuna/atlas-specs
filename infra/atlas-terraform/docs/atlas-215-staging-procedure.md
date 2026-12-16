# ATLAS-215: historical one-off GKE staging operator procedure

> **Historical gate index only.** The one-off staging trial procedure is
> superseded for the standing cluster by the
> [GKE/CAS mTLS acceptance procedure](gke-cas-mtls-acceptance.md). Its 12-hour
> deadline, mandatory teardown, trial cap, and disposable-cluster assumptions
> do not apply to the standing cluster. This file is retained as historical
> gate-index material, not current operating authority or acceptance evidence.

**Criteria only — all live gates are UNRUN.** Tuan’s 2026-12-08 06:42 UTC
decision retires the ATLAS-290 kind-pass prerequisite. This procedure supersedes
[the draft staging plan at `ba0dc500`](https://github.com/ltuan246/atlas-monorepo/blob/ba0dc5006ec84dbe85607751b018b16308c2429f/infra/atlas-terraform/proposals/ATLAS-215-GKE-STAGING-PROPOSAL.md)
([PR #310](https://github.com/ltuan246/atlas-monorepo/pull/310)). The two drain
witnesses, expiry/outage/recovery and rollover/rollback are mandatory in the
single staging trial, not waived or claimed passed.
[PR #314](https://github.com/ltuan246/atlas-monorepo/pull/314) is instrumentation
history, not a dependency or a passing proof. Its final kind attempt stopped
at warm acquisition: observed bounds of 680 ms (Gateway) and 760 ms (Auth)
exceeded the 500 ms sample limit. That did not establish a receiver defect or
a drain violation. Neither static checks nor a dev test can pass a staging gate.

Build approval takes effect only after the reviewed operator PR merges. This
document does not grant cloud access, permission to deploy or apply, or spend
authority. Only Atlas may run the trial later, under explicit owner
authorization for this exact scope and teardown. No production rollout,
repeat trial, extension, replacement cluster or alternate topology is approved.

## 1. Admission and ownership — no billable creation

- Under D151, Tuan is platform/PKI accountable, Atlas (ATLA-1) is primary
  teardown owner and BE Captain (ATLA-137) is backup. Record the named operator
  for each role, availability through H12, handoff channel and exact authorized
  create/delete scope before H0. Verify backup access and rehearse recovery
  from the inventory without live deletion. BE reviews application policy;
  Atlas owns execution. Missing access, ownership, capacity or an API/IAM
  prerequisite is **NO GO**, not authorization to change it.
- One **zonal GKE Standard** cluster, **`asia-southeast1-a`**, **Regular
  `1.36.4-gke.2377003`**, exactly two **`e2-standard-2`** workers and two
  **100-GiB `pd-standard`** boot disks, private workers with one ticket-owned
  NAT gateway and one external NAT IP. No autoscaling, extra pool, public
  gateway, Service LoadBalancer, CAS, managed mesh, cross-zone topology,
  production trust or dependency on shared mutable resources. Reconfirm exact
  live patch/channel/zone, quotas and capacity before H0; record dated source
  and scope. No silent zone, patch or SKU substitution. If wrong or unknown,
  do not start. Check that effective versions and sizes match after creation.
- Use upstream Istio sidecars/Istio CNI and cert-manager/istio-csr with a
  disposable cert-manager CA. Carry forward candidate pins Istio/CNI `1.32.1`,
  cert-manager `1.21.3`, istio-csr `0.20.0`; before H0 record reviewed artifact
  versions/digests, application SHA, policies and instrumentation revision.
  Verify compatibility with the exact GKE primary CNI, scheduling capacity,
  admission/injection privileges, trust distribution and renewal settings;
  unknown or unsupported combinations are **NO GO**.
- Test only internal Gateway → Auth. Verify the final workload map and approve
  the exact identities, selectors, enrollment binding and listener at the
  pinned app revision. Proposed staging namespace `atlas-staging`, trust
  domain `cluster.local`, service accounts `atlas-gateway` and `atlas-auth`,
  Auth TCP target port `5001`. Bind each identity only to its workload; review
  Pod/label writers, Kubernetes token audience/binding, CSR authentication,
  TokenReview, SPIFFE URI SAN and client/server EKUs. Root/signing keys stay
  scoped to the disposable issuer; never copy them to app pods.
- Maintain a private exact resource ledger keyed by trial ID, project and
  ownership. Before each create attempt register intended name/location/type;
  reconcile returned IDs, attachments, deletion owner and billable SKUs.
  Record safe dependencies and absence verification paths before H0. No
  shared takeover, broad inventory exports, or wildcard cleanup.

## 2. Cost clock, deadlines and stop rule

H0 is the first billable resource creation, even if it precedes cluster
creation. Start an external wall timer and monotonic deadline before the
first create request; if creation time cannot be attributed exactly, use the
earliest possible billable instant. Transfer those fixed deadlines with any
operator handoff. H9 is the hard test cutoff; H12 is the hard teardown deadline,
not an allowance for nine hours of tests plus startup. Do not retry or extend
this trial. H9–H12 is reserved for cleanup and exact absence verification;
enter cleanup earlier on completion or stop.

Use the #310 dated rate model (2026-12-08 public prices and ₫26,180/USD);
reconfirm rates, FX, taxes, traffic allowance and projected residue before H0.

| 12-hour list-gross input, including teardown  |          USD |
| --------------------------------------------- | -----------: |
| GKE management: 12 h × $0.10                  |     1.200000 |
| E2 workers: 2 × 12 h × $0.08266614            |     1.983987 |
| Boot disks: 2 × 100 GiB × 12 h × $0.000054795 |     0.131508 |
| NAT gateway: 2 active VMs × 12 h × $0.0014    |     0.033600 |
| One NAT IP: 12 h × $0.005                     |     0.060000 |
| NAT processing: 1 GiB × $0.045                |     0.045000 |
| Asia Internet egress: 1 GiB × $0.12           |     0.120000 |
| Logging: 1 GiB × $0.50                        |     0.500000 |
| **List gross**                                | **4.074095** |
| 25% planning reserve, not a tax rate          |     1.018524 |
| **Reserved planning total (about ₫133,325)**  | **5.092619** |

No VPC Flow Logs, NAT logging, load balancers or extra addresses are priced.
Budget separately for up to 1 GiB each of NAT processing, egress and logs;
stop before overrunning a planned allowance. Track resource-hours and metered
GiB directly, without waiting for billing export. Before H0, at each phase
transition and whenever rates, usage, timing
or inventory change, add accrued gross, conservative remaining test,
teardown and residual exposure, taxes/FX and contingency. Stop at **₫135,000
projected gross inclusive of teardown**, or earlier if cost/ownership is
uncertain or remaining cash/time cannot safely complete mandatory gates and
cleanup. **₫150,000 external gross ceiling** is not contingency to spend.
Credits/free allowances are not deducted from gross; **₫0 net is unverified**.
Record billing export lag and reconcile later. At the dated rates, residual
fixed two-node resources are about $0.2841/h (₫7,438/h), before metered usage
and tax.

The following are admission budgets, not observed durations or evidence of
fit. Before H0 estimate setup and convergence, renewal with both adopters,
outage through actual expiry, latest old workload **and** control-plane
issuance/validity bounds, hold, postchecks and verified cleanup. Refuse an
unsupported schedule. Finish each required phase within its window without
borrowing time from the next phase or reducing a hold. Replace estimates with
observations and recompute conservative fit before each new phase, signer
cutover, wait or trust change.

| Window    | Required completion                                                                                                                                                                                                                                                                                          |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Pre-H0    | Section 1; approve reviewed pins, instrumentation, budgets, owners and exact recovery plan.                                                                                                                                                                                                                  |
| H0–H1.5   | G1: create and reconcile the exact cluster; prove startup, enrollment and fail-closed recovery.                                                                                                                                                                                                              |
| H1.5–H2.5 | G2: effective STRICT/default deny, interception/bypass and typed producer positive controls.                                                                                                                                                                                                                 |
| H2.5–H4.5 | G3: all ten real RPC paths and their distinct application controls.                                                                                                                                                                                                                                          |
| H4.5–H6.5 | G4–G6: short-leaf renewal on both participants and both separate age/drain witnesses with secure successors.                                                                                                                                                                                                 |
| H6.5–H7.5 | G7: scoped issuance outage, through fresh expiry tests, then recovery.                                                                                                                                                                                                                                       |
| H7.5–H9   | G8–G9: dual trust, canary, rollback, signer cutoff, old-leaf hold, retirement and final capture. Reserve at least the last 14 minutes of this window for inventory, retirement/convergence, fresh positive/negative postchecks and capture reconciliation; this is a minimum reserve, not a proven duration. |
| H9–H12    | G10 only: test traffic off; scoped teardown, interruption recovery if needed, absence and residual cost.                                                                                                                                                                                                     |

Any observed violation is **FAIL**; missing, ambiguous, incomplete or
unbounded evidence or missed fit is **INCONCLUSIVE**, never a pass. Stop
testing immediately on either, mark remaining gates UNRUN and enter G10.
No repeat to obtain a result, no fallback to a weaker control. Deliberately
denied calls, bounded renewal polling and recovery checkpoints predeclared
as part of a gate are not repeat trials. If safe cleanup is interrupted,
resume only that exact cleanup; never resume testing.

## 3. Live gates

**G1 — readiness and fail-closed startup.** Verify capacity, exact deployed
versions, owner inventory and effective configuration. Demonstrate authorized
CSR, SDS and workload/control-plane trust bootstrap with correct identity,
chain, validity and EKUs. Verify startup and readiness block traffic for
staging-only CNI/interception, injection or agent failure, then recover under
STRICT. Keep the real Gateway AuthClient, 2 s deadline and retries disabled;
do not loosen the app’s current startup guards. If the reviewed staging
adapter/listener mode is missing, stop. Any local plaintext is confined to
the intentional pod-local app/sidecar hop; it does not prove inter-pod TLS.

**G2 — policy and measurement controls.** Inspect effective Auth destination
listener, sidecar match/route, CNI redirection, trust/authorization, additive
policies and absence of competing permissive/plaintext routes. Allow only
the exact Gateway principal to Auth’s verified port and listed HTTP/2 POST
paths. Deny wrong service account, other namespace, disallowed method/path,
direct Pod-IP/Service plaintext and alternate ingress before the Auth
application. No wildcard, broad probe exception or identity-header trust;
positive readiness probes must have separate reviewed scope. Confirm one
valid mutual handshake and authorized read-only request. Run and record the
positive acquisition controls in §4 before relying on any timed evidence.

**G3 — ten exact RPCs.** For each row exercise the real Gateway path with a
valid test fixture, the same path from a wrong principal (mesh denial), and
the row’s distinct application rejection/limiting controls using the allowed
peer. Record match and enforcement layer as well as gRPC status, without
logging inputs. Also deny `Register`, `ListDevices`, `RevokeDevice` and all
other unlisted paths. Application auth is never replaced by workload identity.

| Exact HTTP/2 POST path                           | Application boundary and expected evidence                                                                                                                                    |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/atlas.auth.v1.AuthService/Login`               | No bearer; validates password and device proof, throttles login before issuing refresh session; invalid credentials/proof rejected.                                           |
| `/atlas.auth.v1.AuthService/Logout`              | No bearer; revokes using refresh credential; failed revocation is an error, not success.                                                                                      |
| `/atlas.auth.v1.AuthService/Refresh`             | No bearer; validates session and rotates refresh token; invalid or replayed refresh rejected.                                                                                 |
| `/atlas.auth.v1.AuthService/ExchangeToken`       | No bearer; refresh credential and device binding, valid session/tenant membership and allowed audience required; reject invalid session/device/audience or non-member tenant. |
| `/atlas.auth.v1.AuthService/ExchangeFlagsToken`  | No bearer; read-only refresh/session, tenant and device binding; feature-flag audience only. Reject invalid session/device/tenant or wrong audience.                          |
| `/atlas.auth.v1.AuthService/MintMembershipToken` | No bearer; refresh credential and device binding, membership-token constraints; reject invalid session/device or out-of-scope use.                                            |
| `/atlas.auth.v1.AuthService/GetJwks`             | No bearer; public signing keys only, with reviewed response size/rate bounds. No private material.                                                                            |
| `/atlas.auth.v1.AuthService/GetMe`               | Bearer; validate token identity and tenant membership. Reject invalid/expired token or non-member tenant.                                                                     |
| `/atlas.auth.v1.AuthService/ListMyMemberships`   | Bearer; membership-scoped identity, count cap and tenant summaries. Reject invalid token, unavailable or over-limit membership data.                                          |
| `/atlas.auth.v1.AuthService/GetPermissions`      | Bearer; resolve permissions for verified identity’s tenant membership; reject invalid token or absent membership.                                                             |

Also exercise missing bearer on bearer-required methods, wrong issuer,
signature/algorithm, exact audience (`auth-service` for Auth per D150),
expiry, wrong user or tenant and malformed input. Observe deadline on real
client; no blind retry or duplicated mutation. Verify JWT/JWKS user trust
separately from workload CA trust.

**G4 — short-leaf renewal.** Use reviewed staging-only short TTL and renewal
margin; the historical 600 s workload TTL is a candidate, not evidence of
effective lifetime or control-plane TTL. For both sides record actual issuer,
identity, leaf ID, `NotBefore`, `NotAfter`, issuance and adoption; distinguish
issued from adopted and adopted from negotiated. Observe renewal before
expiry, unchanged expected identities and full mTLS with both renewed leaves
after adoption. Observe expiry/renewal, enrollment failure, TLS errors and
denied/missing-policy signal delivery to the named operator; no secrets.

**G5 — real Gateway cooperative witness.** On a joined physical HTTP/2 mTLS
connection, observe authorized `GetJwks`, Auth age event, drain notice and
both terminal states. A cooperative early close is acceptable within the
bound without claiming Auth initiated it; it does not replace the held
witness. Schedule the selected old-connection observation so that both
new leaves are adopted by the time of its successor handshake; if alignment
is not observed, it is inconclusive. The next authorized JWKS call must
succeed on a distinct physical connection whose verified, non-resumed
handshake began after both SDS adoptions and actually negotiated the two
renewed leaf IDs. Record reconnect latency/errors separately; never reuse
the retired socket or infer identity from issuer, client object or later success.

**G6 — non-cooperative held witness.** A separate controlled read-only
client uses the same verified Gateway workload identity, Auth policy,
listener and inter-sidecar mTLS path without broadening the RPC allowlist.
On one joined connection complete an authorized bootstrap stream and keep a
known subsequent stream active at the age event and initial GOAWAY. The
client must not voluntarily close or cancel it to satisfy drain. Record the
effective initial/final GOAWAY ordering and typed error/Last-Stream-ID on the
same HTTP/2 session, the highest stream Auth could have processed, active
stream termination and Auth-owned transport close (typed local origin and
correlated wire order; both terminal states). Require a final `NO_ERROR`
GOAWAY with Last-Stream-ID equal to that known boundary and no higher stream
accepted; apply the RFC 9113 §6.8 protocol boundary, not a supposed reset or
rejection inferred from silence/EOF. Verify the next authorized request on a
distinct fully verified mTLS connection. This witness does not represent
production client behavior. Do not claim final GOAWAY from first FIN.

**G7 — expiry/outage/recovery.** Suspend only the staging issuer and record
cutoff, actual last issuance, affected validity bounds and the expected
renewal failure/alert. Observe existing valid identities separately from new
enrollment: a valid established connection is not new-handshake evidence.
After actual expiry (accounting for skew), force fresh non-resumed
handshakes using the expired credentials and separately require new enrollment
to fail while issuer is unavailable; confirm each rejection at its boundary,
not merely total outage. Track existing valid traffic, age out and verify
closure of affected old connections without serving with expired identity
or bypassing STRICT. Restore only the same scoped issuer, verify fresh
issuance and adoption on both sides, then fresh verified mTLS plus authorized
RPC and recheck negatives. No validity extension or plaintext fallback.

**G8 — dual-root rotation, rollback and retirement.**

1. Inventory workload and control-plane certificates/trust consumers. Publish
   approved A+B roots; require verified convergence on every applicable
   agent, proxy, istiod/control-plane endpoint and client, not merely xDS
   publish success. Canary B issuance and adoption, then do fresh full
   handshakes and authorized traffic before switching remaining endpoints.
2. Exercise rollback while both roots remain trusted: return the canary to
   approved A, confirm issuance/handshake and drain old connections, then
   return to B and reconfirm convergence/authorized positives and STRICT/
   authorization negatives. Keep the secure rollback config and verify its
   owners. After retirement, secure rollback can only restore A+B first and
   confirm convergence before a signer change, and only if A remains approved
   and uncompromised. A compromise requires isolation, not normal overlap.
3. Confirm A signer cutoff (including all old workload and control-plane
   issuance paths). For each producer/leaf cohort record actual last issuance,
   actual latest `NotAfter`, effective maximum old lifetime, clock bounds and
   evidence completeness. Rollback issuance counts; any subsequent old
   issuance invalidates the cutoff. Compute the latest conservative old
   validity deadline covering **all** leaves (including old istiod/control-plane
   leaves), at least the greater of observed maximum old `NotAfter` and
   latest possible cutoff plus maximum verified old lifetime and issuance
   guard (at least 10 s). Add measured conservative drain (reserve 150 s
   unless a tighter reviewed bound accounts for each affected connection
   class) and declared clock skew (at least 5 s; larger if warranted).
   Unbounded old lifetime, inventory, drain or skew is not a fit.
4. Anchor the resulting hold at verified cutoff to UTC and bounded
   producer-local monotonic time. Require **both** the conservative UTC
   deadline and its full elapsed monotonic duration, with no clock
   discontinuity, and verify stale connections gone before removing A.
   Include actual last issuance/NotAfter and the resulting deadline in the
   H7.5–H9 budget; never replace control-plane validity with the workload TTL.
   Verify at cutoff and before retirement that remaining hold, convergence,
   negative/positive postchecks, final acquisition and separately reserved
   cleanup fit. Otherwise abort immediately, not after a shortened wait.
5. Remove A from the staging trust distribution and verify B-only
   convergence, B fresh handshakes and authorized RPCs. Test old-root
   rejection **independently of expiry** using a reviewed isolated verifier
   on the same trust inputs and a still-valid matched A fixture barred from
   workload deployment. Show the same fixture verified with A+B, now fails
   specifically on trust with B-only, and a matched B fixture passes.
   Verify identity, validity and settings are otherwise unchanged. No
   extending a workload leaf, exporting keys or treating an expired-certificate
   rejection as root removal. The isolated fixture does not replace live B
   and per-consumer convergence evidence.

## 4. Acquisition and verdict contract (G2, G4–G9)

- Before the timed cases, positively prove each typed field and active source
  with a known fresh handshake, request and close on the actual listener and
  cluster, a controlled typed GOAWAY/stream event, and known certificate
  issuance/adoption. Verify schema, cardinality, IDs, port/role, sequence,
  units and clock continuity; distinguish absent, malformed, unbound and
  clock-invalid records. Verify capture start/end, direction, parsed counts,
  loss/drop/malformed counters and expected packet controls on the exact
  scope. No unknown drops or unmatched lifecycle events. Scope names and
  aggregate counters may corroborate, not establish age or close.
- Join by role, process epoch, proxy connection and stream IDs, TCP tuple
  and SYN incarnation (including sequence), then same-session TLS metadata
  and request status. Correlate both endpoint states and metadata-only wire
  SYN/FIN/RST direction/order. Typed send/receive events must map to the
  inter-sidecar session, not merely a local h2c hop, receiver hook, log line
  or adjacent connection. Bind verified peer identities, full/non-resumed
  handshake and **actual negotiated** leaves to that join; SDS snapshot alone
  is not a handshake.
- Prefer producer-local monotonic structured events at the active listener
  and receiver to avoid polling/process scheduling in the timing interval.
  Record clock domain and epoch, bracket wall-to-monotonic references, and
  propagate outward-rounded error intervals for resolution, offset, drift
  and capture alignment. Prove these bounds at start/end and across the
  observation; do not subtract different hosts’ raw clocks. Keep the historical
  ≤10 ms reference brackets and wall/monotonic elapsed disagreement, ≤500 ms
  full sample bracket and cadence where sampling is used, age observation
  tolerance ±1 s, and at most 2 ms total wire comparison allowance where
  demonstrated. A direct event can avoid sampling uncertainty but cannot
  relax any bound; if the exact topology cannot achieve attribution/precision,
  stop. Do not assign the historical bounds to an uncalibrated cross-node tap.
- Verify the effective Auth inbound mTLS HCM separately configures 120 s
  maximum age and ≤30 s drain, including active-stream cap and delayed close.
  The historical 120 s age / 20 s grace / 5 s stream cap / 1 s delayed close
  is a candidate, not proof. Require the full detected age interval within
  SYN +119–121 s for each aged witness. For both independent limits use the
  earliest plausible start (age event or SYN) and latest plausible physical
  terminal state at both endpoints: age-to-close ≤30 s and SYN-to-close
  ≤150 s. The tolerance never adds to either deadline. A definite overrun
  is FAIL; an interval straddling a threshold is INCONCLUSIVE. Continue
  to enforce exact RPC authorization and STRICT through every phase.
- **G9 final capture:** stop new probes, flush/reconcile producer and
  metadata-only wire capture with start/end coverage, integrity controls,
  parse counts, loss accounting and exact joins for every credited gate.
  Unaccounted loss invalidates affected verdicts; retain unrelated verified
  observations as such, not as an overall pass. Raw logs, configs, captures,
  tokens, private material and payloads do not go to Git or the report.

## 5. G10 — teardown and interruption recovery

1. Declare stop time/reason, stop trial test traffic and writers; checkpoint
   fixed H0/H9/H12, cost and last confirmed inventory operations outside the
   cluster in approved private storage. Before deleting workloads or the
   cluster, stop and flush capture and export the available redacted typed
   producer records, metadata-only wire observations, and loss/coverage
   counts to that storage, including on abort when G9 is UNRUN. Index each
   exported artifact with its checksum, source, trial and capture interval;
   record missing or incomplete evidence without passing G9 or resuming
   testing. End export before H12 minus the conservative remaining deletion
   and absence-verification time, and only while projected gross including
   evidence work and cleanup stays below ₫135,000. If either margin cannot
   be bounded or no longer fits, skip remaining export, record the gaps and
   start exact-scope deletion immediately. Never export credentials, private
   material, payloads or raw logs. The backup can continue this same ledger;
   a pending delete is not absence.
2. Remove only trial workloads, policies, fixtures, cert-manager/istio-csr
   and disposable CA/root/key objects. Verify no trial issuer/trust endpoint
   remains active. Remove the exact ticket-owned pool/cluster and reconcile
   generated instances, disks and attachments, then its NAT gateway,
   external IP and any dedicated network objects, in dependency order.
   Revoke only staging-scoped temporary access through its authorized owner.
   No shared resource, identity, project service or baseline state changes.
3. After interruption, primary or backup resumes cleanup only from private
   checkpoint: verify project, trial ID, resource ownership, operation IDs,
   known child/parent relationships and remaining exposure before deleting.
   For each ledger object and generated child use exact get plus narrow
   trial-scope reconciliation to establish absence; 403, missing ledger,
   unresolved operation or incomplete inventory is **unknown**, not absent.
4. By H12 record exact verified absence or declare G10 incomplete and notify
   D151 owner immediately. Keep tracking residual fixed/metered exposure,
   reconcile final billing when available, and continue only authorized
   scoped cleanup, not testing. Record interruptions and any interval after
   H12; never claim deletion or a cap result on a delayed meter.

## 6. Atlas trial report template — no results in this PR

- Record exact reviewed procedure/app/instrumentation revisions and pins,
  approvals, topology, owners, H0/stop/absence UTC and monotonic anchors.
- For G1–G10 and each G3 row record PASS/FAIL/INCONCLUSIVE/UNRUN,
  timestamps, evidence IDs, uncertainty limits and abort/cleanup disposition.
  Include leaf validity/issuance/adoption and negotiated IDs for both peers,
  endpoint/stream/clock joins for both drain witnesses, outage/recovery and
  root-consumer convergence/rollback/negative controls, and loss totals.
- Preserve only the approved redacted typed evidence in access-controlled
  storage: pseudonymous IDs, intervals, statuses and exact evidence index.
  Name custodian, retention/deletion date and access limits before H0. Keep
  private inventory separate; remove transient raw material through scoped
  cleanup. No credentials, private keys, JWTs, cert blobs, private CA data,
  payloads or sensitive config in the report.
- Include one Mermaid diagram of the **observed** topology and trust path
  (app-local hops vs inter-sidecar mTLS, enrollment/xDS/SDS/root consumers),
  clearly marking unrun or unverified paths. Report projected vs observed
  gross, net only when verified, usage/SKU inputs, residual resource-hours,
  observed absence, and any outstanding cost reconciliation.
