# Server errors

Map HTTP **400/422** (and binding-specific shapes) to field errors. UX: [forms-validation-ux](../../dx-ui/references/forms-validation-ux.md) § Server errors.

## Binding mapper

One function per API error contract — e.g. `mapValidationErrors(payload): FieldErrors`:

| API shape | Map to |
| --------- | ------ |
| `{ fieldErrors: { name: message } }` | RHF field `name` (camelCase per binding) |
| RFC 9457 (formerly RFC 7807) problem details with a custom `errors[]` extension carrying `field` | Normalize keys |
| Non-field `detail` / `message` | `root` error |

Implement in `api/` or `domain/` (pure map); call from form `onSubmit` in `ui/`. RFC 9457 `errors[]` / JSON Pointer → field-name mapping: `@fe-api-contract` [errors-and-problem-details](../../fe-api-contract/references/errors-and-problem-details.md).

## React Hook Form

| Server says | API |
| ----------- | --- |
| Field invalid | `setError(name, { type: 'server', message }, { shouldFocus: i === 0 })` |
| Global failure | `setError('root.server', { type: 'server', message })` |
| Network / 500, auth, retry | Follow [transport and UX channel policy](../../fe-errors/references/api-to-ux.md); do not duplicate the notification in the form |

Render `root` with `role="alert"` ([RHF `setError`](https://react-hook-form.com/docs/useform/seterror)). In a wizard, focus only after the target step mounts; RHF cannot focus an unregistered or disabled input.

```typescript
function applyServerErrors(
  setError: UseFormSetError<FormValues>,
  payload: unknown,
) {
  const mapped = mapValidationErrors(payload);
  let shouldFocus = true;
  Object.entries(mapped.fields).forEach(([name, message]) => {
    if (isFormField(name)) {
      setError(name, { type: 'server', message }, { shouldFocus });
      shouldFocus = false;
    }
  });
  if (mapped.global) {
    setError('root.server', { type: 'server', message: mapped.global });
  }
}
```

## Copy

- User-facing messages only — no stack traces, codes alone, or internal keys.
- Prefer server message when safe; map known codes via `fe-i18n` when binding defines catalog.

## 403 / 404

- **403:** permission UX — not always a field error; banner + [permissions-ux](../../dx-ui/references/permissions-ux.md).
- **404 edit:** route to exception page; do not throw unhandled in submit.

## Clear behavior

- Field server errors may clear on successful revalidation; test clear-on-edit with the bound wrapper and validation mode rather than assuming it.
- `root` clears on next submit attempt.

## Multi-step

On 422, navigate to step owning first rejected field ([multi-step-and-sections](multi-step-and-sections.md)).
