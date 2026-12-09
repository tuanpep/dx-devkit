# Query keys & data hooks

TkDodo-style keys per [server-state](../../fe-architecture/references/server-state.md).

## Factory file

- `data/queryKeys.ts` or `data/<entity>/queryKeys.ts`
- Export **object** or factory functions — one naming style per module:

```typescript
export const orderKeys = {
  all: ['orders'] as const,
  lists: () => [...orderKeys.all, 'list'] as const,
  list: (filters: OrderListFilters) => [...orderKeys.lists(), filters] as const,
  details: () => [...orderKeys.all, 'detail'] as const,
  detail: (id: string) => [...orderKeys.details(), id] as const,
};
```

## Key segments

| Segment | Style |
| ------- | ----- |
| Root | Plural domain noun `orders`, `contracts` |
| Kind | `'list'`, `'detail'`, `'infinite'` |
| Params | Serialize filters object — stable sort if binding requires |

Every `queryFn` variable part must appear in `queryKey`.

## Tenant-scoped roots (binding scope model ≠ `none`)

When the `@fe-session` binding sets a tenant/org scope, the scope id prefixes the root so a scope switch can purge one prefix and late responses cannot land in another scope's cache:

```typescript
export const orderKeys = {
  all: (scopeId: string) => ['t', scopeId, 'orders'] as const,
  lists: (scopeId: string) => [...orderKeys.all(scopeId), 'list'] as const,
  list: (scopeId: string, filters: OrderListFilters) => [...orderKeys.lists(scopeId), filters] as const,
  details: (scopeId: string) => [...orderKeys.all(scopeId), 'detail'] as const,
  detail: (scopeId: string, id: string) => [...orderKeys.details(scopeId), id] as const,
};
```

- Factories stay plain functions. Query hooks read `scopeId` from the shell session provider (e.g. `useScopeId()`) and pass it in; callers never pick a scope.
- Scope-free keys (current user, feature catalog) keep the unprefixed shape and are listed in the binding.
- Purge on switch: `removeQueries({ queryKey: ['t', oldScopeId] })`, or `clear()` per [tenant-and-org-switching](../../fe-session/references/tenant-and-org-switching.md).

## Hook names

| Hook | File |
| ---- | ---- |
| `useOrderListQuery(filters)` | `queries.ts` |
| `useOrderQuery(id)` | `queries.ts` |
| `useCreateOrderMutation()` | `mutations.ts` |

Not `getOrders` hook — reserve `get` for non-hook fetch if used.

## Options helpers

- `orderListQueryOptions(filters)` — when colocating `queryOptions` for loaders/router.
- Suffix `QueryOptions` / `MutationOptions` for shared option builders.

## Invalidation helpers

- `invalidateOrderList(queryClient)` in `data/` if repeated — verb `invalidate` + key kind. Event → key maps and optimistic patches: `@fe-data-sync`.