# DEC-20: Markdown is the source of truth; PDFs are rendered at milestones

- **Status:** Accepted
- **Date:** 2026-11-30
- **Decided by:** Braulio (Project Lead)
- **Related:** DEC-09, TC-03, DEC-16

## Context

PDFs are needed for meetings and for external readers (strategic validation, DT-HRES researchers, stakeholders) who do not use Git. PDFs are poor input for AI sessions and, if edited independently, drift from the repository.

## Decision

All documentation is authored and maintained as Markdown in this repository. PDFs are rendered from Markdown only when a milestone is reached, are never edited by hand, and state the commit or version they were rendered from.

## Alternatives considered

- Maintaining PDFs in parallel: faster for presentations, but creates a second source of truth.

## Consequences

- AI sessions and Git diffs work on the real source.
- External readers receive PDFs only at milestones. Between milestones they can read the Markdown rendered by GitHub.
- The rendering tool is not chosen yet. It must satisfy TC-03 (open license, no paid dependency) and must be recorded as its own decision.
