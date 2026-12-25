# Cisco Tech Support Analyzer changelog

All notable changes to the **Cisco Tech Support Analyzer** project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and application versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

## [2.6.0] - 2026-12-25

Installing this update means you agree to the new terms: https://github.com/LazyAutomatar/CiscoTechSupportAnalyzer/blob/main/EULA.txt

These are the terms that came with 2.5.0. If you update from 2.5.0 or earlier, you also get everything listed under the versions in between: https://github.com/LazyAutomatar/CiscoTechSupportAnalyzer/blob/main/CHANGELOG.md

On Windows, the app looks a little different after an update from 2.4.0 or earlier.

### Added
- **Updates install on Linux and macOS too:** select **Download & install update** under **About & System**, as on Windows. The app checks the download, closes, puts the new version in place and opens again. If that fails, the old version stays and tells you why. To get this version from an older one on Linux or macOS, install it by hand once more.
- **Report identity and branding** on the Reports page: an organization, a site, an assessing engineer and a logo (PNG, JPEG, BMP or WebP) for the PDF, Word and HTML reports. All of them are optional, and the app remembers them on your computer. Without them, the reports look as before. JSON exports do not change.

### Changed
- The **Reports** page has a new layout. Each section is a card of its own, and the four export buttons come first, each with a line about what the format is for. Missing commands are a list of labels, and the security and Layer 2 posture is a table with a coloured status per line.

### Fixed
- An update download no longer stops after ten minutes on a slow connection. It ends only when no data arrives for a minute.
- The PDF report is saved when a name in it, such as a hostname or a port description, has letters or symbols that the font of the report lacks. The app takes them from the fonts of your computer.
- **Reports** and **Alerts** no longer show the "No capture loaded" card over the page for a moment when you open them for the first time.

### Removed
- The PDF report no longer names the app version it was made with. You find the version under **About & System**.

## [2.5.1] - 2026-12-25

Installing this update means you agree to the new terms: https://github.com/LazyAutomatar/CiscoTechSupportAnalyzer/blob/main/EULA.txt

These are the terms that came with 2.5.0. If you update from 2.4.0 or earlier, you also get everything listed under 2.5.0: https://github.com/LazyAutomatar/CiscoTechSupportAnalyzer/blob/main/CHANGELOG.md

On Windows, the app looks a little different after an update from 2.4.0 or earlier.

### Changed
- **Alerts**, **Diagnostics Explorer**, **Raw evidence** and **Reports** now look the same while no capture is loaded: the page title, and one card with the same three buttons as the Dashboard: **Import capture**, **Connect over SSH** and **Load sample capture**.
- The theme button in the title bar shows a picture and one word, **System**, **Light** or **Dark**, without "Theme:" in front of it.
- On Linux, the minimize, maximize and close buttons are as high as the title bar.

### Fixed
- On Linux, `install.sh` now tells the desktop about the app's icon. Before, the application menu could keep the old icon until the next sign-in, or show none at all after a first installation. `uninstall.sh` does the same when it removes the icon.

## [2.5.0] - 2026-12-25

Installing this update means you agree to the new terms: https://github.com/LazyAutomatar/CiscoTechSupportAnalyzer/blob/main/EULA.txt

### Added
- The Linux downloads include `install.sh`, which adds the app to the application menu for the current user, without `sudo` or a network connection. Run it again from a newer download to update. `uninstall.sh` removes the app and keeps your settings.
- Every download includes `THIRD-PARTY-NOTICES.txt`, with the licence notices of the software and fonts made by others.
- **About & System** and the README state that the app is not affiliated with or endorsed by Cisco.

### Changed
- The Windows app looks a little different: Windows, macOS and Linux now use the same app. All seven pages are still there, in the same order. The window background no longer shows the colours of your desktop, and text and buttons are drawn slightly differently. Your theme and update settings are kept.
- On Windows, the program file is now called `CiscoTechSupportAnalyzer.exe`. The setup removes the old one and updates the Start menu entry, the desktop icon and an icon pinned to the taskbar. If you made another shortcut yourself, or use the ZIP, point it to the new name.
- The macOS and Linux app now has the same interface as the Windows app: the same seven pages, sidebar, title bar, tables, alert details, wording and light and dark colours. Its previous separate layout was removed.
- With it, macOS and Linux gain what only the Windows app had before, including read-only Live SSH and PDF and Word reports.
- On macOS and Linux, the menu button is in the title bar, so the menu and the pages start directly under it.
- The app bundles open fonts with the letter widths of Segoe UI and Consolas, so text and CLI output take the same space on every system.
- The macOS and Linux app now checks for updates at startup by default, as the Windows app does. The check can be turned off under **About & System** > **Update feed and settings**. Updates are still installed by hand from the downloaded archive.
- The message after copying raw evidence no longer mentions the Windows clipboard.
- The release programs are built without the folder path of the build machine in them.
- The app has a new logo, in the window, the menu entry, the program files and the README.
- The licence agreement describes update checks, automatic downloads on Windows, Live SSH and the files the app keeps as they work now, and has a new section on software made by others and on Microsoft .NET.

### Fixed
- The Linux and macOS downloads now start right after extraction, without first having to mark the program as executable.
- The line under the title of the empty Dashboard is aligned left.
- On macOS and Linux, a saved **Dark** or **Light** theme is now shown at startup. Before, the desktop's own light or dark setting could replace it.
- On Linux, exporting a report no longer replaces an existing file without asking when its name is typed without the extension.
- Reports and raw evidence are saved as they were when the save was started, also when an analysis finishes while the save dialog is open. Before, an HTML report could carry the name of another capture.
- A capture is no longer shown under the name of another file that was selected while it was being analyzed.
- Large session logs no longer end the analysis with a time limit error, also when much other output follows the last interface. Most very long damaged lines in a log or a table no longer keep it busy for minutes.
- The Dashboard no longer keeps the previous capture's memory figures after a capture without memory data is loaded.
- Alert details left open are closed when another capture is loaded, instead of still showing the previous capture's finding.
- On Linux, the log, known SSH host keys, preferences and downloaded updates are no longer written to the folder the app was started from when `~/.config` or `~/.local/share` is missing. A `CiscoTechSupportAnalyzer` folder already left there is not read or moved.
- A Live SSH result is named after the host the run was started with, also when the host field is edited during the run.
- Findings about weak passwords and SNMP communities no longer show the password or community in alerts, copied text and PDF, Word, HTML and JSON reports. Raw evidence and the full command output still contain the original lines.
- PDF and Word reports say **Not measured** for the CPU load when the capture has no CPU figures, instead of 0%.
- `uninstall.sh` on Linux also removes the libraries that were unpacked to `~/.net` at the first start.

## [2.4.0] - 2026-12-15

### Added
- Live SSH now remembers each device's host key on first connection and refuses a changed key before any credentials are sent. Known keys are stored in `%AppData%\CiscoTechSupportAnalyzer\known_hosts.json`.
- The Windows theme button now cycles **System**, **Dark** and **Light**; the choice is remembered between launches and System follows the Windows setting while the app is open.
- Reports has an **Include full command output in HTML and JSON exports** option. Clearing it keeps findings and evidence excerpts but leaves out the full captured command sections.
- Screen readers and UI Automation can now activate the sidebar pages, not only read their names.

### Changed
- Files with no supported Cisco IOS or IOS XE command output (wrong vendor, empty or unrelated text) are now shown as **Not assessed** on the dashboard and in PDF reports, with a caution message, instead of a green Healthy grade.
- The Windows app now applies the same capture size limits as the CLI and the macOS/Linux app (64 MiB file, 32 Mi characters, 500,000 lines, 128 KiB per line), including the expanded size of ZIP archives, and parses imports off the UI thread.
- The dashboard buffer and hardware barometers now say **Not measured** when the capture has no data for them, instead of reporting a healthy state.
- Local macOS and Linux release packages now restore dependencies in locked mode, matching the Windows package and CI.
- The dashboard finding summary now states the total and the critical, warning and information counts, and the empty state explains when a capture could not be assessed.
- Interface copy across the Windows app uses sentence case, consistent type sizes and spacing, and plainer labels (for example **Analyze capture**, **Run SSH assessment** and **View all findings**). The Alerts table column bound to the finding status is now named **Status**, and each row has a single **Inspect** action.
- Dashboard barometer colours, severity text and the Alerts evidence block now follow the active theme with readable contrast in Light mode.
- Large captures parse faster: the 250,000-line synthetic test capture now completes in about half the time.

### Fixed
- Crash-file sizes in `dir crashinfo:` and `dir flash:/core` listings kept only their last digit, so files such as 1234560 bytes were reported as 0 bytes and not flagged as possible crash artifacts.
- MAC-flap events were missed when log timestamps had milliseconds, a time zone or a sequence number (the IOS XE default), and a large `show logging` section without flaps could make the whole analysis fail with a regular-expression timeout.
- A header-only `show redundancy switchover history` no longer raises an unexpected-failover warning.
- A syslog line containing "not supported" no longer hides the whole `show logging` section from analysis, alerts, evidence or collection coverage; only real command errors at the start of an output are skipped.
- Very large `show logging` sections no longer risk a regular-expression timeout on slower computers while looking for MAC flaps.
- Err-disabled and PoE evidence no longer attaches log lines for a longer port number (for example `Gi1/0/12` for `Gi1/0/1`).
- Dashboard severity badges, the Alerts and Dashboard counters and the anomaly count now follow the Light theme instead of keeping dark-theme colours, and the health grade pill uses dark text on amber, red and green for readable contrast.
- PDF reports showed the engine version as v2.2.0 regardless of the installed version.
- The About page no longer mentions redacted customer-sharing archives, which the app does not produce.
- `publish-release.ps1` now finds the uploaded draft by listing releases, because the release-by-tag endpoint only returns published releases.
- A command that is repeated in a capture, or the same file imported twice in a ZIP, no longer doubles interface, inventory and other table rows.
- Captures saved in a legacy Windows code page (for example Latin-1 hostnames and descriptions) keep their accented characters instead of showing replacement characters.
- A live SSH command that does not finish within its time limit now waits for the prompt before the next command and is marked as incomplete in the raw evidence, instead of mixing its late output into the next command.
- Declining the Windows administrator prompt during an update install now keeps the verified download and shows a message, instead of reporting a failure.
- Unexpected errors now show a visible message in the app as well as being written to the log.
- The unreachable legacy Update page was removed; updates remain available from **About & System**.

### Security
- Release packages now bundle the patched .NET 8.0.34 and 10.0.16 runtimes whichever SDK builds them, and CI validation restores in locked mode again instead of failing on every run.
- Updated Microsoft.Extensions.Hosting and Microsoft.Extensions.DependencyInjection to 10.0.16 so the Windows app no longer depends on System.Text.Json 10.0.12 (GHSA-jhxf-6qff-p2jg, GHSA-mr7c-36pq-2g89); the build had stopped on these advisories.

## [2.3.3] - 2026-11-28

### Fixed
- Fixed UTF-8 mojibake characters (bullets, arrows, and middle dots) in `AssessmentPage.xaml` and `AlertsPage.xaml`.
- Fixed `ShowTechParser.ParseErrDisabled` in the Windows parser so multi-column `show interfaces status err-disabled` tables populate the Diagnostics Explorer **Err-Disabled Interfaces** view instead of showing `N/A`.
- Updated the Windows startup log version in `App.xaml.cs` to use the assembly version instead of hardcoded `2.0.0`, corrected the built-in sample label in `DashboardPage.xaml` to `Catalyst 9300`, and aligned `EULA.txt`, `README.md`, and `docs/capture-assessment.md` with current behavior and refreshed screenshots.

## [2.3.2] - 2026-11-27

### Fixed
- Fixed QuestPDF report export failure caused by `Consolas` font family lookup in QuestPDF 2026.9.x by enabling `UseSystemFonts` and disabling `ThrowOnMissingFontFamilies` in `AssessmentDocuments.cs`.

## [2.3.1] - 2026-11-27

### Fixed
- Fixed changelog scrollbar overlap in `AboutPage.xaml` by adding right-side clearance on the release history list and filtering empty/unreleased headings from the offline changelog view.
- Fixed UTF-8 bullet encoding (`&#x2022;`) in the Feature Capabilities section of `AboutPage.xaml`.

## [2.3.0] - 2026-11-27

### Added
- **Auto-Update & Startup Check:** Added non-blocking background update checking 2 seconds after startup (`CheckOnStartup` + `AutoDownload` preferences), a title-bar `Update vX.Y.Z` accent pill in `MainWindow` that navigates straight to the update review panel, and automatic background downloading of SHA-256 verified Windows installers.
- **Buy Me a Coffee Support CTA:** Added a `#FFDD00` **Buy Me a Coffee** button (`https://buymeacoffee.com/yashn0303`) to the Developer Details card in `About & System` (Windows WPF and cross-platform Avalonia Desktop) and `README.md`.

### Changed
- **Refined Update Experience:** Added one-click **Download & install update** (`DownloadAndInstallCommand`), last-checked timestamp tracking (`LastCheckedText`), **Reset default feed** action, and clearer verification/install status messages across `AboutPage` and `UpdatePage`.
- Extended Obfuscar protection to bundled UI assemblies (`CiscoTechSupportAnalyzer.WPF.dll` and `TechSupport.Desktop.dll`) alongside `TechSupport.Core.dll`, and added macOS (`osx-arm64`, `osx-x64`) and Linux (`linux-x64`, `linux-arm64`) release packages.

### Fixed
- Removed duplicate Windows executable copies from `scripts/package.ps1`, reducing the Windows portable `.zip` and `-setup.exe` installer from ~248 MB to ~83 MB.

## [2.2.0] - 2026-11-27

### Added
- Integrated NetHealth-inspired executive health scorecard banner on the Dashboard with dynamic health status grade ("HEALTHY", "ATTENTION REQUIRED", "CRITICAL"), audit snapshot summary, and one-click quick action routes.
- Added three real-time telemetry barometer cards to the Dashboard: Audit Snapshot Barometer (target host & capture timestamp), Buffer Pressure Index (egress queue & DRAM saturation), and Hardware & Reload Integrity (uptime, reload etiology, and chassis state).
- Added an Active Campus Alerts & Warning Signals section on the Dashboard with severity badges, category routing, and direct "CLI Evidence" inspection buttons.
- Upgraded the QuestPDF assessment report styling in `AssessmentDocuments.cs` to match Network Health Reporter: dark `#0F172A` cover title block with health grade badge, color-coded severity distribution strip (`CRITICAL`, `WARNING`, `INFO`, `PARSED SECTIONS`), metadata banner, and dark `#14171A` terminal evidence boxes with `#00E676` green monospace text.

### Changed
- Re-architected the offline capture section in `AssessmentPage.xaml` into NetHealth's two-column intake layout with dedicated file staging on the left and an Air-Gapped Assessment launch card with green readiness indicator on the right.
- Unified card styling across application tabs with subtle holding cards, consistent padding, and cohesive dark/light mode surface fills.
- Updated the custom title bar with author attribution pill ("By Yash Nalawde") matching Bulk Switch Backup branding.

### Fixed
- Assigned an explicit Windows `AppUserModelID` (`YashNalawde.CiscoTechSupportAnalyzer`) at startup and in the Windows installer shortcuts so Windows always treats Cisco Tech Support Analyzer as its own taskbar application rather than grouping its windows with other .NET apps.
- Fixed semi-transparent alert details modal overlay in `AlertsPage.xaml` by replacing alpha-blended card background brushes with `SolidBackgroundFillColorBaseBrush` and rich drop-shadow elevation, preventing DataGrid row bleed-through.
- Resolved WPF markup error in `AssessmentPage.xaml` by converting Avalonia-style string column definitions to native WPF layout definitions.

## [2.1.0] - 2026-11-23

### Added
- Added a Windows Alerts dashboard with severity and keyword filters, summary/CLI clipboard actions, source-line navigation, and verification steps, plus PDF, editable Word, standalone HTML, and structured JSON assessment exports.
- Added enterprise auditing correlations and posture dashboards for control-plane & management security (AAA, VTY Telnet transport, HTTP server, credential encryption, SNMPv1/v2c communities, CoPP, software authenticity, and install commit state), Layer 2 & VLAN consistency (802.1Q trunk native VLANs, suspended/unconfigured access VLANs, and DTP negotiation), PoE inline power faults and module budget pressure, stack member/port link and sync health, crash artifacts, data corruption, facility alarms, buffer allocation failures, and ASIC TCAM utilization pressure.
- Correlated retained link changes with interface state, CRC counters, and observed neighbors, and enriched err-disabled port findings with explicit root-cause reasons and syslog evidence.
- Added an **Updates & Changelog** page to the primary Windows application with manual feed checks, release-note previews, verified package downloads, and explicit installer handoff.
- Bundled the complete changelog in the Windows application for offline review.

### Changed
- Documented 43 alert types and the capture-to-report workflow with screenshots. The Windows About page follows Network Health Reporter's layout with running build details, update controls, developer information, expandable version history and alert coverage.
- Windows single-file Release builds now bundle the protected analysis library. The Windows build script verifies it before copying the executable.
- Refined the Windows interface with a focused capture overview, workflow-ordered navigation, persistent capture status, and Ctrl+1 through Ctrl+6 page shortcuts.
- Adapted overview cards, the alert inspector, and diagnostic tabs for compact windows, and retained alert selection when filtering or returning from evidence.
- Merged **Software Updates & Changelog** directly into **About & System** so application metadata, update checks, release notes, and the bundled changelog live in one unified view.
- Redesigned PDF and editable Word (`.docx`) assessment reports into formal enterprise deliverables with structured executive KPI tables, device hardware/telemetry specification grids, memory and flash storage utilization tables, security/Layer 2 posture tables, consistent Title Case status badges, and bordered finding cards with source evidence and verification CLI.
- Refined the Windows Dashboard UI for a calmer, minimalist engineering layout with sentence-case labels, tabular monospace counters, left semantic severity bars, dynamically justified segmented tab pills across Diagnostics Explorer and Assessment & Ingestion, and direct navigation to Reports, Alerts, Raw Output, and Diagnostics Explorer.
- Unified Dashboard alert counters and clickable signal cards with the prioritized enterprise troubleshooting findings.
- Expanded Live SSH audit command collection and automatic section extraction for monolithic `show tech-support` captures.
- Aligned the syslog and memory cards and labeled snapshot data accurately. Missing memory output now shows an unavailable state.
- Improved empty-dashboard text wrapping, removed the crowded sidebar author footer, and gave Diagnostics Explorer a clearer health-analysis icon.
- Designed a new enterprise geometric application icon and logo with multi-resolution `.ico` and `.png` assets for window title bars, taskbar pins, and Windows shortcuts.
- Removed redundant bottom status bar line to clean up window aesthetics and maximize content viewport space.

### Fixed
- Resolved mouse wheel and scrollbar scrolling issues on Dashboard and child views by enforcing `ScrollViewer.CanContentScroll="False"` across pages (bypassing `DynamicScrollViewer` measuring traps) and adding tunneling preview mouse-wheel handling on `DashboardScrollViewer`, ensuring natural, smooth vertical page navigation even when hovering over clickable finding cards and controls.
- Added desktop shortcut creation option in the Inno Setup Windows installer (`installer.iss`).
- Fixed segmented nav pill tracks on Diagnostics Explorer and Assessment pages by replacing rigid stack panels with dynamically justified uniform grids, eliminating empty dead space on widescreen displays.
- Resolved finding tag spacing issues and severity badge clipping on Dashboard and Alerts by applying padded pill badges with dynamic theme brushes (`DynamicResource`) and clean margins before category and status tags.
- Fixed character capitalization and status casing across PDF, Word, and structured UI tables, ensuring Layer 2 operational states (`Active`, `Trunking`, `Not Trunking`, `Suspended`, `Local Shutdown`) display in consistent Title Case.
- Fixed cross-platform MSBuild core protection execution targets and assembly reflection loading in `protect-core.ps1` and `test-protected-core.ps1` to support both Windows PowerShell 5.1 and PowerShell Core.
- Resolved xUnit analyzer warning `xUnit2031` in link correlation unit tests.
- Kept Dashboard, Alerts and Reports in agreement when a capture produces zero assessment findings.
- Fixed a `XamlParseException` caused by default two-way binding on the read-only `Changelog` property in the update view, which prevented the Updates & Changelog view from opening.
- Fixed severity badge (`WARNING`) clipping in Dashboard finding rows by allowing the badge column to size dynamically with proper padding.
- Fixed `AssessmentPage` tab routing so navigation triggers from Dashboard, Diagnostics, Alerts, and Reports open directly to Live SSH (`0`) or Offline Import (`1`).
- Added missing `NavigateToSsh` and `NavigateToUpload` commands on `DiagnosticsViewModel` and `RawViewerViewModel` so locked placeholder buttons work reliably.
- Attached `ScrollForward.Enabled` to the global `DataGrid` style so nested tables forward boundary mouse-wheel scrolling smoothly to parent pages.
- Fixed `RawViewerPage.ShowEvidence` line calculation and selection timing so jumping from Alerts reliably highlights and scrolls to the exact evidence line.
- Fixed dark/light contrast overrides on `DashboardPage` memory numbers and `INFO` severity badges.

## [2.0.0] - Enterprise C# WPF & .NET Edition

### Added
- **Native Windows 11 Desktop Application**: Full architectural migration to native C# / .NET 8 using [WPF-UI](https://github.com/lepoco/wpfui) with Fluent/Mica materials, vector icons, and dynamic light/dark theming.
- **Dual Ingestion Engine**:
  - **Live SSH Single Switch Connection**: Direct switch profiling over SSHv2 via SSH.NET with password and privileged secret elevation (`enable`), real-time streaming console logs, and cancellation tokens.
  - **Offline Show-Tech & Backup Import**: Fast file ingestion supporting single text files (`.txt`, `.log`, `.cfg`) and compressed `.zip` archives.
- **NOC Operations Dashboard**:
  - Top executive status cards: Device Status pulse, glowing Critical/Warning counters, System Specs & Uptime.
  - Real-time Active Alerts feed categorized by domain (Syslog, Control Plane, POST Diagnostics, Storage, Layer 2, Power).
  - Log Message Frequency visual ranking chart with severity-coded badges.
  - Platform Memory utilization gauge with byte-accurate DRAM and IOS pool calculations.
- **Deep Diagnostics Explorer**:
  - **Interfaces & Layer 2**: Interface metrics, err-disabled root causes, anomaly counters (CRC, drops, runts, resets), dynamic MAC table, MAC flap loop detection, and Spanning Tree VLAN forwarding posture.
  - **Hardware, Power & Sensors**: Modular chassis/stack members, thermal sensor readings, modular power supplies (PSU-A/B), and PoE inline wattage allocations.
  - **CPU, Memory & Storage**: Top 20 CPU processes, top 20 memory-holding processes, memory pool statistics, flash file systems, and CPU policer punt storm drops.
  - **Redundancy & Crashes**: SSO redundancy states, reload history with failure codes, switchover events, and flash core dump/crash artifact scanner.
  - **Logging & Licensing**: Syslog facility/severity breakdown and Cisco Smart Licensing status.
- **Raw Command Output Inspector**: Integrated terminal viewer with monospace font styling, syntax colors, command search, copy to clipboard, and file export.
- **Standardized "About & System" View**:
  - Windows 11 Fluent 3-card layout matching companion network automation tools.
  - Card 1: App specifications, runtime details, and application log folder launcher.
  - Card 2: Developer identity details, timeless network automation profile, and direct links to LinkedIn and GitHub.
  - Card 3: Feature capabilities and technical coverage summary.
- **Troubleshooting Correlations & Findings**:
  - Evidence-backed alerts for err-disabled ports, PSU faults, BPDU guard violations, punt storms, and low storage.
- **Standalone Distribution**: One-click PowerShell build script (`build.ps1`) publishing a self-contained, single-file win-x64 executable (`CiscoTechSupportAnalyzer.exe`).

### Changed
- Replaced the legacy Python/Flask HTML webview architecture with native WPF rendering, eliminating external runtime dependencies.
- Replaced browser-based tables with native virtualized DataGrids featuring independent scroll forwarding and instant column sorting.
- Enhanced parser regexes to support both dash separators (`--- show ... ---`) and equal-bar separators (`=== show ... ===`), as well as prompt-based CLI captures (`Switch# show ...`).
- Improved memory pool calculations with platform DRAM detection and zero-division safeguards.

### Fixed
- Fixed table scroll interference where inner DataGrid scrolling propagated awkwardly to parent page scroll viewers.
- Fixed theme-dependent text color and badge styling in dark mode for diagnostic tags and syslog severity labels.
- Fixed single-file upload selection flow to prevent accidental multi-switch aggregation.
- Fixed cross-platform line ending normalization (CRLF / lone CR).
- Handled plural process command aliases (`show processes cpu sorted`, `show processes memory sorted`).

---

## [1.0.0] - Legacy Python Prototype

### Added
- Initial Python prototype using Flask and PyInstaller.
- Offline parsing of basic `show tech-support` text captures.
- HTML report rendering with Chart.js visualization.
