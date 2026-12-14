---
name: adr-notes
description: Evaluates, consults, creates, updates, and deletes concise numbered Architecture Decision Records (ADRs) in .agents/notes/ using a revised MADR template. Use when the current context contains an architectural trade-off worth recording, before refactoring or changing module boundaries so intentional trade-offs are not reversed, or when a recorded premise changes or becomes obsolete.
license: MIT
metadata:
  author: Koreckto
  version: "1.1.1"
---

# ADR Notes

Maintains concise Architecture Decision Records (ADRs) in `.agents/notes/` for architectural trade-offs that are not self-explanatory in the code or may invite future debate.

## Precedence and Rule Levels

Project rules (`AGENTS.md`, `CONTRIBUTING.md`, or a repository standards file) override these defaults, including custom note directories, filename prefixes, or template sections. If a project rule weakens a `MUST`, flag the conflict and ask before applying it.

- **`MUST` / `MUST NOT`**: Non-negotiable structural, accuracy, and signal-to-noise requirements.
- **`SHOULD` / `SHOULD NOT`**: Strong default for conciseness and clarity. Deviations require a specific reason.
- **`MAY`**: Optional preference.

## Workflow

1. **Consult existing notes first**: Before refactoring or changing a module's design, or before creating a new note, inspect `.agents/notes/*.md` (when present) so intentional trade-offs are not reversed or duplicated, and note the highest assigned ADR number.
2. **Evaluate context candidates against the gate**:
   - **Create** `.agents/notes/<NNNN>-<topic-kebab-case>.md` **only** when a decision satisfies all three conditions:
     1. Rejects an obvious or standard alternative due to a non-obvious constraint or trade-off;
     2. Would likely tempt a future reader seeing only the code to question or "fix" it; and
     3. Crosses module boundaries or requires option comparison that a 1-2 line inline comment cannot capture.
   - **Update, supersede, or delete** a note in the same change **only** when a recorded decision is superseded or a governing premise behind a recorded trade-off changes.
   - **Skip by default** for routine implementation or code changes, rules already enforced by linters or skills, single-site workarounds, choices without a viable competing alternative, and incidental details (such as file paths, export lists, predicate wording, and test adjustments; leave those to inline comments, docstrings, and tests). If no candidate passes the gate, do not create a note—state briefly why candidates do not qualify and suggest inline comments or docstrings instead, unless the user explicitly asks to record a specific decision anyway.
3. **Draft from the template**: Create `.agents/notes/` if absent, allocate the next monotonic 4-digit ID (starting at `0001` and exceeding existing notes plus—when in a Git repository—retired IDs in `.agents/notes/` history), and write one concise note per distinct decision as `.agents/notes/<NNNN>-<topic-kebab-case>.md` using [the ADR template](assets/adr-template.md).
4. **Verify before finishing**: Check every writing rule below, verify that filename and title IDs match, confirm empty optional sections are removed, and confirm Markdown formatting is valid.

## Writing Rules

- **MUST** name new ADRs `.agents/notes/<NNNN>-<topic-kebab-case>.md` with a matching `# ADR-<NNNN>: <short title>` heading (4-digit zero-padded ID starting at `0001`).
- **MUST NOT** renumber existing ADRs or reuse retired IDs when notes are deleted or superseded (gaps are expected and keep `ADR-<NNNN>` references stable).
- **MUST** use ASCII characters by default in ADR titles and prose; use non-ASCII only when required by a proper name, quoted source term, or user-facing text.
- **MUST** describe the problem and context in 2-3 sentences under `## Context and Problem Statement`, making the scope explicit by naming affected modules, components, or boundaries.
- **MUST** list rejected or postponed alternatives under `## Considered Alternatives` as bold option bullets without a trailing period (`- **<option title>**`), each with a nested bullet giving a one-line `Rejected: <short reason>.` or—only for a viable option intentionally postponed with a concrete revisit trigger—`Deferred: <short reason>; revisit when <trigger>.`; **MUST NOT** list out-of-scope ideas.
- **MUST** state `Chosen option: "<title>", because <justification>.` in `## Decision Outcome`, explaining why the chosen option won over the considered alternatives without repeating rejected-option reasons.
- **MUST** describe only the chosen option in `### Pros` and `### Cons`, not the rejected alternatives.
- **MUST** remove empty sections, and **SHOULD** keep `### Neutral and Follow-Ups` only for genuine neutral consequences or concrete follow-up actions (including an owner or issue when applicable).
- **SHOULD** omit volatile implementation details (line numbers, exhaustive file lists, test counts) so notes stay durable across routine edits.

## Routing

| Task | Guide |
| :--- | :--- |
| Qualification boundaries, numbering and gap mitigation, explicit-override handling, lifecycle, worked Good/Bad ADRs | [Decision Guide](references/decision-guide.md) |
| Revised MADR template for `.agents/notes/<NNNN>-<topic-kebab-case>.md` | [ADR Template](assets/adr-template.md) |
