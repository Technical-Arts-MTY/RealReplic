<h1 align="center">RealReplic</h1>

<p align="center">
<img src="docs/assets/readme-hero.png" alt="Illustration of a renewable energy bench connected to its digital twin in the Observatory" width="800">
</p>

<p align="center">
A platform where people, from early stages of education to higher education,<br>
can create and watch functional systems, physical, digital, or imaginary,<br>
following a simple engine that everyone can use.
</p>

<p align="center">
<img src="https://img.shields.io/badge/EPICS%20in%20IEEE-DT--HRES-1f6feb">
<img src="https://img.shields.io/badge/Technical%20Arts-MTY-0b1f2a">
<img src="https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey">
<img src="https://img.shields.io/badge/status-specification-orange">
</p>

## Overview

RealReplic is the Observatory: the application through which a learner watches a system run, tests it by changing a parameter, builds on it by solving a design challenge, and requests its physical replica. Systems are composed from a small set of primitives on a simple engine, so that a student in early education and a student in higher education can use the same tool.

This repository is part of the **DT-HRES project, funded by EPICS in IEEE**, and is developed by the Observatory division of Technical Arts. It lives in its own repository, separate from the twin it shows.

Its first system is [DT-HRES-S](https://github.com/Technical-Arts-MTY/DT-HRES-S), the digital twin of a hybrid renewable energy system. That repository keeps the twin (simulator, models, AutoCorrector, telemetry, hardware); this one keeps the platform and never duplicates it.

| Repository | Contains |
|---|---|
| `RealReplic` | Platform: user-facing application, composition engine, challenges, export and request flow |
| `DT-HRES-S` | Pilot system shown in the Observatory |

## Project

| Role | Person | GitHub |
|---|---|---|
| Supervisor | Dr. Rasikh Tariq | |
| Technical lead, DT-HRES project | Aaron C. | [@Aaron-Cuevas](https://github.com/Aaron-Cuevas) |
| Lead, Observatory division | Braulio M. | [@not-enough-tokens](https://github.com/not-enough-tokens) |

Funding: EPICS in IEEE.

## The four stages

Each system appears in the Observatory as four stages, traversed as chapters.

| Stage | What the learner does | DT-HRES-S pilot |
|---|---|---|
| **Operation** | Watches the twin run with its telemetry | Nodes N1 to N8 of the bench |
| **Test** | Varies one parameter and sees the response | Irradiance or ambient temperature |
| **Build** | Solves a design challenge and exports the solution | Panel, turbine and battery sizes above 90 % coverage of a community |
| **Request** | Asks for the physical instrument | Bench delivered unassembled, studied in stages HRES 1 to HRES 7 |

Measurements from a requested instrument return to its system as validation data.

Details: [`docs/user-flow.md`](docs/user-flow.md).

## Status

Phase M0 (definition). The user flow and the interface are defined; no code has been written and no technology has been adopted. The MVP is to be demonstrated at IEEE I²MTC 2027 (second week of May 2027).

Open questions are tracked as decisions in [`docs/decisions.md`](docs/decisions.md): the first demonstrable flow (DEC-15), technologies (DEC-16) and the integration contract with DT-HRES-S (DEC-17). What is known about DT-HRES-S so far is in [`docs/workstreams/dthres-inventory.md`](docs/workstreams/dthres-inventory.md). The meaning of "open license" for this project is under study in Workstream C; the license above is the current one.

Requirements that any choice must meet:

- usable offline; for DT-HRES-S, served from the local network of its control unit
- usable from a phone browser in vertical 9:16 format
- open license, no paid dependencies
- reads each system through that system's own repository, without duplicating it

## Workstreams

Work is organized in four workstreams, each with one owner (DEC-24). Aaron provides strategic validation.

| Workstream | Topic | Owner |
|---|---|---|
| A | Product and Community | Humberto G. |
| B | Simulation Architecture | Cristóbal de S. |
| C | Lifecycle | Felix M. |
| D | DT-HRES-S Feasibility | Braulio M. |

Tasks are GitHub Issues and are done in short rounds. Deliberative reports are written in Spanish under [`docs/workstreams/`](docs/workstreams/).

## Working with AI

The team develops with Claude Code, in independent sessions. The repository is the only shared memory, so rules and evidence live in files: [`CLAUDE.md`](CLAUDE.md), [`docs/ai-workflow.md`](docs/ai-workflow.md) and [`docs/sources.md`](docs/sources.md). AI is development tooling only; the product never depends on an AI service at runtime (DEC-21).

## Repository layout

```
app/                 application source (empty until development starts)
docs/
  README.md          documentation map and conventions
  user-flow.md       stages, interface rules, challenges
  decisions.md       register of decisions and technology choices
  decisions/         one record per decision (DEC-NN)
  glossary.md        canonical terms
  ai-workflow.md     how AI sessions work in this project
  sources.md         external documents that facts are taken from
  baseline/          Document A and Document B (reference snapshot)
  workstreams/       deliberative reports (Spanish)
CLAUDE.md            rules for AI sessions
CONTRIBUTING.md      branches, commits, reviews
```

## Development team

Observatory division. Add yourself in your first pull request. Role: for example "Workstream A owner", "Division lead".

| Name | GitHub username | Institution | Role |
|---|---|---|---|
| Braulio M. | [@not-enough-tokens](https://github.com/not-enough-tokens) | ITESM (Physical Engineering) | Division lead, Workstream D owner |
| Felix M. | [@F3lix83](https://github.com/F3lix83) | UANL (Software Engineering) | Workstream C owner |
| Cristóbal de S. | [@relative-string](https://github.com/relative-string) | ITESM (Data Science Engineering) | Simulation Architecture, Workstream B owner |
| Jorge Humberto G. | [@JHUMBERTTO](https://github.com/JHUMBERTTO) | ITESM (Data Science Engineering) | Workstream A owner |
| | | | |
| | | | |

## License

CC BY-NC-SA 4.0. See [`LICENSE`](LICENSE).
