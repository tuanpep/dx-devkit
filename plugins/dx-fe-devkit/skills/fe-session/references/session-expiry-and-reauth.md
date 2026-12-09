# Session expiry and re-authentication

Goal: a 401 in the middle of work costs the user a login, not their data. WCAG 2.2 SC 2.2.5 (AAA) states the target: after re-authenticating, the user continues without loss of data ([W3C](https://www.w3.org/WAI/WCAG22/Understanding/re-authenticating.html)). Treat it as the kit default for forms and long tasks.

Token storage and refresh ownership: `@fe-security` [auth-tokens](../../fe-security/references/auth-tokens.md). This file owns the user-facing flow.

## Flow on 401

| Step | Action |
| ---- | ------ |
| 1 | API client interceptor (one place) sees 401 from an authenticated call. Ignore 401 from login/refresh endpoints themselves |
| 2 | **Single-flight silent refresh** per binding (refresh token, BFF `/session/refresh`, OIDC silent renew). Concurrent 401s await the same promise |
| 3 | Refresh ok → verify the original identity and scope still match, then apply [Retry rules](#retry-rules) |
| 4 | Refresh fails → set session state `expired`. Park only requests eligible after interactive re-auth |
| 5 | Show the **re-auth surface** (below). Do not navigate away. Keep the current route mounted, but **hide its content** (inert and visually covered) until re-auth succeeds: an expired session may mean an unattended screen |
| 6 | Server confirms the same user **and** scope → `authenticated`. Uncover the screen. Replay eligible parked requests per [Retry rules](#retry-rules) |
| 7 | Replay still 401 → stop. Treat as logout ([logout](logout.md)). No loops |
| 8 | User cancels → `signedOut`: run [logout](logout.md) cleanup, including all in-memory and persisted drafts. Never leave values visible with a "read-only" banner |

A deliberate sign-out in another tab is **not** an expiry: it wipes immediately ([multi-tab](multi-tab.md)).

## Re-auth surface (binding picks one)

| Surface | Use when | Notes |
| ------- | -------- | ----- |
| **Modal dialog with login form** | First-party credentials, BFF login endpoint | Focus trap, return focus after. Allow paste and password managers (SC 3.3.8) |
| **Popup window** (`window.open` to IdP, `postMessage` result) | OIDC/SSO IdP that forbids framing | The message carries only a "done" signal, never tokens or session data: the app then re-checks `/session`. Verify `event.origin` against binding **and** `event.source === popup`. Handle blocked popup → fall back to new-tab link. If the IdP's COOP header severs `window.opener`, `postMessage` never arrives: plan a fallback (same-origin callback page + `BroadcastChannel`, or poll `/session` while the popup is open) |
| **Full-page redirect** | IdP cannot popup, no draft at risk | Only after drafts are persisted per binding. Else block with a "save first" notice |

Do not embed the IdP in an iframe unless the binding documents it (framing and third-party cookie limits). Never ask for credentials in a toast. Dialog vs page: `@dx-ui` [overlays-decision-tree](../../dx-ui/references/overlays-decision-tree.md).

Dialog content: say what happened ("Your session expired"), that work is kept, one primary action. Copy: `@dx-ui` [notifications-and-messaging](../../dx-ui/references/notifications-and-messaging.md).

## Retry rules

This section owns automatic replay after an authenticated request gets a 401. The session handler owns the replay; generic retries must not also handle 401s.

A 401 alone does not prove that no side effects occurred. Replay only while the original request's identity and scope still match the server-verified context and the intent is still current:

| Request | After **silent refresh** (step 3) | After **interactive re-auth** (step 6) |
| ------- | --------------------------------- | -------------------------------------- |
| GET / idempotent read | Replay once | Replay once |
| Write the API guarantees is idempotent (e.g. `PUT /projects/42/pin` sets the same pin for the same user) | Replay once | Replay once |
| Write with a server-enforced idempotency key (e.g. `POST /orders`) | Replay once with the same key | Replay once with the same key |
| Unkeyed write without an idempotency guarantee | Replay once **only** if the endpoint contract guarantees rejection before any side effects for this 401. Otherwise reconcile status and let the user decide whether to resubmit | **No automatic replay**, even with that guarantee. Refetch or reconcile, keep the draft, let the user review and resubmit |
| Upload / stream (takes precedence over the write rows) | Resume once only if the protocol guarantees safe resume from a confirmed position; otherwise require user action | Resume or restart **only by user action**, even if resumable |
| Request tied to a different user or scope | Drop | Drop |

Replay limit is one. A queue older than a binding-defined age (default 60 s) is dropped with a visible "retry" action.

## Preserve work

- Drafts live **in memory** (form library state, mounted components). The re-auth surface must not unmount the form. Do not route-reset on `expired`.
- Persisting a draft (so a redirect or reload survives) only if binding allows: `sessionStorage` or IndexedDB, keyed by user id + scope + record id, TTL, cleared on logout.
- Never persist secrets, tokens, or fields marked sensitive/PII by binding. Persist field values only for an allowlist of non-sensitive forms.
- Same-record refetch after re-auth must not overwrite a dirty draft ([create-and-edit](../../fe-forms/references/create-and-edit.md)).
- If the server-verified user ID (`sub` or equivalent) or authorized scope differs, discard drafts and parked requests and clear cached data before loading the new context. Do not restore the old route's data.

## returnUrl

When a redirect is unavoidable, build `returnUrl` as an in-app path only and pass it through the `@fe-security` allowlist ([redirects-and-navigation](../../fe-security/references/redirects-and-navigation.md)). Strip scoped query params you cannot validate. Never put draft values in the URL.

## State machine

`authenticated → expiring (warning) → expired (re-auth surface) → authenticated | signedOut`. Components read the state from the shell provider ([server-state](../../fe-architecture/references/server-state.md) lists session as shell-owned). Do not duplicate it in feature stores.

## Checklist

- [ ] One interceptor, one single-flight refresh
- [ ] Re-auth surface keeps current route mounted and its content hidden; cancel wipes
- [ ] Non-idempotent writes are not blindly replayed
- [ ] User or scope mismatch clears drafts, cache, and parked requests
- [ ] Popup `postMessage` carries no tokens, checks origin and source, has a COOP fallback
- [ ] `returnUrl` passes allowlist
