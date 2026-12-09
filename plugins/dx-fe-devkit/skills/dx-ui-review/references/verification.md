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
| WCAG 2.2 | Measure hit areas and apply the 2.5.8 spacing-circle check where needed; focus not hidden by sticky UI or toasts (2.4.11); drag has a single-pointer alternative (2.5.7). See [wcag-22-and-aria-patterns](../../dx-ui/references/wcag-22-and-aria-patterns.md). New widget pattern: run [screen-reader-script](../../dx-ui/references/screen-reader-script.md) |

## Color checks

| Check | Pass criteria |
| ----- | ------------- |
| Automated contrast | Run in a real browser (Playwright + axe). jsdom unit tests cannot compute contrast |
| States | Manual: hover, focus, selected, disabled — [color-and-contrast](../../dx-ui/references/color-and-contrast.md) |
| Dark mode | Manual, only if shipped |
| Record | List each pair tested (foreground/background, state, theme) |

Tooling: `@fe-testing` [accessibility-testing](../../fe-testing/references/accessibility-testing.md). Untested pairs are **unverified**.

## Scorecard re-run

Full `dx-ui` [design-review-scorecard](../../dx-ui/references/design-review-scorecard.md) for changed screens; attach in PR. Include dimensions **14** (P2) and **15** (P4) when those patterns changed; **16** (color) always.

Record the route, state, environment and checks actually performed. Mark unavailable checks **unverified**, not passed; report the ship gate as unverified until required evidence exists. These spot checks do not establish WCAG conformance; use a thorough evaluation for a conformance claim. See W3C [first review limitations](https://www.w3.org/WAI/test-evaluate/preliminary/) and [evaluation report template](https://www.w3.org/WAI/test-evaluate/report-template/).

## Redesign re-measure

| Check | Pass criteria |
| ----- | ------------- |
| Flow metrics | Re-measure per [flow-discovery](flow-discovery.md); compare to baseline and proposal targets |
| Behavior contract | No [behavior-contract](behavior-contract.md) row changed without sign-off |
| Journeys | Characterization e2e green with flag on and off |
| Old links | Old links resolve with the flag both on and off ([redesign-migration](redesign-migration.md)) |

## Regression scope

| Change type | Also smoke-test |
| ----------- | --------------- |
| List toolbar | Sort, pagination, clear filters |
| Permissions | Second role if P0/P1 touched IAM UX |
| Bulk | Select-all scope message |

## Product verify commands

Run gates from the consumer project binding (lint, build, module scripts). Resolve binding per [implement-handoff](implement-handoff.md) § Resolve binding first—not defined in this skill.

## Evidence for handoff

- Before/after notes or screenshots
- Updated scorecard table
- List of `dx-ui` refs applied
