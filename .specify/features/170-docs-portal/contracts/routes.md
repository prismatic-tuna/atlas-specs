# Contract: URLs and scroll behaviour (R-170-2)

Owner: `@atlas/docs-portal` (`src/router.ts`). History mode: `createWebHistory()`.

| Request path                            | Result                                                                | Notes                                     |
| --------------------------------------- | --------------------------------------------------------------------- | ----------------------------------------- |
| `/docs`                                 | Renders `DocsView`                                                    | The only content route                    |
| `/docs#<section-id>`                    | Renders `DocsView` and scrolls to `#<section-id>`, 24 px from the top | Also `#overview`, `#about` and `#content` |
| `/`                                     | Redirects to `/docs`                                                  | Client-side redirect (`replace`)          |
| any other path, e.g. `/missing`, `/a/b` | Redirects to `/docs`                                                  | Catch-all `/:pathMatch(.*)*`              |

## Scroll contract

`router.options.scrollBehavior(to, from, saved)` returns:

| Condition              | Return value               |
| ---------------------- | -------------------------- |
| `to.hash` is non-empty | `{ el: to.hash, top: 24 }` |
| otherwise              | `{ top: 0 }`               |

Saved positions (back/forward) are deliberately ignored, as the spec requires ("other navigations MUST scroll to the top").

## Host requirement (assumed, not delivered)

The static host must serve `index.html` for `/docs` and any other application path,
and serve built assets from `/assets/`. The README documents this. Configuring the
host is out of scope.

## Verified by

`src/router.test.ts` (AC-170-1, plus the scroll rule above).
