# Errors and problem details

Normalize the backend error format once, in the shared client. Everything downstream sees a typed `ApiError`. Surface choice stays with `@fe-errors` [api-to-ux](../../fe-errors/references/api-to-ux.md). Placement: `@fe-architecture` [api-errors](../../fe-architecture/references/api-errors.md).

## Envelope options

| Contract | Detect | Notes |
| -------- | ------ | ----- |
| RFC 9457 problem details | `Content-Type: application/problem+json` | Members: `type`, `status`, `title`, `detail`, `instance`, plus extensions ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html)) |
| Custom envelope | Documented in spec error schemas | e.g. `{ code, message, fieldErrors }` |
| None / HTML / empty | Non-JSON body | Fall back to status-only error |

Record the bound shape in binding.

## RFC 9457 consumer rules

| Rule | Why |
| ---- | --- |
| Use `type` as the problem identifier, not `title` or `detail` | RFC: `type` is the primary identifier. `detail` must not be parsed for data |
| Missing `type` means `about:blank` | RFC default: no semantics beyond the status code |
| Ignore unknown extension members | RFC: consumers must ignore extensions they do not recognize |
| Ignore members with the wrong value type | RFC: mismatched member types are ignored |
| Do not fetch `type` URIs at runtime | RFC: consumers should not dereference automatically |
| Treat `status` as advisory | The HTTP status is authoritative |
| Do not render `detail` or `title` verbatim | Map `type` to an i18n key. Server text is a fallback only if product agrees |

## Normalized shape

```typescript
type ApiError = {
  kind: 'validation' | 'auth' | 'forbidden' | 'not-found' | 'conflict' | 'rate-limited' | 'server' | 'network' | 'contract';
  status?: number;
  retryAfter?: number;    // seconds, from `Retry-After` on 429/503 if present
  problemType?: string;   // RFC 9457 `type` or custom code
  messageKey: string;     // i18n key, not server text
  fieldErrors?: Record<string, string>;
  correlationId?: string;
};
```

`429` maps to `rate-limited` (its own retry class in `@fe-data-sync` [offline-and-retry](../../fe-data-sync/references/offline-and-retry.md)). Parse `Retry-After` as delta-seconds or an HTTP date and store seconds. One mapper module builds this from the HTTP status, the envelope, and the response headers. `contract` is raised by [boundary-validation](boundary-validation.md).

## Routing

| Part | Goes to |
| ---- | ------- |
| `fieldErrors` (400/422) | `@fe-forms` [server-errors](../../fe-forms/references/server-errors.md). Keys must match form field names, so map wire names in `api/` |
| `kind` and `messageKey` | `@fe-errors` [api-to-ux](../../fe-errors/references/api-to-ux.md) |
| `correlationId` | From the bound response header (or problem `instance` if the backend uses it that way). Display and logging per `@fe-errors` [correlation-ids](../../fe-errors/references/correlation-ids.md) |
| Retry eligibility | `@fe-errors`. Status alone never makes a mutation retryable |

Validation errors in RFC 9457 have no standard `errors` member. The RFC's example uses a custom `errors` array with `detail` and `pointer` (JSON Pointer). Convert pointers to form field names in the mapper.

Do not log request or response bodies in the mapper. Log `operation`, `status`, `problemType`, `correlationId`.
