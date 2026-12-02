# DEC-25: DOCUMENTED evidence label

- **Status:** Accepted
- **Date:** 2026-12-02
- **Decided by:** Braulio (Project Lead), approved 2026-12-02; drafted by Claude
- **Related:** DEC-22, DEC-17

## Context

DEC-22 requires every claim about DT-HRES-S to be `VERIFIED` (path and commit) or labeled `ASSUMPTION`. Some facts about the bench exist only in team documents, such as the paper draft, and cannot be checked against code or hardware yet. Labeling them `ASSUMPTION` hides that a source exists, and labeling them `VERIFIED` overstates the evidence.

## Decision

Add a third label, `DOCUMENTED`: a statement found in a team document, cited with the source ID from `docs/sources.md`, the page or table, and the date, and not checked against code or hardware. DEC-22 is not changed; `DOCUMENTED` sits between `VERIFIED` and `ASSUMPTION`.

## Alternatives considered

- Keep two labels: simpler, but forces a false choice for facts that come from the paper.

## Consequences

- `CLAUDE.md`, `docs/ai-workflow.md` and the review checklist name the three labels.
- Every `DOCUMENTED` statement depends on an entry in `docs/sources.md`. When the source changes, its statements are re-checked.
- A `DOCUMENTED` statement is never enough to propose an integration contract (DEC-17); it must be verified first.
