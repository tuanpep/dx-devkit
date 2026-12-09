# Idle timeout

OWASP: idle and absolute timeouts are enforced server-side. A client that tracks time can be tampered with. Client code only warns and mirrors ([OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)). The same sheet notes client-side warnings with a countdown help avoid lost work.

## Server vs client clocks

| Concept | Owner | Client role |
| ------- | ----- | ----------- |
| Idle timeout | Server (last request time) | Show warning shortly before. Value comes from API (`expiresAt`, `idleSeconds`) or binding. Client-only input (typing, pointer) is invisible to the server, so see [What counts as activity](#what-counts-as-activity) |
| Absolute timeout | Server | Show "session ends at HH:mm" warning. Extend is **not** possible, only save and re-auth. With no extend it relies on a WCAG 2.2.1 exception: real-time/essential, or limit over 20 hours. Binding records the justification ([W3C](https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html)) |
| Token expiry | Server/IdP | Silent refresh. Not the same as idle |

Rules:

- Read remaining time from the server (`/session` or response header). Re-sync after every extend and on tab focus. Use `Date.now()` deltas, not timer tick counts (background tabs throttle timers).
- Client idle timer may only trigger the warning. Logout comes from the server rejecting, or from the user choosing "Sign out".
- Typical ranges (OWASP): 2–5 min for high-value apps, 15–30 min for low-risk. Absolute 4–8 h for office use. Values live in binding, not in code.

## Warning dialog

| Rule | Detail |
| ---- | ------ |
| Lead time | Warn at least **20 s** before expiry. Default 60–120 s for admin apps. WCAG 2.2.1 "Extend" needs ≥20 s and a simple action ([W3C](https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html)) |
| Extend action | One button ("Stay signed in"), Enter/Space activates, default focus. Calls the extend endpoint, then updates the shared clock |
| Repeat | Extending must be allowed at least 10 times under WCAG 2.2.1. Absolute timeout is the only hard stop, say so in the dialog |
| Sign out | Secondary action |
| Surface | Modal `alertdialog`. Moves focus in, restores it on close. See `@dx-ui` [overlays-decision-tree](../../dx-ui/references/overlays-decision-tree.md) |
| Expiry while open | Switch the same dialog to "Session expired" and the [re-auth flow](session-expiry-and-reauth.md). Do not stack dialogs |

## Accessible countdown

- Visible text, not a progress ring alone: "You will be signed out in 1 minute."
- Live region with `role="timer"` and no automatic announcements, **plus** a separate `aria-live="polite"` region updated at coarse steps (e.g. at 60 s, 30 s, 10 s). Per-second announcements flood screen readers.
- Dialog `aria-describedby` points at the static message. Reduced motion: no animated ring ([motion-feedback](../../dx-ui/references/motion-feedback.md)).
- Tab title may append "(session ending)" while the dialog is open.

## What counts as activity

| Counts | Does not count |
| ------ | -------------- |
| Any authenticated API call from a user action | Background polling, auto-refetch on focus, websocket heartbeats |
| Keyboard, pointer, touch input (throttled, e.g. once per 15–30 s) | Timers, animations, `visibilitychange` alone |
| Extend click | Mouse jitter on a hidden tab |

The server measures idle from the last request it sees. A user typing a long form makes no requests and would be timed out server-side despite being active. Binding picks one rule and states it:

| Rule | Behavior |
| ---- | -------- |
| **Activity keep-alive** | Client input triggers a throttled extend/keep-alive call to the binding endpoint (at most once per 15–30 s, and never more often than the server idle window allows). Document the throttle value in binding |
| **Server-visible only** | Only requests the server sees count. Client input does not extend. The warning dialog then appears for a typing user, so autosave drafts ([session-expiry-and-reauth](session-expiry-and-reauth.md)) before it |

Polling must not keep a session alive silently. Mark background requests with a header or client flag per binding so the server can exclude them. If the server cannot, document the gap in binding.

Activity in any tab counts for all tabs: share `lastActivityAt` over [multi-tab](multi-tab.md). Throttle writes.

## Hidden and sleeping tabs

On `visibilitychange` to visible and on `online`, re-sync with the server before trusting any timer. If the session already ended, go straight to re-auth with no warning.

## Checklist

- [ ] Warning ≥20 s before, extend works by keyboard
- [ ] Server clock re-synced on focus and after extend
- [ ] Polling excluded from activity
- [ ] Binding states keep-alive vs server-visible-only, with throttle
- [ ] Absolute timeout without extend: WCAG 2.2.1 justification recorded
- [ ] Coarse live-region updates, not per second
- [ ] Absolute timeout message differs from idle
- [ ] Idle state shared across tabs
