# Project binding schema (`fe-security`)

Repository file: section in `.cursor/skills/project-binding.md` or skill split path.

## Required fields

| Field | Content |
| ----- | ------- |
| **Auth model** | `bff-cookie` \| `bearer-memory` \| `oidc-library` + library and version |
| **Redirect allowlist or path map** | Where `returnUrl`, `next` and deep links are validated; allowlist or server id map |
| **HTML / markdown sanitizer** | Library + config path; `none` if the app renders no user HTML |
| **CSRF header / token pattern** | Header name and token source for cookie-session mutations; `n/a` for bearer-only |
| **CSP owner / ticket process** | Who changes `connect-src` and `frame-src`, and how FE requests it |

## Optional fields

| Field | Content |
| ----- | ------- |
| **Token persistence policy** | Required whenever any browser storage holds a token; state the accepted risk |
| **OAuth client id** | Public id; registered redirect URIs |
| **Upload max size / MIME (client UX)** | Must match server rules; count cap |
| **Presigned storage origins** | Origins to list in CSP `connect-src` |
| **Trusted `postMessage` origins** | Iframe, payment or chat embeds |
| **Third-party script registry** | Analytics, maps, support widgets; owner and SRI policy |
| **Security test command** | CI automation for the SPA checklist, if any |
| **Cookie `SameSite`** | Per auth cookie; server-set, record the owner ([csrf-and-sessions](csrf-and-sessions.md)) |

## Example snippet

```markdown
## Security (`fe-security`)

| Field | Value |
| ----- | ----- |
| Auth model | BFF + HttpOnly cookie, `/auth/session` bootstrap |
| CSRF | `X-CSRF-Token` from `/auth/csrf`, sent on POST/PUT/PATCH/DELETE |
| Redirects | `libs/auth/safeRedirect.ts`, same-origin paths only |
| Sanitizer | DOMPurify, `libs/ui/sanitizeHtml.ts` |
| CSP owner | Platform team, ticket via `#platform-requests` |
| Upload limits | 10 MB, PDF/PNG/JPEG, max 5 files |
| Presigned origins | `https://files.example.com` |
| Third-party scripts | `docs/security/third-party.md` |
| Security tests | `nx run admin:test --testPathPattern=security` |
```
