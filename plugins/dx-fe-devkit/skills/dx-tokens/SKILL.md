---
name: dx-tokens
description: >-
  Design-token system for React admin apps: primitive/semantic/component layers,
  single source and generate command, CSS variables or theme object, dark and
  multi-brand theming, token change governance, raw-hex/px lint, Storybook state
  contract. Binding dx-tokens. Use for theme edits, brand or contrast fixes at
  token level, token naming, drift, or generated theme files.
---

# DX tokens (design-token pipeline and theming governance)

Binding: [repo-binding](../fe-kit/references/repo-binding-template.md#design-tokens-dx-tokens) via `@fe-kit` [resolve-binding](../fe-kit/references/resolve-binding.md). `@dx-ui` owns what good looks like (roles, contrast, spacing tiers). This skill owns the token system that implements it.

## Principles

1. **One source** — tokens come from one bound source (Ant seed + algorithm, DTCG JSON, or design-tool export). Generated output is never hand-edited ([pipeline-and-source](references/pipeline-and-source.md)).
2. **Three layers** — primitive → semantic → component. Features consume semantic or component tokens only ([token-layers](references/token-layers.md)).
3. **Fix at the lowest shared layer** — a contrast or brand fix changes the seed or semantic token once, then regenerates. Never per component ([token-layers](references/token-layers.md), `@dx-ui` [color-and-contrast](../dx-ui/references/color-and-contrast.md)).
4. **Every token change is re-measured** — contrast pairs in light and dark, then visual baselines ([governance-and-audit](references/governance-and-audit.md)).
5. **Enforced, not advised** — lint or grep for raw hex/px in features, with recorded exceptions ([governance-and-audit](references/governance-and-audit.md)).
6. **States live in stories** — one story per primitive and state, never in the app bundle ([storybook-contract](references/storybook-contract.md)).

## Read by task

| Situation | Read |
| --------- | ---- |
| Name or place a token, map `@dx-ui` roles and T0/T1/T2 | [token-layers](references/token-layers.md) |
| Source format, generate command, output location, versioning, dark, multi-brand | [pipeline-and-source](references/pipeline-and-source.md) |
| Who approves, contrast re-check, deprecation, lint, drift report | [governance-and-audit](references/governance-and-audit.md) |
| Stories per primitive/state, a11y and visual checks | [storybook-contract](references/storybook-contract.md) |
| Fill the repo binding | [project-binding-schema](references/project-binding-schema.md) |
| Footguns | [anti-patterns](references/anti-patterns.md) |
| Worked change: darken primary to pass 4.5:1 | [darken-primary-example](references/examples/darken-primary-example.md) |

## Workflow

| Step | Action |
| ---- | ------ |
| 0 | Binding: source, generate command, output paths, consumption API, lint rule, approver |
| 1 | Classify the change: new role, value change, rename/removal, new brand/mode ([governance-and-audit](references/governance-and-audit.md)) |
| 2 | Edit the source at the lowest shared layer. Never the generated file |
| 3 | Run the one generate command. Commit source and generated output together ([pipeline-and-source](references/pipeline-and-source.md)) |
| 4 | Re-measure every affected text/UI/focus pair in light and dark, in a real browser. Record pairs (`@dx-ui` [color-and-contrast](../dx-ui/references/color-and-contrast.md#measure)) |
| 5 | Update stories if a state or role changed. Review and approve visual baselines (`@fe-testing` [visual-regression](../fe-testing/references/visual-regression.md)) |
| 6 | Token gate in [verify matrix](../fe-kit/references/verify-matrix.md#verify-matrix): regenerate-and-diff clean, lint clean, pairs recorded |

## Practice

For a contrast fix, locate the bound token source and record the failing pair. Adjust the affected role in the source, regenerate, and measure the rendered default, hover, and active text pairs in light and dark. Record the ratios and review the visual diff before accepting the change. See the [worked button and link example](references/examples/darken-primary-example.md).

## Cross-skill

| Topic | Skill |
| ----- | ----- |
| Role criteria, text steps, contrast ratios, dark rules | `@dx-ui` [color-and-contrast](../dx-ui/references/color-and-contrast.md), [visual-foundations](../dx-ui/references/visual-foundations.md), [spacing-hierarchy](../dx-ui/references/spacing-hierarchy.md) |
| Theme scorecard rows | `@dx-ui` [design-review-scorecard](../dx-ui/references/design-review-scorecard.md) |
| Mantine provider, `createTheme`, CSS variable selector | `@fe-mantine` |
| Visual baselines, deterministic rendering | `@fe-testing` [visual-regression](../fe-testing/references/visual-regression.md) |
| Axe and keyboard checks | `@fe-testing` [accessibility-testing](../fe-testing/references/accessibility-testing.md) |
| Storybook stays out of the app bundle | `@fe-performance` [bundle-budgets](../fe-performance/references/bundle-budgets.md) |
| Where generated theme files live | `@fe-architecture` |

## Out of scope

Marketing-site branding, icon/illustration asset pipelines, native (iOS/Android) token outputs, design-tool plugin authoring, choosing the brand palette itself (design decision, `@dx-ui`).

## External references

- [Ant Design — Customize theme](https://ant.design/docs/react/customize-theme) (seed/map/alias, algorithm, `cssVar`)
- [DTCG Format Module 2025.10](https://www.designtokens.org/tr/2025.10/format/) (Final Community Group Report, not a W3C Standard)
- [Style Dictionary](https://styledictionary.com/) (DTCG-aware build system)
- [Storybook — Visual tests](https://storybook.js.org/docs/writing-tests/visual-testing)
- [Playwright — Visual comparisons](https://playwright.dev/docs/test-snapshots)
