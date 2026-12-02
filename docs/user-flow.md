# User flow

Status: Defined in Document A. Review findings from PR #2 are still open and are not reflected here yet.

## Stages

1. `STG-01` **Operation.** The twin runs with its telemetry. One system fills one screen.
2. `STG-02` **Test.** The learner varies one parameter with one gesture and the twin responds.
3. `STG-03` **Build.** The learner solves a design challenge. Meeting the objective exports the learner's values, with the structure of the DT-HRES-S repository, to a repository of their own.
4. `STG-04` **Request.** A school or a student asks for the physical instrument. Its measurements return as validation data.

`STG-05` The metric of interest is conversion between stages, not views.

## Interface rules

- `UIR-01` Vertical 9:16; stages are traversed with horizontal swipes.
- `UIR-02` Hierarchy by type weight and size, not by shades of gray.
- `UIR-03` One accent color, reserved for the value that changes.
- `UIR-04` One panel per stage.
- `UIR-05` Results in plain language.
- `UIR-06` Every file upload is reversible.

## Composition primitives

`PRM-01` Systems are composed on a grid from nine primitives bound to the test parameter: block, tank, gauge, rotor, flow, emitter, disk, line and text.

`PRM-02` Publishing a system requires a test built from bound primitives, frames or code; a video alone is not enough.

## Challenges

| ID | Type | The learner |
|---|---|---|
| `CHL-01` | Parameter tuning | Adjusts values until the objective is met |
| `CHL-02` | Control-logic ordering | Orders blocks of control logic |
| `CHL-03` | Sequential calibration | Calibrates in a fixed order of steps |

`CHL-04` Each challenge has an evaluation function.

`CHL-05` An exported solution is checked against the repository tests and the recorded telemetry before it is published with attribution.

## DT-HRES-S pilot

| ID | Stage | Content |
|---|---|---|
| `PLT-01` | Operation | Nodes N1 to N8 |
| `PLT-02` | Test | Irradiance or ambient temperature |
| `PLT-03` | Build | Panel, turbine and battery sizes above 90 % coverage |
| `PLT-04` | Request | Instrument delivered unassembled with its repository linked |
