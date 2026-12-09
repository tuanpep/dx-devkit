# Offline and retry

Retry-vs-surface rules: `@fe-errors` [api-to-ux](../../fe-errors/references/api-to-ux.md). This page sets the policy by error class.

## Retry by error class

| Class | Queries | Mutations |
| ----- | ------- | --------- |
| Network failure, timeout | Retry with backoff (library default is fine) | **Only** idempotent or keyed. A timeout may mean it committed |
| 5xx (502/503/504) | Retry with backoff | Same as above |
| 429 | Retry after `Retry-After` if present | Same, honor `Retry-After` |
| 400/422 validation | No retry | No retry ([server-errors](../../fe-forms/references/server-errors.md)) |
| 401 | No generic retry; delegate to `@fe-session` [401 retry rules](../../fe-session/references/session-expiry-and-reauth.md#retry-rules) | Same owner and rules |
| 403, 404 | No retry | No retry |
| 409 / 412 | No retry | No retry. See [conflicts-and-concurrency](conflicts-and-concurrency.md) |

- TanStack Query retries failed queries (default 3, exponential backoff) for **every** error class, 4xx included, and does not retry mutations unless `retry` is set. To get the "no retry" rows above for queries, set `retry` as a function of the error class on the QueryClient. Check these defaults in the installed version.
- Set mutation `retry` only for mutations that pass the idempotency test below. Set `retry` as a function of the error class, not a bare number.
- Test QueryClients use `retry: false` (`@fe-testing`).

## Idempotency

For transient failures such as timeouts, a mutation is retry-safe only if one of these holds:

1. HTTP semantics make it idempotent (PUT to a fixed id, DELETE of a fixed id) and the API honors that.
2. It carries the binding's **idempotency key** header and the server dedupes.

Rules for the key:

- Generate once per user intent, when the user triggers the action. Not per attempt.
- Reuse the same key on every retry of that intent. New intent, new key.
- Keep it in the mutation variables so retries and resumes reuse it.
- If neither guarantee holds, preserve the draft and reconcile status before offering a manual retry ([api-to-ux](../../fe-errors/references/api-to-ux.md)).

## Offline

| Concern | Rule |
| ------- | ---- |
| Detect | The library's online manager, backed by `navigator.onLine`. It is a hint, not proof of reachability |
| Default behavior | `networkMode: 'online'`: queries and mutations pause when offline and resume on reconnect. A pending query can show `fetchStatus: 'paused'`, not an error |
| UI | Banner "You're offline. Changes will send when you reconnect" or "Reconnect to save", per [notifications-and-messaging](../../dx-ui/references/notifications-and-messaging.md) |
| Stale data | Keep cached rows, label as possibly stale ([feedback-states](../../dx-ui/references/feedback-states.md)) |
| Spinners | Check `isPaused` / `fetchStatus` so offline does not show an endless loading state |
| Reconnect | Refetch stale queries and re-sync live streams once ([polling-and-realtime](polling-and-realtime.md)) |

## Mutation queue (only if binding allows)

Default: no offline mutation queue. Offline writes in admin apps cause silent late conflicts.

If the binding enables it:

- Whitelist mutation keys. Only reversible, idempotent, keyed writes.
- Persisting paused mutations across reloads needs default `mutationFn` per `mutationKey` (functions are not serializable). Follow the TanStack persist-mutations guide.
- Show queued count and let the user cancel before send.
- Every replay goes through the version-token path. Expect 409/412 on replay and handle them.
- Never queue permission, money, or workflow transitions.
- Clear the queue on logout or tenant switch.
