## ADDED Requirements

### Requirement: RUN-3 Profile response

The gateway SHALL return JSON from private `GET /readyz` with exactly `profile`, `ready` and `omitted` and Cache-Control no-store. Only a fresh successful check for the active profile may return 200. All other completed probe responses SHALL return 503 and ready false. Profiles are account and integrated. An integrated deployment MUST NOT downgrade on failure.

#### Scenario: AC-RUN3-1 — Account service only

- **GIVEN** a successful fresh account check
- **WHEN** the probe is read
- **THEN** HTTP 200 returns `{"profile":"account","ready":true,"omitted":["config","flags"]}`.

#### Scenario: AC-RUN3-2 — Integrated success

- **GIVEN** a fresh successful session, membership, config read and non-degraded flag evaluation for the shared fixture
- **WHEN** the probe is read
- **THEN** HTTP 200 returns `{"profile":"integrated","ready":true,"omitted":[]}`.

#### Scenario: AC-RUN3-3 — Degraded flag defaults

- **GIVEN** integrated mode with working Auth and a successful config read
- **WHEN** evaluation returns only degraded defaults
- **THEN** HTTP 503 returns `{"profile":"integrated","ready":false,"omitted":[]}` and local health remains 200.

#### Scenario: AC-RUN3-4 — Evidence expires

- **GIVEN** a formerly successful result
- **WHEN** the freshness limit is reached or the active profile changes
- **THEN** the next probe returns 503 until a new matching check succeeds, even if an old check completes late.
