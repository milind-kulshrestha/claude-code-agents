---
description: Refactor internals without breaking public APIs
allowed-tools: Read, Glob, Grep, Bash(npm test *), Bash(npx *)
argument-hint: <file-or-module>
---

Refactor the internals of: $ARGUMENTS

## CONSTRAINTS (non-negotiable)
- Do NOT change any public function signatures
- Do NOT change any exported types/interfaces
- Do NOT change any API response formats
- Do NOT rename any public methods or properties
- All existing tests must still pass without modification

## ALLOWED improvements
- Extract private helper functions from long methods
- Simplify nested conditionals (guard clauses, early returns)
- Replace magic numbers with named constants
- Improve variable names for clarity (internal only)
- Remove dead code paths
- Add missing error handling
- Reduce cyclomatic complexity
- Improve performance without changing behavior

## Process
1. Read the target file(s) completely
2. Identify the public API surface (exports, public methods)
3. Document what MUST NOT change
4. Make internal improvements only
5. Run the test suite to confirm nothing broke

## Output
After refactoring:
- List each change made with before/after snippets
- Confirm public API is unchanged
- Report test results
