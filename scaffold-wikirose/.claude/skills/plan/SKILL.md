---
name: plan
description: Break work into vertical slices — identify dependencies, estimate complexity, define execution order.
---

# /plan — Plan

Break the spec into executable slices.

## Workflow

1. **Read the spec** (from `/spec` or user input)
   - If no spec exists, stop and say: "Run `/spec` first or give me the requirements"

2. **Decompose into vertical slices**
   - Each slice must be independently verifiable (compile + test + demo)
   - Each slice should deliver user-visible value
   - Prefer thin vertical cuts over thick horizontal layers
   - **Checkpoint:** Present slices to user. Ask: "Order and granularity right?"

3. **Identify dependencies**
   - Which slices depend on others?
   - What external dependencies exist (APIs, libraries, services)?
   - Any blocking unknowns?

4. **Estimate complexity per slice**
   - S/M/L based on files touched and concepts involved
   - Flag any slice that might need its own `/spec`

5. **Define execution order**
   - Dependencies first
   - Riskiest slices early (fail fast)
   - Output: numbered task list with slice name, complexity, and dependencies

## Anti-Rationalization

| Agent might say | Reality |
|---|---|
| "Let me just start coding, I'll figure it out" | Code without a plan is debt, not velocity. 10 minutes of planning saves hours of rework. |
| "The spec is detailed enough, I don't need to plan" | A spec says WHAT. A plan says HOW and IN WHAT ORDER. They're different. |
| "I'll do it all in one go" | One big slice = one big revert when something goes wrong. Small slices = small reverts. |
| "Dependencies don't matter, I can mock" | Mocks hide integration bugs. Plan for real dependencies or flag the risk. |

## Exit Criteria

- [ ] Work is decomposed into vertical slices (each independently verifiable)
- [ ] Dependencies are identified
- [ ] Complexity estimated per slice
- [ ] Execution order is defined
- [ ] Plan is confirmed with user
