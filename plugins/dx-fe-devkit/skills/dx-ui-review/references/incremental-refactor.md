# Incremental refactor

Align legacy UI without big-bang rewrites.

## Phasing model

| Phase | Goal | Typical scope |
| ----- | ---- | ------------- |
| **0** | Inventory + score sample flows | Read-only |
| **1** | P0 across module | Trust, a11y, errors |
| **2** | P1-priority gaps per **job cluster** | P1 queue/list screens, then P2 object detail screens |
| **3** | Shared primitives (project binding) | One async wrapper, one toolbar pattern — [implement-handoff](implement-handoff.md) § Resolve binding first |
| **4** | P2 polish | Optional |

## Strangler order (recommended)

1. **New screens** — full `dx-ui` compliance from day one.
2. **High-traffic lists** — toolbar, scroll contract, states.
3. **Details** — route-based, permissions, messaging.
4. **Rare settings** — last.

Do not start with shared library extraction unless two screens already share the same gap.

## One pattern family per iteration

Family names match [implement-handoff](implement-handoff.md).

| Iteration | Families in scope (separate handoff rows) | `@dx-ui` refs |
| --------- | ------ | ------------- |
| A | List chrome + Queue / filter persistence | page-templates P1, layout-design, search-and-filters |
| B | Messaging / copy | feedback-states, notifications-and-messaging |
| C | Table density + Selection & bulk | data-tables-density, selection-and-bulk-actions |
| D | Forms | forms-validation-ux, multi-step-flows |
| E | Detail sub-template | page-templates P2 (P2a–P2d); approval → P2b before tabs/cards |
| F | Workbench (P4) | page-templates P4 only when screen is app home / workbench |
| G | Color / contrast | color-and-contrast, accessibility-wcag |
| H | Power interaction | keyboard-and-power-use, accessibility-wcag |

Complete verification for family A before starting B on the same screens if possible.

## Phase table template

| Phase | Work | Screens | Exit criteria |
| ----- | ---- | ------- | ------------- |
| 1 | P0 gaps | S01–S05 | Trust, accessibility and feedback each score 2; all applicable dimensions above 0 before ship |
| 2a | List alignment | S01,S04 | Dim 2 on template, navigation, search |
| 2b | Detail sub-template | P2 screens | Dim 14 ≥ 1 (target 2) per [design-review-scorecard](../../dx-ui/references/design-review-scorecard.md) |
| 2c | Workbench | P4 home | Dim 15 ≥ 1 (target 2) |

## Redesign

Whole-flow redesign uses [redesign-migration](redesign-migration.md), not this phasing.

## Handoff to implementation

UX plan ends with [implement-handoff](implement-handoff.md):

- Gap IDs → tier → **family row** → `@fe-*` skill → binding area
- Edit binding primitives; do not invent layout chrome
- Verification steps from [verification](verification.md)
