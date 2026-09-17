# components/wizard


Import: `import { Wizard } from "@tundralibs/ui/wizard"`

Rendered in every variant on the catalogue (`deno task build:demos`, then `demo/index.html`). Guides: [Getting started](UI-Getting-Started) · [rAPId integration](UI-Rapid) · [Theming](UI-Theming).

## Functions

### `Wizard`

```ts
Wizard(props: WizardProps): Html
```

## Types

### `WizardStepStatus`

- `"pending"`
- `"active"`
- `"done"`

### `WizardStep`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `label` | `string | Html` | yes |  |
| `status` | `WizardStepStatus` |  |  |

### `WizardProps`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | `string` |  |  |
| `steps` | `WizardStep[]` | yes |  |
| `content` | `Html` | yes |  |
| `attrs` | `Attrs` |  |  |

## CSS hooks

Classes defined by `components/wizard/wizard.css` — structural, token-driven; override from an unlayered stylesheet (see [Theming](UI-Theming)):

`.wizard__step`, `.wizard__step--active`, `.wizard__step--done`, `.wizard__step-index`, `.wizard__step-label`, `.wizard__steps`
