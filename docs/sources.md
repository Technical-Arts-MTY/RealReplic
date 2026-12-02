# External sources

Status: Provisional

Register of documents that are not in this repository but are cited by it. A statement taken from one of them is labeled `DOCUMENTED` and cites the source ID, the page or table, and the date (see `ai-workflow.md`, DEC-25). A `DOCUMENTED` statement has not been checked against code or hardware.

| ID | Document | Version and date | Status | Held by |
|---|---|---|---|---|
| `SRC-01` | DT-HRES-S: An Open Digital Twin of a Hybrid Renewable Energy System (paper draft, `DT-HRES-S_paper_draft.pdf`, 10 pages) | PDF dated 2026-10-06 | Provisional: the DT-HRES team is expected to share an updated version in the week of 2026-12-07 | Project Lead. The PDF is not stored in this repository. |
| `SRC-02` | Notebook `notebooks/20_raspberry_deployment.ipynb` in DT-HRES-S | Commit `9374f0e22432ec91b72fb4ab80540058ab79fd21` (main as inspected on 2026-12-02) | Verifiable in the DT-HRES-S repository, so statements about it are `VERIFIED`, not `DOCUMENTED`. Listed here because the DT-HRES team presented it on 2026-12-02 as where the Raspberry Pi code is accessible (opened through Google Colab). | DT-HRES-S repository |

## What is taken from each source

### SRC-01

- Table III, page 4: the connection schedule of the bench. Nodes N1 to N8 are listed in `glossary.md`.
- Page 3: the bench "has not been assembled yet" at the date of the draft.
- Page 5: ESP32-A reads six INA219 sensors (N1 to N3, N6 to N8) and ESP32-B reads two ACS712 sensors (N4, N5); the Raspberry Pi 5 runs an MQTT broker; the random forest runs locally on the Raspberry Pi.
- Abstract, page 1: the random forest is the model selected.

Any statement here must be re-checked when the updated version of the paper arrives.

## How to add a source

Add a row with the next free `SRC-NN`, then list what is taken from it. Never reuse or renumber IDs.
