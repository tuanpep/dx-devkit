# Project binding schema (`fe-data-sync`)

Repository file: section in `.cursor/skills/project-binding.md` or skill split path.

## Required fields

| Field | Content |
| ----- | ------- |
| **Server-state library** | e.g. `@tanstack/react-query` + version (callback signatures differ by version) |
| **Optimistic policy** | Entities and fields allowed optimistic. Everything else pessimistic |
| **Version / ETag field** | `ETag` + `If-Match`, or body field `version` / `updatedAt`. `none` if the API has no token |
| **Conflict signal** | Status (`409` / `412`) and error `code`, plus whether the body returns the current entity |
| **Retry policy** | Query retries, mutation retry rule, `Retry-After` handling, link to the transport module |
| **Idempotency header** | Header name (e.g. `Idempotency-Key`) and which endpoints require it. `none` means no key-based retry |
| **Polling defaults** | Default `refetchInterval` per screen class, background polling yes/no, error backoff |
| **Realtime transport** | `none` \| `sse` \| `websocket` + client module path |

## Optional fields

| Field | Content |
| ----- | ------- |
| **Event → query-key map** | Path, e.g. `features/<slice>/data/realtimeEvents.ts` |
| **Stream endpoint + auth method** | Cookie, ticket endpoint, subprotocol. CSP `connect-src` owner |
| **Cache strategy per event** | `invalidate` (default) or `push` with the version field used for ordering |
| **Reconnect policy** | Backoff range, max failures before "live updates paused" banner |
| **Focus refetch default** | On/off globally, screens that opt out |
| **Offline mutation queue** | `off` (default) or whitelisted mutation keys + persister |
| **Conflict UX component** | Shared banner / dialog path |
| **Batch window (ms)** | Event invalidation batching, e.g. `250` |

## Example snippet

```markdown
## Data sync (`fe-data-sync`)

| Field | Value |
| ----- | ----- |
| Server state | `@tanstack/react-query` 5.x |
| Optimistic | Row pin/star, own saved views. All status transitions pessimistic |
| Version token | `ETag` / `If-Match` on PATCH and DELETE |
| Conflict | `412` + `{ code: 'VERSION_CONFLICT', current }` |
| Retry | Queries: library default. Mutations: only with `Idempotency-Key`, `retry: 2`, 5xx/network only |
| Idempotency | `Idempotency-Key` header, required on POST |
| Polling | Lists 30s, detail 15s, foreground only, backoff ×2 to 120s |
| Realtime | `sse` via `libs/realtime/sseClient.ts`, cookie auth |
| Event map | `features/*/data/realtimeEvents.ts`, strategy `invalidate`, batch 250ms |
| Offline queue | off |
```
