# Testing flagged paths

| Level | Practice |
| ----- | -------- |
| Unit / RTL | Binding test override forces on/off; assert both branches for critical gates |
| E2E | Seed override via binding (query, cookie, or test API)—never rely on production defaults |
| CI | Flaky flag bootstrap → mock provider in test-utils |

Do not skip the "flag off" path for security-sensitive UI-users must see safe behavior when off.

Overrides are test-only: disable them in production builds and production services, and never let a client override bypass server authorization or server-side release controls. Verify isolation in a production-like build.

Exercise missing flags, provider errors, stale/disconnected bootstrap, and kill-switch changes in an already-open session against the documented freshness bound. Test intended and fallback configurations, plus interactions between dependent flags.
