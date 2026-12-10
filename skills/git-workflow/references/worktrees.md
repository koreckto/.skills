# Git Worktrees

Parallel development isolation with `git worktree`, safe directory placement, shared versus isolated Git state, and clean lifecycle teardown.

## When to Use vs. Skip Worktrees

| Situation | Recommended action |
| :--- | :--- |
| Urgent hotfix needed while current worktree has uncommitted feature edits | Create a worktree |
| Parallel tasks or isolated multi-agent execution on separate branches | Create a worktree |
| Side-by-side build, test, or benchmark comparison across two revisions | Create a worktree |
| Read-only inspection of a file or commit on another branch | Skip worktree; use `git show <ref>:<path>` |
| Switching tasks when the current working tree is clean | Skip worktree; use `git switch <branch>` |

## Safe Placement and Creation

- **SHOULD** place new worktrees in a sibling directory outside the tracked repository tree (for example, `../<repo>-wt-<topic>`), or under a parent directory explicitly ignored in `.gitignore`.
- **MUST NOT** create a worktree inside a tracked directory without `.gitignore` protection, where worktree files risk polluting `git status` or being swept into commits.
- Git allows each branch to be checked out in **at most one worktree** at a time. Create a dedicated branch for each worktree, or use `--detach` for read-only exploration:

  ```bash
  # New branch in a sibling worktree
  git worktree add -b <type>/<topic> ../<repo>-wt-<topic> <base-ref>

  # Detached read-only inspection worktree
  git worktree add --detach ../<repo>-wt-inspect <ref>
  ```

## Shared vs. Isolated State

Understanding what is shared prevents cross-worktree contamination:

| State | Scope | Practical implication |
| :--- | :--- | :--- |
| Object database (`.git/objects`) | Shared | Commits created in one worktree are visible to all worktrees |
| Refs and branches (`.git/refs`) | Shared | Branch updates and renames affect the whole repository; one checkout per branch |
| Remotes, hooks, and repository config | Shared | `git fetch` updates remote-tracking refs for all worktrees; hooks apply everywhere |
| Stash stack (`git stash`) | **Shared globally** | **Warning:** `git stash` entries are shared across every worktree; avoid relying on `stash` as per-worktree isolation |
| Working tree files | Isolated | Uncommitted edits remain local to that worktree |
| Staging area (index) and `HEAD` | Isolated | Each worktree maintains its own staged diff and checked-out `HEAD` |
| Untracked files and tool caches | Isolated | `.env` files, virtual environments, `node_modules`, and build caches must be set up per worktree |

## Lifecycle and Cleanup

- Inspect active worktrees with `git worktree list`.
- Remove a worktree once its branch is merged and its working tree is clean:

  ```bash
  git worktree remove ../<repo>-wt-<topic>
  git branch -d <type>/<topic>
  ```

- **MUST** obtain explicit user approval before running `git worktree remove --force` (which discards uncommitted changes or untracked files inside that worktree).
- If a worktree directory was deleted manually outside Git, prune stale administrative metadata with `git worktree prune`.
