---
description: Rebuild working context and decide what to do next
allowed-tools: Bash(git *), Read, Glob, Grep
---

# Now What

Rebuild working context (especially after `/clear`) and recommend the highest-leverage next step.

## Constraints: scarce model context + scarce human attention

- Prefer summaries over raw dumps. Start with `--name-only` and `--stat`.
- Avoid pasting full diffs unless the user asks.
- Lead with a skimmable answer. Put details in an optional section.
- If the change set is large or the plan is ambiguous, ask 1-3 clarifying questions.

## 1. Rebuild working context (cold-start)

### 1.1 Git snapshot (high signal)
!`git status`
!`git branch --show-current`
!`git log main..HEAD --oneline 2>/dev/null || echo "No commits ahead of main"`

### 1.2 Change overview (avoid full diffs by default)
!`git diff --name-only HEAD | head -30`
!`git diff --stat HEAD`

If `git status` shows staged changes, also run:
!`git diff --cached --name-only | head -30`
!`git diff --cached --stat`

If `git status` shows unstaged changes, also run:
!`git diff --name-only | head -30`
!`git diff --stat`

If the diff is huge (many files or large line counts), do NOT paste `git diff HEAD`.
Instead, pick up to 5 high-leverage files to inspect:
- Largest diffs (from `--stat`)
- Entry points / wiring (e.g., `main`, `app`, `index`, routing, config)
- Anything mentioned in recent commits

### 1.3 Recent intent
!`git log --oneline -5`

### 1.4 TODO/FIXME scan (targeted)

From the modified files, Grep for:
- `TODO`
- `FIXME`
- `HACK`

Report only the hits that look actionable or blocking.

### 1.5 Read a small, representative slice of code

Read up to 5 files that are most likely to explain the current work:
- Top diffs from `--stat`
- Entry points / wiring
- Any file with actionable TODO/FIXME/HACK hits

When reading, extract only:
- What changed (one paragraph)
- The key functions/types touched (names only)
- Any new invariants or assumptions

Do NOT paste long code blocks. Cite `path:line` or function names instead.

## 2. Locate the plan / big-picture tracker

Search for plan artifacts in this order:
1. `docs/project/status.md`, `docs/status.md`, or `docs/PROJECT_STATUS.md`
2. `PLAN.md`, `TODO.md`, or `ROADMAP.md` in project root
3. GitHub issues or project board references in recent commits
4. Inline `TODO:` / `FIXME:` markers tied to milestones

Once you find the most authoritative plan artifact, read it and extract:
- Current milestone/phase and progress indicator (if present)
- Top 3 next priorities
- Known blockers/dependencies

If no explicit plan exists, infer the next phase from:
- Uncommitted changes and their apparent intent
- Recent commit messages (last 5-10 commits)
- Branch name conventions (e.g., `feature/`, `fix/`, `phase-2/`)

## 3. Decide “now what”

Synthesize:
- What the user is currently doing (based on git changes + commit intent)
- What the next phase is (based on plan docs, otherwise inference)
- The single best next action that unblocks progress

## Output Format

```markdown
# Now What

## 30-second summary
- Current focus: [...]
- State: [branch], [ahead/behind main], [dirty/clean]
- Next best action: [...]

## Big picture plan
- Current milestone/phase: [...]
- Next phase goal: [...]
- Success criteria: [...]

## Recommended next actions (ranked)
1. [...]
2. [...]
3. [...]

## Impacted files (expected next phase)
| File/Area | Action | Why |
|---|---|---|
| ... | ... | ... |

## Risks / blockers / open questions
- [...]

## What I looked at (for explainability)
- Git: status, branch, ahead/behind, recent commits, diff stat, changed file list
- Plan sources: [...]
- Files skimmed: [...]
```
