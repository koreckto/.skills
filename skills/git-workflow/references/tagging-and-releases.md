# Tagging and Releases

Semantic Versioning 2.0.0 rules, tag namespaces, pre-tag consistency verification, annotated and signed tag discipline, single-tag pushes, and immutability guarantees for Git Core.

## Semantic Versioning 2.0.0

Version numbers follow `MAJOR.MINOR.PATCH[-<pre-release>]`:

| Segment | When to increment | Examples |
| :--- | :--- | :--- |
| `MAJOR` | Incompatible or breaking changes to contracts, behaviour, CLI, or prerequisites | `1.2.0` to `2.0.0` |
| `MINOR` | Backwards-compatible additions such as new features, guides, or rule groups | `1.0.0` to `1.1.0` |
| `PATCH` | Backwards-compatible bug fixes, clarifications, typo fixes, or non-breaking refinements | `1.1.0` to `1.1.1` |

- **Pre-release identifiers**: Common examples include `-alpha.N`, `-beta.N`, and `-rc.N` (for example, `1.2.0-rc.1`). **If a repository defines its own local convention for valid SemVer pre-release identifiers, follow the repository's local convention rather than restricting to those three examples.**
- **Pre-release lifecycle**: Pre-release versions are for validation only; a final release **MUST NOT** reuse a previously published version number.

## Tag Namespaces

Follow the repository's `CONTRIBUTING.md` or release policy strictly:

- **Single-package repositories**: Use `vX.Y.Z` (or `vX.Y.Z-<pre-release>`).
- **Monorepos or multi-component/multi-skill repositories**: Use `<component>/vX.Y.Z` (for example, `git-workflow/v1.0.0`), matching the component directory and manifest name.
- **MUST NOT** mix namespaces or create repository-wide `vX.Y.Z` tags in a per-component repository.

## Pre-Tag Consistency Check

Before creating a release tag on the target commit, verify that the version matches across every source of truth in that commit's tree:

- Package or skill metadata manifest (such as `pyproject.toml`, `package.json`, or `SKILL.md` `metadata.version`).
- Changelog heading (`## [X.Y.Z] - YYYY-MM-DD` in `CHANGELOG.md`).
- Repository index tables (such as `README.md`), when applicable.

## Annotated Tag Discipline

- **MUST** create annotated tags (`-a`), or signed annotated tags (`-s`) when a signing key is configured; **MUST NOT** create lightweight tags (`git tag <name>` without `-a` or `-s`).
- **MUST NOT** bypass tag signing (`--no-sign`, `-c tag.gpgsign=false`, or altering `tag.gpgsign`) when signing is required or configured. If tag signing fails, abort and report the error to the user.
- **MUST** verify that the created tag object is an annotated tag before pushing:

  ```bash
  git tag -a <tag> -m "<tag-summary>"
  git cat-file -t <tag>   # must output "tag"
  ```

## Single-Tag Push and Immutability

- **MUST** obtain explicit user request and confirmation before creating or pushing any tag.
- **MUST** push only the specific release tag; **MUST NOT** run `git push --tags` (which pushes unrelated local tags inadvertently):

  ```bash
  git push origin <tag>
  ```

- **MUST NOT** move, delete, or force-push an already-published tag. Tags are immutable once pushed; if a release contains an error, publish a new `PATCH` version instead.
- For hosting-platform release objects (such as GitHub Releases vs. Git tags), see [GitHub Workflow](github-workflow.md).
