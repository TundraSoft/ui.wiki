# components/alert


Import: `import { Alert, FormErrorAlert } from "@tundralibs/ui/alert"`

Rendered in every variant on the catalogue (`deno task build:demos`, then `demo/index.html`). Guides: [Getting started](UI-Getting-Started) · [rAPId integration](UI-Rapid) · [Theming](UI-Theming).

## Functions

### `Alert`

```ts
Alert(props: AlertProps): Html
```

### `FormErrorAlert`

```ts
FormErrorAlert(error: { message: string; fields: Readonly }): Html
```

Builds an Alert straight from rAPId's `RapidFormError` shape (§6).

## Types

### `AlertVariant`

- `"neutral"`
- `"success"`
- `"warning"`
- `"danger"`
- `"info"`

### `AlertProps`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | `string` |  |  |
| `variant` | `AlertVariant` |  |  |
| `title` | `string | Html` |  |  |
| `body` | `string | Html` |  |  |
| `items` | `string[]` |  | Plain list-style messages. |
| `fields` | `Readonly` |  | Per-field messages, e.g. `RapidFormError.fields` — rendered name + message. |
| `icon` | `string | Html | "false"` |  | Leading icon; status variants get one by default. Pass `false` to suppress. |
| `dismissible` | `boolean` |  |  |
| `attrs` | `Attrs` |  |  |

## CSS hooks

Classes defined by `components/alert/alert.css` — structural, token-driven; override from an unlayered stylesheet (see [Theming](UI-Theming)):

`.alert`, `.alert--danger`, `.alert--info`, `.alert--success`, `.alert--warning`, `.alert__body`, `.alert__close`, `.alert__field`, `.alert__field-name`, `.alert__icon`, `.alert__list`, `.alert__text`, `.alert__title`
