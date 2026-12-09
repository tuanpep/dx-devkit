# Major upgrade playbooks

What to check per family, not a copy of vendor guides. Always read the official guide for the exact from→to pair first. Items marked **(guide)** are verified against the linked guide. Others are review prompts, confirm against the guide.

## Order across families

When several are behind, go bottom-up so each step has a stable base:

`Node` → `TypeScript` / build tool → `React` → `router` / `server-state` / `forms` → `UI library` → `test runner`. Binding may override. Never two in one PR.

## React

| Check | Note |
| ----- | ---- |
| Go to latest minor of current major first | 18.3 adds warnings for React 19 removals **(guide)** |
| Removed APIs | `ReactDOM.render`/`hydrate`, `unmountComponentAtNode`, `findDOMNode`, string refs, legacy context, `propTypes`/`defaultProps` on functions, `react-dom/test-utils` (only `act` moves) **(guide)** |
| JSX transform | New transform required **(guide)** |
| Error reporting | Render errors no longer re-thrown. Wire `onUncaughtError` / `onCaughtError` on `createRoot` if prod reporting relied on rethrow **(guide)**. See `@fe-observability` |
| Types | `@types/react` + `@types/react-dom` move with React. Run `types-react-codemod` preset **(guide)** |
| Tests | `react-test-renderer` deprecated, shallow renderer removed **(guide)**. Use Testing Library |
| Libraries | Every dependency using React internals or old peer ranges is a blocker. Check before bump |
| Codemod | `npx codemod@latest react/19/migration-recipe` **(guide)** |

Latest major confirmed: React 19.x ([versions](https://react.dev/versions)). No React 20 listed as of 2026-12.

## Router

| Check | Note |
| ----- | ---- |
| Future flags | Adopt on the current major, one per commit, before bump ([React Router future flags](https://reactrouter.com/upgrading/future)) **(guide)** |
| Update to latest minor of current major first | **(guide)** |
| Mode | Declarative, data, framework: each has its own breaking list. Do not follow another mode's guide |
| Route matching | Ranking or path-syntax changes can pick a different route. Test overlapping patterns |
| Search params / `navigate` | Re-run URL-state tests (`@fe-url-state`) |
| Engines | Next major may raise minimum Node **(guide)** |
| Package split | Check renamed or merged packages in the guide |

## Server state (TanStack Query)

| Check | Note |
| ----- | ---- |
| Signatures | v5: single options-object signature, codemod available **(guide)** |
| Renames | `cacheTime` → `gcTime`, `loading` → `pending`, `isLoading` redefined, `keepPreviousData` → `placeholderData` **(guide)** |
| Removed | `useQuery` `onSuccess/onError/onSettled` callbacks, `remove`, `isDataEqual`, custom `context` **(guide)** |
| Infinite | `initialPageParam` required **(guide)** |
| Peers | Min React 18, min TypeScript 4.7 for v5 **(guide)** |
| Cross-check | Query-key conventions and cache tests in `@fe-architecture` [server-state](../../fe-architecture/references/server-state.md), `@fe-data-sync` |

Worked example: [tanstack-query-v4-to-v5](examples/tanstack-query-v4-to-v5.md). Latest v5 line at 2026-12: 5.108.x (npm). The v5 guide mentions deprecations "removed in v6", no v6 on npm `latest`.

## Forms and validation

Check resolver/adapter package versions and the schema library major (Zod, Yup) together. Coerce/optional/default semantics can change silently. Re-run submit, server-error, and reset tests (`@fe-forms`).

## UI library / design system

| Check | Note |
| ----- | ---- |
| Docs at the pinned major | Context7 or vendor docs for the **target** major (`@fe-mantine`, antd per [stack-profiles](../../fe-kit/references/stack-profiles.md)) |
| Theming | Token / CSS-variable / style-engine changes affect every screen. Visual diff or Storybook review |
| Removed components | Wrap in a local adapter first so the swap touches one file |
| Peer React | UI lib often sets the React ceiling. Check it before planning the React bump |
| Accessibility | Re-run `@dx-ui` a11y checks on overlays, tables, forms |
| i18n / date | Locale and date-library peer changes (`@fe-i18n`) |

## TypeScript

| Check | Note |
| ----- | ---- |
| Release line | TS 7.0 (native port) shipped 2026-07, 7.1 in RC at 2026-12 ([announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)). `npm view typescript version` for the current |
| Tooling support | ESLint typescript-eslint, build plugins, and framework tools must declare support for the target |
| `tsconfig` | Read the release notes for default and deprecated options |
| New errors | Upgrade in its own PR. Fix types, do not blanket `any` or `@ts-ignore`. `@ts-expect-error` with ticket only |
| Dependents | Library `.d.ts` requiring a newer TS than the app ([dependency-policy](dependency-policy.md)) |

## Build tool (Vite, Nx executors, bundler plugins)

| Check | Note |
| ----- | ---- |
| Node + browser target | Minimum Node and default `build.target` change per major |
| Plugins | Each plugin (React, MF, SVG, PWA) needs a release for the target |
| Config shape | Renamed options. Run build **and** dev server **and** test runner (they share config) |
| Output | Compare chunk names, hashes, sourcemap upload, CSP-relevant output. Bundle budget gate |
| Nx | Use `nx migrate`, see [monorepo-and-mf](monorepo-and-mf.md) |

## Test runner and utilities

Runner major (Vitest/Jest) follows the build tool and Node. Check mock APIs, fake timers, ESM handling, coverage provider, jsdom/happy-dom version, Testing Library and MSW peers. Pass count before and after must match. Do not delete failing tests to go green.

## Latest majors confirmed (2026-12-09)

React 19.3 · React Router 8.x · TanStack Query 5.x · TypeScript 7.x · Node LTS: 22, 24, 26 (27 alpha). Source: react.dev/versions, npm registry `latest`, nodejs.org. Re-check with the registry at upgrade time.
