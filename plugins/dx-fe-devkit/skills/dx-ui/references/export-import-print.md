# Export, import and print

UX criteria for moving data out of, into, and onto paper from admin screens. Engineering: `@fe-architecture` [file-transfer](../../fe-architecture/references/file-transfer.md). Apply `@fe-security` [CSV formula safety](../../fe-security/references/uploads-and-downloads.md#csv-formula-safety) to both exports and downloadable import error reports.

Product thresholds (sync/async row limit, max file size, partial-success policy, rollback support) come from the project binding. Do not invent them in UI.

## Export

Entry: P1 toolbar or page-header action ("Export"). Not a row action unless it exports one record (then P2 header).

### Scope - always explicit

| Scope | When offered | Rule |
| ----- | ------------ | ---- |
| **Selected rows** | Selection active | Count in label: "Export 12 selected" ([selection-and-bulk-actions](selection-and-bulk-actions.md)) |
| **Current page** | Page-based list | Say "this page (25 rows)" |
| **All matching filters** | Always | Show the count and the active filters in plain words: "All 1,240 matching: Status Open, Region EU" |
| **Everything** | Only if product needs it | Name it "All records, ignoring filters" |

- Never one ambiguous "Export" button that picks a scope silently. One scope may be preselected, but the scope is visible.
- Selection spanning "all matching" follows the same all-on-page vs all-matching rule as bulk actions.
- A single scope (no selection support, no paging) needs no chooser: label the button with the count.

### Columns and format

| Choice | Default | Ask the user only when |
| ------ | ------- | ---------------------- |
| Columns | **Visible columns**, in table order | Product has hidden/technical columns users need: offer "Visible" / "All" |
| Format | One format (CSV or XLSX) | Different consumers need different formats (spreadsheet vs integration). Remember last choice |
| Delimiter, encoding | Fixed by product | Never ask end users |

### Contents match what the user sees

- Same filters, sort and column order as the screen at the moment of export.
- Headers use the UI column labels in the active locale ([locale-and-content](locale-and-content.md)).
- Dates and numbers: state the convention. Human files show the display zone; integration files use ISO with offset. Put the zone in the header row or file name when it can differ from the business zone.
- Metadata for audit use: exported by, exported at, filter summary. Put it in a first sheet or a footer, never in the data rows.
- Status shown as text, not color or icons ([color-and-contrast](color-and-contrast.md)).

### Small vs large

| Size (threshold from binding) | Flow |
| ----------------------------- | ---- |
| Small | Single click, button shows pending, file downloads, success toast ([notifications-and-messaging](notifications-and-messaging.md)) |
| Large | Confirm scope, then **background job**: "We're preparing your export. We'll notify you when it's ready." |

Async job rules:

- User can leave the page. Progress is not trapped in a modal.
- Show state where the user can find it again: a **downloads/exports center** (list: name, scope, status, requested at, expires at, download) or a P6 result page for one-off flows.
- Notify when ready (in-app notification with a download action). Failure notifies too, with a retry.
- Say how long the file stays available and who else can see it.
- Cancel is available while queued or running.
- Reopening the page shows the existing job, not a fresh start.

### Empty and failure

| Case | Behavior |
| ---- | -------- |
| Zero rows match | Disable export, or block with "Nothing to export for these filters." Never download a header-only file silently |
| Permission denied | Hide or disable with reason per [permissions-ux](permissions-ux.md) |
| Failed | Plain reason + retry; keep the scope choice ([feedback-states](feedback-states.md)) |

## Import

### Entry and surface

| Size of flow | Surface |
| ------------ | ------- |
| Pick file, review, confirm (typical) | P1 header action "Import" opens a **drawer** or dialog ([overlays-decision-tree](overlays-decision-tree.md)) |
| Mapping + large preview + several steps | Dedicated **route** as a wizard ([multi-step-flows](multi-step-flows.md)) |
| Heavy or long result | Finish on **P6** |

### Steps

1. **Template** - "Download template" beside the file picker. Template matches the current import contract and includes one example row.
2. **Choose file** - drag-and-drop zone **plus** a "Choose file" button. Drag is never the only path (WCAG 2.5.7, [wcag-22-and-aria-patterns](wcag-22-and-aria-patterns.md)). State accepted types and max size before the pick, not after the error.
3. **Map columns** - only when headers can differ. Auto-match by header name, show unmatched columns, mark required targets. Skip the step when the template is used unchanged.
4. **Validate and preview** - show first rows, total rows, counts of valid / warning / error. Row-level errors list row number, column, and reason in plain words. Nothing is committed yet.
5. **Confirm** - states the consequence: "Create 480 and update 20. 12 rows will be skipped." One primary action with the count.
6. **Progress** - determinate bar when the server reports it, with cancel. Leaving the page is allowed for large imports; result arrives as a notification.
7. **Result** - P6: outcome title, counts (created / updated / skipped / failed), **downloadable error report** (original rows + error column), CTA to view the records.

### Partial success - product decision, stated in the UI

| Policy | UX |
| ------ | -- |
| **All-or-nothing** | Preview must block commit while errors exist. Message: "Fix these 12 rows and upload again. Nothing was imported." |
| **Skip invalid** | Confirm names the skipped count. Result always offers the error report. Never imply full success |

- Pick one per import type and say which in the confirm step.
- Undo/rollback: offer "Undo this import" on the result only if the backend supports it, with the time window. Otherwise say so in confirm: "This can't be undone."
- Row-level errors are text with a location, not color alone.

### Failure paths

| Case | Behavior |
| ---- | -------- |
| Wrong type / too large / no header row | Reject at pick with the fix. Keep the dialog open |
| Session expired mid-upload | After interactive re-auth, offer Resume or Restart; wait for the user to act. Keep the file selection only for the verified original user and scope ([file-transfer](../../fe-architecture/references/file-transfer.md#session-expiry-during-a-long-upload)) |
| Network drop | "Upload interrupted. Retry" with the file kept |
| Duplicate submit | Disable confirm while pending. Server dedupes |

## Print

Print is a real job on **P2b document** pages (approvals, receipts, reports, audit records). Do not add print to every list.

| Rule | Detail |
| ---- | ------ |
| Entry | "Print" in the P2 header. Opens the browser print dialog or a print view route |
| Chrome | Print stylesheet hides nav, sidebar, toolbars, buttons, rails, sticky bars |
| Metadata | Show title, record id, status text, **who printed and when**, and the filters/scope for list prints |
| Color | Status by text or icon + label, never color alone. Legible in grayscale and black-and-white ([color-and-contrast](color-and-contrast.md)) |
| Layout | Single column, readable font size, table header repeats on each page, keep rows and signature blocks unbroken across pages |
| Lists | Print the full filtered dataset from data, not the visible scroll window. Large sets: export instead |
| Dates | Absolute dates with zone, not "2 hours ago" |

**Official documents** (legal, financial, signed, numbered): server-generated PDF. Browser print varies by browser, paper and user settings, so it is not a controlled artifact. Offer "Download PDF" and treat browser print as convenience only.

## Checklist

- [ ] Export scope is visible and named; counts shown
- [ ] Contents, order, and locale match the screen; zone stated
- [ ] Large export is a job with a findable result and notification
- [ ] Empty export handled
- [ ] Import has template, button + drag, preview with row-level errors before commit
- [ ] Partial-success policy stated in confirm; error report downloadable
- [ ] CSV exports and error reports pass [CSV formula-safety verification](../../fe-security/references/uploads-and-downloads.md#csv-formula-safety)
- [ ] Result on P6 for heavy flows
- [ ] Print only on document pages; chrome hidden; no color-only status
- [ ] Official documents use server PDF
