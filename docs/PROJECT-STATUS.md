# Project context and status

Snapshot date: 2026-09-06. Submission target: October 2026 (พ.ศ. 2569).

## Purpose and scope

The Thai paper, “โดรน DIY เพื่อสื่อการศึกษาทาง STEM,” describes an engineering design and educational development project. The intended platform is a 3-inch quadcopter that learners can inspect, assemble, repair, and modify. Initial flight objectives are manual attitude control, hovering, and landing in a controlled setting. Heavy payloads, long-range flight, and advanced autonomous navigation are outside the paper's scope.

The educational goals connect science, technology, engineering, and mathematics through design decisions and evidence. Repairability, transparent lifetime costs, accessible components, and documentation that another person can follow are central objectives.

## Evidence available

- The project context and paper report that 3D modeling and soldering are complete.
- Eight STEP exports are supplied. File-level inspection found STEP headers and closing markers, one `MANIFOLD_SOLID_BREP` entry per file, and millimetre length units. This is not geometric, fit, or strength validation.
- The paper covers chapters 1–3: motivation and scope, theory and related work, and planned methods. It does not present completed flight or learning-evaluation results.
- Betaflight is the chosen flight-control platform. No verified firmware target, version, configuration export, or test logs were supplied.

## Remaining engineering work

- [ ] Confirm actual motor KV, board revision, receiver details, and propeller specification.
- [ ] Record native CAD sources, assembly placement, part quantities, and fasteners.
- [ ] Document actual print material, orientation, slicer profile, and acceptance measurements.
- [ ] Record the wiring diagram and inspect the soldered system before power-up.
- [ ] Confirm the Betaflight target and version, save configuration backups, and document ports and receiver settings.
- [ ] Record props-off sensor, receiver, arming, motor, and failsafe checks.
- [ ] Define acceptance thresholds before structural and propulsion tests; record measured outcomes.
- [ ] Progress to controlled flight only after the previous stages are accepted.
- [ ] Evaluate instructions and learning tasks with the intended users when appropriate.

## Remaining publication work

- [ ] Finalize rights-holder attribution and license scope for hardware, documentation, and any future code.
- [ ] Add real assembly photos and annotated wiring images.
- [ ] Have another person follow the documentation and record missing information.
- [ ] Replace applicable template fields with verified details.
- [ ] Tag a release with explicit readiness and known limitations when appropriate.

Pending items may remain visible in a development repository. They must not be represented as completed just to meet the October deadline.

## Source provenance

The primary sources are the supplied `Drone for Edu docs/context.md` and `Drone for Edu docs/paper v2 revised.docx`, with the accompanying text version. Copies of the paper are in [paper/](paper/); the brief context note is in [project-context.txt](project-context.txt).

The STEP exports were copied without modification from `to put in git/STEP`. Original spelling and spaces in filenames are retained. [SHA256SUMS.txt](../hardware/cad/SHA256SUMS.txt) records the imported files.

The README, guides, and templates were prepared from these materials. Proposed activities and blank records are documentation scaffolding, not observations. Formatting samples, Word lock files, revision backups, fonts, and temporary rendering files are outside this repository package.
