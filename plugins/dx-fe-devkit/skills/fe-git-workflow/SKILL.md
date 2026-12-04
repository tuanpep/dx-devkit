---
name: fe-git-workflow
description: >-
  Git workflow: trunk-based, GitHub Flow, or GitFlow per binding; branch
  naming, Conventional Commits, PR size, releases/hotfixes, agent git safety.
  Binding fe-git-workflow in project-binding or AGENTS.md. Use for branches,
  commits, PRs, releases, rebase, cherry-pick, or team git policy.
---

# FE git workflow

Team SSOT: [project-binding](references/project-binding.md) → consumer `AGENTS.md` / `project-binding.md` ([schema](references/project-binding-schema.md)) via `@fe-kit` [resolve-binding](../fe-kit/references/resolve-binding.md).

**Default for SaaS/admin SPAs:** short-lived branches + PR + trunk always green ([trunk-and-github-flow](references/trunk-and-github-flow.md)). **GitFlow** only when binding says versioned releases / LTS ([gitflow-classic](references/gitflow-classic.md)).

## Principles

1. **Binding wins** — branch names, default branch, commit format, who merges.
2. **Small batches** — one sitting per PR. Align with [verify-matrix](../fe-kit/references/verify-matrix.md).
3. **Trunk releasable** — main (or binding trunk) stays green. No long-lived drift.
4. **Conventional Commits** when binding enables — feeds semver/changelog ([commits-and-messages](references/commits-and-messages.md)).
5. **Agent discipline** — no commit/push/force unless the user asks. Git safety user rules ([agent-git-safety](references/agent-git-safety.md)).

## Choose model (binding)

| Model | When |
| ----- | ---- |
| **Trunk-based / GitHub Flow** | Continuous delivery, one production line |
| **GitFlow** | Scheduled versions, `release/*`, multiple maintained versions |

Detail: [branching-models](references/branching-models.md).

## Read by task

| Situation | Read |
| --------- | ---- |
| Pick or explain team model | [branching-models](references/branching-models.md) |
| Day-to-day feature work | [trunk-and-github-flow](references/trunk-and-github-flow.md) |
| `develop` / `release/*` / hotfix | [gitflow-classic](references/gitflow-classic.md) |
| Branch names | [branch-naming](references/branch-naming.md) |
| Commit / PR title | [commits-and-messages](references/commits-and-messages.md) |
| PR scope, review, merge | [pull-requests](references/pull-requests.md) |
| Version tags, hotfix, backmerge | [releases-and-hotfixes](references/releases-and-hotfixes.md) |
| Agent commit/push/rebase | [agent-git-safety](references/agent-git-safety.md) |

## Workflow (feature)

```
Read binding model → branch from correct base → small commits →
verify-matrix gates → PR → squash/merge per policy → delete branch
```

Team lifecycle ≠ agent permission. Commit, push, PR create, merge, branch delete, history rewrite, tag, deploy: only with explicit user authorization and policy. Unclear target or owner: stop and ask.

## Cross-skill

| Topic | Skill |
| ----- | ----- |
| Split large change | Cursor `split-to-prs` |
| PR / gh | User rules + `gh` when requested |
| Consumer bootstrap | `@fe-kit` [bootstrap-repo](../fe-kit/references/bootstrap-repo.md) |

## Out of scope

Git host admin, runner infra, signed-commit PKI, monorepo tool choice (Nx stays in `@fe-architecture`). Record release-automation owner in binding.

## External SSOT

| Topic | Link |
| ----- | ---- |
| GitFlow (original) | https://nvie.com/posts/a-successful-git-branching-model/ |
| GitHub Flow | https://docs.github.com/get-started/using-github/github-flow |
| Trunk-based | https://trunkbaseddevelopment.com/ |
| Conventional Commits | https://www.conventionalcommits.org/ |
