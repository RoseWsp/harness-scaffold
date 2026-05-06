---
name: build
description: Implement a vertical slice — write interfaces first, then minimal code, verify each step.
---

# /build — Build

Implement one slice at a time. Each slice must compile and run.

## Workflow

1. **Pick the next slice** from the plan
   - State: "Building: [slice name]"

2. **Write interfaces/types first**
   - Define the API surface before the implementation
   - Types are the contract — get them right, the rest follows
   - **Checkpoint:** Types compile? Good. Continue.

3. **Implement minimal viable code**
   - Write the simplest code that satisfies the current slice
   - No speculative generality — don't build for future slices
   - No premature optimization
   - **Checkpoint:** Code compiles? Continue.

4. **Run existing tests** after each meaningful change
   - `npm test` or equivalent
   - If something breaks, fix it NOW, not later
   - **Checkpoint:** All existing tests pass? Continue.

5. **Verify the slice works end-to-end**
   - Manual check or smoke test if applicable
   - Start dev server and verify if it's a frontend change
   - **Checkpoint:** Slice does what the spec says? Move to next slice.

## Rules

- **One slice at a time** — don't jump ahead
- **Compile after every change** — red-green-refactor, not red-red-red-panic
- **No scope creep** — if you notice something else that "should" be fixed, write a TODO with date, don't fix it
- **No clever abstractions yet** — if two slices share code, duplicate first, abstract later when the pattern is clear

## Anti-Rationalization

| Agent might say | Reality |
|---|---|
| "Let me build all slices at once" | One bug in slice 3 = all 5 slices broken. One slice at a time = one bug at a time. |
| "I'll write the implementation first, types later" | Types-first = contract-first. Implementation-first = refactor-later. |
| "I'll skip the test run, nothing could have broken" | Every change can break something. Running tests takes 30 seconds. Debugging takes 30 minutes. |
| "While I'm here, let me also refactor this nearby code" | Scope creep. Write a TODO. Move on. |

## Exit Criteria

- [ ] All slices implemented
- [ ] Each slice compiles independently
- [ ] All existing tests pass after each slice
- [ ] No out-of-scope changes (only planned slices + type definitions)
- [ ] Ready for `/test`
