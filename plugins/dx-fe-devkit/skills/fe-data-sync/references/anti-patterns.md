# Anti-patterns

| Avoid | Prefer |
| ----- | ------ |
| Optimistic status transition, approval, payment, permission change | Pessimistic with per-row pending ([optimistic-updates](optimistic-updates.md)) |
| `setQueryData` without `cancelQueries` first | Cancel, snapshot, patch, rollback |
| No `invalidateQueries` on settle after an optimistic write | Always invalidate the narrowest key, return the promise |
| Rolling back the whole list from a stale snapshot | Roll back the one row |
| Global spinner or disabled page during a row action | Per-row pending |
| Rapid toggles with no serialization | Mutation `scope` per row, or disable until settled |
| Sending PATCH/PUT with no version token when the API offers one | `If-Match` / version field ([conflicts-and-concurrency](conflicts-and-concurrency.md)) |
| Retrying the same request after 409/412 | Refetch, show conflict choice |
| "Mine wins" or auto-merge of text without user action | Explicit apply/keep choice |
| Leaving the optimistic value on screen after a conflict | Restore server value, then explain |
| Raw `error.message` in the conflict banner | Mapped copy ([api-to-ux](../../fe-errors/references/api-to-ux.md)) |
| Polling in hidden tabs, or one global 1s interval | Per-query interval, foreground only, backoff |
| Polling a list the user is editing inline | Pause on the keys under edit |
| WebSocket for a one-way status feed | SSE, or polling ([polling-and-realtime](polling-and-realtime.md)) |
| Component-level `new WebSocket` / `EventSource` | One client in the shell, event map per slice |
| Event payload written straight into cache with no version check | Invalidate by event, or compare `version`/`seq` |
| Treating events as authoritative over API authorization | Events are hints. Refetch through the API |
| Long-lived bearer token in the stream URL | Cookie or short-lived ticket ([auth-tokens](../../fe-security/references/auth-tokens.md)) |
| Missing `connect-src` entry, found in production | CSP change through the owner ([csp-and-headers](../../fe-security/references/csp-and-headers.md)) |
| Socket survives logout or tenant switch | Close, clear cache, reconnect with new identity |
| No cleanup in effect, double connection under StrictMode | Close in cleanup, test StrictMode |
| Reconnect loop with fixed delay and no cap | Backoff with jitter, "paused" banner after N failures |
| Retrying non-idempotent POST on timeout | Idempotency key reused per intent, or reconcile then retry manually ([offline-and-retry](offline-and-retry.md)) |
| New idempotency key per retry attempt | One key per user intent |
| Endless spinner while offline | Check `isPaused` / `fetchStatus`, show offline banner |
| Offline mutation queue enabled by default | Off unless the binding whitelists keys |
| Server rows copied into `useState` to "make optimistic easier" | Cache or `mutation.variables` ([server-state](../../fe-architecture/references/server-state.md)) |
