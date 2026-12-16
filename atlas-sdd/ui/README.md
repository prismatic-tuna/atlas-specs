# UI library and client guide

[Atlas](../README.md) / UI

The account portal combines a reusable component library, a request client and application-specific state. Only the portal decides which tenant is current. A team can use the library without running any Atlas service.

## Building a sign-in screen

1. Install `createAtlas` with locale support and load `atlas-vue/style.css`. Give the email and password fields visible labels. Associate each validation error with its input.
2. Submit through the secure request client. Block another submission immediately while preserving focus and form values. A quick response should produce no busy announcement.
3. On success, let the [portal](../portal.md) choose an eligible tenant. On failure, keep the form usable and display a safe error. A rejected submission cannot announce successful completion.
4. Repeat with a keyboard, a right-to-left locale and a narrow viewport. Verify the accessible name of the button remains stable while loading.

## Component reference

| To build or test | Read |
| --- | --- |
| A theme, locale, primitive or component family | [Library foundations](foundations.md) |
| Loading, disabled controls, buttons and links | [Actions](actions.md) |
| Fields, validation, choices and uploads | [Forms](forms.md) |
| Disclosure, popovers, tooltips, dialogs and toasts | [Overlays](overlays.md) |
| Tabs, menus, status indicators and application layout | [Navigation](navigation.md) |
| Feature adapters, permission checks and route guards | [Access](access.md) |
| Screens and forms generated from a schema | [Builders](builders.md) |
| Plugin installation, stories and browser tests | [Integration](integration.md) |

Each section places acceptance checks beside the behavior they verify. Examples use in-memory identities and flags. Optional adapters take an application-supplied client. The core library needs no external flag service.

## Portable client

Publish `@atlas/pure-utils` as side-effect-free ESM with declarations for the root, `./branding`, `./request`, `./request/rest`, `./request/graphql`, `./request/secure` and `./request/testing`. Keep Vue and Node-specific imports out of every entry. The [secure client](../contracts/identity.md) reports missing Web Crypto or IndexedDB support as a typed failure.

Requests pass through ordered middleware with `(ctx, next) => Promise<EngineResult>`. Expose failures as `RequestError` with one of the following kinds.

| Kind | Example |
| --- | --- |
| `network`, `timeout`, `aborted` | The connection fails, the deadline passes or a tenant switch cancels the request. |
| `http` | The gateway responds with a failing HTTP status. |
| `graphql` | A successful HTTP response contains GraphQL errors. Strict mode rejects the result. Partial mode returns valid object data with valid errors and applies the decoder to the data. Missing or invalid data still fails. |
| `decode` | A response cannot be decoded into the expected shape. |
| `config` | No transport claims the destination. Fail before sending anything. |

Provide an in-memory test engine. Check middleware order, cancellation and every error kind. Exercise the actual client against a running gateway for proof and envelope compatibility. Test the same pure [branding validator](../contracts/settings.md#reading-appearance) in the browser and gateway.

## Packaging and tests

Use npm workspaces with Node 24, a lockfile, Nx and a shared strict TypeScript configuration. Enforce application → library → utility dependencies. Reject reverse and lateral imports. Keep application business logic out of shared packages. The gateway has its own lockfile and consumes a package built with `npm pack` from the same revision.

Run lint, formatting, type checks, builds and tests across projects. Verify package exports and declarations with `publint` and `attw`. Document exported symbols, test entry sizes and review budget increases. Exercise every component through its public exports in a browser. Treat accessibility failures as test failures.

## Public story index

The documentation site is a separate Vue and Vue Router application. People browsing it can distinguish shipped behavior from proposals without access to internal systems.

- Serve the index at `/docs`. Redirect the root and unknown paths there. Scroll hash links to the requested section with a 24 px offset. Other navigation starts at the top.
- Give each section a unique anchor, title, introduction and stories. Each story includes a title, summary, at least one `ATLAS-<number>` ticket, a documentary source and a text status of Shipped or Proposed.
- Include a skip link, labelled section navigation, one page heading, numbered second-level headings, third-level story headings, snapshot date and an explanation of selection and omissions. Meet WCAG 2.2 AA from 360 px wide.
- When updating the index, check related work including closed and child tickets. Verify shipped behavior against release evidence. Publish only safe summaries and update the snapshot date. Exclude credentials, internal hosts, private discussions and operational details.

**Browser check.** Open an unknown path, use the skip link and navigate to a section by keyboard. Confirm the heading remains visible and the status makes sense without color.
