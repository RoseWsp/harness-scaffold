---
name: review
description: Catch what slipped through — check scope, security, quality, and test coverage.
---

# /review — Review

A second pass to catch what the builder missed.

## Workflow

1. **Check scope**
   - What files were changed? `git diff --name-only`
   - Does each changed file belong to the task?
   - Any changes that weren't in the plan? Flag them.
   - **Checkpoint:** All changes in scope? Continue.

2. **Check security (immune system)**
   - No .env, keys, tokens, secrets in code or git
   - No destructive operations without confirmation
   - User input is validated/sanitized
   - Auth boundaries are respected
   - SQL/HTML injection vectors checked
   - **Checkpoint:** Clean? Continue.

3. **Check quality**
   - Naming: would a new team member understand the names?
   - Structure: is the code where it belongs?
   - Duplication: is there copy-paste that should be abstracted?
   - Complexity: any function >30 lines? Any nesting >3 levels?
   - Dead code: any unused imports, variables, or functions?
   - **Checkpoint:** Clean? Continue.

4. **Check tests**
   - Does every new function have a test?
   - Are edge cases covered?
   - Can any test be made more specific?
   - Run full test suite one more time — confirm green
   - **Checkpoint:** Green? Continue.

5. **Check the diff**
   - `git diff` — read every line
   - Is each change intentional?
   - Any debug logging left in?
   - Any TODO without a date?
   - **Checkpoint:** Clean? Continue.

6. **Write review summary**
   - Scope: [in scope / out of scope items]
   - Security: [clean / issues found]
   - Quality: [clean / items to fix]
   - Tests: [passing / gaps]
   - Verdict: **APPROVE** or **REQUEST CHANGES**

## Anti-Rationalization

| Agent might say | Reality |
|---|---|
| "I reviewed it myself, it's fine" | You need a second pass with fresh eyes — even if those eyes are also yours, reading the diff line by line. |
| "The changes are too small to review" | Small changes cause big outages. Especially small changes. |
| "Security isn't relevant for this feature" | Every feature has a trust boundary. If you can't see it, that's the risk. |
| "I'll fix quality issues in a follow-up" | Quality debt compounds. Fix it now or track it explicitly. |

## Exit Criteria

- [ ] All changes are in scope
- [ ] No security issues
- [ ] Code quality is acceptable
- [ ] Tests pass and cover new code
- [ ] Diff is clean (no debug, no undated TODOs)
- [ ] Review summary written with verdict
- [ ] Ready for `/ship`
