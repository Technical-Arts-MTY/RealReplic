# RealReplic: instructions for AI sessions

RealReplic is a simulation and composition platform. A learner follows one system through four stages in the Observatory: Operation, Test, Build, Request. The pilot system is DT-HRES-S, which lives in its own repository. MVP target: IEEE I²MTC 2027 (second week of May 2027). Current phase: M0 (definition).

Your session is independent. No other team member can see this conversation. The repository is the only shared memory, so anything worth keeping must end up in a file, an Issue, or a PR.

## Read first (load only what the task needs)

- **Task:** the GitHub Issue you were assigned. Its acceptance criteria define "done".
- **IDs:** DEC-xx, MVP-xx and TC-xx are stable references. Look them up instead of asking for pasted text. DEC-xx are indexed in `docs/decisions.md`. MVP-xx and TC-xx are defined in `docs/baseline/`.
- **Current interaction spec:** `docs/user-flow.md` (stages, interface rules, challenges). `docs/baseline/` is a frozen reference snapshot of Documents A and B: read it, never edit it to change the spec.
- **Terms:** `docs/glossary.md`. Use the canonical term. Do not coin translations or synonyms.
- **Workflow and verification:** `docs/ai-workflow.md`.
- **External documents:** `docs/sources.md` lists the documents (for example the DT-HRES-S paper draft) that facts may be taken from.

## Non-negotiable rules

1. **Do not invent.** Any claim about DT-HRES-S (interfaces, APIs, files, behavior) must be labeled `VERIFIED` (cites `path:line` and the commit inspected), `DOCUMENTED` (cites a source in `docs/sources.md`, with page or table, and date) or `ASSUMPTION`. Never assume that an API or adapter exists.
2. **Decisions belong to people.** Never change a decision's status (for example from Pending decision to Agreed). Propose it in a PR that touches `docs/decisions.md`.
3. **DT-HRES-S is read-only.** Never modify, commit to, or generate files inside the DT-HRES-S repository (TC-04).
4. **Smallest thing that satisfies the referenced criterion.** Do not build multi-domain abstractions, universal solvers, or extensibility hooks without a recorded decision. Premature generalization is a tracked project risk.
5. **Constraints apply to every dependency and design choice:** TC-01 offline usable, TC-02 mobile browser in 9:16 portrait, TC-03 open licenses and no paid dependencies, TC-04 repository boundary, TC-05 decision record.
6. **AI is development tooling only.** The product must never depend on an AI service at runtime.
7. **Language:** code, comments, commit messages, specs, decision records, glossary and this file are in English. Only documents under `docs/workstreams/` are in Spanish.
8. **Secrets and destructive actions:** never commit credentials. Ask before any destructive command (force-push, `rm -r`, history rewrites).

## Working agreement

- One task per session, one Issue, one branch, small PRs. Update the affected docs in the same PR as the code.
- Do not read whole datasets, serialized models, or build output. Use targeted reads or a subagent to explore large trees, and report back conclusions only.
- If the task is ambiguous or touches a Pending decision, stop and ask. Do not pick a default silently.
- Before ending: post a short handoff comment on the Issue (done, not done, open questions, decisions you need from a human).
- If the Issue you were given does not exist on GitHub, stop and say so. Do not create Issues unless asked. Put the handoff in the PR description instead.
- Keep scratch files (PR descriptions, notes) outside the repository tree, for example in a temp directory. Never leave untracked files in the repo.
- If your task depends on a branch that is not merged yet, say so in the PR and point the PR at that branch.
- End AI-assisted commits with a `Co-Authored-By` trailer.
