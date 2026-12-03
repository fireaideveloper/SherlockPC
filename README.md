# StateVeyra

> Formerly SherlockPC. **StateVeyra v0.1.1 is now available for Windows x64.** The [original SherlockPC v0.1 release](https://github.com/fireaideveloper/StateVeyra/releases/tag/v0.1) remains available for historical reference.

<p align="center">
  <img src="docs/assets/readme-banner.svg" alt="StateVeyra — evidence-driven local Windows diagnostics" width="100%">
</p>

<p align="center">
  <a href="https://github.com/fireaideveloper/StateVeyra/releases/tag/v0.1.1"><img src="https://img.shields.io/github/v/release/fireaideveloper/StateVeyra?label=Release&amp;style=flat-square&amp;color=38BDF8" alt="GitHub release"></a>
  <a href="https://github.com/fireaideveloper/StateVeyra/actions/workflows/quality.yml"><img src="https://github.com/fireaideveloper/StateVeyra/actions/workflows/quality.yml/badge.svg?branch=main" alt="Source quality"></a>
  <a href="https://github.com/fireaideveloper/StateVeyra/releases/download/v0.1.1/StateVeyra-v0.1.1-Setup.exe"><img src="https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square&amp;logo=windows" alt="Windows x64 installer"></a>
  <img src="https://img.shields.io/badge/Processing-Local-34D399?style=flat-square" alt="Local processing">
  <img src="https://img.shields.io/badge/UI-12_languages-A78BFA?style=flat-square" alt="12 interface languages">
  <a href="https://github.com/fireaideveloper/StateVeyra/stargazers"><img src="https://img.shields.io/github/stars/fireaideveloper/StateVeyra?style=flat-square&amp;label=Stars" alt="GitHub stars"></a>
</p>

<p align="center"><strong>Evidence-driven Windows diagnostics, with local system history and explainable findings.</strong></p>
<p align="center"><a href="https://github.com/fireaideveloper/StateVeyra/releases/download/v0.1.1/StateVeyra-v0.1.1-Setup.exe"><strong>Download Windows installer</strong></a> · <a href="https://github.com/fireaideveloper/StateVeyra/releases/tag/v0.1.1">Release v0.1.1</a> · <a href="https://github.com/fireaideveloper/StateVeyra/releases/download/v0.1.1/SHA256SUMS.txt">SHA-256</a></p>

**English** · [Русский](README.ru.md) · [Documentation](docs/README.md) · [Releases](https://github.com/fireaideveloper/StateVeyra/releases) · [Report an issue](https://github.com/fireaideveloper/StateVeyra/issues)

**Observe. Investigate. Understand.**


When a PC feels slow, a single utilization number rarely explains what changed. StateVeyra keeps the measurements that make a comparison possible: CPU, RAM, swap and process snapshots, stored locally over time.

Run a bounded investigation to compare the current state with saved history. Follow each finding back to its evidence, inspect the reasoning trace, and see the limits of the conclusion. The desktop uses deterministic checks and works without a cloud LLM.


**v0.1.1 available · Windows x64 · Local processing · 12 interface languages**

Version: [0.1.1](VERSION). Python, npm, Cargo and Tauri use 0.1.1. The Windows installer is published; broader design documents include future plans. Automated builds and source tests have passed, and the maintainer reports a successful installer check. In-place upgrades have not been independently verified.

## Contents

[Showcase](#desktop-showcase) · [Start here](#start-here) · [Features](#features) · [Using the app](#using-the-app) · [How it works](#how-it-works) · [Walkthrough](#visual-walkthrough) · [Languages](#languages) · [Privacy and storage](#privacy-and-storage) · [Development](#development) · [Project map](#project-map) · [Troubleshooting](#troubleshooting) · [Limits](#limits) · [Release and contributing](#release-and-contributing) · [Links and licenses](#links-and-licenses)

## Desktop showcase

![Illustrated desktop: CPU, memory, swap and process metrics; overview check, evidence result and saved history](docs/assets/desktop-overview.svg)

*Source-grounded illustration with synthetic values, not a screenshot.* It follows the views and controls in [App.tsx](desktop/src/App.tsx) and the visual tokens in [styles.css](desktop/src/styles.css). No native Windows capture was available for this documentation update.

**Observe:** see the current state. **Investigate:** inspect evidence and reasoning. **History:** revisit saved measurements. **Settings:** manage appearance, startup and storage.

## Start here

| I want to… | Open |
|---|---|
| Install and use StateVeyra | [Download installer](https://github.com/fireaideveloper/StateVeyra/releases/download/v0.1.1/StateVeyra-v0.1.1-Setup.exe), then [Using the app](#using-the-app) |
| Read in Russian | [Русский README](README.ru.md) |
| See the v0.1.1 changes | [Release notes](RELEASE_NOTES_v0.1.1.md) |
| Run or build the desktop app | [Desktop guide](docs/desktop.md) |
| Find a source file | [Project map](#project-map) or [complete file index](docs/files.md) |
| Understand the long-term design | [Architecture](docs/architecture.md) and [Threat model](docs/threat-model.md) — design documents |
| Explore Python tools | [CLI guide](docs/cli.md) |

**The v0.1.1 Windows installer is available.** Download [StateVeyra-v0.1.1-Setup.exe](https://github.com/fireaideveloper/StateVeyra/releases/download/v0.1.1/StateVeyra-v0.1.1-Setup.exe) from the [release page](https://github.com/fireaideveloper/StateVeyra/releases/tag/v0.1.1), verify the checksum and run the installer. The installer bundles its Python backend; users do not need Python, Node.js or Rust. WebView2 Runtime is required. The source ZIP is for development and does not contain the installer.

To try the source now, use [Development](#development). This documentation update does not certify native installer, tray or autostart behavior.

Compare the installer hash with the published [SHA256SUMS.txt](https://github.com/fireaideveloper/StateVeyra/releases/download/v0.1.1/SHA256SUMS.txt) using this PowerShell command from your download folder:

```powershell
Get-FileHash .\StateVeyra-v0.1.1-Setup.exe -Algorithm SHA256
```

## Features

![Observe system measurements, compare historical baselines, investigate evidence](docs/assets/feature-strip.svg)

| Feature | Available in v0.1.1 |
|---|---|
| Live overview | CPU, RAM, swap, process count and recent saved states |
| Automatic history | A native worker targets one measurement about every 10 seconds |
| Bounded investigation | Baseline comparison, observations, hypotheses, evidence references and verification |
| History browser | Saved states with pagination, database location and confirmed clearing |
| Background operation | Closing the window hides it in the tray and keeps collecting |
| Windows autostart | Optional background launch when you sign in |
| Appearance and localization | Light, dark and system themes; 12 languages; saved preferences |

**Separate developer utilities:** State Diff, file indexing/search and workload experiments are available through Python, outside the desktop interface. See the [CLI guide](docs/cli.md).

## Using the app

1. Select a language in the top-right corner and choose a theme in Settings.
2. Leave StateVeyra running to build a comparison history. Readiness depends on **both sample count and elapsed observation span**. Default requirements are 30 historical samples and a 300-second span; the app shows progress.
3. Choose **Check CPU** or **Check memory**, or enter a question as a label for the check.
4. Press **Investigate →**, then open **Investigation** to inspect findings, evidence, trace and limits.
5. Browse **History** for saved states. Review sign-in autostart in **Settings**. The installed Windows build enables it on first launch; later explicit preferences are preserved.

| View or control | What it does |
|---|---|
| Overview | Shows the latest state, recent load and baseline readiness |
| Refresh state | Captures and saves a new state; it does not rerun an investigation |
| Check CPU / Check memory | Fills in a question; both presets still run the full CPU/RAM/swap rules |
| Investigate | Creates a report that stays fixed until the next investigation |
| History / Reload list | Browses or reloads saved states |
| Open folder / History location | Opens the real directory containing `sherlock.db` |
| Clear all states | Asks for confirmation, removes saved states and their related measurements; collection starts a new history |
| Settings | Controls appearance, background autostart and history management |
| Window close button | Hides the app in the system tray; collection continues |
| Tray: Exit — stop collecting | Exits the application and stops collection |

**Reading a result:** “Building history” means there is not enough comparison data. “Signals found” indicates deviations under the selected rules. “No deviations found” only means those rules found no supported deviations. Baseline readiness is a data-availability indicator, not a PC health score.

## How it works

The current desktop uses deterministic Python checks. It does not require an LLM or cloud API.

![Current desktop architecture: React UI, Rust runtime and background worker, one-shot Python sidecar, SQLite history, investigation logic and evidence report](docs/assets/desktop-pipeline.svg)

**Request path:** React → native command → Rust → Python sidecar. The backend saves and reads SQLite history, compares the baseline, runs the investigation, critic and verifier, then returns a report through native IPC.

The Rust runtime remains active in the tray. The backend is a **one-shot sidecar per request**, not a persistent Python service. Collection and manual refresh share a gate so an older response cannot overwrite a newer state.

**Window lifecycle:** launch → visible window; close → hidden in tray; tray Open → visible; tray Exit → application and collection stop.

Collection continues in the Visible and Tray states. See [desktop implementation](docs/desktop.md) and [source navigation](docs/files.md).

## Visual walkthrough

![Animated explanation: observe, compare history readiness, investigate bounded rules and inspect evidence with limits](docs/assets/investigation-flow.gif)

*Explanatory animation of the implemented data flow, not application footage. Eight-second loop; synthetic illustrations.*

1. **Observe:** periodic collection saves system and process states locally.
2. **Compare:** historical sample count and observation span determine baseline readiness.
3. **Investigate:** fixed CPU/RAM/swap rules produce findings examined by critic and verifier.
4. **Inspect:** the report exposes evidence references, trace and limits. A signal alone does not prove a hardware fault.

The steps above and the [static pipeline](docs/assets/desktop-pipeline.svg) convey the same information without animation.

## Languages

| Locale | Interface language | Locale | Interface language |
|---|---|---|---|
| `en` | English | `fr` | Français |
| `ru` | Русский | `it` | Italiano |
| `es` | Español | `de` | Deutsch |
| `pt-BR` | Português (Brasil) | `ja` | 日本語 |
| `zh-CN` | 简体中文 | `ko` | 한국어 |
| `ar` | العربية | `hi` | हिन्दी |

Language changes apply without restarting. The system language determines the initial choice, with English as fallback. Dates, numbers and durations are localized; Arabic supports RTL. Bundled Noto fonts support offline rendering. Technical IDs, process names, paths and raw errors keep their original text.

Translation files: [locale catalogs](desktop/src/locales) · [language selection](desktop/src/i18n.ts) · [report text](desktop/src/reportText.ts) · [font licenses](licenses).

## Privacy and storage

Collection and diagnosis run locally. The packaged Windows application uses:

```text
%LOCALAPPDATA%\SherlockPC\data\sherlock.db
```

The actual path is shown in History and Settings. Development/tests can override it with `SHERLOCK_DB_PATH`. Standalone CLI tools may use different databases; see the [CLI guide](docs/cli.md).

There is no automatic history retention limit in v0.1. Database size grows while collection runs; History/Settings show its size and allow confirmed clearing. SQLite may retain allocated pages for reuse after records are removed.

To back up history, exit from the tray first and copy the **whole data folder**. Clearing states is irreversible and requires confirmation; automatic collection then starts a new history. Process metadata and paths may contain personal information, so keep your history database out of shared release archives.

The [threat model](docs/threat-model.md) describes broader security goals; it is not a guarantee that every planned safeguard is implemented in v0.1.

## Development

Run commands from the repository root unless specified otherwise.

| Requirement | Developer machine |
|---|---|
| OS for release packaging | Windows x64 |
| Python | 64-bit Python 3.11+; 3.12 is used by Windows CI |
| Node.js | 22.12+; Node 24 is used by Windows CI |
| Rust | Stable MSVC toolchain, `x86_64-pc-windows-msvc` |
| Native tools | Visual Studio Build Tools with C++ and Windows SDK |
| Desktop runtime | WebView2 Runtime |

Start the desktop development environment:

```bat
RUN_DESKTOP_DEV.cmd
```

Build the backend, validate source checks, build Tauri/NSIS and package release artifacts:

```bat
BUILD_DESKTOP_WINDOWS.cmd
```

After a successful v0.1.1 build, `release/` contains `StateVeyra-v0.1.1-Setup.exe`, `SHA256SUMS.txt` and `RELEASE_NOTES.md`. The standalone native executable is `desktop/src-tauri/target/release/sherlockpc.exe`; distribute the installer so users receive the bundled backend. [Full build guide](docs/desktop.md).

### Source checks

```bash
python -m pip install -e ".[dev]"
python -m pytest -q
python build_support/release_preflight.py
cd desktop
npm ci
npm run check
npm test
npm run format:check
npm run build
npx playwright install chromium
npm run test:ui
```

Python bridge tests cover CP1251, CP1252 and ASCII environments. Browser UI tests use a mock IPC fixture and do not alter your real history. Tray, autostart and installer behavior require native Windows checks; browser tests do not cover them.

## Project map

| Area | Entry points | Responsibility |
|---|---|---|
| Desktop UI | [App.tsx](desktop/src/App.tsx), [styles.css](desktop/src/styles.css), [api.ts](desktop/src/api.ts) | Views, appearance and native calls |
| Localization | [i18n.ts](desktop/src/i18n.ts), [catalogs](desktop/src/locales), [reportText.ts](desktop/src/reportText.ts) | Language selection and report strings |
| Native runtime | [lib.rs](desktop/src-tauri/src/lib.rs), [background.rs](desktop/src-tauri/src/background.rs) | Worker, tray, autostart and single instance |
| Python bridge | [desktop_bridge.py](sherlock/desktop_bridge.py), [service.py](sherlock/desktop/service.py) | JSON operations and desktop service |
| History | [history.py](sherlock/desktop/history.py), [SQLite storage](sherlock/storage/sqlite) | Persistence, paging and clearing |
| Collection and checks | [capabilities](sherlock/capabilities), [investigation engine](sherlock/investigation/engine.py) | Measurements, baseline, evidence and verification |
| Release packaging | [sidecar builder](build_support/build_desktop_sidecar.py), [packager](build_support/package_desktop_release.py) | Bundled backend and release artifacts |
| Validation | [Python tests](tests), [frontend tests](desktop/tests), [CI workflows](.github/workflows) | Automated checks |
| Documentation | [documentation hub](docs/README.md), [all files](docs/files.md) | Guides and file-by-file navigation |

## Troubleshooting

| Symptom | What to check |
|---|---|
| Not enough history | Keep the app running until both readiness requirements are met; rapid manual samples do not replace elapsed time |
| No deviations found | Inspect the report limits; no signal under these rules is not proof of complete PC health |
| Report does not change after refresh | Refresh captures a state; run Investigate to create a new report |
| Collection continues after closing | Expected tray behavior; use Exit — stop collecting to stop |
| No autostart | Check the sign-in toggle in Settings using the installed Windows release |
| Backend cannot start | Use the full installer; a copied native EXE alone may lack its sidecar |
| Build fails | Check toolchains and the complete source tree; see [desktop guide](docs/desktop.md) |
| Need the database | Use Open folder in History or Settings; the live path is authoritative |

When [reporting an issue](https://github.com/fireaideveloper/StateVeyra/issues), include version, Windows version, selected language, steps to reproduce and the relevant error text. Remove private paths and process details from attachments.

## Limits

- The question labels a fixed CPU/RAM/swap investigation. Arbitrary natural-language answers are not available in this desktop release.
- A load signal does not prove a slowdown cause, hardware fault or memory leak. Fault probabilities are not computed.
- Search, Recall and Actions are not exposed in the desktop UI. File indexing, State Diff and experiment tools are separate Python utilities.
- Windows x64 is the release target. A portable Python core does not imply supported macOS/Linux desktop installers.
- Architecture illustrations and demo assets linked from the design documents may show future concepts, and should be read as concepts. The new showcase and walkthrough are explicitly labeled illustrations of the current implementation.

## Release and contributing

The current release is [**v0.1.1**](https://github.com/fireaideveloper/StateVeyra/releases/tag/v0.1.1), with a Windows x64 installer and SHA-256 checksum file. Read the [release notes](RELEASE_NOTES_v0.1.1.md) and [Windows build guide](docs/desktop.md). The [legacy v0.1 release](https://github.com/fireaideveloper/StateVeyra/releases/tag/v0.1) remains available under its original name.

Read the [migration and release notes](RELEASE_NOTES_v0.1.1.md) before installing or distributing a new build. Before publishing a new release, build the installer on Windows x64 and verify installation, offline launch, tray hide/show, continued collection, exit, startup preferences, history clearing and all twelve languages. [Windows CI](.github/workflows/windows-candidate.yml) builds candidates on version-changing pull requests or manual dispatch; the Source quality badge reflects automated Python and desktop UI checks, not native installer certification.

For contributions, open an [issue](https://github.com/fireaideveloper/StateVeyra/issues) to explain a bug or proposed improvement. Fork the repository, create a focused branch, run the relevant [source checks](#source-checks), and open a pull request with reproduction steps or before/after behavior. Keep code and documentation claims aligned, and remove personal history from attachments.

## Links and licenses

[GitHub](https://github.com/fireaideveloper/StateVeyra) · [Releases](https://github.com/fireaideveloper/StateVeyra/releases) · [Issues](https://github.com/fireaideveloper/StateVeyra/issues) · [Windows Workload Telemetry on Kaggle](https://www.kaggle.com/datasets/fireaideveloper/sherlockbench-windows-workload-telemetry) · [Windows Workload Telemetry on Hugging Face](https://huggingface.co/datasets/fireaideveloper/SherlockBench)

Third-party font notices are in [licenses](licenses). This source archive contains no root project `LICENSE`; font licenses apply to their respective fonts and do not establish a license for the entire project.

[Back to top](#stateveyra) · [Русский README](README.ru.md) · [Documentation](docs/README.md)
