# Collaboration

Platform-agnostic roles, creation timing, preferences, and inline fallback templates for issues, pull/merge requests (PRs/MRs), and releases across Git hosting platforms (such as GitHub, GitLab, Forgejo, or Gitea). Use whichever platform CLI (`gh`, `glab`, `tea`, etc.) or web workflow the repository adopts.

## Roles and Timing: Issue, Draft PR, and PR

| Artefact | Role | When to create or promote | When to skip |
| :--- | :--- | :--- | :--- |
| **Issue** | Shared anchor for *what* and *why* (defect, goal, scope boundaries, acceptance criteria) | Defects needing independent tracking/reproduction; non-trivial work requiring asynchronous alignment or splitting across multiple PRs/MRs | Trivial changes (typos, formatting, one-line fixes); self-contained single-PR changes; never require an issue before writing code |
| **Draft PR / MR** | Work-in-progress workspace signalling *not ready to merge* | Early direction or architecture feedback; running remote CI on unfinished work; scoped remote delivery from an automated workflow awaiting human review | Pure local iteration or local autonomous loops not needing remote visibility; completed, verified work that can open directly as Ready |
| **PR / MR (Ready)** | Reviewable, mergeable delivery unit carrying *how* and *evidence* | Cohesive change with passing checks, clean commits/title, and observed verification evidence; or a Draft PR/MR promoted by a human | Unfinished or unverified work, or autonomous promotion by an agent (marking ready and merging **MUST** stay human-gated) |

## Collaboration Preferences

- **MUST** treat a repository's native issue and PR/MR templates (for example under `.github/` or `.gitlab/`) as authoritative over the inline fallbacks below.
- **SHOULD** skip issues and keep only `Context` in the PR/MR description for trivial changes (typos, formatting passes, one-line fixes).
- **SHOULD** record approach, trade-offs, and actually observed verification commands and results in the PR/MR description or review thread; **MUST NOT** commit ad-hoc `specs/` folders unless the repository explicitly uses them.
- **MAY** conduct issue and PR/MR discussions in the target project's language (defaulting to British English, `en-GB`), while every commit entering the default branch, including PR/MR titles reused as squash commit titles, **MUST** be an English Conventional Commit.
- **SHOULD** default to Squash and merge for single-goal branches, use Rebase and merge for curated atomic commit series, and use Merge commits only when repository rules require preserving branch merge topology.
- **MUST** obey repository release policy: **MUST NOT** create platform releases when a repository opts out (for example, multi-component or multi-skill repositories using per-component Git tags), and where enabled, **MUST** publish only from a verified, pushed annotated tag with notes grounded in `CHANGELOG.md`.

## Inline Fallback Templates

Use these skeletons only when the target repository has no native templates. Omit empty optional sections.

### Pull or Merge Request

```markdown
<!-- Trivial change (typo, formatting, one-line fix)? Keep only Context and delete the rest. -->

## Context

<!-- State what changed, why, and link related issues (e.g. Refs: #123 or Fixes #123). -->

## Approach

<!-- Summarise the design, key changes, and notable trade-offs. -->

## Verification

<!-- Describe how the changes were verified (e.g. tests, linters, manual checks) and observed results. -->

## Breaking Changes

<!-- Omit this section if not applicable. State migration steps and rollback notes. -->
```

### Bug Report Issue

```markdown
<!-- Trivial defect? Keep only Summary and essential details, and delete the rest. -->

## Summary

<!-- Describe the defect concisely in 1-2 sentences. -->

## Steps to Reproduce

<!-- Provide minimal steps to reproduce the issue. -->

## Expected Behaviour

<!-- Describe what should happen. -->

## Actual Behaviour

<!-- Describe what actually happens, including exact error messages or logs with secrets redacted. -->

## Environment

<!-- Provide relevant environment details. -->

## Additional Context

<!-- Omit this section if not applicable. Add links, workarounds, or suspected root cause. -->
```

### Feature Request Issue

```markdown
<!-- Trivial request? Keep only Goal and delete the rest. -->

## Goal

<!-- Describe the problem, motivation, and desired outcome concisely. -->

## Scope

<!-- State what is in scope and explicitly out of scope (non-goals). -->

## Acceptance Criteria

<!-- List observable outcomes or constraints that define done. -->

## Additional Context

<!-- Omit this section if not applicable. Add proposed approach, links, or constraints. -->
```
