## Why

The first hosted strict run found 55 oversized requirement bodies across 22 domains. A reviewer also cannot reliably infer what happens on stale credentials, contradictory tenant state or a failed authorization dependency from the original happy paths.

## What Changes

- Give each contract a concise obligation, keep its numbered rules in the same file and preserve the existing acceptance IDs.
- Add concrete boundary cases and clarify which component owns each decision.
- Distinguish production readiness from failed verification, and public display defaults from authorization.
- Require review evidence for exceptions and transitional contracts.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `admin-portal` — The portal MUST bind session changes to the active account and protect login credentials in transit.
- `api-gateway` — The gateway MUST validate explicit production configuration before serving traffic.
- `authentication` — AuthService MUST protect credentials, sessions and signing keys. Outside development it MUST refuse unverified traffic and enable production only after successful mesh verification.
- `cloud-platform` — The platform MUST provision private GKE nodes with workload identity and grant access through additive members only.
- `delivery` — CI MUST make every applicable job count towards the merge decision and require independent approval for live deployment.
- `docs-portal` — The documentation portal MUST provide stable, unique story anchors and traceable tickets.
- `feature-flags` — Flag evaluation MUST be deterministic for the admitted tenant. Degraded public defaults MUST NOT authorize access or carry a cache revision.
- `frontend-workspace` — Frontend tasks MUST use the pinned workspace toolchain and strict shared compiler settings.
- `governance` — Make review evidence explicit for compatibility and ownership decisions.
- `repository` — The root MUST hold shared repository assets only. Project-specific tool settings belong with their project.
- `secure-transport` — The gateway MUST verify a fresh device proof for protected requests and enforce origin, request header and encryption rules for applicable writes.
- `service-foundations` — Building blocks MUST contain technical capabilities or published contracts only. Domain behavior belongs to the owning service.
- `service-rpc` — Callers MUST enforce versioned contracts, bounded concurrency and deadlines without replaying non-idempotent operations.
- `shared-utilities` — Portable clients MUST preserve typed request errors and keep cryptographic state inside the secure adapter.
- `tenant-settings` — Configuration reads MUST verify current membership, roles and stored appearance before returning tenant data.
- `vue-access` — Flag consumers MUST return safe fallback values until their provider has usable state.
- `vue-actions` — Busy scopes MUST distinguish local work from inherited blocking independently of delayed visual indicators.
- `vue-builders` — Schema resolution MUST restrict lookup to authorized own keys and reject unsafe content.
- `vue-forms` — Form submission MUST preserve native defaults when no handler exists and track asynchronous handlers to settlement.
- `vue-foundations` — The library MUST publish typed ESM entry points without bundling Vue.
- `vue-integration` — Plugin installation MUST isolate optional features and preserve their initialization order.
- `vue-navigation` — Tab focus MUST follow orientation and direction while selection follows the configured activation mode.
- `vue-overlays` — Disclosure triggers MUST reflect actual open state and prevent disabled toggles.

## Impact

The change covers only target specifications and review notes. Original numbered documents remain intact. Proposed ownership decisions require maintainer review before adoption. No runtime behavior, infrastructure, permissions or deployment changes are included.
