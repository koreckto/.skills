# Changelog

All notable changes to the `python-code-style` skill will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.4] - 2026-12-18

### Changed

- Unified all module-level constants (public and internal `_UPPER_SNAKE_CASE`) at the top of the module after imports in `references/style-rules.md` (keeping import-time dependency order and internal `_` helper placement unchanged), ordering public constants before `_` ones.
- Added optional domain-based grouping for larger top-level constant blocks (keeping small blocks flat) and permitted short domain label comments under `### Comments`.
- Clarified function-local versus class-local constant folding (`ClassVar` or immutable containers per `RUF012`) and updated the `# Good` / `# Bad` examples.

## [1.1.3] - 2026-12-15

### Added

- Version-independent `MUST NOT` rule in `references/language-rules.md` forbidding `return`, `break`, or `continue` in `finally` blocks (PEP 765 / `B012`).

### Changed

- Replaced the redundant `Unavailable` column in `references/version-compatibility.md` with concise `Deprecated or superseded` entries for Python 3.11–3.15, removed the duplicate `< 3.15` `encoding=` note (already covered in `references/language-rules.md`), and updated the verification date.
- Normalized five embedded or scope-inverted prohibition clauses in `references/language-rules.md`, `references/style-rules.md`, and `references/testing-rules.md` to use explicit `MUST`, `MUST NOT`, and `SHOULD NOT` keywords.

## [1.1.2] - 2026-12-10

### Changed

- Reframed template rule comments to state why each rule is selected or ignored, and re-aligned the `select`, `ignore`, and `per-file-ignores` comment columns.
- Moved `future-annotations = false` below `ignore` with a comment explaining that `TC` fixes quote annotations instead of `from __future__ import annotations`.
- Simplified the `conftest.py` block to the same rule set as `tests/**`.
- Corrected the `flake8-tidy-imports` guidance: disallowing relative imports needs `TID252` in `select` plus `ban-relative-imports = "all"`. Relative imports stay allowed by default, and the template adds no default `extend-exclude`.

## [1.1.1] - 2026-12-08

### Changed

- Applied title case to H1–H3 headings in the reference guides.

## [1.1.0] - 2026-12-07

### Added

- Dedicated testing reference (`references/testing-rules.md`) defining anti-test-slop review rules across test necessity and signal, independent oracles and strong assertions, mock/fake discipline (`autospec`/`spec_set`, avoiding private-helper patching), isolation and determinism (`tmp_path`, `monkeypatch`, no real sleeps), DAMP fixture and parameterization hygiene, async testing (`AsyncMock`, `CancelledError` propagation), naming/annotations, and `tests/**` / `conftest.py` Ruff blind spots.

### Changed

- Updated `SKILL.md` metadata (`version: "1.1.0"`), trigger description, Ruff test blind-spot summary, and task routing to include `references/testing-rules.md`.
- Updated `references/language-rules.md` to delegate testing rules to `references/testing-rules.md`, align `S105`-`S108` and `S311` test ignore references, and allow `# NOCHECK: <reason>` on the preceding line for line-length-constrained inline suppressions.

## [1.0.0] - 2026-11-20

### Added

- Core skill entrypoint (`SKILL.md`) defining rule precedence (`MUST` / `MUST NOT`, `SHOULD` / `SHOULD NOT`, `MAY`), Ruff adoption and execution workflow, intentional template choices and blind spots, and task routing.
- Shared Ruff configuration template (`assets/pyproject.ruff.toml`) with `docstring-code-format`, curated lint rules and ignores, scoped `tests/**` and `conftest.py` per-file ignores, `TID251` ban on `from __future__ import annotations`, quoted type-checking annotations, and Google docstring convention.
- Style rules reference (`references/style-rules.md`) covering relative internal/public object classification, module layout and import-time purity, package-boundary `__init__.py` re-exports, naming conventions, formatting remainders, Google-style docstrings and public model field documentation, comments, and code examples.
- Language rules reference (`references/language-rules.md`) covering non-mechanical typing and `TYPE_CHECKING` safety, immutable data modelling (`@dataclass(frozen=True, slots=True)`, `frozendict`, `sentinel`), function and parameter design, structural pattern matching, comprehension budgets, async safety (`TaskGroup`, `timeout`, `to_thread`), exception handling, explicit text I/O encoding, `pathlib` hygiene and traversal protection (`is_relative_to()`), isolated unit testing, security and lazy logging, performance, and coded inline suppressions with reasons.
- Python version compatibility reference (`references/version-compatibility.md`) with minimum-version detection precedence, cumulative Python 3.11-3.15 feature matrix (`py311`-`py315`), and compatibility patterns (`_compat.py` guards, PEP 649 vs. quoted forward references, and version-marked examples).
- MIT License (`LICENSE`).

### Changed

- Refined `references/style-rules.md` guidance for module-level constant placement, local scoping, utility module naming, and internal constant conventions.
