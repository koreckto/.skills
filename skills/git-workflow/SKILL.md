---
name: git-workflow
description: Enforces a linear-history Git workflow and GitHub collaboration standard with two-mode agent autonomy and safety guardrails. Use when branching, staging or writing Conventional Commits, syncing or rebasing, tagging SemVer releases, managing git worktrees, authoring GitHub issues or PRs, or checking Git/GitHub permissions.
compatibility: Requires Git 2.32+ (git switch, git restore, git worktree, --force-if-includes, git commit --trailer). GitHub CLI (gh) is optional for GitHub-specific operations.
license: MIT
metadata:
  author: Koreckto
  version: "1.0.0"
---

# Git Workflow

Enforces a linear-history-oriented Git standard (platform-agnostic Git Core) paired with an optional GitHub collaboration layer, structured issue and pull request descriptions, and two-mode agent safety guardrails.

## Precedence and Rule Levels

Resolve workflow configuration and autonomy mode using a 5-tier local-overrides-global chain (nearest wins):

1. Explicit instruction in the current session or task (most local).
2. Untracked local repository override (nearest or root `AGENTS.local.md`, local-only and never committed).
3. Tracked repository agent instructions (nearest `AGENTS.md`, then repository root `AGENTS.md`).
4. Shared repository collaboration standards (`CONTRIBUTING.md`, `AI_POLICY.md`, `.github/` templates and repository rules).
5. Skill global default (`Human-Driven`).

- **Override boundaries**: Tightening rules locally or relaxing the skill's global default takes effect directly. If a local override relaxes an explicit restriction declared in shared repository standards (`CONTRIBUTING.md` or `AI_POLICY.md`), local precedence still applies, but you **MUST** surface the conflict and obtain explicit user confirmation first. Static configuration files (including `AGENTS.local.md`) **MUST NOT** silently disable cross-mode `MUST` guardrails; any one-off exception requires explicit per-action approval in the current session.
- **`MUST` / `MUST NOT`**: Non-negotiable safety, integrity, and history-protection invariants.
- **`SHOULD` / `SHOULD NOT`**: Strong default for clean, linear history and clarity; deviations require a specific reason.
- **`MAY`**: Optional preference.

## Always-On Safety Guardrails

- **MUST** inspect repository state with read-only commands before proposing or executing mutating commands.
- **MUST NOT** directly write to, force-push, or delete the default or protected branches; **MUST NOT** autonomously mark pull requests ready for review, merge pull requests, create or push tags, or publish releases.
- **MUST NOT** run destructive or history-rewriting commands (`git reset --hard`, `git clean`, discarding uncommitted edits with `git restore` or `git checkout --`, bare `git push --force`, rebasing or amending pushed commits, `git branch -D` on unmerged branches, `git worktree remove --force`) without explicit user approval after explaining the impact.
- **MUST NOT** bypass hooks, checks, or signing (`--no-verify`, `-n`, `--no-gpg-sign`, `--no-sign`, `-c commit.gpgsign=false`, `-c tag.gpgsign=false`, or altering hook or signing configs); when signing is required or configured and fails, abort and report the error.
- **MUST NOT** add `Signed-off-by:` (DCO) as an AI agent (only humans may legally certify DCO), and **MUST NOT** hide or forge authorship.
- **MUST NOT** stage secrets, credentials, or `.env*` files, touch unrelated dirty working tree edits, or blindly run `git add -A` or `git add .`.

## Autonomy Modes

| Mode | Activation and overrides | Permitted mutations | Human-gated actions |
| :--- | :--- | :--- | :--- |
| **Human-Driven** (global default) | Active unless overridden by tiers 1–4 | Read-only inspection is free; no autonomous Git or remote mutations | Local staging/commits, pushing branches, opening/updating pull requests, Ready for review, merge, tag, release, destructive commands |
| **SDD Draft-Autonomous** | Enabled via tiers 1–4; equally overridable back to **Human-Driven** via `AGENTS.local.md` or session instruction | On a dedicated feature branch or worktree: create branch, stage selectively, commit per conventions, push that feature branch, open/update a **draft** pull request with design approach and verification evidence | Planning scope, marking PR Ready for review, merge, tag, release, destructive or history-rewriting commands |

## Default Workflow

1. **Inspect state (Git Core)**: Detect the current branch, working tree status, active autonomy mode, and default branch dynamically before mutating anything.
2. **Isolate work (Git Core)**: Work on a short-lived `<type>/<short-kebab-topic>` branch rather than the default branch; use a sibling `git worktree` for parallel tasks.
3. **Commit atomically (Git Core)**: In `Human-Driven` when requested—or autonomously on a dedicated feature branch in `SDD Draft-Autonomous`—stage logically scoped hunks and write Conventional Commits (defaulting to British English; commits merged into the default branch **MUST** be in English).
4. **Sync linearly (Git Core)**: Update the local default branch with `git pull --ff-only`, and rebase unpushed feature branches onto the updated upstream base.
5. **Collaborate and release (GitHub / Git Core)**: Align goals, scope, and acceptance criteria in an issue for non-trivial changes, record design approach and verification evidence in the pull request (keeping trivial fixes concise), and create/push annotated SemVer tags only after explicit confirmation.

## Routing

### Git Core

| Task | Guide or template |
| :--- | :--- |
| Cross-mode invariants, two-mode matrix, precedence, community principles, dirty-tree/secret checks, hooks, signing, recovery | [Safety and Guardrails](references/safety-and-guardrails.md) |
| Conventional Commits 1.0.0, types, scopes, concise body/footer rules, trailers (`Assisted-by:`), atomic staging | [Commit Conventions](references/commit-conventions.md) |
| Default-branch detection, branch naming, `git switch`/`git restore`, linear sync, conflicts, cleanup | [Branching and Sync](references/branching-and-sync.md) |
| SemVer 2.0.0, tag namespaces, pre-tag consistency, annotated tags, single-tag push, immutability | [Tagging and Releases](references/tagging-and-releases.md) |
| Parallel isolation with `git worktree`, safe paths, shared vs. isolated state, cleanup | [Git Worktrees](references/worktrees.md) |
| Reusable commit message template (`commit.template`) | [Commit Message Template](assets/gitmessage.txt) |

### GitHub

Repository `.github/` templates take precedence once deployed; the bundled templates below are generic starter examples.

| Task | Guide or template |
| :--- | :--- |
| `gh` CLI two-mode permissions, structured issue/PR workflow, trivial fast path, merge strategies, GitHub Releases | [GitHub Workflow](references/github-workflow.md) |
| Generic starter pull request description template | [Pull Request Template](assets/pull-request-template.md) |
| Generic starter bug report issue template | [Bug Report Issue Template](assets/issue-bug-report.md) |
| Generic starter feature request issue template | [Feature Request Issue Template](assets/issue-feature-request.md) |
