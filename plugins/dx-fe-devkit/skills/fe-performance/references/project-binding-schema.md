# Project binding schema (`fe-performance`)

Repository file: section in `.cursor/skills/project-binding.md` or skill split path.

## Required fields

| Field | Content |
| ----- | ------- |
| **Bundle budget command** | CI fails over the gzip/brotli limit; numeric limits live here |
| **Lighthouse CI command / config path** | Representative URLs: login, heaviest list, dashboard |
| **Lighthouse URLs** | Auth strategy for lab runs (storage state, test user) |
| **Image loader / CDN** | Responsive widths, modern formats; `none` if the app has no content images |

## Optional fields

| Field | Content |
| ----- | ------- |
| **Lab / local CWV tooling** | Lighthouse, DevTools. Emit/report is in the Observability section |
| **`route-ready` marks** | `performance.measure` names for SPA navigation |
| **Virtualize row threshold** | Rows × columns per page that forces windowing; virtualizer library. Kit default ~5k cells |
| **Client-side max rows** | Largest fully loaded set allowed client sort/filter. Kit default 500 |
| **Page-size allowlist and default** | e.g. 25/50/100, default 25 |
| **Table readiness budget** | Route start → first rows scrollable, warm and cold |
| **Large-form policy** | Validation mode, field-array row cap, async-select option threshold |
| **Third-party script owners** | Chat, maps, analytics deferral |

## Example snippet

```markdown
## Performance (`fe-performance`)

| Field | Value |
| ----- | ----- |
| Bundle budget | `pnpm nx run admin:bundle-budget`, initial JS ≤ 250 KB gzip |
| Lighthouse CI | `lighthouserc.json`, URLs `/login`, `/orders`, `/dashboard`; auth via `storageState` |
| Image loader | CDN resize params `?w=` + WebP |
| Virtualize | > 5,000 cells per page, TanStack Virtual |
| Client max rows | 500 (above that: server sort/filter) |
| Page sizes | 25 / 50 / 100, default 25 |
| Table readiness | ≤ 1.5 s warm, ≤ 3 s cold |
| Large forms | `onBlur` mode, field-array cap 200 rows, async select above 100 options |
```
