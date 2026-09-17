# components/button


Import: `import { Button, ButtonGroup } from "@tundralibs/ui/button"`

Rendered in every variant on the catalogue (`deno task build:demos`, then `demo/index.html`). Guides: [Getting started](UI-Getting-Started) · [rAPId integration](UI-Rapid) · [Theming](UI-Theming).

## Functions

### `Button`

```ts
Button(props: ButtonProps): Html
```

### `ButtonGroup`

```ts
ButtonGroup(props: { buttons: Html[]; attrs?: Attrs }): Html
```

Buttons fused into one segmented control (e.g. "Export" + a caret).

## Types

### `ButtonVariant`

- `"primary"`
- `"secondary"`
- `"outline"`
- `"subtle"`
- `"ghost"`
- `"accent"`
- `"danger"`

### `ButtonSize`

- `"sm"`
- `"md"`
- `"lg"`

### `ButtonProps`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | `string` |  |  |
| `label` | `string | Html` |  |  |
| `iconStart` | `Html` |  |  |
| `iconEnd` | `Html` |  |  |
| `iconOnly` | `boolean` |  | No visible label — pass an accessible name via `attrs["aria-label"]`. |
| `variant` | `ButtonVariant` |  |  |
| `size` | `ButtonSize` |  |  |
| `type` | `"button" | "submit" | "reset"` |  |  |
| `href` | `string` |  |  |
| `disabled` | `boolean` |  |  |
| `loading` | `boolean` |  |  |
| `block` | `boolean` |  |  |
| `attrs` | `Attrs` |  |  |

## CSS hooks

Classes defined by `components/button/button.css` — structural, token-driven; override from an unlayered stylesheet (see [Theming](UI-Theming)):

`.btn`, `.btn--accent`, `.btn--block`, `.btn--danger`, `.btn--ghost`, `.btn--icon`, `.btn--lg`, `.btn--loading`, `.btn--outline`, `.btn--secondary`, `.btn--sm`, `.btn--subtle`, `.btn-group`, `.dropdown`
