# Changelog

All notable changes to the `git-workflow` skill will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-10

### Added

- Core skill entry point (`SKILL.md`) defining a 5-tier local-overrides-global precedence chain (including `AGENTS.local.md`), two-mode agent autonomy (`Human-Driven` default and `SDD Draft-Autonomous`), cross-mode safety guardrails, a five-step default workflow, and single-level routing grouped into Git Core and GitHub layers.
- Git Core reference guides covering cross-mode invariants, permission matrices, and community collaboration principles (`references/safety-and-guardrails.md`), Conventional Commits 1.0.0, atomic staging, and trailers including optional `Assisted-by:` (`references/commit-conventions.md`), branch lifecycle and linear synchronisation (`references/branching-and-sync.md`), SemVer 2.0.0 and annotated tags (`references/tagging-and-releases.md`), and parallel isolation (`references/worktrees.md`).
- Reusable Git commit message template (`assets/gitmessage.txt`) with optional `Assisted-by:` trailer hint.
- GitHub collaboration reference guide (`references/github-workflow.md`) covering two-mode `gh` CLI permissions, structured issue requirements and pull request design/verification descriptions with a trivial fast path, draft pull request gates, and generic starter templates for pull requests (`assets/pull-request-template.md`), bug reports (`assets/issue-bug-report.md`), and feature requests (`assets/issue-feature-request.md`).
- MIT License (`LICENSE`).
