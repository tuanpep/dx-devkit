# Project binding schema (`fe-flags`)

Repository file: section in `.cursor/skills/project-binding.md` or skill split path.

## Required fields

| Field | Content |
| ----- | ------- |
| **Flag SDK / provider** | Client evaluation library + init path |
| **Bootstrap source** | BFF bootstrap, edge, or config API |
| **Kill-switch convention** | How to force a flag off without redeploy |
| **Flag naming** | Prefix and module ownership |
| **Test override** | How unit, RTL and E2E tests force a flag on or off |

## Optional fields

| Field | Content |
| ----- | ------- |
| **Expiry / owner required** | Policy for new flags; kit default is owner plus expiry or a removal ticket |
| **Kill-switch propagation** | Max stale age before a client sees a flag change (refresh interval or push) |

## Example snippet

```markdown
## Feature flags (`fe-flags`)

| Field | Value |
| ----- | ----- |
| SDK | OpenFeature web SDK, init in `libs/flags/provider.tsx` |
| Bootstrap | BFF `/api/bootstrap` returns evaluated flags |
| Kill switch | `ops.<module>.<name>` flags override remote value; polled every 60 s |
| Naming | `<module>.<feature>`, e.g. `billing.bulk-export` |
| Owner / expiry | Required in `docs/flags.md` registry for every new flag |
| Test override | `renderWithFlags({ 'billing.bulk-export': true })`; E2E cookie `ff_override` |
```
