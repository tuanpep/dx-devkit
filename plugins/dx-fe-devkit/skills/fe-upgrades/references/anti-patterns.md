# Anti-patterns

| Anti-pattern | Fix |
| ------------ | --- |
| Bumping from memory of the old API | Fetch the official guide for the exact from→to pair at the pinned versions |
| Two majors in one PR (React + router, TS + Vite) | One major per PR ([upgrade-workflow](upgrade-workflow.md#slicing)) |
| Feature work or refactor bundled with a bump | Separate PR. Upgrade diff stays reviewable |
| Skipping the latest minor of the current major | Move there first, fix deprecation warnings, enable future flags |
| Running a codemod and committing unread | Separate commit, run formatter, read the log for skipped cases |
| Deleting or skipping failing tests to go green | Fix the code or the test. Compare pass counts before and after |
| `@ts-ignore` / `any` to silence TS upgrade errors | Fix types. `@ts-expect-error` only with a ticket |
| `--force` / `--legacy-peer-deps` permanently | Upgrade the blocking dependent. Temporary override with a removal ticket |
| `overrides` with no owner or ticket | Register entry: reason, owner, removal ticket, upstream link |
| Hand-editing the lockfile or mixing package managers | Regenerate with the bound manager. CI frozen install |
| Merging a green-CI major with no rollback plan | State the revert path and persisted-state impact in the PR |
| Auto-merging majors from the update bot | Majors manual, separate, slice per workflow |
| Treating widened `requiredVersion` as proof of a safe rollout or rollback | Prove the reachable combinations at runtime, or coordinate deployment and rollback ([monorepo-and-mf](monorepo-and-mf.md)) |
| Assuming one lockfile resolution means one runtime instance | Verify shared version and singleton identity in running host and remotes |
| Ignoring bundle size after the bump | Budget gate (`@fe-performance`) |
| Upgrading on a Friday deploy with no watcher | Schedule with observability watch ([`@fe-observability`](../../fe-observability/SKILL.md)) |
| Leaving the temporary shim, flag, or override after stabilization | Remove it in the follow-up PR |
| Docs for the wrong major (UI lib, router) | Docs must match the **target** major ([stack-profiles](../../fe-kit/references/stack-profiles.md#version-discipline)) |
