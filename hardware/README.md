# Hardware and CAD inventory

The [STEP directory](cad/step/) contains eight original part exports. Filenames are preserved so existing references remain recognizable, including `Reciver`.

- [Ballast Rear.step](cad/step/Ballast%20Rear.step)
- [Cam Mount.step](cad/step/Cam%20Mount.step)
- [Frame Bottom.step](cad/step/Frame%20Bottom.step)
- [Frame Top.step](cad/step/Frame%20Top.step)
- [Front Ballast.step](cad/step/Front%20Ballast.step)
- [LF Reciver.step](cad/step/LF%20Reciver.step)
- [Reciver Guide.step](cad/step/Reciver%20Guide.step)
- [Spacer.step](cad/step/Spacer.step)

File names suggest part roles, but final placement and quantity per aircraft have not been documented. In particular, do not infer the meaning of `LF`, a ballast material, or a camera installation from a filename alone. A camera mount is present; the current electronics list does not identify a camera or video transmitter.

## Inspecting and modifying the models

1. Import a copy into a CAD application that supports STEP.
2. Check imported units and scale against actual components. The supplied STEP files declare millimetre length units.
3. Inspect geometry, mounting holes, component access, wire routes, and propeller clearances.
4. Save the editable native CAD project for your variation, with its source revision and design rationale.
5. Export updated STEP geometry separately, and record the relationship between source and export.
6. Complete a [print record](print-record-template.md) before claiming a reproducible manufactured part.

The supplied files are STEP exchange geometry. They do not provide the original CAD feature history, a documented assembly, or a confirmed print profile. No geometry repair, slicing, or physical fit check was performed while packaging the repository.

## Supporting records

- [Bill of materials](BOM.md)
- [Print record template](print-record-template.md)
- [Wiring record template](wiring-record-template.md)
- [Import checksums](cad/SHA256SUMS.txt)

The checksum list describes the initial imported snapshot. When deliberately updating a part, record the change and update its checksum so the list continues to describe the files in that revision.
