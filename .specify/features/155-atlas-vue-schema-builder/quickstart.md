# Quickstart: validating the atlas-vue schema builder

**Feature**: `155-atlas-vue-schema-builder` | **Plan**: [plan.md](plan.md)

## Where checks run

All builds, tests and checks run on **GitHub-hosted Actions** runners, as
constitution G-1 and the repository's repository policy require. Do not run them on
local compute, the retired `atlas-sandbox` VM, or the shared GKE cluster. If
hosted Actions is unavailable, queue the run or escalate it; do not find a
substitute. The commands below are the steps the CI job runs in
`packages/libs/atlas-vue/`.

## Prerequisites

- The `atlas-vue` package exposes the `atlas-vue/builder` entry, and its
  per-entry size budget is configured (research R1).
- The committed lockfile is unchanged, or any new dev dependency is pinned
  (G-7).

## CI steps

| Step                     | Command (in `packages/libs/atlas-vue/`) | Proves                         |
| ------------------------ | --------------------------------------- | ------------------------------ |
| Unit and component tests | `npm run test`                          | AC-155-1 to AC-155-5, AC-155-7 |
| Type checks              | `npm run typecheck`                     | AC-155-6                       |
| Build and size           | the package build, then its size test   | AC-155-8                       |

## Validation scenarios

1. **Usage example renders (end to end)**:
   1. Mount the spec's Usage example (Disclosure, Trigger, Content, Button)
      with `v-model:state` and `{ detailsOpen: false }`.
   2. Click Trigger. Content appears and the emitted state has
      `detailsOpen: true`, in a new object.
   3. Click "Close details". The `close` action runs and `detailsOpen` is
      `false`.
2. **Resolution (AC-155-1)**:
   - The same key in `components`, `provideAtlasBuilder` and `installBuilder`
     resolves to the `components` entry.
   - With `allow: ["Button"]`, a `Content` node is skipped and `#fallback`
     receives `{ node }`.
   - `type: "__proto__"`, `"constructor"` and `"toString"` each render the
     fallback, and the dev warning fires once.
3. **Binding and actions (AC-155-2)**:
   - `bind: "form.name"` reads and writes the nested value. The original state
     object and its siblings are unchanged (reference-equal).
   - `on: { click: "missing" }` does nothing and warns once.
   - `on: { click: "constructor" }` does nothing.
4. **Conditions (AC-155-3)**:
   - A table-driven test covers each operator in the
     [schema format](contracts/schema-format.md). It includes
     `{ not: { eq: [] } }` → false, `{ gt: ["s", 1] }` with a string `s` →
     false, nesting 17 levels deep → false, and 2,001 terms → false.
5. **Policy (AC-155-4)**:
   - Each row of the [security policy](contracts/security-policy.md) is
     tested in both modes. For example, `href: "javascript:alert(1)"` is
     dropped, `href: "/docs"` is kept, and `style` is kept in trusted mode but
     dropped in untrusted mode.
   - Render the same node with no `untrusted` prop. `style` and
     function-valued props are dropped, and a function `if` is false, which
     shows that untrusted is the default.
6. **Bounds (AC-155-5)**:
   - A 40-level chain renders 32 levels and warns once.
   - 2,500 siblings render 2,000 and warn once.
7. **Types (AC-155-6)**:
   - In a type-test `.ts` file,
     `defineSchema(registry, [{ type: "Button", props: { disabled: "yes" } }])`
     carries `// @ts-expect-error`, and the typecheck step passes.
8. **SSR (AC-155-7)**:
   - Render with `vue/server-renderer`, then hydrate with `createSSRApp`. No
     hydration mismatch warning is logged.
9. **Size (AC-155-8)**:
   - The size test passes against the configured `atlas-vue/builder` budget.

## Expected outcome

All CI steps are green on hosted runners. The existing review and merge gates
still apply: a green run does not authorise a merge or a deploy.
