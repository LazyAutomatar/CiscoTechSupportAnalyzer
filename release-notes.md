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