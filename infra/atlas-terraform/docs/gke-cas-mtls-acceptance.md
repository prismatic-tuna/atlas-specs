# Standing GKE/CAS gateway-to-auth mTLS acceptance procedure

**Acceptance criteria only; all gates are UNRUN.** This procedure describes the
standing, private zonal GKE Standard cluster in `asia-southeast1-a`, using Istio
sidecars and CNI, cert-manager/istio-csr, and the Google CAS `atlas-mesh` pool.
It is not evidence that a deployment exists, works, or has been approved.
Workloads use 24-hour leaves and SPIFFE workload identities. The intended and
configured interim application mode is internal-only Development with
synthetic data; this is not a claim about a live deployment. It is not
production and must not be represented as production-ready.

This document replaces the one-off trial framing in
[ATLAS-215](atlas-215-staging-procedure.md) for the standing cluster. ATLAS-215
remains historical gate-index material only; its 12-hour trial deadline,
mandatory cluster teardown, trial budget ceiling, and disposable-cluster
assumptions do not apply to this standing procedure. Do not treat historical
trial measurements or status as evidence here.

## Architecture and traffic boundary

```mermaid
flowchart LR
  subgraph G["Gateway workload"]
    GA["api-gateway app"] -->|"loopback plaintext: 127.0.0.1:5001"| GS["gateway sidecar"]
  end
  GS -->|"mesh mTLS; SPIFFE workload identity"| AS["Auth sidecar"]
  subgraph A["Auth workload"]
    AS -->|"loopback plaintext: 127.0.0.1:5001"| AA["auth-service app"]
  end
  subgraph I["Separate certificate issuance and mesh trust"]
    CM["cert-manager + istio-csr"] -->|"issuer request"| CAS[("Google CAS pool atlas-mesh")]
    CAS -->|"signed workload certificate"| CM
    CM -. "certificate delivery / trust setup" .-> GS
    CM -. "certificate delivery / trust setup" .-> AS
  end
```

The two app-to-local-sidecar hops are loopback plaintext. The boundary between
the Gateway and Auth sidecars is mesh mTLS; authorization is evaluated against
workload identity and the allowed RPC paths. CAS issuance is a separate control
path, not application traffic. No portal or public endpoint is in scope.

The checked-in GKE Terraform defines a private-node cluster and CAS pool/CA
constraints. It does not install or prove the Kubernetes mesh, workload
policies, application RPC behavior, or runtime certificate renewal. The
repository's mTLS spec and code describe intended application behavior, not
runtime acceptance. PR #1 validation and PR #2 dependency pin are change
history, not live acceptance evidence.

## 1. Preconditions, scope, and authority

Before any test traffic, the accountable owner must explicitly approve the
specific acceptance window, scope, operators, evidence custodian, and expected
cost. The monthly budget and PKI owner are currently unset: this procedure
cannot authorize work until named owners resolve them. Only the designated
owner may bootstrap the standing cluster/mesh, approve the plan or certificate
authority actions, and authorize changes. A reviewed Terraform plan's exact
change list is required before any apply; a merged PR is not apply approval.
The previous deploy attempt failed Google authentication during plan and did
not apply. Treat state as unknown until an owner-authorized inventory and
reviewed plan establish otherwise.

Preflight approval record must identify:

- Named cluster, application, PKI, security, and cost owners; named on-call
  operator and backup; approval channel and escalation contacts.
- Approved test window, synthetic test identities/data, fixed test workload
  map and exact RPC allowlist revision, evidence location/custodian/retention.
- Current cluster/mesh/application revisions, Terraform plan change list,
  version and artifact digest inventory, and expected monthly and test-window
  costs. Do not claim current spend without dated billing evidence.
- Abort authority, safe stop criteria, and an owner-approved recovery/rollback
  decision path. Do not use this procedure to authorize a production change.

Acceptance assumes only the private zonal GKE Standard cluster in
`asia-southeast1-a`; Istio sidecars/CNI; cert-manager and istio-csr backed by
Google CAS pool `atlas-mesh`; workload certificates with 24-hour validity;
SPIFFE identities bound to the intended workload and service account. Confirm
the actual configuration before testing; do not silently substitute topology,
issuer, trust domain, versions, or policy.

## 2. Safety and evidence rules

Use synthetic, non-sensitive identities and data only. Evidence must be
redacted and limited to timestamps, pseudonymous workload/connection IDs,
certificate metadata (issuer, SAN, serial fingerprint, validity, key usage,
EKU), policy revision, RPC result/status, and coverage/loss counts. Never
export private keys, bearer tokens, certificate blobs, payloads, raw secrets,
or unredacted logs.

For outage, rollover, and negative cases, this procedure specifies expected
behavior and acceptable evidence only. It is not an operational recipe for
disrupting an issuer, bypassing controls, or attacking the cluster. The
designated owner/operator must choose an approved safe test method in a
separate change or runbook. Stop on unexpected reachability, plaintext
acceptance, identity ambiguity, unexpected issuer/trust change, evidence
exposure, unbounded resource/cost impact, or inability to restore the approved
state. Preserve evidence and escalate; do not improvise a bypass or cleanup.

Each gate is recorded PASS, FAIL, INCONCLUSIVE, or UNRUN, with revision,
timestamp, evidence IDs, observed result, uncertainty, approver, and disposition.
Missing or ambiguous evidence is not PASS. Only the named owner can approve
gate acceptance or authorize a change to the baseline.

The [synthetic GetMe evidence procedure](gke-getme-evidence.md) covers one
owner-operated positive control only. It does not satisfy the full G2 or G3
gate.

## 3. Gate/evidence matrix

| Evidence / gate            | Observed outcome from smoke run 48967728834                                                                                                                       | Gap / acceptance status                                                                                                                              |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Run provenance             | `GKE deploy` succeeded at source `00833d27ac823e27df1e4721fe74294808c6d473` (plan and deploy jobs succeeded).                                                     | One run/revision only; not full acceptance.                                                                                                          |
| CAS issuance readiness     | Issuer Ready; all mesh CertificateRequests referenced the CAS issuer.                                                                                             | Does not establish every G1 certificate-property and workload-binding criterion.                                                                     |
| Gateway identity           | Ready gateway sidecar certificate carried the expected Gateway SPIFFE identity.                                                                                   | No peer-certificate, leaf-metadata, or per-connection handshake witness.                                                                             |
| Positive service call      | Gateway-to-Auth `GetJwks` succeeded over mTLS.                                                                                                                    | Does not establish the full RPC allowlist or G3.                                                                                                     |
| Selected negative outcomes | Unlisted RPC and wrong workload identity were denied by mesh policy; outside-mesh plaintext was rejected. Missing-JWT `GetMe` was rejected by AuthService itself. | These are bounded smoke samples, not broad policy/JWT suites.                                                                                        |
| Full acceptance            | No G1–G10 procedure gates were run.                                                                                                                               | **All G1–G10 remain UNRUN.** Renewal, aging, outage recovery, trust transition, fixture/resource preservation, and cost evidence remain outstanding. |

| Gate  | Acceptance question                                                                                                                                                                    | Required synthetic evidence                                                                                                                                                                                        | Stop / owner boundary                                                                                                                                                                            |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| G1    | Do intended workloads start with bound SPIFFE identities and receive leaves exclusively through approved CAS issuance, with expected leaf properties?                                  | Workload/service-account binding; issuer/pool and request result; SPIFFE URI SAN; issuer, serial fingerprint, actual validity interval, key algorithm, key usage, client/server EKUs, validation outcome.          | Stop on unexpected identity, issuer, SAN, validity, or startup mode. Bootstrap and issuer approvals are owner-only.                                                                              |
| G2    | Is peer authentication STRICT and authorization default-deny, with expected absence of unintended access?                                                                              | Reviewed effective policy revision and authorized synthetic positive/negative outcomes showing only intended principal/destination/protocol is admitted; record denied unintended paths without bypass procedures. | Stop if unintended access succeeds or policy scope differs. Policy changes require reviewed approval.                                                                                            |
| G3    | Do all ten provisional allowlisted Gateway→Auth RPC paths produce expected positive results while application JWT, device-proof, and tenant controls remain enforced?                  | Per-RPC provisional-list revision and synthetic result/status; expected valid/invalid JWT, device-proof, and tenant decisions. No credentials or payloads in evidence.                                             | The final RPC allowlist is a separate production-readiness approval, not a prerequisite to this provisional acceptance. Unexpected authorization is immediate stop.                              |
| G4–G6 | Do both Gateway and Auth renew/adopt leaves, and do both connection cohorts age out within reviewed bounds and continue on secure successor connections?                               | For each peer record actual leaf validity interval, before/after fingerprints, renewal/adoption timestamps, cohort creation/retirement bounds, successor peer validation, and post-renewal synthetic call results. | No assumed renewal timing or CAS behavior. Bounds require review before testing. Missing peer evidence, expiry risk, or unbounded age is FAIL/INCONCLUSIVE; do not force disruption.             |
| G7    | In an approved safe issuer-outage evaluation, do new connections needing a fresh certificate fail closed, do connections after leaf expiry deny, and does service recover through CAS? | Expected denial/status outcomes, no fallback identity/issuer, synthetic status timeline, and subsequent approved-path issuance/recovery evidence with trust/policy fingerprints.                                   | Expected behavior and evidence only; no outage-injection instructions. Owner and PKI operator approve method and recovery plan. Abort on unsafe fallback or uncertain restoration.               |
| G8–G9 | Can a separately approved transition demonstrate dual trust, canary, rollback, signer cutoff, retirement, and verified final state?                                                    | Approved root fingerprints and trust revisions; canary metadata and expected validation outcomes; rollback evidence; signer-cutoff and old-leaf retirement evidence; final approved root set and evidence index.   | Expected behavior only; no operational rotation recipe. PKI owner approval is mandatory at each transition; stop for unexpected trust acceptance or inability to establish approved final state. |
| G10   | Are only test-only fixtures removed, the standing cluster and CA preserved, and residual test-window cost captured or explicitly pending?                                              | Reviewed fixture inventory/removal record; evidence fixture-only behavior is absent; owner-verified inventory of standing resources and CA; dated cost evidence or recorded reconciliation gap.                    | Do not tear down the standing cluster or CA. Any destructive scope requires separate owner approval.                                                                                             |

## 4. Test-window certificate lifetime proposal

The standing target is 24-hour workload leaves. A shorter lifetime for a
bounded test window is a separate proposal requiring explicit PKI/security and
cluster-owner approval, a reviewed change, compatibility and load analysis,
rollback criteria, and a window-specific evidence plan. Do not assume Google
CAS, cert-manager, or istio-csr will accept, issue, or renew a proposed lifetime
in a particular way. Confirm supported constraints from authoritative
configuration and observed owner-approved evidence before relying on it.

## 5. Production readiness (separate approval; not a numbered gate)

Acceptance gates do not grant production approval. A separate production
rollout approval, mesh-only application mode, final RPC allowlist approval,
operator runbook, named on-call coverage, and actionable alerts are mandatory
before production. Development with synthetic data is the intended/configured
interim posture, not a claim about a live deployment.

## 6. Exit and handoff

Close the approved test window by stopping test traffic, recording each
gate's disposition and evidence index, removing only enumerated test-only
fixtures, and verifying the standing cluster and CAS resources remain. Report
unresolved findings, owner decisions, cost evidence gaps, and follow-up
approvals. No teardown deadline or automatic cluster deletion is implied.

This document asserts no gate has passed, no live evidence exists, and no
current spend is known.

## Evidence addendum

The bounded smoke evidence recorded in
[the 2026-12-12 deployment report](gke-mtls-smoke-evidence-2026-12-12.md)
documents one successful deployment and `Verify mesh` job. It is not a change
to the gate status above: all G1–G10 remain UNRUN pending the evidence and
approvals each gate requires.

### Positive smoke flow

1. The successful workflow applied its approved plan, installed/upgraded the
   mesh, deployed workloads by digest, and ran `infra/gke/verify.sh` at the
   source revision cited in the smoke report.
2. The verifier checked CAS issuer readiness and that observed mesh
   CertificateRequests referenced the CAS issuer, then checked the Ready
   gateway sidecar certificate for its expected SPIFFE identity.
3. The gateway app made `GetJwks` through its loopback sidecar endpoint; the
   verifier reported success for the gateway-to-Auth RPC over mesh mTLS.
4. The verifier reached “All mesh checks passed.” This demonstrates only the
   bounded smoke checks and samples; it does not pass any G1–G10 gate.

```mermaid
sequenceDiagram
  participant W as GKE deploy workflow
  participant V as verify.sh
  participant C as CAS issuer
  participant G as Gateway app
  participant GS as Gateway sidecar
  participant AS as Auth sidecar
  participant A as Auth app
  W->>V: Run at cited source revision
  V->>C: Observe issuer readiness and request issuer references
  C-->>V: Ready / CAS issuer observed
  V->>GS: Check Ready Gateway sidecar identity
  GS-->>V: Expected Gateway SPIFFE identity observed
  G->>GS: GetJwks via loopback plaintext
  GS->>AS: GetJwks over mesh mTLS
  AS->>A: Forward via loopback plaintext
  A-->>AS: RPC response
  AS-->>GS: RPC response over mesh mTLS
  GS-->>G: RPC result
  V-->>W: Bounded smoke checks passed
```
