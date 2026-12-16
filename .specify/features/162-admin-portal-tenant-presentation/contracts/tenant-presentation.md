# Contract: tenantPresentation

**File**: `apps/admin-portal/src/tenants/presentation.ts`
**Consumers**: `stores/tenant.ts` (`presentation`), tests

```ts
export function tenantPresentation(config?: TenantConfig): {
  locale: string;
  dir: "ltr" | "rtl";
  currency: string;
  timeZone: string;
  logo?: { url: string; alt: string };
  tokens: Partial<Record<BrandingToken, string>>;
};
```

Guarantees (R-162-5, D-162-2):

1. Pure and total: never throws, for any input including `undefined`.
2. `tenantPresentation(undefined)` is neutral: `en`, `ltr`, `USD`, `UTC`, no logo, `{}` tokens.
3. Each field falls back independently; one invalid field does not neutralise the others.
4. Field rules and fallbacks are those of `data-model.md` TenantPresentation.
5. Token keys are only `brandingTokens` keys from `@atlas/pure-utils/branding`; values passed `sanitizeBranding` (colour syntax, length, contrast).
6. A logo is returned only for a same-origin tenant asset path with a 64-hex SHA-256 name and `png`, `webp` or `svg` extension, with no query or fragment.
