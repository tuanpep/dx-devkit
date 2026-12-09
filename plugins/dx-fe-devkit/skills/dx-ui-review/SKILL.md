---
name: dx-ui-review
description: >-
  Review existing enterprise app UI against dx-ui. Produce evidence-based gap
  reports, minimal refactor plans, and redesign proposals. Use for screen
  audits, PR UX review, legacy list/detail/form alignment, layout/feedback/
  permissions/messaging/color drift, incremental UX refactors, or "refactor and
  redesign" asks: flow audit from code, behavior contract, current-vs-target
  flow, migration plan. Criteria come from dx-ui (scorecard dims 1–16; 14 for
  P2 detail, 15 for P4 workbench, 16 color). Implementation mapping stays in
  project binding. Does not prescribe component libraries.
---

# DX product UI — review and refactor

**Criteria:** `@dx-ui`. Every judgment cites a specific reference there.

**This skill:** audit what exists and plan changes. Not the design-language prose.

## Modes

| Mode | Scope of change | Output |
| ---- | --------------- | ------ |
| **Review** | PR verdict only | Short review |
| **Refactor** | Minimal fix per gap | Gap report + phases |
| **Redesign** | May change pattern, flow, surface | Flow audit + behavior contract + proposal + migration |

## When to use

| Trigger | Mode |
| ------- | ---- |
| PR touches operational UI | Review only |
| Legacy screen drifts from siblings | Refactor plan |
| Pre-release module pass | Inventory + phased plan |
| Bug filed as confusing UX | Targeted audit on one flow |
| "Refactor and redesign" a feature; the flow is broken, not just a screen | Redesign |
| Compare current vs target flow | Redesign |

## Cross-skill and out of scope

```text
dx-ui                 ← what good means (patterns + refs)
dx-ui-review          ← this skill (process + outputs)
<project-binding>     ← routes, primitives, verify commands
```

**Binding:** resolve consumer first — [implement-handoff](references/implement-handoff.md) § Resolve binding first.

Do not invent design criteria, pick a component library, or change business behavior without an approved spec (Redesign: only via signed-off behavior-contract **Change** rows). Route implementation through the handoff only when implementation is requested.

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
| Redesign: as-is flow from code | [flow-discovery](references/flow-discovery.md) |
| Redesign: rules to preserve | [behavior-contract](references/behavior-contract.md) |
| Redesign: proposal | [redesign-proposal-template](references/redesign-proposal-template.md) |
| Redesign: rollout | [redesign-migration](references/redesign-migration.md) |
| Redesign exemplar | [sample-redesign](references/examples/sample-redesign.md) |
| Color / contrast criteria | [color-and-contrast](../dx-ui/references/color-and-contrast.md) |

## Workflow

1. **Scope** — screens, routes, or files in. Out of scope explicit. [audit-workflow](references/audit-workflow.md)
2. **Inventory** — one row per screen: pattern ID, **P2 sub-template when P2**, primary job. [screen-inventory](references/screen-inventory.md)
3. **Classify** — P1–P7 via `@dx-ui` [context-to-choices](../dx-ui/references/context-to-choices.md). **P2:** name **P2a–P2d**. Load matching refs
4. **Score** — [design-review-scorecard](../dx-ui/references/design-review-scorecard.md). Rows **14–15** when P2 / P4; row **16** (color) on every screen
5. **Gap report** — [gap-report-template](references/gap-report-template.md). Every gap links `dx-ui/references/<file>.md`
6. **Prioritize** — [refactor-tiers](references/refactor-tiers.md): P0 → P1 → P2 polish
7. **Plan diff** — minimal change. One pattern family per PR. [incremental-refactor](references/incremental-refactor.md)
8. **Handoff** — family → `@fe-*` + binding primitives. [implement-handoff](references/implement-handoff.md)
9. **Verify** — [verification](references/verification.md). Re-score changed screens

Track follow-up in the product issue tracker.

## Redesign workflow

1. **Context pack** — brief/domain spec, roles, known pain (tickets, analytics if any), fixed constraints (e.g. API cannot change)
2. **Flow discovery from code** — router, nav, deep links → step table, as-is diagram, flow metrics. [flow-discovery](references/flow-discovery.md)
3. **Behavior contract** — implicit business rules in UI code, each Keep / Change / Move to domain. [behavior-contract](references/behavior-contract.md)
4. **Score** — per-screen scorecard (dims 1–16) + flow metrics
5. **Proposal** — to-be flow, pattern chain, per-screen block, as-is vs to-be diff, open decisions. [redesign-proposal-template](references/redesign-proposal-template.md)
6. **Migration** — characterization e2e → code restructure → new UI behind flag (with its i18n keys) → flag-aware redirects → measure on a cohort → cleanup. [redesign-migration](references/redesign-migration.md)
7. **Verify** — re-score, re-measure flow metrics, re-run journey tests. [verification](references/verification.md)

Exemplar: [sample-redesign](references/examples/sample-redesign.md).

## Review-only output (PR)

Short sections in [gap-report-template](references/gap-report-template.md) “PR review”.

## Refactor output (initiative)

Full gap report + phased table + implement-handoff rows. Exemplar: [sample-gap-report](references/examples/sample-gap-report.md).

## Agent rules

- Read the relevant `@dx-ui` reference before scoring. Do not score from memory.
- Compare to a sibling screen with the same job when one exists.
- **Review / Refactor:** smallest change that fixes the gap. Defer polish (tier P2) unless asked.
- **Redesign:** may change pattern, flow, and surface. Never change business rules without an approved spec. Behavior contract is mandatory before the proposal. Mark user-behavior claims **unverified** unless backed by analytics, tickets, or research. Code restructure and visual redesign ship in separate PRs.
- Do not rename or swap component-library APIs in the UX plan. That is implement-handoff + binding.
- Do not change business behavior without a domain/product spec.

## Anti-patterns

| Avoid | Do instead |
| ----- | ---------- |
| Generic “improve UX” bullets | Scored dimensions + cited `@dx-ui` ref |
| Rewrite the page for one P1 gap | Tiered plan ([refactor-tiers](references/refactor-tiers.md)) |
| Architecture inside the UX report | [implement-handoff](references/implement-handoff.md) at code time |
| Score with no keyboard/empty/error check | [verification](references/verification.md) minimum |
| Redesign proposal before reading the flow in code | [flow-discovery](references/flow-discovery.md) first |
| Redesign that silently drops a UI-enforced rule | [behavior-contract](references/behavior-contract.md) rows |
| Restructure and redesign in one PR | Separate PRs ([redesign-migration](references/redesign-migration.md)) |

## Examples

**List loses filters on back from detail** — dim 2 low. Family: Queue / filter persistence. Refs `search-and-filters` + `layout-design`. Tier P1.

**Error toast only “Failed”** — Family: Messaging / copy. Tier P0 if recovery is blocked.

**Primary record opens in a modal** — Family: Overlay choice. Tier P0 or P1 per product spec.

**Approval detail in tabs only** — dim 14 at 0. Family: Detail sub-template → P2b. Ref `page-templates` § P2b. Tier P1.

**Status badges by color only, raw hex in feature code** — dim 16 low. Family: Color / contrast. Refs `color-and-contrast` + `accessibility-wcag`. Tier P0 when the status is essential (WCAG 1.4.1) or essential text fails contrast; raw hex alone is P2.

**"Redesign approvals"** — Redesign mode: discover flow from code, list behavior rules, propose P1 → P2b chain, migrate behind a flag. Exemplar: [sample-redesign](references/examples/sample-redesign.md).

**Login lands on a full data table** — dim 1/15 low. Family: Workbench (P4). Ref `page-templates` § P4. Tier P1.
