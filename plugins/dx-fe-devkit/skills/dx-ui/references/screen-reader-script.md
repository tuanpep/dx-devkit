# Screen-reader check script

Repeatable manual pass over one flow: **list → detail → form → dialog**. Run when a screen adds a new table, form, or overlay pattern. Patterns: [wcag-22-and-aria-patterns](wcag-22-and-aria-patterns.md). Floor: [accessibility-wcag](accessibility-wcag.md).

**Not conformance proof.** It finds blockers on the pairs you tested. Say which pairs, versions, and flow were covered. A conformance claim needs a full evaluation.

## Pairs (binding choice)

Pick from the product's user base and record in the project binding. Screen reader support differs by browser pairing, so test each pair you claim.

| Pair | Typical use |
| ---- | ----------- |
| NVDA + Firefox | Windows baseline |
| NVDA + Chrome | Windows, Chromium users |
| VoiceOver + Safari | macOS (and iOS if mobile is in scope) |

Minimum: one Windows pair and VoiceOver + Safari when Mac users exist.

## Setup

1. Dev or staging build, seeded data (at least 30 rows, one empty state, one error case).
2. Close other apps. Speech viewer on (NVDA Speech Viewer, VoiceOver Caption Panel) to capture text.
3. Keyboard and screen reader only. Do not use the mouse after start.
4. Browser zoom 100%, then repeat steps 1–3 below at 200%.

## Script

| # | Step | Listen for | Fail if |
| - | ---- | ---------- | ------- |
| 1 | Open the list page. Read the page by heading and landmark | Page title, one `h1`, main landmark, nav landmark | Unnamed landmarks, skipped heading levels |
| 2 | Move into the table | "Table, N rows, M columns", column headers with each cell | No header association; row count wrong when virtualized |
| 3 | Sort a column | New sort state ("ascending") spoken, focus stays | Silent sort; focus lost |
| 4 | Apply a filter or search | Result count announced once ("24 results") | No announcement, or one per keystroke |
| 5 | Select two rows with checkboxes | Each checkbox has a row name; selected count | "Checkbox" with no name; bulk bar steals focus |
| 6 | Open the row action menu | Button name, expanded state, menu items; Esc returns to button | Unnamed icon button; focus lost on close |
| 7 | Open the detail page via link | Page title changes, focus lands at the top or heading | Focus left on the old link position |
| 8 | Enter the form. Tab through every field | Label, type, required, hint for each | Placeholder-only label; required not spoken |
| 9 | Submit empty | Error summary or first error announced; field is `invalid` and error read with it | Silent failure; errors not tied to fields |
| 10 | Open the destructive confirm dialog | Dialog name and message read on open; focus inside, on the safe action | Background still readable; focus behind dialog |
| 11 | Press Esc, then confirm | Focus returns to the trigger; success message announced | Focus to page top; no outcome message |
| 12 | Trigger a toast, an idle warning if present | Polite status, no focus steal; warning has an extend action | Alert for routine toast; countdown spoken every second |

## Record

Per run, in the PR or the binding's ship checklist:

| Field | Example |
| ----- | ------- |
| Date, build, tester | 2026-12-09, PR #123 |
| Pair and versions | NVDA 2025.x + Firefox 13x |
| Flow | Orders list → detail → edit → delete |
| Result per step | Pass, fail, or not run, with the spoken text for fails |
| Issues | Step #, what was heard, expected, severity |
| Not covered | Mobile, other pairs, JAWS |

Open a ticket per failing step. Re-run only failed steps plus any step the fix touches.
