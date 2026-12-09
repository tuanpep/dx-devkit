# Product events

Behavioral events for task metrics. Not errors ([what-to-instrument](what-to-instrument.md)), not CWV. Product owns **which KPIs matter**; FE owns **how events are emitted**. Gate every event by [consent-and-privacy](consent-and-privacy.md).

## Standard task events

| Event | Fire when | Extra props |
| ----- | --------- | ----------- |
| `task_started` | User enters the task (first intentional action, not route hit by redirect/prefetch) | `entry` (source route pattern) |
| `step_viewed` | Funnel step shown | `step` (stable id), `step_index` |
| `task_completed` | Terminal success the user can see (confirmation shown) | `duration_ms` |
| `task_failed` | Terminal failure shown (validation block unresolved, API error page) | `reason` (enum, never message text), `duration_ms` |
| `task_abandoned` | Left without a terminal event (route leave, tab close, timeout) | `last_step`, `duration_ms` |
| `feature_used` | Allowlisted feature action outside a task | `feature` (stable id) |

- Exactly one terminal event (`completed` / `failed` / `abandoned`) per `task_started`. Keep a per-task-run id (`run_id`, random, in memory only).
- `task_abandoned` is inferred: emit on `pagehide`/route leave/session timeout via beacon; do not rely on it arriving.
- Outcome definitions follow [GOV.UK completion rate](https://www.gov.uk/service-manual/measurement/completion-rate): completion = completed ÷ started; start = deliberate entry; failed includes giving up from an error page.

## Naming

`object_action` snake_case (binding may override). `task` / `step` / `feature` ids: stable kebab-case, never labels or translated text, never renamed without a mapping note in the allowlist.

## Required properties

| Prop | Source |
| ---- | ------ |
| `task` / `step` / `feature` | Typed helper arg |
| `route`, `module`, `release` | [tag-schema](tag-schema.md), added by `track()` |
| `flag` exposures | Active flags touching the task (`@fe-flags`), key + variant only |
| `tenant` | Tag-schema rules; updated on switch, cleared on logout |
| `run_id` | Per task run |

No PII, no form values, no free text, no entity ids that identify a person. Pass the [pii-scrub](pii-scrub.md) hook.

## Goals → Signals → Metrics

Template per product goal (process from Google's [HEART paper](https://research.google/pubs/measuring-the-user-experience-on-a-large-scale-user-centered-metrics-for-web-applications/), Rodden et al., CHI 2010):

| Goal | Signal (event/survey) | Metric | Owner |
| ---- | --------------------- | ------ | ----- |
| Approvers finish requests faster | `task_started`→`task_completed` | median/p75 `duration_ms`; completion rate | PM |

HEART mapping for enterprise admin apps:

| Dimension | Use |
| --------- | --- |
| Task success | Primary. Completion rate, error rate, time on task from the events above |
| Happiness | Survey (SEQ/SUS/CSAT) via product tooling, not clickstream |
| Engagement | Optional. Visit frequency is weak for mandatory work tools |
| Adoption / Retention | Optional. Use for new modules or rollouts (`feature_used`) |

## Allowlist and owner

Every event, `task`, `step`, `feature` id lives in the binding's allowlist file: event, props + types, owner, purpose, added date, retired date. `track()` drops anything not listed. No allowlist entry → no event.

## Where it lives

- One `track()` wrapper in the app shell: adds tags, applies consent gate, scrub, sampling, dedupe; the only code that touches the vendor SDK.
- Features import typed helpers (`trackTaskStarted(task)`); never the vendor SDK, never raw event strings.
- Derive events from router and mutation callbacks, not scattered `onClick`s.

## Delivery

| Concern | Rule |
| ------- | ---- |
| Sampling | Default 100% for task events (rates need denominators); sample `feature_used` only if volume demands; sample per user/session, never per event |
| Dedupe | Guard StrictMode/double-render and double-submit by `run_id` + event |
| Offline / queue | Bounded in-memory queue; drop oldest; flush with beacon on `pagehide`; never persist unconsented events; purge on consent withdrawal |
| Internal users | Tag or exclude internal/test traffic (GOV.UK: count genuine users only) |

## Testing

- Inject a fake sink into `track()`; assert event name, props, and **absence** of events when consent is off ([RTL/MSW](../../fe-testing/SKILL.md) or Playwright with the sink on `window`).
- Assert exactly one terminal event per run; assert non-allowlisted event is dropped.

## Redesigns

Baseline before change: instrument the **old** flow first and collect a baseline window; user-derived metrics are never estimated. Same event names and definitions on old and new flow; cohort split by `flag` or `release`. See `@dx-ui-review` [redesign-migration](../../dx-ui-review/references/redesign-migration.md) and [flow-discovery](../../dx-ui-review/references/flow-discovery.md). Worked case: [task-funnel-events](examples/task-funnel-events.md).
