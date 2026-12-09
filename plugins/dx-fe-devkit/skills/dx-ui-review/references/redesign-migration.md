# Redesign migration

Ship a redesign without a big-bang rewrite. Code restructure and visual redesign are **separate PRs** — [refactoring-playbook](../../fe-architecture/references/refactoring-playbook.md) (phases A api → B data → C domain → D ui). Inside phase 3, build the flagged new UI one pattern family per PR ([incremental-refactor](incremental-refactor.md)).

## Phases

| Phase | Work | Skill / ref | Exit criteria |
| ----- | ---- | ----------- | ------------- |
| 0 | Flow discovery + behavior contract + baseline metrics | [flow-discovery](flow-discovery.md), [behavior-contract](behavior-contract.md) | Contract signed off; code-derived baseline recorded; user-derived baseline (completion, error rate, time on task) pulled from existing analytics, or instrumented on the **old** flow before phase 3 |
| 1 | Characterization e2e on **current** journeys (Feathers, *Working Effectively with Legacy Code*) | `@fe-testing` [e2e-scope](../../fe-testing/references/e2e-scope.md) | Each Keep and Move-to-domain BR covered; green on current code |
| 2 | Code restructure (api → data → domain → ui), no visual change | `@fe-architecture` [refactoring-playbook](../../fe-architecture/references/refactoring-playbook.md) | Phase 1 tests still green; Move-to-domain rows done |
| 3 | New UI behind flag, old and new side by side; one pattern family per PR; new i18n keys land with the PR that uses them (old keys kept) | `@fe-flags` [lifecycle](../../fe-flags/references/lifecycle.md), `@fe-i18n` | Flag off = unchanged; flag on passes same journeys; no missing keys in any locale |
| 4 | URL compatibility, **flag-aware**: flag on → old links resolve to new routes with params preserved; flag off → old routes unchanged | `@fe-url-state`, `@fe-flags` | Old deep links, notifications, emails resolve in both flag states |
| 5 | Instrument new flow with the **same** event definitions as the old one (`@fe-observability` [product-events](../../fe-observability/references/product-events.md#redesigns)); before/after on a limited flag cohort first, then widen | `@fe-observability` [what-to-instrument](../../fe-observability/references/what-to-instrument.md) | Flow metrics and scorecard meet proposal targets on the cohort before full rollout |
| 6 | Cleanup: remove old UI and old i18n keys; make redirects unconditional; drop redirects only when traffic proves unused | `@fe-flags` [lifecycle](../../fe-flags/references/lifecycle.md) | Tracked as its own work item with owner + date from phase 3; old code deleted; journeys green |

## Rules

| Rule | Detail |
| ---- | ------ |
| Tests first | No restructure before characterization tests on the current flow |
| Separate PRs | Never mix restructure and redesign in one PR |
| Side by side | Old UI stays reachable until the exit criteria of phase 5 hold |
| Redirects | Follow the flag until phase 6; an unconditional redirect while the flag can be off breaks non-cohort users and rollback |
| Behavior | **Change** BR rows ship only with recorded sign-off; behind the flag |
| Security | Permission gates re-verified for the new surface — `@fe-security` [authorization-ui](../../fe-security/references/authorization-ui.md) |
| Errors | New surfaces keep recovery paths — `@fe-errors` |
| Rollback | Flag off restores the old flow with no data migration |

## Verify

[verification](verification.md) § Redesign re-measure.
