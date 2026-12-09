# WCAG 2.2 additions and ARIA patterns for admin UI

Extends the floor in [accessibility-wcag](accessibility-wcag.md). Contrast: [color-and-contrast](color-and-contrast.md) (not restated). Manual check: [screen-reader-script](screen-reader-script.md). Pattern names only; roles and keys follow the W3C [ARIA APG](https://www.w3.org/WAI/ARIA/apg/patterns/). Read the APG page before building a custom widget. Prefer native elements over ARIA: a role is a promise of keyboard behavior ([APG read-me-first](https://www.w3.org/WAI/ARIA/apg/practices/read-me-first/)).

## WCAG 2.2 additions (A/AA)

2.2 adds nine criteria; 4.1.1 Parsing is removed as obsolete ([What's New](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/)). AAA ones (2.4.12, 2.4.13, 3.3.9) are out of the target.

| SC | Level | Admin-UI trigger | Rule | dx-ui ref |
| -- | ----- | ---------------- | ---- | --------- |
| [2.4.11 Focus Not Obscured (Min)](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum) | AA | Sticky header, sticky footer or bulk bar, toast stack, drawer, cookie banner | Focused item is never fully hidden by author content. Add `scroll-padding` equal to sticky heights. Toasts must not cover the focused control, or stay dismissible by keyboard | [layout-design](layout-design.md), [notifications-and-messaging](notifications-and-messaging.md) |
| [2.5.7 Dragging Movements](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements) | AA | Reorder columns/rows, kanban cards, drag-to-upload, resizable panes | Every drag has a single-pointer path: move up/down buttons or a "Move to…" menu. Keyboard path too | [data-tables-density](data-tables-density.md), [collaboration-surfaces](collaboration-surfaces.md) |
| [2.5.8 Target Size (Min)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html) | AA | Dense table row actions, icon buttons, row checkboxes, pagination, tags with close | Hit area ≥24×24 CSS px. For the spacing exception, center a 24 CSS px diameter circle on each undersized target's bounding box; it must not intersect another target or another undersized target's circle. See the criterion for other exceptions. Expand the hit area with padding, not the glyph | [data-tables-density](data-tables-density.md) |
| [3.2.6 Consistent Help](https://www.w3.org/WAI/WCAG22/Understanding/consistent-help) | A | Help link, support contact, chat across pages | Same relative order on every page of the app shell. Put help in the shell, not per page | [navigation-admin-ia](navigation-admin-ia.md) |
| [3.3.7 Redundant Entry](https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry) | A | Wizards, create-then-confirm, billing = shipping style fields | Auto-fill or offer selection of data already given in the same process. Exceptions: essential, security, no longer valid | [multi-step-flows](multi-step-flows.md), [forms-validation-ux](forms-validation-ux.md) |
| [3.3.8 Accessible Authentication (Min)](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum) | AA | Login, re-auth modal, MFA code entry, step-up | No step needs recall, transcription or puzzle without an alternative or assist. Allow paste and password managers. Session rules: `@fe-session` [session-expiry-and-reauth](../../fe-session/references/session-expiry-and-reauth.md) | — |

Related timing rule: idle warning needs an extend action (2.2.1): [idle-timeout](../../fe-session/references/idle-timeout.md).

## Widget patterns

| Widget | Roles / states | Keys | Focus | Common mistakes |
| ------ | -------------- | ---- | ----- | --------------- |
| Data table (default) | Native `table`, `th` with `scope`, caption or name | Tab through each control in cells | None managed. Every control is a tab stop | Using grid "for fidelity"; `div` rows with no table semantics |
| ARIA grid (rare) | `grid`, `row`, `gridcell`; `aria-rowcount`/`aria-colcount` if virtualized | Arrows, Home/End, Ctrl+Home/End, Page Up/Down; Enter or F2 to enter a cell | One tab stop (roving tabindex or `aria-activedescendant`) | Grid with no arrow handling; see "Grid or table" below |
| Sortable header | `aria-sort` (`ascending` or `descending`) on the one sorted `th`; sort control is a `button` inside `th` | Enter/Space toggles | Stay on the header button after sort | `aria-sort` on every column; click handler on `th` only; sort conveyed by icon only |
| Row selection | Native checkbox per row, name from row label ("Select order 123"); header checkbox with mixed state | Space toggles | Stay on checkbox. Bulk bar does not steal focus | Unnamed checkbox; select-all that ignores unloaded pages without saying so ([selection-and-bulk-actions](selection-and-bulk-actions.md)) |
| Combobox (async) | `combobox` input, `aria-expanded`, `aria-controls`, `aria-autocomplete`; popup `listbox` with `option`; `aria-activedescendant` | Down opens/moves, Up, Enter picks, Esc closes then clears, typing filters | DOM focus stays in the input | Moving focus into the list; popup options with buttons inside; no "no results" or loading message |
| Select (listbox) | Native `select` first. Custom: `listbox`/`option`, `aria-selected` | Arrows, Home/End, type-ahead; multi: Space toggles | One tab stop | Custom select with no type-ahead; options holding interactive children |
| Menu button (row actions) | Button `aria-haspopup="menu"`, `aria-expanded`; `menu`/`menuitem` | Enter/Space opens, focus to first item; Arrows, Esc closes | Esc returns to the button | `role=menu` for site navigation or a plain list of links; icon button with no name; menu opened on hover only |
| Tabs | `tablist`/`tab`/`tabpanel`, `aria-selected`, `aria-controls` | Left/Right between tabs, Home/End; Tab moves into panel | Roving tabindex | Tabs that navigate routes (use nav links); hidden panels still tabbable |
| Disclosure (advanced filters) | `button` with `aria-expanded` + `aria-controls` | Enter/Space | Stay on button | Div toggle; collapsed content still focusable |
| Modal dialog | `dialog`, `aria-modal="true"`, `aria-labelledby`; background inert | Tab/Shift+Tab cycle inside; Esc closes | Move in on open (first control, or the heading/static text if content must be read); return to trigger, or a logical target if gone | Opening with focus left behind; background still reachable; `aria-modal` without actually blocking the page |
| Alertdialog (confirm destructive) | `alertdialog`, `aria-modal="true"`, `aria-labelledby`, `aria-describedby` referencing the message; background visually covered and inert | Same as modal | Initial focus on the least destructive action (Cancel) | Using it for non-urgent info; no description; Delete as default focus; background still reachable |
| Toast / live region | `role="status"` (polite) or `role="alert"` (assertive); region present before content changes | None required; dismiss button reachable | Never move focus unless critical ([notifications-and-messaging](notifications-and-messaging.md)) | Mounting region and message together; auto-dismiss under reading time; action only in toast |
| Tree (nav tree, org tree) | `tree`/`treeitem`, `aria-expanded`, `aria-level`; `group` for children | Up/Down, Right expands/enters, Left collapses/parent, Home/End | One tab stop | Tree role for a flat nav list ([navigation-admin-ia](navigation-admin-ia.md)) |
| Date picker | Text input accepts typed entry in a stated format. Popup is a dialog | Typed entry always works; popup: arrows by day, Page Up/Down by month, Esc closes | Return to input | Picker-only entry; format unstated; placeholder as the only format hint |

### Grid or table

| Question | Answer → |
| -------- | -------- |
| Mostly read, a few controls per row | Table. Per APG, all focusables in a table are tab stops |
| Hundreds of editable cells, spreadsheet-like | Grid, and own the full key model. APG: a grid needs author code to manage focus |
| Virtualized rows | Table or grid with `aria-rowcount`/`aria-rowindex`: [large-tables-and-forms](../../fe-performance/references/large-tables-and-forms.md) |

Most admin data tables stay tables. Do not add `role="grid"` without the arrow-key model.

## Live regions

| Case | Do |
| ---- | -- |
| Async result count after search/filter | `status` region: "24 results". Debounce, announce once per settled result |
| Save success, bulk done | `status`, short ("12 users archived") |
| Blocking error, session ending | `alert` only when the user must act now |
| Typing, polling, progress ticks, countdown seconds | Do not announce each. Announce thresholds (60 s, 20 s) |
| Inline field errors | Link via `aria-describedby`; summary on submit, not per keystroke ([forms-validation-ux](forms-validation-ux.md)) |
| Loading | One "Loading" message and one "Loaded" message, not a stream |

## Sources

- [WCAG 2.2 What's New](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/) and linked Understanding docs.
- APG patterns: [grid](https://www.w3.org/WAI/ARIA/apg/patterns/grid/), [table](https://www.w3.org/WAI/ARIA/apg/patterns/table/), [combobox](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/), [listbox](https://www.w3.org/WAI/ARIA/apg/patterns/listbox/), [menu button](https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/), [tabs](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/), [disclosure](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/), [dialog](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/), [alertdialog](https://www.w3.org/WAI/ARIA/apg/patterns/alertdialog/), [treeview](https://www.w3.org/WAI/ARIA/apg/patterns/treeview/).
- Overlay choice: [overlays-decision-tree](overlays-decision-tree.md). Automated tests: `@fe-testing` [accessibility-testing](../../fe-testing/references/accessibility-testing.md).
