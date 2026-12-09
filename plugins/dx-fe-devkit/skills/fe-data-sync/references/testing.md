# Testing data sync

Tooling and layout: `@fe-testing` [msw](../../fe-testing/references/msw.md), [react-query-testing](../../fe-testing/references/react-query-testing.md), [forms-and-mutations](../../fe-testing/references/forms-and-mutations.md), [flaky-and-ci](../../fe-testing/references/flaky-and-ci.md). This page lists the data-sync cases.

## Setup

- Fresh `QueryClient` per test with `retry: false`. Real transport timing is not under test.
- Override handlers per test with `server.use(...)`. Reset after each.
- Handlers use the same path builders and typed builders as production.
- Assert behavior in the DOM (role, name, text), not cache internals.

## Cases

| Area | Case | Assert |
| ---- | ---- | ------ |
| Optimistic | Handler delays response | Row shows new value and per-row pending immediately, other rows untouched |
| Optimistic | Handler returns 500 | Row restored to prior value, error message with retry |
| Optimistic | Handler returns 403 | Restored, permission copy |
| Optimistic | Two rapid toggles | Final state matches the last intent, no flicker to stale value |
| Optimistic | Refetch in flight when mutation starts | Optimistic value not overwritten (cancel) |
| Conflict | Handler returns 409 or 412 with current version | No silent overwrite. Conflict message, server value shown, user's attempt preserved |
| Conflict | "Apply my change again" | Second request carries the new version token |
| Conflict | Handler asserts `If-Match` / version on request | Header or field present and matches the row |
| Polling | Fake timers advance one interval | One extra GET per interval, UI updates |
| Polling | Document hidden | No polling (or per binding) |
| Polling | Terminal state reached | Interval stops |
| Realtime | Fake socket/`EventSource` emits `order.updated` | Mapped query key refetched once, UI shows new data |
| Realtime | Duplicate or out-of-order events | No stale overwrite (push strategy) or one refetch (invalidate) |
| Realtime | Unmount / logout / tenant switch | Connection closed, no state update after unmount |
| Realtime | Drop and reconnect | Backoff observed, scope invalidated once after reconnect |
| Offline | Set offline | Banner shown, no endless spinner, mutation pauses or is blocked per binding |
| Retry | Non-idempotent mutation without key gets 503 | No automatic retry |
| Retry | Keyed mutation gets 503 then 200 | Retried with the same key |

## Techniques

- **Delayed response:** MSW `delay()` or a deferred promise resolved by the test, so the pending state is observable.
- **Conflict:** `server.use(http.patch('*/api/orders/:id', () => HttpResponse.json({ code: 'VERSION_CONFLICT', current: buildOrder({ version: 8 }) }, { status: 409 })))`.
- **Polling:** fake timers plus `await` for the query to settle after each advance. Do not mix real and fake timers in one test. Restore real timers in `afterEach`.
- **SSE/WebSocket:** inject a small fake behind the same transport interface used in app code (`connect(url) → { onEvent, close }`). Stub the global only if the binding client uses it directly. Do not open real sockets in unit tests.
- **Visibility/online:** dispatch `visibilitychange` / `online` / `offline` events, or set the library's focus/online manager.
- **StrictMode:** render once under `StrictMode` and assert one live connection.

## E2E

One smoke per live surface against staging (stream opens, one event updates the row). Conflict flows stay at integration level with MSW ([e2e-scope](../../fe-testing/references/e2e-scope.md)).

## Gate

Run the consumer test command from the binding. Report cases skipped because no transport exists as **unverified**.
