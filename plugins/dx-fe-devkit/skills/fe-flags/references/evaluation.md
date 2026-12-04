# Evaluation patterns

## Bootstrap

| Source (binding) | Use when |
| ---------------- | -------- |
| BFF / config API on app load | Server is SSOT; FE caches until refresh |
| Edge / CDN bootstrap | Early paint gates |
| Embedded bootstrap JSON | Simple apps; still versioned |

Evaluate through **one** app helper (`useFlag` / `getFlag`)—features do not import the vendor SDK directly.

## Defaults

- Missing flag → **safe default** (usually `false` / off).
- Kill switch → binding convention forces off even if remote says on.
- Do not encode authorization solely in a client flag.
- For a kill switch, define propagation and maximum stale age in the binding. A bootstrap cached until refresh cannot guarantee force-off in an already-open tab; use an approved live update or bounded refresh and test disconnection/staleness. If that guarantee is unavailable, escalate to platform and do not claim immediate kill-switch behavior.

## UI

Gate routes or sections; avoid flicker (wait for bootstrap or use SSR/BFF-provided initial values when binding supports it).
