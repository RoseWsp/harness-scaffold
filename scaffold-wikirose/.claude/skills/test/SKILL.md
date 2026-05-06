---
name: test
description: Prove it works — write tests first, verify behavior, achieve coverage.
---

# /test — Verify

Prove the code works. Evidence, not confidence.

## Workflow

1. **Write a failing test first**
   - For the current slice, write the test that describes expected behavior
   - Test name should read like a spec: "should [do X] when [condition Y]"
   - **Checkpoint:** Run test. It fails? Good. Continue.

2. **Run the failing test, confirm it fails for the right reason**
   - The test should fail because the behavior isn't implemented, not because of a syntax error
   - **Checkpoint:** Failure message matches expectation? Continue.

3. **Write minimum code to pass**
   - This should already be done from `/build` — if not, do it now
   - **Checkpoint:** Test passes? Continue.

4. **Write edge case tests**
   - Empty input
   - Boundary values
   - Error conditions
   - At least one negative test (what should NOT happen)
   - **Checkpoint:** All tests pass? Continue.

5. **Run full test suite**
   - `npm test` or equivalent
   - Every test must pass — no skips, no todos in test files
   - **Checkpoint:** Green? Continue.

6. **Check coverage** (if tooling available)
   - New code should have >80% coverage
   - Focus on branch coverage, not just line coverage

## Testing Patterns

- **DAMP over DRY** in tests — test code should be descriptive, not abstract
- **One assertion per test** when possible — makes failures specific
- **Test behavior, not implementation** — if you refactor, tests should still pass
- **Happy path + at least one edge case** per function

## Anti-Rationalization

| Agent might say | Reality |
|---|---|
| "This logic is too simple for tests" | Simple logic has simple bugs that are hardest to spot. Write the test. |
| "I'll add tests later" | "Later" is the most dangerous word. No later. Now. |
| "The existing tests cover this" | Existing tests cover existing behavior. New code needs new tests. |
| "Testing this would require too much setup" | If setup is hard, that's a design smell. Fix the design, don't skip the test. |
| "I tested it manually" | Manual testing is not reproducible. Automated tests are evidence. |
| "100% coverage is unrealistic" | >80% is the bar. The uncovered 20% should be intentional, not accidental. |

## Exit Criteria

- [ ] Every new function has at least one test
- [ ] Happy path + at least one edge case per function
- [ ] Full test suite passes (zero failures)
- [ ] Coverage >80% for new code (if tooling available)
- [ ] Ready for `/review`
