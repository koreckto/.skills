# Changelog

All notable changes to the `adr-notes` skill will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-08

### Added

- Core skill entry point (`SKILL.md`) defining project-rule precedence, existing-note consultation workflow, three-part ADR creation gate, update/delete lifecycle rules, default-strict gatekeeping with explicit-override support, and revised MADR writing constraints.
- Canonical ADR template (`assets/adr-template.md`) for `.agents/notes/<topic-kebab-case>.md` files.
- Decision guide reference (`references/decision-guide.md`) covering qualifying vs. non-qualifying examples, explicit-override handling, consult/update/supersede/delete lifecycle practices, naming/section rules, and worked Good/Bad ADR examples.
- MIT License (`LICENSE`).
