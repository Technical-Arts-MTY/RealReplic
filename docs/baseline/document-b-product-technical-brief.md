# RealReplic: Product & Technical Brief

**Document B · v0.2 · M0 Baseline**
Technical Arts MTY (Tecnológico de Monterrey) / Observatory Division

> Status: Baseline reference. Translated to English and converted to Markdown from `RealReplic_Product_Technical_Brief_v0.2.pdf` (originally in Spanish). Content is unchanged; where the original used a Spanish status label, the English equivalent from `docs/glossary.md` is used. Numbered lists that continued across sections in the PDF extraction have been restarted at 1. The original Spanish PDF prevails in case of doubt.

Reference for product, architecture and planning for the M0 workstreams.

**Document status.** Baseline agreed at the foundation meeting and developed from Product & Engineering Deck v4 and subsequent definition discussions. Implementation decisions that require investigation are expressly identified.

Reference date: November 2026.
Related document: Document A, Product Definition & Engineering Foundations.

---

## 0. Document control

### 0.1 Purpose

This document establishes the current state of definition of RealReplic and serves as a common reference for the M0 workstreams. It translates the product vision into principles, functional requirements, technical directions, constraints and research deliverables.

The conceptual specifications and architecture directions collected here were agreed at the foundation meeting. They are defensible as a shared team direction; this does not mean every implementation detail is resolved.

### 0.2 Related documents

| Document | Function |
|---|---|
| Document A: Product & Engineering Deck | Presents vision, experience, system boundaries and development horizon. |
| Document B: Product & Technical Brief | Develops the functional and technical definition and guides the workstreams. |
| Workstream Deliverables | Document particular investigations, proposals and results. |
| Technical Decision Records | Record technical implementation decisions and their justifications. |

### 0.3 Definition statuses

| Status | Meaning |
|---|---|
| Agreed | Definition or direction shared and accepted at the foundation meeting or later discussions. |
| Defined in Document A | Content explicitly established in Product & Engineering Deck v4. |
| To investigate | Requires inspection, experimentation or analysis before its implementation is determined. |
| Pending decision | Requires a collective decision; no solution should be assumed. |

**Reading criterion.** The agreed principles and specifications are the working basis. Technologies, concrete interfaces, data schemas and implementation mechanisms remain open where indicated.

---

## 1. Product definition

### 1.1 Identity

*Status: Agreed.*

RealReplic is a simulation and system composition platform that allows users to represent, build, run, observe, modify and evaluate physical, digital or imaginary systems.

The platform uses a common composition and interaction environment, while systems and their models can be maintained independently. Education is one of its main application contexts, but it does not limit the identity or conceptual scope of the product.

### 1.2 Vision

RealReplic aims to provide an environment where users can work with systems at different levels of complexity, from exploring published components to building and modifying functional systems. The platform must maintain an understandable relationship between the visual representation and the underlying behavior.

### 1.3 Dimensions of a system

*Status: Agreed.*

A component, and by extension a system, must consider visual, functional and mathematical dimensions.

| Dimension | Responsibility |
|---|---|
| Visual | Graphic representation of and interaction with the component or system. |
| Functional | Behaviors, inputs, outputs, connections and states. |
| Mathematical | Relations, equations, constraints and models that govern its behavior. |

Example: a battery is represented visually, receives and delivers energy functionally, and maintains variables such as state of charge and capacity through mathematical relations. When connected to a solar panel and a load, the composition must produce a system with defined behavior.

### 1.4 Target audience

Document A establishes users from basic to higher education as the target audience. The detailed characterization of profiles, prior knowledge, usage contexts and personalization needs mainly corresponds to Workstream A.

---

## 2. Product experience

### 2.1 Interaction model

The experience is organized in four connected stages that describe different ways of interacting with the same system.

| Stage | Purpose |
|---|---|
| Operation | Observe the behavior and telemetry of a system. |
| Test | Modify parameters and observe the response. |
| Build | Build or modify a configuration through design challenges. |
| Request | Request the physical instrument associated with the system. |

### 2.2 Operation

Allows observing a system in operation, consulting telemetry variables and understanding its state. Document A proposes presenting one system per screen and maintaining a clear information hierarchy.

For DT-HRES-S, nodes N1 to N8 are identified, along with illustrative variables such as power, wind speed, irradiance and battery state of charge.

*To be specified:* telemetry schema, update frequency, handling of disconnections and variable selection.

### 2.3 Test

Allows modifying parameters and observing their effects. The interaction must concentrate on one significant modification at a time and present results in understandable language. For DT-HRES-S, irradiance and ambient temperature are identified as illustrative parameters.

*To be specified:* modification mechanism, limits, run isolation, results presentation and relation to the operating state.

### 2.4 Build

*MVP requirement.* Build must be part of the demonstrable end-to-end flow.

Build provides a visual composition environment to solve design challenges. Its conceptual flow includes:

1. **Challenge:** sets the objective and evaluation criteria.
2. **Composition:** allows combining components on a workspace.
3. **Export:** generates a solution in the format expected by the system.
4. **Validation:** checks the solution through tests and system data.

The DT-HRES-S example contemplates sizing of solar panels, turbines and batteries.

*To be specified:* connection rules, composition constraints, configurable properties, structure validation, export format and interface with the system that runs the validation.

### 2.5 Request

Connects digital work with a physical instrument. For the pilot, the instrument is contemplated as a set delivered unassembled and linked to its repository. Measurements obtained must return to the system as validation data.

*To be specified:* request flow, availability, eligibility, association between instrument and system version, and reception of measurements.

---

## 3. Component and composition model

### 3.1 Components

*Status: Agreed.*

Components are the fundamental units of composition and must relate their visual representation to their functional behavior and mathematical foundation.

Each component must be describable through: visual representation, configurable properties, inputs and outputs, states, functional behavior, mathematical foundation where applicable, constraints and conditions of use.

### 3.2 Illustrative catalog

| Primitive | Initial interpretation |
|---|---|
| Block | Composition element. |
| Tank | Container or storage. |
| Gauge | Indicator of a variable. |
| Rotor | Rotational element. |
| Flow | Representation of flow. |
| Emitter | Emitting element. |
| Disk | Circular element. |
| Line | Connection or linear representation. |
| Text | Textual element. |

The Document A catalog is illustrative. It does not by itself constitute a behavior specification, nor does it imply that all primitives must be implemented in the MVP.

### 3.3 Universal core and domain modules

*Status: Agreed at the foundation meeting.*

The architectural direction is a hybrid model: a universal core manages shared capabilities and domain modules provide specialized components and behaviors.

Domains may include electrical, mechanical, thermal, hydraulic and other systems. The core must not depend on the mathematical particularities of a single domain.

Workstream B will investigate which properties are universal, how inputs, outputs, connections and states are represented, which responsibilities belong to the modules, and how to incorporate new domains without unnecessarily modifying the core.

### 3.4 Definition and instance

*Status: Agreed as a design direction.*

A distinction is made between Component Definition and Component Instance.

A Component Definition describes the identity, properties, behavior, constraints and version of a component. A Component Instance represents a particular use of that definition within a system. Each instance may have its own parameters without altering the original definition.

### 3.5 Customization and contributions

Initially, users will work with published components. Advanced customization will become available progressively through a specialized environment, according to the user's level of knowledge and the enabled capabilities.

Extensibility must be considered from the design stage, although tools for creating one's own components are not an initial MVP requirement.

The agreed direction contemplates that users can propose components or variants for inclusion in the shared catalog, subject to a review and validation process to be defined by Workstream C.

---

## 4. Simulation architecture

### 4.1 Hybrid execution

*Status: Agreed at the foundation meeting.*

The universal core must be able to run simple behaviors by itself and delegate execution when a composition requires specialized models or engines.

### 4.2 Modalities

| Modality | Responsibility |
|---|---|
| Native execution | The core manages simple behaviors through internal rules and mechanisms. Its initial scope must be deliberately limited. |
| Delegated execution | Systems that require specialized models use external engines through a defined interface. DT-HRES-S is the first case study. |

The construction of a universal solver or general multiphysics simulation capabilities is not presupposed.

### 4.3 Conceptual separation of responsibilities

| Conceptual component | Responsibility |
|---|---|
| Composition Core | Interprets the structure of the composition. |
| Component Registry | Provides component definitions and versions. |
| Runtime | Manages execution of behaviors. |
| Domain Modules | Provide specialized components and models. |
| External Engines | Run models through external mechanisms. |
| Presentation Layer | Visually represents the system and its results. |

This separation is conceptual; it does not imply that each responsibility must be implemented as an independent service or repository.

### 4.4 Execution contract

Workstream B must propose a common interface that considers composition loading, identification of components and connections, state initialization, execution, results retrieval and error reporting. The interface must account for differences between native and delegated execution.

### 4.5 Logic and visual representation

The visual representation must not be the exclusive source of system logic. It must be defined how the functional definition, execution state, visual properties and user interactions relate.

---

## 5. Model lifecycle and community

### 5.1 Lifecycle

Document A establishes the conceptual cycle Create, Test, Publish, Attribute and Export. A publication must include an inspectable or executable representation of its test and retain the corresponding attribution.

### 5.2 Publication and contributions

Users will initially work with published components. The platform will evolve toward community creation of and contribution to components. The direction contemplates preparing a contribution, submitting it for review and validation and, if accepted, publishing it in the shared catalog.

### 5.3 Versioning and reproducibility

*Status: Agreed.*

Each publication must retain the exact versions of the components and dependencies used. Catalog updates will not retroactively modify existing systems.

- Published versions must be immutable.
- Dependencies must be explicitly identified.
- Updates must be voluntary and controlled.
- Modifications produce a new version or publication.
- Enough information must be retained to reconstruct a previous composition.

New versions are expected to maintain compatibility when technically feasible; it is not presupposed that all updates are compatible. Workstream C will investigate versioning, dependency identification, compatibility, breaking changes, manifests and reproducibility.

### 5.4 Forking and lineage

*Status: Agreed.*

Derived systems must explicitly reference their origin, identify the source version, retain their dependencies, record authorship and evolve independently of the original.

The original system must not be modified by operations performed on a derivative.

### 5.5 Modification contracts

Modifications must respect the technical contracts and distribution conditions associated with components and systems.

| Contract | Purpose |
|---|---|
| Structural | Establish conditions on elements and relations. |
| Functional | Define expected inputs, outputs and behaviors. |
| Compatibility | Establish interoperability conditions. |
| Attribution | Preserve the relationship with authors and contributors. |
| Distribution | Define reuse permissions and restrictions. |

Technical contracts must be verifiable where possible.

### 5.6 Licensing

*Agreed preference; definition assigned to Workstream C.*

Existing open licenses are preferred, complemented by RealReplic's own technical contracts. The specific selection of licenses and contribution conditions remain pending collective definition.

Initially, an independent legal licensing system is not proposed.

---

## 6. System boundaries and DT-HRES-S integration

### 6.1 Repository separation

RealReplic and the systems it presents are maintained in independent repositories. This separation constitutes a boundary of ownership and maintenance.

| Repository | Responsibilities |
|---|---|
| RealReplic | Application, composition, challenges, export and requests. |
| DT-HRES-S | Simulator, models, AutoCorrector, telemetry and physical instrument. |

### 6.2 Pilot system

DT-HRES-S is a digital twin of a hybrid renewable energy system, developed as an educational instrument for indigenous communities. It includes a physical instrument, a digital twin and a Raspberry Pi 5 control unit. The unit runs local inference without requiring an internet connection.

### 6.3 Documented technical flow

1. Data generation through physical simulation and configuration sweeps.
2. Comparison of Decision Tree, Random Forest, Support Vector Machine and Neural Network.
3. Nested leave-one-city-out validation.
4. Serialization of the selected model with joblib.
5. Deployment to the Raspberry Pi.
6. Local inference and sensor reading.

### 6.4 Integration assessment

Workstream D will inspect the repository and document structure, interfaces, inputs and outputs, accessible parameters, telemetry source, AutoCorrector, local execution, dependencies, constraints and possibilities for interaction with RealReplic.

The existence of an API or adapter that has not been verified must not be assumed.

### 6.5 Integration contract

The contract must be derived from the real capabilities of DT-HRES-S. Workstream D will identify existing interfaces and constraints; Workstream B will determine how to represent them within the RealReplic architecture.

---

## 7. Technical constraints

| ID | Constraint | Implication |
|---|---|---|
| TC-01 | Offline usability | The application must be usable without internet. |
| TC-02 | Mobile browser | Must work from a mobile browser in 9:16 portrait format. |
| TC-03 | Open licensing | Open licenses and no paid dependencies are required. |
| TC-04 | Repository boundary | Each system must be consulted from its own repository. |
| TC-05 | Decision record | Technology decisions must be documented in `docs/decisions.md`. |

These constraints are established in Document A. Technology selection remains open.

---

## 8. MVP scope and criteria

### 8.1 Objective

The MVP must demonstrate a complete interaction flow with DT-HRES-S within RealReplic. The presentation is planned for the second week of May 2027, during IEEE I²MTC 2027.

### 8.2 Established criteria

| ID | Criterion | Expected result |
|---|---|---|
| MVP-01 | System | DT-HRES-S is available in the Observatory. |
| MVP-02 | Operation | The user observes telemetry. |
| MVP-03 | Test | The user modifies a parameter and observes its response. |
| MVP-04 | Build | The user completes a design challenge. |
| MVP-05 | Export | The solution is exported in the system repository structure. |
| MVP-06 | Demonstration | The complete flow can be presented at IEEE I²MTC 2027. |

### 8.3 Scope to be selected

The first demonstrable flow and its level of complexity must be selected collectively during M0. Build must be included. The selection will consider technical feasibility, existing DT-HRES-S capabilities, composition complexity, validation scope, available time and demonstration clarity.

### 8.4 Later capabilities

Not mandatory MVP requirements, unless further approved: advanced component editor, full community system, generalized multi-domain catalog, full publication infrastructure, advanced fork management, universal simulation engine and integration with multiple external engines.

The architecture must avoid blocking these future capabilities without requiring their immediate implementation.

---

## 9. M0 workstreams and deliverables

M0 is the stage of product, architecture and integration definition prior to implementing the main flow. Document B serves as the shared reference for the four workstreams.

### Workstream A: Product and Community

**Objective:** Research reference platforms and propose the discovery and challenge architecture.

Activities:
- Research platforms and interaction models.
- Analyze discovery mechanisms.
- Evaluate community models.
- Propose a challenge architecture.
- Identify user needs and use cases.

**Expected deliverable:** Proposal for the discovery and challenge experience, accompanied by references and justification.

### Workstream B: Simulation Architecture

**Objective:** Analyze the universal core proposal and the separation between logic and visual representation.

Activities:
- Identify responsibilities of the universal core.
- Propose the component model.
- Analyze inputs, outputs, states and connections.
- Evaluate the separation between functional definition and visual representation.
- Propose the native execution model.
- Evaluate delegated execution mechanisms.
- Identify execution contracts.

**Expected deliverable:** Simulation architecture proposal with components, responsibilities, interfaces, boundaries and technical trade-offs.

### Workstream C: Lifecycle

**Objective:** Define the publication, forking and attribution flows for models.

Activities:
- Define the lifecycle of components and systems.
- Propose the publication mechanism.
- Define the fork and lineage model.
- Propose versioning and dependency management.
- Evaluate compatibility between versions.
- Define attribution mechanisms.
- Research open licenses and technical contracts.
- Propose the contribution review flow.

**Expected deliverable:** Lifecycle proposal describing publication, derivation, attribution, versioning and distribution.

### Workstream D: DT-HRES-S Feasibility

**Objective:** Inspect the existing model, its inputs and outputs, and investigate its offline operation.

Activities:
- Inspect the repository.
- Document the existing structure.
- Identify inputs and outputs.
- Analyze simulator and models.
- Inspect telemetry and AutoCorrector.
- Evaluate offline operation.
- Identify available interfaces.
- Document integration constraints.

**Expected deliverable:** Feasibility report with existing capabilities, verified interfaces, limitations and integration needs.

### 9.1 Dependencies between workstreams

| Relation | Dependency |
|---|---|
| A ↔ B | The composition experience must be viable under the component and simulation model. |
| B ↔ C | The component and execution model must allow identifying versions and dependencies. |
| B ↔ D | The architecture must consider the real capabilities of the pilot system. |
| C ↔ D | The lifecycle must consider provenance and version of the integrated system. |
| A ↔ C | Discovery must consider publication, attribution and reuse. |

### 9.2 Collective results

1. Documented product decisions.
2. Architecture proposal with boundaries and trade-offs.
3. DT-HRES-S integration assessment.
4. Collectively selected demonstrable flow, including Build.
5. Identification of risks and dependencies.
6. First set of prioritized implementation tasks.

---

## 10. Decision register

| ID | Topic | Status |
|---|---|---|
| DEC-01 | RealReplic as a simulation and composition platform. | Agreed |
| DEC-02 | Education as application context, not a product limit. | Agreed |
| DEC-03 | Visual, functional and mathematical dimensions. | Agreed |
| DEC-04 | Universal core with domain modules. | Agreed |
| DEC-05 | Simple native execution and specialized delegated execution. | Agreed |
| DEC-06 | Initial use of published components. | Agreed |
| DEC-07 | Progressive advanced customization. | Agreed |
| DEC-08 | Community contributions to the catalog. | Agreed as direction |
| DEC-09 | Exact dependency versions in publications. | Agreed |
| DEC-10 | Forks with reference to the original and independent evolution. | Agreed |
| DEC-11 | Technical contracts and distribution conditions. | Agreed as principle |
| DEC-12 | Existing open licenses plus technical contracts. | Preference; definition in Workstream C |
| DEC-13 | Separation between the RealReplic and DT-HRES-S repositories. | Defined in Document A |
| DEC-14 | Build as an MVP requirement. | Defined in Document A |
| DEC-15 | First demonstrable flow. | Pending collective decision |
| DEC-16 | Technologies and frameworks. | Pending |
| DEC-17 | DT-HRES-S integration contract. | Pending validation |

Approved technical implementation decisions must have their corresponding record in `docs/decisions.md`.

---

## 11. Open questions and risks

| Area | Open questions |
|---|---|
| Product | Which profiles are prioritized? How is discovery organized? Which challenge mechanisms are suitable? |
| Components | Which capabilities are universal? How are connections, constraints, states and parameters represented? |
| Simulation | Which behaviors run natively? How is execution delegated? How are logic and representation separated? |
| Lifecycle | What does a publication contain? How are contracts verified? How are contributions accepted? Which licenses are used? |
| Integration | Which interfaces exist in DT-HRES-S? How are parameters, results and telemetry exchanged? What constraints does the Raspberry Pi impose? |
| MVP | What is the first demonstrable flow and what are its acceptance thresholds? |

### 11.1 Main risks

| Risk | Potential consequence |
|---|---|
| Premature generalization | Excessive complexity of the universal core. |
| Insufficient abstractions | Difficulty incorporating new domains. |
| Unvalidated integration | Interfaces incompatible with DT-HRES-S. |
| Excessive MVP scope | Delays in the demonstration. |
| Insufficient versioning | Non-reproducible publications. |
| Ambiguous contracts | Incompatibility between components and systems. |
| Unidentified offline dependencies | Failures during local operation. |

---

## 12. Organization and governance

### 12.1 Organization

| Role | Responsibility |
|---|---|
| Braulio, Project Lead | Product direction, scope definition and coordination. |
| Cristóbal, Felix and Humberto, Development Team | Operational development; specific responsibilities to be agreed. |
| Aaron, Strategic Validation | Feedback and strategic validation, with no operational responsibilities. |

### 12.2 Relation between documentation and tasks

Document B establishes the context and intent of tasks. Workstream deliverables document investigations and proposals. Approved decisions are recorded in technical documents. Implementation tasks derive from sufficiently defined decisions and must have acceptance criteria.

### 12.3 Criteria for creating tasks

- Objective and context.
- Reference to the corresponding section of Document B.
- Scope and expected result.
- Known dependencies.
- Acceptance criteria.
- Associated decision status.

---

## 13. Project status

This document establishes the conceptual and technical baseline of RealReplic at the start of M0. The product identity, the conceptual composition model, the hybrid execution strategy and the publication and reuse principles are agreed and defensible directions for the team.

The detailed internal architecture, technical contracts, integration model and selection of the demonstrable flow require work by the respective workstreams.

**M0 objective:** reduce technical and product uncertainty enough to start the development of a complete, viable and demonstrable flow that includes Build.

*RealReplic / Observe. Test. Build. Request.*
