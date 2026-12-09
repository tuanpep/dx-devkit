# Project binding schema (`fe-api-contract`)

Repository file: section in `.cursor/skills/project-binding.md` or skill split path.

## Required fields

| Field | Content |
| ----- | ------- |
| **Spec location** | URL at a pinned ref, vendored path, or package + version. `none` if no spec |
| **Spec owner** | Backend team or contact. FE owner of the pin |
| **Spec version policy** | How the pin moves, e.g. PR per bump |
| **Codegen tool + version** | Tool name and exact version, or `none` |
| **Regenerate command** | e.g. `pnpm api:generate` |
| **Generated output dir** | e.g. `libs/api-client/generated/`, plus committed or CI-built |
| **Validation lib + scope** | Zod \| Valibot \| none; `all` \| `critical` \| `dev-only` |
| **List pagination style** | `offset` \| `cursor`, with wire param names |
| **Sort / filter wire format** | e.g. `sort=createdAt:desc`, repeated filter keys |
| **Error envelope** | `rfc9457` \| custom shape link \| none; correlation header name |

## Optional fields

| Field | Content |
| ----- | ------- |
| **Drift check** | CI job name running regenerate + diff |
| **Date policy** | ISO string vs `Date`; timezone |
| **Enum fallback** | `unknown` value convention |
| **Null policy** | `null` vs `undefined` in domain |
| **Mock source** | typed builders \| generated handlers; path |
| **Shared client module** | e.g. `shared/api/client.ts` |
| **Client-side list limit** | Max rows allowed for client sort/filter |

## Example snippet

```markdown
## API contract (`fe-api-contract`)

| Field | Value |
| ----- | ----- |
| Spec | `vendor/openapi/admin-api.yaml`, pinned from backend tag `v2.14.0` |
| Owner | Platform API team; FE pin owner: casework squad |
| Codegen | `@hey-api/openapi-ts` 0.x.y (exact), `pnpm api:generate` |
| Output | `libs/api-client/generated/`, committed, CI regenerate + diff |
| Validation | Zod, `critical` in prod (lists, permissions), `all` in tests |
| Pagination | offset: `limit`, `offset`; response `{ items, total }` |
| Sort / filter | `sort=<field>:<dir>`; repeated `status` keys |
| Errors | RFC 9457; correlation header `x-request-id` |
| Mocks | Typed builders in `features/*/api/mocks/` |
```
