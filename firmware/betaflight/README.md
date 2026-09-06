# Betaflight records

Betaflight is selected in the project paper. **No verified target, installed version, or usable configuration export is included yet.**

Copy [configuration-record-template.md](configuration-record-template.md) for each prototype. After inspection of the actual controller, store a dated backup and its matching build record here. The official [Betaflight setup guide](https://betaflight.com/docs/wiki/getting-started/setup-guide) documents backing up existing settings with `diff all` or `dump` before changes. Consult the documentation applicable to the installed version.

Suggested naming:

```text
YYYY-MM-DD_build-ID_configuration.md
YYYY-MM-DD_build-ID_diff-all.txt
```

No example CLI settings are provided because the FC target, receiver wiring, protocol, and actual configuration are not confirmed. Review hardware and firmware compatibility before restoring any future export. Hardware substitutions and frame changes may require configuration changes and retesting.

Firmware itself is not bundled in this repository. Keep third-party notices with any third-party material added later.
