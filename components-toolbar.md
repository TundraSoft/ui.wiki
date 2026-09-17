# components/toolbar


Import: `import { Toolbar } from "@tundralibs/ui/toolbar"`

Rendered in every variant on the catalogue (`deno task build:demos`, then `demo/index.html`). Guides: [Getting started](UI-Getting-Started) · [rAPId integration](UI-Rapid) · [Theming](UI-Theming).

## Functions

### `Toolbar`

```ts
Toolbar(props: ToolbarProps): Html
```

A wrapping row of controls above a list or table.

## Types

### `ToolbarProps`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `start` | `Html` |  | Controls at the start (search, filters). |
| `end` | `Html` |  | Controls pushed to the end (a primary action, a date range). |
| `attrs` | `Attrs` |  |  |

## CSS hooks

Classes defined by `components/toolbar/toolbar.css` — structural, token-driven; override from an unlayered stylesheet (see [Theming](UI-Theming)):

`.data-table__toolbar`, `.datepicker`, `.datepicker__trigger`, `.input-icon`, `.select`, `.toolbar`, `.toolbar__end`
