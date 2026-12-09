# Accessibility — enterprise floor (WCAG 2.1 AA)

Floor: WCAG 2.1 AA (current legal baseline in most jurisdictions). Target: WCAG 2.2 AA — adds [2.4.11 Focus Not Obscured](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html) (sticky headers, toasts, drawers must not hide the focused element) and [2.5.8 Target Size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) (see the [size and spacing check](wcag-22-and-aria-patterns.md#wcag-22-additions-aaa)). Ratios come from WCAG; Ant [contrast](https://ant.design/docs/spec/contrast) covers visual hierarchy only. Index: [ant-spec-index](ant-spec-index.md).

Full 2.2 criteria table, widget keyboard/ARIA patterns, live regions: [wcag-22-and-aria-patterns](wcag-22-and-aria-patterns.md). Repeatable screen-reader pass: [screen-reader-script](screen-reader-script.md).

## Non-negotiables

| Requirement | Implementation |
| ----------- | -------------- |
| Contrast | 4.5:1 all text (incl. secondary, helper, placeholder); 3:1 large text, the boundary or fill that identifies a control, state and focus indicators. Disabled text exempt. Details: [color-and-contrast](color-and-contrast.md) |
| Keyboard | All actions reachable; visible focus |
| Labels | Programmatic name for every control |
| Status | Not color-only |
| Structure | Headings in order; landmarks |
| Motion | Respect `prefers-reduced-motion` |

## Keyboard patterns

| Widget | Keys |
| ------ | ---- |
| Button | Enter, Space |
| Menu | Arrows, Escape close |
| Dialog | Focus trap, Escape dismiss if non-destructive cancel allowed |
| Table scroll region | Tab to region; arrows scroll when focused |

## Tables

- Header cells associated with data cells.
- Sort controls operable and announced.

## Forms

- `aria-invalid` + error text linked via `aria-describedby`.
- Required state not conveyed by color alone.

## Overlays

- Focus moves into dialog on open; on close returns to the trigger, or to a logical next target if the trigger no longer exists or the workflow calls for it.
- Do not trap without Escape path when cancel is valid.

## Testing (minimum)

1. Tab through primary flow in a development build.
2. Zoom 200%—content reflows, no loss of function.
3. One screen reader spot-check on list + dialog if new overlay pattern: [screen-reader-script](screen-reader-script.md).
4. Contrast measured in a real browser (axe or devtools), not jsdom — [color-and-contrast](color-and-contrast.md).

These checks are a starting point, not proof of WCAG conformance; record what was actually tested and arrange a full evaluation when a conformance claim is needed.

Record manual verification steps in the product’s own ship checklist (project binding).

## References

[color-and-contrast](color-and-contrast.md) (contrast, color use), [visual-foundations](visual-foundations.md) (type), Ant [contrast](https://ant.design/docs/spec/contrast), W3C [non-text contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) and [modal dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/).
