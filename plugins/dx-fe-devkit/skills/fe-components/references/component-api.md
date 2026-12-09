# Component API (Mantine wrappers)

Prop design for shared app components built on Mantine v7–v9. Placement of files: `@fe-architecture` [module-ui-component-packages](../../fe-architecture/references/module-ui-component-packages.md). Names: `@fe-naming` [hooks-and-components](../../fe-naming/references/hooks-and-components.md).

## Wrap or not

| Situation | Choice |
| --------- | ------ |
| Plain Mantine use, no product decision | Import from `@mantine/*` in the feature. No wrapper |
| Product decision repeated in ≥ 2 features (label, icon, permission, format) | Thin domain wrapper, e.g. `StatusBadge`, `PermissionButton` |
| Same visual default everywhere | `Component.extend` in the theme ([styling](styling.md)), not a wrapper |
| New multi-part primitive (trigger + panel + state) | Component package per `@fe-architecture` |

## Props design

| Rule | Detail |
| ---- | ------ |
| **Variants as unions** | `variant: 'primary' \| 'secondary' \| 'danger'`, `size: 'sm' \| 'md'`. Not `primary`, `danger`, `small` booleans that can conflict |
| **Domain names** | `status: OrderStatus`, not `color: 'red'`. The wrapper maps domain → token |
| **Booleans for real toggles only** | `loading`, `disabled`, `withBorder`. One meaning each |
| **Extend, then narrow** | `type Props = Omit<ButtonProps, 'color' \| 'variant'> & { tone: Tone }`. Omit what the wrapper decides |
| **Rest pass-through** | Spread remaining props onto the Mantine root so `className`, `style`, `classNames`, `styles`, `mod`, `data-*`, `aria-*` keep working |
| **No full mirror** | Do not re-declare every Mantine prop. Expose what callers need; rest goes through `...others` |
| **Stable callbacks** | `onChange(value)` with the domain value, not the raw event, when the wrapper owns parsing |

## Controlled and uncontrolled

Support both only when callers need both. Use `useUncontrolled` from `@mantine/hooks` (verify signature via `@fe-mantine`):

```tsx
const [value, setValue] = useUncontrolled({
  value: props.value,
  defaultValue: props.defaultValue,
  finalValue: null,
  onChange: props.onChange,
});
```

| Avoid | Do instead |
| ----- | ---------- |
| Copying `props.value` into `useState` and syncing with `useEffect` | `useUncontrolled` or fully controlled |
| Both `value` and `defaultValue` honoured at once | Controlled wins; document it |
| Form libraries poking internal state | Field bridge per `@fe-forms` binding |

## Refs and polymorphism

| Case | Pattern |
| ---- | ------- |
| App wrapper over one Mantine element | Forward the ref to the root. React 19: `ref` as a prop; earlier: `forwardRef` |
| Caller needs a different element (`a`, router `Link`) | Pass Mantine's `component` prop through rest props; keep the wrapper non-polymorphic in its own types when possible |
| Generic component breaks TS with `component` (e.g. Next `Link`, typed router links) | `renderRoot={(props) => <Link {...props} href={…} />}` per Mantine polymorphic guide. Verify via `@fe-mantine` |
| Shared library component that must behave like Mantine (Styles API, theme `extend`, polymorphic types) | Mantine `factory` / `polymorphicFactory` + `useProps` + `useStyles`. Version-sensitive: verify via `@fe-mantine`. Not for ordinary app wrappers |

Simple typed props beat generic polymorphic types in app code: fewer type errors, clearer intent.

## Composition vs config props

| Prefer composition (children, compound) | Prefer config props |
| --------------------------------------- | ------------------- |
| Callers arrange varied content (toolbar, card body) | Fixed structure, few variations |
| Layout differs per screen | Data-driven lists (`items`, `columns`) |
| Mantine already compounds it (`Menu.Item`, `Tabs.Tab`) — keep its shape | Behaviour (sorting, permissions) the wrapper must own |

Slots: named props (`actions`, `footer`, `leftSection`) per `@fe-naming`. Match Mantine slot names (`leftSection`, `rightSection`) when wrapping Mantine.

## Accessibility obligations of wrappers

| Obligation | Detail |
| ---------- | ------ |
| Accessible name | Icon-only wrappers require `aria-label` (or `label` mapped to it) in the type, not optional |
| Pass-through | `aria-*`, `id`, `role` overrides and `data-*` reach the focusable element, not an outer `div` |
| Inputs | Keep `label`, `description`, `error`, `required` wiring of Mantine inputs; do not replace with a sibling `<span>` |
| Focus | Do not remove Mantine focus styles; see [color-scheme-and-contrast](color-scheme-and-contrast.md) |
| Status | Color plus text or icon; criteria in `@dx-ui` [accessibility-wcag](../../dx-ui/references/accessibility-wcag.md) |

## Anti-patterns

| Avoid | Do instead |
| ----- | ---------- |
| `MyButton` that only renames `Button` | Use `Button`; defaults in `Button.extend` |
| Barrel re-exporting `@mantine/core` | Direct imports |
| Wrapper swallowing `classNames` / `styles` | Spread rest; merge, do not replace |
| `isPrimary` + `isDanger` + `isGhost` | `variant` union |
| `color` prop typed `string` in a domain component | Domain enum mapped to tokens |
| `polymorphicFactory` for a one-screen wrapper | Plain typed props + `component` pass-through |
