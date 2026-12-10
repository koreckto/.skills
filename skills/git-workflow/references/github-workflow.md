# GitHub Workflow

GitHub CLI (`gh`) two-mode permissions, structured issue requirements and pull request design/verification descriptions, template precedence, merge strategy selection, and the boundary between Git tags and GitHub Releases.

## GitHub CLI Permission Mapping

Classify every `gh` command against the active autonomy mode before running it (see [Safety and Guardrails](safety-and-guardrails.md) for mode resolution):

| Tier | Human-Driven (default) | SDD Draft-Autonomous | Covered commands |
| :--- | :--- | :--- | :--- |
| Read-only inspection | Free to run | Free to run | `gh issue list`, `gh issue view`, `gh pr list`, `gh pr view`, `gh pr status`, `gh pr diff`, `gh pr checks`, `gh release list`, `gh release view` |
| Draft PR writes | Require explicit user confirmation | Autonomous on the task's dedicated feature branch | `gh pr create --draft`, updating the body of the task's dedicated Draft PR via `gh pr edit` |
| Public or final writes | Require explicit user confirmation | Require explicit user confirmation | `gh pr ready`, `gh pr merge`, `gh pr review`, `gh pr comment`, `gh pr close`, `gh issue create`, `gh issue edit`, `gh issue comment`, `gh issue close`, `gh issue reopen`, `gh release create`, `gh release edit`, `gh release delete` |

- **MUST** inspect existing issues, pull requests, and status checks with read-only `gh` commands before proposing mutations.
- **MUST** report authentication or network errors cleanly when `gh` cannot reach GitHub; **MUST NOT** modify `gh` authentication configuration unasked.

## Requirements and Pull Request Specifications

The principle of aligning requirements before implementation and documenting the design approach and verification evidence in the review request applies on any Git host; this section maps that workflow to GitHub.

- **Align goals before non-trivial work**: For non-trivial features or architectural changes, align Goal, Scope (including non-goals), and Acceptance Criteria in a GitHub Issue before implementing.
- **Document approach and evidence in the PR**: Record Context (linked issue), Approach (design choices and trade-offs), Verification evidence (commands run and observed results), and Breaking Changes if any directly in the pull request description. Keep design details in the PR description and review thread by default; **MUST NOT** commit ad-hoc `specs/` or similar specification folders unless the repository explicitly uses them.
- **Trivial fast path (proportionality)**: Typos, formatting passes, and one-line fixes skip a separate requirement issue and keep only a concise summary in the PR's Context section.
- **Draft PR review gate**: In `SDD Draft-Autonomous` mode, use `gh pr create --draft` as the human-in-the-loop review gate delivering the design approach, diff, and verification evidence; humans retain authority to mark the PR ready (`gh pr ready`) and merge (`gh pr merge`).

## Template Precedence

- The templates bundled under `assets/` are **generic starter examples**.
- When deploying them into a repository's `.github/` directory (`.github/pull_request_template.md`, `.github/ISSUE_TEMPLATE/`), tailor their sections, labels, and fields to match the project.
- Whenever a target repository already defines templates under `.github/`, **MUST** treat those repository `.github/` templates as the authoritative reference rather than the generic starter examples.
- The bundled `assets/issue-*.md` files are Markdown templates (`.github/ISSUE_TEMPLATE/*.md`). Repositories using YAML Issue Forms (`.github/ISSUE_TEMPLATE/*.yml`) can map the same sections to form fields; note that GitHub does **not** support YAML Issue Forms for pull requests.

## GitHub Issues

- **Language policy**: Issue titles and bodies **MAY** follow the target project's language convention; when no project preference exists, default to British English (`en-GB`).
- **Deduplication and atomicity**: Search open and recently closed issues (`gh issue list`) before creating a new one. Keep one distinct defect or proposal per issue rather than bundling unrelated requests.
- **Title and template**: Write a concise title naming the symptom or goal. Use the repository's `.github/ISSUE_TEMPLATE/` forms first; fall back to [Bug Report Issue Template](../assets/issue-bug-report.md) or [Feature Request Issue Template](../assets/issue-feature-request.md) when none exist.
- **Reproducibility (bug reports)**: Include minimal reproduction steps, expected versus actual behaviour, and relevant environment details (version or commit, OS, runtime), with secrets redacted.
- **Acceptance criteria (feature requests)**: State the goal, scope (including non-goals), and observable acceptance criteria.
- **Linking vs. closing keywords**: Closing keywords (`Fixes #123`, `Closes #123`, `Resolves #123`) only take effect automatically when the pull request targets the repository's default branch. Use closing keywords **only** when the PR fully resolves the issue on the default branch; use `Refs: #123` when targeting another branch or tracking partial progress.

## GitHub Pull Requests

- **Language policy and default-branch alignment**: Pull request titles, descriptions, and review comments **MAY** follow the target project's language (defaulting to British English), while **all commits merged into the default branch MUST be in English**. Ensure that the final squash commit message (including the PR title when GitHub reuses it as the squash commit title) or every rebased or merge commit entering the default branch is written in English.
- **Granularity and Draft PRs**: Keep each PR focused on a single cohesive goal; split unrelated refactors into separate PRs. Use Draft PRs (`gh pr create --draft`) for work in progress or early design review before implementation is ready for merge.
- **Title and description**: Format PR titles as Conventional Commits (essential when using Squash and merge). Populate the body from the repository's `.github/pull_request_template.md` (or [Pull Request Template](../assets/pull-request-template.md) as a starter fallback), omit empty optional sections, and report only verification commands and results actually observed.

### Merge Strategy Selection

| Strategy | When to use | History outcome |
| :--- | :--- | :--- |
| Squash and merge | Default for single-goal feature branches containing WIP or fixup commits; smooths per-branch commit styles between manual and agent-driven work | Produces one clean Conventional Commit on the default branch |
| Rebase and merge | Curated branch where every commit is atomic, buildable, and worth preserving | Replays linear atomic commits onto the default branch |
| Merge commit | Only when project rules explicitly require preserving branch merge topology | Adds a merge commit joining the branch history |

### Branch Protection and Post-Merge Cleanup

- **MUST NOT** bypass branch protection rules, required status checks, or required approvals.
- After a PR is merged and the user confirms remote cleanup, delete the remote feature branch (if not auto-deleted by repository settings) and clean up the local branch per [Branching and Sync](branching-and-sync.md).

## GitHub Releases vs. Git Tags

- **Git annotated tags** (covered in [Tagging and Releases](tagging-and-releases.md)) are platform-agnostic Git objects pinning a versioned commit. **GitHub Releases** are optional platform distribution pages layered on top of a tag.
- **MUST** obey the repository's `CONTRIBUTING.md` release policy: if the repository opts out of GitHub Releases (for example, multi-skill or monorepo repositories using per-component tags), **MUST NOT** create a GitHub Release.
- Where a repository does use GitHub Releases, **MUST** require:
  1. An annotated tag created, verified (`git cat-file -t <tag>` returns `tag`), and pushed to `origin`.
  2. Explicit user confirmation to publish the release.
  3. Release notes grounded in `CHANGELOG.md` via `gh release create <tag>`.
