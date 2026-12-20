# agents

These are the Claude Code agents, slash commands, hooks and skills I use day to day to build and maintain software with AI. Each one is a plain Markdown or Python file, so you can copy one into `~/.claude/` or into a project's `.claude/` folder and use it on its own.

## What's here

| Folder | Count | What it holds |
|---|---|---|
| `agents/` | 12 | Subagents with one narrow job each: architecture review, bug hunting, structural completeness checks, documentation review and repair, test running, performance profiling, UI/UX review, PR and issue preparation, and cherry-picking across repos with submodules. |
| `commands/` | 29 | Slash commands for the development loop, from start of session (`/orient`, `/now-what`, `/env-check`) through review (`/arch-review`, `/bugs`, `/dissect`, `/debt-scan`, `/perf-check`) to shipping (`/preflight`, `/commit`, `/ship`, `/changelog`, `/rebase`, `/worktree`). |
| `hooks/` | 5 | Python hooks that enforce house rules automatically: block emoji in edited files, keep commit messages and GitHub issues free of tool attribution, protect `CLAUDE.md` from edits, and sync documentation when a session starts. |
| `skills/` | 2 | Design and audit skills for agent systems (below). |

## Skills

**agentic-design-harness** designs or audits the plumbing around an LLM agent. It works from 18 primitives in `references/primitives.md`, including tool registries, permissions, persistence, context management and security. Design mode lays out a new harness. Evaluation mode scores an existing one and reports the gaps. It leans toward single-agent systems that one person can maintain.

**ai-logic-primitives** covers the model-facing side: context management, memory, compaction, prompt assembly, token budgeting and prompt caching. Extract mode documents what an existing codebase does. Design mode plans the same pieces for a new system, using the taxonomy in `references/taxonomy.md`.

## How the pieces fit

Commands are the entry points I type. Most of them hand the heavy work to an agent; `/bugs`, for example, runs `bug-finder` and `/arewedone` runs `structural-completeness-reviewer`. Hooks run on every tool call, whichever command started it. The two skills are for the larger job of designing agent systems such as [Nirvana](https://github.com/milind-kulshrestha/nirvana), a local-first AI research assistant for markets that I built.

## Third-party skills I also use

I don't redistribute these, but they're part of my setup:
[shadcn/ui](https://ui.shadcn.com/), Excalidraw diagram generation, a frontend design-taste skill, and a writing-cleanup skill. Credit goes to their authors.

## Licence

MIT
