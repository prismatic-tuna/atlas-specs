## Why

An account can sign in while the configuration reader is absent. Process-local retries and separate operator paths also leave recovery and audit evidence incomplete. Atlas needs explicit checks before changing storage or layout.

## What Changes

- Introduce profile-specific checks for account and tenant workflows.
- Preserve pending revocation across persistent gateway restarts.
- Require attributable receipts for versioned operator actions.
- Require evidence of dependency direction and contract parity for each migration.

## Capabilities

### New Capabilities

- `runtime-profiles` — distinguish local liveness from account and integrated readiness.
- `revocation-recovery` — recover pending logout work after restart.
- `operator-reconciliation` — reconcile tenant operations with receipts.
- `migration-assurance` — block incompatible module and deployment transitions.

### Modified Capabilities

None. These additions supplement existing target obligations. The accepted current-state snapshot stays pinned.

## Impact

Proposed owners are platform, gateway, Auth, tenant operations, portal and delivery maintainers. Affected paths include apps/api-gateway, apps/auth-service, apps/feature-flag-service, apps/admin-portal, packages, scripts, infra and .github/workflows. Persistent retry storage and restricted receipt metadata require new operational decisions. No public API removal, dependency installation or infrastructure operation is included. Gate 4 approved this design. Gate 5 authorized work starting with R0.
