# Error boundaries

## Placement

| Layer | Role |
| ----- | ---- |
| App shell | Last-resort fallback; keep chrome (nav) if product allows |
| Route / feature | Catch render errors for one screen; retry or navigate home |
| MF remote | Isolate remote crash so host stays usable |

Use binding boundary components—do not invent ad-hoc `componentDidCatch` per page.

## Fallback UX

Match `@dx-ui` **P7** exception: reason + fix + escape hatch ([page-templates](../../dx-ui/references/page-templates.md) § P7). Prefer “Try again” that remounts the boundary child when safe.

## Rules

- Boundaries catch **render** errors, not event-handler or async rejections—those need try/catch or query `isError` UI.
- Log/report inside `componentDidCatch` / `onError` via `@fe-observability` (scrub PII).
- Do not nest five identical boundaries; one per route segment + one per remote is enough.
