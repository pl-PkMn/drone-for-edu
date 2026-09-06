# Contributing to Drone for Edu

The project welcomes improvements to frame design, internal layout, repairability, documentation, and STEM activities. Please read [project status](docs/PROJECT-STATUS.md) and [licensing status](LICENSING.md) first. The intended reuse terms still require a rights-holder decision.

## Suggested workflow

1. Open an issue explaining the problem or learning question and the current design revision.
2. For a variation, record the upstream repository and commit or release, then work in a branch of your fork.
3. Keep each change focused. Include editable CAD when available, along with matching exports.
4. Document changed dimensions, component choices, manufacturing settings, mass, clearances, costs, and compatibility concerns relevant to the change.
5. Attach suitable evidence: CAD inspection for a geometry proposal, measured test records for performance claims, or a walkthrough for an instruction change.
6. Submit a pull request that states what changed, why, what was verified, and what remains untested.

An untested idea can be discussed as a proposal. Clearly identify it as such. Do not claim that an altered frame or configuration inherits the original prototype's test results.

## Files and documentation

- Preserve the existing imported STEP filenames unless a rename is intentional and all links are updated.
- Separate native design files, exchange exports, manufacturing records, and experimental evidence.
- Update the CAD checksum inventory when changing an exported model.
- Update the BOM and configuration record if internal hardware changes.
- Keep Wiki templates in `wiki/pages/` aligned with the repository documentation.
- Use plain text or Markdown, clear units, and explicit `TODO` or `not tested` values for missing information. Avoid inventing values to complete a template.
- English and Thai documentation improvements are welcome; retain the original Thai project title.
- Retain third-party attribution and submit only material you have the right to contribute. Do not include credentials, private student records, or unapproved identifiable photos.

## Validation expectations

There is no software test suite in this hardware snapshot. Documentation changes should have working links and accurate source claims. CAD changes should include the checks actually performed; powered tests belong in a supervised, appropriate test process. Use the [test record](experiments/test-record-template.md) to preserve the evidence and limitations.
