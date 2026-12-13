# .skills

An [Agent Skills](https://agentskills.io/home) collection for Koreckto projects.

## Available Skills

| Skill                                                    | Version | Compatibility                         | Description                                                                                                                                        |
| :------------------------------------------------------- | :------ | :------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`adr-notes`](skills/adr-notes/SKILL.md)                 | 1.1.0   | —                                     | Evaluates, consults, creates, updates, and deletes concise numbered Architecture Decision Records (ADRs) in `.agents/notes/` using a revised MADR template. |
| [`git-workflow`](skills/git-workflow/SKILL.md)           | 1.0.0   | Git 2.32+ (`gh` optional)             | Linear-history Git standard and GitHub workflow covering Conventional Commits, safe sync, annotated SemVer tags, worktrees, structured issues and pull requests, two-mode agent autonomy, and strict guardrails. |
| [`python-code-style`](skills/python-code-style/SKILL.md) | 1.1.2   | Python 3.11+, Ruff (`uv` recommended) | Shared Python coding standard pairing a strict Ruff template with non-mechanical style, language, testing, and version-compatibility review rules. |

Key resources bundled with `adr-notes`:

- [Skill entry point](skills/adr-notes/SKILL.md) and [changelog](skills/adr-notes/CHANGELOG.md)
- [ADR template](skills/adr-notes/assets/adr-template.md)
- Reference guide: [decision guide](skills/adr-notes/references/decision-guide.md)

Key resources bundled with `git-workflow`:

- [Skill entry point](skills/git-workflow/SKILL.md) and [changelog](skills/git-workflow/CHANGELOG.md)
- Git Core template: [commit message template](skills/git-workflow/assets/gitmessage.txt)
- Git Core reference guides: [safety and guardrails](skills/git-workflow/references/safety-and-guardrails.md), [commit conventions](skills/git-workflow/references/commit-conventions.md), [branching and sync](skills/git-workflow/references/branching-and-sync.md), [tagging and releases](skills/git-workflow/references/tagging-and-releases.md), and [Git worktrees](skills/git-workflow/references/worktrees.md)
- GitHub starter templates: [pull request template](skills/git-workflow/assets/pull-request-template.md), [bug report issue template](skills/git-workflow/assets/issue-bug-report.md), and [feature request issue template](skills/git-workflow/assets/issue-feature-request.md)
- GitHub reference guide: [GitHub workflow](skills/git-workflow/references/github-workflow.md)

Key resources bundled with `python-code-style`:

- [Skill entry point](skills/python-code-style/SKILL.md) and [changelog](skills/python-code-style/CHANGELOG.md)
- [Ruff configuration template](skills/python-code-style/assets/pyproject.ruff.toml)
- Reference guides: [style rules](skills/python-code-style/references/style-rules.md), [language rules](skills/python-code-style/references/language-rules.md), [testing rules](skills/python-code-style/references/testing-rules.md), and [version compatibility](skills/python-code-style/references/version-compatibility.md)

## Installation and Usage

### Skills CLI

Requires Node.js 22.20 or later.

```bash
# Preview available skills without installing
npx skills add koreckto/.skills --list

# Install a skill into the current project
npx skills add koreckto/.skills --skill <skill-name>

# Install globally for your user across projects
npx skills add koreckto/.skills --skill <skill-name> -g

# Target a specific agent (for example OpenCode or Claude Code)
npx skills add koreckto/.skills --skill <skill-name> -a opencode
```

### GitHub CLI

Requires GitHub CLI v2.90.0 or later.

```bash
# Inspect a skill before installing
gh skill preview koreckto/.skills <skill-name>

# Install into the current repository (pass --scope user for global use)
gh skill install koreckto/.skills <skill-name>
```

### Manual Installation

Clone this repository and copy or symlink the chosen directory under `skills/` into your project or user skills directory, such as `.agents/skills/` or a client-specific path like `.opencode/skills/` or `.claude/skills/`.

### How Skills Load

Compatible agents load skills through progressive disclosure as defined in the [Agent Skills specification](https://agentskills.io/specification):

1. **Discovery**: Load only each skill's `name` and `description` at startup.
2. **Activation**: Read the full `SKILL.md` when a task matches the description or when invoked directly (for example `/python-code-style`).
3. **Execution**: Load files in `references/`, `assets/`, or `scripts/` only when the task calls for them.

## Updating Skills

### Updating via Skills CLI

Check for available upstream updates and apply them with `npx skills`:

```bash
npx skills check
npx skills update <skill-name>
```

Pass `-g` to update globally installed skills.

### Updating via GitHub CLI

Preview or apply updates using the source metadata recorded during installation:

```bash
gh skill update --dry-run
gh skill update <skill-name>
```

Use `gh skill update --all` to update every installed skill. Skills installed with `--pin` are skipped until reinstalled or updated with `--unpin`.

### Updating Manual Copies

Run `git pull` in your local clone and re-copy the updated `skills/<skill-name>/` directory to your target skills path. Symlinked installations reflect pulled changes immediately.

## Contributing

See [the contributing guide](CONTRIBUTING.md) for skill authoring conventions, versioning rules, and local validation checks.

## Licence

This repository and its bundled skills are licensed under the [MIT License](LICENSE) unless stated otherwise inside an individual skill directory.
