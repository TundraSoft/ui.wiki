# layouts/auth


Import: `import { AuthLayout } from "@tundralibs/ui/layouts/auth"`

Rendered in every variant on the catalogue (`deno task build:demos`, then `demo/index.html`). Guides: [Getting started](UI-Getting-Started) · [rAPId integration](UI-Rapid) · [Theming](UI-Theming).

## Functions

### `AuthLayout`

```ts
AuthLayout(props: AuthLayoutProps): Html
```

Centred auth card, optionally split with a narrative panel.

## Types

### `AuthLayoutProps`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `brand` | `string | Html` |  |  |
| `content` | `Html` | yes | The card / form. |
| `narrative` | `Html` |  | Marketing copy, testimonial, checklist — shown beside the form on laptop+ when `split` is set; hidden on smaller screens. |
| `split` | `boolean` |  |  |
| `contentId` | `string` |  |  |
| `attrs` | `Attrs` |  |  |

## CSS hooks

Classes defined by `layouts/auth/auth.css` — structural, token-driven; override from an unlayered stylesheet (see [Theming](UI-Theming)):

`.layout--auth`, `.layout--auth-split`, `.layout__auth-brand`, `.layout__auth-form`, `.layout__auth-narrative`, `.layout__auth-panel`
