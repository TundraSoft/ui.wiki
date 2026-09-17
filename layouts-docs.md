# layouts/docs


Import: `import { DocsLayout } from "@tundralibs/ui/layouts/docs"`

Rendered in every variant on the catalogue (`deno task build:demos`, then `demo/index.html`). Guides: [Getting started](UI-Getting-Started) · [rAPId integration](UI-Rapid) · [Theming](UI-Theming).

## Functions

### `DocsLayout`

```ts
DocsLayout(props: DocsLayoutProps): Html
```

Nav · content · table of contents.

## Types

### `DocsLayoutProps`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `header` | `Html` |  |  |
| `nav` | `Html` | yes | A `Sidebar` component whose `id` equals `navId`. |
| `navId` | `string` | yes |  |
| `content` | `Html` | yes |  |
| `toc` | `Html` |  | "On this page" links. |
| `footer` | `Html` |  |  |
| `stickyHeader` | `boolean` |  |  |
| `contentId` | `string` |  |  |
| `attrs` | `Attrs` |  |  |

## CSS hooks

Classes defined by `layouts/docs/docs.css` — structural, token-driven; override from an unlayered stylesheet (see [Theming](UI-Theming)):

`.js`, `.layout--docs`, `.layout__body`, `.layout__content`, `.layout__toc`, `.layout__toc-body`, `.layout__toc-title`, `.layout__toc-toggle`, `.sidebar`
