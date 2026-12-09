# Tenant and organization switching

Scope = the tenant/org/workspace that every API call and cached value belongs to. Cross-scope leakage (cached rows from tenant A shown under tenant B) is the worst failure here. API still enforces access ([authorization-ui](../../fe-security/references/authorization-ui.md)). The client must not show stale data.

## Where scope lives

| Option | Use when | Notes |
| ------ | -------- | ----- |
| **Path** (`/t/:tenantId/...`) | Default for admin apps | Shareable, one source of truth, deep links carry scope, back/forward work |
| Header (`X-Tenant-Id`) set from session state | API requires it, URL must stay clean | Scope must still be in client state, not only in the header. Add it in the one API client |
| Token claim only | IdP issues per-tenant tokens | Switch = new token. Treat as re-auth ([session-expiry-and-reauth](session-expiry-and-reauth.md)) |

Binding picks one. If path **and** header are used, the path wins and the interceptor derives the header from it. Never read scope from two places.

## Switcher UX

- Placement: app header or sidebar top, visible on every page ([navigation-admin-ia](../../dx-ui/references/navigation-admin-ia.md)). Shows current scope name. Use a searchable select when more than ~7 scopes.
- Keyboard and screen-reader operable, announces the new scope after switch (polite live region or heading change).
- Dirty forms: confirm before switching ("Discard changes in this form?") per [create-and-edit](../../fe-forms/references/create-and-edit.md). Never silently drop edits.
- Show pending state while the reset runs. Do not render old-scope data under the new name.
- Last-used scope may be remembered per user (see binding). Validate it against the user's current membership on load. A stale id falls back to the default scope, not an error loop.

## Switch procedure

| Step | Action |
| ---- | ------ |
| 1 | Cancel in-flight requests (`AbortController`, `queryClient.cancelQueries()`) |
| 2 | Set new scope in the shell session provider (or navigate to the new path, which sets it) |
| 3 | **Purge scoped server cache**: `queryClient.clear()` or `removeQueries` for all scoped keys. Prefer `clear()` unless the binding lists scope-free keys to keep (e.g. `me`, feature catalog) |
| 4 | Reset in-memory scoped state: stores, form drafts, selection, table filters not in URL, optimistic updates, websocket subscriptions (`@fe-data-sync`) |
| 5 | Refetch session/permissions for the new scope. Do not reuse the old permission set ([permissions-ux](../../dx-ui/references/permissions-ux.md)) |
| 6 | Update observability tag `tenant` ([tag-schema](../../fe-observability/references/tag-schema.md)); close open task runs ([product-events](../../fe-observability/references/product-events.md)). Drop old scope from breadcrumbs. Respect [pii-scrub](../../fe-observability/references/pii-scrub.md) |
| 7 | Broadcast `scope-changed` ([multi-tab](multi-tab.md)) |
| 8 | Land on the scope home, or the same route if it exists in the new scope and permissions allow |

Steps 1–4 happen before any new-scope request starts.

## Query keys

Scoped keys use the tenant-prefixed root defined by `@fe-naming` [query-and-mutations § Tenant-scoped roots](../../fe-naming/references/query-and-mutations.md#tenant-scoped-roots-binding-scope-model--none). This skill does not define key shape; it only requires that every scoped key carries the scope id and that hooks take it from the shell provider ([server-state](../../fe-architecture/references/server-state.md)).

- A response arriving after a switch is discarded: cancel plus the scope in the key prevents it landing in the new scope's cache.
- Persisted query cache (IndexedDB/localStorage persisters): key by user + scope, clear on logout, and prefer not persisting at all for tenant-sensitive data.
- Mutations: invalidate with scoped key prefix only. Never `invalidateQueries()` across scopes by accident.

## Deep link to another tenant's record

User opens `/t/B/orders/42` while on tenant A.

| Case | Behavior |
| ---- | -------- |
| User is a member of B | Switch to B via the procedure above, then render. Show "Switched to B" notice |
| Not a member of B | Do not reveal if the record or tenant exists. Show a generic "no access" with a link to the current scope home |
| Scope id invalid or unknown | Same generic not-found as no-access |
| Not signed in | Sign in, then return via allowlisted `returnUrl` ([redirects-and-navigation](../../fe-security/references/redirects-and-navigation.md)) |

Never fetch with A's scope and "hope" the API 404s.

## Anti-leak rules

- Scope change is a hard boundary: no shared mutable module-level caches, memoized selectors, or `useRef` data surviving it. Key the root providers on `scopeId` (`<ScopeBoundary key={scopeId}>`) so scoped subtrees remount.
- Do not put scope-specific data in global toasts or document titles after the switch.
- Logs and analytics events carry the **current** scope tag only.

## Checklist

- [ ] One source of scope (path or header derived from state)
- [ ] Every scoped query key uses the `@fe-naming` tenant-scoped root
- [ ] Cancel → purge → reset → refetch permissions order
- [ ] Dirty-form confirm before switch
- [ ] Non-member deep link shows generic no-access
- [ ] Observability `tenant` tag updated
- [ ] `scope-changed` broadcast and handled
