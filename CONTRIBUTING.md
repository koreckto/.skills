# Contributing

Guidelines for adding, updating, and validating skills in this repository.

## Development Setup

This repository uses the following tools and conventions for documentation and configuration checks:

- `rumdl` for Markdown linting ([`.rumdl.toml`](.rumdl.toml))
- `cspell` for British English (`en-GB`) spellchecking ([`.cspell.json`](.cspell.json))
- `tombi` for TOML formatting and linting ([`.tombi.toml`](.tombi.toml))
- Editor defaults in [`.editorconfig`](.editorconfig) (`utf-8`, `lf` line endings, final newline)

You can install and run these tools with whichever package manager or runtime you prefer. Optionally, if you use `mise`, [`.mise.toml`](.mise.toml) and `mise.lock` declare matching tool versions that can be installed with:

```bash
mise install
```

## Skill Specification

All skills follow the [Agent Skills specification](https://agentskills.io/specification) and these repository conventions:

- **Directory and name**: Place each skill in `skills/<skill-name>/`. The directory name must match the `name` field in `SKILL.md` (1–64 characters, lowercase ASCII letters `a-z`, digits `0-9`, and single hyphens `-`, without leading, trailing, or consecutive hyphens).
- **`SKILL.md` YAML front matter**:
  - Required: `name` and `description` (1–1024 characters explaining what the skill does and when an agent should activate it).
  - Recommended repository fields: `compatibility` (when runtime prerequisites exist), `license` (for example `MIT`), and `metadata` with `author: Koreckto` and `version` (`"MAJOR.MINOR.PATCH"`).
- **Progressive disclosure**: Keep `SKILL.md` concise (under 500 lines) as the entry point and task routing guide. Place detailed rules in `references/`, templates or static files in `assets/`, and executable helpers in `scripts/`, keeping relative file references one level deep from `SKILL.md`.
- **Per-skill changelog and licence**: Maintain a `CHANGELOG.md` based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/spec/v2.0.0.html), alongside a `LICENSE` file in the skill directory.

## Documentation Style

Use title case for H1–H3 headings and sentence case for H4–H6 headings. Table headers use sentence case.

- **Title case**: capitalize major words; keep articles, coordinating conjunctions, and the short prepositions listed in [`.rumdl.toml`](.rumdl.toml) lowercase. Capitalize both parts of hyphenated compounds (for example, `Neutral and Follow-Ups`) and the first word after a colon (for example, `Terms: Internal and Public Objects`).
- **Sentence case**: capitalize the first word and proper nouns only.
- Keep official product names, acronyms, code identifiers, paths, and commands exactly as they appear. Titles of external works keep their original capitalization.
- Do not end headings with a period. Question marks are fine for question headings.
- Add genuine exceptions to `ignore-words` in [`.rumdl.toml`](.rumdl.toml) instead of disabling MD063. `# .skills` and the ADR template are existing exceptions.
- `MD063` checks H1–H3 automatically. H4–H6 sentence case is reviewed manually for now; add an MD063-only sentence-case pass when the first H4 heading is added.

Examples:

- `## Available Skills`
- `### Installing a Pinned Version`
- `### Date, Time, and I/O`
- `### Neutral and Follow-Ups`
- `#### Verify real behaviour`

## Adding a New Skill

1. Create `skills/<skill-name>/` with `SKILL.md`, `CHANGELOG.md` (initial release `1.0.0`), `LICENSE`, and any `references/`, `assets/`, or `scripts/` directories.
2. Add the skill to the **Available Skills** table in [`README.md`](README.md).
3. Run the validation commands under [Quality Checks](#quality-checks).

## Updating an Existing Skill

1. Update `SKILL.md` and any affected files in `references/`, `assets/`, or `scripts/`.
2. Bump `metadata.version` in `SKILL.md` YAML front matter using Semantic Versioning:
   - `MAJOR` for incompatible or breaking changes to rules, behaviour, or prerequisites.
   - `MINOR` for backwards-compatible additions such as new reference guides or rule groups.
   - `PATCH` for clarifications, typo fixes, or non-breaking refinements.
3. Document the changes in `skills/<skill-name>/CHANGELOG.md` under a new version heading and ISO date (`YYYY-MM-DD`).
4. Update [`README.md`](README.md) if the version, compatibility requirements, description, or bundled resource links changed.
5. Run the validation commands under [Quality Checks](#quality-checks).
6. After the change is merged, create and push an annotated `<skill-name>/v<version>` tag. This repository does not publish GitHub Releases. See [Versioning and Tagging](#versioning-and-tagging).

## Versioning and Tagging

Each skill is versioned independently. The version in `SKILL.md` `metadata.version`, the matching entry in the skill's `CHANGELOG.md`, and the version in the README table are the source of truth. Git tags are only a pinning mechanism.

### Tag Format

Use one annotated tag per skill version:

- Stable: `<skill-name>/v<MAJOR>.<MINOR>.<PATCH>`, for example `python-code-style/v1.1.0`.
- Pre-release: `<skill-name>/v<MAJOR>.<MINOR>.<PATCH>-<alpha|beta|rc>.<N>`, for example `python-code-style/v1.2.0-rc.1`.

The `<skill-name>` must match the directory name and the `name` field in `SKILL.md`. Do not create repository-wide `vX.Y.Z` tags or GitHub Releases; `gh skill` resolves the latest repository release rather than a skill tag, so a repository-level release would not represent an individual skill version.

### Version Consistency

Before tagging, all of the following must match the tag version:

- `metadata.version` in `skills/<skill-name>/SKILL.md`.
- The `## [X.Y.Z] - YYYY-MM-DD` heading in `skills/<skill-name>/CHANGELOG.md`.
- The version in the README **Available Skills** table, when the skill is listed.

Bump the version using the existing SemVer rules: `MAJOR` for incompatible or breaking changes to rules, behaviour, or prerequisites; `MINOR` for backwards-compatible additions; `PATCH` for clarifications, typo fixes, and non-breaking refinements. Pre-release versions are for validation only; a final release must not reuse a published version.

### Creating a Tag

Tag the final commit on `master` whose tree contains the version bump, changelog entry, and README update:

```bash
git switch master
git pull --ff-only
git tag -a python-code-style/v1.1.0 -m "python-code-style v1.1.0"
git cat-file -t python-code-style/v1.1.0   # must print "tag"
git push origin python-code-style/v1.1.0
```

- Use annotated tags (`-a`); use `-s` when a signing key is configured. Do not use lightweight tags.
- Push only the tag being released; do not use `git push --tags`.
- Tags are immutable once pushed. Do not move, delete, or force-push a tag; publish a new `PATCH` version instead.

### Installing a Pinned Version

This repository does not publish GitHub Releases. Without an explicit version, `gh skill` and `npx skills` install and update from the default branch. Pin a tag when a fixed snapshot is required:

```bash
gh skill install koreckto/.skills python-code-style@python-code-style/v1.1.0
npx skills add koreckto/.skills@python-code-style/v1.1.0
```

Each skill has its own tag namespace, so tags for different skills can coexist and can use the same version number.

## Quality Checks

Run these checks locally before committing changes:

- **Markdown** (ATX headings, unique headings across a file, single top-level heading on line 1, no inline HTML, fenced code blocks, H1–H3 title case):

  ```bash
  rumdl check .
  ```

  `MD013` (line length) and `MD076` (list item spacing) are disabled in `.rumdl.toml` to match the repository's existing policy.

- **Spelling** (`en-GB`; add genuine technical or project terms to `"words"` in `.cspell.json` rather than adding inline ignore comments):

  ```bash
  cspell "*.md" "skills/**/*.md"
  ```

- **TOML**:

  ```bash
  tombi format --check
  tombi lint
  ```

If you installed the toolchain via `mise`, prefix commands with `mise exec --` (or activate `mise` in your shell).
