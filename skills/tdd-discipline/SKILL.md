---
name: tdd-discipline
description: Enforces test-driven development with Red-Green-Refactor cycle. Use when writing new code, implementing features, fixing bugs, or when tests are mentioned. Ensures tests are written before implementation.
allowed-tools: Read, Write, Edit, Bash(npm test*), Bash(npm run test*), Bash(npx vitest*), Bash(pytest*), Bash(jest*), Bash(cargo test*), Bash(cargo check*), Bash(cargo clippy*), Bash(go test*), Bash(go vet*), Bash(go build*), Bash(dotnet test*), Bash(dotnet build*), Bash(mvn test*), Bash(mvn compile*), Bash(gradle test*), Bash(gradle build*), Bash(./gradlew *), Bash(swift build*), Bash(swift test*), Bash(xcodebuild *), Bash(make test*), Bash(make check*)
---

# TDD Discipline

Write the test before the code it checks. A test written first defines the behavior and proves it was missing; a test written after tends to confirm whatever the code already does.

The goal is clear, maintainable code that solves the whole problem, edge cases included. Small steps are how you get there, not a reason to stop early.

## The Cycle

List the behaviors the change needs, then take them one at a time:

```
RED → GREEN → REFACTOR → (next behavior)
```

Work in small steps because each one teaches you something about the design. Writing every test up front means guessing that design, and it tends to produce tests for cases that turn out not to matter. Add cases to the list as you find them.

`/deliver:tests` is the exception: it writes the tests for the whole change and stops, so a person can review them before any code exists. Follow its order when you are running it.

## Phase 1: RED (Write a Failing Test)

- Write a test for the next behavior, at the lowest level that can prove it
- Use the Arrange-Act-Assert (AAA) pattern
- Run it and confirm it fails because the behavior is missing. An import error, a typo or broken setup is not a red: fix that and run it again
- If the code under test doesn't exist yet, add an empty stub so the test reaches its assertion. If the command you are running forbids stubs, say that the test fails only because the code is missing
- If it passes straight away, either the behavior already exists or the test can't detect it. Break the code briefly to see the test fail, then restore it

**AAA pattern**, the same in any language:

```typescript
// Arrange
const user = createTestUser({ role: 'admin' });
const request = mockRequest({ userId: user.id });

// Act
const result = await authService.validateAccess(request);

// Assert
expect(result.allowed).toBe(true);
```

- Separate the sections with blank lines
- One action per test
- Specific assertions (not just "not null")
- No conditional logic in tests

## Phase 2: GREEN (Minimal Implementation)

- Write the least code that passes the test. That limits this step, not the finished change: the cases still on the list get their own steps
- Change the implementation, not the test: a test edited until it passes no longer checks the requirement
- If a test itself looks wrong, stop and flag it rather than editing it
- Focus on green, not perfect

## Phase 3: REFACTOR (Clean Up)

- Improve the code while the tests stay green; a refactor changes structure, not behavior
- If a test fails, first assume the refactor broke something: revert and take a smaller step
- If the behavior is unchanged and the test fails only because it depends on how the code is arranged, the test is too tied to the structure. Flag it, and with agreement rewrite it to check behavior as a separate change

## When to Stop

The change is done when the problem is solved completely: every behavior, edge case and failure on the list is handled, and each has a test that would fail without it. Before stopping, look for cases the list missed, such as empty, invalid and boundary inputs, and a dependency that fails.

This limits duplicate tests, never the cases the code handles. Before adding another test, name the bug it would catch that no existing test would. If there isn't one, leave it out: every test has to be run and maintained from then on.

## When Test-First Does Not Apply

- **Spikes:** explore without tests, then throw the code away or rebuild it test-first
- **Visual layout and styling:** check these by looking at the result
- **Configuration values:** a test that repeats the value proves nothing. Logic that reads configuration is still test-first

Bug fixes are not an exception. Start with a test that reproduces the bug.

## Anti-Patterns to Catch

| Pattern | Response |
|---------|----------|
| Writing implementation first | Stop and write the test first |
| Modifying a test to make it pass | Stop and fix the implementation instead |
| Skipping the red phase | Stop, run the test, and confirm it fails |
| Failing for the wrong reason | Fix the test's setup until it fails on the missing behavior |
| Complex test setup | Simplify. Hard setup often means the code under test does too much |

## Output Format

For each behavior, or each batch when a command writes the tests together, report:

```
RED:      [test name] failed: [failure reason] (exit [code])
GREEN:    [what was implemented]; [N] passed (exit [code])
REFACTOR: [cleanup, or none]; [N] passed (exit [code])
```
