---
name: fe-security
description: >-
  React SPA security: XSS/HTML, auth tokens (BFF vs bearer), CSRF on cookie
  sessions, open redirects, uploads, CSP, secrets in bundles, postMessage,
  third-party scripts. Binding fe-security. Use for login/OAuth, URL params,
  rich text, file pickers, iframe/MF embeds, new API clients, or verify-matrix
  auth/upload/HTML changes.
---

# FE security

Binding: [repo-binding](../fe-kit/references/repo-binding-template.md#security-fe-security) via `@fe-kit` [resolve-binding](../fe-kit/references/resolve-binding.md). Schema: [project-binding-schema](references/project-binding-schema.md).

**FE role:** block obvious client footguns. Server still enforces. UI hide ≠ authorization ([authorization-ui](references/authorization-ui.md), [@dx-ui permissions-ux](../dx-ui/references/permissions-ux.md)).

## Principles

1. **Server is authoritative** — every mutation and sensitive read validated API-side. 403 is ok. Client flags are UX only.
2. **Assume XSS** — shrink blast radius. No long-lived tokens in `localStorage` when binding chooses BFF/cookie ([auth-tokens](references/auth-tokens.md)).
3. **Validate outbound nav** — redirects, `window.open`, OAuth `redirect_uri`, deep links ([redirects-and-navigation](references/redirects-and-navigation.md)).
4. **Binding wins** — sanitizer, redirect allowlist, auth stack, CSP owner, upload limits, once per repo.
5. **Defense in depth** — XSS breaks CSRF mitigations ([OWASP CSRF](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)). Fix both.

## Read by task

| Change or review | Read |
| ---------------- | ---- |
| Rich text, markdown, HTML, `dangerouslySetInnerHTML` | [xss-and-html](references/xss-and-html.md) |
| Login, refresh, token storage, API client | [auth-tokens](references/auth-tokens.md) |
| Cookie session / BFF mutations | [csrf-and-sessions](references/csrf-and-sessions.md) |
| `returnUrl`, `next`, deep link, `navigate(` | [redirects-and-navigation](references/redirects-and-navigation.md) |
| File input, drag-drop, presigned upload | [uploads-and-downloads](references/uploads-and-downloads.md) |
| Inline script, analytics tag, `connect-src` | [csp-and-headers](references/csp-and-headers.md) |
| `NX_PUBLIC_*`, env in bundle | [secrets-and-config](references/secrets-and-config.md) |
| Flag evaluation / lifecycle | `@fe-flags` (secrets still [secrets-and-config](references/secrets-and-config.md)) |
| Hide button, route guard, role UI | [authorization-ui](references/authorization-ui.md) |
| iframe, MF remote, `postMessage`, chat widget | [third-party-and-embeds](references/third-party-and-embeds.md) |
| PR / release gate | [spa-checklist](references/spa-checklist.md) |
| Binding fields | [project-binding-schema](references/project-binding-schema.md) |

## Workflow

| Step | Action |
| ---- | ------ |
| 0 | Binding: auth model, sanitizer, redirect allowlist, CSRF header name, CSP owner |
| 1 | Name the trust boundary: user HTML, URL param, cross-origin, file bytes |
| 2 | Use binding libraries. Do not invent crypto or allowlists |
| 3 | Confirm server still enforces. Coordinate if API checks are missing |
| 4 | [verify-matrix](../fe-kit/references/verify-matrix.md): Auth / upload / HTML → [spa-checklist](references/spa-checklist.md). Security tests if binding defines them |

## Cross-skill

| Topic | Skill |
| ----- | ----- |
| Permission UX hide/disable | `@dx-ui` [permissions-ux](../dx-ui/references/permissions-ux.md) |
| Public env, layer smells | `@fe-architecture` [architectural-smells](../fe-architecture/references/architectural-smells.md) |
| MF remotes, shell | `@fe-architecture` [nx-and-mf](../fe-architecture/references/nx-and-mf.md) |
| File fields | `@fe-forms` |
| Session expiry / idle / multi-tab / tenant switch UX | `@fe-session` |
| Flag gates (not authz) | `@fe-flags` |
| Error reporting / PII scrub | `@fe-observability` |
| Boundaries / correlation ids | `@fe-errors` |

## Out of scope

WAF, IAM policy, pen-test execution, backend-only crypto, mobile native. When FE owns half a control, record the security/platform handoff in binding.

## External SSOT

Cite. Do not paste the sheets.

| Topic | Link |
| ----- | ---- |
| XSS | [OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) |
| CSRF | [OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) |
| CSP | [OWASP CSP](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) |
| OAuth browser apps | [RFC 10017](https://www.rfc-editor.org/rfc/rfc10017.html) |
| Open redirect | [OWASP WSTG unvalidated redirect](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Injection/24-Server-side_URL_Redirect) |
| File upload | [OWASP File Upload](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) |
