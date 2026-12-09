---
name: fe-api-contract
description: >-
  How a React SPA consumes the backend API contract: OpenAPI spec ownership and
  drift checks, type/client codegen, runtime validation at the boundary, list
  conventions (pagination, sort, filter), problem-details errors, spec-derived
  mocks. Binding fe-api-contract. Use for OpenAPI codegen, generated client,
  response validation, Zod at the API edge, paginated lists, contract drift, or
  breaking API changes.
---

# FE API contract

Binding: [repo-binding](../fe-kit/references/repo-binding-template.md#api-contract-fe-api-contract) via `@fe-kit` [resolve-binding](../fe-kit/references/resolve-binding.md). Layer placement: `@fe-architecture` [layer-responsibilities](../fe-architecture/references/layer-responsibilities.md).

## Principles

1. **One spec, one owner** — the backend spec is the source of truth. Pin its location and version, and check drift in CI ([contract-sources](references/contract-sources.md)).
2. **Generated code is read-only** — regenerate by command, never hand-edit, and wrap it in feature `api/` ([codegen](references/codegen.md)).
3. **Types do not leave `api/`** — DTO → domain mapping stays in `api/`. `ui/` and `domain/` see domain types only ([codegen](references/codegen.md)).
4. **Parse, don't trust** — compile-time types do not check runtime data. Validate at the boundary, with a scope set in binding ([boundary-validation](references/boundary-validation.md)).
5. **One list shape** — pagination, sort, and filter encode the same way on every list ([list-conventions](references/list-conventions.md)).
6. **Mocks derive from the contract** — handlers and fixtures use the same types and fail on drift ([mocks-from-contract](references/mocks-from-contract.md)).

## Read by task

| Situation | Read |
| --------- | ---- |
| Where the spec lives, drift, breaking changes, no spec | [contract-sources](references/contract-sources.md) |
| Types vs client vs hooks, output location, wrapping | [codegen](references/codegen.md) |
| Runtime schema, which responses, dates/enums/nullables | [boundary-validation](references/boundary-validation.md) |
| Pagination, sort, filter, totals, empty states | [list-conventions](references/list-conventions.md) |
| Error envelope, RFC 9457, field errors, correlation id | [errors-and-problem-details](references/errors-and-problem-details.md) |
| MSW handlers and fixtures from spec | [mocks-from-contract](references/mocks-from-contract.md) |
| Binding fields | [project-binding-schema](references/project-binding-schema.md) |
| Worked example: paginated sortable list | [examples/paginated-list-from-openapi](references/examples/paginated-list-from-openapi.md) |
| Footguns | [anti-patterns](references/anti-patterns.md) |

## Workflow

| Step | Action |
| ---- | ------ |
| 0 | Binding: spec path/version, codegen tool + command, output dir, validation scope, list param shape |
| 1 | Spec changed? Regenerate with the binding command, review the diff, classify breaking or not ([contract-sources](references/contract-sources.md)) |
| 2 | Wrap the generated call in `features/<slice>/api/*Api.ts`. Map DTO → domain in `map*.ts` |
| 3 | Validate the response at the edge per binding scope. On failure, throw a typed contract error |
| 4 | Lists: build request params from validated `*ListSearch` ([list-conventions](references/list-conventions.md)) |
| 5 | Errors: normalize the envelope once, then route to `@fe-errors` / `@fe-forms` |
| 6 | Update mocks and fixtures from the same types ([mocks-from-contract](references/mocks-from-contract.md)) |
| 7 | Run the contract gate in [verify matrix](../fe-kit/references/verify-matrix.md#verify-matrix): regenerate-and-diff plus typecheck and tests |

## Cross-skill

| Topic | Skill |
| ----- | ----- |
| `api/` layer, mappers, query keys | `@fe-architecture` [server-state](../fe-architecture/references/server-state.md), [api-errors](../fe-architecture/references/api-errors.md) |
| DTO vs domain names, wire field casing | `@fe-naming` [api-and-domain-types](../fe-naming/references/api-and-domain-types.md) |
| List URL params, parse/validate | `@fe-url-state` [parse-and-validate](../fe-url-state/references/parse-and-validate.md) |
| Failure surface, retry, correlation id | `@fe-errors` [api-to-ux](../fe-errors/references/api-to-ux.md) |
| 400/422 field errors | `@fe-forms` [server-errors](../fe-forms/references/server-errors.md) |
| MSW, data builders | `@fe-testing` [msw](../fe-testing/references/msw.md), [fixtures-and-data-builders](../fe-testing/references/fixtures-and-data-builders.md) |
| Base URL, spec tokens, public config | `@fe-security` [secrets-and-config](../fe-security/references/secrets-and-config.md) |

## Out of scope

Backend API design, GraphQL/gRPC schemas, auth token handling, cache policy (`@fe-architecture` server-state), error UX copy, SSE/WebSocket payloads.

## External references

- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)
- [openapi-typescript / openapi-fetch](https://openapi-ts.dev/openapi-fetch/) (maintenance mode since Sep 19, 2026 per [maintainer announcement](https://github.com/openapi-ts/openapi-typescript/issues/2874), see [codegen](references/codegen.md))
- [Hey API `@hey-api/openapi-ts`](https://heyapi.dev/docs/openapi/typescript/get-started)
- [Orval](https://orval.dev/)
- [Kubb](https://kubb.dev/)
- [Zod](https://zod.dev/api)
