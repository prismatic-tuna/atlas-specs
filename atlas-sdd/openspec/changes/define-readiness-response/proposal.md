# Define the readiness response

**Proposed for R1.** Depends on R0 evidence review. No implementation or deployment is authorized by this proposal.

## Why

A working gateway health endpoint can conceal a missing flag reader. Operators need a probe that distinguishes an intentionally limited account deployment from a broken integrated one.

## What Changes

- Specify the response to the existing target `GET /readyz` requirement, including stale evidence and degraded evaluation.
- Keep liveness independent. Keep synthetic credentials and all tenant details out of the probe.

## Impact

Gateway and platform owners review the public shape, freshness policy, synthetic fixture and probe access. Auth and tenant owners verify the fixture exercises real admission. The readiness method is absent from the historical OpenAPI snapshot. Add it to the application contract after review. Existing health consumers must see no change.
