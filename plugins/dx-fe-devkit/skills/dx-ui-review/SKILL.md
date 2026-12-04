---
name: dx-ui-review
description: >-
  Review existing enterprise app UI against dx-ui. Produce evidence-based gap
  reports and minimal refactor plans. Use for screen audits, PR UX review,
  legacy list/detail/form alignment, layout/feedback/permissions/messaging
  drift, or incremental UX refactors. Criteria come from dx-ui (scorecard
  dims 14–15 for P2 detail and P4 workbench). Implementation mapping stays in
  project binding. Does not prescribe component libraries.
---

# DX product UI — review and refactor

**Criteria:** `@dx-ui`. Every judgment cites a specific reference there.

**This skill:** audit what exists and plan changes. Not the design-language prose.

## When to use

| Trigger | Mode |
| ------- | ---- |
| PR touches operational UI | Review only |
| Legacy screen drifts from siblings | Refactor plan |
| Pre-release module pass | Inventory + phased plan |
| Bug filed as confusing UX | Targeted audit on one flow |

## Cross-skill and out of scope

```text
dx-ui                 ← what good means (patterns + refs)
dx-ui-review          ← this skill (process + outputs)
<project-binding>     ← routes, primitives, verify commands
```

**Binding:** resolve consumer first — [implement-handoff](references/implement-handoff.md) § Resolve binding first.

Do not invent design criteria, pick a component library, or change business behavior in the review. Route implementation through the handoff only when implementation is requested.

## Read by task

| Task | Reference |
| ---- | --------- |
| Audit steps | [audit-workflow](references/audit-workflow.md) |
| Screen inventory | [screen-inventory](references/screen-inventory.md) |
| Gap / PR templates | [gap-report-template](references/gap-report-template.md) |
| Filled exemplar | [sample-gap-report](references/examples/sample-gap-report.md) |
| Refactor tiers | [refactor-tiers](references/refactor-tiers.md) |
| Phased plan | [incremental-refactor](references/incremental-refactor.md) |
| Code handoff | [implement-handoff](references/implement-handoff.md) |
| After change | [verification](references/verification.md) |

## Workflow

1. **Scope** — screens, routes, or files in. Out of scope explicit. [audit-workflow](references/audit-workflow.md)
2. **Inventory** — one row per screen: pattern ID, **P2 sub-template when P2**, primary job. [screen-inventory](references/screen-inventory.md)
3. **Classify** — P1–P7 via `@dx-ui` [context-to-choices](../dx-ui/references/context-to-choices.md). **P2:** name **P2a–P2d**. Load matching refs
4. **Score** — [design-review-scorecard](../dx-ui/references/design-review-scorecard.md). Rows **14–15** when P2 / P4
5. **Gap report** — [gap-report-template](references/gap-report-template.md). Every gap links `dx-ui/references/<file>.md`
6. **Prioritize** — [refactor-tiers](references/refactor-tiers.md): P0 → P1 → P2 polish
7. **Plan diff** — minimal change. One pattern family per PR. [incremental-refactor](references/incremental-refactor.md)
8. **Handoff** — family → `@fe-*` + binding primitives. [implement-handoff](references/implement-handoff.md)
9. **Verify** — [verification](references/verification.md). Re-score changed screens

Track follow-up in the product issue tracker.

## Review-only output (PR)

Short sections in [gap-report-template](references/gap-report-template.md) “PR review”.

## Refactor output (initiative)

Full gap report + phased table + implement-handoff rows. Exemplar: [sample-gap-report](references/examples/sample-gap-report.md).

## Agent rules

- Read the relevant `@dx-ui` reference before scoring. Do not score from memory.
- Compare to a sibling screen with the same job when one exists.
- Smallest change that fixes the gap. Defer polish (tier P2) unless asked.
- Do not rename or swap component-library APIs in the UX plan. That is implement-handoff + binding.
- Do not change business behavior without a domain/product spec.

## Anti-patterns

| Avoid | Do instead |
| ----- | ---------- |
| Generic “improve UX” bullets | Scored dimensions + cited `@dx-ui` ref |
| Rewrite the page for one P1 gap | Tiered plan ([refactor-tiers](references/refactor-tiers.md)) |
| Architecture inside the UX report | [implement-handoff](references/implement-handoff.md) at code time |
| Score with no keyboard/empty/error check | [verification](references/verification.md) minimum |

## Examples

**List loses filters on back from detail** — dim 2 low. Family: Queue / filter persistence. Refs `search-and-filters` + `layout-design`. Tier P1.

**Error toast only “Failed”** — Family: Messaging / copy. Tier P0 if recovery is blocked.

**Primary record opens in a modal** — Family: Overlay choice. Tier P0 or P1 per product spec.

**Approval detail in tabs only** — dim 14 at 0. Family: Detail sub-template → P2b. Ref `page-templates` § P2b. Tier P1.

**Login lands on a full data table** — dim 1/15 low. Family: Workbench (P4). Ref `page-templates` § P4. Tier P1.
