# Spec Delta

## Purpose

Preserve outstanding remote logout work across gateway restarts when persistent session storage is selected.

## ADDED Requirements

### Requirement: Atomic handoff

Persistent logout SHALL atomically remove the local session and retain protected, expiry-bounded revocation work before acknowledging successful removal. A failed handoff SHALL NOT produce a success response.

#### Scenario: Storage cannot accept work

- **GIVEN** a persistent store at its approved work limit
- **WHEN** the removal and handoff cannot commit
- **THEN** the gateway reports failure and does not silently drop accepted work.

### Requirement: Restart recovery

A recovery worker SHALL claim outstanding work with expiring ownership, retry at the established 15-second interval within credential validity and treat an already revoked credential as terminal.

#### Scenario: Restart during remote failure

- **GIVEN** an acknowledged removal with pending work and a still-valid credential
- **WHEN** a replacement worker acquires the expired claim and Auth reports the credential is already revoked
- **THEN** the worker completes that item without restoring the session or affecting another family.
