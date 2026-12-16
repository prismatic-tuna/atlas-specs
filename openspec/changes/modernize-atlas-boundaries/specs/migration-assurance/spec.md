# Spec Delta

## Purpose

Prevent module extraction and deployment transitions from silently breaking approved behavior or ownership rules.

## ADDED Requirements

### Requirement: Dependency boundaries

Hosted checks SHALL reject portal store imports of the router, service references from shared building blocks and private package imports across workspace boundaries.

#### Scenario: Cycle reintroduced

- **GIVEN** a tenant store imports the router through an alias
- **WHEN** the resolved dependency graph is checked
- **THEN** the review identifies the offending edge and blocks promotion.

### Requirement: Tenant selection compatibility

A portal migration SHALL demonstrate that superseded asynchronous work cannot commit routes or presentation after a newer selection or session change.

#### Scenario: Late tenant response

- **GIVEN** two eligible tenant selections overlap
- **WHEN** the older configuration resolves after the newer commit
- **THEN** both routing and presentation retain the newer selection.

### Requirement: Release evidence

Promotion SHALL require hosted contract results, a verified rollback path and review of persistent resource identity for affected modules. Unexplained destructive changes SHALL block promotion.

#### Scenario: Path move changes resource identity

- **GIVEN** a path-only infrastructure move
- **WHEN** the plan indicates an unexpected replacement
- **THEN** promotion stops pending review of the state mapping.
