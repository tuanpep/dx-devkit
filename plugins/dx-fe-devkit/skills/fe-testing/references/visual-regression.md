# Visual regression

When visual checks are not bound, record the gap using [visual evidence tiers](../../dx-ui-review/references/verification.md#visual-evidence). Use seeded signed-in fixtures; never commit auth state or baseline images containing real user data. Include forced colors when relevant to the change.

Pixel comparison against reviewed baselines. Opt-in: use it when the binding defines a visual command and baseline store. Token system and story contract: `@dx-tokens` [storybook-contract](../../dx-tokens/references/storybook-contract.md).

## When to use

| Use | Why |
| --- | --- |
| Design primitives (button, input, tag, alert, table row) × states × light/dark | Stable inputs, high signal |
| Theme or token changes | Proves only the intended pixels moved ([governance-and-audit](../../dx-tokens/references/governance-and-audit.md)) |
| A few key screens with fixed fixtures (empty, error, a seeded list) | Catches layout regressions integration tests cannot see |

| Skip | Use instead |
| ---- | ----------- |
| Data-heavy or live pages (dashboards, feeds, charts with real data) | Integration + a11y checks. Mask or seed if one screenshot is unavoidable |
| Every page "for coverage" | RTL integration ([test-levels](test-levels.md)) |
| Behavior, copy, permissions | RTL / MSW |
| Contrast proof | Axe or devtools in a real browser ([accessibility-testing](accessibility-testing.md)). A screenshot does not measure contrast |

## Tool options (binding picks one)

| Option | Notes |
| ------ | ----- |
| Playwright `toHaveScreenshot` | Baselines committed next to the spec (`*-snapshots/`). Option names verified in the [API](https://playwright.dev/docs/api/class-pageassertions#page-assertions-to-have-screenshot-1) |
| Storybook visual tests (Chromatic, cloud) | Every story becomes a test. Baselines live in the service ([Storybook docs](https://storybook.js.org/docs/writing-tests/visual-testing)). Sends stories to a third party: check data policy |
| Playwright against Storybook story URLs | Self-hosted. Stories are the stable surface |

## Deterministic rendering

| Source of noise | Control |
| --------------- | ------- |
| Animations, transitions | `animations: 'disabled'` (Playwright default). Also set the app's motion token off in test mode |
| Text caret | `caret: 'hide'` (default) |
| Fonts | Self-host and wait for `document.fonts.ready`. No remote font in tests |
| Data | MSW fixtures or builders with fixed values ([fixtures-and-data-builders](fixtures-and-data-builders.md)) |
| Time and zone | Fixed clock (`page.clock` or fake timers), fixed `TZ` and locale in the test project |
| Random / ids | Seeded faker or constants |
| Dynamic regions (avatars, timestamps, ads) | `mask: [locator]` or `stylePath` CSS that hides them |
| Hover | `page.mouse.move(-1, -1)` before capture unless hover is the state under test |
| Viewport and scale | Fixed `viewport`, `scale: 'css'` (default), same device scale factor |
| Loading | Assert settled UI first (role/text visible), not `waitForTimeout` ([flaky-and-ci](flaky-and-ci.md)) |

## Baselines per OS and browser

Rendering differs by OS, browser, headless mode, and hardware ([Playwright warning](https://playwright.dev/docs/test-snapshots)). File names include the project and platform (`-chromium-linux.png`).

- Generate and compare baselines in **one pinned environment**: the CI container image (pin the Playwright image tag to the package version). Never accept baselines produced on a laptop.
- One browser (Chromium) for visual projects unless the binding requires more. Each browser doubles the baseline count.
- Commit baselines (or store in the bound service). Review changes like code.

## Threshold policy

| Setting | Policy |
| ------- | ------ |
| `threshold` (per-pixel perceived color distance, default 0.2) | Keep default or lower. Lax values hide token-level color shifts |
| `maxDiffPixels` / `maxDiffPixelRatio` | Unset by default. Set a small per-project cap only to absorb anti-aliasing noise, in config, not per test |
| Per-test overrides | Allowed with a comment and ticket. Not a way to silence a failing diff |
| Component vs full-page | Prefer element or story screenshots (smaller, steadier) over `fullPage` |

Token changes need a strict threshold: a darker primary that moves by a few percent must still show up.

## Baseline update and review flow

1. Failure artifacts (expected, actual, diff) are uploaded by CI.
2. The author runs the update command from the binding in the **CI container** (`npx playwright test --update-snapshots` for Playwright), only for the intended specs.
3. The PR shows the changed images. Reviewer checks each against the stated change (token PR: only the affected roles moved).
4. Unexpected diffs are bugs, not updates.
5. Baselines for a token change ship in the same PR as the token change.
6. No bulk "update all" without a recorded reason.

## Flakes

First suspect nondeterminism (data, fonts, animation, clock), then environment drift (image tag changed). Do not widen thresholds or add retries to hide it. Quarantine with ticket and owner per [flaky-and-ci](flaky-and-ci.md); a flaky visual test left on is ignored by everyone within a month.

## Binding

Visual command, baseline store, update command, browser/project, container image, and threshold config go in the [Testing binding](../../fe-kit/references/repo-binding-template.md#testing-fe-testing).
