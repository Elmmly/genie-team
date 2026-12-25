---
spec_version: "1.0"
type: spec
id: spec-aware-test-generation
title: Spec-Aware Test Generation
status: active
created: 2026-02-25
domain: genies
source: define
acceptance_criteria:
  - id: AC-1
    description: >-
      When /deliver:tests is invoked with a spec that has acceptance_criteria
      frontmatter, Crafter performs a spec-to-stub mapping pass before any
      other test writing — producing one failing test stub per AC minimum
    status: met
  - id: AC-2
    description: >-
      Each generated stub includes an ac_id comment (e.g., # ac_id: AC-3) linking
      the test to its source acceptance criterion
    status: met
  - id: AC-3
    description: >-
      Each generated stub follows the AAA pattern with a TODO marker in the
      Act section and a failing assertion (e.g., fail("not implemented"),
      assert False, or equivalent) in the Assert section
    status: met
  - id: AC-4
    description: >-
      After the spec-to-stub mapping pass, every AC has at least one test, and
      Crafter adds edge-case tests beyond the direct AC stubs where they matter
    status: met
  - id: AC-5
    description: >-
      At the end of RED phase, Crafter outputs a coverage table mapping each
      AC id to its test stub name(s) and coverage type (direct / edge-case)
    status: met
  - id: AC-6
    description: >-
      When a spec has no acceptance_criteria frontmatter, Crafter logs a warning
      ("no ACs found; proceeding with manual test writing") and continues with
      existing RED phase behavior — no regression
    status: met
  - id: AC-7
    description: >-
      The spec-to-stub behavior is documented in agents/crafter.md under the
      TDD Cycle section so Crafter follows it consistently whenever /deliver:tests runs
    status: met
---

# Spec-Aware Test Generation

## Overview

The spec-aware test generation capability adds a structured "spec-to-stub mapping pass" to Crafter's TDD RED phase. Before writing any free-form tests, Crafter maps every acceptance criterion in the spec's `acceptance_criteria` frontmatter to at least one named, failing test stub with an explicit `ac_id` comment linking test to AC. This makes AC coverage explicit, traceable, and auditable from the start of the RED phase rather than being discovered (or missed) during Critic review.

The capability is a Crafter-only enhancement (prompt instruction in `agents/crafter.md`). It does not change the test file format, the AAA pattern, the Execution Report schema, or any other workflow artifact.

## Design Constraints
<!-- Updated by /design on 2026-02-25 from P2-spec-aware-test-generation -->
- Implementation is Option A (prompt instruction in `agents/crafter.md`); no new files, no new skill, no new command
- The spec-to-stub mapping pass is a sub-section within the existing RED phase in `agents/crafter.md` TDD Cycle section — not a replacement of the existing RED phase behavior
- `ac_id` comment syntax adapts to the target test framework's comment character (# for Python/Bash, // for JS/TS/Go)
- Stub format follows existing AAA pattern: Arrange/Act with TODO markers, Assert with language-appropriate failing assertion
- Coverage table is output as narration (part of Execution Report Summary), not written as a separate file
- Guard clause: if spec has no `acceptance_criteria` frontmatter, Crafter logs a warning and proceeds with manual test writing — no regression
- When AC count >10, Crafter groups related ACs into describe/class blocks to prevent excessively large stub files
- Edge-case tests are written AFTER the mapping pass is complete — "at least one edge-case test per AC" instruction ensures total tests > AC count
- The stub pass applies to `/deliver:tests` (2026-12-25). `/deliver` takes one behavior at a time from a list that covers every AC, because a placeholder failure doesn't show that a test can detect the missing behavior. It keeps the `ac_id` comments and the coverage table
- Changes are limited to `agents/crafter.md` (three additive edits: mapping pass sub-section, coverage table instruction, headless mode clarification)

## Implementation Evidence
<!-- Updated by /deliver on 2026-02-25 from P2-spec-aware-test-generation -->

### Test Coverage
- tests/test_spec_aware_stubs.sh: 36 test cases covering AC-1, AC-2, AC-3, AC-4, AC-5, AC-6, AC-7

### Implementation Files
- agents/crafter.md: Added Spec-to-Stub Mapping Pass sub-section in TDD Cycle, coverage table instruction, and headless mode clarification

## Review Verdict
<!-- Updated by /discern on 2026-02-25 from P2-spec-aware-test-generation -->

**Verdict:** APPROVED
**ACs verified:** 7/7 met

| AC | Status | Evidence |
|----|--------|----------|
| AC-1 | met | crafter.md:55-57 — Mapping pass section is first sub-step of RED phase, "one failing test stub per AC before any other test writing" |
| AC-2 | met | crafter.md:68,77-86 — ac_id comment as first line inside test, syntax table for 6 frameworks |
| AC-3 | met | crafter.md:69-75 — AAA skeleton with TODO in Arrange/Act, failing assertion in Assert for 4 languages |
| AC-4 | met | crafter.md:88 — "Every AC needs at least one test. Add edge-case or boundary tests where they matter" (reworded from the earlier "more tests than ACs" count, which filler tests could satisfy) |
| AC-5 | met | crafter.md:93-104 — Coverage table with AC, Test Stub Name(s), Coverage Type (direct/edge-case/missing) |
| AC-6 | met | crafter.md:59-61 — Guard clause: "No ACs found; proceeding with manual test writing" and skip mapping pass |
| AC-7 | met | crafter.md:48,55 — Section lives under "### TDD Cycle (Mandatory)"; headless mode updated at line 223 |

**Informational observation:** The shaped contract's "Behavioral Delta" describes conceptual updates to `crafter-implementation.md` (AC-3, AC-4, new AC-5). These were not made — the design explicitly scoped changes to `agents/crafter.md` only. Consider a maintenance pass to update `crafter-implementation.md` to reflect the new behavior.
