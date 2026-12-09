# DX FE DevKit

Enterprise React agent kit: architecture, admin UX, tests, i18n, security, performance, forms, errors, flags, and Mantine. Sixteen skills. Hub is `@fe-kit`.

[Kit catalog](plugins/dx-fe-devkit/skills/fe-kit/references/kit-catalog.md)

Paste the prompt below into the **consumer repo** agent (Cursor, Claude Code, or OpenCode). The agent installs the skills. You stay in that repo.

## Install prompt

```text
Install DX FE DevKit v0.6.0 into this repository. Run the commands yourself. Stop and report if a check fails.

Goal
- Project-local copies of all 17 kit skills, pinned by skills-lock.json.
- Agents: OpenCode, Cursor, Claude Code.
- This repo keeps product code. The kit stays a dependency.

Checks
1. Working directory is the consumer repo root (a .git directory, plus the app). If this tree is the dx-fe-devkit plugin repo (plugins/dx-fe-devkit/.cursor-plugin/plugin.json at the plugin path), stop.
2. git is on PATH.
3. Node.js is 22.20.0 or newer. Read `node -p "process.versions.node"`. The skills CLI needs fs.glob from that Node line. An older Node fails with "The requested module 'fs/promises' does not provide an export named 'glob'". Stop and name the installed version. Do not switch Node unless this repo already documents a newer binary.

Install
From the repo root, non-interactive:

npx --yes skills@1.9.1 add tuanpep/dx-fe-devkit@v0.6.0 --skill "*" --agent opencode cursor claude-code --copy --yes

Source pin is tag v0.6.0 (commit e8ee6ddc3a9b0af5ffa1dd9d832b2e9a89ca947e).
If that GitHub name 404s, repeat with tuanpep/dx-devkit@v0.6.0.
If the CLI lists zero skills, repeat the same command with --full-depth added.
Leave any skills this repo already had. This command adds or updates the kit names.

Layout the CLI should write
- OpenCode and Cursor: .agents/skills/<skill-name>/
- Claude Code: .claude/skills/<skill-name>/
Trust the paths the CLI prints when they differ.

Git
- skills-lock.json at the repo root is the pin. Leave it unstaged until I ask for a commit.
- Keep the copied skill trees out of git. Ignore these names when they are not already tracked:
  .agents/skills/fe-*/
  .agents/skills/dx-*/
  .claude/skills/fe-*/
  .claude/skills/dx-*/
- Skip a gitignore line that would hide a skill this repo already tracks.
- Do not copy plugins/dx-fe-devkit by hand. Do not commit the skill trees.

One install path
Cursor marketplace plugin and these project copies publish the same skills. This task uses project copies. Skip the marketplace plugin in this repo.

Repo hints, only when the file already exists or the repo has no AGENTS.md
- Root AGENTS.md: add one line, "DX FE DevKit hub: @fe-kit (pinned in skills-lock.json). Route frontend work through @fe-kit." Keep every existing rule.
- CLAUDE.md: if it does not already import AGENTS.md, add a line `@AGENTS.md`.
- Do not invent project-binding.md. Bindings are filled from this product when someone asks.

Done when
npx --yes skills@1.9.1 list shows all of:
fe-kit, fe-architecture, dx-ui, dx-ui-review, fe-naming, fe-forms, fe-testing, fe-i18n, fe-security, fe-performance, fe-errors, fe-observability, fe-flags, fe-mantine, fe-components, fe-git-workflow, fe-url-state

Reply with the lock ref, the directories written, and any name missing from that list.
Use the kit by naming @fe-kit (OpenCode) or /fe-kit (Cursor, Claude Code).
```

Teammates restore the same pin from a committed `skills-lock.json`:

```sh
npx --yes skills@1.9.1 install --frozen-lockfile --agent opencode cursor claude-code
```

To move the pin, paste the prompt again with the new tag in place of `v0.6.0`.

## Cursor marketplace plugin

Use this when the team wants the full plugin (skills plus Cursor plugin metadata) from the marketplace.

**Plugins & MCPs → Team Marketplaces → Import from Repo.** Cursor reads `.cursor-plugin/marketplace.json` (`pluginRoot: plugins`) and loads `plugins/dx-fe-devkit/.cursor-plugin/plugin.json`.

Refresh the marketplace, then install **dx-fe-devkit** under **Customize → Plugins**.

Pick marketplace **or** the install prompt in a given Cursor workspace. Both publish the same skills.

Plugin layout and docs: [Plugins](https://cursor.com/docs/plugins), [Plugins reference](https://cursor.com/docs/reference/plugins).

```text
.cursor-plugin/marketplace.json
plugins/dx-fe-devkit/
├── .cursor-plugin/plugin.json
├── skills/ · rules/ · commands/ · mcp.json
```

## Local plugin check

From this repo:

```powershell
.\scripts\link-local-plugin.ps1
```

Then **Developer: Reload Window** and enable **dx-fe-devkit** in **Customize → Plugins**.

MIT — [LICENSE](LICENSE)
