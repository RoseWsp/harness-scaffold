---
name: spec
description: Define what you're building — extract requirements, list assumptions, write acceptance criteria.
---

# /spec — Define

Before writing any code, define what "done" looks like.

## Workflow

1. **Extract requirements** from the user's description
   - What is the user asking for?
   - What problem does this solve?
   - Who is the user?

2. **List assumptions** — make the implicit explicit
   - What am I assuming about the data/input?
   - What am I assuming about the environment?
   - What am I assuming about the user's intent?
   - **Checkpoint:** Present assumptions to user. Ask: "Any of these wrong?"

3. **Write acceptance criteria** — 3-5 items, each verifiable
   - Each criterion must have a clear pass/fail
   - Include at least one negative case (what should NOT happen)
   - **Checkpoint:** Present criteria to user. Ask: "Anything missing?"

4. **Identify risks and boundaries**
   - What could go wrong?
   - What's out of scope?
   - Any security/auth/data concerns?

5. **Write the spec**
   - Output to `docs/specs/<feature-name>.md` or present inline
   - Format: Requirements → Assumptions → Acceptance Criteria → Risks → Out of Scope

## Anti-Rationalization

| Agent might say | Reality |
|---|---|
| "This is too simple for a spec" | Acceptance criteria apply to everything. Five lines is fine. Zero lines is not. |
| "I'll figure out the details as I code" | That's how rewrites happen. 5 minutes of spec saves 5 hours of rewrite. |
| "The user's request was clear enough" | Clear requests still carry hidden assumptions. List them. |
| "I don't need to ask, I can infer" | Inference is assumption with confidence. Ask. |

## Exit Criteria

- [ ] Assumptions are listed and confirmed
- [ ] Acceptance criteria are written (3-5, each verifiable)
- [ ] Risks and out-of-scope are identified
- [ ] Spec document exists (file or inline)
