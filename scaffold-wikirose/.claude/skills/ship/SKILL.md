---
name: ship
description: Deliver safely — confirm tests, update changelog, bump version, tag, commit.
---

# /ship — Ship

Get it into users' hands safely.

## Workflow

1. **Final confirmation: all tests pass**
   - Run full test suite: `npm test` or equivalent
   - Run lint: `npm run lint` or equivalent
   - Run type check: `npm run typecheck` or equivalent
   - **Checkpoint:** All green? Continue. Any red? Stop. Fix first.

2. **Update changelog**
   - Add entry to `CHANGELOG.md` (create if not exists)
   - Format: `## [version] - YYYY-MM-DD` followed by bullet points
   - Group: Added / Changed / Fixed / Removed
   - **Checkpoint:** Changelog updated? Continue.

3. **Bump version**
   - Determine bump type:
     - PATCH: bug fix, no new API
     - MINOR: new feature, backward compatible
     - MAJOR: breaking change
   - Update version in `package.json` (or equivalent)
   - **Checkpoint:** Version bumped? Continue.

4. **Commit**
   - Stage only the files that belong to this change
   - Commit message format:
     ```
     <type>: <description>

     type: feat | fix | refactor | test | docs | chore
     ```
   - **Checkpoint:** Committed? Continue.

5. **Tag and push**
   - `git tag v<version>`
   - `git push && git push --tags`
   - **Ask user before pushing** — push is irreversible

## Anti-Rationalization

| Agent might say | Reality |
|---|---|
| "Just push it, the tests were green earlier" | "Earlier" != "now". Run the tests again. 30 seconds. |
| "I don't need a changelog for this" | Every change gets a changelog entry. Future-you will thank present-you. |
| "Skip the version bump, it's a minor fix" | Minor fix = patch bump. It takes 10 seconds. |
| "I'll push without asking, it's safe" | Push is irreversible and visible to others. Always ask first. |

## Exit Criteria

- [ ] Full test suite + lint + type check pass
- [ ] Changelog updated
- [ ] Version bumped
- [ ] Clean commit with conventional message
- [ ] Tagged (if applicable)
- [ ] Push confirmed with user
