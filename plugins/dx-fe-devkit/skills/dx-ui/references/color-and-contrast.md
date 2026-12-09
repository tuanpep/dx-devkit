# Color use and contrast

Ant sources: [colors](https://ant.design/docs/spec/colors), [contrast](https://ant.design/docs/spec/contrast), [dark](https://ant.design/docs/spec/dark). Tokens: [design.md](https://ant.design/design.md). Index: [ant-spec-index](ant-spec-index.md).

## Scope and floor

Applies to every screen. Floor is WCAG 2.1 AA; target 2.2 AA ([accessibility-wcag](accessibility-wcag.md)). Ratios come from WCAG, not from Ant's contrast page (that page covers visual hierarchy, not ratios).

| Criterion | Rule |
| --------- | ---- |
| [1.4.3](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) text | 4.5:1, including placeholder text and text shown on hover/focus. Large text (≥24px, or ≥18.66px bold) 3:1 — at a 14px base this almost never applies |
| [1.4.11](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) non-text | 3:1 for the boundary or fill that identifies a control (when nothing else does), state indicators (selected, checked), focus indicators, meaningful graphics |
| [1.4.1](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) | Color is never the only channel |
| Exempt | Text in disabled components; logos; pure decoration. Secondary/helper text and brand colors are **not** exempt |

Thresholds are not rounded: 4.49:1 fails. Ratios below are **Ant defaults on white**. Compute them for the product's own theme and surfaces. APCA / WCAG 3 is a draft — informational only, never the conformance method.

## Color budget

Enterprise analog of 60-30-10. The 60-30-10 rule is a marketing/interior heuristic and is **not** used here.

| Layer | Allowed use |
| ----- | ----------- |
| Neutrals | Dominant: canvas, surfaces, text, borders |
| Primary hue | The one primary action, links, focus, selected nav, active tab |
| Semantic hues | Status and feedback only, paired with text or icon |
| Preset hues | Tags and charts only |

- ≤1 filled primary per decision surface.
- No decorative colored backgrounds, panels, or banners.
- Every color comes from a theme role, never raw hex in features.

## Text role → allowed use

Ant alpha steps on white.

| Step | Ratio | Allowed |
| ---- | ----- | ------- |
| 0.88 primary | 16.48 | Body, labels, values, headings |
| 0.65 secondary | 7.00 | Meta, timestamps, helper text, secondary column text |
| 0.45 tertiary | 3.36 (3.30 on #f5f5f5) | Not for normal-size visible text, even if secondary or optional. Use only for eligible large text that measures at least 3:1 on its actual background |
| 0.25 | 1.84 | Disabled only (exempt). Never placeholder text |

Placeholder text is text: 4.5:1. Ant's default placeholder uses the 0.25 step and fails; remap it in the binding, or drop the placeholder. Placeholder-as-label is already banned ([microcopy-voice](microcopy-voice.md)).

## Ant default traps

| Default | Ratio | Fix |
| ------- | ----- | --- |
| White on primary `#1677FF` (button fill) | 4.10 | Darker fill step, e.g. active `#0958D9` (6.16), or a darker seed. Shift hover and pressed steps with it so every state still passes. Set once in binding |
| Primary link text `#1677FF` on white | 4.10 | Adjust the link text role separately; verify default, hover and active on the actual surface |
| Inline link inside body text, color only | — | Underline, or ≥3:1 against surrounding text **plus** a non-color cue on hover/focus (1.4.1) |
| Primary hover `#4096FF` with white text | 2.99 | Hover must also pass: choose a hover step that stays ≥4.5 |
| White on warning `#faad14` | 1.90 | Dark text on warning fills |
| White on success `#52c41a` / error `#ff4d4f` | 2.27 / 3.27 | Dark text, or darker palette step for filled badges |
| Status as text on white: warning / success / error seeds | 1.90 / 2.27 / 3.27 | Darker palette step, or neutral text + colored icon/dot |
| Text 0.45 as caption/meta | 3.36 | Use 0.65 |
| Placeholder 0.25 | 1.84 | Remap to a passing step, or no placeholder |
| Input border `#d9d9d9` | 1.41 | Ensure 3:1 boundary, or another identifying cue (fill, label, underline) |

Success/warning/error seeds are the Ant default seed; confirm in your bound theme.

## States

| State | Rule |
| ----- | ---- |
| Hover | Text in hover state still ≥4.5 (a white label on a lighter hover fill is the usual failure). The hover tint itself is supplemental — no 3:1 needed |
| Focus | Author-styled indicator ≥3:1 against adjacent colors, on every surface it appears. Two-color or offset outline works on light and primary fills ([C40](https://www.w3.org/WAI/WCAG22/Techniques/css/C40)) |
| Selected row / nav | Tint plus a second cue (weight, marker, check); text stays ≥4.5 on the tint |
| Disabled | Exempt from 4.5:1, still distinguishable from enabled and from read-only |
| Error | Color + icon + text; border change alone is not enough |
| Read-only | Normal text contrast. Do not reuse disabled styling |

## Status and data

- Status = text + color, plus icon where scannable. Never hue alone.
- Tags/badges: label text meets 4.5:1 on its pastel fill. Tags never carry critical state.
- Highlighted table cells: text stays 4.5:1 on the highlight and the meaning has a non-color cue.
- Charts: categorical palette distinguishable without hue alone (direct labels, patterns, markers). Meaningful graphics ≥3:1 against background and adjacent segments, unless direct values or a data table carry the same information. Check lightness spread, not only hue, and run a colorblind simulation. See [dashboards-and-viz](dashboards-and-viz.md).

## Dark mode

- Remap via the theme algorithm, not by hand.
- Re-verify every text, UI, and focus pair. Passing in light proves nothing.
- No hardcoded light hex in features.

## Measure

- Measure in a real browser: Playwright + axe, or devtools contrast checker.
- jsdom unit tests cannot compute contrast.
- Record the pairs tested (foreground, background, ratio, state, theme).
- Spot checks are not conformance proof.

## Binding

Fix contrast at the **token** level (primary, text steps, border, placeholder), never per component. Record overrides once in the project binding: darker primary/link, text-role remap, status text steps, placeholder step, dark-mode verification. See [project-binding-template](project-binding-template.md). Features consume roles, not hex. Token mechanics (single source, generate command, layers, lint, drift): `@dx-tokens` [token-layers](../../dx-tokens/references/token-layers.md), [governance-and-audit](../../dx-tokens/references/governance-and-audit.md).

## Anti-patterns

| Avoid | Instead |
| ----- | ------- |
| 0.45 text for timestamps or hints | 0.65 |
| White text on default primary/warning/success fills | Darker fill or dark text |
| Colored status text only (green/red words) | Neutral text + icon/dot, or darker step |
| Two filled primaries on one surface | One primary, rest default/link |
| Colored panels for emphasis | Space, border, weight |
| Raw hex in components | Theme role |
| Light-theme ratios reused for dark | Re-measure |
| Disabled styling on read-only values | Normal text style |
| Contrast "checked" by eye | Measured pairs in a browser |
