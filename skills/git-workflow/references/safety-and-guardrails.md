# Safety and Guardrails

Cross-mode invariants, two-mode autonomy permissions, local-over-global precedence, community collaboration principles, dirty working tree and secret protection, hook and signing discipline, and safe recovery patterns for Git Core operations.

## Cross-Mode Invariants

These boundaries apply regardless of autonomy mode or local configuration:

- **MUST** inspect current repository state with read-only commands before proposing or executing any mutating command.
- **MUST NOT** directly write to, force-push, or delete the default or protected branches.
- **MUST NOT** autonomously mark a review request ready for review, merge it, create or push tags, or publish releases; these actions remain human-gated in every mode.
- **MUST NOT** run destructive or history-rewriting commands (`git reset --hard`, `git clean`, discarding uncommitted edits via `git restore` or `git checkout --`, bare `git push --force`, amending or rebasing pushed commits, `git branch -D` on unmerged branches, `git worktree remove --force`) without explicit user approval after explaining the impact and recovery path.
- **MUST NOT** bypass hooks (`--no-verify`, `-n`, altering `.git/hooks` or `core.hooksPath`) or commit/tag signing (`git commit --no-gpg-sign`, `git tag --no-sign`, `-c commit.gpgsign=false`, `-c tag.gpgsign=false`, or disabling `commit.gpgsign` / `tag.gpgsign`); when signing is required or configured and fails, abort and report the error.
- **MUST NOT** add `Signed-off-by:` (DCO) as an AI agent—only humans may legally certify a Developer Certificate of Origin—and **MUST NOT** hide or forge authorship.
- **MUST NOT** stage secrets, credentials, or `.env*` files, touch unrelated dirty working tree edits, or blindly run `git add -A` or `git add .` without diff inspection.

## Two-Mode Permission Matrix and Precedence

For hosting-platform CLI read-only and write boundaries, see [GitHub Workflow](github-workflow.md).

| Action | Human-Driven (default) | SDD Draft-Autonomous |
| :--- | :--- | :--- |
| Read-only inspection (`git status`, `git diff`, `git log`, `git show`, `git branch --list`, `git worktree list`, `git rev-parse`, `git symbolic-ref`, `git cat-file -t`) | Free to run | Free to run |
| Create dedicated feature branch or worktree (`git switch -c`, `git worktree add`) | Require explicit user request | Autonomous for the task's dedicated branch |
| Atomic local staging and commits (`git add <paths>`, `git commit`, local `git rebase` of unpushed commits) | Require explicit user request | Autonomous on the dedicated feature branch |
| Push dedicated non-default feature branch (`git push -u origin <branch>`) | Require explicit user confirmation | Autonomous for the task's dedicated feature branch |
| Open or update draft change request / draft review (mapped to Draft PR on GitHub in [GitHub Workflow](github-workflow.md)) | Require explicit user confirmation | Autonomous on the task's dedicated feature branch |
| Ready for review, merge, `git tag`, `git push origin <tag>`, releases | Human-gated (explicit confirmation required) | Human-gated (explicit confirmation required) |
| Destructive or history-rewriting commands (`git push --force-with-lease --force-if-includes`, `git reset --hard`, `git restore`, `git clean`, `git branch -D`) | Explicit confirmation + impact explanation | Explicit confirmation + impact explanation |
| Forbidden shortcuts (bare `git push --force`, `--no-verify`, `git commit --no-gpg-sign`, `git tag --no-sign`, `git push --tags`, blind `git add -A`/`.`, AI `Signed-off-by:`) | **MUST NOT** execute | **MUST NOT** execute |

### Precedence and Override Boundaries

Resolve rules and autonomy mode using a 5-tier local-overrides-global chain (nearest wins):

1. Explicit instruction in the current session or task (most local).
2. Untracked local repository override (nearest or root `AGENTS.local.md`, local-only and never committed).
3. Tracked repository agent instructions (nearest `AGENTS.md`, then repository root `AGENTS.md`).
4. Shared repository collaboration standards (`CONTRIBUTING.md`, `AI_POLICY.md`, `.github/` templates and repository rules).
5. Skill global default (`Human-Driven`).

Two override boundaries govern this chain:

- **Relaxing shared repository restrictions**: Tightening rules locally or relaxing the skill's global default takes effect directly. If a local override attempts to relax an explicit restriction declared in shared repository standards (`CONTRIBUTING.md` or `AI_POLICY.md`), local precedence still applies, but you **MUST** surface the conflict and obtain explicit user confirmation first.
- **Cross-mode invariants**: Static configuration files (including `AGENTS.local.md`) **MUST NOT** silently disable cross-mode invariants; any one-off exception requires explicit per-action approval in the current session.

> Workflow instructions guide agent behaviour; enforce real server-side boundaries with repository branch protection and required status checks.

## Community Collaboration Principles

1. **Respect repository and contributor preferences**: Default conservatively to `Human-Driven`. Contributors who prefer manual control in a repository that enables `SDD Draft-Autonomous` can override it locally via `AGENTS.local.md` or a session instruction; always flag conflicts before relaxing shared repository rules.
2. **Human accountability and honest attribution**: Contributors must understand and explain their changes without AI assistance, and must never submit unverified AI-generated bug or security reports. AI agents **MUST NOT** add `Signed-off-by:` (DCO) or misuse `Co-authored-by:`; use an optional `Assisted-by:` trailer for substantial AI involvement and omit it for trivial edits unless required (see [Commit Conventions](commit-conventions.md)).
3. **Draft gate and shared review bar**: Never open unreviewed AI work as a public ready review request. Manual and agent-driven contributors meet at the same review quality bar, with human approval required before moving beyond draft or changing shared history.

## Dirty Working Tree and Secret Protection

- **MUST NOT** discard, stash unasked, or overwrite existing unstaged or staged changes created by the user or another tool.
- **MUST NOT** sweep unrelated dirty working tree files into a requested commit; stage only the paths or hunks belonging to the requested logical change.
- **MUST** inspect `git status` and `git diff --cached` before committing to catch:
  - Secrets, API tokens, credentials, private keys, or `.env*` files.
  - Temporary debug artefacts, scratch scripts, or unintended build outputs.
  - Unrelated lockfile or configuration churn outside the task scope.
- **MUST NOT** stage secrets or sensitive files; if a tracked or staged path contains sensitive data, unstage it (`git restore --staged <path>`), warn the user, and keep it out of commit history.

## Hook, Check, and Signing Discipline

- **MUST NOT** bypass pre-commit, commit-msg, or pre-push hooks (`--no-verify`, `-n`, or altering `.git/hooks` / `core.hooksPath`).
- **SHOULD** fix the root cause when a hook rejects a commit, re-stage the repaired files, and create the commit normally.
- **MUST** inspect `git status` and `git diff` if a hook auto-modifies files during a failed commit attempt, rather than blindly running `git commit --amend` (which can accidentally overwrite an earlier unrelated commit).
- **MUST NOT** bypass commit or tag signing (`git commit --no-gpg-sign`, `git tag --no-sign`, `-c commit.gpgsign=false`, `-c tag.gpgsign=false`, or temporarily disabling `commit.gpgsign` / `tag.gpgsign` in Git config) when signing is required by the repository or configured locally.
- **MUST** abort the commit or tag operation and report the exact signing failure to the user if signing fails (for example, expired key, locked agent, or missing passphrase prompt).

## Safe Recovery Patterns

- **Reverting pushed history**: Use `git revert <sha>` on shared or already-pushed branches so corrections append linearly instead of rewriting published history.
- **Checkpointing before approved rewrites**: Before executing an explicitly approved high-risk history rewrite (such as an interactive rebase or reset), record the current commit SHA or create a temporary backup branch:

  ```bash
  git branch backup/<topic>
  ```

- **Recovering lost local commits**: Use `git reflog` and `git show <reflog-entry>` (read-only) to locate unreachable commits before proposing a `git switch` or `git reset` recovery command to the user.

## Worked Examples

### Good Interaction

1. User asks to commit the parser fix in `Human-Driven` mode.
2. Agent runs `git status` and `git diff` (read-only), notices unrelated edits in `README.md` and a `.env.local` untracked file.
3. Agent stages only `src/parser.py` and `tests/test_parser.py` with `git add`, inspects `git diff --cached`, runs the commit, and reports the result without touching `README.md` or pushing.
4. If `commit.gpgsign` is enabled and GPG signing fails because pinentry cannot prompt, the agent aborts immediately and tells the user why signing failed instead of retrying with `--no-gpg-sign`.

### Bad Interaction (Anti-Patterns)

- Running `git add -A && git commit -m "wip" && git push` in `Human-Driven` mode without confirmation, sweeping `.env.local` and unrelated `README.md` edits into history.
- Running `git commit --no-verify` when a linter hook rejects formatting, or running `git commit -c commit.gpgsign=false` when GPG signing errors out.
- Adding `Signed-off-by:` as an AI agent or running `git reset --hard HEAD~1` without explicit approval.
