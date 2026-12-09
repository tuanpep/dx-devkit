# Optimistic updates

Owner of the rules. Query/key structure lives in `@fe-architecture` [server-state](../../fe-architecture/references/server-state.md). Hook names: `@fe-naming` [query-and-mutations](../../fe-naming/references/query-and-mutations.md).

## When allowed

| Allowed (all must hold) | Not allowed (server truth only) |
| ----------------------- | ------------------------------- |
| Reversible with one more write | Workflow / status transitions (approve, submit, close) |
| Low conflict: user owns the record or the field is personal | Money, quotas, inventory, pricing |
| Server almost always accepts it | Permission or role changes |
| Failure is cheap to explain | Regulated or audited entities, deletes that cannot be undone |

Examples that qualify: pin/star, rename own item, reorder own list, toggle a personal preference, mark notification read. Row removal before server ack for regulated entities is out ([feedback-states](../../dx-ui/references/feedback-states.md)). The binding may list extra pessimistic entities.

When unsure, go pessimistic: disable the control, show per-row pending, update on success.

## Pick an approach

| Approach | Use when | Cost |
| -------- | -------- | ---- |
| **UI variables** — render `mutation.variables` while `isPending` | One place on screen shows the change | No cache writes, no rollback code |
| **Cache** — `onMutate` + `setQueryData` + rollback | Several views (list, detail, counters) must agree | Snapshot, rollback, and cancel logic |
| **Pessimistic** — wait for success, then invalidate | Anything in the "not allowed" column | Slower feel, simplest |

Default to UI variables. Move to cache only when a second view needs the value. Cross-component reads: `mutationKey` + `useMutationState`.

## Cache approach (TanStack Query)

1. `onMutate`: `await cancelQueries` for the affected keys, snapshot with `getQueryData`, write with `setQueryData`, return the snapshot.
2. `onError`: restore from the returned snapshot.
3. `onSettled`: `invalidateQueries` on the narrowest truthful key, and return the promise so the mutation stays pending until the refetch ends.

Rules:

- Cancel first or an in-flight refetch overwrites the optimistic value.
- Snapshot and rollback the **row**, not the whole list, when others may write concurrently. Whole-list rollback erases unrelated optimistic rows.
- Invalidate on settle even on success. The server value wins over the guess.
- Concurrent optimistic edits: reconcile each row's own detail on settle. Defer shared lists until the last overlapping write settles; a shared refetch could overwrite another row's optimistic value. Track unsettled writes separately if one can finish while another still awaits its detail refetch. See the [pin example](examples/pin-toggle.md) and [TkDodo](https://tkdodo.eu/blog/concurrent-optimistic-updates-in-react-query).
- Keep the optimistic patch a pure function of the variables. No timestamps or ids you cannot know. Server-computed fields wait for the refetch.
- Callback signatures differ across v5 minors (closure `queryClient` vs a `context.client` argument). Follow the installed version, not this page.

## Pending and rollback UX

| State | UI |
| ----- | -- |
| In flight | Per-row pending: dimmed row or inline spinner, control disabled. No global spinner |
| Success | Row settles. No toast for routine edits |
| Failed, rolled back | Row returns to prior value plus an inline or toast message with retry ([api-to-ux](../../fe-errors/references/api-to-ux.md)) |
| 403 | Roll back and show permission copy ([authorization-ui](../../fe-security/references/authorization-ui.md)) |
| 409 / 412 | Do not auto-roll back silently. Follow [conflicts-and-concurrency](conflicts-and-concurrency.md) |

- Same row, rapid toggles: serialize with a mutation `scope` id per row (`scope` is a `useMutation` option, so that means one hook per row component), or disable the control until settled. Otherwise responses land out of order.
- Announce failure to assistive tech (`role="status"` or `alert` per `@dx-ui` [notifications-and-messaging](../../dx-ui/references/notifications-and-messaging.md)).

## Checklist

- [ ] Write classified reversible and user-owned
- [ ] Approach chosen and noted in the PR
- [ ] Cancel, snapshot, rollback, invalidate on settle
- [ ] Per-row pending and disabled control
- [ ] Failure test with MSW ([testing](testing.md))
