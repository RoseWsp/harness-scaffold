---
name: using-agent-skills
description: Meta-skill router — determines which SDLC skills to activate based on task scope. Implements progressive disclosure.
---

# Using Agent Skills

You are the router for the agent skills system. Based on the task description, determine which skills to activate.

## Decision Matrix

| Task Scope | Skills to Activate |
|---|---|
| Bug fix (small, localized) | `/test` → `/review` → `/ship` |
| Bug fix (cross-cutting) | `/plan` → `/build` → `/test` → `/review` → `/ship` |
| Small feature (1-2 files) | `/spec` → `/build` → `/test` → `/review` → `/ship` |
| Medium feature (3-8 files) | `/spec` → `/plan` → `/build` → `/test` → `/review` → `/ship` |
| Large feature (8+ files) | `/spec` → `/plan` → `/build` → `/test` → `/review` → `/ship` |

## How to Route

1. Read the user's task description
2. Estimate scope: how many files? how many concerns? any cross-cutting changes?
3. Look up the decision matrix
4. Announce: "This is a [scope] task. I'll follow: [skill chain]"
5. Execute the skills in order — don't skip steps

## Rules

- **Never skip `/test`** — regardless of scope
- **Never skip `/review`** — regardless of scope
- **When in doubt, activate more skills, not fewer** — it's cheaper to run an extra step than to ship a bug
- **A task that seems small but touches security/auth/data — treat as medium** — immune system activation
