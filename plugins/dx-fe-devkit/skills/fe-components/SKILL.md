---
name: fe-components
description: >-
  Mantine-first component implementation: wrapper and prop APIs, design tokens,
  MantineProvider/createTheme, theme.other, --mantine-* CSS variables, Styles
  API (classNames/styles/vars), Component.extend defaults, CSS modules with
  postcss-preset-mantine, light/dark color scheme, virtualColor, forced colors.
  Binding fe-components. Use when building or changing shared components,
  theme files, tokens, styling, or dark mode in a Mantine v7–v9 repo.
---

# FE components (Mantine-first)

Binding: [repo-binding](../fe-kit/references/repo-binding-template.md#components-and-theme-fe-components) via `@fe-kit` [resolve-binding](../fe-kit/references/resolve-binding.md). API lookup and version checks: `@fe-mantine`. Where files live: `@fe-architecture` [module-ui-component-packages](../fe-architecture/references/module-ui-component-packages.md).

Token source, generation, and change governance belong to `@dx-tokens`; this skill maps the bound tokens into Mantine themes and components.

## Scope

| In | Out |
| -- | --- |
| Props, variants, controlled/uncontrolled, wrappers over Mantine | What "good" looks like (dx-ui criteria) |
| Theme file, token tiers, `theme.other`, CSS variables | Mantine prop lookup, MCP setup (`@fe-mantine`) |
| CSS modules, Styles API, `Component.extend` defaults | Folder placement, package extraction (`@fe-architecture`) |
| Light/dark, `virtualColor`, forced colors, contrast checks | Non-Mantine stacks (Ant, MUI, Tailwind, shadcn, Emotion-era Mantine ≤ v6) |

**Versions:** Mantine v7–v9 (CSS-modules era). `createStyles`, `sx`, Emotion and `MantineProvider` `withNormalizeCSS`/`withGlobalStyles` are v6 APIs; in a v7+ repo they are anti-patterns. v9 requires React 19.2 and changed `light` variant colors to solid values (`v8CssVariablesResolver` restores them) — re-check contrast on upgrade. Version-sensitive APIs below say "verify via `@fe-mantine`".

## Workflow

| Step | Action |
| ---- | ------ |
| 0 | Resolve binding: theme file, wrappers dir, token map, schemes shipped, global classes, CSS layer, verify commands ([schema](references/project-binding-schema.md)) |
| 1 | Read installed `@mantine/*` major via `@fe-mantine`. v6 or mixed: stop and report |
| 2 | Pick the level: theme default (`Component.extend`) → shared wrapper → feature CSS module → inline `style`. Use the highest level that owns the decision once |
| 3 | Values come from tokens: `theme.*` keys, `--mantine-*` vars, or semantic vars from the theme. No hex/px literals in features |
| 4 | Check both shipped color schemes and forced colors when color, border or focus changes |
| 5 | Run binding gates from the [verify matrix](../fe-kit/references/verify-matrix.md). Missing command: report it, do not invent |

## Read by task

| Task | Read |
| ---- | ---- |
| New shared component, wrapper, variant prop, `ref`/`component` | [component-api](references/component-api.md) |
| Add or rename a token, palette, `theme.other`, CSS variable resolver | [tokens-and-theme](references/tokens-and-theme.md) |
| CSS module, Styles API selector, theme defaults, layers, responsive | [styling](references/styling.md) |
| Dark mode, scheme toggle, surface layers, high contrast | [color-scheme-and-contrast](references/color-scheme-and-contrast.md) |
| Fill or audit the repo binding | [project-binding-schema](references/project-binding-schema.md) |

## Agent rules

1. **One theme owner.** Edit the binding theme file. Features never call `createTheme` or mount a second `MantineProvider` unless binding declares a scoped provider.
2. **Tokens before values.** Semantic tokens from the theme; Mantine keys (`'md'`, `'blue.6'`) only through the binding token map.
3. **Thin wrappers.** Domain wrappers fix product decisions and pass the rest through. Do not re-export Mantine primitives or mirror every prop.
4. **Defaults in theme.** Product-wide prop or class defaults go in `Component.extend`, not repeated at call sites.
5. **Selectors via Styles API.** Target `classNames`/`styles` keys and `data-*` attributes. Do not target `.mantine-*` classes or internal DOM from feature CSS.
6. **Both schemes, every time.** Color work is done when light, dark (if shipped) and forced colors pass contrast and focus checks.
7. **Unsure prop = look it up.** Confirm props and selectors via `@fe-mantine` against the installed version. Do not invent props.

## Cross-skill and out of scope

| Topic | Skill |
| ----- | ----- |
| Visual criteria: surface layers, spacing tiers, color roles | `@dx-ui` [visual-foundations](../dx-ui/references/visual-foundations.md), [spacing-hierarchy](../dx-ui/references/spacing-hierarchy.md) |
| Focus, contrast, forced-colors criteria | `@dx-ui` [accessibility-wcag](../dx-ui/references/accessibility-wcag.md) |
| Mantine props, MCP, docs version | `@fe-mantine` |
| Folder, package, public entry | `@fe-architecture` [module-ui-component-packages](../fe-architecture/references/module-ui-component-packages.md), [module-shell-ui-segmentation](../fe-architecture/references/module-shell-ui-segmentation.md) |
| Component and prop names | `@fe-naming` [hooks-and-components](../fe-naming/references/hooks-and-components.md) |
| Form field bridges (RHF + Mantine inputs) | `@fe-forms` |
| a11y tests, axe | `@fe-testing` |

Example filled binding (illustrative, not a default): [project-binding-compliance-mantine](../dx-ui/references/examples/project-binding-compliance-mantine.md).

Out of scope: non-Mantine design systems, Mantine ≤ v6, building a published component library, marketing/brand theming, icon set design.

## Anti-patterns

| Avoid | Do instead |
| ----- | ---------- |
| `createStyles`, `sx`, `@emotion/*` in a v7–v9 repo | CSS module + Styles API |
| `color="#1c7ed6"` or `padding: 13px` in a feature | Theme key or semantic CSS variable |
| Boolean prop pile (`primary`, `danger`, `small`) | One `variant` / `size` union |
| Wrapper re-exporting all of `@mantine/core` | Import Mantine directly; wrap only for domain decisions |
| `.mantine-Button-root { … }` in feature CSS | `classNames` on the component or `Button.extend` in theme |
| Dark mode via `if (colorScheme === 'dark')` color branches | `light-dark()`, `@mixin dark`, `virtualColor`, scheme-aware vars |
| Focus style via `box-shadow` only | `outline`-based focus that survives forced colors |
