---
name: fe-session
description: >-
  React SPA session lifecycle UX: session expiry mid-work, re-authentication
  without losing unsaved forms, idle-timeout warnings, logout and login across
  tabs, tenant/organization switching, clean logout. Binding fe-session. Use
  for 401 handling UX, "session expired" dialogs, idle timers, BroadcastChannel,
  org switcher, multi-tenant query cache, or back-button after logout.
---

# FE session lifecycle

Binding: [repo-binding](../fe-kit/references/repo-binding-template.md#session-fe-session) via `@fe-kit` [resolve-binding](../fe-kit/references/resolve-binding.md). Token storage, CSRF, redirect allowlist stay in `@fe-security`. This skill owns what the user sees and keeps.

## Principles

1. **Server owns lifetime** — idle and absolute limits are enforced API-side. Client timers only warn and mirror ([idle-timeout](references/idle-timeout.md)).
2. **Expiry is recoverable** — try silent refresh, then in-place re-auth. Restore work only for the verified original identity and scope; replay only as allowed by the [401 retry rules](references/session-expiry-and-reauth.md#retry-rules).
3. **Warn, then let users extend** — at least 20 s notice and a simple extend action (WCAG 2.2.1) ([idle-timeout](references/idle-timeout.md)).
4. **One session, many tabs** — login, logout, and scope change broadcast to every tab ([multi-tab](references/multi-tab.md)).
5. **Scope switch resets scoped data** — tenant/org id in query keys. Purge cache and memory state on switch ([tenant-and-org-switching](references/tenant-and-org-switching.md)).
6. **Logout wipes the client** — caches, storage, sockets, then redirect ([logout](references/logout.md)).

## Read by task

| Situation | Read |
| --------- | ---- |
| 401 or token expiry while user is working | [session-expiry-and-reauth](references/session-expiry-and-reauth.md) |
| Idle timer, "still there?" dialog, extend | [idle-timeout](references/idle-timeout.md) |
| Logout/login/switch must reach other tabs | [multi-tab](references/multi-tab.md) |
| Org/tenant switcher, scoped deep links | [tenant-and-org-switching](references/tenant-and-org-switching.md) |
| Logout button, forced logout, back button | [logout](references/logout.md) |
| Fake timers, MSW 401 sequences, multi-tab E2E | [testing](references/testing.md) |
| Binding fields | [project-binding-schema](references/project-binding-schema.md) |
| Footguns | [anti-patterns](references/anti-patterns.md) |
| Worked example | [form-expiry-reauth](references/examples/form-expiry-reauth.md) |

## Workflow

| Step | Action |
| ---- | ------ |
| 0 | Binding: auth model, refresh method, re-auth surface, idle policy, tab channel, scope source |
| 1 | Name the event: 401, idle warning, remote logout, scope switch |
| 2 | Put session state in one provider in the shell. Features read it, never own it |
| 3 | Expiry: refresh or re-auth, verify identity and scope, then restore drafts and apply the [401 retry rules](references/session-expiry-and-reauth.md#retry-rules) |
| 4 | Idle: server clock authoritative, warning dialog with extend, accessible countdown |
| 5 | Broadcast session events. On receipt, cover immediately for login and logout; verify server identity and scope on login, wipe unconditionally on logout ([multi-tab](references/multi-tab.md)) |
| 6 | Scope switch: bump scope, clear cache and memory state, re-evaluate permissions, update observability tag |
| 7 | Logout: one `clearClientState()`. No scoped or user data survives |
| 8 | Tests per [testing](references/testing.md). Gate in [verify matrix](../fe-kit/references/verify-matrix.md#verify-matrix) with the consumer test command |

## Cross-skill

| Topic | Skill |
| ----- | ----- |
| Token storage, refresh owner, CSRF | `@fe-security` [auth-tokens](../fe-security/references/auth-tokens.md), [csrf-and-sessions](../fe-security/references/csrf-and-sessions.md) |
| `returnUrl` allowlist | `@fe-security` [redirects-and-navigation](../fe-security/references/redirects-and-navigation.md) |
| 401/403 mapping, toast vs banner | `@fe-errors` [api-to-ux](../fe-errors/references/api-to-ux.md) |
| Dirty state, drafts, pending submit | `@fe-forms` [create-and-edit](../fe-forms/references/create-and-edit.md), [submit-and-pending](../fe-forms/references/submit-and-pending.md) |
| Dialog vs page, toasts, permission UX | `@dx-ui` [overlays-decision-tree](../dx-ui/references/overlays-decision-tree.md), [notifications-and-messaging](../dx-ui/references/notifications-and-messaging.md), [permissions-ux](../dx-ui/references/permissions-ux.md) |
| Switcher placement | `@dx-ui` [navigation-admin-ia](../dx-ui/references/navigation-admin-ia.md) |
| Query cache, keys | `@fe-architecture` [server-state](../fe-architecture/references/server-state.md) |
| Tenant tag, PII scrub | `@fe-observability` [tag-schema](../fe-observability/references/tag-schema.md), [pii-scrub](../fe-observability/references/pii-scrub.md) |
| Sockets/SSE teardown, retry classes | `@fe-data-sync` [polling-and-realtime](../fe-data-sync/references/polling-and-realtime.md), [offline-and-retry](../fe-data-sync/references/offline-and-retry.md) |
| Test patterns | `@fe-testing` |

## Out of scope

IdP/SSO configuration, server session store, token crypto, MFA enrollment UX, role modeling (API + `@fe-security` [authorization-ui](../fe-security/references/authorization-ui.md)).

## External references

- [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [WCAG 2.2 SC 2.2.1 Timing Adjustable](https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html)
- [WCAG 2.2 SC 2.2.5 Re-authenticating](https://www.w3.org/WAI/WCAG22/Understanding/re-authenticating.html)
- [WCAG 2.2 SC 3.3.8 Accessible Authentication](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html)
- [MDN BroadcastChannel](https://developer.mozilla.org/en-US/docs/Web/API/BroadcastChannel)
- [MDN `storage` event](https://developer.mozilla.org/en-US/docs/Web/API/Window/storage_event)
