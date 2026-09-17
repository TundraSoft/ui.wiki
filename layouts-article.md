# layouts/article


Import: `import { ArticleLayout } from "@tundralibs/ui/layouts/article"`

Rendered in every variant on the catalogue (`deno task build:demos`, then `demo/index.html`). Guides: [Getting started](UI-Getting-Started) · [rAPId integration](UI-Rapid) · [Theming](UI-Theming).

## Functions

### `ArticleLayout`

```ts
ArticleLayout(props: ArticleLayoutProps): Html
```

A reading column with an optional aside.

## Types

### `ArticleLayoutProps`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `header` | `Html` |  |  |
| `content` | `Html` | yes |  |
| `aside` | `Html` |  | Table of contents, related posts, author card… |
| `asideSide` | `"start" | "end"` |  |  |
| `footer` | `Html` |  |  |
| `measure` | `"reading" | "wide"` |  | `reading` (default) caps at --layout-measure; `wide` at --layout-max-width. |
| `stickyHeader` | `boolean` |  |  |
| `contentId` | `string` |  |  |
| `attrs` | `Attrs` |  |  |

## CSS hooks

Classes defined by `layouts/article/article.css` — structural, token-driven; override from an unlayered stylesheet (see [Theming](UI-Theming)):

`.layout--article`, `.layout--article-wide`, `.layout--aside-start`, `.layout__article`, `.layout__aside`, `.layout__content`, `.layout__footer`
