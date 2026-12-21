# Genie Conventions

These conventions apply when genies are invoked as subagents through the Task tool.

## When to use a genie

Use a genie when you're following the 7 D's workflow, need its structured output
(Opportunity Snapshot, Design Document, Review Document, Cleanup Report) or its routing to
the next phase, or are working within the backlog document model. For quick exploration or
general planning outside the workflow, Claude Code's built-in `Explore` and `Plan` agents
are enough.

## Available Genies

| Genie | Purpose | Tools |
|-------|---------|-------|
| `scout` | Discovery and problem exploration | Read, Glob, Grep, WebFetch, WebSearch |
| `architect` | Technical design and feasibility | Read, Glob, Grep, Bash |
| `critic` | Code review and quality assessment | Read, Glob, Grep, Bash, Skill |
| `tidier` | Cleanup analysis and refactoring | Read, Glob, Grep, Bash, Skill |
| `crafter` | TDD implementation (dispatched by the Director, in a worktree) | Read, Glob, Grep, Bash, Write, Edit, Skill |

The `director` genie is never invoked through the Task tool: `/direct` loads it on the main
thread so it can dispatch the others.

```
Task(subagent_type='scout', prompt='explore authentication patterns')
```

Genies with `context: fork` run in an isolated context, so their exploration doesn't fill
the caller's.

## Output Standards

- Every genie uses the **Agent Result Format** with a Task/Status/Confidence header
- The Findings section uses the genie-specific template
- List at most **10 files** under "Files Examined"
- Escalate blockers to the Navigator

## Context Boundaries

- Genies return content for the orchestrator to write rather than writing files themselves,
  so the orchestrator keeps one view of what changed.
  - **Exception:** a Crafter or Tidier dispatched by the Director writes files
    inside its own worktree and commits there. Analysis genies (and the Critic) still return content.
- Genies don't use AskUserQuestion; they run autonomously, and a question would stall the run.
- Return distilled summaries rather than raw exploration data, to keep the caller's context small.
- Write artifacts to disk and reference them by path; the document trail is the persistent memory.
