# External sources

Status: Provisional

Register of documents that are not in this repository but are cited by it. A statement taken from one of them is labeled `DOCUMENTED` and cites the source ID, the page or table, and the date (see `ai-workflow.md`, DEC-25). A `DOCUMENTED` statement has not been checked against code or hardware.

| ID | Document | Version and date | Status | Held by |
|---|---|---|---|---|
| `SRC-01` | DT-HRES-S: An Open Digital Twin of a Hybrid Renewable Energy System (paper draft, `DT-HRES-S_paper_draft.pdf`, 10 pages) | PDF dated 2026-10-06 | Superseded by `SRC-03` (received 2026-12-10). Kept so that earlier citations stay traceable. | Project Lead. The PDF is not stored in this repository. |
| `SRC-02` | Notebook `notebooks/20_raspberry_deployment.ipynb` in DT-HRES-S | Commit `9374f0e22432ec91b72fb4ab80540058ab79fd21` (main as inspected on 2026-12-02) | Verifiable in the DT-HRES-S repository, so statements about it are `VERIFIED`, not `DOCUMENTED`. Listed here because the DT-HRES team presented it on 2026-12-02 as where the Raspberry Pi code is accessible (opened through Google Colab). | DT-HRES-S repository |
| `SRC-03` | DT-HRES-S: An Open Digital Twin of a Hybrid Renewable Energy System as an Offline Educational Instrument (paper, `DT-HRES-S_paper_v7_6p.pdf`, 6 pages) | Version 7. PDF created 2026-12-10; the page footer reads "Preliminary draft, September 2026". Received 2026-12-10. | Current: the DT-HRES team confirmed on 2026-12-22 that v7 is the current version and that the footer is to be ignored (see `SRC-04`). | Braulio (Workstream D owner). The PDF is not stored in this repository. |
| `SRC-04` | Answers from the DT-HRES team to the D1 questions, recorded as comments on Issue #13 ([first](https://github.com/Technical-Arts-MTY/RealReplic/issues/13#issuecomment-7971777599), [second](https://github.com/Technical-Arts-MTY/RealReplic/issues/13#issuecomment-7972042848)) | 2026-12-22 | Personal communication, relayed by Braulio Medina. Not checked against code or hardware. | GitHub Issue #13 |

## What is taken from each source

### SRC-01

- Table III, page 4: the connection schedule of the bench. Nodes N1 to N8 are listed in `glossary.md`.
- Page 3: the bench "has not been assembled yet" at the date of the draft.
- Page 5: ESP32-A reads six INA219 sensors (N1 to N3, N6 to N8) and ESP32-B reads two ACS712 sensors (N4, N5); the Raspberry Pi 5 runs an MQTT broker; the random forest runs locally on the Raspberry Pi.
- Abstract, page 1: the random forest is the model selected.

Re-checked against `SRC-03` on 2026-12-10. Every item above still holds there, at these places:

- Connection schedule: Table II, page 4. Same nodes, connections and sensors as SRC-01 Table III.
- Bench not assembled: Abstract, page 1, and §III-B, page 3.
- ESP32-A reads the INA219 sensors and ESP32-B the ACS712 sensors; MQTT broker on the Raspberry Pi 5: §III-D.1, page 4; §III-B.4, page 3; Table II, page 4.
- Random forest runs on the Raspberry Pi: §II-C, page 2; Fig. 3, page 4.
- Random forest selected: Abstract, page 1; Table III, page 5.

### SRC-03

- Table II, page 4: the connection schedule of the bench (nodes N1 to N8, listed in `glossary.md`).
- Abstract, page 1, and §III-B, page 3: the bench is not yet assembled; it follows a July 2026 supplier quotation.
- §III-D.1, page 4, and Fig. 3: both ESP32 boards publish JSON at 1 Hz to an MQTT broker on the Raspberry Pi 5, over a Wi-Fi network the Pi creates, with no internet uplink; messages are read through the same data-source interface as the TMY files. No message schema is given.
- Abstract, page 1, and Table III, page 5: the random forest is the model selected and deployed.
- §III-A, page 3, and §IV-A, page 5: 100 trees are deployed; the deployed forest is an 8.7 MB bundle.
- §III-E, page 4: Colab is used only to train and retrain; new bundles are carried to the Pi by USB drive.
- §V, page 5: implemented is the v0.2.0 digital shadow (stage HRES 4); assembly, commissioning and experimental validation are pending.
- §II-A, page 1: the priority site is Ixil, Yucatán, with Campeche as its climatic analog; the code is released under CC BY-NC-SA 4.0.

See `workstreams/dthres-inventory.md` §6 for how each item compares with the DT-HRES-S repository.

### SRC-04

- Paper v7 (SRC-03) is the current version; its footer is to be ignored. DT-HRES team, 2026-12-22.
- The bench is being assembled; it is expected to be ready by mid-January 2027. DT-HRES team, 2026-12-22.
- The deployed random forest has 100 trees. DT-HRES team, 2026-12-22.
- CC BY-NC-SA 4.0 was suggested by the project advisor; meanwhile RealReplic can work separately. Aaron (DT-HRES team), 2026-12-22.
- The physical bench will be present at the I²MTC 2027 demonstration. DT-HRES team, 2026-12-22.

## How to add a source

Add a row with the next free `SRC-NN`, then list what is taken from it. Never reuse or renumber IDs.
