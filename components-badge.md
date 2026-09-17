# components/badge


Import: `import { Badge, Chip } from "@tundralibs/ui/badge"`

Rendered in every variant on the catalogue (`deno task build:demos`, then `demo/index.html`). Guides: [Getting started](UI-Getting-Started) · [rAPId integration](UI-Rapid) · [Theming](UI-Theming).

## Functions

### `Badge`

```ts
Badge(props: { label: string | Html; variant?: BadgeVariant; dot?: boolean; attrs?: Attrs }): Html
```

### `Chip`

```ts
Chip(props: { label: string | Html; removable?: boolean; static?: boolean; attrs?: Attrs }): Html
```

## Types

### `BadgeVariant`

- `"neutral"`
- `"primary"`
- `"accent"`
- `"success"`
- `"warning"`
- `"danger"`
- `"info"`
- `"code"`

## CSS hooks

Classes defined by `components/badge/badge.css` — structural, token-driven; override from an unlayered stylesheet (see [Theming](UI-Theming)):

`.badge`, `.badge--accent`, `.badge--code`, `.badge--danger`, `.badge--info`, `.badge--neutral`, `.badge--primary`, `.badge--success`, `.badge--warning`, `.badge__dot`, `.chip`, `.chip--removable`, `.chip__remove`
