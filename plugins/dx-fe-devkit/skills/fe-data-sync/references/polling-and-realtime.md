# Polling and real-time

UX of live surfaces: `@dx-ui` [collaboration-surfaces](../../dx-ui/references/collaboration-surfaces.md). This page owns transport and cache behavior.

## Decision table

| Need | Use | Why |
| ---- | --- | --- |
| Data is fine when the user returns to the tab | Focus/reconnect refetch (library defaults) | Free, no infra |
| Freshness in tens of seconds, few users | Polling with `refetchInterval` | Simple, stateless, works through proxies |
| Server to client only: notifications, status, progress | **SSE** | One-way, plain HTTP, built-in reconnect in `EventSource` |
| Two-way, high frequency, presence, collaborative cursors | **WebSocket** | Only when the client must also send often |
| Long job progress | Poll the job resource, or SSE for that job | Stop on terminal state (export/import jobs: [file-transfer](../../fe-architecture/references/file-transfer.md#async-job)) |

Choose the first row that meets the need. A transport beyond polling needs a binding entry and a platform owner.

## Polling

- Set `refetchInterval` per query, not globally. Value from the binding default. Typical admin lists: 15–60s.
- `refetchIntervalInBackground` stays `false` (library default). Hidden tabs do not poll.
- Prefer a function that returns `false` once the entity is terminal (job done, order closed).
- Back off on errors: lengthen the interval after failures rather than hammering a degraded API. Keep the previous data on screen.
- Do not poll a list the user is editing inline. Pause polling while an optimistic mutation or open edit exists on those keys: `refetchInterval: () => (queryClient.isMutating({ mutationKey }) > 0 || isEditing ? false : interval)`.
- Focus refetch is on by default and applies to stale data. Disable it per query only when the screen has unsaved local state that a refetch would disturb.
- Show a subtle "Updating…" in the content region, not a focus-stealing toast ([notifications-and-messaging](../../dx-ui/references/notifications-and-messaging.md)).

## Events → cache

| Strategy | Use when | Risk |
| -------- | -------- | ---- |
| **Invalidate by event** (event → query key map → `invalidateQueries`) | Default | One extra GET. Always correct |
| **Push into cache** (`setQueryData` from the payload) | Payload is the complete entity, event rate is high, API round trip is costly | Order, duplicates, partial payloads, auth trimming |

Default to invalidate. Push-into-cache only with: full entity payload, a monotonic `version`/`seq` on events, and a rule to drop events older than the cached row.

Event map (location in the binding):

```ts
// features/orders/data/realtimeEvents.ts
export const orderEventKeys = {
  'order.updated': (e: { id: string }) => [orderKeys.detail(e.id), orderKeys.lists()],
  'order.deleted': (e: { id: string }) => [orderKeys.lists()],
} as const;
```

- One map per slice. The transport layer calls it. Components never subscribe directly.
- Invalidate the narrowest truthful key. A list event does not invalidate every detail.
- Batch bursts: collect keys for ~250ms, dedupe, invalidate once.
- Before flushing a batch, check `queryClient.isMutating({ mutationKey }) === 0` for optimistic mutations on those keys. If any is in flight, hold the keys and flush after the last `onSettled` ([optimistic-updates](optimistic-updates.md)).
- Treat events as hints. The payload never bypasses the API's authorization trimming.

## Ordering and duplicates

- Events may arrive twice, late, or out of order. With invalidate-by-event this is harmless.
- With push-into-cache, compare `version`/`seq`. Ignore anything not newer than the cached row.
- After reconnect, assume events were missed: invalidate the affected scope once (or send `Last-Event-ID` if the server supports resume).
- Your own mutation echoes back as an event. That is fine for invalidate. For push, dedupe by id + version.

## Connection lifecycle

| Concern | Rule |
| ------- | ---- |
| Reconnect | Exponential backoff with jitter, capped (e.g. 1s → 30s). `EventSource` retries on its own. WebSocket needs your loop |
| Degraded | After N failures show a banner "Live updates paused", fall back to polling or manual refresh ([collaboration-surfaces](../../dx-ui/references/collaboration-surfaces.md)) |
| Background tab | Close or pause the stream when hidden if the binding allows. Invalidate on return |
| Offline | Pause on `offline`, resume and invalidate on `online` ([offline-and-retry](offline-and-retry.md)) |
| Cleanup | Close in the effect cleanup on unmount. One connection per app shell, not per component |
| Tenant / user switch, logout | Close, clear `queryClient`, reopen with the new identity. Never reuse a socket across tenants |
| StrictMode | Dev double-mount must not leak a connection. Test it |

## Auth and CSP

- Browsers cannot set custom headers on `EventSource` or `WebSocket`. Use cookie session (BFF) or a short-lived ticket in the URL or first message, per [auth-tokens](../../fe-security/references/auth-tokens.md). Never put a long-lived bearer token in the URL.
- Check `Origin` server-side for WebSocket. Not a client concern, but list it in the platform handoff.
- Add the stream origin to CSP `connect-src` (`wss:` for WebSocket) through the CSP owner ([csp-and-headers](../../fe-security/references/csp-and-headers.md)).
- Refresh or re-ticket on token expiry, then reconnect.
- Multiple tabs: each opens a stream unless the binding adds a shared worker or leader election. Note the cost.

## Perf

Throttle UI updates from high-rate streams. Keep handlers off the render path ([optimize-inp](../../fe-performance/references/optimize-inp.md)).
