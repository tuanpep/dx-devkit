# Decision records (ADR)

Record decisions that future readers (and agents) cannot infer from the code. Location and template come from binding.

## When an ADR is required

| Trigger | Example |
| ------- | ------- |
| New dependency or framework | Add a state library, chart lib, replace the router |
| Cross-module pattern | New data-fetching convention used by several modules |
| Deviation from a kit default | Cross-slice deep import, no `index.ts` gate, thin-feature exception reused ([decision-frameworks](decision-frameworks.md)) |
| Security-relevant choice | Token storage, CSP relaxation, federated remote trust (`@fe-security`) |
| Costly to reverse | Module Federation split, major library swap, build-tool change |
| Pinned or overridden dependency with no clear exit | `@fe-upgrades` [dependency-policy](../../fe-upgrades/references/dependency-policy.md#peer-dependency-conflicts) |

Not needed: routine bumps, bug fixes, folder moves that follow the kit, anything one PR description explains.

## Location and naming

| Item | Default (binding overrides) |
| ---- | --------------------------- |
| Folder | `docs/adr/` |
| File | `NNNN-kebab-title.md`, number never reused |
| Index | Optional `docs/adr/README.md` list |
| Monorepo | Repo-wide in root `docs/adr/`. Module-only decisions may live in `modules/<product>/docs/adr/` |

## Template

Binding picks one: **Nygard** ([original post](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)) or **MADR** ([adr.github.io/madr](https://adr.github.io/madr/)). Default Nygard, short:

```markdown
# NNNN. Title (decision, not topic)

Date: YYYY-MM-DD
Status: proposed | accepted | deprecated | superseded by NNNN

## Context
Forces, constraints, options considered (2–5 lines each).

## Decision
"We will …" in full sentences.

## Consequences
Good, bad, follow-ups, removal condition.
```

Use MADR when the team wants explicit options and pros/cons sections.

## Status lifecycle

`proposed` → `accepted` → `deprecated` or `superseded by NNNN`. Never edit an accepted decision's meaning. Write a new ADR that supersedes it and update the old one's status line only ([Nygard](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)).

## Linking

| From | Link |
| ---- | ---- |
| PR description | ADR path under Summary. PRs that need an ADR include it in the same PR |
| Repo binding | Field "ADR location / template" ([repo-binding-template](../../fe-kit/references/repo-binding-template.md#architecture-fe-architecture)) |
| Code | Comment at the deviation: `// ADR 0007` |
| Overrides / flags | Register entry points to the ADR |

## Agent rules

Propose the ADR text, do not mark it `accepted` without a human owner. Stop and ask when a change meets a trigger but no ADR location is bound.
