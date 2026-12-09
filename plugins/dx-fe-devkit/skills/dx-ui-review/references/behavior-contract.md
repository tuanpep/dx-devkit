# Behavior contract (Redesign mode)

Implicit business rules live in UI code. List them **before** the proposal so the redesign keeps or deliberately changes each one.

## What to extract

| Category | Look for |
| -------- | -------- |
| Visibility / disabled | Conditions that hide or disable actions |
| Status transitions | Which status allows which action; next status |
| Validation | Required fields, formats, cross-field rules |
| Defaults | Initial values, pre-selected filters, sort |
| Confirmations | Which actions confirm; wording of consequence |
| Permission gates | Role/scope checks per action — [permissions-ux](../../dx-ui/references/permissions-ux.md) |
| Side effects | Notifications, redirects after success, cache invalidation |

## Table

| ID | Rule | Evidence file:line | Owner (UI/domain/server) | Keep / Change (needs sign-off) / Move to domain |
| -- | ---- | ------------------ | ------------------------ | ----------------------------------------------- |
| BR-01 | | | | |

Rules:
- One rule per row; stable IDs (`BR-nn`). Proposal and tests cite them.
- **Owner** = where it should live. A rule enforced only in UI that the server must enforce → note it; client-only authorization is never acceptable — [authorization-ui](../../fe-security/references/authorization-ui.md).
- **Keep:** behavior identical after redesign. Gets a characterization test.
- **Change:** needs product/domain sign-off recorded here; never change silently.
- **Move to domain:** extract from components to the domain layer first — `@fe-architecture` [refactoring-playbook](../../fe-architecture/references/refactoring-playbook.md). Behavior stays identical, so it also gets a characterization test before the move.
- Unclear rule → **unverified**; ask product. Do not infer intent from code alone.

## Use

| Phase | Use |
| ----- | --- |
| Proposal | Every Keep row survives in the to-be flow; every Change row appears in open decisions |
| Migration | Keep and Move-to-domain rows → characterization e2e ([redesign-migration](redesign-migration.md)) |
| Verify | Contract diff: no row changed without sign-off |
