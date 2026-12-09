# Visual regression

Applies **when binding enables** a visual tool ([repo-binding § Testing](../../fe-kit/references/repo-binding-template.md#testing-fe-testing): component workbench, visual regression). No binding → no VRT; report an evidence gap per `@dx-ui-review` [verification § Visual evidence](../../dx-ui-review/references/verification.md#visual-evidence). Commands come from binding — never invented.

Visual diffs catch rendering drift. They do not prove behavior or accessibility; keep RTL/MSW specs and [accessibility-testing](accessibility-testing.md).

## When it pays off

| Worth it | Not worth it |
| -------- | ------------ |
| Shared wrappers (`ui/<role>/`) used across modules | Whole pages backed by live or changing data |
| Theme / token changes (`@fe-components`) | One-off feature screens with no reuse |
| Dark scheme, forced colors, density variants | Content that changes daily (dashboards, feeds) |
| RTL layouts when binding ships RTL locales | Behavior already asserted by integration tests |

Prefer small targets: a story or a component region, not a full scrolling page.

## Playwright `toHaveScreenshot` (when binding tool = Playwright)

```typescript
test('order table — empty state', async ({ page }) => {
  await page.clock.setFixedTime(new Date('2026-01-15T10:00:00Z'));
  await page.goto('/orders?status=none'); // data from MSW / fixtures
  await page.evaluate(() => document.fonts.ready);
  await expect(page.getByRole('region', { name: 'Orders' })).toHaveScreenshot('orders-empty.png', {
    animations: 'disabled',
    mask: [page.getByTestId('last-synced-at')],
  });
});
```

```typescript
// playwright.config.ts — tolerance once, not per test
export default defineConfig({
  expect: { toHaveScreenshot: { maxDiffPixelRatio: 0.01 } },
});
```

Signed-in pages use the binding's `storageState` setup per [e2e-scope](e2e-scope.md) (auth file gitignored; never in baselines).

| Option / flag | Use |
| ------------- | --- |
| `mask: [locator]` | Cover dynamic regions (timestamps, avatars, ids); `maskColor` to change the overlay |
| `animations: 'disabled'` | Stops CSS animations/transitions (already the default; keep explicit) |
| `maxDiffPixelRatio` / `maxDiffPixels` / `threshold` | Tolerance; set once in `expect.toHaveScreenshot` config, not per test |
| `stylePath` | Stylesheet that hides volatile elements during capture |
| `fullPage` | Page assertion only; avoid unless the binding asks — prefer a locator |
| `--update-snapshots` | Rewrites baselines. Run only on intent; reviewer inspects every changed image |

Baselines are per browser + platform (`name-chromium-linux.png`). Font rendering differs across OS, so generate and compare in the **pinned environment** from binding (e.g. the official Playwright Docker image at the bound version). Never commit baselines from a laptop when CI runs Linux.

Color scheme and locale: Playwright `colorScheme` / `locale` emulation, or the app's own toggle. One project or test per shipped scheme / direction, not every combination.

## Storybook as the state matrix

| Piece | Role |
| ----- | ---- |
| Stories | Per wrapper/component, one per state: default, loading, empty, error, disabled, permission-denied, long text. Per-screen review states: [verification § Visual evidence](../../dx-ui-review/references/verification.md#visual-evidence) |
| Decorators | Theme provider + scheme + `dir` from binding; MSW handlers for data |
| Test runner / Chromatic | Optional automated diff on stories when binding names it and its review flow |

Stories double as review evidence (tier B) even without automated diffs.

## Flake controls

In addition to [flaky-and-ci](flaky-and-ci.md) sources:

| Cause | Fix |
| ----- | --- |
| Clock / relative dates | `page.clock.setFixedTime` or fixed fixture dates |
| Web fonts late | Wait for `document.fonts.ready`; self-host fonts in test env |
| Random data | Seeded factories ([fixtures-and-data-builders](fixtures-and-data-builders.md)) |
| Host differences | Pinned container; same image locally and in CI |
| Hover / caret | `page.mouse.move(-1, -1)`; caret hidden by default |

Never raise tolerance to silence a flake; find the nondeterminism.

## Baseline policy

- Binding names who approves baseline changes and where (PR diff, Chromatic review).
- Baseline update commits stay separate from feature logic when practical.
- No screenshots with real user data, tokens or PII — seeded accounts only.

## External SSOT

| Topic | Link |
| ----- | ---- |
| Visual comparisons | [Playwright test-snapshots](https://playwright.dev/docs/test-snapshots) |
| Options | [PageAssertions.toHaveScreenshot](https://playwright.dev/docs/api/class-pageassertions#page-assertions-to-have-screenshot-1), [LocatorAssertions.toHaveScreenshot](https://playwright.dev/docs/api/class-locatorassertions#locator-assertions-to-have-screenshot-1) |
| Clock | [Playwright clock](https://playwright.dev/docs/clock) |
