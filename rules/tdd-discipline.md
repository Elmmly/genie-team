# TDD Discipline

This project uses test-driven development for code changes. The `tdd-discipline` skill has
the full cycle and says when to stop adding tests.

## Red-Green-Refactor Cycle

Take one behavior at a time. Only `/deliver:tests` writes the tests as a batch, for review:

1. **Red**: write a test for the behavior and see it fail because the behavior is missing,
   not because of an import error or typo
2. **Green**: write the minimal implementation that makes it pass
3. **Refactor**: improve the code while the tests stay green

The finished change solves the whole problem, edge cases included, in clear, maintainable
code. Small steps and fewer duplicate tests are no reason to leave a case unhandled.

Spikes, visual layout and configuration values don't need a test first. Spike code is
thrown away or rebuilt test-first. A bug fix starts with a test that reproduces the bug.

## Test Structure (AAA Pattern)

Structure each test as Arrange-Act-Assert, with a blank line between the sections, so a
reader can see the setup, the single action and the expected outcome at a glance.

```typescript
// Arrange
const user = createTestUser({ role: 'admin' });
const request = mockRequest({ userId: user.id });

// Act
const result = await authService.validateAccess(request);

// Assert
expect(result.allowed).toBe(true);
expect(result.role).toBe('admin');
```

## Constraints

- Write the tests before the implementation. A test written first proves the behavior
  was missing; one written afterwards only confirms what the code already does.
- Don't modify a test to make it pass; fix the implementation. A test edited until it
  passes no longer checks the requirement. If a test itself looks wrong, stop and flag it
  rather than editing it.
- Test one behavior per test (related assertions are fine), so a failure points at one cause.
- Keep conditional logic (if/else) out of tests; a branch in a test can hide the case
  that never runs.

## Mock Boundary Awareness

Unit tests against mocks prove the logic, not the integration. For work that uses
interfaces (stores, queues, external services):

- **Unit tests with mocks** show the logic works
- **A real implementation wired into the service** shows the feature works for users
- Acceptance criteria that describe system behavior (triggers, syncs, pushes, sends) need both

Mock-passing tests with no real implementation wired into the running system are a library
with no caller, not a delivered feature.

## Using /deliver

- `/deliver` runs the full cycle for each behavior in turn
- `/deliver:tests` writes all the failing tests, then stops for review
- `/deliver:implement` writes the implementation only (tests already exist)
