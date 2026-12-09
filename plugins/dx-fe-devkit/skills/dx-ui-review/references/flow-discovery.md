# Flow discovery (Redesign mode)

Reconstruct the **as-is** feature flow from code before proposing anything. Evidence is `file:line`; no guessing from screenshots alone.

## Entry points (start here)

| Source | Finds |
| ------ | ----- |
| Router config | Routes, nesting, lazy routes, redirects, guards |
| Nav entries (menu, sidebar, breadcrumbs) | How users reach the feature |
| Deep links, notifications, emails | Entry mid-flow; params the screen must accept |

## Grep list

| Look for | Reveals |
| -------- | ------- |
| Route defs, lazy imports | Screen inventory |
| `navigate` / link / redirect calls | Transitions between screens |
| Modal / drawer / dialog open calls | Overlay stacks; surface choice |
| Mutations (POST/PUT/PATCH/DELETE hooks) | System responses; side effects |
| Permission checks | Role gates |
| Flag checks | Flag gates; dead branches |
| Search-param reads/writes | URL-backed state vs local |
| Local state for filters, tabs, selection | State lost on back |

## Step table (one per job)

Head each table with the journey's **start** (entry point + state) and **end** (job done, or abandoned). A journey without both ends cannot be measured ([GOV.UK: using data](https://www.gov.uk/service-manual/measurement/using-data)).

| Step | Screen/route | User action | System response | State source (URL/server/local) | Role/flag gate | Evidence file:line |
| ---- | ------------ | ----------- | --------------- | ------------------------------- | -------------- | ------------------ |

Rules:
- One row per user-visible step. Include overlays and tab switches as steps.
- State source: **URL** (survives reload/back), **server** (refetched), **local** (lost on reload/unmount).
- Unknown cell → write **unverified** and what check is missing.

## As-is diagram

Mermaid `flowchart` (or text arrows). Nodes = screens/overlays; edges = user actions. Mark gated edges with role/flag; mark dead ends.

## Flow metrics (per job)

Two kinds. Do not mix them in one claim.

| Kind | Metrics | Source |
| ---- | ------- | ------ |
| **Code-derived** (kit heuristics, below) | Steps, context switches, dead ends, state lost, stacked overlays, buried actions | This audit |
| **User-derived** | Completion rate, task success, time on task, error rate, SUS/SEQ | Existing analytics or a usability test — otherwise **needs telemetry/test**, never estimated. Emit via `@fe-observability` [product-events](../../fe-observability/references/product-events.md) ([task-funnel-events](../../fe-observability/references/examples/task-funnel-events.md)) |

Code-derived metrics (kit heuristics; each tied to a `dx-ui` criterion):

| Metric | Count |
| ------ | ----- |
| Steps per job | User actions from entry to job done |
| Context switches | +1 per route change, overlay open, and overlay close. Tab switches are not counted here — they count under buried actions |
| Dead ends | Screens with no forward or back path to the queue |
| State lost on back | Filters, page, selection, tab not restored — criterion: [search-and-filters](../../dx-ui/references/search-and-filters.md), [layout-design](../../dx-ui/references/layout-design.md) |
| Stacked overlays | Overlay opened from an overlay — [overlays-decision-tree](../../dx-ui/references/overlays-decision-tree.md) |
| Actions buried in tabs | Primary workflow action not on the document surface — [page-templates](../../dx-ui/references/page-templates.md) § P2b |

Re-measure the same metrics after the change ([verification](verification.md)).

## Limits

- Code shows what is possible, not what users do. Frequency, drop-off, and pain claims are **unverified** unless backed by analytics, tickets, or research.
- An agent audit is a **single-evaluator** expert review. It finds likely problems; it does not replace usability testing ([NN/g heuristic evaluation](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/)). Say so in the proposal's evidence section.
- Dynamic routes, server-driven menus, and runtime flags need a running environment; record which were not exercised.

Next: [behavior-contract](behavior-contract.md).
