# Agent git safety

Aligns with Cursor user **git safety** rules. Agents are not release managers by default.

## Never without explicit user request

- `git commit`, `git push`, `git push --force`
- `git reset --hard`, `git rebase -i`
- `git config` changes
- Merge to protected default branch
- `--no-verify` / skip hooks
- Create or close a PR, merge, delete a branch, create or move a tag, or deploy
- Rebase, cherry-pick, or otherwise rewrite shared history; preserve others' work and ask before resolving uncertain conflicts

## When user asks to commit

1. `git status`, `git diff` (staged + unstaged), `git log -1` for style.
2. No secrets in diff ([fe-security](../../fe-security/references/secrets-and-config.md)).
3. Message per [commits-and-messages](commits-and-messages.md) + repo history.
4. If a pre-commit or commit-msg hook fails, Git aborts without creating a commit. Inspect the failure and resulting working tree and index; fix only authorized changes, recheck the staged diff, then retry the requested commit without bypassing hooks. Do not amend an earlier commit to recover from a failed attempt. If the outcome is unclear, inspect `git status` and `git log -1` before acting.

## When user asks for PR

- Use `gh` per user **creating-pull-requests** rule.
- PR creation does not itself authorize a push; ask before publishing if push was not explicitly requested.

## Rebase / conflict

- Prefer user resolves hard conflicts on protected workflows.
- Explain conflict files; suggest `git status` outcome.

## Reading git state

- OK to run read-only: `status`, `diff`, `log`, `branch -vv` for architecture/tasks.

## CI artifacts

- Do not commit `playwright/.auth`, coverage noise, or local-only paths — binding `.gitignore`.
