# Boundary validation

Generated types are compile-time claims. A deployed backend can still return a different shape. Validate where data enters the app: in `api/`, before the mapper.

```text
HTTP body (unknown) -> runtime schema -> DTO -> map*.ts -> domain type
```

## What to validate

| Scope | Cost | Use when |
| ----- | ---- | -------- |
| All responses | Parse cost on every call, bundle weight for schemas | Spec is hand-written, backend is unstable, or data is regulated or financial |
| Critical only | Low | Spec is generated and CI-checked. Validate lists feeding tables, payments, permissions, anything the UI branches on |
| Dev/test only | Zero in prod | Spec is trusted. Catches drift in tests and local dev. Log failures in prod instead of throwing |

Set the scope in binding. Default recommendation: critical-only in prod plus full validation in tests and dev.

Large lists: validate the envelope and a bounded sample if full parse shows up in profiling (`@fe-performance` [enterprise-screens](../../fe-performance/references/enterprise-screens.md)). Do not skip validation silently, so record the choice in binding.

## Schema source

| Option | Notes |
| ------ | ----- |
| Generated from spec | Orval lists Zod generation on its site. Check other tools' docs before binding |
| Hand-written schema checked against DTO type | Keep a type-level assertion so schema and generated DTO cannot diverge |
| Library | Zod or Valibot. One per repo, named in binding |

## Normalization rules

Normalize once in the schema or mapper. `ui/` never re-parses.

| Wire data | Rule |
| --------- | ---- |
| Dates | Parse ISO 8601 strings in the schema. Decide in binding: keep ISO string or `Date`. Reject invalid dates. Timezone per binding. Zod's `z.iso.datetime()` rejects offsets unless `{ offset: true }` is set. Calendar dates stay `YYYY-MM-DD` strings; never run them through `Date` (`@fe-i18n` [datetime-and-timezones](../../fe-i18n/references/datetime-and-timezones.md) § Value kinds) |
| Enums | Accept known values, plus an explicit `unknown` fallback for forward compatibility on **output** data. Never crash a table on a new status |
| Nullable vs missing | Map `null` and absent to one domain form (usually `undefined` or `null`, pick one in binding) |
| Numbers as strings | Money or big ids sent as strings stay strings until a domain helper converts them |
| Extra fields | Strip by default. Do not pass raw DTOs through |
| Ids | Branded or plain string per `@fe-naming`. Validate format only if the contract promises one |

## Failure handling

| Rule | Detail |
| ---- | ------ |
| Throw a typed `ContractError` | Fields: `operation`, `issues` (path + message, no payload values), `correlationId` |
| Surface | A contract failure is an unexpected error: route via `@fe-errors` [api-to-ux](../../fe-errors/references/api-to-ux.md). Show a generic message, never raw schema errors |
| Report | Send operation + issue paths to observability. Never send response bodies (PII) |
| Retry | Do not auto-retry. The same payload will fail again |
| Soft mode | If binding chooses log-only, return the unvalidated mapped data with the issue logged, and only for non-critical responses |

## Request side

Validate user input with `@fe-forms` schemas. Validate list params from the URL with `@fe-url-state` [parse-and-validate](../../fe-url-state/references/parse-and-validate.md). The API wrapper takes already-typed params and does not re-validate them.
