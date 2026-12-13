# Decision register

Index of all decisions. Each new decision has its own record in `decisions/` (use `decisions/_template.md`). To add one: create the record file and add a row here in the same PR. IDs are never reused.

DEC-01 to DEC-17 come from Document B v0.2, section 10. Their reasoning lives there until converted into records.

| ID | Topic | Status | Record |
|---|---|---|---|
| DEC-01 | RealReplic as a simulation and composition platform | Agreed | Brief B §10 |
| DEC-02 | Education as application context, not a product limit | Agreed | Brief B §10 |
| DEC-03 | Visual, functional and mathematical dimensions | Agreed | Brief B §10 |
| DEC-04 | Universal core with domain modules | Agreed | Brief B §10 |
| DEC-05 | Simple native execution and specialized delegated execution | Agreed | Brief B §10 |
| DEC-06 | Initial use of published components | Agreed | Brief B §10 |
| DEC-07 | Progressive advanced customization | Agreed | Brief B §10 |
| DEC-08 | Community contributions to the catalog | Agreed as direction | Brief B §10 |
| DEC-09 | Exact dependency versions in publications | Agreed | Brief B §10 |
| DEC-10 | Forks reference the original and evolve independently | Agreed | Brief B §10 |
| DEC-11 | Technical contracts and distribution conditions | Agreed as principle | Brief B §10 |
| DEC-12 | Existing open licenses plus technical contracts | Preference; definition in Workstream C | Brief B §10 |
| DEC-13 | Separate repositories for RealReplic and DT-HRES-S | Defined in Document A | Brief B §10 |
| DEC-14 | Build is an MVP requirement | Defined in Document A | Brief B §10 |
| DEC-15 | First demonstrable flow | Pending decision | Brief B §10 |
| DEC-16 | Technologies and frameworks | Pending decision | Brief B §10 |
| DEC-17 | DT-HRES-S integration contract | Pending validation | Brief B §10 |
| DEC-18 | One record per decision; this file is the index | Accepted | [DEC-18](decisions/DEC-18-decision-records.md) |
| DEC-19 | Normative docs in English, deliberative docs in Spanish | Accepted | [DEC-19](decisions/DEC-19-documentation-language.md) |
| DEC-20 | Markdown is the source of truth; PDFs rendered at milestones | Accepted | [DEC-20](decisions/DEC-20-markdown-source-of-truth.md) |
| DEC-21 | AI is development tooling only, never a runtime dependency | Accepted | [DEC-21](decisions/DEC-21-ai-dev-tooling-only.md) |
| DEC-22 | DT-HRES-S is read-only for AI sessions | Accepted | [DEC-22](decisions/DEC-22-dthres-read-only.md) |
| DEC-23 | AI usage limits: wait for reset | Accepted | [DEC-23](decisions/DEC-23-usage-limits.md) |
| DEC-24 | Workstream ownership and working cadence | Accepted | [DEC-24](decisions/DEC-24-workstream-ownership-cadence.md) |
| DEC-25 | DOCUMENTED evidence label | Accepted | [DEC-25](decisions/DEC-25-documented-evidence-label.md) |
| DEC-26 | Authorship of the RealReplic code | Accepted | [DEC-26](decisions/DEC-26-code-authorship.md) |

## Technology decisions

No technology has been adopted yet. Record each technology decision here when it is made (TC-05), as a row below that links to its DEC record. The overall topic is tracked as DEC-16 (Technologies and frameworks, Pending decision).

| Date | Component | Decision | Reason | Decided by |
|---|---|---|---|---|
| | | | | |

### Components to decide

- Client application
- Link to the twin on the control unit
- Local storage
- Accounts and attribution
- Export to the learner's repository
- Validation of exported solutions
- Tool to render PDFs from Markdown at milestones (see DEC-20)
