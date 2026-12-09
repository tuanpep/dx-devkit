# Project binding schema (`fe-observability`)

Repository file: section in `.cursor/skills/project-binding.md` or skill split path. Kit template: [repo-binding-template](../../fe-kit/references/repo-binding-template.md#observability-fe-observability).

## Required fields

| Field | Content |
| ----- | ------- |
| **Error SDK + init path** | e.g. Sentry; shell file with the single init |
| **Release id** | How CI stamps it; same value in bundle, maps, SDK ([release-and-sourcemaps](release-and-sourcemaps.md)) |
| **Source map upload** | CI step; not publicly served |
| **Tag schema** | Key names for `route`, `module`, `release`; optional `env`, `tenant`, `flag` ([tag-schema](tag-schema.md)) |
| **PII scrub hook** | Path to `beforeSend` / scrub module; channels disabled ([pii-scrub](pii-scrub.md)) |
| **Consent categories** | Per category (necessary / errors / analytics / replay): gate `none` \| `consent` ([consent-and-privacy](consent-and-privacy.md)) |
| **Event allowlist path + owner** | File listing events, props, owner per event ([product-events](product-events.md)) |

## Optional fields

| Field | Content |
| ----- | ------- |
| **RUM / web-vitals emit** | Vendor, p75 LCP/INP/CLS, device segment, `route-ready` marks |
| **Analytics vendor** | Name + wrapper path (`track()` location) |
| **Consent manager** | Product/library + `hasConsent` module path |
| **DNT / GPC stance** | honored \| ignored (decision owner) |
| **Replay vendor + masking** | Default `mask all`; allowlisted selectors; excluded routes |
| **Sampling** | Per event class; task events default 100% |
| **Retention owner + period** | Per category |
| **Console log level (prod)** | Default `warn` |
| **Internal-traffic filter** | How internal/test users are tagged or excluded |

## Example snippet

```markdown
## Observability (`fe-observability`)

| Field | Value |
| ----- | ----- |
| Error SDK | Sentry, init `apps/shell/src/telemetry/init.ts` |
| Release | `GIT_SHA`, env `VITE_RELEASE`, maps uploaded in `release.yml` |
| Tags | `release`, `route`, `module`, `tenant` (non-PII id), `flag` |
| Scrub | `libs/telemetry/scrub.ts`, replay + breadcrumbs scrubbed |
| Consent | necessary: none; errors: none; analytics: consent; replay: consent |
| Consent manager | OneTrust, `libs/telemetry/consent.ts` |
| Allowlist | `docs/telemetry/events.md`, owner PM-Approvals |
| Analytics vendor | Amplitude via `libs/telemetry/track.ts` |
| DNT/GPC | GPC honored (legal, 2026-03) |
| Replay | Off in prod |
| Sampling | Task events 100% |
```
