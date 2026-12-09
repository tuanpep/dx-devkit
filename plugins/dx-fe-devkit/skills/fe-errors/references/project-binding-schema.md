# Project binding schema (`fe-errors`)

Repository file: section in `.cursor/skills/project-binding.md` or skill split path.

## Required fields

| Field | Content |
| ----- | ------- |
| **Route error boundary component** | Path + fallback UI (page template P7) |
| **Chunk-load recovery** | One-reload helper path; guard scope; how unsaved work is kept; CDN keep-old-asset owner |
| **Correlation / request id header** | Header name, accepted opaque format, whether the UI shows it |
| **Transport error mapper** | Shared module: HTTP → toast vs page vs retry |

## Optional fields

| Field | Content |
| ----- | ------- |
| **Remote / MF error boundary** | Per-remote isolation component; `n/a` without Module Federation |
| **Global vs route boundary placement** | App shell boundary vs per-feature route boundaries |

## Example snippet

```markdown
## Errors (`fe-errors`)

| Field | Value |
| ----- | ----- |
| Route boundary | `libs/shell/RouteErrorBoundary.tsx`, fallback P7 |
| Remote boundary | `libs/shell/RemoteBoundary.tsx` per MF remote |
| Chunk recovery | `libs/shell/chunkRecovery.ts`, one reload per release id in `sessionStorage` |
| Keep-old-assets owner | Platform team, 24 h soak |
| Correlation header | `x-request-id`, UUID only, shown on P7 |
| Transport mapper | `libs/api/mapTransportError.ts` → `{ kind, messageKey, correlationId }` |
| Placement | App-shell boundary + one boundary per top-level feature route |
```
