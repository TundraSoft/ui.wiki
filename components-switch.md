# components/switch


Import: `import { Switch } from "@tundralibs/ui/switch"`

Rendered in every variant on the catalogue (`deno task build:demos`, then `demo/index.html`). Guides: [Getting started](UI-Getting-Started) · [rAPId integration](UI-Rapid) · [Theming](UI-Theming).

## Functions

### `Switch`

```ts
Switch(props: SwitchProps): Html
```

## Types

### `SwitchProps`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | `string` |  |  |
| `name` | `string` |  |  |
| `value` | `string` |  |  |
| `checked` | `boolean` |  |  |
| `disabled` | `boolean` |  |  |
| `label` | `string | Html` |  |  |
| `hint` | `string | Html` |  | Secondary line under the label explaining the consequence. |
| `attrs` | `Attrs` |  |  |

## CSS hooks

Classes defined by `components/switch/switch.css` — structural, token-driven; override from an unlayered stylesheet (see [Theming](UI-Theming)):

`.switch`, `.switch__hint`, `.switch__input`, `.switch__label`, `.switch__text`, `.switch__thumb`, `.switch__track`
