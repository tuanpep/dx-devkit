# Transport / API → UX

Extend `@fe-architecture` [api-errors](../../fe-architecture/references/api-errors.md). This skill owns **when** to use which surface and shared mapper placement.

## Channel selection

| Situation | Surface |
| --------- | ------- |
| Field validation (400/422) | Inline — `@fe-forms` |
| Permission denied (403) | Permission empty / banner — `@dx-ui` permissions-ux |
| Missing entity (404) | In-region not-found |
| Conflict / retryable (409, network) | Banner or toast + retry |
| Unexpected 5xx on mutation | Toast + preserve draft when form |
| Unrecoverable screen load | **P7** page / route fallback |
| Background refetch fail with cached data | Soft stale indicator — not full-page error |

## Mapper rules

- One binding mapper module; `ui/` consumes typed results (`kind`, `messageKey`, `correlationId`).
- Never paste `error.message` from Axios/fetch into UI without mapping.
- Retry only when the API contract guarantees idempotency or server-side deduplication. A timeout can mean the mutation committed despite the missing response; confirmation alone cannot prevent duplication. Reconcile status first, or use the binding's server-enforced idempotency key and reuse it for the same operation. Otherwise preserve the draft and direct the user to support/status rather than blindly retrying.
