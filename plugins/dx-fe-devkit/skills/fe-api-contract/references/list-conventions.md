# List conventions

One shape for every list endpoint the SPA consumes. Backend defines the wire format. FE fixes how it is built, parsed, and mapped. URL side: `@fe-url-state`.

## Layers

```text
URL search params  ->  *ListSearch (domain)  ->  request params (api/)  ->  response page  ->  CasePage (domain)
 fe-url-state          typed, defaulted          toQuery()                  validated          items + paging
```

`ui/` and `data/` use `*ListSearch` and `*Page`. Wire names (`limit`, `offset`, `sort_by`) appear only in `api/`.

## Pagination

| Style | Fits | FE shape |
| ----- | ---- | -------- |
| Offset (`page`+`pageSize` or `offset`+`limit`) | Admin tables, jump to page N, known total | `{ items, total, page, pageSize }` |
| Cursor (`cursor`+`limit`) | Feeds, large or live data, no total | `{ items, nextCursor }`. No page numbers in URL |

Rules:

- Pick per endpoint family in binding. Do not mix on one screen.
- Offset: `page` is 1-based in `*ListSearch`. Convert to wire offset in `api/`.
- Cursor: the cursor is opaque. Do not parse or build it. Keep cursors out of shareable URLs unless the backend guarantees they are stable and not user-bound.
- `pageSize` comes from the binding allowlist. Clamp before the request.
- Include every list param in the query key ([server-state](../../fe-architecture/references/server-state.md)).

## Sort

| Item | Rule |
| ---- | ---- |
| Shape | Domain: `{ sort: 'createdAt', dir: 'desc' }`. Wire shape from binding, e.g. `sort=createdAt:desc` or `sort=-createdAt` |
| Allowlist | Sort keys are a closed enum in `domain/`. Map to wire field names in `api/` |
| Default | Always set. Stable tiebreak (e.g. id) is a backend requirement; flag it if missing, since paging on a non-unique sort repeats or skips rows |
| Multi-sort | Only if the contract supports it. Encode as an ordered array |

## Filter

| Item | Rule |
| ---- | ---- |
| Encoding | Flat params per field (`status=open&status=pending`) or a bound filter DSL. One convention in binding |
| Arrays | Match the `@fe-url-state` array convention so URL and wire stay aligned |
| Dates | ISO date or datetime, inclusive/exclusive end documented in binding |
| Text search | One `q` param. Debounce per `@fe-url-state` |
| Omit empty | Drop undefined/empty filters from the request. Do not send `status=` |
| Changing filter | Reset `page` to 1 |

## Server vs client sort/filter

| Condition | Do |
| --------- | -- |
| Dataset paged on the server | Server sort and filter only. Client sort on one page misleads |
| Small, fully loaded set (bound max, e.g. ≤ 500 rows) | Client sort/filter is allowed. Say so in binding |
| Mixed | Not allowed on one table |

## Totals and empty states

| Case | Treat as |
| ---- | -------- |
| `total = 0`, no filters active | **Empty**: first-use state, create CTA |
| `total = 0`, filters active | **Filtered empty**: "no matches", clear-filters action |
| Page beyond last (`page > pages`) | Redirect to last page, using `replace` |
| Total expensive or missing | Show "more" affordance, not a page count. Use cursor style |

Total can change between requests. Do not cache `total` separately from the page.

## URL param mapping

| URL (`fe-url-state`) | `*ListSearch` | Wire (binding) |
| -------------------- | ------------- | -------------- |
| `page` | `page` (1-based) | `offset = (page-1)*pageSize` |
| `pageSize` | `pageSize` | `limit` |
| `sort`, `dir` | `sort`, `dir` | `sort=<wireField>:<dir>` |
| `status` (repeat) | `status: string[]` | `status` repeated |
| `q` | `q` | `search` |

Fill the real mapping in binding. Worked example: [paginated-list-from-openapi](examples/paginated-list-from-openapi.md). UI patterns: `@dx-ui` [data-tables-density](../../dx-ui/references/data-tables-density.md). Export endpoints reuse the same list params and `toQuery()`: `@fe-architecture` [file-transfer](../../fe-architecture/references/file-transfer.md#export).
