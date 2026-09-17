# layouts/focus


Import: `import { FocusLayout } from "@tundralibs/ui/layouts/focus"`

Rendered in every variant on the catalogue (`deno task build:demos`, then `demo/index.html`). Guides: [Getting started](UI-Getting-Started) · [rAPId integration](UI-Rapid) · [Theming](UI-Theming).

## Functions

### `FocusLayout`

```ts
FocusLayout(props: FocusLayoutProps): Html
```

One centred column, no distractions.

## Types

### `FocusLayoutProps`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `header` | `Html` |  | Minimal: a logo and an exit link, typically. |
| `content` | `Html` | yes |  |
| `footer` | `Html` |  |  |
| `width` | `"narrow" | "wide"` |  |  |
| `contentId` | `string` |  |  |
| `attrs` | `Attrs` |  |  |

## CSS hooks

Classes defined by `layouts/focus/focus.css` — structural, token-driven; override from an unlayered stylesheet (see [Theming](UI-Theming)):

`.layout--focus`, `.layout--focus-wide`, `.layout__content`, `.layout__footer`, `.layout__header`
