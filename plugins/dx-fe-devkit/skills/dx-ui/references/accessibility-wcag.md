# Accessibility — enterprise floor (WCAG 2.2 AA)

Floor: WCAG 2.2 AA for signed-in, data-dense admin apps. Ant [contrast](https://ant.design/docs/spec/contrast) covers visual hierarchy; WCAG sets contrast ratios.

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

## New in 2.2 (AA)

| SC | Requirement | Admin-app impact |
| -- | ----------- | ---------------- |
| 2.4.11 Focus Not Obscured (Minimum) | Focused element not fully hidden by author content | Sticky headers, footers, bulk-action bars, toolbars and non-modal drawers; set `scroll-padding` to their height |
| 2.5.7 Dragging Movements | Single-pointer alternative to every drag | Column/row reorder, kanban, sliders: add move up/down buttons or a "Move to…" menu; keyboard move |
| 2.5.8 Target Size (Minimum) | 24×24 CSS px, or 24 px spacing circle that does not overlap other targets | Dense table row actions and icon buttons: keep hit area ≥24 px or space them; inline text links exempt |
| 3.2.6 Consistent Help | If help (contact, docs, chat) exists across pages, same relative place | Keep help entry in a fixed app-shell slot |
| 3.3.7 Redundant Entry | Do not re-ask info already given in the same process | Multi-step flows prefill or offer selection ([multi-step-flows](multi-step-flows.md)) |
| 3.3.8 Accessible Authentication (Minimum) | No cognitive function test without alternative | Allow paste and password managers; no puzzle CAPTCHAs; OTP fields accept paste |

4.1.1 Parsing is obsolete in 2.2 — do not cite it; markup validity issues surface through name/role/value (4.1.2).

## Keyboard patterns (WAI-ARIA APG)

| Widget | Keys / focus model |
| ------ | ------------------ |
| Button | Enter, Space |
| Tabs | Tab into active tab; Left/Right move (roving tabindex); Home/End. Auto-activate on arrow when panels are cheap; manual (Enter/Space) when panel load is slow |
| Combobox / autocomplete | Down opens list; Up/Down move option (`aria-activedescendant`); Enter selects; Escape closes, then clears; focus stays in input |
| Listbox | Up/Down, Home/End, type-ahead; multi-select: Space toggles, Shift+arrows extend |
| Menu / menubar | Arrows move; Enter/Space activates; Escape closes and returns focus to trigger; type-ahead |
| Tree | Up/Down move; Right expands/enters child; Left collapses/goes to parent; Home/End; `*` expands siblings (bulk nav) |
| Data grid | Only when cells are interactive (inline edit, per-cell actions): arrows move cell, Enter/F2 edit, Escape exits. Read-only data → plain `table` with Tab to row actions |
| Disclosure / accordion | Enter/Space toggles; `aria-expanded` on header button; optional Up/Down between headers |
| Date picker dialog | Opens as dialog; arrows move day, PageUp/PageDown month, Home/End week; Enter selects; Escape returns focus to input; typed entry always allowed |
| Dialog | Focus trap, Escape dismiss if non-destructive cancel allowed |
| Table scroll region | Tab to region; arrows scroll when focused |

**Roving tabindex vs `aria-activedescendant`.** Roving tabindex (one item `tabindex="0"`, rest `-1`, move DOM focus) suits tabs, toolbars, trees and grids where each item is a real focus target and scrolls into view natively. `aria-activedescendant` keeps DOM focus on a container or input and points at the active option; use it when focus must stay in a text input (combobox) or for large virtualized lists. Do not mix both in one widget; the active item must be visible and scrolled into view either way.

## App shell

- Skip link as first focusable element → `main`.
- Landmarks: `banner` (header), `navigation` (side/top nav; label each if more than one), `main` (one), `complementary` (detail side panel).
- SPA route change: update `document.title` (`Page — Entity — App`), move focus to the main heading or `main` region (`tabindex="-1"`). Do not leave focus on a removed nav link.

## Status messages (SC 4.1.3)

| Politeness | Use for |
| ---------- | ------- |
| `status` / polite | Toasts, "Saved", filter result counts, async table refresh done |
| `alert` / assertive | Blocking errors only (submit failed, session expired) |

- Live region exists in DOM before content changes; inject text, not the region.
- Debounce counts; never announce every keystroke.
- Visual rules: [notifications-and-messaging](notifications-and-messaging.md), [feedback-states](feedback-states.md).

## Tables

- Header cells associated with data cells.
- Sort controls operable and announced.

## Forms

- `aria-invalid` + error text linked via `aria-describedby`.
- Required state not conveyed by color alone.
- Long forms: on failed submit render an error summary at top, move focus to it, link each item to its field.
- Implementation: [fe-forms i18n-and-accessibility](../../fe-forms/references/i18n-and-accessibility.md); UX: [forms-validation-ux](forms-validation-ux.md).

## Forced colors (Windows high contrast)

- Background-color and `box-shadow` are dropped; focus and selection need `outline` or `border` (transparent outline survives as system color).
- Icons conveying state: `currentColor` or `forced-color-adjust` reviewed per case.

## Overlays

- Focus moves into dialog on open; on close returns to the trigger, or to a logical next target if the trigger no longer exists or the workflow calls for it.
- Do not trap without Escape path when cancel is valid.

## Testing (minimum)

1. Tab through primary flow in a development build.
2. Zoom 200%—content reflows, no loss of function.
3. One screen reader spot-check on list + dialog if new overlay pattern: [screen-reader-script](screen-reader-script.md).
4. Check focus near sticky UI, target size and spacing, and non-drag alternatives using [WCAG 2.2 additions](wcag-22-and-aria-patterns.md#wcag-22-additions-aaa).
5. Spot-check focus and selection in forced-colors mode; for reflow see [WCAG 1.4.10](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html).
6. Contrast measured in a real browser (axe or devtools), not jsdom — [color-and-contrast](color-and-contrast.md).

These checks are a starting point, not proof of WCAG conformance; record what was actually tested and arrange a full evaluation when a conformance claim is needed.

Record manual verification steps in the product’s own ship checklist (project binding). Test hooks: [fe-testing accessibility-testing](../../fe-testing/references/accessibility-testing.md).

## References

[color-and-contrast](color-and-contrast.md) (contrast, color use), [visual-foundations](visual-foundations.md) (type), Ant [contrast](https://ant.design/docs/spec/contrast), W3C [non-text contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) and [modal dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/).
