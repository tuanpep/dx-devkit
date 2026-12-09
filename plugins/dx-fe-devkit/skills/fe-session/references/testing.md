# Testing session behavior

General rules and tool setup: `@fe-testing` ([msw](../../fe-testing/references/msw.md), [test-levels](../../fe-testing/references/test-levels.md), [e2e-scope](../../fe-testing/references/e2e-scope.md), [flaky-and-ci](../../fe-testing/references/flaky-and-ci.md)). This file lists session-specific cases.

## Levels

| Level | Cover |
| ----- | ----- |
| Unit (pure) | Session state machine, retry queue, clock math, scope-key factory, envelope parser |
| Integration (RTL + MSW + fake timers) | Interceptor 401 flow, warning dialog, extend, re-auth surface keeps form, switch resets cache |
| E2E (Playwright) | Two tabs: logout, login, scope change. Real redirect or popup re-auth. Back button after logout |

## Fake timers (idle)

- Use the runner's fake timers (`jest.useFakeTimers()` / `vi.useFakeTimers()`) and a **mockable clock**: the session module takes `now()` as a dependency, so tests advance time without real waits.
- Assert: warning appears at `expiry − warnLead`. Extend resets the deadline. Absolute timeout shows a different message. Activity throttling (many events → one write).
- Advance with `act` and async timer advance. Flush pending promises after each advance.
- Re-sync case: simulate a jump (`setSystemTime`) to mimic a slept tab, assert immediate re-auth with no warning.
- Live region: assert coarse announcements only (e.g. 3 updates over 60 s), not one per second.

## MSW 401 sequences

Handlers that change over time are the core tool:

| Scenario | Handler sequence |
| -------- | ---------------- |
| Refresh succeeds | `GET /api/x` → 401 once, `POST /session/refresh` → 200, `GET /api/x` → 200. Assert exactly one refresh for N concurrent 401s |
| Refresh fails | 401, refresh 401 → re-auth dialog shown, form values intact |
| Re-auth then replay | Server confirms the same user and scope; eligible parked requests replay once |
| Replay still 401 | Assert logout, no loop (request count ≤ 2) |
| Contractually idempotent write | Fixed-resource pin `PUT` → 401; after matching re-auth it replays once without a key |
| Server idempotency key | Replay carries the original key and produces one side effect |
| Unkeyed non-idempotent write | With a pre-side-effect rejection guarantee, assert one replay after silent refresh and none after interactive re-auth. Without the guarantee, assert no replay even after silent refresh |
| Resumable upload | After interactive re-auth, assert zero upload requests until the user selects Resume or Restart |
| Identity or scope mismatch | Return a different `sub` with the same scope, then the same `sub` with a different scope in a separate case; cache, drafts and parked requests are cleared |

Use `server.use(...)` with per-test overrides and `{ once: true }` responses. Count calls with a spy in the handler, not with timers.

## Multi-tab

- **Unit/integration:** `BroadcastChannel` exists in jsdom only in some setups. Inject a channel factory into the module and use an in-memory fake, or two real channel instances with the same name in one test (a message is not delivered to the sender object, so use two objects). Fallback path: dispatch a `StorageEvent` manually.
- **Playwright:** one browser context = one cookie jar, so **two pages in the same context** share the session and channel (tab simulation). A second context = a different user/browser. Cases:
  1. Page A logs out while page B has a dirty draft and a pending login verification. Before verification resolves, assert B's protected content is covered and inert, work is wiped (including a binding-allowed persisted draft), and navigation shows sign-in. Release the stale matching response; assert no restore or replay.
  2. page A switches tenant → page B prompts or resets.
  3. Page A re-auths → hold B's server verification response. Assert B is covered and inert, its dialog remains open if already expired, and no request replays. Return matching identity and scope; assert B uncovers, restores its draft and replays only eligible work. Repeat with matching message IDs but a different server user, then with a different server scope, and with verification failure. On mismatch assert old data, drafts and queue are cleared before any new-scope render; on failure assert B stays covered. In all three negative cases assert zero replay.
- Use web-first assertions (`expect(locator).toBeVisible()`), not sleeps ([flaky-and-ci](../../fe-testing/references/flaky-and-ci.md)).

## Scope switch

- Render with two tenants. Load a list for A, switch to B with MSW returning different rows. Assert no A row ever renders under B (even for one frame, use `findBy` plus a `queryBy` absence check right after the switch).
- Assert `queryClient.getQueryCache().getAll()` has no key with the old scope id.
- Deep link for non-member: generic no-access, no request carrying the foreign scope after the check (spy on handler).

## Back button after logout

Playwright: log in, visit a scoped page, log out, `page.goBack()`. Expect sign-in route, no protected content in DOM.

## Do not

- Do not mock the session module wholesale in feature tests. Provide a test provider with a controllable state ([test-utils-and-providers](../../fe-testing/references/test-utils-and-providers.md)).
- Do not use real tokens or real IdP in CI. Stub the IdP popup/redirect target.
- Do not assert timer internals (`setTimeout` calls). Assert visible behavior.
