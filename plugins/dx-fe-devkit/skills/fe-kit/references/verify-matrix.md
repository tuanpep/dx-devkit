# Verify matrix

All commands from binding — never invented.

| Change | Skill hint | Gates |
| ------ | ----------- | ----- |
| UI component | `fe-testing` | Lint + colocated spec if required |
| Theme, tokens, shared wrapper styling | `fe-components` | Typecheck + stylelint if bound; light/dark + forced-colors check |
| Visual / theme / layout change | `dx-ui-review`, `fe-testing` | Evidence tier per binding ([visual evidence](../../dx-ui-review/references/verification.md#visual-evidence)); VRT only if bound |
| Query / mutation | `fe-architecture` | Spec and/or MSW per binding |
| Form flow | `fe-forms` | Submit/pending behavior |
| URL-backed list, filter or tab | `fe-url-state` | Parse/serialize cases and navigation behavior via binding |
| i18n keys | `fe-i18n` | Binding verify script |
| Routes / lazy | `fe-architecture` | Build; chunk recovery smoke if `@fe-errors` bound |
| Auth / upload / HTML | `fe-security` | Checklist |
| Large table / page / long form | `fe-performance` ([large-tables-and-forms](../../fe-performance/references/large-tables-and-forms.md)) | Profiler: one commit per action; INP spot-check on filter typing and row open; keyboard/focus on recycled rows; budget / Lighthouse if configured |
| Date/time/zone logic, picker → payload, date filters | `fe-i18n` ([datetime-and-timezones](../../fe-i18n/references/datetime-and-timezones.md)) | Unit tests under the binding `TZ` matrix incl. a DST-day case; no `new Date('YYYY-MM-DD')` / `toISOString()` on calendar dates |
| Error boundary / transport mapper | `fe-errors` | Manual P7 / retry path |
| Telemetry / release stamp | `fe-observability` | Staging sample + maps upload if bound |
| Feature flag gate | `fe-flags` | On + off tests |
| API spec, generated client, list endpoint or response schema | `fe-api-contract` | Regenerate-and-diff clean; typecheck; boundary-schema and mock contract tests via binding |
| Optimistic write, conflict handling, polling or live stream | `fe-data-sync` | Failure/409 and delayed-response MSW cases, fake-timer polling, socket cleanup tests via binding |
| Session expiry, idle timer, tab sync, tenant switch, logout | `fe-session` | Fake-timer + MSW 401-sequence tests, multi-tab E2E, no old-scope cache keys after switch |
| WCAG 2.2 / ARIA widget (table, combobox, dialog, drag, sticky UI) | `dx-ui` ([wcag-22-and-aria-patterns](../../dx-ui/references/wcag-22-and-aria-patterns.md)) | axe clean; keyboard pass; measure ≥24×24 CSS px hit areas or verify the spacing exception: each 24 CSS px diameter circle centered on an undersized target's bounding box intersects neither another target nor another undersized target's circle; focus not hidden at 200% zoom; screen-reader script on new patterns, pair + result recorded |
| Token source, theme file, brand/mode, token rename | `dx-tokens` | Generate, then regenerate-and-diff clean; raw hex/px lint clean in `features/**`; affected contrast pairs re-measured light + dark and recorded; visual baselines reviewed if bound |
| Visual baselines changed | `fe-testing` ([visual-regression](../../fe-testing/references/visual-regression.md)) | Baselines generated in the CI container; each changed image reviewed against the stated change |
| Export, import, download, print | `fe-architecture` ([file-transfer](../../fe-architecture/references/file-transfer.md)) | MSW job lifecycle (`queued` → `done` / `failed` / `canceled`) with fake-timer polling; filename-from-header and `revokeObjectURL`; commit twice → one result; 401 mid-upload waits for user action after interactive re-auth; [CSV formula safety](../../fe-security/references/uploads-and-downloads.md#csv-formula-safety) for export and error report; print preview (chrome hidden, no color-only status) |
| Dependency bump / major upgrade | `fe-upgrades` | Frozen-lockfile install; lint + typecheck + tests + build; characterization tests green before and after; bundle budget; no new console warnings; rollback stated in PR; MF [runtime rollout and rollback proof or coordinated release](../../fe-upgrades/references/monorepo-and-mf.md#upgrade-order) |
| Product events / consent gate | `fe-observability` ([product-events](../../fe-observability/references/product-events.md), [consent-and-privacy](../../fe-observability/references/consent-and-privacy.md)) | Fake-sink test: allowlisted task events fire with tags; zero events and zero vendor calls before consent or after withdrawal; one terminal event per run; non-allowlisted event dropped; staging payload has no PII, replay masked |
| Theme colors / contrast | `dx-ui` | Contrast measured in a real browser (axe or devtools), pairs recorded; scorecard rows 9 + 16 |
| UX redesign of a flow | `dx-ui-review` | Characterization journeys green on flag off and on; flow metrics + scorecard re-run |

Optional: `npx react-doctor@latest --verbose --scope changed`
