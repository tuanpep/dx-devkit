# Example: "Approve request" task funnel

Illustrative values. Task ids, thresholds, and owners come from the binding and product.

## Goal → Signal → Metric

| Goal | Signal | Metric |
| ---- | ------ | ------ |
| Approvers clear requests with less effort | Task events below | Completion rate, p75 time on task, failure rate by `reason` |
| Redesign does not hurt success | Same events, `flag` cohort | Delta vs baseline |

## Events (allowlist excerpt)

Task id: `approve-request`. Owner: PM Approvals. Common props on all events: `run_id`, `route`, `module`, `release`, `tenant`, `flag`.

| Event | Fired by | Props |
| ----- | -------- | ----- |
| `task_started` | Open of approve drawer from list/detail | `task`, `entry` = `/requests`, `/requests/:id` |
| `step_viewed` | Drawer shows review / comment / confirm | `task`, `step` = `review`, `comment`, `confirm`; `step_index` |
| `task_completed` | Approve API success + confirmation toast | `task`, `duration_ms` |
| `task_failed` | Terminal API error or blocked validation | `task`, `reason` = `validation`, `forbidden`, `conflict`, `server`; `duration_ms` |
| `task_abandoned` | Drawer closed / route left / 30 min idle without terminal event | `task`, `last_step`, `duration_ms` |

Never sent: request title, comment text, approver/requester names or ids.

## Typed helpers (feature code)

```ts
const run = startTask('approve-request', { entry: routePattern });
run.step('comment');
run.complete();            // or run.fail('conflict') ; abandon is automatic on unmount/pagehide
```

`startTask` wraps `track()`; guards single terminal event and StrictMode double-mount.

## Dashboard definitions

| Metric | Definition |
| ------ | ---------- |
| Completion rate | `count(task_completed) ÷ count(task_started)` per `task`, excluding internal users |
| Time on task | p50/p75 `duration_ms` of `task_completed` |
| Failure rate | `count(task_failed) ÷ count(task_started)`, split by `reason` |
| Step drop-off | Per `step`: runs reaching step N+1 ÷ runs reaching step N |

## Baseline vs cohort (redesign)

| Phase | Action |
| ----- | ------ |
| Before change | Ship events on the **old** drawer; collect a baseline window set by product (full business cycles, e.g. ≥2 weeks) |
| Rollout | New drawer behind flag `approve-drawer-v2`; `flag` tag on every event |
| Compare | Cohort `approve-drawer-v2=on` vs baseline and vs `off` concurrent group, same definitions |
| Decide | Targets from the proposal's success criteria; regression on completion or failure rate blocks full rollout |

Dependencies: consent gate applies (no events from users who declined; compare cohort sizes before reading rates); see [consent-and-privacy](../consent-and-privacy.md), [product-events](../product-events.md).
