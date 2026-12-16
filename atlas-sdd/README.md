# Atlas

Atlas is a multi-tenant account portal. A person signs in once and switches between organizations. Each organization, or **tenant**, controls its branding and which features its members see. The server checks access to each tenant separately.

## A day in Atlas

Maya belongs to North and South. She opens a bookmarked page, signs in and sees her North account. North uses English and has a new dashboard enabled. South uses Arabic and still has the original dashboard.

When Maya switches to South, Atlas checks her membership, loads South’s routes and updates the page together. A late response from North cannot repaint the page. If South’s settings are unavailable, Maya can still see her verified account and sign out with neutral styling.

An operator can enable the new dashboard for South. The change needs permission, a reason and the current settings version. If a colleague edited the same record first, Atlas leaves the colleague’s work intact. Even with the new dashboard visible, Maya still needs permission for each action.

## Reading the specification

| Question | Read |
| --- | --- |
| What runs where, and which technologies do we use? | [Architecture and tech stack](architecture.md) |
| What should someone see when they sign in or change tenants? | [Portal behavior](portal.md) |
| What should we implement first, and how do we demonstrate it? | [Sprint plan and implementation map](plan.md) |
| What crosses each service boundary? | [HTTP and service contracts](contracts/README.md) |
| How do we secure, deploy and recover the system? | [Operations and mutual TLS](operations.md) |
| How do applications share controls and request handling? | [UI library and client guide](ui/README.md) |

## Scope and release status

The first usable release covers sign-in, account access, tenant selection and sign-out. The next adds tenant presentation and feature evaluation. Operator changes are a separate, restricted capability. The reusable component library and public documentation site can ship independently.

Public self-registration, a tenant administration website and a general GraphQL business API are outside this scope. A deployment can run entirely on self-managed machines.

This is the target specification for Atlas. It makes no claim about which features are running today. The [release decisions](plan.md#decisions-before-release) identify where a production choice is still open.

## Specification-driven development

Start with the page that describes the desired behavior. Write a concrete example of success and one of failure. If a boundary changes, update both sides of the contract and explain how existing clients will move across. Review the change with the people responsible for those components.

Turn the examples into tests in the application. Record the revision, results and any skipped cases with the change. For example, a change to tenant switching must demonstrate what happens when North’s request finishes after South loads. A passing test for a single switch cannot settle that question.

All requirements are readable here as Markdown. The local interface files provide exact field names for implementers. No generator, external specification registry or hosted account is needed.
