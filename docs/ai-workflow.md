# AI workflow

Status: Draft. Rests on DEC-21, DEC-22, DEC-23 and DEC-25 (Accepted).

## Why this document exists

Each team member runs independent Claude Code sessions. Nobody sees anyone else's conversation. The repository (files, Issues, PRs) is therefore the only shared memory, and consistency across sessions depends entirely on what is written there. Conversation context is volatile. Files are durable.

## Session protocol

**Start**
1. Work from one assigned Issue. The Issue uses the task template: objective and context, reference to the Brief section, scope and expected result, known dependencies, acceptance criteria, associated decision status.
2. Load `CLAUDE.md` (automatic), the Issue, and only the IDs and docs the Issue references.
3. If the Issue touches a Pending decision, stop and ask.

**During**
- One task per session. Start a fresh session for a new task instead of stretching a long one.
- For architecture or ambiguous tasks, use plan mode first and agree on the plan before editing.
- Delegate wide exploration (for example reading the DT-HRES-S repository) to a subagent that returns conclusions, not file dumps.
- Keep scratch files (PR descriptions, notes) outside the repository tree. Pass PR text to the PR directly instead of committing or leaving it in the repo.
- If the task depends on a branch that is not merged yet, branch from it, say so in the PR, and point the PR at that branch. Retarget it to `main` once the dependency merges.

**End**
- Post a handoff comment on the Issue: what is done, what is not, open questions, decisions needed from a human. This is how the next session, and the next person, picks up. Do not store handoffs as repo files. If the Issue does not exist on GitHub, stop and report it, do not create Issues unless asked, and put the handoff in the PR description.
- Open a small PR that includes any doc changes the code requires.

## Evidence rules

Every statement about an external system must be one of:
- `VERIFIED`: cites `path:line` and the commit hash of the inspected repository.
- `DOCUMENTED`: found in a team document, cited as source ID from `docs/sources.md`, page or table, and date. Not checked against code or hardware (DEC-25).
- `ASSUMPTION`: explicitly labeled, with what would confirm it.

Workstream D reports must name the DT-HRES-S commit they were produced from. A report without a commit reference is incomplete. A `DOCUMENTED` statement is never enough to propose an integration contract (DEC-17).

## What AI sessions may and may not do

| May | May not |
|---|---|
| Draft code, tests, docs, and decision proposals | Change a decision's status or mark anything Agreed |
| Read DT-HRES-S | Write to DT-HRES-S |
| Propose new glossary terms | Translate or rename canonical terms |
| Suggest dependencies, with license and offline impact stated | Add a dependency that is paid, closed-license, or needs internet at runtime |
| Open PRs | Merge their own PRs |

## Context and token hygiene

- Keep `CLAUDE.md` short. It is an index, not a manual. Add rules there only when a failure has actually occurred.
- Reference by ID, not by pasting.
- Exclude datasets, serialized models, and build output from reads.
- Use the most capable model for architecture and design decisions, and the default model for routine work.
- Do not leave `ANTHROPIC_API_KEY` set in your environment. Claude Code then uses the key instead of the subscription and bills API usage.

## Usage limits (DEC-23)

Each member uses a Pro plan. Limits are a five-hour session limit and a weekly limit, shared between claude.ai chat and Claude Code. When a limit is reached, wait for the reset. Paid usage credits are a personal choice and are not assumed by the team. If DT-HRES funding is confirmed, this section will be revised.

## Consistency mechanisms

- Shared rules are versioned: `CLAUDE.md` and `.claude/settings.json` in the repo. Personal preferences go in `CLAUDE.local.md`, which is gitignored.
- One owner per Issue, to avoid two sessions editing the same area. Workstream owners are recorded in DEC-24.
- Small PRs, reviewed by a human who did not author the session.
- Contracts (export format, component definitions) become schemas with automated validation as soon as M1 starts. A failing check is a stronger constraint than a sentence in a document.

## Review checklist for AI-assisted PRs

- [ ] Does it satisfy only the referenced criterion, with no speculative generality?
- [ ] Are claims about DT-HRES-S `VERIFIED`, `DOCUMENTED` (with a source in `docs/sources.md`) or labeled `ASSUMPTION`?
- [ ] Are canonical glossary terms used?
- [ ] Do dependencies respect TC-01 to TC-03?
- [ ] Did any decision change status? If so, was it a human decision recorded in `docs/decisions.md`?
- [ ] Are docs updated in the same PR?

## Open items

- Tooling for rendering PDFs from Markdown at milestones (must satisfy TC-03). See DEC-20.
- CI checks and schemas (M1).
- Whether DT-HRES-S is referenced through a pinned version (for example a Git submodule) or a local read-only clone. Owners: Workstreams B and D.
