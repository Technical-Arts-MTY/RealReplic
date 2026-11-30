# DEC-19: Normative documents in English, deliberative documents in Spanish

- **Status:** Accepted
- **Date:** 2026-11-30
- **Decided by:** Braulio (Project Lead)
- **Related:** DEC-20

## Context

Presentations are in English to share them with external parties, internal documentation was in Spanish, and everything in the GitHub repositories is in English. Internal Spanish documentation feeds English code, and independent AI sessions translate technical terms inconsistently.

## Decision

- Normative documents (consumed by code, AI sessions, or external readers) are written in English: specs, schemas, decision records, glossary, `CLAUDE.md`, README files.
- Deliberative documents (workstream deliverables, meeting notes) may be written in Spanish and live under `docs/workstreams/`.
- Canonical technical terms stay in English in all documents and are listed in `docs/glossary.md`.

## Alternatives considered

- Everything in Spanish except code: lower writing cost, but requires translating for external audiences and makes the glossary even more critical.

## Consequences

- One language per contract-like document; no translation drift.
- Writing normative docs requires technical English.
- Document B v0.2 (originally Spanish) was translated to English when converted to Markdown, so the baseline is in a single language. The original Spanish PDF prevails in case of doubt.
