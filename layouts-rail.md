# layouts/rail


Import: `import { RailLayout } from "@tundralibs/ui/layouts/rail"`

Rendered in every variant on the catalogue (`deno task build:demos`, then `demo/index.html`). Guides: [Getting started](UI-Getting-Started) · [rAPId integration](UI-Rapid) · [Theming](UI-Theming).

## Functions

### `RailLayout`

```ts
RailLayout(props: RailLayoutProps): Html
```

Icon rail + content; the rail becomes a bottom tab bar on phones.

## Types

### `RailItem`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `href` | `string` | yes |  |
| `label` | `string` | yes | Accessible name — the rail shows only the icon. |
| `icon` | `Html` | yes |  |
| `active` | `boolean` |  |  |

### `RailLayoutProps`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `brand` | `Html | string` |  | One or two characters, or a mark. Hidden on the mobile tab bar. |
| `items` | `RailItem[]` | yes |  |
| `end` | `Html` |  | Pinned to the rail's end (settings, avatar). Hidden on mobile. |
| `header` | `Html` |  |  |
| `content` | `Html` | yes |  |
| `width` | `"fluid" | "boxed"` |  |  |
| `contentId` | `string` |  |  |
| `attrs` | `Attrs` |  |  |

## CSS hooks

Classes defined by `layouts/rail/rail.css` — structural, token-driven; override from an unlayered stylesheet (see [Theming](UI-Theming)):

`.layout--rail`, `.layout__body`, `.layout__content`, `.layout__header`, `.layout__rail`, `.layout__rail-brand`, `.layout__rail-end`, `.layout__rail-link`
