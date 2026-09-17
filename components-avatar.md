# components/avatar


Import: `import { Avatar, AvatarGroup } from "@tundralibs/ui/avatar"`

Rendered in every variant on the catalogue (`deno task build:demos`, then `demo/index.html`). Guides: [Getting started](UI-Getting-Started) · [rAPId integration](UI-Rapid) · [Theming](UI-Theming).

## Functions

### `Avatar`

```ts
Avatar(props: AvatarProps): Html
```

### `AvatarGroup`

```ts
AvatarGroup(props: { avatars: Html[]; attrs?: Attrs }): Html
```

## Types

### `AvatarSize`

- `"sm"`
- `"md"`
- `"lg"`

### `AvatarProps`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `src` | `string` |  |  |
| `alt` | `string` |  |  |
| `initials` | `string` |  |  |
| `size` | `AvatarSize` |  |  |
| `attrs` | `Attrs` |  |  |

## CSS hooks

Classes defined by `components/avatar/avatar.css` — structural, token-driven; override from an unlayered stylesheet (see [Theming](UI-Theming)):

`.avatar`, `.avatar--lg`, `.avatar--sm`, `.avatar-group`
