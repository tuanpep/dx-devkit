# DX FE DevKit

An enterprise React agent kit for architecture, admin UX, tests, i18n, security, performance, forms, and Mantine. Install the portable Agent Skills in your project, or use the Cursor marketplace for the full plugin.

**Hub:** `@fe-kit` · [kit catalog](plugins/dx-fe-devkit/skills/fe-kit/references/kit-catalog.md)

## Layout

```text
.cursor-plugin/marketplace.json
plugins/dx-fe-devkit/
├── .cursor-plugin/plugin.json
├── skills/ · rules/ · commands/ · mcp.json
```

Official refs: [Plugins](https://cursor.com/docs/plugins), [Plugins reference](https://cursor.com/docs/reference/plugins).

## Install project skills (OpenCode, Cursor, Claude Code)

From the consumer repository root, with Git and Node.js 22.20+:

```sh
npx --yes skills@1.9.1 add tuanpep/dx-fe-devkit --skill "*" --agent opencode cursor claude-code --copy --yes
```

For a reproducible setup, append `@<full-commit-sha>` to `tuanpep/dx-fe-devkit` and commit the generated `skills-lock.json` in the consumer repository. Keep the installed copies out of Git. Teammates can restore the same revision with:

```sh
npx --yes skills@1.9.1 install --frozen-lockfile --agent opencode cursor claude-code
```

OpenCode and Cursor discover project skills in `.agents/skills/`; Claude Code uses `.claude/skills/`. The [skills CLI agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) covers other clients. Start with `@fe-kit` in OpenCode or `/fe-kit` in Cursor and Claude Code. For a product module, follow the consumer repository's root and module `AGENTS.md` and its project bindings. If Claude Code doesn't load `AGENTS.md` directly, import it from a project `CLAUDE.md` with `@AGENTS.md`.

This installs skills and their references only, not plugin MCP configuration or Cursor-specific components. Configure MCP separately in the consumer project if needed. Use either project skills or the marketplace plugin in Cursor to avoid duplicate skills.

## Install the full plugin in Cursor

Dashboard **Plugins & MCPs → Team Marketplaces → Import from Repo** (or install from marketplace). Cursor resolves `source: dx-fe-devkit` with `pluginRoot: plugins` to `plugins/dx-fe-devkit/.cursor-plugin/plugin.json`.

After import, **Refresh** the marketplace if needed, then install **dx-fe-devkit** in **Customize → Plugins**.

## Local (dev / verify)

```powershell
.\scripts\link-local-plugin.ps1
```

Then **Developer: Reload Window** → enable **dx-fe-devkit** in **Customize → Plugins**.

MIT — [LICENSE](LICENSE)
