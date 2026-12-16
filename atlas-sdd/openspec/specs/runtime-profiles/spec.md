# Runtime profiles

## Purpose

Let operators distinguish a working account flow from a working tenant configuration and feature evaluation flow.

## Requirements

### Requirement: RUN-1 Profile-specific readiness

The platform SHALL identify the active profile and check its required dependencies. Integrated readiness SHALL require an authorized configuration read and flag evaluation against a shared synthetic tenant.

#### Scenario: AC-RUN1-1 — Reader unavailable

- **GIVEN** the gateway and Auth are responsive but the reader is missing
- **WHEN** the integrated check runs
- **THEN** it reports unavailable without changing local liveness.

### Requirement: RUN-2 Account-only startup

The account profile SHALL verify session establishment and membership lookup and explicitly identify omitted tenant services.

#### Scenario: AC-RUN2-1 — Reader intentionally omitted

- **GIVEN** a working account profile without a flag host
- **WHEN** the profile check succeeds
- **THEN** the result lists the omitted services and makes no claim of integrated readiness.
