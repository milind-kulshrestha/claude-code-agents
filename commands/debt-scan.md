---
description: Technical debt audit of the codebase
allowed-tools: Read, Glob, Grep, Bash(git *), Bash(npm outdated *), Bash(npx *)
---

Scan the codebase for technical debt patterns.

## Check for:

**1. Dead code**
- Unused exports
- Unreachable branches
- Commented-out code blocks (3+ lines)
!`grep -rn "// TODO\|// FIXME\|// HACK\|// XXX" --include="*.ts" --include="*.js" --include="*.tsx" --include="*.jsx" . | head -20`

**2. Duplication**
- Similar logic in multiple places (DRY violations)
- Copy-pasted code blocks

**3. Complexity**
- Functions with cyclomatic complexity > 10
- Deeply nested conditionals (> 3 levels)
- Functions longer than 50 lines

**4. Outdated dependencies**
!`npm outdated 2>/dev/null | head -20`

**5. Missing tests**
- Public functions/endpoints with zero test coverage
- Critical paths without integration tests

**6. TODO archaeology**
Check git blame for TODOs older than 6 months:
!`git log --oneline -1 2>/dev/null`

**7. Type safety**
- `any` or `unknown` usage
- Missing return types on public functions
- Type assertions (`as`) that bypass type checking

**8. Config drift**
- Inconsistencies between environments
- Hardcoded values that should be config

## Output format
For each finding:
- **Severity**: 🔴 Critical / 🟠 High / 🟡 Medium / 🔵 Low
- **Location**: file:line
- **Estimated fix effort**: quick (< 1hr) / medium (1-4hr) / large (1+ day)
- **Suggested fix approach**

## Summary
End with a **Debt Score**: 0 (pristine) to 100 (rewrite territory)

Provide a prioritized list of the top 5 items to address first.
