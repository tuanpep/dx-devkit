# Styling (Mantine v7–v9)

CSS modules + Styles API. No runtime CSS-in-JS. Selector names and props per component: verify via `@fe-mantine`.

## Level ladder

Pick the highest level that owns the decision once:

| Level | Use for | Mechanism |
| ----- | ------- | --------- |
| 1 Theme default | Product-wide look/props of a Mantine component | `Component.extend({ defaultProps, classNames, styles, vars })` in theme `components` |
| 2 Shared wrapper | Domain decision reused across features | Wrapper + CSS module, Styles API keys |
| 3 Feature CSS module | One screen's layout or one-off styling | `*.module.css` + `className` / `classNames` |
| 4 Style props | Spacing, size, layout on one element | `p`, `m*`, `gap`, `w`, `c`, `bg` with theme keys |
| 5 Inline `style` | Truly dynamic values (computed width, drag offset, CSS var injection) | `style={{ '--row-h': px }}` |

## CSS modules + postcss-preset-mantine

| Setup | Detail |
| ----- | ------ |
| PostCSS | `postcss-preset-mantine` (+ `postcss-simple-vars` for `$mantine-breakpoint-*` if used). Check the repo PostCSS config before using its mixins |
| Functions | `rem()`, `em()`, `light-dark()` |
| Mixins | `@mixin light`, `@mixin dark`, `@mixin light-root`, `@mixin dark-root`, `@mixin hover`, `@mixin rtl`, `@mixin smaller-than $bp`, `@mixin larger-than $bp` |
| Global `--app-*` vars on `:root` / `html` | `light-dark()` does not work there (it relies on a descendant selector); use `@mixin light-root` / `@mixin dark-root` |
| Variables | `var(--mantine-spacing-md)`, `var(--mantine-color-text)`, `var(--mantine-radius-sm)`, binding `--app-*` vars |

```css
.root {
  padding: var(--mantine-spacing-md);
  border: rem(1px) solid var(--mantine-color-default-border);
  @mixin hover { background: var(--app-color-surface-hover); }
}
```

## Styles API

| Tool | Use |
| ---- | --- |
| `classNames={{ root, label, section }}` | Attach module classes to inner parts. Keys come from the component's Styles API table |
| `styles={{ … }}` | Small static overrides; prefer `classNames` for anything with states or schemes |
| `vars={(theme, props) => ({ root: { '--button-height': … } })}` | Change component CSS variables (size, color) without overriding selectors |
| `unstyled` | Only for a fully custom look with an owner; you take on all states and focus |
| State selectors | `&[data-disabled]`, `&[data-active]`, `&[data-variant='filled']`, `&[data-size='sm']`, `&[data-loading]` — use the attributes Mantine sets |
| `mod` prop | Add own `data-*` modifiers: `mod={{ selected: isSelected }}` → `&[data-selected]` |

## Cascade layers

| Choice | Effect |
| ------ | ------ |
| `@mantine/core/styles.layer.css` | Mantine styles in `@layer mantine`; any unlayered app CSS wins without specificity fights |
| `@mantine/core/styles.css` (unlayered) | App CSS must match or beat Mantine specificity; import order matters |

Binding records which one the app uses. Scoped/MF apps may need unlayered imports to beat host resets; see the [example binding theme boundary](../../dx-ui/references/examples/project-binding-compliance-mantine.md#theme-boundary-module-federation). Do not add a second full stylesheet import at feature level.

## Responsive

| Need | Mechanism |
| ---- | --------- |
| Value changes per breakpoint | Style prop object: `p={{ base: 'xs', md: 'lg' }}`, `cols={{ base: 1, md: 2 }}` |
| Show/hide by breakpoint | `hiddenFrom="sm"` / `visibleFrom="sm"` — **needs global classes** |
| Complex layout change | CSS module with `@mixin smaller-than $mantine-breakpoint-sm` |
| Container-relative | Container queries in CSS module (check browser policy in binding) |

If binding sets `withGlobalClasses={false}` (as the example does), `hiddenFrom`, `visibleFrom`, `lightHidden`, `darkHidden` do nothing. Use CSS module media queries instead.

## Anti-patterns

| Avoid | Do instead |
| ----- | ---------- |
| `createStyles`, `sx`, `emotion` (v6) | CSS module + Styles API |
| `.mantine-Button-root` / `.mantine-*` overrides in features | `classNames` or theme `Button.extend` |
| Targeting Mantine internals (`> div > span`) | Styles API key for that part |
| `!important` to beat Mantine | Layered import or correct Styles API key |
| Same `classNames` repeated at every call site | `Component.extend` in theme |
| Inline `style` for static spacing/colors | Style props with theme keys or CSS module |
| Global stylesheet in a feature | Feature CSS module; globals only in the binding theme CSS |
| `:hover` without focus parity | `@mixin hover` plus `:focus-visible` styling |
