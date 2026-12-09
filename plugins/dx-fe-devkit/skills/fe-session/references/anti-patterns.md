# Anti-patterns (session)

| Avoid | Do instead |
| ----- | ---------- |
| `window.location = '/login'` on any 401 | Refresh, then in-place re-auth, keep route and drafts ([session-expiry-and-reauth](session-expiry-and-reauth.md)) |
| Each hook handles its own 401 | One interceptor, one single-flight refresh |
| N parallel 401s fire N refreshes | Share one in-flight refresh promise |
| Replay every failed request after login | Apply the [401 retry rules](session-expiry-and-reauth.md#retry-rules) |
| Retry loop on persistent 401 | One replay, then logout |
| Client timer decides when the session ends | Server enforces. Client warns and re-syncs ([idle-timeout](idle-timeout.md)) |
| Idle warning with no extend, or under 20 s | ≥20 s lead, keyboard-operable extend (WCAG 2.2.1) |
| Per-second `aria-live` countdown | Coarse polite announcements, visible static text |
| Polling or heartbeat resets idle forever | Mark background requests, exclude from activity |
| Trust `setTimeout` in a background tab | Compare `Date.now()` to server `expiresAt` on focus |
| Drafts in `localStorage` with PII or tokens | Memory first. Allowlisted non-sensitive fields only, TTL, cleared on logout |
| Re-auth unmounts the form (route reset) | Overlay/popup over a mounted route |
| Restore drafts based on a tab message or a matching user alone | Verify user ID and scope with the server. Discard on either mismatch |
| Redirect to `returnUrl` unvalidated | `@fe-security` allowlist, in-app paths only |
| Logout only deletes client token | Server revoke + `clearClientState()` ([logout](logout.md)) |
| `localStorage.clear()` on shared origin | Clear namespaced app keys |
| `beforeunload` as logout mechanism | Server timeouts + explicit logout |
| Tab ignores `logout` from another tab | Broadcast and handle ([multi-tab](multi-tab.md)) |
| Token or email in `BroadcastChannel` message | Event type + ids only |
| Tab state trusted after sleep/bfcache | Resync on `visibilitychange`, `online`, `pageshow` |
| Tenant id only in an HTTP header, not in client state or keys | Scope in state and first query-key segment ([tenant-and-org-switching](tenant-and-org-switching.md)) |
| Switch tenant but keep cached data "for speed" | Cancel + clear before first new-scope request |
| Reuse previous scope's permissions | Refetch permissions per scope |
| Deep link to foreign tenant fetches under current scope | Membership check, switch, or generic no-access |
| No-access message names the other tenant/record | Generic message, no existence leak |
| Back button shows protected page after logout | `replace` navigation, `pageshow`/`popstate` guard |
| Mock the whole session module in feature tests | Test provider with controllable state ([testing](testing.md)) |
