# Governance and audit

## Change classes and approval

| Class | Example | Approver (binding names the role) | Required evidence |
| ----- | ------- | --------------------------------- | ----------------- |
| Value change | Darken primary seed | Design owner + one FE reviewer | Re-measured pairs, baseline diff |
| New token | Add `colorBgSubtle` | Token owner | Layer, role, description, story |
| Rename / removal | `colorTextHint` → `colorTextSecondary` | Token owner + consumers' leads | Migration list, deprecation window |
| New brand / mode | Dark mode, tenant theme | Design owner + a11y owner | Full contrast record for the new set |
| Component-token override | `Table.headerBg` | Token owner | Why semantic tokens fail |

A feature PR never changes tokens as a side effect. Token changes ship in their own PR or a clearly separated commit.

## Contrast re-check (every token change)

1. List the pairs the changed token touches: text on surface, text on fill, UI boundary, focus indicator, all states, light and dark, every brand.
2. Measure in a real browser (Playwright + axe, or devtools). jsdom cannot compute contrast ([color-and-contrast § Measure](../../dx-ui/references/color-and-contrast.md#measure)).
3. Record each pair: foreground, background, ratio, state, theme.
4. Thresholds are not rounded: 4.49:1 fails. Use 4.5 text, 3 non-text.
5. Store the record where the binding says (PR description, `docs/`, or a generated report).

Pair record row:

| Foreground token | Background token | State | Theme | Ratio | Pass |
| ---------------- | ---------------- | ----- | ----- | ----- | ---- |
| `colorTextLightSolid` | `colorPrimary` | default | light | 4.62 | yes |

## Deprecation

1. Mark the old token deprecated (DTCG `$deprecated` with the replacement, or a comment/JSDoc `@deprecated` in the TS object).
2. Keep it aliased to the replacement for the window the binding sets (e.g. one minor release).
3. Lint warns on use. After the window, remove it and bump major.
4. Never repurpose a token name with a different meaning.

## Lint for raw values in features

| Option | Catches | Notes |
| ------ | ------- | ----- |
| Stylelint `color-no-hex` + `declaration-property-value-disallowed-list` | Hex/rgb/hsl in CSS and CSS-in-JS (with a syntax plugin) | Allow `var(--…)` and `theme()` only |
| ESLint `no-restricted-syntax` / `no-restricted-properties` | Hex literals or `style={{ color: '#…' }}` in TSX | Regex on string literals `#[0-9a-fA-F]{3,8}` |
| Raw px for spacing/radius | `padding: 13px`, `gap: 12px` in features | Allow `0`, `1px` hairlines, `100%`, media queries |
| `rg` fallback in CI | Quick audit when no linter fits | `rg -n "#[0-9a-fA-F]{3,8}\b" src/features` (tune per repo) |

Scope the rule to `features/**` and feature `ui/`. The theme and generated folders are exempt by path.

### Allowed exceptions

Recorded in the binding with owner and reason; each uses an inline disable that cites the entry.

- Brand logos and third-party embed colors.
- Charts needing a palette outside the preset hues (still via a chart token set).
- Print stylesheets or email HTML with no CSS variables.
- Tests and Storybook fixtures that assert a specific value.

## Drift report

Run on a schedule (e.g. weekly CI job) and before a theme release.

| Check | Method |
| ----- | ------ |
| Raw hex/px count in features | Lint or `rg` count, trend vs last run |
| Generated output matches source | Regenerate and diff |
| Tokens unused | Grep consumers. Candidates for deprecation |
| Tokens used outside their layer | Features importing primitives |
| Contrast record stale | Token changed after last recorded pair |
| Story coverage | Roles/states without a story ([storybook-contract](storybook-contract.md)) |

Report: counts, new offenders (file:line), owner, due date. Zero new offenders is the gate. Existing offenders get a ticket, not a silent allowlist.

Theme-related scorecard rows: `@dx-ui` [design-review-scorecard](../../dx-ui/references/design-review-scorecard.md) (rows 9 and 16).
