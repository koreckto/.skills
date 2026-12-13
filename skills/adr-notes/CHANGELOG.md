# Changelog

All notable changes to the `adr-notes` skill will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-13

### Added

- Sequential 4-digit ADR numbering (`.agents/notes/<NNNN>-<topic-kebab-case>.md` with matching `# ADR-<NNNN>: <short title>` headings) for stable `ADR-<NNNN>` referencing.
- Numbering and gap-mitigation guidance in `references/decision-guide.md`, covering monotonic allocation (including Git history checks to avoid reusing retired top IDs) and prohibiting renumbering or ID reuse.

### Changed

- Updated `SKILL.md`, `assets/adr-template.md`, and `references/decision-guide.md` so superseded decisions allocate a new numbered ADR (referencing `Supersedes ADR-<NNNN>`) before deleting the replaced note, while keeping `.agents/notes/` concise and treating gaps as expected.

## [1.0.0] - 2026-12-08

### Added

- Core skill entry point (`SKILL.md`) defining project-rule precedence, existing-note consultation workflow, three-part ADR creation gate, update/delete lifecycle rules, default-strict gatekeeping with explicit-override support, and revised MADR writing constraints.
- Canonical ADR template (`assets/adr-template.md`) for `.agents/notes/<topic-kebab-case>.md` files.
- Decision guide reference (`references/decision-guide.md`) covering qualifying vs. non-qualifying examples, explicit-override handling, consult/update/supersede/delete lifecycle practices, naming/section rules, and worked Good/Bad ADR examples.
- MIT License (`LICENSE`).
