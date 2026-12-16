# Spec Delta

## Purpose

Make the outcome of versioned tenant operations attributable and recoverable after an interrupted response.

## ADDED Requirements

### Requirement: Attributable operations

The operator path SHALL verify actor authority and expected version and commit a restricted receipt with each successful mutation. The receipt SHALL identify operation, actor, tenant and resulting version.

#### Scenario: Stale operator edit

- **GIVEN** an operator has authority but presents an obsolete version
- **WHEN** the operation is submitted
- **THEN** the current data remains unchanged and no success receipt is issued.

### Requirement: Uncertain commit

The operator path SHALL retain a stable operation identifier and reconcile an uncertain result before retrying.

#### Scenario: Confirmation lost

- **GIVEN** the write and receipt committed but the response was lost
- **WHEN** the same actor checks the operation identifier
- **THEN** the stored outcome is returned without applying another write.
