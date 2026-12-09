# Create & edit

## Create

| Step | Rule |
| ---- | ---- |
| `defaultValues` | Static defaults from `domain/` or constants — not `undefined` holes for controlled fields |
| Empty optional | `null` vs `undefined` per API — consistent module-wide |
| Prefill from query | e.g. duplicate flow — map query to `defaultValues` once loaded |

## Edit

| Step | Rule |
| ---- | ---- |
| Load | `useQuery` in page; show skeleton until `isSuccess` |
| Hydrate | `reset(dtoToFormValues(data))` or `values` + `key={id}` remount pattern |
| **Id change** | When route param changes, `reset` new entity — never show stale previous record |
| Concurrent edit | If binding supports version/etag, pass through mutation payload |

### Mount by confirmed record ID

Render `<OrderForm key={id} defaultValues={mapOrderToFormValues(data)} />` only after confirming `data` belongs to `id`. While the initial request is pending, show loading; if it fails, show the bound failure state rather than an indefinite skeleton.

Same-record background refetches must not replace a dirty draft. Never hydrate from previous-record placeholder data. If policy allows refreshing untouched fields, use [`reset(freshValues, { keepDirtyValues: true })`](https://react-hook-form.com/docs/useform/reset) with a `dirtyFields` subscription for the same record only.

## Dirty state

- Track `formState.isDirty` for cancel confirm ([forms-validation-ux](../../dx-ui/references/forms-validation-ux.md)).
- After successful save: `reset(getValues())` or navigate away per product.
- Token expiry mid-edit: keep the form mounted and re-auth in place — `@fe-session` [session-expiry-and-reauth](../../fe-session/references/session-expiry-and-reauth.md).

## Cancel

- Back link / Cancel: confirm when dirty on long forms.
- Do not call API on cancel unless “save draft” is real backend feature.

## Navigation after save

| Product | Pattern |
| ------- | ------- |
| Admin create | Detail (P2) or list — [multi-step-flows](../../dx-ui/references/multi-step-flows.md) |
| Quick add | Close drawer + invalidate list |

Mutation `onSuccess` in `data/` or page — single place documented in feature.
