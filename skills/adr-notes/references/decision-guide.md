# Decision Guide

Qualification criteria, explicit-override rules, lifecycle maintenance, numbering and gap mitigation, naming conventions, and worked examples for writing Architecture Decision Records (ADRs) in `.agents/notes/`.

## Qualifying vs. Non-Qualifying Decisions

Apply the three-part creation gate strictly so `.agents/notes/` stays focused on durable architectural trade-offs rather than duplicating commit diffs or inline comments.

| Candidate situation | Outcome | Rationale |
| :--- | :--- | :--- |
| Choosing an explicit lease-lock coordination boundary across `auth` and `worker` over a standard in-memory cache because multi-worker refresh races corrupt upstream tokens | Create ADR | Rejects an obvious default due to a non-obvious concurrency constraint, tempts future simplification, and spans modules |
| Replacing a standard library JSON encoder with a canonical serialiser across `api`, `signing`, and `audit` because signature verification requires deterministic key order and float formatting | Create ADR | Cross-boundary contract where naive cleanup back to `json.dumps` would silently break verification |
| Adding a retry guard around a single third-party endpoint that returns HTTP 200 on queued jobs | Leave in inline comment | Single-site constraint easily explained in a 1-2 line comment at the call site |
| Enforcing `from __future__ import annotations` ban, import order, or naming style | Leave to linter/skill | Already enforced mechanically or covered by style guides |
| Renaming internal predicates, exporting symbols from `__init__.py`, or adjusting unit test fixtures | Leave to diff/docstrings/tests | Routine implementation detail with no architectural trade-off |
| Adopting the sole runtime dependency supported by the deployment platform | Skip ADR | No viable competing alternative existed |

### Handling Explicit User Overrides

When a user explicitly asks to record a decision that fails one or more of the three gate conditions:

- **SHOULD** briefly state which gate criterion is missing and mention if an inline comment or docstring would normally be preferred, without blocking when the user explicitly confirms or insists on an ADR.
- **MUST** still enforce all template, conciseness, ASCII-default, and non-empty-section rules on the resulting note.

## Lifecycle: Consult, Update, Supersede, Delete

- **Consult before modifying**: Before refactoring module boundaries, changing persistence formats, altering concurrency models, or replacing core dependencies, inspect `.agents/notes/*.md` for governing trade-offs so intentional constraints are not accidentally removed.
- **Update in place**: When a recorded trade-off remains active but its scope, boundary names, or `Deferred` revisit trigger evolves, edit the existing file in the same change and keep its ADR number unchanged.
- **Supersede when flipped**: When a competing alternative replaces the previous choice (for example, a `Deferred` trigger fires and the team switches approaches), create a new numbered ADR (noting `Supersedes ADR-<NNNN>` in its context or outcome) and delete the superseded note in the same change so the retired ID stays tied to the original decision in Git history while `.agents/notes/` remains lean. Follow project `AGENTS.md` if the repository explicitly retains historical superseded ADRs with status markers instead.
- **Delete when obsolete**: When a recorded decision is removed outright (for example, an upstream defect is fixed or a module boundary disappears) and no ongoing trade-off remains to guard against accidental reversal, delete the note in the same change, retire its number, and rely on Git history for archival context.

## Numbering and Gap Mitigation

- **Sequential allocation**: Assign 4-digit zero-padded IDs starting at `0001` (expanding naturally beyond `9999` if ever needed). Pick the next ID as `highest assigned ID + 1` across existing `.agents/notes/*.md` files. When working inside a Git repository, **SHOULD** also inspect `.agents/notes/` history (for example, `git log --all --name-only --pretty=format: -- .agents/notes/`) so a recently deleted highest-numbered note is not accidentally reused.
- **Referencing**: Cite active or historical decisions by ID (for example, `ADR-0001`) in code comments, commit messages, pull requests, and other ADRs.
- **Accepting gaps to preserve stability**: Deleting obsolete or superseded notes intentionally leaves gaps in `.agents/notes/` (for example, `0001`, `0003`). Treat IDs as permanent identifiers rather than a contiguous count:
  - **MUST NOT** renumber surviving notes to close gaps, because renumbering silently breaks existing `ADR-<NNNN>` references.
  - **MUST NOT** reuse a retired number for a new decision, because old references would resolve to an unrelated rationale.
  - Rely on Git history when an archived decision behind a retired ID needs inspection. If a repository requires zero gaps on disk, override the delete lifecycle in project `AGENTS.md` to retain status-marked or archived files.

## Naming and Section Rules

- **Filenames**: Save as `.agents/notes/<NNNN>-<topic-kebab-case>.md` using a 4-digit zero-padded ID and lowercase ASCII (`a-z`, `0-9`, single hyphens `-`). Keep one distinct decision per file rather than bundling unrelated choices into one document.
- **Title (`# ...`)**: Match the filename ID using `# ADR-<NNNN>: <short title>`, stating the solved problem and chosen mechanism concisely (for example, `# ADR-0001: Coordinate OAuth token refresh via a shared lease lock`).
- **`## Context and Problem Statement`**: Keep to 2-3 sentences and explicitly name the affected modules, components, or boundaries.
- **`## Considered Alternatives`**:
  - List only viable alternatives that were seriously evaluated against the chosen option; omit out-of-scope ideas.
  - Format each alternative as a bold option bullet without a trailing period (`- **<option title>**`), followed by a nested bullet beginning with `Rejected:` or `Deferred:` and ending with a period.
  - Use `Deferred:` only for a genuinely viable alternative that is intentionally postponed, and always include a concrete `revisit when <trigger>`.
- **`## Decision Outcome`**:
  - Open with `Chosen option: "<title of the chosen option>", because <justification>.`, focusing on why the winner beat the alternatives without copying rejected-option lines verbatim.
  - Under `### Pros` and `### Cons`, describe only benefits and accepted risks of the chosen option.
  - Remove any empty subsection (`### Neutral and Follow-Ups` is omitted whenever there are no neutral consequences or concrete follow-ups; include an owner or issue link when a follow-up exists).

## Worked Examples

### Good Example

```markdown
# ADR-0001: Coordinate OAuth token refresh via a shared lease lock

## Context and Problem Statement

Both `api` request handlers and `sync` background jobs share upstream OAuth credentials stored by `auth.tokens`. Concurrent refresh attempts against the identity provider invalidate earlier refresh tokens immediately, causing cascading 401 failures across workers.

## Considered Alternatives

- **Refresh per process with local `asyncio.Lock`**
  - Rejected: Prevents concurrent refreshes within one process only, leaving multi-worker races unprotected.
- **Dedicated single-process token daemon**
  - Deferred: Adds an extra deployment unit and health-check surface; revisit when worker count exceeds 20 or cross-region failover is added.

## Decision Outcome

Chosen option: "Shared PostgreSQL advisory lease around token refresh", because it serialises refreshes across all `api` and `sync` workers using the database connection pool already required by `auth.tokens`.

### Pros

- Eliminates cross-worker refresh token invalidation without introducing new runtime services.
- Releases leases automatically when a worker connection drops unexpectedly.

### Cons

- Couples token refresh availability to PostgreSQL connectivity even when cached access tokens are still valid.
- Adds one extra database round-trip during the rare refresh path.

### Neutral and Follow-Ups

- Emit a metric on lease wait time above 500 ms (tracked in issue #142).
```

### Bad Example (Anti-Patterns)

```markdown
# Token Refresh 修复方案 (Missing ADR-NNNN prefix, non-ASCII prose, and vague title)

## Context and Problem Statement

We updated `src/auth/tokens.py` and `tests/test_tokens.py` to fix a bug. (Volatile file paths; fails to state affected module boundaries or the competing constraint)

## Considered Alternatives

- **Local lock**
  - Rejected: Bad. (Missing non-obvious cross-process rationale)
- **Microservice in Rust**
  - Rejected: Out of scope for this repo. (Out-of-scope idea padded into alternatives)
- **Redis cluster**
  - Deferred: Maybe later. (Missing concrete revisit trigger)

## Decision Outcome

Chosen option: "Advisory lock", because local lock only works in one process and Rust microservice is out of scope. (Repeats rejected-option reasons verbatim)

### Pros

- Local lock is simpler to read. (Describes a rejected alternative instead of the chosen option)

### Cons

- Harder to unit test `src/auth/tokens.py` lines 40-88. (Volatile line-number reference)

### Neutral and Follow-Ups

(Left empty instead of removing the section)
```
