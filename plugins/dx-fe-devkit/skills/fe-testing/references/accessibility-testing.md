# Accessibility testing

Design rules: `@dx-ui`. Automated checks supplement - do not replace - manual keyboard review.

Widget ARIA/keyboard contracts and the manual screen-reader script: `@dx-ui` [wcag-22-and-aria-patterns](../../dx-ui/references/wcag-22-and-aria-patterns.md), [screen-reader-script](../../dx-ui/references/screen-reader-script.md). Contrast needs a real browser, not jsdom ([color-and-contrast](../../dx-ui/references/color-and-contrast.md)).

## jest-axe (when binding `jest-axe: yes`)

```typescript
import { axe, toHaveNoViolations } from 'jest-axe';

expect.extend(toHaveNoViolations);

test('order list has no a11y violations', async () => {
  const { container } = await render(<OrderListPage />, { route: '/orders' });
  await screen.findByRole('table');
  expect(await axe(container)).toHaveNoViolations();
});
```

| Scope | Guidance |
| ----- | -------- |
| Page integration | Run after primary content loaded |
| Modal | `axe` on `document.body` or dialog node after open |
| Known third-party violations | Document in binding allowlist — narrow scope |

Fix **critical** violations before merge when binding gates on axe.

## RTL as a11y practice

- Prefer role queries — tests fail when accessible name missing.
- `getByRole('button', { name })` encodes label contract.

## Keyboard smoke (integration)

- Tab to primary action; Enter activates.
- Table: binding documents focus target for scroll region ([data-tables-density](../../dx-ui/references/data-tables-density.md)).

## Live regions (status messages)

Assert the announced text, not the toast styling. Region must be mounted before the action ([accessibility-wcag](../../dx-ui/references/accessibility-wcag.md) § Status messages).

```typescript
await user.click(screen.getByRole('button', { name: 'Save' }));
expect(await screen.findByRole('status')).toHaveTextContent('Order saved');
// blocking failure → role="alert"
expect(await screen.findByRole('alert')).toHaveTextContent(/could not save/i);
```

## Roving-tabindex widgets (tabs, toolbar, tree)

```typescript
await user.tab();
expect(screen.getByRole('tab', { name: 'Details' })).toHaveFocus();
await user.keyboard('{ArrowRight}');
expect(screen.getByRole('tab', { name: 'History' })).toHaveFocus();
await user.keyboard('{End}');
await user.tab(); // leaves the tablist — one Tab stop only
expect(screen.getByRole('tabpanel')).toContainElement(document.activeElement as HTMLElement);
```

Combobox (`aria-activedescendant`): assert focus stays on the input and `aria-activedescendant` points at the expected option.

## Focus return after dialog

```typescript
const trigger = screen.getByRole('button', { name: 'Edit order' });
await user.click(trigger);
expect(await screen.findByRole('dialog')).toBeInTheDocument();
await user.keyboard('{Escape}');
expect(screen.queryByRole('dialog')).not.toBeInTheDocument();
expect(trigger).toHaveFocus();
```

## E2E a11y (when binding enables `@axe-core/playwright`)

```typescript
const results = await new AxeBuilder({ page })
  .withTags(['wcag2a', 'wcag2aa', 'wcag21aa', 'wcag22aa'])
  .analyze();
expect(results.violations).toEqual([]);
```

Smoke suite only — one scan per key route/state, not every test. axe covers a subset of 2.2 (e.g. target size); focus-not-obscured and drag alternatives stay manual.

## Out of scope

Full VPAT / manual audit — coordinate with accessibility team; skill covers dev test hooks only.