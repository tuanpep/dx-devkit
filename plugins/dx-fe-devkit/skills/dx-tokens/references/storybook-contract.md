# Storybook contract

Storybook (or a bound equivalent) is the component contract for tokens: each primitive shows each state under each theme, so contrast, a11y, and visual checks have something stable to run against. Optional; the binding says whether it exists.

## Stories required

| Per | Stories |
| --- | ------- |
| Primitive (button, input, select, tag, alert, table row, link, tabs) | default, hover, focus-visible, active, disabled, read-only, error, loading, selected |
| Status component | one per status (success, warning, error, info) with text and icon |
| Theme | light and dark; every brand/tenant theme the binding lists; compact if shipped |

States that need pointer or focus use play functions or pseudo-state tooling so the state is captured, not hoped for. Disabled and read-only look different ([color-and-contrast § States](../../dx-ui/references/color-and-contrast.md#states)).

## What runs on stories

| Check | Tool options | Notes |
| ----- | ------------ | ----- |
| A11y / contrast | Storybook a11y addon (axe), or `@axe-core/playwright` against the story iframe | Contrast of computed colors in a real browser. Record pairs ([governance-and-audit](governance-and-audit.md)) |
| Visual | Storybook visual tests via Chromatic (cloud, per Storybook docs), or Playwright `toHaveScreenshot` on story URLs | See `@fe-testing` [visual-regression](../../fe-testing/references/visual-regression.md) |
| Interaction | Storybook Vitest addon / play functions | Behavior stays in RTL integration tests ([test-levels](../../fe-testing/references/test-levels.md)) |

## Rules

1. **Stories use the real theme provider and generated tokens.** No second copy of the theme for Storybook.
2. **Never bundled into the app.** Storybook is a separate build and dev dependency. Nothing in `src/` imports stories or addons ([bundle-budgets](../../fe-performance/references/bundle-budgets.md)).
3. **Deterministic stories.** Fixed data, no `Date.now()`, no random ids, animations settled ([visual-regression](../../fe-testing/references/visual-regression.md)).
4. **Colocate** stories with the primitive (`Button.stories.tsx`) per the module's file layout (`@fe-architecture`, `@fe-naming`).
5. **A token change updates stories in the same PR** when a state or role is added or removed.
6. **Stories are not the contrast proof.** They are the stable surface where the measurement runs. Real screens still use the screen-level checks.

## Theme matrix

Use a decorator or global that switches the provider theme. Keep the matrix small: primitives × (light, dark) in CI on every PR; extra brands on token PRs and nightly, to bound baseline count.
