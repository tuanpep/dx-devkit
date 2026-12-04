# Sync patterns (UI ↔ URL)

## One direction of truth

Pick one pattern per screen and document in the slice:

| Pattern | When |
| ------- | ---- |
| **URL-first** | URL updates drive `useMemo` parse → query; best for shareable lists |
| **Controlled bridge** | Local input state + debounced URL write; best for search boxes |

Avoid two writers (form internal state and URL) without an explicit sync effect.

## History: replace vs push

| User action | History |
| ----------- | ------- |
| Typing in search, dragging range, toggling filters | **replace** (no back-stack spam) |
| “Save this view”, named bookmark, major context change | **push** (optional) |
| Reset filters | **replace** to default query |

React Router: second arg `{ replace: true }` on `setSearchParams` ([docs](https://reactrouter.com/api/hooks/useSearchParams)).

## Debounce

Text search: debounce URL updates (binding `debounceMs`, often 200-400). Fetch layer can use the same debounced value so you do not refetch on every keypress.

Cancel pending writes on external navigation (including Back/Forward) and unmount. Rehydrate the local input from the committed URL after navigation. The pending input is a draft, not a second fetch source.

## Functional updates

Update related keys (for example, filter plus page reset) in one router setter call. React Router callback updates do not queue like `setState`; separate calls in one tick can lose changes. Clone the current params, change only owned keys, and preserve other features' keys.

## React Query

After URL parse stabilizes:

```typescript
const filters = useOrderListSearch(); // from URL
const query = useOrderListQuery(filters);
```

Derive the query key and request from the same validated filters. A changed key selects/fetches the corresponding data according to the query cache policy; do not add a parallel invalidate/refetch effect just because the URL changed.

## Clear / reset

“Clear filters” should set URL to **defaults** (minimal query or omit default keys per binding style) and reset any bridge state (search input value).

## Share links

Optional helper: `buildOrderListUrl(filters)` in `domain/` for “Copy link” actions — must use the same serializer as navigation.
