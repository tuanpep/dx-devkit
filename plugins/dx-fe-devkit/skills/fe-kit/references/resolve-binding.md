# Resolve binding

| Step | Location |
| ---- | -------- |
| 1 | Repo `AGENTS.md` |
| 2 | `.cursor/skills/project-binding.md` (monolith) **if present** — read only relevant sections from [repo-binding-template](repo-binding-template.md) |
| 3 | Otherwise, `.cursor/skills/<owning-skill>/references/project-binding.md` for each relevant section. Mantine concerns split by owner: theme / provider / tokens / wrappers → `fe-components`; Mantine version, forms stack, upstream skills → `fe-mantine`; table / form / dialog UX mapping → `dx-ui` |
| 4 | Module `AGENTS.md` — wins for that product |

Monolith vs split: use one style per repo, not both duplicated.

If both exist, use the monolith and report conflicting split facts. If a required fact is missing, inspect the consumer repo for direct evidence and report what remains unbound; do not promote a plugin example to product policy.

Kit patterns stay in the plugin; **paths, commands, and component names** stay in git only.
