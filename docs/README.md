# RealReplic documentation map

Markdown in this repository is the single source of truth (DEC-20). PDFs are rendered from it at milestones and are never edited by hand.

```
docs/
  README.md          this map
  user-flow.md       current interaction spec: stages, interface rules, challenges
  glossary.md        canonical terms, English with Spanish equivalents
  ai-workflow.md     how AI sessions work in this project
  sources.md         external documents that facts are taken from (SRC-NN)
  decisions.md       register of all decisions (index) and technology choices
  decisions/         one record per decision: DEC-NN-slug.md
  baseline/          Document A and Document B in English Markdown (MVP-xx, TC-xx, DEC-01..17 originate here)
  specs/             normative specifications (English)
  workstreams/       deliberative reports and meeting notes (Spanish)
```

## Live specs versus baseline

`baseline/` is a frozen snapshot of Documents A and B at the start of M0. It is not edited to change the specification. `user-flow.md` and `specs/` are the living specifications. When they differ from the baseline, the change must be traceable to a decision in `decisions.md`.

## Language rule (DEC-19)

| Kind | Language | Examples |
|---|---|---|
| Normative: consumed by code, AI sessions, or external readers | English | specs, schemas, decision records, glossary, CLAUDE.md, README files |
| Deliberative: the team thinking | Spanish | workstream deliverables, meeting notes |

Technical terms stay in English even inside Spanish documents. See `glossary.md`.

## Conventions

- Stable IDs: `DEC-NN` decisions, `MVP-NN` acceptance criteria, `TC-NN` technical constraints, `SRC-NN` external sources. IDs are never reused or renumbered.
- Interaction-spec IDs in `user-flow.md`: `STG-NN` stages, `UIR-NN` interface rules, `PRM-NN` composition primitives, `CHL-NN` challenges, `PLT-NN` DT-HRES-S pilot. The prefix names the section the statement lives in. Each requirement-like statement carries one ID, written in code format at its start (or in an `ID` table column). A new statement takes the next free number in its section; a removed statement's ID is retired, not reassigned.
- Evidence labels for statements about DT-HRES-S: `VERIFIED`, `DOCUMENTED`, `ASSUMPTION` (see `ai-workflow.md`).
- Every normative document starts with a status line: `Status: Agreed | To investigate | Pending decision`.
- A document that changes a decision's status must reference the PR that records it.
