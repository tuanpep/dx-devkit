# Gap report template

Every gap **must** cite: `dx-ui/references/<file>.md` § concept (not line numbers).

Scorecard: copy dimensions from `@dx-ui` [design-review-scorecard](../../dx-ui/references/design-review-scorecard.md). Use **—** when a row does not apply and **unverified** when evidence is missing, with the missing check recorded. Do not claim the ship gate passed for unverified applicable rows. **Minimum ship:** 2 on trust (7), accessibility (9), feedback (5); none at 0.

Filled exemplar: [sample-gap-report](examples/sample-gap-report.md).

## PR review (short)

```markdown
## UX review — [PR title]

**Scope:** [screens]
**Pattern(s):** P1 / P2 (+ P2a–P2d if detail) / …
**Sibling reference:** [name or n/a]
**Evidence and limits:** [observed routes, states, environment, checks performed; unverified checks and why]

### Scorecard (0–2)
| Dimension | Score | Note |
| --------- | ----- | ---- |
| 1 Template fit | | |
| 2 Navigation loop | | |
| 3 Overlay choice | | |
| 4 Table density | | |
| 5 Feedback states | | |
| 6 Microcopy | | |
| 7 Trust / server | | |
| 8 Spacing hierarchy | | |
| 9 Accessibility | | |
| 10 Search / filters | | |
| 11 Permissions | | |
| 12 Messaging channel | | |
| 13 Scope | | |
| 14 Detail sub-template | — | Required when pattern is P2 |
| 15 Workbench layout | — | Required when pattern is P4 |
| 16 Color use | | Applies to every screen |

### Blockers (P0)
- [ ] [Gap] → ref: `…` → proposed fix (1 sentence) → evidence: [screenshot / story link, or evidence gap]

### Should fix (P1)
- …

### Notes (P2, optional)
- …

**dx-ui refs used:** [list]
```

## Full audit (initiative)

```markdown
## UX gap report — [module / epic]

### Executive summary
[2–3 sentences: consistency, trust, a11y risk]

### Inventory
[Link or embed screen-inventory table]

### Evidence and limits
[Environment, sampled routes and states, checks performed, and outstanding checks]

### Findings by screen

#### [S01] [name]
- **Pattern:** [P1–P7; add P2a–P2d or a justified hybrid only for P2]
- **Scorecard:** [table incl. 14–15 when applicable; 16 always]
- **Gaps:**
  1. **[G-S01-1 · Tier]** [Observation] — criterion: `dx-ui/...` — **Fix:** [minimal change] — **Evidence:** [screenshot / story link, or evidence gap]

### Cross-cutting gaps
| Theme | Screens | Ref | Single fix? |
| ----- | ------- | --- | ----------- |
| Bounded scroll | S01,S03 | data-tables-density | Shared layout primitive in project binding |

### Refactor phases
[From incremental-refactor.md]

### Implement handoff
| Gap ID | Tier | Family | Skill | Binding area |
| ------ | ---- | ------ | ----- | ------------ |
| G-S01-1 | P1 | [exact family from implement-handoff] | [implementation skill or binding] | [binding area] |

### Verification plan
[From verification.md]
```

Family names: [implement-handoff](implement-handoff.md).

## Gap writing rules

| Good | Bad |
| ---- | --- |
| “List resets filters on back; violates queue persistence” | “Improve navigation” |
| Ref `search-and-filters` + `layout-design` | “Make it like Ant Design Pro” |
| One fix per gap | Bundle ten unrelated edits |
| Name sub-template + `page-templates` § P2 | “Tabs on simple detail” without P2a vs P2c |
