# Anti-patterns

| Avoid | Instead |
| ----- | ------- |
| Fixing contrast with a hex in the failing component | Change the seed or semantic token once, regenerate ([token-layers](token-layers.md)) |
| Raw hex or off-grid px in `features/**` | Semantic token or T0/T1/T2 ([governance-and-audit](governance-and-audit.md)) |
| Editing the generated file | Edit the source, rerun the generate command ([pipeline-and-source](pipeline-and-source.md)) |
| Two sources for one token (design export and a hand-edited theme) | One bound source, the other generated from it |
| Features importing primitives (`blue-6`) | Semantic or component tokens only |
| Token named by value (`gray65`, `lightBlue`) | Name by role |
| Component token added first | Semantic token first. Component token only after it fails twice |
| Hand-written dark hex | Algorithm or a paired, measured semantic set |
| Brand color accepted without measuring | Full contrast record per brand |
| Light-theme ratios reused for dark | Re-measure every pair |
| Changing a token inside a feature PR | Separate token PR or commit with its own approval |
| Renaming or repurposing a token in place | Deprecate with alias, window, then major bump |
| Hover/pressed hard-coded beside a changed base | Derive, or pin once in source with a comment |
| `lint-disable` for color with no entry | Recorded exception: path, reason, owner |
| Storybook with its own copy of the theme | Same generated tokens and provider |
| Storybook or addons imported from `src/` | Separate build, never in the app bundle |
| Stories without hover/focus/disabled/error/dark | One story per state and theme ([storybook-contract](storybook-contract.md)) |
| Visual baselines regenerated blindly to "fix CI" | Review each image, approve in the PR ([visual-regression](../../fe-testing/references/visual-regression.md)) |
| Contrast "verified" by eye or in jsdom | Real browser, pairs recorded |
| Tokens defined only in a design tool, never in the repo | Export to the repo source via reviewed PR |
