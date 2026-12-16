# Contract: Storybook preview and story helpers

Story authors and the screenshot script rely on these. The field-level shapes
are in [data-model.md](../data-model.md).

## Package imports (R-158-2, R-158-8)

The only allowed library imports are `atlas-vue` and the `exports` keys of
`atlas-vue`:

- `atlas-vue/builder`
- `atlas-vue/flags`, `atlas-vue/flags/router`
- `atlas-vue/policy`, `atlas-vue/policy/router`
- `atlas-vue/router`
- `atlas-vue/testing`
- `atlas-vue/style.css`
- `atlas-vue/css-target` (upstream prerequisite, research R2)

`.storybook/main.ts` sets Vite `build.cssTarget` from `atlas-vue/css-target`.

## Preview setup (R-158-3)

`preview.ts` sets up every story app like this:

- `app.use(createAtlas({ locale: { resolveMessage: resolveStoryMessage }, flags: storyFlags, policy: storyPolicy.plugin }))`
- `app.provide(AtlasIconKey, resolver)`, where the resolver looks up icons in `@lucide/vue` by name and falls back to `HelpCircle`
- global components `StoryControls` and `StoryControlButton`
- side-effect import of `atlas-vue/style.css`, then `./preview.css`
- `parameters.a11y.test = "error"` (D-158-2)
- `parameters.viewport.viewports` = `INITIAL_VIEWPORTS` plus `atlas-viewports.json`

## Toolbar globals (R-158-4)

| Global   | Items                                        | Initial |
| -------- | -------------------------------------------- | ------- |
| `dir`    | `ltr` "Left to right", `rtl` "Right to left" | `ltr`   |
| `locale` | `en` "English", `pseudo` "Pseudo (accented)" | `en`    |

`pseudo(text)` returns `[` + `text` with letters accented + ` ` + `·` repeated `ceil(len × 0.4)` times + `]`.

## Helpers exported from `.storybook/`

| Module             | Export                                                 | Contract                                                                              |
| ------------------ | ------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| `storyFlags.ts`    | `storyFlags`                                           | `memoryFlags` instance with keys `new-nav`, `kill-switch`, `promo-banner`, `checkout` |
| `storyPolicy.ts`   | `storyPolicy.{plugin, signedOut, set}`                 | Shared identity, signed out by default                                                |
| `storyLocale.ts`   | `storyLocale`, `pseudo`, `resolveStoryMessage`, `seen` | See above                                                                             |
| `StoryControls.ts` | `StoryControls`                                        | Container with class `.story-controls`. The screenshot script hides it                |

## Viewports file (R-158-5)

`atlas-viewports.json` must define `atlasMobile` 360×800, `atlasTablet`
768×1024 and `atlasDesktop` 1280×800. Each entry has
`{ name, styles: { width: "<n>px", height: "<n>px" }, type }`. Both
`preview.ts` and `screenshots.mjs` import this file, and no other file defines
these sizes.

## Family map (`story-families.json`)

```json
{
  "Buttons": ["Button"],
  "Dropdowns": ["Dropdown"],
  "Field": ["FormField"],
  "Form": ["NativeForm", "FormBuilder"],
  "Headers": ["Header"],
  "Icons": ["Icon"],
  "Input": ["Input", "InputDateTime"],
  "Navigation": ["NavigationItem", "NavigationItems"],
  "Primitive": ["ControlSemantics"]
}
```

The `Primitive` entry depends on the review in research R5. Families that are
not listed map to a story file with the same name.
