---
description: Validate branch and generate PR description
allowed-tools: Bash(git *), Bash(npm test *), Bash(npx *), Bash(grep *), Read, Glob
---

Prepare this branch for a pull request.

## Step 1 — Pre-flight validation
- Run the test suite. If tests fail, STOP and report failures.
- Check for console.log/debugger artifacts in staged files.
- Verify no .env or secret files are staged.

!`git diff --cached --name-only`

## Step 2 — Analyze the changes
Commits on this branch:
!`git log main..HEAD --oneline 2>/dev/null || git log origin/main..HEAD --oneline 2>/dev/null || echo "Could not compare to main"`

Change statistics:
!`git diff main..HEAD --stat 2>/dev/null || git diff origin/main..HEAD --stat 2>/dev/null || git diff HEAD~5..HEAD --stat`

## Step 3 — Generate PR description

Format the output as:

```markdown
## Summary
(2-3 sentences explaining WHAT changed and WHY)

## Changes
(Bulleted list of specific changes, grouped by area)

## Testing
(What was tested, how to verify)

## Risk Assessment
(What could break, migration steps if any)
```

## Step 4 — Size check
If diff exceeds 500 lines, suggest how to split into smaller PRs.

## Step 5 — Final checklist
- [ ] Tests pass
- [ ] No debug artifacts
- [ ] No secrets committed
- [ ] PR description is clear
- [ ] Changes are focused (single responsibility)
