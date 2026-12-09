# Logout

Three triggers, one cleanup: user clicks Sign out, session expired and re-auth was refused, another tab broadcast `logout` ([multi-tab](multi-tab.md)). All three wipe in-memory drafts too; only an *expiry* keeps them, and only while the re-auth surface is open ([session-expiry-and-reauth](session-expiry-and-reauth.md)). OWASP: provide a visible logout reachable from every page, and the server must invalidate the session. Deleting the client cookie alone does not revoke a stolen copy ([OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)).

## Order

For a received `logout`, cover immediately and run local cleanup without revoking again, rebroadcasting, or waiting for the server. See [multi-tab](multi-tab.md).

| Step | Action |
| ---- | ------ |
| 1 | Call the server logout endpoint (revoke session/refresh token). Include CSRF header when binding says so ([csrf-and-sessions](../../fe-security/references/csrf-and-sessions.md)). Do not block cleanup if it fails, log it and continue |
| 2 | Broadcast `logout` to other tabs |
| 3 | `clearClientState()`: below |
| 4 | Navigate to the sign-in route with `replace` (not `push`) |
| 5 | Optional notice on the sign-in page ("You were signed out"), reason via a short enum, not free text |

## `clearClientState()` — one function

| Store | Action |
| ----- | ------ |
| Query cache | `queryClient.cancelQueries()` then `queryClient.clear()` |
| Persisted query cache | Remove persister storage |
| In-memory token/user | Null the session provider state and API client auth |
| Mounted drafts | Discard dirty values and unmount protected views |
| `localStorage` / `sessionStorage` | Remove keys owned by the app (namespaced list in binding). Not `localStorage.clear()` if other apps share the origin |
| IndexedDB drafts/caches | Delete DBs owned by app |
| Persisted drafts | Remove (per [session-expiry-and-reauth](session-expiry-and-reauth.md)) |
| Realtime | Close websocket/SSE, unsubscribe (`@fe-data-sync`) |
| Timers | Idle timer, refresh timer, retry queue |
| Observability user | Clear user/tenant context ([tag-schema](../../fe-observability/references/tag-schema.md)); stop replay, purge the event queue, keep the consent choice ([consent-and-privacy](../../fe-observability/references/consent-and-privacy.md#runtime-change)) |
| Service worker caches | Clear authenticated responses if the app caches them |

Server may also send `Clear-Site-Data: "cache", "cookies", "storage"` on the logout response. OWASP lists it, with the warning that `"cache"` clears the whole site cache, use with care ([OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)). It is a server header, so record in binding who sets it. Client cleanup stays regardless.

## Back button after logout

Authenticated pages must not render from history or bfcache after logout.

- Use `navigate(signInPath, { replace: true })` so the protected page is replaced.
- On `pageshow` with `event.persisted` (bfcache restore) and on `popstate`, re-check session. If signed out, redirect to sign-in. Do not render cached content first.
- Route guards read session state before rendering anything scoped. A loading state, not stale data, while it resolves.
- Server sends `Cache-Control: no-store` on authenticated HTML/API responses (OWASP) so the browser does not show them from cache. Binding owner: platform.

## Forced logout (absolute timeout, revoked, user disabled)

Same cleanup, with a clear reason. If the user had unsaved work and the cause is expiry rather than revocation, prefer the [re-auth flow](session-expiry-and-reauth.md) first. Revoked/disabled: skip re-auth, clear drafts, explain, sign-in page.

## Browser close

Do not rely on `beforeunload`/`unload` for logout. It is not reliable, notably on mobile ([OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)). Server timeouts do the work.

## Checklist

- [ ] Server revoke called, failure tolerated
- [ ] One `clearClientState()` used by all three triggers
- [ ] Realtime and timers stopped
- [ ] `replace` navigation, `pageshow`/`popstate` re-check
- [ ] No token, PII, or draft left in storage
