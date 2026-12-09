# Redesign proposal template

Requires a finished [flow-discovery](flow-discovery.md) and [behavior-contract](behavior-contract.md). Pattern IDs only from `@dx-ui` [context-to-choices](../../dx-ui/references/context-to-choices.md). Filled exemplar: [sample-redesign](examples/sample-redesign.md).

```markdown
## Redesign proposal — [module / feature]

### Context
- Job(s): [verb phrases]
- Roles: [...]
- Known pain: [tickets / analytics / research — or "unverified"]
- Fixed constraints: [e.g. API cannot change]

### Current state
[As-is diagram + flow metrics from flow-discovery; scorecard 1–16 per screen]

### Target state
[To-be diagram]
**Pattern chain:** P1 work queue → P2b → …

#### Per screen (context-to-choices block)
Job: …
Pattern: …
Surface: route | modal | drawer
Density: …
Filters/fields: …
Copy: …
Chain: …

### As-is vs to-be
| Item | As-is | To-be | Change | Behavior rows |
| ---- | ----- | ----- | ------ | ------------- |
|      |       |       | merged / removed / moved / new | BR-nn |

### Alternatives
[Only where a real choice exists. Option · trade-offs · recommendation. Otherwise omit.]

### Open decisions (product)
| # | Decision | Needed by | Related BR |
| - | -------- | --------- | ---------- |

### Success criteria
User-derived targets name the event/metric from the binding's allowlist ([product-events](../../fe-observability/references/product-events.md)); no estimates.

| Metric | Kind (code / user) | Baseline | Target |
| ------ | ------------------ | -------- | ------ |

### Evidence and limits
[Code read, environments exercised, unverified claims and why. State: single-evaluator review, not a usability test.]
```

## Rules

| Rule | Detail |
| ---- | ------ |
| Cite | Every UX choice names a `dx-ui` reference |
| Contract | Every **Keep** BR appears in the diff table; every **Change** BR appears in open decisions |
| Targets | Set metric targets (steps, context switches, stacked overlays = 0) and scorecard targets |
| No library names | UX plan is pattern + surface; primitives go through [implement-handoff](implement-handoff.md) |
| Claims | User-behavior claims **unverified** unless evidenced |
| Next | Migration plan in [redesign-migration](redesign-migration.md) |
