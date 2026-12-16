# Spec Delta

## MODIFIED Requirements

### Requirement: Review and amendment control

Changes MUST identify the affected paths, owner, contracts and acceptance scenario.
Reviewers MUST examine coupling and unnecessary complexity and require isolated
rule tests and contract evidence for affected behavior. Merges MUST have explicit
owner authorization and meet review, spend and deployment gates.

#### Scenario: Tenant isolation changes

- **WHEN** the tenant switching implementation changes
- **THEN** review evidence demonstrates that a late response cannot restore data from the previous tenant.

#### Scenario: Governance amendment

- **WHEN** an amendment changes the constitution
- **THEN** it goes through a reviewed pull request with a major version for removal or redefinition, minor for additions and patch for wording alone.

#### Scenario: Transitional dependency review

- **WHEN** a proposal retains a temporary shared contract or compatibility adapter
- **THEN** the reviewer requires a named owner, a current consumer, a removal condition and evidence that the adapter does not decide business outcomes.
