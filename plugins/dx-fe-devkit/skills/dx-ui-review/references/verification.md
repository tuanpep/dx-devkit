# Verification after UX refactor

Re-run after changes; compare to pre-change scorecard.

## Minimum manual (per changed screen)

| Check | Pass criteria |
| ----- | ------------- |
| Keyboard | Tab through primary path; activate main actions |
| List loop | Open detail (if applicable) → back → filters/page preserved per spec |
| Detail sub-template | P2 matches job (e.g. approval → P2b actions visible; low complexity → P2a not over-tabbed) |
| Workbench (P4) | 5–9 modules; module errors isolated; not a disguised full list home |
| Empty | Global empty vs filtered empty distinguishable |
| Error | Recoverable error shows reason+fix + retry if applicable |
| Overlay | When cancellation is available, Escape dismisses; focus returns to trigger or a logical next target if appropriate |
| Zoom 200% | No loss of primary function |

## Scorecard re-run

Full `dx-ui` [design-review-scorecard](../../dx-ui/references/design-review-scorecard.md) for changed screens; attach in PR. Include dimensions **14** (P2) and **15** (P4) when those patterns changed.

Record the route, state, environment and checks actually performed. Mark unavailable checks **unverified**, not passed; report the ship gate as unverified until required evidence exists. These spot checks do not establish WCAG conformance; use a thorough evaluation for a conformance claim. See W3C [first review limitations](https://www.w3.org/WAI/test-evaluate/preliminary/) and [evaluation report template](https://www.w3.org/WAI/test-evaluate/report-template/).

## Regression scope

| Change type | Also smoke-test |
| ----------- | --------------- |
| List toolbar | Sort, pagination, clear filters |
| Permissions | Second role if P0/P1 touched IAM UX |
| Bulk | Select-all scope message |

## Product verify commands

Run gates from the consumer project binding (lint, build, module scripts). Resolve binding per [implement-handoff](implement-handoff.md) § Resolve binding first—not defined in this skill.

## Visual evidence

The binding selects the tiers ([repo-binding § Testing](../../fe-kit/references/repo-binding-template.md#testing-fe-testing)). The manual minimum above applies with any tier.

| Tier | Evidence | Use when |
| ---- | -------- | -------- |
| A · Screenshots | Before/after captures of changed screens per state below (agent browser or manual) | Binding `Screenshot evidence for reviews: yes`, or no other tier is bound |
| B · Workbench stories | Storybook (or equivalent) story per wrapper state | Shared wrapper or state coverage; binding names the workbench |
| C · Visual regression | Automated diff against baselines ([visual-regression](../../fe-testing/references/visual-regression.md)) | Only when binding defines command **and** baseline policy |

**States per screen (tier A):** default, loading, global vs filtered empty, error, permission-denied, narrow width, dark scheme (if shipped), forced colors (when shipped/bound), RTL (if shipped), 200% zoom and 320 CSS px reflow (browser zoom / viewport, not `deviceScaleFactor`) (content pages; tables/grids exempt). Per-wrapper/component story states (tier B): [visual-regression § Storybook](../../fe-testing/references/visual-regression.md#storybook-as-the-state-matrix). Skip a state that does not apply and record it as **—**. Binding may narrow the list.

| Rule | Detail |
| ---- | ------ |
| Attach to the finding | Link the capture or story from the gap report row or PR |
| Evidence, not a verdict | Screenshots do not pass a screen; scores still come from the scorecard |
| Deterministic capture | Fixed data (MSW / fixtures), frozen time, animations disabled, fonts loaded |
| No secrets | Never capture or commit auth tokens, real user data or PII; use seeded accounts |
| Baselines | Baseline updates need human review of the diff; never auto-accept |
| Missing tooling | Record an **evidence gap** with the unbound tier; do not invent commands |

## Evidence for handoff

- Before/after notes or screenshots (tiers above)
- Updated scorecard table
- List of `dx-ui` refs applied
