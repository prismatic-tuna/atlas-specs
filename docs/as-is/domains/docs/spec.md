# DOM-DOCS · Current behavior

The public Vue route has no local access guard. Linked external sources may require access. Story labels represent editorial judgments. The About section in DocsView.vue lines 81–99 explicitly distinguishes proposed work. The related Storybook requirement describes a separate catalogue.

Evidence at a5450f3. VERIFIED means directly observed in source. Test paths identify related static evidence only. Actors and purposes describe likely use.

## FEAT-DOCS-001 · Browse the product history

- **Purpose and actors.** Documentation readers navigate an editorial index by section.
- **Preconditions and trigger.** A reader opens the Vue application or follows a section link in DocsView.
- **Main flow.** Vue Router resolves /docs, loads the sections from the bundled stories module and targets the requested hash with a 24-pixel offset.
- **Alternative.** Without a hash the router scrolls to the top. The root redirects to /docs.
- **Failure.** Unmatched paths redirect to the same index. Invalid fragment recovery is unspecified.
- **Postconditions, state and side effects.** Browser route and scroll target change. No live ticket query occurs in the view.

```text
ID: REQ-DOCS-001
Title: Browse the product history
Status: VERIFIED
Confidence: HIGH

Description:
  BR-DOCS-001 — Unknown paths reaching the router resolve to /docs. The view includes a skip link and section anchors.

Acceptance Criteria:
  Given a running docs router
  When a reader opens /missing
  Then the matched path becomes /docs.

Evidence:
  - File: apps/docs-portal/src/router.ts
    Symbol: router
    Lines: 5-15
  - File: apps/docs-portal/src/modules/docs/DocsView.vue
    Symbol: DocsView
    Lines: 1-28

Test: apps/docs-portal/src/router.test.ts

Related Requirements:
  - REQ-UI-003

Open Questions:
  - Does every deployed host forward deep links to the SPA?
```
