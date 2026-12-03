# StateVeyra v0.1.1 — Brand transition

StateVeyra is the new public name of SherlockPC. The local evidence-driven diagnostic engine, system history and twelve interface languages remain unchanged.

## Upgrade and compatibility

- This version changes the public product name and Windows installer filename. Existing v0.1 releases are preserved under their original names.
- Before installing, exit the old app completely (including its tray), back up `%LOCALAPPDATA%\\SherlockPC\\data`, then uninstall the previous app. Do not select any option that deletes app data. Restore the backup if needed before starting the new app. In-place installer upgrade across the name change is not certified.
- The application identifier, Python imports, backend executable identity, database path and Windows Run value remain stable for compatibility. No database relocation or schema migration is introduced by this rebrand.
- SherlockBench dataset and collector retain their original names.

## Release gate

Run source checks, build the Windows x64 candidate, verify SHA-256, and test clean installation and migration, offline launch, tray, autostart, history and uninstall on Windows before publishing the new installer. Do not treat source CI as native verification.
