# components/sidebar


Import: `import { Sidebar, SidebarToggle } from "@tundralibs/ui/sidebar"`

Rendered in every variant on the catalogue (`deno task build:demos`, then `demo/index.html`). Guides: [Getting started](UI-Getting-Started) · [rAPId integration](UI-Rapid) · [Theming](UI-Theming).

## Functions

### `Sidebar`

```ts
Sidebar(props: SidebarProps): Html
```

### `SidebarToggle`

```ts
SidebarToggle(props: { targetId: string; label?: string | Html; attrs?: Attrs }): Html
```

Off-canvas drawer trigger — pair with a `Sidebar` whose `id` matches.
Shown below the lg breakpoint (where the sidebar is off-canvas), hidden
above it. Class-only toggle (`data-toggle-class`): the sidebar must
never get `hidden`, or it would stay `display:none` after resizing to
desktop.

## Types

### `SidebarProps`

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | `string` |  |  |
| `brand` | `string | Html` |  |  |
| `items` | `MenuItem[]` | yes |  |
| `collapsible` | `boolean` |  | Adds a desktop-only "collapse to icons" toggle at the bottom (§ mini sidebar). Needs `id` set — the toggle targets it by selector. |
| `attrs` | `Attrs` |  |  |

## CSS hooks

Classes defined by `components/sidebar/sidebar.css` — structural, token-driven; override from an unlayered stylesheet (see [Theming](UI-Theming)):

`.js`, `.menu__caret`, `.menu__link`, `.menu__link-label`, `.menu__sublist`, `.sidebar`, `.sidebar--collapsed`, `.sidebar__brand`, `.sidebar__brand-label`, `.sidebar__brand-mark`, `.sidebar__collapse-icon`, `.sidebar__collapse-label`, `.sidebar__collapse-toggle`
