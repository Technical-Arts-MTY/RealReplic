# DEC-21: AI is development tooling only, never a runtime dependency

- **Status:** Accepted
- **Date:** 2026-11-30
- **Decided by:** Braulio (Project Lead), approved 2026-11-30; drafted by Claude
- **Related:** TC-01, TC-03

## Context

TC-01 requires the application to be usable offline, and TC-03 forbids paid dependencies. Generative AI services need internet and are paid.

## Decision

Generative AI (Claude Code and similar) is used to build RealReplic. No shipped feature of RealReplic may depend on an AI service at runtime.

## Alternatives considered

- AI-assisted features inside the product (hints, explanations): incompatible with TC-01 and TC-03 as written.

## Consequences

- The product remains usable offline, for example from the DT-HRES-S control unit's local network.
- Any future AI feature in the product requires a new decision and a revision of TC-01 or TC-03.
