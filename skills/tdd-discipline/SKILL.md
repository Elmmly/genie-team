---
name: tdd-discipline
description: Enforces test-driven development with Red-Green-Refactor cycle. Use when writing new code, implementing features, fixing bugs, or when tests are mentioned. Ensures tests are written before implementation.
allowed-tools: Read, Write, Edit, Bash(npm test*), Bash(npm run test*), Bash(npx vitest*), Bash(pytest*), Bash(jest*), Bash(cargo test*), Bash(cargo check*), Bash(cargo clippy*), Bash(go test*), Bash(go vet*), Bash(go build*), Bash(dotnet test*), Bash(dotnet build*), Bash(mvn test*), Bash(mvn compile*), Bash(gradle test*), Bash(gradle build*), Bash(./gradlew *), Bash(swift build*), Bash(swift test*), Bash(xcodebuild *), Bash(make test*), Bash(make check*)
---

# TDD Discipline

Write tests before implementation, every time. A test written first defines the behavior and proves it was missing; a test written after only confirms whatever the code already does.

## The Cycle

```
RED → GREEN → REFACTOR → (repeat)
```

## Phase 1: RED (Write Failing Tests)

Write all the tests for the change before any implementation code.

**Requirements:**
- Tests define expected behavior from requirements/design
- Use Arrange-Act-Assert (AAA) pattern
- Run the tests and confirm they fail, so you know each one can detect the missing behavior
- Leave implementation for the next phase

**AAA Pattern by Language:**

**TypeScript (Jest/Vitest):**
```typescript
// Arrange
const user = createTestUser({ role: 'admin' });
const request = mockRequest({ userId: user.id });

// Act
const result = await authService.validateAccess(request);

// Assert
expect(result.allowed).toBe(true);
```

**Go:**
```go
// Arrange
user := createTestUser(t, "admin")
req := mockRequest(user.ID)

// Act
result, err := authService.ValidateAccess(req)

// Assert
require.NoError(t, err)
assert.True(t, result.Allowed)
```

**Rust:**
```rust
// Arrange
let user = create_test_user(Role::Admin);
let request = mock_request(user.id);

// Act
let result = auth_service.validate_access(&request).unwrap();

// Assert
assert!(result.allowed);
```

**C# (xUnit):**
```csharp
// Arrange
var user = CreateTestUser(role: "admin");
var request = MockRequest(userId: user.Id);

// Act
var result = await _authService.ValidateAccess(request);

// Assert
Assert.True(result.Allowed);
```

**Java (JUnit 5):**
```java
// Arrange
var user = createTestUser("admin");
var request = mockRequest(user.getId());

// Act
var result = authService.validateAccess(request);

// Assert
assertThat(result.isAllowed()).isTrue();
```

**Swift (XCTest):**
```swift
// Arrange
let user = createTestUser(role: .admin)
let request = mockRequest(userId: user.id)

// Act
let result = try await authService.validateAccess(request)

// Assert
XCTAssertTrue(result.allowed)
```

**Kotlin (JUnit 5):**
```kotlin
// Arrange
val user = createTestUser(role = "admin")
val request = mockRequest(userId = user.id)

// Act
val result = authService.validateAccess(request)

// Assert
assertThat(result.allowed).isTrue()
```

**Elixir (ExUnit):**
```elixir
# Arrange
user = create_test_user(role: :admin)
request = mock_request(user_id: user.id)

# Act
result = AuthService.validate_access(request)

# Assert
assert {:ok, %{allowed: true, role: :admin}} = result
```

**AAA Rules:**
- Separate phases with blank lines
- One action per test
- Specific assertions (not just "not null")
- No conditional logic in tests

## Phase 2: GREEN (Minimal Implementation)

Once the tests are confirmed failing:

- Write minimal code to pass tests
- Change the implementation, not the tests: a test edited until it passes no longer checks the requirement
- If a test itself looks wrong, stop and flag it rather than editing it
- Focus on green, not perfect

## Phase 3: REFACTOR (Clean Up)

Once all tests pass:

- Improve code quality
- Keep the tests green; a refactor changes structure, not behavior
- If tests fail, revert and retry

## Anti-Patterns to Catch

| Pattern | Response |
|---------|----------|
| Writing implementation first | Stop and write the tests first |
| Modifying tests to pass | Stop and fix the implementation instead |
| Skipping the red phase | Stop, run the tests, and confirm they fail |
| Complex test setup | Simplify — tests should be readable |

## Output Format

When implementing with TDD, structure your work:

```
=== PHASE 1: RED ===
Writing tests...
[test file changes]
Running tests: X failed (expected)

=== PHASE 2: GREEN ===
Writing implementation...
[implementation changes]
Running tests: X passed

=== PHASE 3: REFACTOR ===
[any cleanup]
Tests still passing: X passed
```
