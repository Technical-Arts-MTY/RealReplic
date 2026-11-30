# DEC-23: AI usage limits: wait for reset

- **Status:** Accepted
- **Date:** 2026-11-30
- **Decided by:** Braulio (Project Lead)
- **Related:** DEC-21

## Context

Developers use individual Pro plans, not a team plan. Pro has a five-hour session limit and a weekly limit, shared between claude.ai chat and Claude Code. Extra paid usage is possible but costs each person money. The DT-HRES team may fund these costs, but this is not confirmed.

## Decision

When a limit is reached, wait for the reset. The team does not assume anyone buys additional usage. Do not set `ANTHROPIC_API_KEY` in the environment used for Claude Code, so usage stays on the subscription.

## Alternatives considered

- Team-funded usage credits or a team plan: not available at present.

## Consequences

- Work must be planned in small tasks with lean contexts so that sessions fit within limits.
- Revisit if DT-HRES funding is confirmed.
