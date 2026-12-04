---
name: fe-url-state
description: >-
  React URL search params: when filters, sort, pagination, and tabs belong in
  the query string; parse/validate untrusted input; history replace vs push;
  React Query key sync; router APIs via binding. Binding fe-url-state. Use for
  list filters, shareable views, back/forward tables, deep links, or
  searchParams sync.
---

# FE URL state (search params)

Binding: [repo-binding](../fe-kit/references/repo-binding-template.md#url-state-fe-url-state) via `@fe-kit` [resolve-binding](../fe-kit/references/resolve-binding.md). Slice placement: `@fe-architecture` [server-state](../fe-architecture/references/server-state.md).

## Principles

1. **URL = shareable nav state** — filters, sort, page, page size, tab, light view mode. Not form drafts or secrets ([when-to-use](references/when-to-use-url-state.md)).
2. **Query is untrusted** — parse + Zod (or binding schema), safe defaults, strip unknown keys ([parse-and-validate](references/parse-and-validate.md)).
3. **One decoder per screen** — one `parse*SearchParams` / `validateSearch` drives UI and `queryKey` ([architecture-and-ownership](references/architecture-and-ownership.md)).
4. **History** — `replace` while typing or nudging filters. `push` only for an explicit saved-view action ([sync-patterns](references/sync-patterns.md)).
5. **One router API** — React Router, Next App Router, or TanStack Router per binding. Do not mix in one app ([router-adapters](references/router-adapters.md)).

## Read by task

| Situation | Read |
| --------- | ---- |
| Should this state live in the URL? | [when-to-use-url-state](references/when-to-use-url-state.md) |
| Zod schema, defaults, arrays, dates | [parse-and-validate](references/parse-and-validate.md) |
| Debounce, replace vs push, bidirectional sync | [sync-patterns](references/sync-patterns.md) |
| React Router / Next / TanStack | [router-adapters](references/router-adapters.md) |
| Slice files, hooks, query keys | [architecture-and-ownership](references/architecture-and-ownership.md) |
| RTL, MSW, E2E links | [testing](references/testing.md) |
| Footguns | [anti-patterns](references/anti-patterns.md) |

## Workflow

| Step | Action |
| ---- | ------ |
| 0 | Binding: router, update API, shared serializer (if any), canonical param names |
| 1 | URL vs memory vs server preset id ([when-to-use](references/when-to-use-url-state.md)) |
| 2 | Typed `*ListSearch` / `*ViewSearch` in `domain/`. Document param keys in binding |
| 3 | Load: parse → validated state → filter `defaultValues` + `queryKey` |
| 4 | Change: commit owned URL updates together, then derive fetch params and key from validated URL state |
| 5 | Text filters: binding adapter, `replace` + debounce. Large filter trees: server preset, URL holds `presetId` only |
| 6 | Auth `next` / `returnUrl`: `@fe-security` [redirects](../fe-security/references/redirects-and-navigation.md) |
| 7 | URL-state gate in [verify matrix](../fe-kit/references/verify-matrix.md#verify-matrix) with the consumer test command. Cases: `@fe-testing` |

## Cross-skill

| Topic | Skill |
| ----- | ----- |
| Query keys include filter object | `@fe-naming` [query-and-mutations](../fe-naming/references/query-and-mutations.md), `@fe-architecture` [server-state](../fe-architecture/references/server-state.md) |
| Filter UX, apply/clear | `@dx-ui` [data-tables-density](../dx-ui/references/data-tables-density.md) |
| Create/edit drafts, server field errors | `@fe-forms`. This skill owns the shareable list view only |
| Table perf, virtualize | `@fe-performance` [enterprise-screens](../fe-performance/references/enterprise-screens.md) |
| Open-redirect query params | `@fe-security` [redirects-and-navigation](../fe-security/references/redirects-and-navigation.md) |
| List/filter tests | `@fe-testing` |

## Out of scope

Marketing SEO slugs, server-only cache keys, non-React routers, encoding authorization in the URL (API + normal authz UI).

## External references

- [TanStack Router — Search params](https://tanstack.com/router/latest/docs/guide/search-params)
- [React Router `useSearchParams`](https://reactrouter.com/api/hooks/useSearchParams)
- [MDN `URLSearchParams.getAll`](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams/getAll)
- [Next.js `useSearchParams`](https://nextjs.org/docs/app/api-reference/functions/use-search-params) (Client + `Suspense`; Server Page `searchParams` prop)
- [Persist filters in URL](https://www.react-query-builder.com/v2/recipes/persist-filters-in-url)
