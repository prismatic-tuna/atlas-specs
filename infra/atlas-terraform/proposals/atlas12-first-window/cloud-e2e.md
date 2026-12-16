# ATLAS-12 managed-cloud E2E: runner contract and rehearsal

**Managed-cloud E2E: NOT RUN.** This review adds a credential-free rehearsal
to the existing hosted check. It ties the intended target and four workloads
to an exact review record and inventories all ten Gateway→Auth RPCs. It does
not create a runnable cloud job, install a collector, or authenticate a live
approval. The first new protected capability must be a fixture-only bootstrap
and retirement pair; the standing plan, rollout and smoke paths are not
alternate executors.

## One runner, separate approvals

```mermaid
flowchart LR
  subgraph offline["Implemented: credential-free pull-request CI"]
    C["Pinned source · gateway RPC inventory · proto · policy"]
    R["Exact-binding rehearsal · synthetic mismatch refusals"]
    L["Hosted log · REHEARSAL PASS / CLOUD NOT RUN"]
    C --> R --> L
  end
  subgraph live["Blocked / NOT RUN: isolated managed-cloud lane"]
    A["Independent protected approvals · reviewed plan/actions · time and exposure bounds"]
    B["Project bootstrap · controlled parent → immutable project number"]
    I["Named two-node GKE fixture · admitted revisions and inventory"]
    T["Private synthetic caller · browser-equivalent envelope and DPoP"]
    G["Real Gateway startup and HTTP · crypto, login, session, account, logout"]
    GE["Deployed Gateway Envoy · Gateway KSA and SPIFFE"]
    AE["Deployed Auth Envoy · Auth KSA · STRICT and exact POST allowlist"]
    S["Real Auth Kestrel · loopback HTTP/2"]
    K["Disposable DevOps CAS · issuer, approved root and separate trust stages"]
    D["Dedicated Mongo · registry, accounts/devices, assignments and families"]
    E["Dedicated Redis · scoped sessions"]
    O["Attempt-scoped redacted observations · result/denial and mesh evidence"]
    Z["Separate authorized retirement · scoped absence · dated invoice reconciliation"]
    A --> B --> I --> T
    I --> O
    T <-->|"private HTTP and real HTTP result"| G
    G <-->|"local application leg"| GE
    GE <-->|"cross-node mTLS"| AE
    AE <-->|"allowed h2c and Auth status"| S
    K -.->|"verified issuance/binding"| GE
    K -.->|"verified issuance/binding"| AE
    S <-->|"app TLS"| D
    G <-->|"app TLS"| E
    AE -->|"allow / authorization denial / TLS refusal"| O
    G -->|"redacted app status"| O
    S -->|"scoped app outcome"| O
    B -->|"partial setup inventory"| Z
    O --> Z
  end
  R -.->|"review contract only · no execution edge"| A
```

The review assumes one disposable Singapore zonal Standard GKE cluster with
two fixed private nodes (no shared Atlas workloads), and four single-replica
roles. The broader suite's separate test-trust stage is not provisioned as
part of the first window. [Adopted scope and gates](drive://captain-atlas-squad/plans/atlas-12-full-acceptance.md)
remain distinct from the older [shared-pool proposal](decision.md).
The [review-only Terraform module](fixture/README.md) defines that isolated
capacity and DevOps trust; it does not bootstrap a project or enable the
live lane.

### Bind before testing

1. **Bootstrap:** the future protected bootstrap decision binds the source,
   disposable ID, controlled parent, approved actions, expiry and stop
   obligation. Reconcile the returned project number to parent/audit evidence
   before authorizing any project-bound writer. Refuse standing targets and
   ambiguous partial creation; there is no name-only recovery.
2. **Admit:** record exact immutable project number and canonical GKE target,
   a cluster-instance identity observation and namespace UID. Bind the
   reviewed plan and effective policy revision, approved CAS pool/trust anchor,
   checked-out source, and each admitted Pod UID, KSA, revision and image
   digest. A live projector must derive the revision from actual admitted
   configuration and all container IDs (including sidecars/init), prove true
   per-node fit, and confirm the Gateway/Auth nodes differ. A cluster UID
   field in the rehearsal is a sentinel, not a claim about the format or
   support of a GKE API field.
3. **Exercise:** bind the test cases below to that immutable observation and
   a single attempt. Recheck target and revisions through the test, not just
   at preflight. Release no traffic on a stale, missing or mismatched
   observation. The [rehearsal](cloud_e2e.py) tests equality, required
   fields/scope and expiry on repository-owned synthetic inputs; it does not
   authenticate or collect them, enforce authorizations, or atomically bind
   the observed scope to a future write.
4. **Retire:** stop new traffic on ambiguity, failed setup, stale revisions,
   unexpected inventory/evidence loss, exposure cutoff, or if the cleanup
   reserve is at risk. Reconcile only approved, exact owned identities and
   retain the redacted evidence index outside the disposable boundary. No
   automatic retry, extension, broader delete or promotion between windows.

## Scenario and evidence index

All live rows are **NOT RUN**. Existing tests and evidence sources can supply
assertions or data projections, not a live attestation:

| Case                     | Real managed-cloud result required                                                                                                                                                                                                                                                              | Reuse / exact missing join                                                                                                                                                                                                                                                                                                                                                                             |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ENTRY-01`               | Actual Gateway process through an approved private caller: health, GraphQL health, public crypto key, device-bound encrypted login, restore, account and logout. Separate expected HTTP allow/deny (missing proof, wrong device, wrong tenant, expired/revoked family) from dependency failure. | Fastify/real Auth harnesses cover portions; no approved fixture Gateway entry, image or device/stores wiring. `main.ts` binds all interfaces, and `AuthClient` refuses production h2c even on loopback. A production-mode render cannot just set the standing loopback address. Decide and review fixture-specific process/transport configuration rather than weakening production credential checks. |
| `G1-01/02`               | Join both admitted Pod/KSA/SPIFFE and window observations to CAS pool/issuer, actual leaf/chain fingerprints, validity and KU/EKU; independently verify trust.                                                                                                                                  | [G1 verifier](../../../gke/g1-certificate/README.md) proves the chain projection on a synthetic Envoy only. It doesn't supply the target-to-issuer or request-to-leaf provenance; DevOps CAS has no retained per-leaf issuance record. A supported attempt-scoped provenance source is required.                                                                                                       |
| `G2-ALLOW`, `G2-DENY-*`  | Correlated allow and mTLS handshake, wrong principal, plaintext and unlisted RPC denial with attributable enforcement layer; no standing probes.                                                                                                                                                | [Standing policy](../../../gke/apps/mesh-policy.yaml) provides the exact ten paths, and offline xDS tests cover a listener. [Standing smoke](../../../gke/verify.sh) hardcodes the `atlas` scope, creates probes and sweeps old ones; it cannot be retargeted safely via context alone. No fixture-bound collector or isolated negative-source admission yet.                                          |
| `RPC-01`–`RPC-10`        | `Login`, `Logout`, `Refresh`, `ExchangeToken`, `ExchangeFlagsToken`, `MintMembershipToken`, `GetJwks`, `GetMe`, `ListMyMemberships`, `GetPermissions`. Pair every app result with an independent mesh decision (`E-RPC-nn` and `E-MESH-nn`), including token/device/tenant boundary assertions. | Reuse the [ten known result assertions](../../../../apps/api-gateway/docs/g3-auth-rpc-coverage.md); several RPCs are client-level (not one public Gateway HTTP route each). The cloud runner must distinguish HTTP-entry from in-mesh client cases. No approved case runner or per-case collector today.                                                                                               |
| `STORE-01`, `CONTROL-01` | Scoped tested subject account/device/family/session and tenant assignment; exact retirement or revocation disposition and a separate unchanged control before store teardown.                                                                                                                   | Existing Mongo/Redis runner witnesses are not deployed stores. `DevSeed` doesn't create Mongo tenant registry rows; no private fixture-only store TLS, keys, typed seed/retire adapter or test payload staging approved. Optional Flags/Tenant Settings HTTP routes require other service dependencies and are outside the adopted Gateway→Auth four-role slice.                                       |
| `G4`, `G5`, `G6`         | Successor leaves used on fresh full mTLS and RPC, held connection across natural renewal, age-attributed close and secure successor after drain, with matched cohort and time limits.                                                                                                           | Existing [evidence conformance](../../../../scripts/g4-g6-offline/README.md) doesn't create admissible target events; separate window and supported clocks, event/join/loss and observation contract are missing.                                                                                                                                                                                      |
| `G7`, `G8`, `G9`         | Isolated expiry/no fallback/recovery; exact dual-trust canary and rollback; signer cutoff, old leaf retirement and final trust set.                                                                                                                                                             | [Separate trust plan](drive://captain-atlas-squad/plans/atlas-g7-g9-isolated-acceptance.md) is not an executor. No first-window approval implies permission for these transitions.                                                                                                                                                                                                                     |
| `G10`                    | Reconcile logical state, all owned in-project and external assets, standing preservation, retained evidence, scoped absence and dated invoices.                                                                                                                                                 | [Retirement rehearsal](check-project-retirement.py) classifies synthetic receipts; it grants no retirement authority and does not verify actual records.                                                                                                                                                                                                                                               |

Evidence should contain only case IDs, pseudonymous workload/subject
references, authenticated projected provenance/observations in approved
custody, approved digests and revision matches, status/reason, time, a bounded
correlation reference and coverage/loss/clock uncertainty. Keep credentials,
plan contents, raw payloads, keys, leaf/chain bytes and bearer/session
material out of source, logs and artifacts. Missing or weakly correlated
observations are inconclusive, not pass.

## Partial setup and smallest safe unblocker

- A bootstrap timeout may leave the project or partial GKE/node-pool assets.
  Keep the approved ID/parent, server-operation result and verified project
  number where available. Correlate parent and audit records; inventory
  service-owned resources and generated Kubernetes descendants while
  observable, including VM/disk, network, CA, registry, credential/log
  destinations, finalizers and logical stores. If inventory/ownership is
  unknown, halt and record **unmeasured** rather than broaden scope.
- Keep **shutdown observed**, **scoped absence verified**, and **charges
  reconciled as of date** separate. A successful shutdown request or denied
  read is not absence. Require retained direct-parent visibility with
  deleted projects included and a visible control, no unaccounted move or
  restore, service/external asset release evidence, and dated invoice/export
  reconciliation. An operator check does not satisfy independent verification.
  See [retirement evidence details](drive://captain-atlas-squad/reports/ATLA-55-retirement.md).
- **Blocking dependency:** neither `fixture-create` nor `fixture-retire` in
  [the current workflow](../../../../.github/workflows/gke-deploy.yml) has a
  protected writer or trusted verifier. Preflight always refuses before
  credentials, and the distinct protected jobs would refuse even if reached.
  The standing workflow rejects deletion and touches standing workloads.
  The smallest safe next implementation is a fixture-only protected **pair**:
  independently approved bootstrap/retirement bound to exact source, plan,
  actions, observed immutable target, inventory, expiry and an enforceable
  exposure/cleanup bound, plus a supported authoritative observer. Prove
  partial-setup retirement before admitting create. Do not enable a cloud
  dispatch to obtain the missing evidence.

Hosted verification is the existing `Terraform validate / validate` job. It
runs the rehearsal as part of `check-review.py` and keeps the existing refusal,
lifecycle and retirement checks. A green receipt proves the offline review
path, not any managed-cloud test or deployment gate.
