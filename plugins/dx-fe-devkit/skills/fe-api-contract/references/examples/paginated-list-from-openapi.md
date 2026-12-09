# Example: paginated, sortable `GET /cases` from OpenAPI

Fictional repo. Goal: add a cases list with offset pagination, sort, and a status filter. Tool names are illustrative: follow the binding.

## Binding (filled)

| Field | Value |
| ----- | ----- |
| Spec | `vendor/openapi/admin-api.yaml`, backend tag `v2.14.0` |
| Codegen | `pnpm api:generate` → `libs/api-client/generated/` (committed) |
| Validation | Zod, `critical` (case list is critical) |
| Pagination | offset: `limit`, `offset`; response `{ items, total }` |
| Sort / filter | `sort=<field>:<dir>`; repeated `status` |
| Errors | RFC 9457, header `x-request-id` |

## 1. Regenerate

```bash
# bump the vendored spec to v2.14.0, then
pnpm api:generate
git diff --stat libs/api-client/generated/   # review: new GET /cases, CaseDto, CaseListResponse
```

CI runs the same command plus `git diff --exit-code` on the output dir.

## 2. Domain types (`features/cases/domain/`)

```typescript
export type CaseStatus = 'open' | 'pending' | 'closed' | 'unknown';
export type CaseSortKey = 'createdAt' | 'priority';

export type CaseSummary = { id: string; title: string; status: CaseStatus; createdAt: string };
export type CasePage = { items: CaseSummary[]; total: number };

export type CaseListSearch = {
  page: number; pageSize: number; sort: CaseSortKey; dir: 'asc' | 'desc'; status: CaseStatus[];
};
```

## 3. Wrap and map (`features/cases/api/`)

```typescript
// casesApi.ts
export async function listCases(s: CaseListSearch): Promise<CasePage> {
  const { data, error, response } = await client.GET('/cases', {
    params: { query: toCaseListQuery(s) },
  });
  if (error) throw toApiError(error, response);
  const parsed = caseListResponseSchema.safeParse(data);          // boundary validation
  if (!parsed.success) {
    throw new ContractError({
      operation: 'listCases',
      issues: parsed.error.issues.map((i) => ({ path: i.path.join('.'), message: i.message })), // no payload values
      correlationId: response.headers.get('x-request-id') ?? undefined,
    });
  }
  return mapCaseListResponse(parsed.data);
}

// toCaseListQuery: domain -> wire names, omit empty filters, page -> offset
const WIRE_SORT: Record<CaseSortKey, string> = { createdAt: 'created_at', priority: 'priority' };
export const toCaseListQuery = (s: CaseListSearch) => ({
  limit: s.pageSize,
  offset: (s.page - 1) * s.pageSize,
  sort: `${WIRE_SORT[s.sort]}:${s.dir}`,
  ...(s.status.length ? { status: s.status } : {}),
});
```

The `client.GET` call shape is illustrative (`openapi-fetch` style). Use the bound generator's client, per [codegen](../codegen.md).

`mapCaseListResponse` renames `created_at` → `createdAt` and maps unknown status strings to `'unknown'`. No business rules.

## 4. Validate (`caseSchemas.ts`)

```typescript
const caseDtoSchema = z.object({
  id: z.string(),
  title: z.string(),
  status: z.string(),              // narrowed in the mapper, with 'unknown' fallback
  created_at: z.iso.datetime({ offset: true }),
});
export const caseListResponseSchema = z.object({ items: z.array(caseDtoSchema), total: z.number().int().min(0) });
```

A type-level assertion in the same file checks the schema output is assignable to the generated `CaseDto`.

## 5. URL params (`@fe-url-state`)

`parseCaseListSearch` (domain) decodes `?page=2&pageSize=25&sort=createdAt&dir=desc&status=open&status=pending` with defaults and allowlists ([parse-and-validate](../../../fe-url-state/references/parse-and-validate.md)). Changing a filter resets `page` to 1. The result feeds `queryKey: caseKeys.list(search)` (key factory per `@fe-naming` [query-and-mutations](../../../fe-naming/references/query-and-mutations.md)) and `listCases(search)`.

## 6. Empty states

| `total` | Filters | UI |
| ------- | ------- | -- |
| 0 | none | Empty state with create CTA |
| 0 | some | Filtered empty with clear-filters |
| > 0, page beyond last | any | `replace` to last page |

## 7. MSW and tests

```typescript
http.get(apiUrl('/cases'), ({ request }) => {                     // apiUrl: the shared client's base URL + spec path
  const q = new URL(request.url).searchParams;
  const limit = Number(q.get('limit') ?? 25), offset = Number(q.get('offset') ?? 0);
  const statuses = q.getAll('status');                             // repeated param
  const [field = 'created_at', dir = 'desc'] = (q.get('sort') ?? '').split(':');
  const rows = buildCaseDtos(60)                                   // typed as generated CaseDto[]
    .filter((c) => !statuses.length || statuses.includes(c.status))
    .sort((a, b) => (a[field] < b[field] ? -1 : a[field] > b[field] ? 1 : 0) * (dir === 'asc' ? 1 : -1));
  return HttpResponse.json({ items: rows.slice(offset, offset + limit), total: rows.length });
});
```

| Test | Asserts |
| ---- | ------- |
| `toCaseListQuery` unit | `page=3,pageSize=25` → `offset=50`, empty status omitted, sort wire name |
| Contract test | `caseListResponseSchema.parse(buildCaseListDto())` passes |
| RTL | Page 2 shows rows 26–50, filter change returns to page 1, filtered-empty shows clear action |
| Error | 422 problem+json → `ApiError.kind = 'validation'`, 5xx → error surface with `x-request-id` |

Related: [list-conventions](../list-conventions.md), [codegen](../codegen.md), [boundary-validation](../boundary-validation.md), [mocks-from-contract](../mocks-from-contract.md).
