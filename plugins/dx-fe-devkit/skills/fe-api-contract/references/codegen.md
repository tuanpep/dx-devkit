# Codegen

Generate from the pinned spec ([contract-sources](contract-sources.md)). Output is a build artifact, not source.

## What to generate

| Level | You get | Trade-off |
| ----- | ------- | --------- |
| Types only | DTO and path/operation types | Smallest surface. You write the fetch wrapper and query hooks |
| Types + typed client | Typed call per operation | Fewer hand-written calls. Client choice follows the generator |
| Client + query hooks | Ready hooks per operation | Fastest start. Hook query keys and cache rules may not match `@fe-architecture` [server-state](../../fe-architecture/references/server-state.md) |

Default recommendation: types + typed client, with query hooks hand-written in `data/`. This keeps query keys and cache policy under kit rules. Choose generated hooks only if the binding documents how keys and invalidation map to the kit.

## Tool options (binding choice, not a mandate)

| Tool | Notes |
| ---- | ----- |
| `openapi-typescript` + `openapi-fetch` | Types plus a small typed fetch client. **Maintenance mode since Sep 19, 2026**, no further updates incl. security patches ([maintainer announcement](https://github.com/openapi-ts/openapi-typescript/issues/2874)). Do not start new projects on it without a replacement plan |
| `@hey-api/openapi-ts` | Plugins for SDK, types, schemas, and several HTTP clients (Fetch, Axios, Next.js, Nuxt, Angular). Pin an exact version: docs say initial development |
| Orval | Generates clients, React Query/SWR hooks, MSW mocks, and Zod schemas per its site |
| Kubb | Plugin-based generator. Check its docs before binding |

Re-check each tool's docs and maintenance status when binding. Record the choice and the exact version.

## Output location

| Rule | Detail |
| ---- | ------ |
| Dir | Binding decision, e.g. `libs/api-client/generated/` or `src/shared/api/generated/` |
| Never hand-edit | A header comment or lint ignore marks it. Fix by changing spec, config, or a wrapper |
| Committed or not | Committed (reviewable, drift check by diff) or built in CI (smaller repo). Pick in binding. If not committed, typecheck must run after generation |
| Command | One script, e.g. `pnpm api:generate`. Same command locally and in CI |
| Lint/format | Exclude generated dir from lint, include in typecheck |
| Import rule | Only `features/*/api/` and the shared client module import from it. Enforce with an import-boundary lint rule |

## Wrap in feature `api/`

```text
features/cases/api/
  casesApi.ts      calls generated client, returns domain types
  mapCase.ts       DTO -> domain (no business rules)
  caseSchemas.ts   runtime schemas, if binding validates
```

```typescript
// casesApi.ts: the only place that touches generated types
import { client } from '@/shared/api/client';
import { mapCaseList } from './mapCase';

export async function listCases(params: CaseListParams): Promise<CasePage> {
  const { data, error } = await client.GET('/cases', { params: { query: toQuery(params) } });
  if (error) throw toApiError(error);
  return mapCaseList(data);
}
```

The call shape above is illustrative (`openapi-fetch` style). Use the bound generator's client (the binding example names Hey API), not `openapi-fetch`, for new projects.

## Rules

- **DTO → domain in `api/`**. Mappers hold no business rules ([layer-responsibilities](../../fe-architecture/references/layer-responsibilities.md)).
- **Do not leak generated types into `ui/` or `domain/`.** Domain types are hand-written, even if the shape matches today.
- **Wire field names stay as the contract defines them** inside `api/` ([api-and-domain-types](../../fe-naming/references/api-and-domain-types.md)). Rename only in the mapper.
- **One shared client module** sets base URL, auth, request id header, and error normalization. Features do not construct clients.
- **Mutations**: map domain input → request DTO in `api/` too.
