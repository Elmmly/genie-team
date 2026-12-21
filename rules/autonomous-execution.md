# Autonomous Execution Conventions

## Git Workflow Mode

**Default: PR mode.** Use trunk-based mode only when explicitly activated.

### How to activate trunk-based mode

Genie-team recognizes trunk-based mode through these signals (checked in order):

1. **Project config** (persistent) — the project's `CLAUDE.md` or any loaded rules file contains `trunk-based`
2. **Prompt prefix** (per-invocation) — the orchestrator prepends to the command:
   ```
   claude -p "git-mode: trunk. /deliver docs/backlog/P1-feature.md"
   ```
3. **User instruction** (interactive) — the user says "use trunk-based mode" during the session.

If none of these signals are present, use PR mode.

### PR Mode (default)

- Create a feature branch: `genie/{backlog-item-id}-{phase}`
  - Examples: `genie/P1-auth-improvements-deliver`, `genie/P2-search-redesign-design`
  - Always branch from the default branch (main/master)
  - One branch per backlog item per phase
- Create a PR for code changes rather than pushing to the default branch, so a person reviews the change before it lands
- PR title: conventional commit format matching the primary change
- PR body: reference the backlog item path and acceptance criteria status
- Request review from the user or team and leave the merge to them; auto-merging skips that review

### Trunk-Based Mode

- Commit directly to the default branch (main/master)
- No feature branches, no PRs
- Keep commits small and self-contained (one logical change per commit)
- Run the existing tests before each push; with no PR in between, they are the only gate before the default branch

## Commit Attribution

Commits from genie execution use the conventional-commit format of the `/commit` command,
with a `Refs: docs/backlog/{item}.md` line when there is a backlog item. The attribution
trailer is defined only in `/commit`, so autonomous runs, the command and the
`conventional-commits` skill can't drift apart.

## Workspace Boundaries

- Operate only within the target repository root
- Do not modify files in parent directories
- Do not access other repositories
- Clean up any temporary files created during execution

## Parallel Sessions via Git Worktrees

When `worktree-enabled` is present in the project's CLAUDE.md or rules,
these conventions apply.

### Worktree Detection

```bash
# Returns 0 if running in a worktree, 1 if in main working tree
git_dir="$(git rev-parse --git-dir)"
git_common="$(git rev-parse --git-common-dir)"
[[ "$git_dir" != "$git_common" ]]  # true = worktree
```

### Safety Rules

- Don't force-push or delete a branch that is checked out in another worktree; that
  session's work would be lost. Run `git worktree list` before destructive branch operations.
- Only modify files inside the current worktree directory; other worktrees belong to
  other sessions.
- `main`/`master` is likely checked out in the main worktree, so don't reset, rebase or
  force-push it.
- Don't check out a branch another worktree is using. Git refuses this anyway; if it does,
  don't retry or work around the error, because the branch is in use by another session.
- Treat merge conflicts from parallel worktree merges as expected —
  resolve them, don't force-overwrite

### Worktree Branch Convention

- Worktree branches follow PR mode naming: `genie/{backlog-item-id}-{phase}`
- Each worktree operates on exactly one backlog item in one phase
- When the phase completes, the worktree's branch is merged/PR'd and the
  worktree is removed

### Human-Led Parallel Sessions

For human-led (interactive) sessions, parallel work uses separate terminals:

1. Create a worktree: `git worktree add ../project--session -b genie/P1-item-deliver`
2. Open a new terminal, `cd` into the worktree
3. Run `claude` interactively

The human is the orchestrator — they manage terminal windows and decide when
to merge. No in-session dispatch machinery needed.

### Orchestrator-Driven Parallel Sessions

For headless orchestrators, dispatch via CLI contract:

1. Create worktree per job
2. Spawn `claude -p` per worktree (see cli-contract.md)
3. Monitor via `--output-format stream-json`
4. Clean up worktrees after completion

### In-Session Program Direction

For a program of dependent slices (`schemas/program-board.schema.md`), the Director
genie coordinates and oversees parallel work from one interactive session (`/direct`):

- **Trunk-based mode required.** In PR mode `/direct` reports why and stops
- **Genies are subagents of the session**, never out-of-process spawns, with no budget
  or turn caps. Crafters and Tidiers run with worktree isolation
- **Worktrees** live under `.claude/worktrees/` inside the repository root, on branches
  `genie/<item>-deliver` (or `genie/tidy-<slug>-tidy`)
- **The Director is the only writer to `main`**: one slice at a time, rebased, verified,
  ownership-checked, fast-forwarded, and verified again. Trunk mode's "commit directly to
  the default branch" applies to the Director's merge gate only; genies working on slices
  stay on their slice branch
- **Requests** go in the genie's own slice item, committed on its branch; the Director
  answers by message and records cross-slice decisions under Shared Contracts
