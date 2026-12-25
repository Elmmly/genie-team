# /deliver [backlog-item]

Activate Crafter genie to implement the technical design with TDD discipline.

---

## Arguments

- `backlog-item` - Path to backlog item (contains design section) (required)
- Optional flags:
  - `--tests` - Write tests only (TDD start)
  - `--implement` - Implementation only (tests exist)

Instrumentation is not a separate mode: telemetry/observability required by
the design is implemented as part of the default flow (see code-quality
skill's instrumentation guidance).

---

## Genie Invoked

**Crafter** - TDD implementer combining:
- Kent Beck (TDD, XP)
- Minimal implementation
- Clean code practices

---

## Context Loading

**READ (automatic):**
- docs/backlog/{priority}-{topic}.md (contains shaped contract + design)
- Backlog frontmatter field `spec_ref` → load the linked spec (ACs drive TDD targets)
- Target code files
- Related test files
- docs/context/codebase_structure.md

**RECALL:**
- Similar implementations in codebase
- Related test patterns

**ADR LOADING:**
1. Check for `adr_refs` in the backlog item or design section frontmatter
2. If present: Read each referenced ADR from `docs/decisions/`
3. If `docs/decisions/` does not exist: **Warn** and continue without ADR context
4. Surface relevant decisions that constrain implementation:
   - Technology choices (e.g., "ADR-001 specifies JWT refresh tokens, not sessions")
   - Boundary constraints (e.g., "ADR-003 requires auth to stay in its own service")
   - Read component diagram from `docs/architecture/components/{domain}.md` (if exists) for dependency directions
5. If implementation would violate an accepted ADR: **Warn prominently**
6. Note: `/deliver` reads ADRs and diagrams but does NOT create or modify them

**SPEC LOADING:**
1. Read `spec_ref` from backlog item frontmatter
2. If `spec_ref` is present: Read the spec file. Use its acceptance_criteria to build the behavior list (see TDD Discipline). Each spec AC with `status: pending` should map to at least one test case.
3. If `spec_ref` is missing: Warn and continue:
   > This backlog item has no spec_ref. Consider linking it to a persistent spec in docs/specs/{domain}/. Proceeding with backlog ACs only.
4. If `spec_ref` points to a nonexistent file: Warn and continue:
   > spec_ref points to {path} but file not found. Proceeding with backlog ACs only.

---

## Context Writing

**WRITE:**
- Code changes
- Test files

**UPDATE:**
- Backlog item: Append "# Implementation" section before "# End of Shaped Work Contract"
- Backlog frontmatter: `status: designed` → `status: implemented`
- **Spec (if spec_ref exists):** Append or update "## Implementation Evidence" section in the spec body (see below)
- docs/specs/{domain}/README.md (per Domain README Format, when spec_ref exists)

> **Note:** Implementation notes are appended directly to the backlog item rather than creating a separate report file.

**SPEC UPDATE (when spec_ref is present):**

After completing implementation, update the linked spec:

1. **Append "## Implementation Evidence" section** to the spec body (or update if it already exists):
   ```markdown
   ## Implementation Evidence
   <!-- Updated by /deliver on {YYYY-MM-DD} from {backlog-item-id} -->

   ### Test Coverage
   - {test-file-path}: {N} test cases covering AC-1, AC-2
   - {test-file-path}: {N} test cases covering AC-3

   ### Implementation Files
   - {source-file-path}: {brief description}
   - {source-file-path}: {brief description}
   ```
2. **Do NOT modify spec acceptance_criteria statuses** — that is /discern's job
3. **Do NOT change spec status** — the spec stays `active`
4. **Regenerate `docs/specs/{domain}/README.md`** per spec-awareness Domain README Format

---

## Output

Produces:
1. **Code** - Implementation following design
2. **Tests** - Comprehensive test coverage
3. **Implementation Report** - What was built, decisions made

---

## Sub-Commands

| Command | Purpose |
|---------|---------|
| `/deliver:tests [design]` | Write tests only (TDD start) |
| `/deliver:implement [design]` | Implementation only (tests exist) |

---

## TDD Discipline

Crafter works test-first on every delivery. A test written first proves the behavior was
missing; one written afterwards only confirms whatever the code already does.

List the behaviors the change needs, then take each one through Phases 1 to 3 before
starting the next. What one behavior teaches you about the design shapes the test for the
one after it. Phases 4 and 5 run once, after the last behavior.

With `--tests` or `--implement`, follow `/deliver:tests` or `/deliver:implement` instead.
That split writes the tests as one batch so a person can review them before any code exists.

### Behavior List

- Give each spec AC with `status: pending` at least one behavior. If there is no spec, use
  the backlog item's ACs
- Add the edge cases that matter: inputs, states or failures the ACs and design imply. If one comes only from the design, label it `design` instead of borrowing an AC id
- Start with the simplest behavior that runs through the main path
- Add to the list as you learn. Anything outside the design is escalated, not added
- Skip a separate test when an existing one would catch the same bug, but keep at least one
  test for every AC. The code still has to handle the case

Output the list before starting, with the AC each behavior covers.

### Phase 1: Red (Write a Failing Test)

Write a test for the next behavior on the list.

**Constraints:**
- The test defines expected behavior based on the design, which the spec ACs complement but don't replace
- The test description references the AC id (e.g., "AC-1: should issue refresh tokens on login"), or `design` for a design-only case
- Tests use the Arrange-Act-Assert (AAA) pattern
- Run it and confirm it fails because the behavior is missing. An import error, a typo or a placeholder `fail()` doesn't show that
- If the code under test doesn't exist yet, add an empty stub so the test reaches its assertion
- If it passes straight away, earlier code already covers the behavior. Break that code briefly to see the test fail, then restore it. If an earlier test catches the same fault, drop the new one, unless it is the only test for an AC
- Otherwise, move on only once the test fails because the behavior is missing

**AAA Pattern Structure:**
```
// Arrange - Set up test data and prerequisites
const user = createTestUser({ role: 'admin' });
const request = mockRequest({ userId: user.id });

// Act - Execute single method being tested
const result = await authService.validateAccess(request);

// Assert - Verify expected outcome
expect(result.allowed).toBe(true);
expect(result.role).toBe('admin');
```

**AAA Best Practices:**
- Separate phases with blank lines for readability
- One action per test (no Act-Assert-Act-Assert chains)
- Specific assertions (not just "not null")
- No conditional logic (if/else) in tests

### Phase 2: Green (Minimal Implementation)

Once the test is confirmed failing:

**Constraints:**
- Write minimal code to make the test pass, and nothing for behaviors still on the list
- Run the related tests, so an earlier behavior that breaks shows up now
- Change the implementation, not the tests: a test edited until it passes no longer checks the requirement
- If a test itself looks wrong, stop and escalate to the user rather than editing it
- Focus on making the test green, not on perfect code

### Phase 3: Refactor (Clean Up)

Once the related tests pass:

**Constraints:**
- Improve code quality (naming, structure, duplication)
- Keep the tests green throughout; a refactor changes structure, not behavior
- If tests fail during refactor, revert and take a smaller step
- Then return to Phase 1 for the next behavior. When the list is done, check it against the ACs and design for cases it missed: empty, invalid and boundary inputs, and dependencies that fail. Handle those too, and report anything left unhandled. Then run the full test suite and output a table of each AC and the tests that cover it

### Phase 4: Wiring Check (required for integration ACs)

After all tests pass, verify that the implementation is reachable from the running system:

1. **Interface implementations exist** — Every interface defined in the design has a concrete implementation, not just a mock. If only mocks exist, flag it explicitly in the Implementation section as "mock-only — requires wiring."
2. **Service bootstrap** — New components are instantiated and injected in the service startup code (e.g., `main.go`, `cmd/api/`, `index.ts`). If not, flag it.
3. **Consumers/workers** — If the design specifies async jobs, Kafka topics, event handlers, or background workers, verify the consumer is registered. If not, flag it.
4. **No dead code** — Code that exists but has no path from an entrypoint is incomplete, not delivered.

If any wiring is missing, either:
- **Implement it** — wire the component into the running system, OR
- **Flag it explicitly** — mark the affected ACs as **partially met (logic only)** in the Implementation section and explain what's missing

**When this phase is trivial:** For pure library code, utilities, or prompt-only changes with no service bootstrap, note "Phase 4: N/A — no service wiring required" and proceed.

### Phase 5: Verification Block (exit gate)

"Implemented" is a checklist, not a claim. Before flipping the backlog
frontmatter to `status: implemented`, append a **Verification** block to the
backlog item's Implementation section. Every line is evidence, not intention:

```markdown
### Verification
- **Tests:** `{exact command}` → {N} passed, {M} failed, {S} skipped
- **Pre-existing failures:** {list failing tests that were already failing
  before this change, or "none"} — listed here, not folded into an "all green" claim
- **Build/lint:** `{exact command(s)}` → clean | {errors}
- **Docs updated:** {README/specs/ADRs touched, or "none required because …"}
- **Lands as:** {git status --short summary of the files this change touches}
```

Rules:
- Run the commands and paste real counts — no "tests pass" without numbers.
- If anything this change caused fails, leave the status unchanged rather than
  flipping it to `implemented`; fix it or report blocked.
- Pre-existing failures are named separately so reviewers can tell inherited
  breakage from introduced breakage.
- `/done` will refuse to archive an item whose Implementation section lacks
  this block.

---

## Usage Examples

```
/deliver docs/backlog/P2-auth-improvements.md
> [Crafter implements with TDD]
>
> === BEHAVIORS ===
> 1. AC-1: login issues a refresh token
> 2. AC-2: a valid refresh token returns a new access token
> 3. AC-2: an expired refresh token is refused
>
> === 1. AC-1: login issues a refresh token ===
> RED:      failed: expected a refresh token, received undefined (exit 1)
> GREEN:    TokenService.issue(); 1 passed (exit 0)
> REFACTOR: none
>
> === 2. AC-2: a valid refresh token returns a new access token ===
> RED:      failed: expected status 200, received 404 (exit 1)
> GREEN:    RefreshController and its route; 2 passed (exit 0)
> REFACTOR: moved token parsing into TokenService; 2 passed (exit 0)
>
> === 3. AC-2: an expired refresh token is refused ===
> RED:      failed: expected status 401, received 200 (exit 1)
> GREEN:    expiry check in TokenService; 3 passed (exit 0)
> REFACTOR: none
>
> Coverage: AC-1 (1 test), AC-2 (2 tests)
>
> === PHASE 4: WIRING CHECK ===
> Refresh route registered at startup in src/index.ts
>
> === PHASE 5: VERIFICATION BLOCK ===
> Tests: `npm test` → 148 passed, 0 failed, 0 skipped
> Pre-existing failures: none
> Build/lint: `npm run build && npm run lint` → clean
> Docs updated: docs/specs/auth/token-refresh.md (Implementation Evidence)
> Lands as: 4 new files, 1 modified (src/services/, src/controllers/, src/index.ts, tests/)
>
> Appended to docs/backlog/P2-auth-improvements.md
> Status updated: designed → implemented
>
> Next: /discern docs/backlog/P2-auth-improvements.md

/deliver:tests docs/backlog/P2-auth-improvements.md
> [Crafter writes tests only - RED phase]
>
> Tests written:
> - tests/services/TokenService.test.ts (12 test cases)
> - tests/integration/auth.test.ts (8 test cases)
>
> Test run: 20 tests, 0 passed, 20 failed (RED - as expected)
>
> Ready for implementation.
> Next: /deliver:implement docs/backlog/P2-auth-improvements.md

/deliver:implement docs/backlog/P2-auth-improvements.md
> [Crafter implements to pass tests - GREEN phase]
>
> Implementation complete:
> - src/services/TokenService.ts (new)
> - src/middleware/auth.ts (modified)
>
> Test run: 20 tests, 20 passed, 0 failed (GREEN)
>
> Next: /discern docs/backlog/P2-auth-improvements.md
```

---

## Routing

After delivery:
- If implementation complete: `/handoff deliver discern`
- If tests failing: Fix before proceeding
- If design questions arise: Escalate to Architect

---

## Notes

- One behavior at a time: its test first, then its implementation
- Complete, clear and maintainable: solves the whole problem, edge cases included
- No gold plating: nothing beyond the design
- Stays within design boundaries
- Reports implementation decisions
- Scope discipline - only what's specified
