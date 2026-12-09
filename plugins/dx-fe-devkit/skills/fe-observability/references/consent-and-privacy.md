# Consent and privacy

Analytics and session replay generally need a lawful basis or consent, which varies by jurisdiction (e.g. GDPR / ePrivacy). **Product and legal decide what applies; FE enforces the gate.** This is not legal advice.

## Categories

| Category | Typical gate | Examples |
| -------- | ------------ | -------- |
| Strictly necessary | None (binding/legal confirms) | Auth, CSRF, consent-state cookie |
| Error reporting | Binding decides: often necessary/legitimate interest if scrubbed ([pii-scrub](pii-scrub.md)) | Sentry-style errors, RUM vitals |
| Analytics | Consent where required | [product-events](product-events.md) |
| Session replay | Consent where required; strictest | DOM recording |

Binding lists categories, their gate (`none` / `consent`), and the consent manager.

## Gate rules

1. Where consent is required: **no SDK init, script load, or network call** to the vendor before consent. Default state = denied.
2. One `consent` module in the shell exposes `hasConsent(category)` and `onConsentChange`. `track()` and replay init read only this.
3. Read consent from the binding's consent manager, not from feature code or ad-hoc localStorage.
4. Unknown / pending consent = denied. Do not queue unconsented events for later send.
5. Third-party vendor scripts follow `@fe-security` [third-party-and-embeds](../../fe-security/references/third-party-and-embeds.md) (CSP, SRI, load after gate).

## Runtime change

| Change | Action |
| ------ | ------ |
| Granted | Init SDK, start flush; do not backfill earlier events |
| Withdrawn | Stop capture, shut down SDK, purge in-memory queue, clear vendor client ids/cookies it set |
| Logout / tenant switch | Clear user/tenant tags and replay session; keep consent choice ([logout](../../fe-session/references/logout.md), [tenant switch](../../fe-session/references/tenant-and-org-switching.md)) |

## Do Not Track / Global Privacy Control

Whether `navigator.doNotTrack` / `navigator.globalPrivacyControl` is honored is a **binding decision** (record it). Default recommendation: if honored, treat as denied for analytics/replay.

## Session replay

- Mask all inputs and all text by default; allowlist specific safe elements. Block media/iframes, canvas, and known sensitive regions (tables of personal data, auth, payment, admin user lists).
- Disable network body/header capture; replay must also pass scrub rules.
- Verify in staging with synthetic data that nothing unmasked leaves the browser. OWASP: mask or exclude sensitive form fields in replays ([Logging Cheat Sheet, Data to exclude](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html#data-to-exclude)).
- Cannot mask reliably on a screen → exclude that route from replay.

## Retention and ownership

Binding names the owner and retention period per category (events, replay, error reports) and the deletion-request path. FE does not set retention; it documents it in the allowlist.

## Console logging

- No PII, tokens, cookies, or full API payloads in `console.*`, in any environment.
- Production: level `warn`+ only; debug/trace logs stripped or gated by a build flag. Route real errors through `reportError`, not `console.error` alone.
- Never log what [pii-scrub](pii-scrub.md) forbids sending. OWASP lists tokens, session ids, passwords, and sensitive personal data as data to exclude from logs.
