# Implementation map

Use the [sprint forecast](plan.md#sprint-forecast) to pick a goal. Each row below is a backlog item for `atlas-monorepo`. Follow the group links to the owning requirements. The last column names representative scenarios for the review demo. Run every affected scenario, including failures, before closing a change.

**How to read the map.** Start by proving what already works at one application revision. Keep passing behavior under regression tests and implement only the gaps. Target paths describe the eventual layout. Work in the current project roots until the migration stages. Lead roles are proposed. Item IDs are stable if work moves to a later sprint.

**Planning rule.** Each sprint inherits the stage prerequisites in the [delivery plan](plan.md#order-of-work). Within a sprint, items can start together unless a dependency says otherwise. Items marked *parallel* can move without blocking the sprint goal. A dependent item still needs their results. No live infrastructure work is included in a sprint commitment.

## S1 · Establish the baseline

**Goal** — A reviewer can tell what ran against a specific commit, what failed and what remains unknown. Entry requires review of the draft and selection of an application revision.

| Item and lead | Depends on | Scope and deliverable | Review evidence |
| --- | --- | --- | --- |
| B01 · Delivery | — | [Governance G-1–G-11 and review](openspec/specs/governance/spec.md) · Record the application SHA, hosted workflow URLs, required checks and accountable reviewers. | AC-GOV1-1, AC-GOV12-3. Distinguish missing protection from failed execution. |
| B02 · Contract owners | B01 | [RPC 230](openspec/specs/service-rpc/spec.md#rules-230) · Compare the [fixtures](contracts/README.md) with the application HTTP routes, protobuf descriptors and stored models. Inventory Ping callers. Triage [source findings](review/README.md#historical-findings) and assign the wire contract owner before accepting changes. | AC-230-1. Classify each difference as compatible, breaking or unresolved and identify affected consumers. |
| B03 · Quality | B01 | [Regression map](evidence.md) · Locate and run the 27 mapped cases. Recheck the eight partial mappings individually. | Attach a result per ID, including skipped and unrun cases. Show one stale write and one late tenant response. |
| B04 · Build | B01 | [Delivery 010](openspec/specs/delivery/spec.md#rules-010) · Exercise CI path filters on documentation, frontend and service changes and inspect the aggregate check. | AC-010-3, AC-010-4, EX-010-1. Show a valid skip, a failed job and a cancellation. |

### First planning meeting

- [ ] Select the application SHA for B01 and name the reviewer for each item. Record the last successful hosted run separately.
- [ ] Estimate B02–B04 against available capacity. Split B03 by domain if necessary, retaining one result per requirement. Prioritize identity and tenant isolation.
- [ ] At review, attach the inventory and assign each gap a follow-up item, owner and retest condition. An incomplete inventory carries forward. Even a complete inventory does not clear R0 while required checks are unresolved.

## S2 · Make contract checks reproducible

**Goal** — Replay the baseline on a clean hosted runner and decide whether R0 can close. Resolve application gaps in place before reorganizing directories.

| Item and lead | Depends on | Scope and deliverable | Review evidence |
| --- | --- | --- | --- |
| B05 · Delivery | B04 | [010](openspec/specs/delivery/spec.md#rules-010), [030](openspec/specs/delivery/spec.md#rules-030) · Correct uncovered jobs, required-check aggregation and dependency discovery. | EX-010-1, EX-030-1. A new nested project runs its checks and cancellation blocks promotion. |
| B06 · Build | B02 | [105](openspec/specs/frontend-workspace/spec.md#rules-105), [130](openspec/specs/frontend-workspace/spec.md#rules-130), [120](openspec/specs/shared-utilities/spec.md#rules-120) · Build portable utilities and install the same-commit tarball in a clean gateway consumer. | AC-130-1, AC-130-3, REQ-WIRE-004, AC-WIRE-PARTIAL, AC-WIRE-CONFIG. Reject reverse imports and check strict GraphQL errors. |
| B07 · Data | B02 | [135](openspec/specs/service-foundations/spec.md#rules-135) · Compare Memory with disposable Mongo, including activation, migration and write fencing. | AC-135-2, AC-DATA-ISOLATE, AC-DATA-FENCE, REQ-TENANT-001. Zero skipped provider cases. |
| B08 · Contract owners | B03, B05–B07 | [Governance](openspec/specs/governance/spec.md) · Retest gaps on one candidate SHA and reconcile interface changes, Ping usage and exceptions. | AC-GOV6-1, AC-GOV11-1. Record the R0 decision with evidence for all 27 cases. Unknown consumers and unexplained skips block exit. |

## S3 · Sign in and restore an account

**Goal** — A member can sign in, reload, inspect authorized account data and sign out with the reader intentionally absent. Begin after B08 clears R0.

| Item and lead | Depends on | Scope and deliverable | Review evidence |
| --- | --- | --- | --- |
| B09 · Identity | B08 | [210](openspec/specs/authentication/spec.md#rules-210), [230](openspec/specs/service-rpc/spec.md#rules-230) · Verify device binding, registration without grants, membership tokens and the dedicated flags exchange. | REQ-AUTH-001, AC-210-4, AC-230-2. Reject credential reuse and wrong audiences. |
| B10 · Gateway | B09 | [200](openspec/specs/api-gateway/spec.md#rules-200), [220](openspec/specs/api-gateway/spec.md#rules-220), [225](openspec/specs/secure-transport/spec.md#rules-225) · Wire encrypted login, store locks, proof consumption, restore, account lookup and logout. | AC-WIRE-HASH, AC-200-2, AC-220-3, AC-220-EMPTY. Verify the cookie and absence of tokens in browser data. |
| B11 · Portal | B10 | [160](openspec/specs/admin-portal/spec.md#rules-160), [RUN-2](openspec/specs/runtime-profiles/spec.md) · Restore before navigation and report the account profile's omitted services. | AC-RUN2-1, EX-160-1. An old expiry cannot clear a newer session. |
| B12 · UI, *parallel* | B06 | [110–117](openspec/specs/vue-foundations/spec.md) · Check library exports, theme, utilities, primitive, locale, composables, family boundaries and static components. | EX-110-1, REQ-UI-005, EX-116-1. Build a consumer using public entry points only. |

## S4 · Serve an admitted tenant

**Goal** — A shared synthetic tenant can load flags and configuration. Losing the reader fails integrated readiness while local health stays available.

| Item and lead | Depends on | Scope and deliverable | Review evidence |
| --- | --- | --- | --- |
| B13 · Reader | B07, B11 | [260–261](openspec/specs/feature-flags/spec.md), [262](openspec/specs/tenant-settings/spec.md#rules-262) · Bind the reader to the common platform data and plan. Verify roles, admission, flag precedence and projections. | REQ-FLAGS-001, EX-261-1, EX-262-1. Revoke membership during a valid token lifetime. |
| B14 · Gateway | B13 | [265](openspec/specs/api-gateway/spec.md#rules-265) · Connect dedicated token exchange, revision checks, config validators and published media. Obtain review of the public asset exception first. | AC-265-2, EX-265-1, REQ-TENANT-004. Deny a stale cache hit and an expired conditional request. |
| B15 · Platform | B14 | [RUN-1](openspec/specs/runtime-profiles/spec.md), [200](openspec/specs/api-gateway/spec.md#rules-200) · Verify both profiles and simulate reader and session-store outages. | AC-RUN1-1, AC-200-5. Record the R1 exit decision. The [RUN-3 proposal](openspec/changes/define-readiness-response/tasks.md) has separate tasks and requires acceptance before implementing its response shape. |
| B16 · UI, *parallel* | B12 | [118, 119, 154](openspec/specs/vue-access/spec.md), [140–141](openspec/specs/vue-actions/spec.md) · Exercise readiness, denial precedence, busy state and accessible actions. | REQ-UI-002, REQ-UI-003, REQ-UI-004. A rejected cycle never announces completion. |

## S5 · Switch tenants safely

**Goal** — A member can move A → B → A without an older response restoring stale routes, branding or flags.

| Item and lead | Depends on | Scope and deliverable | Review evidence |
| --- | --- | --- | --- |
| B17 · Portal | B15, B16 | [161](openspec/specs/admin-portal/spec.md#rules-161), [MIG-1–2](openspec/specs/governance/spec.md) · Inject routing at composition and guard every asynchronous commit by session generation and tenant epoch. | EX-161-1, AC-MIG1-1, AC-MIG2-1. Resolve the oldest response last and check the import graph. |
| B18 · Portal | B17 | [162–163](openspec/specs/admin-portal/spec.md#rules-162) · Scope validators, branding and visible-page polling to the verified owner. Review permission freshness and flag-only denial policy. | EX-162-1, AC-FLAG-AUTH, EX-163-1. Demonstrate logout during a switch and neutral recovery after an outage. |
| B19 · UI | B16 | [146–148, 150](openspec/specs/vue-overlays/spec.md), [149, 151–153](openspec/specs/vue-navigation/spec.md) · Integrate keyboard navigation, focus restoration and overlay dismissal. | EX-148-1, EX-149-1, EX-152-1, AC-161-5. Complete the switch with the keyboard. |

## S6 · Recover logout after restart

**Goal** — A removed session stays unusable across failure and recovery. Start after R1 and security approval of capacity, retention, keys and retry ownership. This work can overlap S5.

| Item and lead | Depends on | Scope and deliverable | Review evidence |
| --- | --- | --- | --- |
| B20 · Gateway | B15 | [REV-1](openspec/specs/api-gateway/spec.md#requirements) · Commit session deletion and protected revocation work atomically. | AC-REV1-1, REQ-AUTH-003. Saturation prevents a false success. |
| B21 · Identity | B20 | [REV-2](openspec/specs/api-gateway/spec.md#requirements), [230](openspec/specs/service-rpc/spec.md#rules-230) · Recover expired claims and reconcile concurrent refresh and revocation. | AC-REV2-1, EX-230-1. Restart during an outage and verify unrelated families survive. |
| B22 · UI, *parallel* | B16 | [142–145](openspec/specs/vue-forms/spec.md) · Validate text, choices, file boundaries and failed form submissions. | EX-142-1, EX-144-1, EX-145-1. Exercise disabled controls and exact upload limits. |

## S7 · Reconcile operator changes

**Goal** — An authorized operator can discover the outcome of a lost acknowledgement without repeating a write. Requires R1 and approved actor authority, receipt access and retention. Independent of logout recovery.

| Item and lead | Depends on | Scope and deliverable | Review evidence |
| --- | --- | --- | --- |
| B23 · Tenant operations | B15 | [263–264](openspec/specs/tenant-settings/spec.md#rules-263) · Fence media publication and settings replacement with expected versions, namespace permissions and atomic audit. | EX-263-2, REQ-TENANT-003, REQ-FLAGS-002. Failed audit rolls back media references. |
| B24 · Tenant operations | B23 | [OPS-1–2](openspec/specs/tenant-settings/spec.md#requirements) · Assign operation IDs before dispatch and reconcile receipts for the original authorized actor. | AC-OPS1-1, AC-OPS2-1. One committed outcome and no duplicate mutation. |
| B25 · UI, *parallel* | B22 | [155–156](openspec/specs/vue-builders/spec.md), [157–158](openspec/specs/vue-integration/spec.md), [170](openspec/specs/docs-portal/spec.md) · Test the plugin, schema and form builders, browser stories and documentation navigation before moving the workspace. | EX-155-1, REQ-UI-001, EX-158-1, REQ-DOCS-001. A clean consumer renders the public examples. |

## S8 · Isolate the frontend build

**Goal** — Move one build root while leaving API behavior unchanged. Begin only after R2, R3 and R4 exit and independent consumption is proven.

| Item and lead | Depends on | Scope and deliverable | Review evidence |
| --- | --- | --- | --- |
| B26 · Build | B18, B19, B21, B24, B25 | [100](openspec/specs/repository/spec.md), [105, 130](openspec/specs/frontend-workspace/spec.md) · Move the frontend workspace to `apps/atlas-monorepo/`. Update hooks, filters, lockfile and package consumers together. | EX-100-1, AC-105-1, AC-130-3. Compare portal and Storybook outputs and rehearse rollback before the next move. |

## S9 · Isolate services and images

**Goal** — Produce independent, reproducible service images with unchanged contracts.

| Item and lead | Depends on | Scope and deliverable | Review evidence |
| --- | --- | --- | --- |
| B27 · Services | B26 | [135](openspec/specs/service-foundations/spec.md), [230](openspec/specs/service-rpc/spec.md) · Move the .NET solution and versioned proto inputs under `apps/atlas-services/`. Verify transitional contract consumers. | AC-135-3, AC-230-1. Compare generated clients and provider results. Rehearse reversal before moving the gateway. |
| B28 · Build | B27 | [200](openspec/specs/api-gateway/spec.md#rules-200), [020](openspec/specs/delivery/spec.md#rules-020) · Move the standalone gateway, rebuild the tarball consumer and verify image contexts and digests. | AC-020-4, AC-020-7, AC-230-3. Reproduce the account flow from clean images and restore the preceding build. |

## S10 · Prove deployment safety

**Goal** — Produce a reviewable deployment and rollback package. Live checks remain conditional on separate approval.

| Item and lead | Depends on | Scope and deliverable | Review evidence |
| --- | --- | --- | --- |
| B29 · Platform | B28 | [240, 250](openspec/specs/cloud-platform/spec.md), [MIG-3](openspec/specs/governance/spec.md) · Check single ownership of state, bootstrap approvals, workload identities and RPC allowlists. Record separate verdicts for the [standing gates](openspec/specs/cloud-platform/spec.md#standing-acceptance). Resolve the reader key-access decision. | AC-MIG3-1, EX-240-1, AC-MESH-READER, AC-MESH-PEER. Reject unplanned replacement, excessive grants and unauthorized methods. |
| B30 · Release | B29 | [215](openspec/specs/private-deployment/spec.md), [010](openspec/specs/delivery/spec.md#rules-010) · Confirm reconstructed scope. Exercise manifest validation and rollout rejection offline. Prepare the digest set, rollback instructions and approval record. Separate deployment smoke from lifecycle evidence for AC-MESH-ENROLL, AC-MESH-AGE, AC-MESH-OUTAGE, AC-MESH-ROOT and AC-MESH-CLOSE. | AC-215-1 through AC-215-4 on hosted fixtures. Record AC-215-5, AC-215-6 and AC-250-2 as pending until approved live checks actually run. |
