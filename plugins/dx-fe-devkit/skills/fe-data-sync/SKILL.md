---
name: fe-data-sync
description: >-
  Keeping React SPA server state in sync: optimistic updates and rollback,
  409/412 conflict handling, polling vs SSE vs WebSocket, event-driven cache
  invalidation, retry and offline policy. Binding fe-data-sync. Use for inline
  row actions, status toggles, "someone else changed this", live lists, auto
  refresh, reconnect, or mutation retry.
---

# FE data sync (optimistic, conflicts, live updates)

Binding: [repo-binding](../fe-kit/references/repo-binding-template.md#data-sync-fe-data-sync) via `@fe-kit` [resolve-binding](../fe-kit/references/resolve-binding.md). Query/key ownership: `@fe-architecture` [server-state](../fe-architecture/references/server-state.md). This skill owns the sync behavior on top of it.

## Principles

1. **Server is truth** — optimistic only for reversible, low-conflict edits on records the user owns. Status transitions, money, permissions: pessimistic ([optimistic-updates](references/optimistic-updates.md)).
2. **Every optimistic write has a rollback and an invalidate on settle** — per-row pending, never a global spinner ([optimistic-updates](references/optimistic-updates.md)).
3. **Never silently overwrite** — send a version/ETag, handle 409/412 with a visible choice ([conflicts-and-concurrency](references/conflicts-and-concurrency.md)).
4. **Pick the cheapest transport** — focus refetch, then polling, then SSE, then WebSocket. Events invalidate query keys. They do not own state ([polling-and-realtime](references/polling-and-realtime.md)).
5. **Retry by error class** — use [offline-and-retry](references/offline-and-retry.md) for transient failures; `@fe-session` owns [401 replay](../fe-session/references/session-expiry-and-reauth.md#retry-rules).
6. **Cleanup is part of the feature** — unmount, logout, and tenant switch close timers and sockets ([polling-and-realtime](references/polling-and-realtime.md)).

## Read by task

| Situation | Read |
| --------- | ---- |
| Optimistic toggle, rename, reorder, per-row pending | [optimistic-updates](references/optimistic-updates.md) |
| 409/412, version field, "changed by someone else" | [conflicts-and-concurrency](references/conflicts-and-concurrency.md) |
| Live list, auto refresh, SSE, WebSocket, reconnect | [polling-and-realtime](references/polling-and-realtime.md) |
| Retry policy, offline banner, mutation queue | [offline-and-retry](references/offline-and-retry.md) |
| MSW 409/delay, fake timers, socket mocks | [testing](references/testing.md) |
| Binding fields to fill | [project-binding-schema](references/project-binding-schema.md) |
| Worked example (pin toggle + SSE) | [pin-toggle](references/examples/pin-toggle.md) |
| Footguns | [anti-patterns](references/anti-patterns.md) |

## Workflow

| Step | Action |
| ---- | ------ |
| 0 | Binding: server-state lib, transport + client, event→key map, retry policy, idempotency header, version field, polling defaults |
| 1 | Classify the write: reversible and user-owned → optimistic. Workflow, money, permission, regulated → pessimistic |
| 2 | Choose the approach: UI-variables (one view) or cache (several views) ([optimistic-updates](references/optimistic-updates.md)) |
| 3 | Send the version token. Map 409/412 to the conflict UX before writing the happy path |
| 4 | Freshness: focus refetch → polling → SSE/WebSocket per the decision table |
| 5 | Wire events to `invalidateQueries` through the binding's event→key map. Add dedupe, reconnect and cleanup |
| 6 | Retry and offline per error class; leave 401 replay to `@fe-session`. No mutation queue unless the binding allows it |
| 7 | Data-sync gate in [verify matrix](../fe-kit/references/verify-matrix.md#verify-matrix) with the consumer test command. Cases: [testing](references/testing.md) |

## Cross-skill

| Topic | Skill |
| ----- | ----- |
| Query keys, invalidation scope | `@fe-architecture` [server-state](../fe-architecture/references/server-state.md), `@fe-naming` [query-and-mutations](../fe-naming/references/query-and-mutations.md) |
| Error channel (toast vs banner) | `@fe-errors` [api-to-ux](../fe-errors/references/api-to-ux.md) |
| Conflict, pending and stale copy and surfaces | `@dx-ui` [feedback-states](../dx-ui/references/feedback-states.md), [notifications-and-messaging](../dx-ui/references/notifications-and-messaging.md), [collaboration-surfaces](../dx-ui/references/collaboration-surfaces.md) |
| 403 rollback, `connect-src`, socket auth | `@fe-security` [authorization-ui](../fe-security/references/authorization-ui.md), [csp-and-headers](../fe-security/references/csp-and-headers.md) |
| Form submit and pending | `@fe-forms` [submit-and-pending](../fe-forms/references/submit-and-pending.md) |
| INP cost of sync work | `@fe-performance` [optimize-inp](../fe-performance/references/optimize-inp.md) |
| Tests | `@fe-testing` [msw](../fe-testing/references/msw.md), [react-query-testing](../fe-testing/references/react-query-testing.md) |

## Out of scope

Backend concurrency design, CRDT/OT collaborative editing, service-worker background sync, GraphQL subscriptions client choice, non-React clients, push notifications.

## External references

- [TanStack Query — Optimistic updates](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates)
- [TanStack Query — Mutations](https://tanstack.com/query/latest/docs/framework/react/guides/mutations)
- [TanStack Query — Query invalidation](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation)
- [TanStack Query — Network mode](https://tanstack.com/query/latest/docs/framework/react/guides/network-mode)
- [TanStack Query — Window focus refetching](https://tanstack.com/query/latest/docs/framework/react/guides/window-focus-refetching)
- [MDN — Server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
- [MDN — `If-Match`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/If-Match)
- [TkDodo — Concurrent optimistic updates](https://tkdodo.eu/blog/concurrent-optimistic-updates-in-react-query)
