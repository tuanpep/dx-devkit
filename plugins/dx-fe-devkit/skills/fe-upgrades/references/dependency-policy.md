# Dependency policy

Defaults. Binding may tighten.

## Lockfile

| Rule | Detail |
| ---- | ------ |
| One package manager | Declared in binding (`packageManager` field). One lockfile at the root |
| Committed | Lockfile changes ship with the `package.json` change |
| Frozen in CI | `npm ci`, `pnpm install --frozen-lockfile`, or `yarn install --immutable`. CI fails on drift ([pnpm settings](https://pnpm.io/settings)) |
| No hand edits | Regenerate with the package manager. Review the lockfile diff for unexpected major or new-registry entries |

## Pin vs range

| Dependency | Policy |
| ---------- | ------ |
| Apps (deployed SPAs) | Lockfile pins the tree. `package.json` ranges `^` OK, or exact for core libs listed in binding |
| Framework core (React, router, Query, UI lib, TypeScript, build tool) | Exact or tilde, bumped deliberately. React's own guide installs with `--save-exact` ([guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide)) |
| Published libraries | Wide `peerDependencies` ranges, tested against the min and max supported |
| Tooling plugins | Same range as the core they extend |

## Update bot

Tool is a binding choice (Renovate or Dependabot). Rules:

| Rule | Why |
| ---- | --- |
| Group patch + minor per ecosystem (one weekly PR) | Fewer PRs, CI runs once |
| Majors always separate, never auto-merged | Follow [upgrade-workflow](upgrade-workflow.md) |
| Group coupled packages (`react` + `react-dom` + `@types/*`, `@nx/*`, `@tanstack/*`) | They must move together |
| Auto-merge only patch/minor of dev tooling with green CI | Binding opt-in |
| Security updates bypass the schedule | Triage within the binding SLA |

Docs: Renovate [`groupName`](https://docs.renovatebot.com/configuration-options/#groupname) and `separateMajorMinor`. Dependabot [`groups` + `update-types`](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/dependabot-options-reference) (`version-update:semver-minor|patch|major`).

## Overrides

`overrides` (npm), `resolutions` (yarn), `pnpm.overrides` replace a transitive version ([npm docs](https://docs.npmjs.com/cli/v11/configuring-npm/package-json)). They are root-only.

| Rule | Detail |
| ---- | ------ |
| Allowed for | Security fix not yet released upstream, a proven duplicate singleton, a blocked peer |
| Required | Comment or adjacent note: reason, owner, removal ticket, upstream issue link |
| Review | Binding cadence (each minor release) re-checks every override. Remove when upstream catches up |
| Never | Override to silence a peer warning you have not understood |

## Peer dependency conflicts

1. Read the warning: which package wants which range.
2. Upgrade or replace the blocking dependent first. Check its changelog for a compatible release.
3. No compatible release: ADR for fork, replace, or pin ([decision-records](../../fe-architecture/references/decision-records.md)). Temporary override only with a ticket.
4. Do not use `--force` / `--legacy-peer-deps` as a permanent setting.

## Deprecated and unmaintained packages

Treat npm `deprecated` messages as inventory items. Replacement choice is an ADR if it adds a new dependency. Track abandoned packages (no release in 12+ months, archived repo) in the binding risk list.

## Supply chain

| Check | Detail |
| ----- | ------ |
| New dependency | ADR or PR note: purpose, size, license, maintainers, alternatives |
| License | Allowed list in binding. CI check via the bound tool |
| Audit | `npm audit` / `pnpm audit` or bot alerts in CI, thresholds in binding |
| Install scripts | Review packages with `postinstall`. Prefer an allowlist where the package manager supports it |
| Federated remotes | Same trust tier as shell code. See `@fe-security` [third-party-and-embeds](../../fe-security/references/third-party-and-embeds.md) |

## Node and engines

| Rule | Detail |
| ---- | ------ |
| Use Active or Maintenance LTS only | [Node release schedule](https://nodejs.org/en/about/previous-releases): production apps use LTS. As of 2026-12 v22, v24, v26 are LTS, v25 is EOL |
| Declare it | `engines.node`, `.nvmrc`/`.node-version`, CI matrix and build image agree |
| Plan ahead | Libraries announce minimum Node. React Router v9 plans to require Node 24+ ([future changes](https://reactrouter.com/upgrading/future)) |
| Node bump is its own PR | Same one-change rule as a library major |
