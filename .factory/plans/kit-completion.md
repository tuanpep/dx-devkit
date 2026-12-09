# Plan: complete the DX FE DevKit

Source: research gap analysis (session 2026-12-09). Base: c6c2f6f + uncommitted redesign/color work (reviewed, approved).

## Rules for every batch

- Writers own one new skill folder (or named reference files) only. Hub files are edited by Factory between batches: `fe-kit/SKILL.md`, `fe-kit/references/{kit-catalog,repo-binding-template,verify-matrix}.md`, `CHANGELOG.md`, cross-links in existing skills.
- Style model: `skills/fe-url-state/` (SKILL.md frontmatter + Principles + Read by task + Workflow + Cross-skill + Out of scope + External references; `references/project-binding-schema.md`).
- Every new skill ships one filled worked example under `references/examples/`.
- Library-neutral where possible; library API claims verified against official docs or marked unverified.
- Release files (README install prompt, manifests, skill count, version) change only at release, on user request.
- Verify: link checker (scratchpad `check-links.ps1`, expect broken=0), then `@review` per batch.

## Batches

| # | Item | Home | Status |
|---|------|------|--------|
| 1a | `fe-data-sync`: optimistic updates, rollback, 409 conflicts, polling, SSE/WebSocket, offline/retry | new skill | built + hub-wired; cross-links in progress; review pending |
| 1b | `fe-api-contract`: OpenAPI/codegen, boundary validation, pagination/sort/filter conventions, spec-derived mocks | new skill | built + hub-wired (openapi-typescript maintenance mode verified); cross-links in progress; review pending |
| 1c | `fe-session`: expiry, re-auth keeping drafts, idle timeout, multi-tab logout, tenant/org switch | new skill | built + hub-wired; cross-links in progress; review pending |
| 2a | WCAG 2.2 + ARIA APG patterns + screen-reader script | `dx-ui/references/wcag-22-and-aria-patterns.md`, `screen-reader-script.md` | built + wired; review pending |
| 2b | Date/time/time zones | `fe-i18n/references/datetime-and-timezones.md` | built + wired; review pending |
| 2c | Large tables and forms performance | `fe-performance/references/large-tables-and-forms.md` | built + wired; review pending |
| 1-fix | Batch 1 review: B1 logout vs expiry wipe (+ expiry hides screen), B2 single 401-replay owner (fe-session #retry-rules), B3 tenant key shape owned by fe-naming | fe-session, fe-data-sync, fe-naming | done (Factory); 18 non-blocking items → follow-up worker in progress |
| 3a | Export / import / print UX + file transfer engineering | `dx-ui/references/export-import-print.md`, `fe-architecture/references/file-transfer.md` | built + wired (list-conventions link pending follow-up worker) |
| 3b | `dx-tokens` (token pipeline, theming governance, Storybook contract) + visual regression | new skill + `fe-testing/references/visual-regression.md` | built + wired |
| 3c | `fe-upgrades` + ADRs | new skill + `fe-architecture/references/decision-records.md` | built + wired |
| 4a | Product events (HEART task success/funnels) + consent gate | `fe-observability/references/{product-events,consent-and-privacy,project-binding-schema}.md` | built + wired |
| 4b | Structural: fe-naming Go content + duplicate root files; stack-profiles vs catalog scope; dx-ui Ant refs "which first" | existing files | done (Factory) — fe-naming root files moved to references/ (external-guides, examples), non-TS tables dropped; stack-profiles marked detect-only; dx-ui "which first" table |
| 4d | Optional `fe-antd` stack adapter (Ant is design SSOT but only Mantine has an adapter) | new skill | ask user |
| 4c | Binding schemas for skills missing one | 7 existing skills | done; 6 template gaps added (SameSite, correlation format, chunk-reload draft, kill-switch propagation, visual browser, date fields owned by Forms section) |
| 4e | Trigger-test prompts (does each skill fire on realistic prompts?) | `evals/triggers/*.json` (repo root, not installed) | drafts validated: 21 sets, 336 prompts; trigger behavior not yet measured |
| RV1 | Review batches 2 + 3 + batch-1 fixes | — | request changes; publication blockers being fixed |
| RV2 | Review 4a + 4c + 4e | — | todo |
| R | Release: README, manifests, version, CHANGELOG | `v0.8.0` candidate | requested; remote already publishes `v0.7.0` from a different tree. Integrate `origin/main`, recheck the combined kit (including `fe-components`), then publish without replacing the existing tag. |
