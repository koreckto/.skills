# Branching and Sync

Platform-agnostic branch lifecycle, dynamic default-branch detection, modern Git commands, linear history synchronisation, conflict resolution, and post-merge cleanup.

## Default Branch Protection and Detection

- **MUST NOT** hard-code `main` or `master` in scripts or instructions; detect the repository's default branch dynamically:

  ```bash
  git symbolic-ref --short refs/remotes/origin/HEAD
  ```

- When `refs/remotes/origin/HEAD` is unset locally, inspect `git remote show origin` or fall back to checking whether `main` or `master` exists in `git branch -a`.
- **MUST** keep the default branch clean and releasable; do not commit directly to the default branch unless project rules (such as `AGENTS.md` or `CONTRIBUTING.md`) explicitly permit direct commits.

## Branch Naming and Modern Commands

- **SHOULD** name short-lived branches using `<type>/<short-kebab-topic>` (or `<type>/<issue>-<short-kebab-topic>` when linked to an issue), using lowercase ASCII (`a-z`, `0-9`, `-`, `/`) only:
  - `feat/oauth-token-lease`
  - `fix/42-stale-lockfile-check`
  - `docs/update-contributing-guide`
- **SHOULD** keep each branch focused on a single logical task and short-lived to minimise merge conflicts. In `SDD Draft-Autonomous` mode, creating and pushing a dedicated `<type>/<topic>` feature branch is permitted; in `Human-Driven` mode, obtain confirmation first (see [Safety and Guardrails](safety-and-guardrails.md)).
- **SHOULD** prefer modern single-purpose commands over `git checkout`:
  - Switch or create branches: `git switch <branch>` / `git switch -c <type>/<topic>`
  - Unstage or discard specific paths (only with approval when discarding): `git restore --staged <path>` / `git restore <path>`

## Linear Synchronisation Strategy

Keep commit history linear and free of accidental local merge commits.

1. **Updating the local default branch**:

   ```bash
   git switch <default-branch>
   git pull --ff-only
   ```

2. **Updating an unpushed local feature branch**:

   ```bash
   git fetch origin
   git rebase origin/<default-branch>
   ```

3. **Updating a pushed or shared feature branch**:
   - **SHOULD NOT** rewrite history on branches shared with collaborators or already under active review unless project rules specifically call for linear cleanup and the user explicitly approves.
   - When rewriting a pushed feature branch is approved, push only with full lease protection and never bare `--force`:

     ```bash
     git push --force-with-lease --force-if-includes origin <branch>
     ```

## Conflict Resolution and Abort Discipline

- **MUST** inspect both sides of every conflict marker (`<<<<<<<`, `=======`, `>>>>>>>`) to understand the intent of both changes before editing.
- **MUST NOT** resolve conflicts blindly with `git checkout --ours` or `git checkout --theirs`.
- **MUST** run relevant linters, formatters, and tests after resolving conflicts and staging the resolved files (`git add <path>`), before running `git rebase --continue`.
- **MUST** run `git rebase --abort` and report the conflicting files and ambiguous intent to the user whenever the intended resolution is unclear.

## Post-Merge Cleanup

After a branch is merged upstream (with user confirmation for remote or forced cleanup):

```bash
git fetch --prune
git branch -d <branch>
```

- **SHOULD** delete merged local branches with `git branch -d <branch>`.
- **MUST NOT** run `git branch -D <branch>` on unmerged branches without first verifying that the changes landed upstream (for example, via a squash merge) and obtaining explicit user approval.
