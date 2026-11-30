# DEC-22: DT-HRES-S is read-only for AI sessions

- **Status:** Accepted
- **Date:** 2026-11-30
- **Decided by:** Braulio (Project Lead), approved 2026-11-30; drafted by Claude
- **Related:** DEC-13, TC-04, DEC-17

## Context

All team members have direct access to the DT-HRES-S repository. TC-04 and DEC-13 define the separation between repositories as a boundary of ownership and maintenance, not only an organizational convention.

## Decision

AI sessions may read DT-HRES-S but never write to it. Findings about DT-HRES-S must cite `path:line` and the commit inspected, or be labeled `ASSUMPTION`. Changes to DT-HRES-S are made by people, in that repository, under its own process.

## Alternatives considered

- Unrestricted AI access to both repositories: faster, but risks accidental changes to a system owned and maintained independently.

## Consequences

- Safer integration work (Workstream D) with auditable evidence.
- Open question for Workstreams B and D: reference DT-HRES-S through a pinned version (for example a Git submodule) or a local read-only clone. Must be reconciled with "without duplicating it" in TC-04.
