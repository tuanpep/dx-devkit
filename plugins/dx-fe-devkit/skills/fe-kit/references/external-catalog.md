# External catalog (cherry-pick)

Prefer **user-level** install for generic skills; keep **product bindings** in git. Binding and `@fe-*` / `@dx-ui` win on conflict.

| Source | Use | Avoid |
| ------ | --- | ----- |
| [Cursor Agent Skills](https://cursor.com/docs/skills) | Layout, progressive references | Replacing your bindings |
| [Agent Skills specification](https://agentskills.io/specification) | Discovery metadata and progressive disclosure | Loading the whole reference tree for a single task |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) — `vercel-react-best-practices` | Waterfalls, bundle, re-render rules | Next/server-only advice that contradicts SPA binding |
| Same repo — `vercel-composition-patterns` | Compound components, boolean-prop cleanup | Replacing module UI package rules in `fe-architecture` |
| Same repo — `web-design-guidelines` | Extra a11y/UX audit checklist | Replacing `@dx-ui` / `@dx-ui-review` scorecard for admin ops |
| [react-doctor](https://www.react.doctor) | Quality loop on changed UI | Architecture opinions |
| [PatternsDev/skills](https://github.com/patternsdev/skills) | Hook / compound / presentational patterns | Whole-repo install |
| [PyModel/react-frontend-skills](https://github.com/pymodel/react-frontend-skills) | TanStack Query, testing slices | Next 16 / Tailwind 4 defaults on Mantine admin repos |
| [mantinedev/skills](https://github.com/mantinedev/skills) | Mantine combobox/form recipes | Overrides repo dx-ui / forms binding |
| Cal.com / Bulletproof React / FSD / TkDodo | Cited in `fe-architecture/references/external-standards-sources.md` | Literal folder copy without binding |

Install CLI (examples for explicitly authorized installs; do not run to resolve an ordinary task):

```bash
npx skills add vercel-labs/agent-skills --skill vercel-react-best-practices -a cursor -y
npx skills add vercel-labs/agent-skills --skill vercel-composition-patterns -a cursor -y
npx skills add PatternsDev/skills --skill hooks-pattern -a cursor -y
npx skills add https://github.com/mantinedev/skills --skill mantine-form -a cursor -y
```
