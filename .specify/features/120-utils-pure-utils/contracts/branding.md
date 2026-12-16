# Contract: branding sanitiser

Owner: `@atlas/pure-utils/branding`. Consumed unchanged by browsers (portals and
atlas-vue) and by `apps/api-gateway` (`src/tenant-config/appearance.ts`). Satisfies
R-120-5, AC-120-4 and D-120-2.

## API (unchanged)

```ts
export const brandingTokens: Readonly<Record<BrandingToken, "color">>; // 7 tokens
export const brandingReferences: Readonly<Record<string, string>>;
export type BrandingToken = keyof typeof brandingTokens;
export type BrandingTokenType = "color" | "length" | "fontFamily";

/** Validate an untrusted token map, dropping invalid or insufficiently contrasting values. */
export function sanitizeBranding(input: unknown): {
  tokens: Partial<Record<BrandingToken, string>>;
  rejected: string[];
};
```

## Guarantees

- **Pure and deterministic.** No I/O, no globals and no mutation of `input`. The same
  input gives the same output in every runtime.
- **Allow-list only.** Output keys are a subset of `brandingTokens`. Every other own
  key of `input` (including `__proto__` and `constructor`) appears in `rejected`.
- **Values.** The value must be a string of at most 64 characters, with no control or
  non-ASCII whitespace, and must be a strict CSS colour in `#rgb`/`#rrggbb`/`rgb()`/
  `hsl()`/`oklch()` form, inside the sRGB gamut. It must also meet WCAG contrast of
  4.5 (3 for border tokens) against the reference colours. The output value is the
  trimmed input.
- **Never passed through.** `url(...)`, `javascript:`, `expression(...)`, `var(...)`,
  named colours and any other CSS function are rejected.
- A non-object input (`null`, an array or a primitive) gives
  `{ tokens: {}, rejected: [] }`.

## Required tests (AC-120-4)

Rejected values: `url(javascript:alert(1))`, `javascript:alert(1)`,
`expression(alert(1))`, `var(--x)`, `url(evil)`, `" ".repeat(65)`, a 65-character
colour-like string, an unknown key, `__proto__`. Accepted values: one valid colour
per token group, at the contrast threshold.
