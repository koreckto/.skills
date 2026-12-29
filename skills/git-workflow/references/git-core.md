# Git Core

Opinionated and drift-prone rules for commits, branching, linear synchronisation, worktrees, and tagging.

## Commits

- **MUST** follow Conventional Commits 1.0.0, **SHOULD** keep scopes short and lowercase ASCII matching a module, package, directory, or skill name, and **SHOULD** omit the scope for repository-wide changes.
- **MAY** write branch commits in the target project's language (defaulting to British English, `en-GB`), but commits merged into the default branch **MUST** be in English (rewrite or supply an English squash message before merging).
- **SHOULD** keep commits single-line whenever the subject is self-contained; add a body only for non-obvious *why*, constraints, or trade-offs using brief clauses or short bullets rather than narrating the diff.
- **MAY** append `Assisted-by: <agent> (model: <model>, supervised|autonomous)` via `git commit --trailer` for substantial AI involvement (`supervised` only when human-authored or reviewed line by line; `autonomous` otherwise), and **SHOULD** omit it for trivial edits unless repository policy requires it.
- **SHOULD** separate pure formatting (`style`) or pure restructuring (`refactor`) from functional changes (`feat` / `fix`).
- **MUST** stage selectively (`git add <path>` or `git add -p`) and inspect `git diff --cached` before committing.
- **MUST** inspect `git status` and `git diff`, re-stage, and create a new commit whenever a hook rejects a commit and auto-modifies files; **MUST NOT** blindly run `git commit --amend` (which overwrites the previous unrelated commit).

## Branching, Sync, and Worktrees

- **MUST NOT** hard-code `main` or `master`; resolve the default branch dynamically via `git symbolic-ref --short refs/remotes/origin/HEAD` (falling back to `git remote show origin` or local refs).
- **SHOULD** name short-lived branches `<type>/<short-kebab-topic>` (or `<type>/<issue>-<short-kebab-topic>`) using lowercase ASCII (`a-z`, `0-9`, `-`, `/`) only.
- **SHOULD** prefer `git switch` and `git restore` over `git checkout`.
- **SHOULD** update the local default branch with `git pull --ff-only`, and rebase unpushed feature branches onto `origin/<default-branch>` rather than creating local merge commits.
- **MUST** push with `git push --force-with-lease --force-if-includes origin <branch>` when rewriting a pushed feature branch is explicitly approved.
- **MUST NOT** resolve conflicts blindly with `--ours` or `--theirs`; **MUST** run `git rebase --abort` and report the conflicting files whenever the intended resolution is ambiguous.
- **SHOULD** place worktrees in a sibling directory outside the tracked repository tree (`../<repo>-wt-<topic>`) or under a `.gitignore`-ignored path; **MUST NOT** create a worktree inside a tracked directory without `.gitignore` protection.
- **SHOULD NOT** rely on `git stash` for per-worktree isolation because the stash stack is shared across all worktrees.

## Tagging

- **MUST** use `vX.Y.Z` for single-package repositories and `<component>/vX.Y.Z` for monorepos or multi-component repositories without mixing namespaces, following the repository's own SemVer pre-release convention when defined.
- **MUST** verify before tagging that the version matches every source of truth in the target commit's tree (package or skill manifests, `CHANGELOG.md`, and index tables where applicable).
- **MUST** create annotated (`-a`) or signed (`-s`) tags, never lightweight tags, and verify with `git cat-file -t <tag>` (must output `tag`).
- **MUST** push only the specific release tag (`git push origin <tag>`) and **MUST NOT** move, delete, or force-push a published tag (publish a new `PATCH` version to fix a bad release).
