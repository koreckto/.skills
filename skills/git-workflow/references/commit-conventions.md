# Commit Conventions

Conventional Commits 1.0.0 specification, scope and language rules, concise body and footer discipline, trailers, atomic staging, signing requirements, and worked commit examples.

## Conventional Commits Format

Every commit message follows the Conventional Commits 1.0.0 grammar:

```text
<type>[optional (<scope>)][optional !]: <description>

[optional body]

[optional footer(s)]
```

- Use `!` immediately before `:` (for example, `feat(cli)!: ...`) and/or a `BREAKING CHANGE:` footer whenever a commit introduces an incompatible API, CLI, configuration, or behaviour change.

### Commit Types

| Type | Purpose | Boundary guidance |
| :--- | :--- | :--- |
| `feat` | New user-facing capability or behaviour | Use when consumers gain new functionality; internal restructuring stays `refactor` |
| `fix` | Defect correction | Use for broken behaviour in production code or user-facing artefacts; test-only fixes use `test` |
| `docs` | Documentation changes only | Covers READMEs, reference guides, comments, and changelogs without runtime changes |
| `refactor` | Internal restructuring without behaviour change | Preserves external behaviour; pure whitespace or formatting belongs in `style` |
| `test` | Adding or updating tests only | Covers test suites and fixtures with no production logic change |
| `perf` | Performance improvement without behaviour change | Reserved for measurable speed, memory, or latency improvements |
| `build` | Build system or dependency changes | Covers packaging, lockfiles, compilers, and task runners; CI pipelines use `ci` |
| `ci` | CI/CD pipeline or workflow configuration | Covers pipeline definitions, runner setup, and automated check workflows |
| `chore` | Maintenance tasks that do not modify `src` or `test` logic | Covers repo hygiene, `.gitignore`, or lint configuration that is neither `build` nor `ci` |
| `style` | Formatting or whitespace changes with no semantic impact | Covers lint formatting passes; structural code cleanup belongs in `refactor` |
| `revert` | Reverts a previous commit | Reference the reverted commit SHA in the body |

### Scope Conventions

- **SHOULD** keep scopes short, lowercase ASCII matching a module, package, directory, or skill name (for example, `feat(git-workflow): ...`, `fix(auth): ...`).
- **SHOULD** omit the scope for repository-wide changes or edits spanning multiple unrelated components (for example, `chore: ignore local agent plans`).

## Language Policy

- **MAY** write commits in the target project's established language convention; when a project has no stated preference, default to British English (`en-GB`).
- **MUST** write all commits merged into the default branch in English. If feature-branch work used another project language, tidy or rewrite the commits into English before merging, or supply an English commit message when performing a squash merge.

## Subject Line Rules

- **MUST** use imperative present tense in English (`add`, `fix`, `remove`, `prevent`—never `added`, `fixes`, `removing`). When following another project language, use the same concise action-oriented form.
- **MUST** start the description with a lowercase letter after the colon and space (except proper nouns or acronyms) and omit any trailing period.
- **SHOULD** keep the subject line to 50 characters or fewer; **MUST NOT** exceed 72 characters.

## Body and Footer Rules

- **SHOULD** keep a commit single-line whenever the subject line alone is clear and self-contained. Add a body **only when necessary**.
- **SHOULD** separate the body from the subject with one blank line and wrap prose around 72 characters (excluding URLs, file paths, and code snippets).
- **SHOULD** focus the body on **why** the change is needed and any non-obvious constraints or trade-offs rather than narrating the diff. Keep explanations brief and **prefer concise clauses** (such as `because ...`, `so that ...`, `to avoid ...`); short bullet points are welcome for structured multi-point changes.
- **MUST** document breaking changes using `!` in the header and/or a `BREAKING CHANGE: <impact and migration steps>` footer.

### Trailers

- Append structured trailers cleanly with `git commit --trailer "<Token>: <Value>"` (Git 2.32+).
- Link issues with `Refs: #123` for context or partial progress, and use `Fixes #123` (or `Closes #123`) **only** when the commit fully resolves the issue.
- For commits with substantial AI involvement, you **MAY** add `Assisted-by: <agent> (model: <model>, supervised|autonomous)`:
  - Use `supervised` only when human-authored or reviewed line by line; use `autonomous` otherwise.
  - Omit `Assisted-by:` for trivial spelling or formatting edits unless repository policy requires it.
- **MUST NOT** disguise AI disclosure as `Co-authored-by:`, and **MUST NOT** fabricate or strip legitimate authorship trailers. Include `Co-authored-by:` only for genuine human co-authors when permitted by project rules.
- **MUST NOT** add `Signed-off-by:` (DCO) as an AI agent; only human contributors may legally certify a Developer Certificate of Origin.

## Atomicity, Selective Staging, and Signing

- **SHOULD** keep each commit atomic—one logical change per commit. Separate pure formatting (`style`) or pure restructuring (`refactor`) from functional changes (`feat` or `fix`).
- **MUST** stage changes selectively (`git add <path>` or `git add -p`) and inspect `git diff --cached` before committing; verify that each commit leaves the tree buildable and passing relevant checks.
- **MUST NOT** bypass commit signing (`git commit --no-gpg-sign`, `-c commit.gpgsign=false`, or altering `commit.gpgsign`) when signing is required or configured. If signing fails, abort the commit and report the error.

## Worked Examples

### Single-Line Commit

```text
chore: ignore local agent plans
```

### Concise Clause Body

```text
fix(sync): require --force-if-includes on lease pushes

Reject force pushes when local tracking refs lag behind unmerged remote commits, so that concurrent updates are not overwritten silently.
```

### Structured Multi-Point Body

```text
feat(git-workflow): add skill entry point and reference guides

- Add platform-agnostic Git Core guides for safety, commits, sync, tags, and worktrees
- Add GitHub collaboration guide and generic starter templates
- Register the skill in README.md and lint configurations
```

### Breaking Change and Revert

```text
feat(cli)!: remove legacy --no-check flag

BREAKING CHANGE: Replace `--no-check` with explicit configuration in `.rumdl.toml`.
Refs: #84
```

```text
revert: feat(sync): cache remote HEAD locally

Reverts commit 4a19d2e8b1c0 because stale cached refs broke default-branch detection after repository rename.
```

### Anti-Patterns (Bad Examples)

- `Updated files.` — Vague, past tense, trailing period, missing type.
- `feat(Parser): Add new parser and fix unrelated CI typo and reformat README.` — Capitalised scope/description, trailing period, exceeds 72 characters, mixes unrelated changes.
- Adding a three-paragraph diff narration to a trivial `docs: fix typo in README` commit instead of keeping it single-line.
- Running `git commit -c commit.gpgsign=false` after a GPG agent timeout instead of aborting and reporting the signing failure.
- Adding `Signed-off-by:` as an AI agent or mislabelling AI assistance as `Co-authored-by:`.
