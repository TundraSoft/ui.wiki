# components/tooltip


Import: `import { Tooltip } from "@tundralibs/ui/tooltip"`

Rendered in every variant on the catalogue (`deno task build:demos`, then `demo/index.html`). Guides: [Getting started](UI-Getting-Started) · [rAPId integration](UI-Rapid) · [Theming](UI-Theming).

## Functions

### `Tooltip`

```ts
Tooltip(props: TooltipProps): Html
```

CSS-only (hover/focus) — no JS, so it degrades to "just the trigger" cleanly.

## Types

### `TooltipProps`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | `string` | yes | Build the trigger's own `attrs.aria-describedby` from this same id. |
| `trigger` | `string | Html` | yes |  |
| `content` | `string | Html` | yes |  |
| `attrs` | `Attrs` |  |  |

## CSS hooks

Classes defined by `components/tooltip/tooltip.css` — structural, token-driven; override from an unlayered stylesheet (see [Theming](UI-Theming)):

`.tooltip`, `.tooltip__content`
