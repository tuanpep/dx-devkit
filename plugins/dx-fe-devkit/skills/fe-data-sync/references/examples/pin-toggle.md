# Worked example: inline "Pinned" toggle with optimistic update and SSE invalidation

Fictional app. Paths and names are illustrative. The binding below drives every choice.

## Binding (excerpt)

| Field | Value |
| ----- | ----- |
| Server state | `@tanstack/react-query` 5.x |
| Optimistic | `pinned` on a project row (user-owned). `status` transitions are pessimistic |
| Pin resource | `PUT /projects/:id/pin` and `DELETE /projects/:id/pin`: a per-user resource, no `If-Match`, last write wins |
| Version token | `ETag` / `If-Match` on `PATCH /projects/:id` only (shared fields, not used here) |
| Conflict | `412` + `{ code: 'VERSION_CONFLICT' }` on the project entity |
| Retry | Mutations: no retry |
| Realtime | `sse` via `libs/realtime/sseClient.ts`, cookie auth |
| Event map | `features/projects/data/realtimeEvents.ts`, strategy `invalidate`, batch 250ms |

## Step 1: classify

`pinned` is reversible, personal, and low conflict. Optimistic is allowed. Changing a project's `status` (Draft → Active) is a workflow transition, so it uses a pessimistic mutation in the same table.

The pin is a per-user resource, not a field guarded by the project's `ETag`. An edit to an unrelated project field by someone else therefore cannot fail the pin. Sending the pin through `PATCH` + `If-Match` would raise a false conflict, against the disjoint-field rule in [conflicts-and-concurrency](../conflicts-and-concurrency.md#refetch-and-merge-vs-reload). If the API only offers the entity `PATCH`, escalate to the API owner for a pin endpoint.

## Step 2: choose the approach

The pinned state shows in the list row and in the detail header, so use the **cache** approach.

## Step 3: mutation

```ts
// features/projects/data/mutations.ts
// Count unsettled writes, not mutations waiting for their detail refetch.
const unsettledPins = new WeakMap<QueryClient, number>();

// One hook instance per row component, so the scope serializes this row only.
export function useTogglePinnedMutation(projectId: string) {
  const queryClient = useQueryClient();
  const mutationKey = ['projects', 'togglePinned'];
  return useMutation({
    mutationKey,
    scope: { id: `project-pin:${projectId}` }, // serial per row: no out-of-order responses
    mutationFn: ({ pinned }: TogglePinnedVars) =>
      pinned ? projectsApi.pin(projectId) : projectsApi.unpin(projectId),
    onMutate: async ({ pinned }) => {
      unsettledPins.set(queryClient, (unsettledPins.get(queryClient) ?? 0) + 1);
      await queryClient.cancelQueries({ queryKey: projectKeys.detail(projectId) });
      await queryClient.cancelQueries({ queryKey: projectKeys.lists() });
      const previous = queryClient.getQueryData(projectKeys.detail(projectId));
      queryClient.setQueryData(projectKeys.detail(projectId), (old?: Project) =>
        old ? { ...old, pinned } : old,
      );
      patchRowInLists(queryClient, projectId, { pinned }); // row only, not the whole list
      return { previous };
    },
    onError: (error, _vars, ctx) => {
      if (ctx?.previous) queryClient.setQueryData(projectKeys.detail(projectId), ctx.previous);
      // list rows are repaired by the invalidate in onSettled
    },
    onSettled: () => {
      const remaining = (unsettledPins.get(queryClient) ?? 1) - 1;
      if (remaining === 0) unsettledPins.delete(queryClient);
      else unsettledPins.set(queryClient, remaining);
      // Always reconcile this row. Its detail refetch cannot overwrite another row.
      const detail = queryClient.invalidateQueries({ queryKey: projectKeys.detail(projectId) });
      // Shared lists can overwrite another row's pending optimistic value.
      if (remaining === 0) {
        return Promise.all([
          detail,
          queryClient.invalidateQueries({ queryKey: projectKeys.lists() }),
        ]);
      }
      return detail;
    },
  });
}
```

Callback signatures follow the installed v5 minor. Newer versions pass a `context` argument with the client.

The pin control is also disabled while its row's mutation is pending, so the scope is a second guard, not the only one. See [optimistic-updates](../optimistic-updates.md) and the [TkDodo article](https://tkdodo.eu/blog/concurrent-optimistic-updates-in-react-query).

## Step 4: UX

| State | Behavior |
| ----- | -------- |
| Click | Star fills at once. Row shows a subtle pending style, control disabled until settle |
| Success | Pending style clears. No toast |
| 5xx | Star reverts. Inline toast "Couldn't pin. Try again" with a retry action |
| 403 | Star reverts, permission copy |

No 409/412 row: the pin endpoint has no version token. A pin on a deleted project returns 404. Revert and show "This project no longer exists".

## Step 5: SSE invalidation

```ts
// features/projects/data/realtimeEvents.ts
export const projectEventKeys = {
  'project.updated': (e: { id: string }) => [projectKeys.detail(e.id), projectKeys.lists()],
  'project.deleted': () => [projectKeys.lists()],
} as const;
```

- `sseClient` subscribes once in the app shell and routes events through the map with a 250ms batch.
- The user's own pin echoes as `project.updated`. Coalesce the echo with the mutation's invalidations when possible.
- For an SSE batch, defer a detail key only while that row's pin is pending; defer shared list keys while any pin is pending. Flush deferred keys when the relevant mutations finish, coalescing with settle invalidations so a refetch does not flash an old value.
- After reconnect the client invalidates `projectKeys.lists()` once.
- Logout or tenant switch: `sseClient.close()`, `queryClient.clear()`, reopen under the new identity.
- Platform adds the SSE origin to CSP `connect-src` ([csp-and-headers](../../../fe-security/references/csp-and-headers.md)).

## Step 6: tests (see [testing](../testing.md))

| Test | Assert |
| ---- | ------ |
| Delayed 200 | Star filled while pending, other rows untouched |
| Pin A, then pin B; resolve A while B is still held | A's detail refetch starts. No shared-list refetch yet; B keeps its optimistic value. Resolve B while A's detail refetch is still held: B's detail refetches and shared lists reconcile both rows. Release A's refetch and assert A's detail shows the server value (different from the optimistic patch) |
| 500 | Star reverts, retry action present |
| Fake SSE `project.updated` | List refetched once |
| Fake SSE `project.updated` during a pending pin | That pin's detail and shared lists wait; an unrelated row's detail can refetch |
| Unmount shell | `close` called, no further events handled |

## Checklist result

- [x] Reversible and user-owned
- [x] Cancel, snapshot, rollback, reconcile each detail on settle; defer shared lists until the last pin settles
- [x] Pin is its own resource: no false conflict from unrelated edits
- [x] Events invalidate mapped keys, cleanup on logout
- [x] Status transitions untouched, pessimistic
