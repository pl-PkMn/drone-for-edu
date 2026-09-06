# Drone for Edu

**A DIY quadcopter for hands-on STEM education.**  
ชื่อโครงงาน: **โดรน DIY เพื่อสื่อการศึกษาทาง STEM**

Drone for Edu helps students explore how a drone works by designing, assembling, inspecting, modifying, and measuring a real system. The project connects forces and motion, electronics, CAD, 3D printing, flight control, and experimental analysis. It is intended for secondary and university students, teachers, robotics clubs, and makers working with an experienced supervisor.

The design targets a **3-inch quadcopter**, with a printable structure and **Betaflight** for flight control. Forks and experiments with the frame, component mounts, and internal hardware are a central project goal. Affordable construction, repairability, and reproducible documentation are design objectives; measured cost savings and performance are not yet established.

## Current status

As recorded in the project context and paper on **6 September 2026**:

- 3D modeling and electrical soldering are complete.
- Eight STEP part models are included in this repository.
- Electrical inspection, Betaflight configuration, propulsion tests, flight tests, and learning evaluation remain pending.
- The project submission target is **October 2026 (พ.ศ. 2569)**.

**This is a development snapshot, not a validated flight-ready build.** No flight-time, thrust, structural-strength, or student-learning results are claimed. Assembly details, print settings, and configuration files still need to be recorded from the actual prototype.

## Start here

1. Read the [project overview and remaining work](docs/PROJECT-STATUS.md).
2. Browse the [STEP models](hardware/cad/step/) and [CAD inventory](hardware/README.md).
3. Review the [current bill of materials](hardware/BOM.md).
4. Read the [Thai project paper, chapters 1–3](docs/paper/paper-v2-revised.txt), or download the [Word document](docs/paper/paper-v2-revised.docx).
5. Use the [Wiki templates](wiki/README.md) to document assembly, configuration, testing, and lessons.
6. Follow the [contribution guide](CONTRIBUTING.md) when proposing changes.

## Selected hardware

These names come from the project records. Ratings are recorded specifications, not independently verified compatibility or test results.

- **Flight controller / ESC:** JHEMCU GHF722AIO-HD 40A AIO, F722, with a 4-in-1 ESC; listed as 2–6S.
- **Motors:** four EMAX ECO Micro Series 1407 motors. The source lists 2800KV, 3300KV, and 4100KV options; the installed KV is **not yet confirmed**.
- **Battery:** DOGCOM LiPo 4S 150C 1050mAh.
- **Propellers:** 3-inch; exact model, pitch, blade count, and rotation details pending.
- **Transmitter:** FlySky i6X.
- **Receiver:** FS-X14S; wiring, supply voltage, output protocol, and assigned port pending verification.

## Repository layout

```text
hardware/           STEP models, bill of materials, print and wiring records
firmware/betaflight/ Configuration record template; no working configuration yet
docs/               Project status, publication guide, and original Thai paper
experiments/        Templates for engineering tests and learning activities
wiki/               GitHub Wiki page templates and publication instructions
.github/            Issue and pull request templates
```

There is no custom flight software or software build command in this snapshot. Start by inspecting the STEP files in a CAD application that supports STEP import. Native CAD design history, assembly constraints, STL/3MF exports, and slicer profiles are not supplied yet.

## Learning and experimentation

Begin with unpowered tasks: identify components, trace the proposed system, inspect clearances, calculate mass distribution, and compare alternative CAD designs. The [lesson template](experiments/lesson-template.md) connects each activity to an observable learning outcome.

For a design variation, record the upstream revision, the question being investigated, changed components, mass and cost differences, and evidence from suitable tests. Examples include a revised receiver mount, easier access for maintenance, or a different battery position. Hardware changes require a new compatibility review and relevant retesting.

## Before powering the prototype

The paper requires props-off electrical and configuration checks before progressing to controlled propulsion and flight tests. Keep propellers removed during setup and routine motor checks, and work under a competent supervisor. Use the [assembly and inspection template](wiki/pages/Assembly-and-Inspection.md) to capture the missing build-specific procedure. A checklist template is not evidence that the aircraft has passed inspection.

## Contributing and reuse

Contributions that improve reproducibility, documentation, and educational value are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proposed fork workflow and [LICENSING.md](LICENSING.md) for the unresolved licensing scope. The intended open release still needs a license decision by the rights holder.

To upload this folder and publish the Wiki, follow [PUBLISHING.md](docs/PUBLISHING.md).
