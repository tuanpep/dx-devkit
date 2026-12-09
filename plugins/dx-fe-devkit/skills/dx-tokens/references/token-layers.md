# Token layers

Three layers. A token may only reference its own layer or the one below.

| Layer | What it holds | Example (Ant name / DTCG-style name) | Who may consume |
| ----- | ------------- | ------------------------------------ | --------------- |
| **Primitive** | Raw palette steps and scales. No meaning | `blue-6`, `gray-9`, `size-2` (8) | Only the semantic layer |
| **Semantic** (alias) | A role: what the value is *for* | `colorBgContainer`, `colorTextSecondary`, `colorPrimary` | Features, components, themes |
| **Component** | A role scoped to one component, only when semantic tokens cannot express it | `Table.headerBg`, `Button.primaryShadow` | That component's wrapper |

Ant mapping: seed token (`colorPrimary`, `fontSize`) → map token (derived palette, size steps) → alias token (role-named, e.g. `colorLink`); component tokens are separate overrides under `components`. Algorithms (default, dark, compact) expand seeds into map tokens ([customize-theme](https://ant.design/docs/react/customize-theme)). For a non-Ant source, primitives ≈ seed/map, semantic ≈ alias.

## Rules

1. **Features consume semantic or component tokens.** Never a primitive, never raw hex/rgb/hsl, never raw px for spacing or radius ([governance-and-audit](governance-and-audit.md)).
2. **Name by role, not by value.** `colorTextSecondary`, not `gray65` or `lightGrey`. A rename of the value must not force a rename of the token.
3. **Component tokens are the exception.** Add one only after a semantic token fails twice, and record why in the token description (`$description` in DTCG).
4. **Status roles come in sets.** Per status: text, fill, border, background tint, and text-on-fill. Each set is measured as pairs ([color-and-contrast](../../dx-ui/references/color-and-contrast.md)).
5. **Derive state tokens by default, then measure.** Recheck the rendered hover and active pairs after a base change. If a derived state fails, fix its role in the bound source, not in a feature.
6. **Theme-dependent values are semantic.** Anything that differs in dark mode (surfaces, text steps, borders, shadows) is a semantic token. Primitives never switch by mode.

## `@dx-ui` role → token

Names below are Ant defaults. The binding records the project's actual names.

| `@dx-ui` role | Semantic token (Ant) | Contrast contract |
| ------------- | -------------------- | ----------------- |
| Canvas | `colorBgLayout` | Surfaces on it distinguishable |
| Surface | `colorBgContainer` | Base for text pairs |
| Elevated | `colorBgElevated` + `boxShadowSecondary` | Dark mode lifts the fill |
| Border | `colorBorder`, `colorBorderSecondary` | 3:1 where it alone identifies a control (1.4.11) |
| Text primary (0.88) | `colorText` | ≥4.5 |
| Text secondary (0.65) | `colorTextSecondary` | ≥4.5, including meta |
| Text tertiary (0.45) | `colorTextTertiary` | Not for normal-size visible text. Eligible large text only, with measured ≥3:1 on the actual background |
| Disabled (0.25) | `colorTextDisabled` | Exempt |
| Placeholder | `colorTextPlaceholder` | ≥4.5. Default is the 0.25 step: remap |
| Primary fill / link text | `colorPrimary`, `colorLink` (separate roles) | Button label on fill and link text on its surface each ≥4.5:1 in default, hover and active states |
| Focus ring | `colorPrimaryBorder` / `controlOutline` or project token | ≥3:1 on every surface |
| Status | `colorSuccess`, `colorWarning`, `colorError`, `colorInfo` sets | Text-on-fill and text-on-white measured |
| Preset hues | `blue`, `gold`, … | Tags and charts only |

## Spacing and shape tiers

`@dx-ui` [spacing-hierarchy](../../dx-ui/references/spacing-hierarchy.md) fixes the meaning. The token holds the value.

| Tier | Meaning | Ant token (8/16/24 reference) | Binding records |
| ---- | ------- | ----------------------------- | --------------- |
| T0 | Same unit | `paddingXS` / `marginXS` (8) | Project token or Mantine key |
| T1 | Related blocks | `padding` / `margin` (16) | |
| T2 | Section break | `paddingLG` / `marginLG` (24) | |

Radius: `borderRadius`, `borderRadiusSM`, `borderRadiusLG`. Motion: `motionDurationFast/Mid/Slow` plus named easings ([motion-feedback](../../dx-ui/references/motion-feedback.md)). Keep the step family fixed. Do not add one-off off-grid values.

## When a role is missing

1. Check the bound theme for an existing semantic token. Reuse it.
2. If none fits, add one semantic token at the right layer, named by role, with a description. Do not add a component token first.
3. Add its pairs to the contrast record and a story ([storybook-contract](storybook-contract.md)).
4. Never invent a token in a feature file to unblock a PR. Ask the approver ([governance-and-audit](governance-and-audit.md)).
