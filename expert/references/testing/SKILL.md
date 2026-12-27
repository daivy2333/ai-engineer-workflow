---
name: testing
description: Write, review, and debug tests across unit, integration, property-based, and browser/E2E layers. Use for TDD (red-green), choosing test seams, mocking boundaries, property-based tests (Hypothesis, fast-check, proptest, jqwik, Rapid, Echidna/Medusa), Playwright tests (E2E, component, API, GraphQL, visual, accessibility, mobile, auth, CI/CD, flaky tests, network mocking). Triggers on "write tests", "add a test", "TDD", "red-green", "property test", "Playwright", "flaky test", "mock this".
---

# Testing

A good test states one behavior through a public interface. It reads like a specification, survives internal refactors, and fails for a real behavior regression.

## Test design

- **Test behavior, not implementation.** Do not mock internal collaborators, call private methods, assert call counts/order, or verify through side channels (querying the DB directly instead of the public read path). The tell: the test breaks on refactor with unchanged behavior.
- **Use public seams.** A seam is the boundary where behavior is observable. Choose public seams and give each one a one-line note on what it catches and misses.
- **No tautologies.** Expected values must come from an independent source: a known-good literal, worked example, spec, or oracle. Never recompute the expected value the way the code does.
- **No mock drift.** Take mock behavior from a recorded response, the dependency's docs/types, or a contract test. A mock must not accept/return things the real dependency never would.
- **Work in vertical slices.** One test → one minimal implementation → repeat. Do not write all tests up front against imagined behavior.
- **Rules of the loop.** Write the failing test first (red), implement only enough to pass (green), and skip speculative features. Refactoring belongs in review, not inside the red-green loop. Keep tests at those public seams.

If a project lacks a test framework or PBT library, use an existing stack tool or propose the dependency alongside a concrete test rather than adding one speculatively.

## Mocking

Mock at **system boundaries only**: external APIs (payments, email), databases (prefer a test DB when practical), time/randomness, and sometimes the filesystem. Never mock your own classes, modules, or internal collaborators.

Design boundaries for mockability:

- **Inject dependencies.** Pass an external client into the function instead of constructing it inside.
- **Prefer SDK-style interfaces.** Give each external operation its own function (`getUser`, `getOrders`, `createOrder`) instead of one generic fetcher with conditional logic in the mock. Each mock then returns one shape and the test shows which endpoints it exercises.

## Property-based testing

A property asserts a rule over the whole input domain and lets the generator hunt for a counterexample. Use it when the code has an algebraic shape; if no such shape exists, say so and use example tests.

| Property | Formula | Applies to |
|---|---|---|
| Roundtrip | `decode(encode(x)) == x` | serialization, conversion pairs |
| Inverse | `f(g(x)) == x` | encrypt/decrypt, compress/decompress |
| Oracle | `new(x) == reference(x)` | optimization, refactor, reimplementation |
| Idempotence | `f(f(x)) == f(x)` | normalization, formatting, sorting |
| Invariant | holds before and after | any transformation, contract state |
| Easy to verify | `is_sorted(sort(x))` | complex algorithms with cheap checkers |
| Commutativity | `f(a, b) == f(b, a)` | binary and set operations |
| Associativity | `f(f(a,b), c) == f(a, f(b,c))` | combining operations |
| Identity | `f(x, e) == x` | operations with a neutral element |

Strength order, weakest to strongest: `no crash → type preservation → invariant → idempotence → roundtrip/oracle`. Assert the strongest property the code supports.

Two ways a property test asserts nothing:

- **Tautology.** `assert add(a, b) == a + b` restates the implementation. Choose a property that constrains the function without recomputing it. Exception: `f(x) == f(x)` is a real determinism property when `f` is impure (serializers over dicts/sets, hashing, clock reads).
- **Vacuity.** `assume()` filters out nearly every input, or contradictions run zero cases. Push constraints into the strategy so the generator produces valid inputs directly.

If the property shape is buried under I/O, mutation, or concatenation, refactor to expose the pure core before deciding the code is a poor PBT candidate.

| Task | Reference |
|---|---|
| Writing PBT tests, designing strategies | [references/property-based-testing/generating.md](references/property-based-testing/generating.md) |
| Code has no property to assert yet | [references/property-based-testing/refactoring.md](references/property-based-testing/refactoring.md) |
| Reviewing existing property tests | [references/property-based-testing/reviewing.md](references/property-based-testing/reviewing.md) |
| Interpreting a shrunk counterexample | [references/property-based-testing/interpreting-failures.md](references/property-based-testing/interpreting-failures.md) |
| Library choice, Echidna and Medusa | [references/property-based-testing/libraries.md](references/property-based-testing/libraries.md) |

## Playwright and browser tests

Use Playwright for E2E, component, API, GraphQL, visual regression, accessibility, mobile, authentication, multi-user, and network/clock/service-worker scenarios. Load the matching reference before writing or debugging the test.

| Need | References |
|---|---|
| New E2E test | [test-suite-structure.md](references/playwright/core/test-suite-structure.md), [locators.md](references/playwright/core/locators.md), [assertions-waiting.md](references/playwright/core/assertions-waiting.md) |
| Component / API / GraphQL test | [component-testing.md](references/playwright/testing-patterns/component-testing.md), [api-testing.md](references/playwright/testing-patterns/api-testing.md), [graphql-testing.md](references/playwright/testing-patterns/graphql-testing.md) |
| POM, fixtures, data | [page-object-model.md](references/playwright/core/page-object-model.md), [fixtures-hooks.md](references/playwright/core/fixtures-hooks.md), [test-data.md](references/playwright/core/test-data.md), [pom-vs-fixtures.md](references/playwright/architecture/pom-vs-fixtures.md) |
| Auth, multi-user, third party | [authentication.md](references/playwright/advanced/authentication.md), [authentication-flows.md](references/playwright/advanced/authentication-flows.md), [multi-user.md](references/playwright/advanced/multi-user.md), [third-party.md](references/playwright/advanced/third-party.md) |
| Network, clock, WebSockets, service workers | [network-advanced.md](references/playwright/advanced/network-advanced.md), [clock-mocking.md](references/playwright/advanced/clock-mocking.md), [websockets.md](references/playwright/browser-apis/websockets.md), [service-workers.md](references/playwright/browser-apis/service-workers.md) |
| Forms, uploads, drag-drop, a11y, canvas, visual | [forms-validation.md](references/playwright/testing-patterns/forms-validation.md), [file-upload-download.md](references/playwright/testing-patterns/file-upload-download.md), [drag-drop.md](references/playwright/testing-patterns/drag-drop.md), [accessibility.md](references/playwright/testing-patterns/accessibility.md), [canvas-webgl.md](references/playwright/testing-patterns/canvas-webgl.md), [visual-regression.md](references/playwright/testing-patterns/visual-regression.md) |
| Flaky tests, timeouts, console errors | [flaky-tests.md](references/playwright/debugging/flaky-tests.md), [debugging.md](references/playwright/debugging/debugging.md), [console-errors.md](references/playwright/debugging/console-errors.md), [error-testing.md](references/playwright/debugging/error-testing.md) |
| Mobile, responsive, iframes, browser APIs | [mobile-testing.md](references/playwright/advanced/mobile-testing.md), [iframes.md](references/playwright/browser-apis/iframes.md), [browser-apis.md](references/playwright/browser-apis/browser-apis.md) |
| Framework specifics | [react.md](references/playwright/frameworks/react.md), [nextjs.md](references/playwright/frameworks/nextjs.md), [vue.md](references/playwright/frameworks/vue.md), [angular.md](references/playwright/frameworks/angular.md) |
| Config, CI/CD, sharding, reporting | [configuration.md](references/playwright/core/configuration.md), [ci-cd.md](references/playwright/infrastructure-ci-cd/ci-cd.md), [github-actions.md](references/playwright/infrastructure-ci-cd/github-actions.md), [parallel-sharding.md](references/playwright/infrastructure-ci-cd/parallel-sharding.md), [performance.md](references/playwright/infrastructure-ci-cd/performance.md), [test-coverage.md](references/playwright/infrastructure-ci-cd/test-coverage.md), [reporting.md](references/playwright/infrastructure-ci-cd/reporting.md) |
| Tags, annotations, test architecture | [test-tags.md](references/playwright/core/test-tags.md), [annotations.md](references/playwright/core/annotations.md), [test-architecture.md](references/playwright/architecture/test-architecture.md), [when-to-mock.md](references/playwright/architecture/when-to-mock.md) |

Validation loop after writing or changing Playwright tests:

1. Run `npx playwright test --reporter=list`.
2. On failure, read the error and trace (`npx playwright show-trace`), fix locators, waits, or assertions, then rerun.
3. Rerun until all tests pass.
4. For critical tests, run repeatedly (`npx playwright test --repeat-each=5`) to catch flakiness.

## Reviewing tests

For each test ask: would it catch the bug or regression it claims to cover? Expected value independent? Any vacuous `assume()` or tautological assertion? Does it break only for behavior changes? For a proposed regression test, verify the red/green cycle: fail without the fix, pass with it. Answer mutation questions by experiment where cheap (invert a condition the change adds, run the suite, restore).
