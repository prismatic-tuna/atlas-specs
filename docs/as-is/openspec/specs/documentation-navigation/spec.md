# Documentation navigation

## Purpose

Define how the running documentation router handles links that do not match a known route.

## Requirements

### Requirement: REQ-DOCS-001 Browse the product history

The running documentation router SHALL redirect unmatched paths to `/docs`. The documentation view SHALL expose a skip link and section anchors.

[Evidence](#req-docs-001)

#### Scenario: REQ-DOCS-001 Browse the product history

- **GIVEN** a running docs router
- **WHEN** a reader opens /missing
- **THEN** the matched path becomes /docs.

## Implementation evidence

### REQ-DOCS-001

[Supporting analysis](../../../domains/docs/spec.md) · BR-DOCS-001 · source snapshot `a5450f3`

- [`apps/docs-portal/src/router.ts`](../../../../../apps/docs-portal/src/router.ts#L5) · `router` · lines 5-15
- [`apps/docs-portal/src/modules/docs/DocsView.vue`](../../../../../apps/docs-portal/src/modules/docs/DocsView.vue#L1) · `DocsView` · lines 1-28
