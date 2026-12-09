---
name: fe-flags
description: >-
  React feature flags: client evaluation, kill switch, owner/expiry lifecycle,
  permissions UX, flagged-path tests. Binding fe-flags. Use when gating UI,
  adding bootstrap flags, or cleaning flag debt. Flag-service IAM → platform.
  Experiment design → product.
---

# FE feature flags

Binding: [repo-binding](../fe-kit/references/repo-binding-template.md#feature-flags-fe-flags) via `@fe-kit` [resolve-binding](../fe-kit/references/resolve-binding.md). Schema: [project-binding-schema](references/project-binding-schema.md).

## Principles

1. **Deploy ≠ release** — flags split ship from exposure ([evaluation](references/evaluation.md)).
2. **Owner + expiry** — or a removal ticket. Else debt ([lifecycle](references/lifecycle.md)).
3. **Kill switch** — force-off without redeploy on risky paths ([evaluation](references/evaluation.md)).
4. **Flag ≠ authorization** — hide is UX. Server still enforces ([@dx-ui permissions-ux](../dx-ui/references/permissions-ux.md), `@fe-security`).
5. **Binding wins** — SDK, bootstrap source, naming, test overrides, once per repo.

## Read by task

| Change or review | Read |
| ---------------- | ---- |
| Where / how to evaluate | [evaluation](references/evaluation.md) |
| New flag or cleanup | [lifecycle](references/lifecycle.md) |
| Specs / E2E flag on/off | [testing-flags](references/testing-flags.md) |
| Secret flags in env bundle | `@fe-security` [secrets-and-config](../fe-security/references/secrets-and-config.md) |
| Binding fields | [project-binding-schema](references/project-binding-schema.md) |

## Workflow

| Step | Action |
| ---- | ------ |
| 0 | Binding: provider, bootstrap, kill-switch, test override, naming |
| 1 | Register owner + expiry |
| 2 | Shared hook/helper only. No scattered raw SDK. Default safe (usually off) |
| 3 | Security-relevant path: also server capability check |
| 4 | Tests for on and off. Document E2E override. Remove when default-on forever |

## Cross-skill

| Topic | Skill |
| ----- | ----- |
| Hide / disable UX | `@dx-ui` [permissions-ux](../dx-ui/references/permissions-ux.md) |
| Authz ≠ UI flag | `@fe-security` [authorization-ui](../fe-security/references/authorization-ui.md) |
| Public env leakage | `@fe-security` [secrets-and-config](../fe-security/references/secrets-and-config.md) |
| Test harness | `@fe-testing` |
| Flag exposure tag on events and errors | `@fe-observability` optional tag `flag`; [product-events](../fe-observability/references/product-events.md) for cohort comparison |

## Out of scope

Flag-service IAM, rollout math (platform SDK docs), experiment hypothesis, backend-only evaluation when FE must not decide.
