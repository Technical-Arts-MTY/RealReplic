# DEC-18: One record per decision; `decisions.md` is the index

- **Status:** Accepted
- **Date:** 2026-11-30
- **Decided by:** Braulio (Project Lead)
- **Related:** TC-05, DEC-16

## Context

TC-05 requires each technology choice and its reason to be recorded in `docs/decisions.md`. Four developers working in parallel, each with independent AI sessions, would all append to one file and generate constant merge conflicts.

## Decision

`docs/decisions.md` remains the register and the single place to find any decision (its role under TC-05). Each new decision has its own file `docs/decisions/DEC-NN-slug.md` with its reasoning. The register row and the record are added in the same PR.

## Alternatives considered

- A single `decisions.md` containing everything: simplest, but conflict-prone under parallel work.

## Consequences

- Fewer merge conflicts; decisions can be linked and superseded individually.
- Slight deviation from the literal wording of TC-05. The intent (every decision and its reason is recorded and findable) is preserved.
- DEC-01 to DEC-17 stay as index rows referencing Brief B until someone converts them into records.
