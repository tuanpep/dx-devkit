# Worked example: token expires on save, other tab logs out

Fictional app `acme-admin`. Everything below is illustrative: paths, endpoints, and names are invented.

## Binding (excerpt)

```markdown
## Session (`fe-session`)

| Field | Value |
| ----- | ----- |
| Auth model | BFF + HttpOnly cookie |
| Silent refresh | `POST /bff/session/refresh`, single-flight |
| Re-auth surface | dialog (first-party login form) |
| Idle policy | idle 15 min, absolute 8 h, warn 90 s from `GET /bff/session` |
| Draft persistence | memory-only |
| Tab channel | `BroadcastChannel('acme-session-v1')` |
| Scope | tenant in path `/t/:tenantId` |
| 401 replay contracts | Data sync binding defines the key for `POST /orders`; server dedupes it |
```

## Scenario

Priya edits a 40-field purchase order at `/t/emea/orders/new` in tab 1. She leaves for 20 minutes. Tab 2 (same browser, dashboard) is open too.

## Timeline

| # | Event | Behavior | Where |
| - | ----- | -------- | ----- |
| 1 | Idle reaches `expiresAt − 90 s` | Warning `alertdialog`: "Signed out in 1:30". Coarse live-region updates at 60/30/10 s | `app/shell/session/IdleWarning.tsx` |
| 2 | Priya is away, no extend | Server expires the session at 15 min | server |
| 3 | She returns, clicks **Save** | `POST /orders` with `Idempotency-Key: k1` → **401** | `libs/api-client/interceptor.ts` |
| 4 | Interceptor: `POST /bff/session/refresh` | 401 (session truly gone). State → `expired`. Request parked | `app/shell/session/` |
| 5 | Re-auth dialog opens; the form behind it is inert and covered | Copy: "Your session expired. Sign in to continue — your changes are kept." One primary action. Focus moves in | `ReauthDialog.tsx` |
| 6 | Form stays mounted (hidden), `formState.isDirty` still true | No route change, no reset | `features/orders/ui/OrderForm.tsx` |
| 7 | Priya signs in (password manager fills, paste allowed) | Server confirms the same `sub` and EMEA scope before tab 1 uncovers the form | session provider |
| 8 | Provider broadcasts `login` as a signal only | Tab 2 immediately covers its dashboard and makes it inert. It uncovers only after the server confirms the same user and scope; either mismatch clears the old state first | `multi-tab` handler |
| 9 | Parked `POST /orders` replays once with the **same** `k1` (keyed, so allowed after interactive re-auth) | Server dedupes on the key. 201 | interceptor |
| 10 | Success toast, navigate to `/t/emea/orders/1042` | Draft discarded by normal submit flow | `OrderForm` |

## Variant A: write has no idempotency key

At step 9 the interceptor does **not** replay. It shows "Review before saving": the form is still there with Save enabled, nothing was sent twice. Rule: [session-expiry-and-reauth](../session-expiry-and-reauth.md#retry-rules).

## Variant B: other tab logs out first

Before Priya returns, she clicked **Sign out** in tab 2.

1. Tab 2 calls `POST /bff/logout`, broadcasts `logout`, runs `clearClientState()`, `replace`-navigates to `/signin`.
2. Tab 1 receives `logout`, immediately covers the form and makes it inert, then unconditionally runs `clearClientState()` (unsaved form and queued work included). It `replace`-navigates to `/signin` with the notice "You were signed out in another tab. Unsaved changes in this tab were discarded."
3. Nothing from the order form stays on screen or in storage (binding: `memory-only` drafts).

## Variant C: tenant switched in tab 2 meanwhile

Tab 2 switched to `/t/apac` and broadcast `scope-changed`. The server now reports APAC as the effective scope. Tab 1 drops the queued EMEA `POST /orders` and clears the old scoped state instead of restoring the form or sending the request as APAC. Rule: [tenant-and-org-switching](../tenant-and-org-switching.md).

## Tests that cover this

| Case | Level |
| ---- | ----- |
| 401 → refresh fails → dialog shown, form hidden, field values intact after matching identity and scope are verified | RTL + MSW |
| Re-auth cancelled → logout cleanup, no values left on screen | RTL + MSW |
| 5 concurrent 401s → one refresh call | RTL + MSW |
| Interactive re-auth replays with the same `Idempotency-Key`; non-idempotent unkeyed POST is not replayed | RTL + MSW |
| Different `sub` or scope clears drafts, cache, and queue | RTL + MSW |
| Warning at `expiresAt − 90 s`, extend resets deadline | Fake timers |
| Remote logout covers and wipes during a held session check; remote login restores only after a matching response ([multi-tab cases](../testing.md#multi-tab)) | Playwright, two pages one context |

Details: [testing](../testing.md).
