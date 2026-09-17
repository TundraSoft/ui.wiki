# components/pagination


Import: `import { Pagination } from "@tundralibs/ui/pagination"`

Rendered in every variant on the catalogue (`deno task build:demos`, then `demo/index.html`). Guides: [Getting started](UI-Getting-Started) · [rAPId integration](UI-Rapid) · [Theming](UI-Theming).

## Functions

### `Pagination`

```ts
Pagination(props: PaginationProps): Html
```

## Types

### `PaginationProps`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | `string` |  |  |
| `page` | `number` | yes |  |
| `totalPages` | `number` | yes |  |
| `buildHref` | `(page: number) => string` | yes | Build a page's URL — implement with rAPId's `withQuery()` (§7) so existing query params survive: `(p) => withQuery(path, view.query, { page: p })`. |
| `siblingCount` | `number` |  |  |
| `target` | `string` |  | Make every link a rAPId swap of `target` (a selector — the paginated region, e.g. `#orders`), pushed to history. Without `target` the runtime would swap the response into the link itself. |
| `swappable` | `boolean` |  |  |
| `linkAttrs` | `Attrs` |  |  |
| `attrs` | `Attrs` |  |  |

## CSS hooks

Classes defined by `components/pagination/pagination.css` — structural, token-driven; override from an unlayered stylesheet (see [Theming](UI-Theming)):

`.pagination`, `.pagination__ellipsis`, `.pagination__link`, `.pagination__link--disabled`
