# Transport / API → UX

Extend `@fe-architecture` [api-errors](../../fe-architecture/references/api-errors.md). This skill owns **when** to use which surface and shared mapper placement.

## Channel selection

| Situation | Surface |
| --------- | ------- |
| Field validation (400/422) | Inline — `@fe-forms` |
| Permission denied (403) | Permission empty / banner — `@dx-ui` permissions-ux |
| Missing entity (404) | In-region not-found |
| Conflict (409/412) | Conflict UX, no blind retry — `@fe-data-sync` [conflicts-and-concurrency](../../fe-data-sync/references/conflicts-and-concurrency.md) |
| Network failure | Banner or toast + retry per [offline-and-retry](../../fe-data-sync/references/offline-and-retry.md) |
| Session expired (401 after refresh fails) | Re-auth dialog over the mounted screen — `@fe-session` |
| Unexpected 5xx on mutation | Toast + preserve draft when form |
| Unrecoverable screen load | **P7** page / route fallback |
| Background refetch fail with cached data | Soft stale indicator — not full-page error |

## Mapper rules

- One binding mapper module; `ui/` consumes typed results (`kind`, `messageKey`, `correlationId`).
- Never paste `error.message` from Axios/fetch into UI without mapping.
- Retry only when the API contract guarantees idempotency or server-side deduplication. A timeout can mean the mutation committed despite the missing response; confirmation alone cannot prevent duplication. Reconcile status first, or use the binding's server-enforced idempotency key and reuse it for the same operation. Otherwise preserve the draft and direct the user to support/status rather than blindly retrying. Retry classes and idempotency keys: `@fe-data-sync` [offline-and-retry](../../fe-data-sync/references/offline-and-retry.md).
- The shared mapper's input shape comes from `@fe-api-contract` [errors-and-problem-details](../../fe-api-contract/references/errors-and-problem-details.md).
