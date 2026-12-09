# Color scheme and contrast (Mantine)

Criteria: `@dx-ui` [visual-foundations § dark/themes](../../dx-ui/references/visual-foundations.md#dark--themes) (three surface layers, semantic roles) and [accessibility-wcag](../../dx-ui/references/accessibility-wcag.md) (contrast, forced colors, focus). This file is the Mantine v7–v9 implementation. Prop names: verify via `@fe-mantine`.

## Setup

| Piece | Detail |
| ----- | ------ |
| `MantineProvider defaultColorScheme` | `'light'`, `'dark'` or `'auto'` per binding. Light-only products set `'light'` and say so in binding |
| `ColorSchemeScript` | In document `<head>` (same `defaultColorScheme`) to avoid a wrong-scheme flash on load. SPA: in `index.html` equivalent or root |
| Persistence | Default local storage manager; custom `colorSchemeManager` only if binding stores scheme on the profile |
| Toggle | `useMantineColorScheme()` → `setColorScheme` / `toggleColorScheme` / `clearColorScheme` |
| Read resolved scheme | `useComputedColorScheme('light')` when JS truly needs it (charts, canvas). Not for styling |
| Attribute | Mantine sets `data-mantine-color-scheme` on the element returned by `MantineProvider` `getRootElement` (default `document.documentElement`, i.e. `<html>`). CSS reacts to it |
| Scheme vars | Resolver `light`/`dark` maps are emitted as `${cssVariablesSelector}[data-mantine-color-scheme="dark"]` — they apply only when the attribute sits **on** the `cssVariablesSelector` element |

**Scoped provider rule** (`cssVariablesSelector` other than `:root`, e.g. an MF scope class): either set `getRootElement` to return the scope element, or do not rely on `cssVariablesResolver` `light`/`dark` maps there — use `light-dark()` / `@mixin dark` (they match any descendant of the attributed element, so they still work with `<html>`). Verify via `@fe-mantine`.

Option 1 caveats: the attribute leaves `<html>`, so portaled content outside the scope (e.g. a sibling portal root) loses resolver `light`/`dark` vars **and** `@mixin dark` / `light-dark()` rules — render portals inside the scope (theme-level `Portal` defaults or component `portalProps` target; verify props via `@fe-mantine`) or mirror the attribute onto the portal root. `ColorSchemeScript` only sets `<html>`, so set the attribute on the scope element before first paint, or accept option 2.

## Styling per scheme

| Need | Mechanism |
| ---- | --------- |
| One property differs | `light-dark(lightValue, darkValue)` in CSS module (postcss-preset-mantine) |
| Block of rules differs | `@mixin light { … }` / `@mixin dark { … }` |
| Palette name that switches | `virtualColor({ name: 'surfaceAccent', light: 'blue', dark: 'cyan' })` in `theme.colors` |
| Semantic role vars | `cssVariablesResolver` `light` / `dark` maps ([tokens-and-theme](tokens-and-theme.md)). Scoped provider: see scoped provider rule above |
| Hide per scheme | `lightHidden` / `darkHidden` — need global classes; otherwise CSS mixins |

```css
.panel {
  background: var(--app-color-surface);
  border-color: light-dark(var(--mantine-color-gray-3), var(--mantine-color-dark-4));
}
```

## Surface layers

Map `@dx-ui` roles once, in the theme, for each shipped scheme:

| dx-ui role | Typical var (binding names it) | Dark rule |
| ---------- | ------------------------------ | --------- |
| Canvas | `--mantine-color-body` or `--app-color-canvas` | Darkest |
| Surface | `--app-color-surface` | One step lighter than canvas |
| Elevated | `--app-color-elevated` + `shadows.*` | Lighter again; shadows weaker in dark, so keep a border |
| Border | `--mantine-color-default-border` / `--app-color-border` | Visible on both surface and canvas |
| Text primary / muted | `--mantine-color-text` / `--mantine-color-dimmed` | Re-check contrast; muted often fails in dark |

Features use the role var, never a scheme branch.

## Forced colors (Windows high contrast)

| Rule | Detail |
| ---- | ------ |
| Focus | Outline-based focus (Mantine default ring is an outline; `theme.focusRing` controls when it shows). Do not replace with `box-shadow`-only rings |
| Custom selected/active states | Add a border or outline, not only a background |
| Overrides | `@media (forced-colors: active) { … }` with system colors (`Highlight`, `CanvasText`, `ButtonText`) |
| Icons as state | `currentColor`; review `forced-color-adjust` per case |
| Check | DevTools forced-colors emulation: focus ring, selected row, checkbox/radio, status chips visible |

## Contrast and status

| Rule | Detail |
| ---- | ------ |
| Both schemes | 4.5:1 body text, 3:1 large text and UI parts, in light **and** dark (if shipped) |
| Filled colors | Check text on `filled` variants per palette; `autoContrast` (recent v7+) helps but verify the result |
| `light` variant (v9) | v9 changed `light` variant colors to solid values (`v8CssVariablesResolver` restores the old ones). Re-check contrast after a v8 → v9 upgrade or resolver change. Verify via `@fe-mantine` |
| Status | Color plus text or icon; never color alone |
| Disabled | Still legible enough to identify; no contrast requirement, but not invisible in dark |

## Anti-patterns

| Avoid | Do instead |
| ----- | ---------- |
| `colorScheme === 'dark' ? '#222' : '#fff'` in TSX | `light-dark()` / semantic var |
| Dark palette hex scattered in features | Theme `cssVariablesResolver` `dark` map |
| Shipping dark without `ColorSchemeScript` | Script in head with matching default |
| Only checking light mode | Contrast + screenshot check per shipped scheme |
| `outline: none` with a `box-shadow` ring | Keep or restyle the outline |
| Status chip distinguished by hue alone | Label or icon + color |
