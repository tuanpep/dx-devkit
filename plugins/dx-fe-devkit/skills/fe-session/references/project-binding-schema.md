# Project binding schema (`fe-session`)

Repository file: section in `.cursor/skills/project-binding.md` or skill split path.

## Required fields

| Field | Content |
| ----- | ------- |
| **Auth model** | Pointer to `fe-security` binding (BFF cookie, bearer memory, OIDC lib + version) |
| **Silent refresh** | Method and endpoint (`oidc silent renew`, BFF `/session/refresh`, none) |
| **Re-auth surface** | `dialog` \| `popup` \| `redirect` (+ IdP framing/popup constraints) |
| **Idle policy** | Idle seconds, absolute seconds, warning lead seconds (≥20). Source: API field or constants |
| **Session clock source** | Endpoint or header giving `expiresAt` / remaining time, and extend endpoint |
| **Draft persistence** | `memory-only` \| `sessionStorage` \| `indexedDB`, allowlisted forms, TTL |
| **Tab channel** | `BroadcastChannel` name + fallback (`storage` key) or `none` |
| **Scope model** | `none` \| `tenant` \| `org` + source (`path` `/t/:id`, header name, claim) |
| **Session verification** | Server source for identity and authorized scope before restoring protected data |
| **Logout cleanup list** | Namespaced storage keys, IndexedDB names, cache persisters |

## Optional fields

| Field | Content |
| ----- | ------- |
| **Background-request marker** | Header excluded from idle activity (e.g. `X-Background`) |
| **401 replay contracts** | Reference the key header and endpoints defined once in [Data sync](../../fe-data-sync/references/project-binding-schema.md). Link endpoint guarantees needed by the [401 retry rules](session-expiry-and-reauth.md#retry-rules) |
| **Retry queue max age** | Seconds (default 60) |
| **Scope-free query keys** | Keys that survive a scope switch (`me`, `catalog`) |
| **Last scope memory** | Where remembered (server pref, `localStorage` key) |
| **Switcher component path** | e.g. `app/shell/ScopeSwitcher` |
| **Session provider path** | e.g. `app/shell/session/` |
| **Clear-Site-Data owner** | Who sets the logout header |
| **Session test command** | Fake-timer + MSW + E2E multi-tab command |

## Example snippet

```markdown
## Session (`fe-session`)

| Field | Value |
| ----- | ----- |
| Auth model | BFF + HttpOnly cookie (see Security) |
| Silent refresh | `POST /bff/session/refresh`, single-flight |
| Re-auth surface | dialog, IdP popup fallback (`/bff/login?popup=1`) |
| Idle policy | idle 15 min, absolute 8 h, warn 90 s. Read from `GET /bff/session` |
| Extend | `POST /bff/session/extend` |
| Draft persistence | memory-only. `sessionStorage` for `invoice-draft`, TTL 30 min |
| Tab channel | `BroadcastChannel('app-session-v1')`, no fallback |
| Scope | tenant in path `/t/:tenantId` |
| Session verification | `GET /bff/session` confirms user ID and authorized scope |
| Cleanup | keys `app:*`, IndexedDB `app-drafts`, query persister `app-rq` |
| Background marker | `X-Background: 1` |
| Test command | `pnpm test session && pnpm e2e --grep @session` |
```
