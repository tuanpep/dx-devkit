---
name: fe-performance
description: >-
  React performance: Core Web Vitals (LCP, INP, CLS), bundle and Lighthouse
  budgets, SPA route-transition timing, table/chart lazy boundaries. Code
  splitting stays in fe-architecture. Binding fe-performance (budget command,
  Lighthouse CI, image loader). Use when pages feel slow, CWV regresses, bundle
  grows, large tables or dashboards ship, or verify matrix points here.
---

# FE performance

Binding: [repo-binding](../fe-kit/references/repo-binding-template.md#performance-fe-performance) via `@fe-kit` [resolve-binding](../fe-kit/references/resolve-binding.md). Chunk boundaries: [fe-architecture code-splitting](../fe-architecture/references/code-splitting.md). This skill **optimizes** CWV/budgets. Emit/report: `@fe-observability`. Schema: [project-binding-schema](references/project-binding-schema.md).

## Principles

1. **Measure first** — binding Lighthouse/budget (and observability RUM) before micro-opts ([measurement-workflow](references/measurement-workflow.md)).
2. **One bottleneck** — LCP subparts, INP interaction, or CLS shifts. No blanket `memo` ([cwv-and-bundle](references/cwv-and-bundle.md)).
3. **SPA reality** — check whether the RUM/tool version supports soft navigations. Standard CrUX ≠ experimental. Budget product route readiness apart from full loads ([spa-rum-and-transitions](references/spa-rum-and-transitions.md)).
4. **Slice-friendly** — heavy deps behind route or in-page `lazy`. Queries in `data/` ([server-state](../fe-architecture/references/server-state.md)).

## CWV thresholds (field, p75)

| Metric | Good | Poor | Enterprise focus |
| ------ | ---- | ---- | ---------------- |
| **LCP** | ≤ 2.5 s | > 4 s | Shell + first meaningful content in app chrome |
| **INP** | ≤ 200 ms | > 500 ms | Table filter, row open, modal open, bulk actions |
| **CLS** | ≤ 0.1 | > 0.25 | Skeletons, table pagination, async banners |

Source: [web.dev vitals](https://web.dev/articles/vitals). Segment **mobile and desktop**.

## Read by task

| Symptom or change | Read |
| ----------------- | ---- |
| Slow first paint / login shell | [optimize-lcp](references/optimize-lcp.md) |
| Laggy click / typing / filter | [optimize-inp](references/optimize-inp.md) |
| Layout jump | [optimize-cls](references/optimize-cls.md) |
| Bundle grew / CI budget failed | [bundle-budgets](references/bundle-budgets.md) + [code-splitting](../fe-architecture/references/code-splitting.md) |
| Client nav slow (no full reload) | [spa-rum-and-transitions](references/spa-rum-and-transitions.md) |
| Large table (10k rows, virtualization, selection) / long form | [large-tables-and-forms](references/large-tables-and-forms.md) ([example](references/examples/large-table-10k-rows.md)) |
| Chart / dashboard / editor / MF | [enterprise-screens](references/enterprise-screens.md) |
| What to run in CI / locally | [measurement-workflow](references/measurement-workflow.md) |
| Metric cheat sheet | [cwv-and-bundle](references/cwv-and-bundle.md) |
| Binding fields | [project-binding-schema](references/project-binding-schema.md) |

## Workflow

| Step | Action |
| ---- | ------ |
| 0 | Binding: budget command, Lighthouse config, image loader, RUM owner |
| 1 | Reproduce on throttled mobile lab (DevTools) or binding CI URL |
| 2 | Classify: LCP / INP / CLS / transfer size / custom route timing |
| 3 | Smallest change that moves that bottleneck (task table) |
| 4 | [verify-matrix](../fe-kit/references/verify-matrix.md): budget / Lighthouse if configured |
| 5 | If bound, run the repo React diagnostics command on the changed UI (`react-doctor --scope changed` when that is the binding command) |

## Cross-skill

| Topic | Skill |
| ----- | ----- |
| `React.lazy` on `*Page`, MF | `@fe-architecture` |
| Chunk-load recovery after deploy | `@fe-errors` |
| RUM emit, release tags, error reporting | `@fe-observability` |
| Virtualized table UX | `@dx-ui` [data-tables-density](../dx-ui/references/data-tables-density.md) |
| RHF subscription scope, field arrays | `@fe-forms` [field-wrappers](../fe-forms/references/field-wrappers.md) |
| Debounced URL writes | `@fe-url-state` [SKILL](../fe-url-state/SKILL.md) |
| Query placement, stale rows | `@fe-architecture` [server-state](../fe-architecture/references/server-state.md) |
| Mantine tree-shaken imports | `@fe-mantine` |
| Deep LCP trace (MCP) | User skill `debug-optimize-lcp` + Chrome DevTools MCP ([external-catalog](../fe-kit/references/external-catalog.md)) |

## Out of scope

CDN/edge cache policy, backend TTFB (platform), marketing/SEO landings, non-React stacks, SDK wiring / PII scrub / source-map upload (`@fe-observability`). When TTFB dominates LCP, record the handoff in binding.
