# Worked example: fix button and link contrast separately

Illustrative repo: Ant Design v5 tokens, `yarn tokens:generate` writes `ui/theme/generated/antdTokens.ts` and `ui/theme/generated/tokens.css`. Replace paths and commands with the binding's. Measure the actual rendered pairs; sample values are not approval evidence.

## Problem

White text on the default blue button fill (`#1677FF`) and blue link text at the same value on white both measure 4.10:1 and fail 1.4.3. See [Ant default traps](../../../dx-ui/references/color-and-contrast.md#ant-default-traps). These are separate roles: Ant v5's default `colorLink` inherits from `colorInfo`, not `colorPrimary` ([Ant v5 FAQ](https://github.com/ant-design/ant-design/blob/5.29.3/docs/react/faq.en-US.md#what-is-the-relationship-between-colorprimary-and-colorinfo-and-colorlink-in-v5)). Fix both in the bound token source, not with inline styles.

## Steps

| Step | Action | Result |
| ---- | ------ | ------ |
| 1 Classify | Value changes to button-fill and link-text roles ([governance-and-audit](../governance-and-audit.md)) | Needs design owner + FE reviewer |
| 2 Edit button fill | In `tokens/source.json`, darken the primary fill via `colorPrimary` (try `#0958D9`) and check the actual button hover and active fills | White button label must reach 4.5:1 on each fill |
| 3 Edit link text | In the same source, adjust the link role (`colorLink`) separately. Check its rendered hover and active colors; adjust any failing button or link state in the source using the bound theme's overrides | Link text must reach 4.5:1 on its actual background in each state |
| 4 Regenerate | `yarn tokens:generate` | `antdTokens.ts` + `tokens.css` updated. Commit with the source |
| 5 Drift gate | CI: regenerate, `git diff --exit-code` | Clean |
| 6 Lint | `yarn lint` (no raw hex in `features/**`) | Clean outside the token source and generated output |
| 7 Re-measure pairs | Playwright + axe or devtools, real browser, light and dark | Table below |
| 8 Visual baselines | Run the visual project on stories and key screens ([visual-regression](../../../fe-testing/references/visual-regression.md)) | Review button and link changes and any other role affected by the shared values |
| 9 Review | Reviewer inspects each changed baseline image, approves with `--update-snapshots` committed in the same PR | Baselines updated |
| 10 Changelog | PR description: old and new button/link tokens, reason (1.4.3), pair table | Patch bump (same roles) |

## Pair record

| Rendered foreground | Rendered background | State | Light ratio | Dark ratio | Minimum |
| ------------------- | ------------------- | ----- | ----------- | ---------- | ------- |
| Primary button label | Button fill | default | measure | measure | 4.5:1 |
| Primary button label | Button fill | hover | measure | measure | 4.5:1 |
| Primary button label | Button fill | active (pressed) | measure | measure | 4.5:1 |
| Link text | Actual link surface | default | measure | measure | 4.5:1 |
| Link text | Actual link surface | hover | measure | measure | 4.5:1 |
| Link text | Actual link surface | active (pressed) | measure | measure | 4.5:1 |
| Focus ring | Adjacent colors | focus-visible | measure | measure | 3:1 |
| Selected nav text | Selected nav fill | selected | measure | measure | 4.5:1 |

Fill every `measure` cell before approving. A failing row sends the change back to step 2 or 3.

## What must not change

Components keep `type="primary"`; features gain no new props or tokens. If a feature file changed in this PR, the fix is in the wrong layer.

## Binding entry

Record in the project binding once: button and link adjustments, any state overrides, measured pairs location, and date ([project-binding-schema](../project-binding-schema.md)).
