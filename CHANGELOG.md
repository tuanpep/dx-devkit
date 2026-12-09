# Changelog

## 0.8.0 — 2026-12-09

- **dx-ui-review**: Redesign mode — flow discovery from code, behavior contract, as-is → to-be proposal, migration plan, worked example; color audit step and scorecard dimension 16.
- **dx-ui**: `color-and-contrast` reference (color budget, contrast pairs, Ant default traps, states, dark mode, charts); scorecard dimension 16 *Color use*; secondary-text guidance fixed to meet 4.5:1.
- Five new skills: **dx-tokens**, **fe-api-contract**, **fe-data-sync**, **fe-session**, and **fe-upgrades**.
- Removed the bundled **fe-git-workflow** skill. Git policy remains in each repository’s own instructions. This release includes 21 skills.
- Expanded guidance for WCAG 2.2 and ARIA patterns, date/time zones, large tables and forms, import/export/print, architecture decision records, visual regression, and consent-gated product events.
- **fe-kit**: matching routes, verification gates, and binding fields; added binding schemas for existing skills.
- Added draft routing prompts for maintainers. The prompt files were validated; model routing has not been measured.

## 0.7.0 — 2026-12-09

- New **fe-components** skill (Mantine v7–v9): component APIs and wrappers, tokens and theme, styling (CSS modules, Styles API), color scheme and contrast, binding schema (17 skills).
- **dx-ui**: accessibility floor raised to WCAG 2.2 AA (new 2.2 criteria, APG keyboard patterns, live regions, forced colors); new keyboard-and-power-use reference (shortcuts, command palette, drag reorder alternatives, inline edit, undo vs confirm) with a scorecard hook.
- **dx-ui-review**: visual evidence tiers (screenshots, stories, visual regression when bound) and an evidence field in gap reports; power-interaction handoff family.
- **fe-testing**: visual regression reference (Playwright `toHaveScreenshot`, binding-gated) and expanded accessibility testing (live regions, roving focus, focus return, axe with `wcag22aa`).
- **fe-kit** catalog, routing, verify matrix, binding template (components/theme and visual-testing fields), resolve-binding ownership for Mantine concerns, and marketplace/plugin manifests updated.

## 0.6.0 — 2026-12-04

- New **fe-errors**, **fe-observability**, and **fe-flags** skills (16 skills).
- **dx-ui-review**: gap-report exemplar, implement handoff, and a tighter audit flow.
- Skill instructions tightened: repeated workflow prose removed; rules, thresholds, and read-by-task maps kept.
- README: install project skills with the skills CLI (OpenCode, Cursor, Claude Code), or install the full Cursor marketplace plugin.
- **fe-kit** catalog, binding template, and marketplace/plugin manifests updated.

## 0.5.0 — 2026-11-19

- New **fe-url-state** skill: URL search params for list filters, parse/validate, router binding, React Query sync (13 skills).
- **fe-kit** routing, **kit-catalog**, **repo-binding-template**, and marketplace/plugin manifests updated.

## 0.4.0 — 2026-11-19

- Hub-style expansion for **fe-performance**, **fe-security**, **fe-testing**, **fe-forms**, **fe-naming**, **fe-i18n** (reference docs + binding fields).
- **fe-architecture**: agent workflow, standards comparison, richer feature boundaries.
- New **fe-git-workflow** skill (12 skills); **fe-kit** routing and **repo-binding-template** updated.
- **dx-ui** / **dx-ui-review** documentation updates.

## 0.3.2 — 2026-04-01

- Move plugin payload under `plugins/dx-fe-devkit/` so team marketplace `pluginRoot` resolves (fixes install ENOENT).

## 0.3.1 — 2026-04-01

- `dx-ui`: floorplan-first create rules (P1–P7 + one job before layout).
- P1 browse vs work-queue chrome; table find/compare/open/act checklist.
- Density = task / one density per page; essentials-first forms; space/border before elevation.
- Expanded agent anti-patterns for mixed jobs, mixed density, and all-fields-visible defaults.
- `context-to-choices`: map feature brief → best pattern/surface/density/filter options before layout.
- Restraint: **no unnecessary hint/help** (default label-only; prefer validation over standing helpers).

## 0.3.0 — 2026-03-26

- Removed legacy alias skills and duplicate binding stubs.
- Merged **fe-data-access** and **fe-nx** into **fe-architecture** (`api-errors`, `nx-and-mf`).
- Unified **kit-catalog**, **repo-binding-template**, slimmer satellite skills.
- 11 skills total (down from 15 + aliases).

## 0.2.0 — 2026-03-26

- Expanded skills; renamed ids (`fe-kit`, `fe-architecture`, …).

## 0.1.0 — 2026-03-26

- Initial plugin.
