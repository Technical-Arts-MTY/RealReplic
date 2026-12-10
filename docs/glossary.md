# Glossary

Canonical terms. Use these exactly, in every language. If a term is missing, add it in the same PR that needs it. Do not invent translations.

Status: Agreed (terms taken from Document A v2 and Document B v0.2)

## Product

| Term | Spanish | Meaning |
|---|---|---|
| RealReplic | RealReplic | The platform: application, composition engine, challenges, export, request flow. |
| Observatory | Observatory | The application through which a learner engages with a system. |
| System | Sistema | A physical, digital or imaginary thing presented in the Observatory. Maintained in its own repository. |
| Learner | Aprendiz | End user, from basic to higher education. |
| MVP | MVP | The first complete demonstrable workflow, including Build. Criteria MVP-01 to MVP-06. |
| Milestone (M0 to M4) | Hito | M0 Foundation, M1 Core flow, M2 Integration, M3 Refinement, M4 Demonstration. |
| Workstream (A to D) | Línea de trabajo | A Product and Community, B Simulation Architecture, C Lifecycle, D DT-HRES-S Feasibility. |
| Document A / Document B | Documento A / B | Product & Engineering Deck / Product & Technical Brief. |

## Interaction stages

Kept in English everywhere, including the Spanish documents. No Spanish equivalents are adopted.

| Term | Meaning |
|---|---|
| Operation | Observe a system running with its telemetry. |
| Test | Change one parameter and observe the response. |
| Build | Solve a design challenge on a visual workspace and export the result. |
| Request | Request the physical instrument tied to the system. |

Build flow: **Challenge** (Reto), **Composition** (Composición), **Export** (Exportación), **Validation** (Validación).

## Components and architecture

| Term | Spanish | Meaning |
|---|---|---|
| Component | Componente | Fundamental unit of composition. |
| Component Definition | Definición de componente | Identity, properties, behavior, constraints and version of a component. |
| Component Instance | Instancia de componente | One use of a definition inside a system, with its own parameters. |
| Primitive | Primitiva | Illustrative composition element: Block, Tank, Gauge, Rotor, Flow, Emitter, Disk, Line, Text. |
| Dimensions | Dimensiones | Visual, functional, mathematical. Every component considers all three. |
| Universal Core | Núcleo universal | Shared capabilities; independent of any single domain's mathematics. |
| Domain Module | Módulo de dominio | Specialized components and behaviors (electrical, mechanical, thermal, hydraulic, ...). |
| Native execution | Ejecución nativa | The core runs simple behaviors itself. Deliberately limited scope. |
| Delegated execution | Ejecución delegada | Specialized models run in an External Engine behind a defined interface. |
| External Engine | Motor externo | Executes specialized models outside the core. |
| Composition Core | Núcleo de composición | Interprets the structure of a composition. |
| Component Registry | Registro de componentes | Provides component definitions and versions. |
| Runtime | Runtime | Manages execution of behaviors. |
| Presentation Layer | Capa de presentación | Renders the system and its results visually. |
| Telemetry | Telemetría | Variables observed from a running system. |

## Lifecycle

| Term | Spanish | Meaning |
|---|---|---|
| Publication | Publicación | A released system or component with an inspectable test and attribution. Versions are immutable. |
| Fork | Fork | Derived system that references its origin and evolves independently. |
| Lineage | Linaje | The recorded chain of origins of a derived system. |
| Attribution | Atribución | Preserved relationship to authors and contributors. |
| Contracts | Contratos | Structural, functional, compatibility, attribution, distribution. |

## DT-HRES-S

| Term | Meaning |
|---|---|
| DT-HRES-S | Digital twin of a hybrid renewable energy system. Pilot system, separate repository. |
| AutoCorrector | Component of DT-HRES-S. Keep the name as is. |
| N1 to N8 | The eight measurement nodes of the DT-HRES-S bench, shown in Operation. Listed below. |

### N1 to N8

`DOCUMENTED`: SRC-03 (paper v7, received 2026-12-10), Table II, page 4; same content as SRC-01 (paper draft, PDF dated 2026-10-06), Table III, page 4 (see `sources.md`). Not verified against code or hardware.

| Node | Connection | Sensor |
|---|---|---|
| N1 | Module to controller PV input | INA219, 0.01 Ω |
| N2 | Controller battery port to battery | INA219, 0.01 Ω |
| N3 | Battery terminal | INA219, 0.01 Ω |
| N4 | Battery to main switch and bridge | ACS712 |
| N5 | Transformer to lamp and outlet | ACS712 |
| N6 | Controller load port to 5 V module | INA219, 0.1 Ω |
| N7 | 5 V rail to USB port through Q9 | INA219, 0.1 Ω |
| N8 | Reference cell in short circuit | INA219, 0.1 Ω |

## Statuses

| Definition status (Document B) | Spanish |
|---|---|
| Agreed | Acordado |
| Defined in Document A | Definido en Document A |
| To investigate | Por investigar |
| Pending decision | Pendiente de decisión |

| Decision record status | Meaning |
|---|---|
| Proposed | Written, waiting for approval by the Project Lead. |
| Accepted | Approved. Binding until superseded. |
| Superseded | Replaced by a later DEC. Link to it. Never delete. |
