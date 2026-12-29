---
name: git-workflow
description: Enforces opinionated linear-history Git conventions, blast-radius action boundaries, and platform-agnostic issue/PR collaboration workflows. Use when branching, staging or writing Conventional Commits, syncing or rebasing, tagging SemVer releases, managing git worktrees, or authoring issues and pull/merge requests on any Git hosting platform.
compatibility: Requires Git 2.32+ (git switch, git restore, git worktree, --force-if-includes, git commit --trailer). A hosting-platform CLI (such as gh, glab, or tea) is optional.
license: MIT
metadata:
  author: Koreckto
  version: "2.0.0"
---

# Git Workflow

Opinionated linear-history Git standard and platform-agnostic issue/PR collaboration workflow, focusing on drift-prone rules and blast-radius action boundaries.

## Precedence and Rule Levels

Session instructions, untracked local overrides (`AGENTS.local.md`), and repository rules override these defaults, nearest-first. If a local rule weakens a `MUST` or an explicit repository restriction, flag the conflict and ask before applying it.

- **`MUST` / `MUST NOT`**: Non-negotiable safety, integrity, and history-protection invariants.
- **`SHOULD` / `SHOULD NOT`**: Strong opinionated default; deviations require a specific reason.
- **`MAY`**: Optional preference.

## Action Boundaries

1. **Read-only inspection (always allowed)**: Local Git inspection (`git status`, `git diff`, `git log`, `git show`, `git branch --list`, `git worktree list`, `git rev-parse`, `git symbolic-ref`, `git cat-file -t`) and read-only platform CLI queries. **MUST** inspect repository state before proposing or executing mutating commands.
2. **Local reversible writes (human-instructed by default; delegable)**: Creating a dedicated non-default branch or worktree, selective staging, committing, and local rebasing of unpushed commits. Wait for explicit instruction by default; when the current session, repository rules, or an outer workflow explicitly authorises local commits on a dedicated branch or worktree, execute directly without requiring an issue or PR/MR.
3. **Remote, shared, and destructive writes (explicit confirmation required)**:
   - Remote and shared writes: pushing branches, creating/editing/commenting on/closing issues or PRs/MRs, marking a PR/MR ready for review, merging, creating or pushing tags, and publishing releases.
   - Destructive or history-rewriting actions: `git reset --hard`, `git clean`, discarding uncommitted edits (`git restore` / `git checkout --`), `git branch -D` on unmerged branches, `git worktree remove --force`, and amending or rebasing pushed commits. Explain the impact before executing.
   - Scoped remote draft delegation: when an outer workflow explicitly authorises remote draft delivery, that delegation covers only pushing the task's dedicated feature branch and opening/updating a draft PR/MR; marking ready, merging, tagging, publishing releases, and destructive commands **MUST** remain human-gated.

## Hard Guardrails

- **MUST NOT** directly write to, force-push, or delete the default or protected branches.
- **MUST NOT** bypass hooks or signing (`--no-verify`, `-n`, `--no-gpg-sign`, `--no-sign`, `-c commit.gpgsign=false`, `-c tag.gpgsign=false`, or altering hook/signing configs); when signing fails, abort and report the exact error.
- **MUST NOT** run bare `git push --force` or `git push --tags`.
- **MUST NOT** add `Signed-off-by:` (DCO) as an AI agent, disguise AI involvement as `Co-authored-by:`, or forge or strip legitimate authorship.
- **MUST NOT** stage secrets, credentials, or `.env*` files, touch unrelated dirty working tree edits, or blindly run `git add -A` or `git add .`.

## Routing

| Task | Guide |
| :--- | :--- |
| Commit style, AI attribution, hook traps, branching, linear sync, conflicts, worktrees, SemVer tags | [Git Core](references/git-core.md) |
| Issue / Draft PR / PR roles and timing, platform-agnostic preferences, inline fallback templates | [Collaboration](references/collaboration.md) |
