# Kit catalog

**Prefix:** `fe-*` = engineering · `dx-*` = design language · **Hub:** `@fe-kit`

| Skill | Scope |
| ----- | ----- |
| `fe-kit` | Routing, bindings, bootstrap, verify |
| `fe-architecture` | Modules, slices, layers, public API, RQ, strangler, audits |
| `dx-ui` | Admin UX patterns / implement (Ant spec SSOT) |
| `dx-ui-review` | Audit existing UI: gap reports & refactor plans |
| `fe-naming` | Identifiers, paths, hooks, tests, query keys, i18n key *path shape* |
| `fe-forms` | RHF/Zod, create/edit, server errors, wizards (UX from `dx-ui`) |
| `fe-testing` | Trophy levels, RTL, MSW, Query, forms, a11y, Playwright scope, visual regression (binding) |
| `fe-i18n` | Keys workflow, ICU/RTL, formatters, CI verify (copy from `dx-ui`) |
| `fe-security` | XSS, auth/BFF, CSRF, redirects, uploads, CSP, embeds |
| `fe-performance` | CWV (LCP/INP/CLS), budgets, SPA route timings, enterprise tables |
| `fe-errors` | Boundaries, chunk recovery, API→UX mapping, correlation ids |
| `fe-observability` | Error reporting, RUM emit, release tags, PII scrub |
| `fe-flags` | Feature-flag evaluation, lifecycle, kill switch, flagged tests |
| `fe-mantine` | Mantine MCP & version discipline (thin stack adapter) |
| `fe-components` | Mantine-first component APIs, theme/tokens, Styles API, color scheme |
| `fe-git-workflow` | Branching model, commits, PRs, releases (binding) |
| `fe-url-state` | Search params, shareable list/filter state, router binding |

**Intentional splits:** `dx-ui` (implement criteria) vs `dx-ui-review` (audit process). `fe-performance` (optimize CWV) vs `fe-observability` (emit/report). `fe-naming` (key path shape) vs `fe-i18n` (workflow/ICU/verify). `dx-ui` (visual criteria) vs `fe-components` (Mantine implementation) vs `fe-mantine` (API lookup).

**Out of scope (first-party):** marketing sites, non-React stacks, full DevOps/CDN, Next.js App Router / Tailwind / shadcn / React Native as kit skills.

**Add-ons:** [external-catalog.md](external-catalog.md) (Vercel RBP, composition, PatternsDev, react-doctor, Context7, Mantine upstream).

Repo facts: one [repo-binding-template.md](repo-binding-template.md) (or split files listed in [resolve-binding.md](resolve-binding.md)).

## Coverage map

| Concern | First-party | External / binding |
| ------- | ----------- | ------------------ |
| Admin list/detail/form UX | `dx-ui`, `dx-ui-review` | — |
| Slice layout, RQ, Nx/MF | `fe-architecture` | FSD/Bulletproof cites in architecture refs |
| Forms / URL filters | `fe-forms`, `fe-url-state` | — |
| Tests | `fe-testing` | — |
| i18n / security / git / naming | matching `fe-*` | — |
| CWV optimize | `fe-performance` | Vercel `react-best-practices` (user-level) |
| Client resilience | `fe-errors` | — |
| Telemetry emit | `fe-observability` | Vendor SDK in binding |
| Feature flags | `fe-flags` | Flag service IAM → platform |
| React composition, component APIs | `fe-components` (Mantine) | PatternsDev + Vercel `composition-patterns` (add-on) |
| Theme, tokens, styling, dark mode | `fe-components` (Mantine v7+) | Other stacks out of scope |
| Mantine APIs | `fe-mantine` | `mantinedev/skills` (user-level) |
