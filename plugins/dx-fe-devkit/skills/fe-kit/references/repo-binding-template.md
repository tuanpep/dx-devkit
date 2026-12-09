# Repo binding template

Copy to `.cursor/skills/project-binding.md` **or** split into the per-skill paths in [resolve-binding.md](resolve-binding.md). Fill only sections your repo needs.

## Architecture (`fe-architecture`)

| Field | Notes |
| ----- | ----- |
| App source | e.g. `apps/admin/src/` |
| Module root | e.g. `modules/<product>/` |
| Feature root | `features/<slice>/` |
| Layer folders | `api/`, `data/`, `domain/`, `ui/` |
| Cross-slice import policy | `index.ts` only (default) |
| Internal import rule | Direct paths inside slice OK |
| Shared libs | Workspace packages |
| Legacy strangler path | `views/`, etc. |
| Lazy route pattern | `lazy(() => import('.../*Page'))` |
| Module Federation | expose / remote names |
| Nx app project name | |
| lint / test / build commands | |
| HTTP client / API types package | |
| Review auditor overlays | Optional per-module rules |

Schema detail: [fe-architecture project-binding-schema](../../fe-architecture/references/project-binding-schema.md).

## Git workflow (`fe-git-workflow`)

| Field | Notes |
| ----- | ----- |
| Workflow model | `trunk` \| `github-flow` \| `gitflow` |
| Default branch | e.g. `main` |
| Feature integration branch | Feature PR target; may differ from the hosting default |
| Feature branch prefix | `feat/`, `feature/` |
| Commit format | `conventional` or freeform |
| PR merge method | squash / merge / rebase |
| Delete branch on merge | yes/no |
| Protected branches | |
| Release tag pattern | e.g. `v*.*.*` |
| Hotfix policy | trunk-only vs GitFlow |

Detail: [fe-git-workflow schema](../../fe-git-workflow/references/project-binding-schema.md).

## Naming (`fe-naming`)

| Field | Notes |
| ----- | ----- |
| Component file casing | PascalCase vs kebab — one per repo |
| Test file suffix | `*.spec.ts(x)` vs `*.test.*` |
| Module / feature path pattern | e.g. `modules/<kebab>/features/<kebab>/` |
| API types package | OpenAPI / shared client — field names fixed |
| Enum member casing | |
| i18n key namespace | e.g. `<module>.<feature>.*` |
| Naming lint command | ESLint naming rules if any |

Detail: [fe-naming schema](../../fe-naming/references/project-binding-schema.md).

## UI stack (`dx-ui`)

Table/form/dialog components, tokens, verify — [dx-ui project-binding-template](../../dx-ui/references/project-binding-template.md).

Optional: attach UX scorecard on UI PRs (`@dx-ui-review`).

### Mantine (`fe-mantine`)

| Field | Notes |
| ----- | ----- |
| `@mantine/*` major | From `package.json`; keep packages aligned |
| Theme / provider | See [Components and theme](#components-and-theme-fe-components) (single owner) |
| Forms stack | RHF + controlled fields vs Mantine form — product decision |
| Upstream skills allowed | yes/no (`mantinedev/skills`) |

### Components and theme (`fe-components`)

| Field | Notes |
| ----- | ----- |
| Theme file | Single `createTheme` owner |
| Provider | Path + scope (app root or scoped / `cssVariablesSelector`); `getRootElement` when scoped |
| Wrappers dir | Shared wrappers per `fe-architecture` `ui/<role>/` |
| Token map | dx-ui roles + T0/T1/T2 → Mantine keys / CSS vars |
| Custom var prefix | e.g. `--app-*` |
| Color schemes shipped | light / dark / both; `defaultColorScheme`; toggle location |
| Global classes | `withGlobalClasses` on/off |
| CSS layer | `styles.layer.css` vs unlayered |
| Verify commands | typecheck / stylelint; visual → [Testing](#testing-fe-testing) workbench + visual regression fields |

Detail: [fe-components schema](../../fe-components/references/project-binding-schema.md).

## Testing (`fe-testing`)

| Field | Notes |
| ----- | ----- |
| Test runner command | e.g. `nx run <app>:test` |
| Single-file command | `--runTestsByPath` pattern |
| E2E command (if any) | Playwright / Cypress |
| E2E base URL | Staging vs local |
| E2E auth setup | `storageState` path, setup project |
| Test wrapper (`render`) | Path to test-utils |
| `jest-setup` / setupFiles | |
| MSW location | Handlers + browser worker flag |
| MSW `onUnhandledRequest` | `error` recommended in CI |
| jest-axe | yes/no; violation allowlist |
| Colocated spec required | Per verify-matrix / module AGENTS |
| Coverage threshold | If enforced |
| Deterministic faker seed | Optional |
| Component workbench | Storybook / equivalent / none; run + build command |
| Visual regression | Tool (Playwright `toHaveScreenshot`, Chromatic, none); command; baseline update policy (who approves); pinned environment (container image + version) |
| Screenshot evidence for reviews | yes/no; states list (default: [verification § Visual evidence](../../dx-ui-review/references/verification.md#visual-evidence)) |

## i18n (`fe-i18n`)

| Field | Notes |
| ----- | ----- |
| Library | e.g. react-i18next, react-intl |
| Default / fallback locale | Usually `en` |
| Source locale for verify | Baseline for parity |
| Locale file glob | e.g. `locales/<lng>/*.json` |
| Namespace pattern | Per module vs per feature |
| Plural mode | i18next suffix vs `i18next-icu` |
| verify command | CI key parity / literals lint |
| Shipped locales list | |
| WIP locale policy | Allowed lagging locales |
| RTL locales | `ar`, `he`, … |
| Direction helper path | Updates `html[dir]` |
| Date/number formatter | Module or shared util |
| Language persistence | localStorage / profile API |

## Forms (`fe-forms`)

| Field | Notes |
| ----- | ----- |
| Form library | e.g. React Hook Form, Ant Form |
| Schema library | e.g. Zod + resolver package |
| Field wrapper components | `ControlledField`, `FormField`, etc. |
| Validation error API shape | `fieldErrors` map, RFC7807, etc. |
| `mapValidationErrors` path | Shared mapper module |
| Form action/footer component | Sticky save pattern |
| Debounce ms (search fields) | |
| Date/time timezone policy | |
| Draft / save API | If any — no fake draft otherwise |

## URL state (`fe-url-state`)

| Field | Notes |
| ----- | ----- |
| Router | `react-router` \| `next-app` \| `tanstack-router` |
| Search update API | e.g. `useSearchParams`, `nuqs`, route `validateSearch` |
| Query param naming | flat vs prefixed; array encoding (repeat vs comma) |
| List defaults | `page`, `pageSize` |
| Filter debounce ms | Text search before URL write |
| History policy | `replace` for filter edits; when to `push` |
| Saved view key | e.g. `presetId` / `view` for large filters |
| Parse/serialize module | e.g. shared `domain/*Search.ts` |

Detail: [fe-url-state schema](../../fe-url-state/references/project-binding-schema.md).

## Security (`fe-security`)

| Field | Notes |
| ----- | ----- |
| Auth model | BFF+cookie, bearer memory, OIDC library |
| Token persistence policy | Explicit if any browser storage allowed |
| CSRF header / token pattern | For cookie session mutations |
| OAuth client id | Public; redirect URIs registered |
| CSP owner / ticket process | Who updates `connect-src`, `frame-src` |
| Redirect allowlist or path map | `returnUrl`, `next`, in-app deep links |
| HTML / markdown sanitizer | Library + config path |
| Upload max size / MIME (client UX) | Must match server rules |
| Presigned storage origins | For CSP `connect-src` |
| Trusted `postMessage` origins | Iframe / payment / chat |
| Third-party script registry | Analytics, maps, support widgets |
| Security test command | Optional checklist automation in CI |

## Performance (`fe-performance`)

| Field | Notes |
| ----- | ----- |
| Bundle budget command | CI fails on gzip/brotli over limit |
| Lighthouse CI command / config path | Representative URLs (login, heaviest list, dashboard) |
| Lighthouse URLs | Auth strategy for lab (storage state, test user) |
| Image loader / CDN | Responsive widths, modern formats |
| Lab / local CWV tooling | Lighthouse, DevTools; **emit/report** → Observability section |
| `route-ready` marks | Optional `performance.measure` names for SPA nav |
| Virtualize row threshold | When tables must window rows |
| Third-party script owners | Chat, maps, analytics deferral |

## Errors (`fe-errors`)

| Field | Notes |
| ----- | ----- |
| Route error boundary component | Path + fallback UI (P7) |
| Remote / MF error boundary | Per-remote isolate failures |
| Chunk-load recovery | One reload on failed dynamic import; CDN keep-old policy owner |
| Correlation / request id header | Name returned to UI / logs |
| Transport error mapper | Shared module: HTTP → toast vs page vs retry |
| Global vs route boundary placement | App shell vs feature routes |

## Observability (`fe-observability`)

| Field | Notes |
| ----- | ----- |
| Error reporting SDK | e.g. Sentry, Datadog RUM — init path |
| Release / version id | How FE stamps release (CI env) |
| Source maps | Upload target; do not serve publicly |
| Tag schema | Required: `route`, `module` / MFE, `release` |
| PII scrub rules | Forms, tokens, emails — never send raw |
| RUM / web-vitals emit | p75 LCP/INP/CLS; segment device; **optimize** → Performance |
| Product / ops event allowlist | Key tasks only; owner per event |

## Feature flags (`fe-flags`)

| Field | Notes |
| ----- | ----- |
| Flag SDK / provider | Client eval library + init path |
| Bootstrap source | BFF bootstrap, edge, or config API |
| Kill-switch convention | How to force-off without redeploy |
| Flag naming | Prefix / module ownership |
| Expiry / owner required | Policy for new flags |
| Test override | How tests force flag on/off |
