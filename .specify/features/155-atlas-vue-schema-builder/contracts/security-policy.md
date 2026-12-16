# Contract: prop and path security policy

The policy is applied to `node.props` in `policy.ts` before the builder adds
any props of its own. Name checks are case-insensitive unless stated
otherwise.

## All modes (R-155-7)

| Rule                                                                                                                                                                          | Drops                                                                       |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Name is not a plain identifier `/^[A-Za-z_][A-Za-z0-9_]*$/` (case-sensitive pattern)                                                                                          | `aria-label`, `data-x`, `xlink:href`, `$attrs`, `a.b`                       |
| Blocked name                                                                                                                                                                  | `innerHTML`, `outerHTML`, `srcdoc`, `is`, `key`, `constructor`, `prototype` |
| Prefix `on`                                                                                                                                                                   | `onClick`, `ONLOAD`, `online`                                               |
| Prefix `ref`                                                                                                                                                                  | `ref`, `refInFor`, `refresh`                                                |
| URL prop (`href`, `src`, `action`, `formaction`, `poster`, `ping`, `xlink:href`) with a value that is not a string, or with a scheme outside `http`, `https`, `mailto`, `tel` | `javascript:alert(1)`, `data:text/html,…`, `vbscript:…`                     |

How URLs are checked:

- Each value is resolved with `new URL(value.trim(), "https://atlas.invalid/")`.
- Relative and protocol-relative values therefore resolve as `https`, and are
  kept.
- A kept value is passed through unchanged.

## Untrusted mode adds (R-155-8)

| Rule                                        | Drops                  |
| ------------------------------------------- | ---------------------- |
| Names `as`, `asChild`, `style`              | these props            |
| A prop value whose `typeof` is `"function"` | the prop               |
| A function `if`                             | the condition is false |

Untrusted mode is the default (`untrusted` defaults to `true`). These rules
are switched off only by passing `:untrusted="false"` explicitly.

## Paths (both modes)

A path containing a `__proto__`, `prototype` or `constructor` segment is
rejected. A rejected path has these effects:

- A binding on that path is ignored.
- An `update` on that path does nothing.
- A condition that uses that path is false.
- In dev, the builder warns once for that path.

## Lookups (R-155-3)

Registry, action and slot-name lookups use own keys only
(`Object.hasOwn`). `__proto__`, `constructor` and other inherited names never
resolve.

## Out of policy scope

A registered component that renders a prop as HTML is the app's
responsibility. The docs must say to register only components that escape
their content (spec Risks).
