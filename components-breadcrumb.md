# components/breadcrumb


Import: `import { Breadcrumb } from "@tundralibs/ui/breadcrumb"`

Rendered in every variant on the catalogue (`deno task build:demos`, then `demo/index.html`). Guides: [Getting started](UI-Getting-Started) · [rAPId integration](UI-Rapid) · [Theming](UI-Theming).

## Functions

### `Breadcrumb`

```ts
Breadcrumb(props: { items: BreadcrumbItem[]; attrs?: Attrs }): Html
```

## Types

### `BreadcrumbItem`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `label` | `string` | yes |  |
| `href` | `string` |  |  |

## CSS hooks

Classes defined by `components/breadcrumb/breadcrumb.css` — structural, token-driven; override from an unlayered stylesheet (see [Theming](UI-Theming)):

`.breadcrumb`, `.breadcrumb__item`, `.breadcrumb__link`
