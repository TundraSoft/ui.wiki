# components/timeline


Import: `import { Timeline } from "@tundralibs/ui/timeline"`

Rendered in every variant on the catalogue (`deno task build:demos`, then `demo/index.html`). Guides: [Getting started](UI-Getting-Started) · [rAPId integration](UI-Rapid) · [Theming](UI-Theming).

## Functions

### `Timeline`

```ts
Timeline(props: TimelineProps): Html
```

## Types

### `TimelineItem`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | `string` | yes |  |
| `meta` | `string` |  |  |
| `status` | `"done" | "current" | "pending"` |  |  |

### `TimelineProps`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | `string` |  |  |
| `items` | `TimelineItem[]` | yes |  |

## CSS hooks

Classes defined by `components/timeline/timeline.css` — structural, token-driven; override from an unlayered stylesheet (see [Theming](UI-Theming)):

`.timeline`, `.timeline__body`, `.timeline__item`, `.timeline__item--current`, `.timeline__item--done`, `.timeline__item--pending`, `.timeline__line`, `.timeline__marker`, `.timeline__meta`, `.timeline__rail`, `.timeline__title`
