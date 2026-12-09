# Keyboard and power-user interaction

Ant: [direct](https://ant.design/docs/spec/direct) (edit in context, drag when appropriate), [lightweight](https://ant.design/docs/spec/lightweight), [invitation](https://ant.design/docs/spec/invitation) (discoverability), [reaction](https://ant.design/docs/spec/reaction), [feedback](https://ant.design/docs/spec/feedback). Keyboard models: [accessibility-wcag](accessibility-wcag.md) § Keyboard patterns. Index: [ant-spec-index](ant-spec-index.md).

Shortcuts, command palette, drag reorder, inline table editing, undo vs confirm. Scope: signed-in, data-dense admin apps.

## When power affordances are warranted

| Warranted | Not warranted |
| --------- | ------------- |
| Trained daily users on P1 queues, P4 workbench, high-volume data entry | Occasional users, P5 settings, one-off P3 forms |
| Same act repeated many times per session (triage, assign, approve next) | Act done a few times a month |
| Measured friction: users ask for it, or task time is the bottleneck | Novelty, "feels pro" |

Rule: a shortcut, palette entry, drag or inline edit is **an accelerator, never the only path**. Every action also has a visible control (button, menu item, row action, form).

## Keyboard shortcuts

### Scopes

| Scope | Active when | Examples |
| ----- | ----------- | -------- |
| **Global (app shell)** | Anywhere, no modal open | Open command palette (Mod+K), open shortcut help (Mod+/) |
| **Page** | Route mounted, focus not in a text field | New record, next/previous record on P2, refresh queue (single letters only under the 2.1.4 rule below) |
| **Focused widget** | Focus inside the widget | Grid cell edit, listbox type-ahead, tree expand |

Narrower scope wins. A modal suspends global and page shortcuts except Escape.

### Key choice

| Rule | Detail |
| ---- | ------ |
| Platform modifier | Write **Mod** = Cmd on macOS, Ctrl elsewhere; show the real key in UI |
| Avoid reserved keys | Browser (Mod+T/W/N/L/R/P/F/D, Mod+Tab), OS, and screen-reader keys (Insert, CapsLock combos; single letters in SR browse mode) |
| Single-character keys | WCAG 2.1.4 Character Key Shortcuts applies to any printable key, including Shift combos like `?`. At page/global scope each one must be turn-off-able (one user setting), remappable to include a non-printable modifier (Ctrl, Alt, Cmd), or active only while the owning widget has focus |
| No shortcuts while typing | Ignore page/global keys when focus is in input, textarea, contenteditable, or an open combobox; Escape still works. Necessary, but does **not** satisfy 2.1.4 on its own |
| Row navigation (optional) | j/k next/previous row, Enter opens; focus-scoped or toggleable per 2.1.4 |
| Escape | Closes innermost layer only: popover → menu → cell edit (cancel) → drawer → modal. Never discards a dirty form without confirm; never navigates away |
| Mnemonic and stable | Same key = same verb across modules; do not reassign between releases without notice |

### Discoverability

- Mod+/ opens a **shortcut help overlay**, grouped by scope, listing only shortcuts available on the current page and role. `?` may also open it, as a single-character shortcut under the 2.1.4 rule (covered by the same off setting).
- The overlay (or user settings) holds the setting to turn single-character shortcuts off.
- Show the key in the tooltip of the matching button and on the right of menu / palette items.
- No onboarding tours for shortcuts; the hint in tooltip and menu is enough.

## Command palette

| Aspect | Rule |
| ------ | ---- |
| When | Many destinations or actions (≈20+ nav targets, deep IA); trained users |
| Not | A replacement for visible nav ([navigation-admin-ia](navigation-admin-ia.md)) or for primary buttons |
| Open | Mod+K (global scope); also a visible trigger in the app shell |
| Contents | Navigation targets + actions, **permission-filtered** server-side per [permissions-ux](permissions-ux.md); hide what the role cannot do, do not list disabled items, regardless of the module's hide/disable policy for visible controls |
| Search | Fuzzy match on label and synonyms; empty query shows recent items |
| Results | Grouped (Recent, Go to, Actions, Records); group headings; shortcut hint on each item |
| Surface | Modal dialog containing a combobox. Focus moves into the input on open; on close it returns to the trigger or the prior focus ([accessibility-wcag](accessibility-wcag.md) Dialog and Combobox rows, § Overlays) |
| Keyboard model | Combobox: focus stays in input, Up/Down move (`aria-activedescendant`), Enter runs |
| Escape | Closes the palette. A product may instead clear a non-empty query first, then close; pick one rule and keep it across the product |
| After run | Close; navigate or run the action with its normal feedback; destructive actions still confirm |
| Result count | Announce politely, debounced |

## Drag-and-drop and reorder

| Appropriate | Prefer something else |
| ----------- | --------------------- |
| Short ordered lists (priority, menu order, column order) | Ordering by a data field → sortable column |
| Kanban moves between few states | Many states or required fields on transition → workflow action + dialog |
| File upload drop zone | — (always with a "Browse" button too) |

Rules:

- **Single-pointer and keyboard alternative mandatory** (WCAG 2.5.7): Move up / Move down buttons or a "Move to…" menu (position or target column); keyboard: focus handle, Space to pick up, arrows to move, Space to drop, Escape to cancel.
- Drag handle is a visible control with an accessible name ("Reorder Invoice 1042"); target size ≥24 px.
- Drop feedback: insertion line or highlighted target; invalid targets show not-allowed state.
- Announce in a polite live region: "Invoice 1042 moved to position 3 of 8."
- Save model, one per list: **autosave** each move (show saving state per item, revert + inline error on failure) or **explicit save** (dirty state, Save / Discard). Do not mix.
- Server conflict (order changed by someone else): reject with reason + refresh; do not silently overwrite.

## Inline editing in tables

| Inline edit | Edit form / drawer / route |
| ----------- | -------------------------- |
| 1–2 simple fields per row, frequent, no cross-field rules | Many fields, cross-field validation, attachments |
| Spreadsheet-like data entry by trained users | Workflow transition, approval, audit reason needed |
| Value is self-evident in the cell | Needs context the row cannot show |

Surface choice: [overlays-decision-tree](overlays-decision-tree.md).

| Concern | Rule |
| ------- | ---- |
| Semantics | Data grid only when cells are interactive; read-only tables stay plain tables ([accessibility-wcag](accessibility-wcag.md)) |
| Enter edit | Enter or F2 on a focused cell, or an explicit edit icon; not single click on a link cell |
| Commit / cancel | In edit mode: Enter or Tab commits (Tab moves to the next editable cell); Escape cancels and restores the value. Outside edit mode Tab leaves the grid (APG grid); arrows move between cells |
| Edit scope | **Row edit**: one row in edit at a time, row-level Save / Cancel. **Cell grid**: each cell commits alone. Pick one per table |
| Validation | Inline at the cell, reason + fix; focus stays in the invalid cell; no toast for validation |
| Saving state | Per cell or row: saving → saved (subtle) or error with retry; other rows stay editable |
| Permissions | Read-only cells render as text, no edit affordance ([permissions-ux](permissions-ux.md)) |
| Unsaved changes | Sort, filter, page change with dirty rows → commit or prompt; never drop edits silently |

## Undo vs confirm

| Situation | Pattern |
| --------- | ------- |
| Reversible, frequent, low impact (archive, move, mark read, remove from list) | Do it immediately + **undo toast**; where feasible also a later recovery path (history, trash, activity) |
| Soft-delete with server restore | Do it + undo toast; restore also available later (trash / "Show deleted") |
| Irreversible (hard delete, send, publish, pay) | **Confirm dialog** before |
| High impact or bulk (many records, "all matching") | Confirm with count + consequence ([selection-and-bulk-actions](selection-and-bulk-actions.md)) |
| External side effects (email sent, webhook, integration sync) | Confirm; undo cannot recall them |

Undo toast:

- Time window ≈8–10s, longer than the standard toast ([notifications-and-messaging](notifications-and-messaging.md)); pauses while hovered or focused and does not dismiss when focus moves into it. For WCAG 2.2.1 Timing Adjustable the pause alone is not enough: the later recovery path (or a longer user-set duration) is what satisfies it.
- Undo keyboard route: Mod+Z while the toast is live (ignored when focus is in a text field, which keeps native text undo), and/or a shortcut or landmark that moves focus to the notification region. Announced politely.
- Server commit is real or deferred per product rule; undo must restore server state, not just the UI.

Confirm dialog: title = action, body = consequence + entity name and count, imperative button ("Delete 12 invoices") per [microcopy-voice](microcopy-voice.md).

**Never both** confirm and undo for the same low-risk act. Pick one by reversibility.

## Anti-patterns

| Avoid | Do instead |
| ----- | ---------- |
| Action reachable only by shortcut, drag or palette | Visible control is the primary path; accelerator is extra |
| Single-character shortcuts (`?`, j/k, letters) at page/global scope with no off switch | One setting to turn them off, remap to a non-printable modifier, or scope to widget focus (2.1.4); also ignore in text fields |
| Overriding Mod+F, Mod+R, Mod+L | Leave browser keys alone |
| Undocumented shortcuts | Mod+/ (and optional `?`) help overlay + hint in tooltip and menu |
| Command palette listing actions the role cannot run | Server-filtered by permission |
| Drag-only reorder or kanban move | Move up/down or "Move to…" + keyboard move + live announcement |
| Inline edit on a 10-field record | Edit drawer or P3 route |
| Whole table in edit mode by default | Edit on demand; one row or one cell at a time |
| "Are you sure?" on archive plus an undo toast | Undo toast only |
| Undo for sent email or external sync | Confirm before |
| Escape that closes the whole drawer while a cell is in edit | Escape cancels the innermost layer only |

## Review checklist

- [ ] Power affordances justified by user frequency; every one has a visible alternative.
- [ ] Shortcuts scoped; none fire in text fields; no browser/SR conflicts.
- [ ] Every page/global single-character shortcut (incl. `?`) can be turned off, remapped to a modifier, or is widget-focus-only (2.1.4); ignoring text fields alone does not pass.
- [ ] Mod+/ help overlay matches current page and role; hints in tooltips/menus.
- [ ] Palette is a modal dialog with combobox; focus in on open, back on close; one Escape rule; permission-filtered; visible nav still complete.
- [ ] Undo toast pauses on hover/focus, has a keyboard route, and a later recovery path where feasible.
- [ ] Every drag has a button/menu and keyboard alternative with live announcement; one save model.
- [ ] Inline edit only for simple fields; Enter/F2, Escape, Tab model; per-cell/row saving and errors.
- [ ] Undo vs confirm chosen by reversibility and impact; never both.
