# components/choice


Import: `import { Choice, Checkbox, Radio, ChoiceGroup } from "@tundralibs/ui/choice"`

Rendered in every variant on the catalogue (`deno task build:demos`, then `demo/index.html`). Guides: [Getting started](UI-Getting-Started) · [rAPId integration](UI-Rapid) · [Theming](UI-Theming).

## Functions

### `Choice`

```ts
Choice(props: ChoiceProps): Html
```

### `Checkbox`

```ts
Checkbox(props: Omit): Html
```

### `Radio`

```ts
Radio(props: Omit): Html
```

### `ChoiceGroup`

```ts
ChoiceGroup(props: ChoiceGroupProps): Html
```

## Types

### `ChoiceType`

- `"checkbox"`
- `"radio"`

### `ChoiceProps`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | `ChoiceType` | yes |  |
| `id` | `string` |  |  |
| `name` | `string` |  |  |
| `value` | `string` |  |  |
| `checked` | `boolean` |  |  |
| `disabled` | `boolean` |  |  |
| `label` | `string | Html` |  |  |
| `attrs` | `Attrs` |  |  |

### `ChoiceGroupProps`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `items` | `Html[]` | yes |  |
| `inline` | `boolean` |  |  |
| `attrs` | `Attrs` |  |  |

## CSS hooks

Classes defined by `components/choice/choice.css` — structural, token-driven; override from an unlayered stylesheet (see [Theming](UI-Theming)):

`.choice`, `.choice-group`, `.choice-group--inline`, `.choice__input`, `.choice__label`
