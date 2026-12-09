# Tokens and theme (Mantine)

Visual criteria (color roles, spacing tiers, surfaces) come from `@dx-ui` [visual-foundations](../../dx-ui/references/visual-foundations.md) and [spacing-hierarchy](../../dx-ui/references/spacing-hierarchy.md). This file maps them onto Mantine v7–v9 theme objects. Exact theme keys: verify via `@fe-mantine`.

## Token tiers

| Tier | Meaning | Mantine home | Who reads it |
| ---- | ------- | ------------ | ------------ |
| **Primitive** | Raw palette and scales | `theme.colors` (10-shade tuples), `spacing`, `radius`, `fontSizes`, `lineHeights`, `shadows`, `breakpoints` | Theme file only |
| **Semantic** | Role: canvas, surface, border, text-muted, status | `primaryColor`, `primaryShade`, `theme.other`, CSS variables from `cssVariablesResolver`, `virtualColor` | Wrappers, feature CSS |
| **Component** | Per-component defaults | `components: { Button: Button.extend({...}) }` | Theme file only |

Features consume **semantic** tokens and Mantine scale keys from the binding map. They do not read primitives like `blue.6` for meaning ("danger", "selected").

## Single theme file

| Rule | Detail |
| ---- | ------ |
| Owner | One `createTheme` call at the binding theme path; one provider mount (or a binding-declared scoped provider) |
| Generated tokens | If tokens are generated (e.g. from a design-tool export), edit the generator input, not the output |
| Custom palette | Every `theme.colors` entry is a 10-shade tuple. `colorsTuple('#hex')` builds a flat tuple; use a real scale for colors that need shades |
| Primary | `primaryColor` names a key in `theme.colors`. `primaryShade` may be `{ light, dark }` |
| Contrast helper | `autoContrast` / `luminanceThreshold` exist in recent v7+; verify via `@fe-mantine` before relying on them |

```ts
export const theme = createTheme({
  primaryColor: 'brand',
  primaryShade: { light: 6, dark: 7 },
  colors: { brand: brandScale, danger: dangerScale },
  spacing: { xs: rem(8), sm: rem(12), md: rem(16), lg: rem(24), xl: rem(32) },
  other: { surfaceRadius: 'md' },
});
```

Values above are illustrative; the binding token map owns real ones.

## Semantic tokens

| Need | Mechanism |
| ---- | --------- |
| Non-CSS values (a default radius key, a density flag) | `theme.other`, read with `useMantineTheme()` |
| CSS values that differ per scheme (surface, border, muted text) | `cssVariablesResolver` on `MantineProvider` returning `{ variables, light, dark }`. With a scoped `cssVariablesSelector`, `light`/`dark` maps apply only if `getRootElement` returns the scope element ([scoped provider rule](color-scheme-and-contrast.md#setup)); otherwise use `light-dark()` / `@mixin dark` |
| A palette name that switches by scheme | `virtualColor` ([color-scheme-and-contrast](color-scheme-and-contrast.md)) |
| Built-in roles | Prefer existing `--mantine-color-body`, `--mantine-color-text`, `--mantine-color-dimmed`, `--mantine-color-default-border` before adding a custom var |

```ts
const resolver: CSSVariablesResolver = (theme) => ({
  variables: { '--app-radius-surface': theme.radius.md },
  light: { '--app-color-surface': theme.white },
  dark: { '--app-color-surface': theme.colors.dark[6] },
});
```

Prefix custom vars with a product prefix from the binding (`--app-*`), never `--mantine-*`.

## Spacing tiers → Mantine keys

`@dx-ui` tiers are semantic; the binding fixes the key. Typical shape:

| dx-ui tier | Meaning | Mantine key (binding decides) |
| ---------- | ------- | ----------------------------- |
| T0 | Same unit | e.g. `xs` |
| T1 | Related blocks | e.g. `md` |
| T2 | Section break | e.g. `lg` |

Filled example: [project-binding-compliance-mantine § spacing](../../dx-ui/references/examples/project-binding-compliance-mantine.md#spacing-ant--mantine). Illustrative only.

## Feature-level rules

| Avoid | Do instead |
| ----- | ---------- |
| Hex, `rgb()`, raw px in feature TSX/CSS | Theme key (`gap="md"`), `var(--mantine-spacing-md)`, semantic `--app-*` var |
| `theme.colors.red[6]` to mean "error" | Semantic var or `color="danger"` mapped in theme |
| New token added inside a feature file | Add to theme file + binding token map, same PR |
| Second `createTheme` / `mergeThemeOverrides` in a feature | Binding-declared scoped provider only |
| Arbitrary `rem(13)` to "look right" | Nearest scale step; ±1 step per `@dx-ui` optical rule |
| Using `theme.other` for CSS values that change per scheme | `cssVariablesResolver` |
