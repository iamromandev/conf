---
name: tdd
description: Write a failing test before the code that makes it pass, for new features, bug fixes and behavior changes. Use whenever you're about to write or change production code in a project that has tests.
---

# Test-driven development

Every change to behavior starts with a test that fails for the right reason.

## Cycle
One cycle covers one plan step; without a plan, one review finding or one bug. A test run has a fixed startup cost, so run a step's tests together, not one at a time.
1. **Red**: write all the tests the step needs, then run them once, together. Each new test must fail for the expected reason (a failed assertion), not a typo, import error or missing fixture; fix a wrong-reason failure and run again. A new test that already passes proves nothing: fix it or drop it, and say which in your report. When working outside-in, a higher-level test that spans several steps may stay red while those steps run.
2. **Green**: write the minimum code that makes them pass. Run the same tests once more, plus any other tests for the code you touched, not the full suite.
3. **Refactor**: clean up the code and the tests while everything stays green. If you changed anything, run the same tests again.
4. Repeat for the next step. When the behavior is complete, run lint and typecheck.

## Levels
- Unit tests cover logic, integration tests cover module and IO boundaries with real collaborators where cheap, and end-to-end tests cover user-visible flows.
- Take the level from the plan's test strategy, or pick the lowest level that proves the behavior.
- When the behavior spans layers, work outside-in: write the step's higher-level test and its unit tests together, higher-level first.

## Rules
- While you work, run the narrowest command that covers the change: one test, file or directory, not the project's whole `make test` or CI check. Run a step's tests once to see them fail and once after the code that should make them pass; re-run a passing test only when code it covers has changed since. When the behavior is complete, run only the test files that have not passed since their tests or the code they cover last changed, including a new file that has never passed, and skip this run when there are none; then run the project's lint and typecheck (for a compiled language, the build), and fix what they find. Don't run the full suite; only `land` runs it, when the user asks. The full suite is a test command for the whole repo, app or package with no file, directory or name filter, such as a bare `pytest` or `make test`, or with a filter that covers the whole test tree, such as `pytest tests`, when a narrower one would cover the change; if the project's tests can't be filtered, the whole run is the narrowest command.
- Use the project's existing test framework, layout and naming. Don't add a new framework or dependency without asking.
- Test behavior through the public interface, not implementation details. Mock only at real boundaries (network, clock, filesystem, external services).
- One behavior per test, with a name that says what it checks.
- Test only the behaviors the change needs (the spec's acceptance criteria, or the bug being fixed), not every input variation. Cover edge cases only when they carry real risk, and use a parameterized or table test for several cases of one behavior. Add at most one new test per acceptance criterion (or one for the bug); any test beyond that needs a reason in your report.
- Before writing each test, state in one line the bug it would catch: a realistic mistake in the code that would make it fail. If you can't name one, don't write the test. Tests that only restate the implementation, assert on mocks, or can't fail aren't worth keeping. This applies to each test in a step's batch.
- Before adding a test, look for an existing one that covers the behavior. If one does, extend or update it instead of writing a near-duplicate.
- In the refactor step, also refactor the tests: delete tests that a newer test fully covers, and tests of behavior you removed. Say which ones you deleted and why.
- If you already wrote code without a test, write the test now and prove it can fail: temporarily break or revert the code, watch the test fail, then restore it. That is one extra run for the whole step, not one per test.
- Don't change a test just to make it pass. If the test itself is wrong, fix it and say why.

## When to skip
Throwaway prototypes, pure config, generated code and docs, or a project with no test setup. Say that you skipped it and why; don't invent a test framework.
