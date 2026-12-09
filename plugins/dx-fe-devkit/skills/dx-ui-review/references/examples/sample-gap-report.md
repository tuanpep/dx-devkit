# Sample UX gap report — Orders ops module (exemplar)

Filled exemplar for agents. Replace screen IDs, scores, and gaps with real audit findings. Template: [gap-report-template](../gap-report-template.md).

## Scope

- **In:** `/orders` list (S01), `/orders/:id` approval detail (S02)
- **Out:** Settings, create wizard, host shell chrome
- **Reference sibling:** Catalog list/detail in same product (same job family)

---

## UX gap report — Orders ops

### Executive summary

List and detail are recognizable P1 / P2b jobs but drift on queue persistence, messaging, and workflow action placement. Trust and a11y are mostly sound; biggest user risk is lost filters after back-navigation and approve/reject buried under tabs.

### Inventory

| ID | Route / entry | Pattern | Sub-template | Primary job | Sibling ref | Owner slice |
| -- | ------------- | ------- | ------------ | ----------- | ----------- | ----------- |
| S01 | `/orders` | P1 (work queue) | — | Triage open orders | Catalog browse list | `orders/ui` |
| S02 | `/orders/:id` | P2 | P2b document | Approve / reject order | Catalog approval detail | `orders/ui` |

### Findings by screen

Finding IDs follow `G-<screen ID>-<number in its Gaps list>`. Unscheduled gaps stay in the report; add a handoff row if they enter a phase.

#### [S01] Orders list

- **Pattern:** P1 work queue
- **Scorecard:**

| Dimension | Score | Note |
| --------- | ----- | ---- |
| 1 Template fit | 2 | Work queue; matches sibling ops lists |
| 2 Navigation loop | 0 | Back from detail clears filters/page |
| 3 Overlay choice | 2 | Create uses route; row opens detail route |
| 4 Table density | 1 | Vertical ok; priority columns messy |
| 5 Feedback states | 2 | Skeleton / empty / error+retry present |
| 6 Microcopy | 1 | Error toast sometimes “Failed” only |
| 7 Trust / server | 2 | Status from API |
| 8 Spacing hierarchy | 1 | Toolbar uniform padding |
| 9 Accessibility | 2 | Keyboard path OK |
| 10 Search / filters | 0 | No filter summary; state not in URL |
| 11 Permissions | 2 | Create hidden when denied |
| 12 Messaging channel | 1 | Validation sometimes toast |
| 13 Scope | 2 | In ticket |
| 14 Detail sub-template | — | |
| 15 Workbench layout | — | |
| 16 Color use | 2 | Status uses text + color; tokens only |

- **Gaps:**
  1. **[P1]** Filters/page reset on back from detail — criterion: `dx-ui/references/search-and-filters.md` § queue persistence + `layout-design.md` — **Fix:** persist list state (URL or product store); restore on return.
  2. **[P1]** No applied-filter summary in toolbar — criterion: `dx-ui/references/search-and-filters.md` — **Fix:** chip/summary row when filters active.
  3. **[P2]** Column priority chaotic — criterion: `dx-ui/references/data-tables-density.md` — **Fix:** pin id/status/updated; defer secondary cols.

#### [S02] Order detail (approval)

- **Pattern:** P2 · **Sub-template:** should be **P2b**; shipped as tab-first chrome
- **Scorecard:**

| Dimension | Score | Note |
| --------- | ----- | ---- |
| 1 Template fit | 1 | Detail family OK; job mix leans tabs |
| 2 Navigation loop | 2 | Back control present |
| 3 Overlay choice | 2 | Confirm dialog for reject |
| 4 Table density | — | |
| 5 Feedback states | 2 | Skeleton matches layout |
| 6 Microcopy | 2 | Approve/Reject imperative |
| 7 Trust / server | 2 | No client workflow fiction |
| 8 Spacing hierarchy | 1 | Extra card chrome |
| 9 Accessibility | 1 | Focus after confirm dialog weak |
| 10 Search / filters | — | |
| 11 Permissions | 2 | Actions hidden when denied |
| 12 Messaging channel | 2 | Toast on success; stay on detail |
| 13 Scope | 2 | In ticket |
| 14 Detail sub-template | 0 | Approve/reject under History tab |
| 15 Workbench layout | — | |
| 16 Color use | unverified | Pairs not measured in a browser yet — check status text and header actions. Disabled Approve text is exempt |

- **Gaps:**
  1. **[P1]** Workflow actions not on document surface — criterion: `dx-ui/references/page-templates.md` § P2b — **Fix:** Approve / Reject / Transfer in header or footer; keep History as secondary section.
  2. **[P0]** Focus not returned after reject confirm — criterion: `dx-ui/references/accessibility-wcag.md` — **Fix:** return focus to trigger; Escape dismisses confirm.

### Cross-cutting gaps

| Theme | Screens | Ref | Single fix? |
| ----- | ------- | --- | ----------- |
| Queue persistence | S01→S02→S01 | search-and-filters, layout-design | Shared list URL decode (`@fe-url-state`) |
| Reason+fix errors | S01 | microcopy-voice, notifications-and-messaging | Shared toast mapper |

### Refactor phases

| Phase | Work | Screens | Exit criteria |
| ----- | ---- | ------- | ------------- |
| 1 | P0 focus return on confirm | S02 | Dim 9 = 2 with keyboard and focus evidence; this alone is not release approval |
| 2a | List URL/state + filter summary | S01 | Dim 2 and 10 ≥ 2 |
| 2b | P2b workflow actions in header | S02 | Dim 14 = 2 |
| 3 | Column priority (if cheap) | S01 | Dim 4 ≥ 1 |

### Implement handoff

| Gap ID | Tier | Family | Skill | Binding area |
| ------ | ---- | ------ | ----- | ------------ |
| G-S01-1 | P1 | Queue / filter persistence | `@fe-url-state` | list search params + toolbar |
| G-S01-2 | P1 | List chrome | `@fe-architecture` | list toolbar / filter summary |
| G-S02-1 | P1 | Detail sub-template | `@fe-architecture` | detail header actions |
| G-S02-2 | P0 | Accessibility | Bound dialog owner + `@fe-testing` | focus return on confirm dialog |

See [implement-handoff](../implement-handoff.md).

### Verification plan

Per [verification](../verification.md): keyboard path on S01/S02; list→detail→back preserves filters; P2b actions visible without opening tabs; re-score S01/S02 and attach to PR.
