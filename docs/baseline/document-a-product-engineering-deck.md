# RealReplic: Product Definition & Engineering Foundations

**Document A: Product & Engineering Deck (v2)**
Technical Arts MTY / Observatory Division

> Status: Baseline reference. Converted to Markdown from `RealReplic_Product_Engineering_Deck_v2.pdf` (originally in English; slide structure flattened into sections, content unchanged). Document B v0.2 states it was developed from Deck v4, but the PDF available at conversion time was v2. Reconcile before treating this file as the latest Document A.

A shared reference for product definition, system architecture and development planning.

---

## 01. Project overview

**The Observatory for functional systems.**
RealReplic is a platform through which learners can observe, test, build and request physical systems.

- **Product, a shared engine:** a learner-facing application for systems that may be physical, digital or imaginary.
- **Audience, early to higher education:** the same tool should remain approachable across different educational stages.
- **First system, DT-HRES-S:** the first system shown in the Observatory is the digital twin of a hybrid renewable energy system.

Platform and pilot system remain separate repositories: RealReplic contains the platform; DT-HRES-S contains the twin.

## 02. Problem and vision

**From observation to hands-on system work.**
Learners observe system behavior, change parameters, construct solutions and engage with physical instruments.

**Vision, one tool, multiple levels.** A simple engine and a small set of primitives let learners at different educational stages work with the same system. The interface makes system behavior approachable while keeping its underlying logic visible.

## 03. Product definition

**RealReplic platform and system boundary.**
The Observatory is the application through which a learner engages with a system. The system itself remains independently maintained.

- **Platform, RealReplic:** user-facing application, composition engine, challenges, export and request flow.
- **Pilot system, DT-HRES-S:** the twin repository: simulator, models, AutoCorrector, telemetry and hardware.
- **Boundary, independent system ownership:** RealReplic accesses each system through its own repository and preserves the twin's independent implementation.

Repository separation is a product and maintenance boundary, not merely an organizational convention.

## 04. Core experience

**Four stages, traversed as chapters.**
Each system appears in the Observatory as four stages. The stages describe what the learner does.

| # | Stage | What the learner does | Pilot (DT-HRES-S) |
|---|---|---|---|
| 01 | Operation | Watch the twin run with its telemetry. | Nodes N1 to N8 |
| 02 | Test | Vary one parameter and observe the response. | Irradiance or ambient temperature |
| 03 | Build | Solve a design challenge and export the solution. | Panel, turbine and battery sizing |
| 04 | Request | Request the physical instrument. | Instrument delivered unassembled |

Track learner progression through conversion between stages.

## 05. Interaction model: Operation and Test

**Observe, then intervene.**
The interface should keep the learner focused on one system and one meaningful change at a time.

1. **Operation:** the twin runs with telemetry; one system fills one screen.
2. **Test:** the learner varies one parameter with one gesture; the twin responds.
3. **Result:** the response should be understandable in plain language.

## 06. Build experience

**Build turns interaction into a design challenge.**
Build gives learners a visual workspace to solve design challenges and export their resulting values.

1. **Challenge:** sets the goal and evaluation criteria.
2. **Composition:** combines available primitives on a grid.
3. **Export:** exports learner values in DT-HRES-S repository format.
4. **Validation:** checks the solution against repository tests and telemetry.

## 07. Physical extension

**Request connects digital work to a physical instrument.**
A school or student can request the physical instrument; measurements return to the system as validation data.

- **Request, instrument delivery:** the pilot instrument is delivered unassembled, with its repository linked.
- **Return path, validation data:** measurements from a requested instrument return to its system as validation data.

## 08. End-to-end experience

**A system is the thread across all four stages.**
The learner follows one system through four connected stages: Operation (observe telemetry), Test (change one parameter), Build (solve and export), Request (obtain instrument).

Measure learner progression through conversion from one stage to the next.

## 09. Composition primitives

**Illustrative set of composition primitives.**
Systems are assembled by combining primitives and binding them to test parameters.

Block, Tank, Gauge, Rotor, Flow, Emitter, Disk, Line, Text.

A publishable system includes a test built from bound primitives, frames or code.

## 10. Challenge system

**Three challenge types, one evaluation principle.**
Each challenge has an evaluation function; exported solutions are checked before publication with attribution.

1. **Parameter tuning:** adjust values until the objective is met.
2. **Control-logic ordering:** arrange blocks of control logic in a valid order.
3. **Sequential calibration:** calibrate according to a fixed sequence of steps.

## 11. Publication and lineage

**A publication includes an inspectable test representation.**
Each publication includes an executable or inspectable test representation and clear attribution.

1. **Create:** compose a system on the grid from the documented primitives.
2. **Test:** bind a test to primitives, frames or code.
3. **Publish:** make the system available with its test representation.
4. **Attribute:** preserve the learner and source relationship.
5. **Export:** export learner values with the structure of the system repository.

Forking and derivative model lineage are a product direction to define further; do not imply a finalized versioning implementation.

## 12. Interface rules

**Interface rules follow the use context.**
The current specification establishes a compact mobile interaction model.

| Rule | Name | Content |
|---|---|---|
| 01 | Format | Vertical 9:16; stages are traversed with horizontal swipes. |
| 02 | Focus | One panel per stage. |
| 03 | Hierarchy | Use type weight and size rather than shades of gray. |
| 04 | Accent | Reserve one accent color for the value that changes. |
| 05 | Language | Present results in plain language. |
| 06 | Reversibility | Every file upload is reversible. |

## 13. Architecture boundary

**Keep the platform separate from the system it presents.**
The repository defines a clear separation. Internal platform architecture remains a development-team decision.

- **RealReplic, platform responsibilities:** application, composition engine, challenges, export and request flow.
- **DT-HRES-S, system responsibilities:** simulator, models, AutoCorrector, telemetry and hardware.

## 14. Technical constraints

**Technology choices must satisfy explicit constraints.**
The repository has not adopted a technology yet. These are requirements for evaluating options.

| # | Constraint | Content |
|---|---|---|
| 01 | Offline usability | The application must be usable offline; for DT-HRES-S, served from the control unit's local network. |
| 02 | Mobile browser | Usable from a phone browser in vertical 9:16 format. |
| 03 | Open licensing | Open license and no paid dependencies. |
| 04 | Repository boundary | Read each system through its own repository without duplicating it. |
| 05 | Decision record | Record each technology choice and its reason in `docs/decisions.md`. |

## 15. First system: DT-HRES-S

**The first system in the Observatory.**
A digital twin of a hybrid renewable energy system, built as an educational instrument for indigenous communities.

- **Control unit, Raspberry Pi 5:** runs the trained model locally; no internet connection is required for operation.
- **Observer instrument, visible physical circuit:** an acrylic enclosure exposes the circuit, solar panel and battery for inspection and reproduction.

## 16. System reference

**From model development to local inference.**
Training and model comparison happen in Colab; the selected serialized model and meteorological data are deployed to the Raspberry Pi.

1. **Data generation:** physics simulation sweeps panel, turbine and battery sizes over typical meteorological years for four cities.
2. **Model comparison:** decision tree, random forest, support vector machine and neural network are compared.
3. **Validation:** nested leave-one-city-out validation tests performance at an unseen site.
4. **Deployment:** the winning model is serialized with joblib and copied to the Raspberry Pi.
5. **Local operation:** the Pi performs inference and can read local sensor measurements.

Integration work must inspect the existing implementation and define the interface; do not assume a new adapter or API already exists.

## 17. MVP definition

**A complete, demonstrable workflow is the target.**
The first workflow and its level of complexity are to be selected collectively; Build must be included.

| Criterion | Name | Content |
|---|---|---|
| 01 | System | A DT-HRES-S system is available in the Observatory. |
| 02 | Operation | The learner can observe system telemetry. |
| 03 | Test | The learner can change a parameter and observe the response. |
| 04 | Build | The learner completes a design challenge. |
| 05 | Export | The solution can be exported in the system repository structure. |
| 06 | Demonstration | The complete flow can be shown at IEEE I²MTC 2027. |

Target: second week of May 2027. Scope and acceptance thresholds remain to be finalized.

## 18. Roadmap

**From specification to the May 2027 demonstration.**
A working sequence; dates and scope should be updated as the team validates feasibility.

| Milestone | Name | Content |
|---|---|---|
| M0 | Foundation | Product, architecture and integration decisions. |
| M1 | Core flow | Implement the smallest complete workflow including Build. |
| M2 | Integration | Connect and validate DT-HRES-S interaction. |
| M3 | Refinement | Testing, usability, documentation and rehearsal. |
| M4 | Demonstration | MVP presentation at IEEE I²MTC. |

Target milestone: IEEE I²MTC 2027, second week of May.

## 19. Development organization

**Shared product direction, operational development, strategic validation.**
Workstream ownership and technical responsibilities are to be agreed by the team.

- **Project Lead, Braulio:** product direction, scope definition and coordination.
- **Development Team, Cristóbal, Felix, Humberto:** operational development; responsibilities to be agreed collectively.
- **Strategic Validation, Aaron:** feedback and milestone validation; no operational ownership.

M0 expected outputs:

1. **Product decisions:** a documented set of agreed decisions and open questions.
2. **Architecture proposal:** a proposed structure with boundaries and trade-offs.
3. **Integration assessment:** a clear view of DT-HRES-S interfaces and constraints.
4. **Demonstrable flow:** a collectively selected end-to-end workflow with Build.

## 20. Working reference

**Product direction is defined; implementation choices remain open.**
This deck summarizes the current product direction. Detailed specifications and technical decisions remain in the project repositories.

- **Source of truth, RealReplic repository:** README, `user-flow.md` and `decisions.md` define current product intent, interaction rules and technical decision status.
- **Pilot system, DT-HRES-S repository:** README and technical documentation describe the system, physical instruments, model workflow and local deployment.

*Observe. Test. Build. Request.*
Technical Arts MTY / Observatory Division
