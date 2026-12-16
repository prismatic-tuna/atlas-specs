# Readiness evidence

## Context

A public probe that runs a login per request would amplify load, issue sessions and risk lockouts. A dependency ping alone would miss a broken audience or membership check.

## Decisions

Use a bounded, scheduled synthetic check. The account path establishes a device-bound session and resolves membership. The integrated path also reads configuration and obtains a non-degraded flag evaluation for the same admitted fixture. Clean up the session after the check. Publish only the aggregate result, its monotonic completion time and the active profile generation in process memory. Never log identifiers or tokens.

Serve the last completed result only for the current generation. Start unready. Invalidate on configuration change or a known required dependency failure. Prevent a late completion from overwriting a newer generation. Require an approved positive freshness limit. Treat missing limits and elapsed time at or beyond the limit as unavailable.

## Risks and rollback

The platform owner must choose the interval, freshness limit, concurrency budget and credential rotation procedure before implementation. Use a private probe and read-only synthetic tenant access. Stop the rollout on false positives or sustained synthetic load. Restore the previous workload and probe together, invalidate cached results and retire the fixture credentials. Never substitute liveness for failed readiness.
