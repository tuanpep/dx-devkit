---
name: fe-mantine
description: >-
  Look up Mantine APIs from official LLM docs and the Mantine MCP server. Use
  for @mantine/* props, Styles API, dates, and testing. Pin versions from the
  active repo package.json. Repo dx-ui project-binding wins over generic
  Mantine examples for forms and tables; theme, styling and wrappers follow
  the fe-components binding.
---

# Mantine docs (portable)

## Workflow

1. [resolve-binding](../fe-kit/references/resolve-binding.md) + [Mantine binding fields](../fe-kit/references/repo-binding-template.md#mantine-fe-mantine). Missing product choice: ask. Do not copy the example binding.
2. Read declared `@mantine/*` versions and lockfile/installed versions for the affected workspace. Unknown or inconsistent: say so. Do not upgrade as part of a lookup.
3. Find the API via MCP or the indexed page. Upstream docs may be a newer major: check version-matched docs or installed types before a prop. If unavailable, say what stayed unverified.
4. Use the repo provider, wrappers, form stack, theme. Run binding checks from the [verify matrix](../fe-kit/references/verify-matrix.md). Missing command: report it. Do not invent one.

## Read by task

| Task | Start here |
| ---- | ---------- |
| Component or hook signature | MCP table below, or indexed docs |
| No MCP | Relevant page from `llms.txt`. Do not load the full dump for one API |
| Form, table, theme | Product binding before the primitive |

**Product overrides:** resolved binding + module `AGENTS.md`. [Example](../dx-ui/references/examples/project-binding-compliance-mantine.md) is illustrative. Its paths and choices are not defaults.

## MCP (`@mantine/mcp-server`)

Add to repo or user `.cursor/mcp.json` only when explicitly approved and allowed for the client. Merge. Do not overwrite. This runs a downloaded package — follow repo tool-install policy:

```json
{
  "mcpServers": {
    "mantine": {
      "command": "npx",
      "args": ["-y", "@mantine/mcp-server"]
    }
  }
}
```

| Tool | Use when |
| ---- | -------- |
| `search_docs` | Topic known, page unknown |
| `get_item_props` | Component or hook signature |
| `get_item_doc` | One section or full page |
| `list_items` | Browse by package |
| `get_api` | Resolve hooks/utilities |

## Static LLM docs

- [Official LLM and MCP guide](https://mantine.dev/guides/llms/)
- https://mantine.dev/llms.txt
- https://mantine.dev/llms-full.txt

**Cursor `@Docs`:** add `https://mantine.dev/llms.txt` once per workspace.

## Optional upstream skills

Only if binding allows and user explicitly requested or approved:

```bash
npx skills add https://github.com/mantinedev/skills --skill mantine-form
```

Do not override repo binding (e.g. React Hook Form + controlled fields) without an explicit product decision. Upstream skills: [external-catalog](../fe-kit/references/external-catalog.md).

## Prompt pattern

```text
Mantine <version from package.json>. Follow repo dx-ui project-binding
(forms, tables) and fe-components binding (theme, styling, wrappers).
<task>. Use Mantine MCP as needed.
```

## Cross-skill and out of scope

Admin UX criteria: `@dx-ui`. Forms: `@fe-forms`. Mantine wrappers, theme consumption, Styles API and color scheme: `@fe-components`. Token source, generation and governance: `@dx-tokens`. This skill owns version-matched Mantine API lookup. Major upgrades: `@fe-upgrades` [major-upgrade-playbooks](../fe-upgrades/references/major-upgrade-playbooks.md).
