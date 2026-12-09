# Multi-tab session behavior

Tabs can share a server session while holding different client state. Messages notify other tabs of changes; the server is authoritative for identity and scope.

## Channel choice

| API | Use | Notes |
| --- | --- | ----- |
| `BroadcastChannel` | Default | Same-origin windows, tabs, iframes, workers. Message fires in all other objects on the channel, **not** the sender ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/BroadcastChannel)) |
| `storage` event | Fallback when binding must support environments without `BroadcastChannel` | Fires in other same-origin contexts for `localStorage`, not in the writer. `sessionStorage` does not reach other tabs ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Window/storage_event)) |

Fallback payload goes in a `localStorage` key as a message envelope, **never** a token or user data. Remove or overwrite the key after write. Wrap in feature detection, not user-agent checks. Test private/incognito windows in the binding's browser matrix.

## Messages

Envelope: `{ v: 1, type, tabId, at, scopeId?, userId? }`. Never include tokens, emails, names, or PII.

| Type | Sender | Receivers do |
| ---- | ------ | ------------ |
| `logout` | Tab that logged out, or forced logout | Immediately cover protected content and make it inert. Run `clearClientState()` unconditionally, then go to sign-in and show "You were signed out in another tab" ([logout](logout.md)) |
| `login` | Tab that finished sign-in or re-auth | Signal only. Immediately cover protected content and make it inert. Keep the re-auth surface open if present; verify server session and scope before restoring anything |
| `scope-changed` | Tab that switched tenant/org | Receiving tab must not keep showing old-scope data: prompt "Switched to Acme in another tab" with Reload, or auto-reset ([tenant-and-org-switching](tenant-and-org-switching.md)) |
| `activity` | Any tab, throttled | Update shared `lastActivityAt` for [idle-timeout](idle-timeout.md) |
| `extended` | Tab where user extended | Dismiss warning dialogs everywhere, update clock |

Ignore messages whose `v` is unknown. Ignore your own `tabId` when using `storage` fallback.

## Rules

- Handlers are idempotent. Two `logout` messages must not double-redirect.
- **`login` does not authenticate the receiving tab.** Pause scoped work while checking the server. Compare the server-verified user ID (`sub` or equivalent) **and** effective authorized scope with the context that owns the tab's cached data, drafts, and parked requests. Never use IDs from the message as proof. Only a match allows uncovering existing content, closing re-auth, and replaying eligible requests under the interactive column of the [401 retry rules](session-expiry-and-reauth.md#retry-rules). On either mismatch, clear old client state, including drafts and queued requests, before bootstrapping the verified context from scratch. On failure, stay covered and require verification or sign-in; never replay. A signed-out tab with no prior context boots fresh after verification.
- **`logout` is not an expiry.** Wipe drafts (mounted and persisted), caches, and queues without waiting for server confirmation. Invalidate pending session checks so a late `login` verification cannot restore signed-out content. Only [expiry and re-auth](session-expiry-and-reauth.md) can keep drafts temporarily.
- Close the channel on provider unmount (`channel.close()`). One channel instance per tab.
- Tab opened later: bootstrap by asking the server, not by replaying old messages. Channels do not buffer history.

## Stale tabs

A tab that slept or was offline missed messages. On `visibilitychange`→visible, `online`, and `pageshow` (bfcache restore): re-fetch session + scope, compare `userId` and `scopeId` with in-memory values, and apply the matching handler.

## Leader election

Only needed when something must run once across tabs: a shared refresh timer, one websocket, one idle clock. Prefer making refresh idempotent (single-flight per tab plus server tolerance) and use the Web Locks API (`navigator.locks.request`) for refresh coordination if binding allows. Avoid hand-rolled elections with heartbeats. Confirm Web Locks support against the binding's browser matrix.

## Checklist

- [ ] One typed channel module, versioned envelope, no secrets
- [ ] `logout` covers and wipes immediately; `login` covers and verifies both identity and scope before restore; `scope-changed` handled ([tests](testing.md#multi-tab))
- [ ] Fallback tested if binding requires it
- [ ] Stale-tab resync on visible / online / pageshow
- [ ] Channel closed on unmount
