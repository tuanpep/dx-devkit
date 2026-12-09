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
| ADR location / template | e.g. `docs/adr/`, `nygard` \| `madr` ([decision-records](../../fe-architecture/references/decision-records.md)) |

### File transfer (`fe-architecture`)

| Field | Notes |
| ----- | ----- |
| Export sync row limit | Above this the server returns a job; also the UI async threshold |
| Export formats | CSV, XLSX, PDF, and the default |
| Export job API | Paths and status shape; job result TTL |
| Downloads center | Route or component path, or `none` (P6 only) |
| Import limits | Max size, max rows, types, required header row |
| Import partial-success policy | `all-or-nothing` or `skip-invalid`, per import type |
| Import rollback | Supported or not, and the time window |
| Upload protocol | `single` or `chunked` (tus or multipart-presigned) |
| Upload progress source | XHR / client, or server-processing only |
| Server PDF service | Endpoint for official documents, or `none` |

Commit endpoints use the Data sync idempotency header. Detail: [file-transfer](../../fe-architecture/references/file-transfer.md).

Schema detail: [fe-architecture project-binding-schema](../../fe-architecture/references/project-binding-schema.md).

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
| Visual regression command (if any) | e.g. `playwright test --project=visual`; omit if not adopted ([visual-regression](../../fe-testing/references/visual-regression.md)) |
| Visual baseline store | Committed `*-snapshots/` or a service; CI container image that generates and compares them |
| Visual update command | e.g. `--update-snapshots`, run in the CI container |
| Visual browser / project | Browser + viewport set the baselines are taken in |
| Visual threshold config | `threshold`, `maxDiffPixels` / `maxDiffPixelRatio` |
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
| Date/number formatter | Path of the one formatter module. Screens never format directly |
| Date library | date-fns, Day.js, Luxon, or Temporal polyfill; shared wrapper module if any |
| Display zone source | User profile zone or browser zone |
| Business zone source | Org config or API field holding an IANA id |
| Show zone abbreviation | When display ≠ business zone, always, or never |
| Test `TZ` matrix | e.g. `UTC`, `America/Los_Angeles`, `Asia/Ho_Chi_Minh` — see [datetime-and-timezones](../../fe-i18n/references/datetime-and-timezones.md) |

Date/time wire policy, calendar-date type, DST policy and range inclusivity are recorded once in the Forms section below; `fe-i18n` reads them from there.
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
| Calendar-date type | Branded `YYYY-MM-DD` string, or library type |
| Date/time wire policy | Calendar dates date-only; instants RFC 3339 with `Z` or offset |
| DST gap/overlap policy | e.g. gap → next valid time; overlap → earlier occurrence |
| Range filter inclusivity | UI inclusive dates; wire half-open instants in the business zone |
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
| Cookie `SameSite` | `Lax` / `Strict` / `None` per auth cookie; owner (server sets it) |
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
| Virtualize row threshold | When tables must window rows (rows × columns per page) and the virtualizer library |
| Client-side max rows | Largest fully loaded set allowed client sort/filter (kit default 500) |
| Page-size allowlist and default | e.g. 25/50/100, default 25 |
| Table readiness budget | Route start → first rows scrollable, warm and cold |
| Large-form policy | Validation mode, field-array row cap, async-select option threshold — see [large-tables-and-forms](../../fe-performance/references/large-tables-and-forms.md) |
| Third-party script owners | Chat, maps, analytics deferral |

## Errors (`fe-errors`)

| Field | Notes |
| ----- | ----- |
| Route error boundary component | Path + fallback UI (P7) |
| Remote / MF error boundary | Per-remote isolate failures |
| Chunk-load recovery | One reload on failed dynamic import; CDN keep-old policy owner; how unsaved work is kept before the reload |
| Correlation / request id header | Name returned to UI / logs; accepted format (bounded, opaque) |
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
| Product event allowlist | File path + owner per event; `task` / `step` / `feature` ids; unlisted events dropped |
| Analytics vendor + `track()` wrapper path | Only code that touches the vendor SDK |
| Consent categories + manager | Per category (necessary / errors / analytics / replay): gate `none` or `consent`; `hasConsent` module path |
| DNT / GPC stance | Honored or ignored; decision owner |
| Replay vendor + masking | Mask all by default; allowlisted selectors; excluded routes |
| Sampling | Per event class; task events default 100% |
| Retention owner + period | Per category |
| Console log level (prod) | Default `warn` |

Full field list: [fe-observability schema](../../fe-observability/references/project-binding-schema.md).

## Feature flags (`fe-flags`)

| Field | Notes |
| ----- | ----- |
| Flag SDK / provider | Client eval library + init path |
| Bootstrap source | BFF bootstrap, edge, or config API |
| Kill-switch convention | How to force-off without redeploy |
| Kill-switch propagation | Max stale age before a client sees a flag change (refresh interval / push) |
| Flag naming | Prefix / module ownership |
| Expiry / owner required | Policy for new flags |
| Test override | How tests force flag on/off |

## Data sync (`fe-data-sync`)

| Field | Notes |
| ----- | ----- |
| Server-state library | e.g. TanStack Query + version |
| Optimistic policy | Entities/fields allowed optimistic; all else pessimistic |
| Version / ETag field | `ETag` + `If-Match`, or body `version` / `updatedAt`, or `none` |
| Conflict signal | `409` / `412` + error `code`; whether body returns current entity |
| Retry policy | Query retries, mutation retry rule, `Retry-After` handling |
| Idempotency header | Header name + required endpoints; `none` = no key-based retry |
| Polling defaults | `refetchInterval` per screen class, background polling, error backoff |
| Realtime transport | `none` \| `sse` \| `websocket` + client module path |
| Event → query-key map | Path per slice, e.g. `data/realtimeEvents.ts` |
| Cache strategy per event | `invalidate` (default) or `push` + ordering field |
| Stream auth + CSP owner | Cookie / ticket; who updates `connect-src` |
| Offline mutation queue | `off` (default) or whitelisted mutation keys |

Detail: [fe-data-sync schema](../../fe-data-sync/references/project-binding-schema.md).

## API contract (`fe-api-contract`)

| Field | Notes |
| ----- | ----- |
| Spec location / owner | Pinned ref, vendored path, or package + version; backend owner and FE pin owner |
| Codegen tool + command | Exact tool version; one regenerate script (e.g. `pnpm api:generate`) |
| Generated output dir | Path; committed or CI-built; never hand-edited |
| Drift check | CI job: regenerate + `git diff --exit-code` |
| Validation lib + scope | Zod \| Valibot \| none; `all` \| `critical` \| `dev-only` |
| List pagination style | `offset` \| `cursor` with wire param names |
| Sort / filter wire format | e.g. `sort=<field>:<dir>`; array encoding aligned with URL state |
| Error envelope | `rfc9457` \| custom shape; correlation header name |
| Mock source | Typed builders \| generated handlers; path |

Detail: [fe-api-contract schema](../../fe-api-contract/references/project-binding-schema.md).

## Session (`fe-session`)

| Field | Notes |
| ----- | ----- |
| Silent refresh | Method + endpoint (OIDC silent renew, BFF `/session/refresh`, none) |
| Re-auth surface | `dialog` \| `popup` \| `redirect`, plus IdP framing/popup constraints |
| Idle policy | Idle s, absolute s, warning lead s (≥20). Source: API field or constants |
| Session clock / extend endpoint | Where `expiresAt` comes from, how to extend |
| Draft persistence | `memory-only` \| `sessionStorage` \| `indexedDB`, allowlisted forms, TTL |
| Tab channel | `BroadcastChannel` name + `storage` fallback key, or none |
| Scope model | `none` \| `tenant` \| `org` + source (path, header, claim) |
| Session verification | Server source for identity and authorized scope before restoring protected data |
| Logout cleanup list | Namespaced storage keys, IndexedDB names, cache persisters |
| Background-request marker | Optional header excluded from idle activity |
| Auth model | Pointer to the Security section's auth model (BFF + cookie, bearer in memory, OIDC library) |
| 401 replay contracts | Reference the header and endpoints defined in Data sync; link endpoint guarantees used by the [401 retry rules](../../fe-session/references/session-expiry-and-reauth.md#retry-rules) |
| Session test command | Fake-timer, MSW and multi-tab E2E command |

Detail: [fe-session schema](../../fe-session/references/project-binding-schema.md).

## Design tokens (`dx-tokens`)

| Field | Notes |
| ----- | ----- |
| Token source | `ant-seed` \| `dtcg-json` \| `design-tool-export` \| `theme-object` + file path |
| Generate command | One command. CI runs the same one |
| Generated output paths | CSS variables file, TS theme object (do-not-edit) |
| Consumption API | e.g. `ConfigProvider` + `theme.useToken`, `MantineProvider` + CSS variables |
| Semantic token names | Project name per `@dx-ui` role (text steps, surfaces, primary, status, focus) |
| Spacing tier map | T0/T1/T2 → token or theme key |
| Contrast overrides | Darker primary/link, hover/pressed pins, text-role remap, placeholder, status text steps, dark verification. Recorded once here |
| Raw-value lint | Rule or command, scope paths (`features/**`), exception list |
| Approver roles | Value change, new token, rename |
| Modes / brands | light, dark, compact, tenant themes and how they switch (if any) |
| Contrast record location | PR template, `docs/`, or generated report |
| Storybook | yes/no, build command, theme matrix (if any) |

Detail: [dx-tokens schema](../../dx-tokens/references/project-binding-schema.md).

## Upgrades (`fe-upgrades`)

| Field | Notes |
| ----- | ----- |
| Package manager | `npm` \| `pnpm` \| `yarn` + version (`packageManager` field) |
| CI install command | Frozen form, e.g. `pnpm install --frozen-lockfile` |
| Update bot | `renovate` \| `dependabot` \| `none` + config path |
| Grouping rules | Batched vs separate (majors always separate) |
| Node range | `engines.node`, `.nvmrc`, CI matrix |
| Core pins | Libraries kept exact (React, router, Query, UI lib, TS, build tool) |
| Upgrade verify gates | Commands per verify-matrix + bundle/E2E smoke |
| Rollback owner | Who reverts, how (revert PR, flag) |
| Overrides register | Optional: path listing reason, owner, removal ticket |
| Monorepo migrator / MF shared config | Optional: e.g. `nx migrate`, file owning `requiredVersion` ranges |

Detail: [fe-upgrades project-binding-schema](../../fe-upgrades/references/project-binding-schema.md).
