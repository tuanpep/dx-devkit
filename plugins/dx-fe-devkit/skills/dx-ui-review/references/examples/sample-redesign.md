# Sample redesign — Approval requests module (exemplar)

Filled exemplar for agents. File paths, numbers, and rules are fictional. Templates: [redesign-proposal-template](../redesign-proposal-template.md), [flow-discovery](../flow-discovery.md), [behavior-contract](../behavior-contract.md).

## Context

- **Job:** Approver clears pending requests.
- **Roles:** requester, approver, admin.
- **Known pain:** support tickets say "can't find the approve button" (3 tickets; volume otherwise **unverified**).
- **Fixed constraints:** API cannot change; status values fixed.

## Current state

### As-is steps (job: approve one request)

- **Start:** `/requests` from nav (`app/AppNav.tsx:14`), or email deep link `/requests?open=:id` (`RequestList.tsx:30` reads `open` and opens the modal).
- **End:** request approved; approver back on the list.

| Step | Screen/route | User action | System response | State source | Role/flag gate | Evidence |
| ---- | ------------ | ----------- | --------------- | ------------ | -------------- | -------- |
| 1 | `/requests` list | Filter by status, page | Table refetch | local | — | `requests/ui/RequestList.tsx:41` |
| 2 | `/requests` + modal | Click row | Detail modal opens | local (`selectedId`) | — | `RequestList.tsx:88` |
| 3 | Modal tab "Info" | Click "History" tab | Tab switches | local | — | `RequestModal.tsx:23` |
| 4 | Modal tab "History" | Click Approve | Confirm dialog stacks on modal | local | `canApprove` | `HistoryTab.tsx:57` |
| 5 | Confirm dialog | Confirm | PATCH; modal closes; list refetch; filters reset | local | role = approver | `useApprove.ts:19`, `RequestList.tsx:102` |

```mermaid
flowchart LR
  L[List] -->|row click| M[Modal: Info]
  M -->|tab| H[Modal: History tab]
  H -->|Approve| C[Confirm dialog]
  C -->|confirm| L
```

### Flow metrics

| Metric | Before | Target |
| ------ | ------ | ------ |
| Steps per job | 5 (filter, open row, History tab, approve, confirm) | 4 (filter, open row, approve, confirm) |
| Context switches | 4 (modal open, dialog open, dialog close, modal close) | 4 (route to detail, dialog open, dialog close, route back) — unchanged; the gains are in the rows below |
| Dead ends | 0 | 0 |
| State lost on back/close | 2 (filters, page) | 0 |
| Stacked overlays | 1 | 0 |
| Actions buried in tabs | 1 (Approve) | 0 |

### Scorecard (selected rows; full 1–16 in report)

| Dimension | List | Detail |
| --------- | ---- | ------ |
| 1 Template fit | 2 | 0 |
| 2 Navigation loop | 0 | 1 |
| 3 Overlay choice | 1 | 0 |
| 10 Search / filters | 0 | — |
| 14 Detail sub-template | — | 0 |
| 16 Color use | 2 | 1 |

### Behavior contract

| ID | Rule | Evidence | Owner | Decision |
| -- | ---- | -------- | ----- | -------- |
| BR-01 | Approve only when status = `pending` | `HistoryTab.tsx:55` | domain | Move to domain |
| BR-02 | Reject requires a reason (min 10 chars) | `RejectForm.tsx:30` | domain | Move to domain |
| BR-03 | Requester cannot approve own request | `HistoryTab.tsx:52` | server (UI hides only) | Keep; confirm server enforces |
| BR-04 | List defaults to status = `pending` | `RequestList.tsx:38` | UI | Keep |
| BR-05 | Approve confirms with no consequence text | `ConfirmDialog.tsx:12` | UI | Change (needs sign-off): show next status |

## Target state

**Pattern chain:** P1 work queue → P2b document detail.

```mermaid
flowchart LR
  L["/requests (P1 work queue)"] -->|row| D["/requests/:id (P2b)"]
  D -->|Approve / Reject in header| C[Confirm dialog]
  C -->|confirm| L2["/requests (filters restored)"]
  D -->|back| L2
```

Per screen:

```text
Job: Triage pending requests
Pattern: P1 + work-queue
Surface: route
Density: compact
Filters/fields: essentials (status, requester) + advanced disclosure
Chain: P1 → P2b

Job: Approve or reject one request
Pattern: P2 + P2b
Surface: route
Density: comfortable
Chain: P2b → back to P1 (filters restored)
```

Refs: [page-templates](../../../dx-ui/references/page-templates.md) § P1, § P2b; [overlays-decision-tree](../../../dx-ui/references/overlays-decision-tree.md); [search-and-filters](../../../dx-ui/references/search-and-filters.md).

### As-is vs to-be

| Item | As-is | To-be | Change | Rows |
| ---- | ----- | ----- | ------ | ---- |
| Detail modal | Modal over list | Route `/requests/:id` | moved | — |
| Info / History tabs | Tabs hide Approve | Sections on one surface; History secondary | merged | — |
| Approve / Reject | Inside History tab | Header actions | moved | BR-01–03 |
| Confirm dialog | Stacked on modal | Single dialog over route | kept, unstacked | BR-05 |
| Filter state | Local, reset on close | URL search params | moved | BR-04 |

### Open decisions (product)

| # | Decision | Related BR |
| - | -------- | ---------- |
| 1 | Approve via confirm only, or one-click with undo? | BR-05 |
| 2 | Show next status in confirm text? | BR-05 |

### Evidence and limits

Code read only; no analytics. Pain claim rests on 3 tickets. Server enforcement of BR-03 **unverified**.

## Migration

| Phase | Work | Exit criteria |
| ----- | ---- | ------------- |
| 1 | Characterization e2e: approve when pending, reject w/ reason, self-approve hidden, default filter | BR-01–04 covered, green on current UI |
| 2 | Move BR-01, BR-02 into domain layer | Phase 1 tests green; no visual change |
| 3 | New UI behind `requests_redesign`, one family per PR: Queue / filter persistence → Overlay choice → Detail sub-template; new i18n keys in each PR. BR-05 ships only after open decisions 1–2 are signed off | Flag off unchanged; flag on passes journeys; no missing keys |
| 4 | Flag on: `/requests?open=:id` → `/requests/:id`. Flag off: modal deep link unchanged | Old email links resolve in both flag states |
| 5 | Measure on a 10% approver cohort, then widen | Steps 5→4, state lost 2→0, stacked overlays 1→0, buried actions 1→0, dim 14 = 2 |
| 6 | Cleanup (owner + date set in phase 3): remove old modal and keys; redirect becomes unconditional | Old code deleted; journeys green |

## Verify

Re-score dims 1–16; re-measure flow metrics (after: steps 4, context switches 4, state lost 0, stacked 0, buried 0); re-run journeys on flag on and off.
