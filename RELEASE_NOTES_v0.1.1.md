# StateVeyra v0.1.1 — Brand transition

StateVeyra is the new public name of SherlockPC. The local evidence-driven diagnostic engine, system history and twelve interface languages remain unchanged.

## Upgrade and compatibility

- This version changes the public product name and Windows installer filename. Existing v0.1 releases are preserved under their original names.
- Before installing, exit the old app completely (including its tray), back up `%LOCALAPPDATA%\\SherlockPC\\data`, then uninstall the previous app. Do not select any option that deletes app data. Restore the backup if needed before starting the new app. In-place installer upgrade across the name change is not certified.
- The application identifier, Python imports, backend executable identity, database path and Windows Run value remain stable for compatibility. No database relocation or schema migration is introduced by this rebrand.
- The dataset is now publicly titled Windows Workload Telemetry. Its original repository identifiers, schema and filenames remain unchanged for reproducibility; the historical SherlockBench collector retains its existing name.

## Release verification

The [v0.1.1 release](https://github.com/fireaideveloper/StateVeyra/releases/tag/v0.1.1) is published with the Windows x64 installer and SHA-256 checksum file. [Windows candidate build](https://github.com/fireaideveloper/StateVeyra/actions/runs/47085800821) and source checks succeeded. The maintainer reports that the installer works. In-place upgrades and the complete native regression checklist have not been independently verified; source CI is not a substitute for native verification.
