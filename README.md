<img src="docs/images/logo.png" alt="Cisco Tech Support Analyzer" width="80">

# Cisco Tech Support Analyzer

Assess Cisco IOS and IOS XE switches and routers from saved `show tech-support` captures or read-only SSH sessions. Audit device health, inspect the exact CLI evidence behind every warning, explore parsed diagnostic tables, and export presentation-ready reports.

[![Version](https://img.shields.io/badge/version-2.6.0-0078D4.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-555555.svg)](#download)
[![License](https://img.shields.io/badge/license-Freeware-brightgreen.svg)](LICENSE.md)
[![Developer](https://img.shields.io/badge/developer-Yash%20Nalawde-blue.svg)](#support-and-license)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support-FFDD00?logo=buy-me-a-coffee&logoColor=000000)](https://buymeacoffee.com/yashn0303)

---

[Download](#download) · [Quickstart](#run-your-first-assessment) · [Capture & SSH](#bring-your-own-capture) · [Alert Coverage](#alert-coverage) · [Diagnostics Explorer](#diagnostics-explorer) · [Reports](#reports) · [Changelog](CHANGELOG.md)

![Sample switch dashboard showing health scorecard, barometers, and prioritized findings](docs/images/sample-dashboard.jpg)

*Dashboard is the opening workspace. Load a saved capture, connect over live SSH, or try the built-in sample switch to evaluate device health and trace prioritized findings. The screenshots here are from the Linux app; the Windows and macOS apps have the same pages.*

> [!NOTE]
> **What's New in v2.6**
> - **Updates on every system:** on Linux and macOS, the app now installs an update itself, as on Windows. Install this version by hand once more; after that, use **Download & install update**.
> - **Your name on the reports:** add your organization, site, engineer and logo to the PDF, Word and HTML reports.
> - **A clearer Reports page:** the export buttons come first, missing commands are easy to see, and the security posture is a table with a coloured status per line.
> - **2.5.1:** the pages look the same while no capture is loaded, and the theme button is simpler. On Linux, the window buttons fit the title bar, and the app's icon appears or changes right after `install.sh`.
> - **2.5.0, one app on every platform:** macOS and Linux now have the same seven pages as Windows, with read-only Live SSH and PDF and Word reports.
> - **New look on Windows:** the Windows app looks a little different, because all three systems now use the same app. Your theme and update settings are kept.
> - **Easier on Linux and macOS:** the downloads start right after extraction, and on Linux `install.sh` adds the app to your application menu.
> - **Fixes:** large session logs no longer end the analysis with a time limit error, and a saved report keeps the content and name it had when you chose to save it.
> - **Licence notices:** every download includes [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
> - [View complete changes in the Changelog](CHANGELOG.md)

---

<a id="how-to-build--run"></a>
<a id="running-the-standalone-executable"></a>

## Download

Choose the package for your operating system. All downloads are self-contained with no separate runtime installation required.

By downloading or using Cisco Tech Support Analyzer you agree to its [terms](EULA.txt).

| Platform | Architecture | Package | How to Start |
| :--- | :---: | :--- | :--- |
| **Windows** | x64 (Installer) | `CiscoTechSupportAnalyzer-2.6.0-win-x64-setup.exe` | Run the setup wizard; launches from the Start menu or optional Desktop shortcut. |
| **Windows** | x64 (Portable) | `CiscoTechSupportAnalyzer-2.6.0-win-x64.zip` | Extract the ZIP to a folder and run `CiscoTechSupportAnalyzer.exe`. |
| **macOS** | Apple Silicon (ARM64) | `CiscoTechSupportAnalyzer-2.6.0-osx-arm64.tar.gz` | Extract the archive into its own folder and run `./TechSupport.Desktop` from Terminal. |
| **macOS** | Intel (x64) | `CiscoTechSupportAnalyzer-2.6.0-osx-x64.tar.gz` | Extract the archive into its own folder and run `./TechSupport.Desktop` from Terminal. |
| **Linux** | x64 | `CiscoTechSupportAnalyzer-2.6.0-linux-x64.tar.gz` | Extract the archive into its own folder and run `./TechSupport.Desktop`, or [add it to the application menu](#install-on-linux). |
| **Linux** | ARM64 | `CiscoTechSupportAnalyzer-2.6.0-linux-arm64.tar.gz` | Extract the archive into its own folder and run `./TechSupport.Desktop`, or [add it to the application menu](#install-on-linux). |

[View all available release packages and checksums](https://github.com/LazyAutomatar/CiscoTechSupportAnalyzer/releases)

> [!TIP]
> - **Appearance & Navigation:** The theme button in the title bar cycles **System**, **Dark** and **Light**; the choice is remembered. Use <kbd>Ctrl</kbd> + <kbd>1</kbd> through <kbd>Ctrl</kbd> + <kbd>6</kbd> to jump between Dashboard, Capture, Alerts, Diagnostics Explorer, Raw Evidence, and Reports.
> - **About & Updates:** Open **About & System** in the sidebar footer to view build details, check the release feed for updates, and browse the bundled offline changelog. The app checks for updates when it starts, and the Windows app also downloads a new installer in the background; both can be turned off under **Update feed and settings**. An update is installed on Windows, Linux and macOS when you select **Download & install update**; nothing is installed without your action.

> [!IMPORTANT]
> **The Windows files of version 2.6.0 are not signed**, so Windows cannot confirm who published them and may warn you. Before you run a file, compare its SHA-256 with the one on the [release page](https://github.com/LazyAutomatar/CiscoTechSupportAnalyzer/releases); in PowerShell: `Get-FileHash .\CiscoTechSupportAnalyzer-2.6.0-win-x64-setup.exe`. If they differ, delete the file.
>
> The macOS files are not notarized by Apple, so macOS may refuse to start them at first.

---

## Install on Linux

The Linux download includes `install.sh`, which adds the app to your application menu. Extract the archive into its own folder and run the script there, without `sudo`. No network connection is needed.

```bash
mkdir analyzer
tar -xzf CiscoTechSupportAnalyzer-*-linux-*.tar.gz -C analyzer
./analyzer/install.sh
```

It installs for your user only: the app in `~/.local/opt/ciscotechsupportanalyzer`, the command `ciscotechsupportanalyzer` in `~/.local/bin`, and a menu entry with an icon. If `~/.local/bin` is not in your `PATH`, the script tells you what to add.

- **Update:** open **About & System**, select **Check for Updates** and then **Download & install update**. You can also close the app and run `install.sh` from a newer download. It stops if you have saved a file of your own in the app folder, and asks you to move it first.
- **Remove:** run `~/.local/opt/ciscotechsupportanalyzer/uninstall.sh`. Your settings, known SSH host keys and logs stay in `~/.config/CiscoTechSupportAnalyzer` and `~/.local/share/CiscoTechSupportAnalyzer`.

Running `./TechSupport.Desktop` straight from the extracted folder still works without installing.

---

## Run your first assessment

```text
  ┌─────────────────────┐      ┌─────────────────────┐      ┌─────────────────────┐      ┌─────────────────────┐
  │  1. Load Capture    │ ───► │  2. Review Alerts   │ ───► │  3. Explore Health  │ ───► │  4. Export Reports  │
  │  Files or Live SSH  │      │  Prioritized Risks  │      │  Device & L2 Views  │      │  PDF, DOCX, HTML    │
  └─────────────────────┘      └─────────────────────┘      └─────────────────────┘      └─────────────────────┘
```

You can test the complete workflow using the built-in sample capture before connecting to a switch or importing real logs:

1. On **Dashboard**, select **Load sample capture**. The sample switch loads with pre-populated health metrics, barometers, and prioritized findings.
2. Select **Review alerts** (or press <kbd>Ctrl</kbd> + <kbd>3</kbd>) and search for `Gi1/0/12`. Two warnings reference that port—one for err-disabled shutdown and one for a Power over Ethernet (PoE) fault.
3. Click the err-disabled warning to open its detail overlay and select **Open in Raw Evidence**. The viewer jumps directly to line 7 of `show interfaces status` showing `Gi1/0/12` in `err-disabled` state alongside **BPDU Guard** shutdown evidence.
4. Return to **Alerts** and inspect the PoE warning to confirm the `Short circuit` inline power fault (`faulty`, `0.0` watts drawn) with verified CLI evidence for both faults.

---

## Bring your own capture

Navigate to **Capture** (<kbd>Ctrl</kbd> + <kbd>2</kbd>) and choose your collection method:

![Capture workspace with the Log files tab: file list, Browse files, and the Analyze capture card](docs/images/sample-capture.png)

- **Log files:** Select **Browse files** (on Windows and macOS, you can also drop a file) to choose a `.txt`, `.log`, `.cfg` or `.zip` capture from a single device and collection session, then select **Analyze capture**. Captures up to 64 MiB and 500,000 lines are supported; split larger collections. A file with no supported Cisco command output is reported as **Not assessed**.
- **Live SSH:** Enter the switch IP or hostname, SSH port (`22`), username, password, and optional enable secret. Choose the targeted command set or a full `show tech-support`, then select **Run SSH assessment**. The first connection to a device remembers its SSH host key; if the key later changes, the connection is refused before credentials are sent (after a legitimate replacement, remove the device from `known_hosts.json` in `%AppData%\CiscoTechSupportAnalyzer` on Windows, `~/.config/CiscoTechSupportAnalyzer` on Linux or `~/Library/Application Support/CiscoTechSupportAnalyzer` on macOS). A command that does not finish in time is marked incomplete in the raw evidence.
- **Required commands:** If you are collecting terminal output manually, open **Capture → Required commands** to copy the recommended commands.

> [!IMPORTANT]
> **Capture best practices:**
> - Run `terminal length 0` before collecting manual CLI logs so `--More--` prompts do not truncate output.
> - Keep command headings intact (for example, `Switch# show power inline` or `------------------ show running-config ------------------`). If **Raw evidence** shows only a single `show tech-support` block, verify that command headers were preserved in the file.

---

## Alert coverage

The analyzer highlights actionable device risks across five operational areas so engineers can quickly triage security exposures, link issues, hardware faults, and resource pressure.

| Area | Use Cases & What You Can Investigate |
| :--- | :--- |
| **Configuration and management** | Identify insecure remote access (Telnet, HTTP server), weak SNMP communities, missing AAA, and cleartext credentials. |
| **Interfaces and Layer 2** | Catch err-disabled ports, half-duplex links, missing or suspended access VLANs, native VLAN mismatches, DTP negotiation, and MAC flaps. |
| **Power, stack and sensors** | Spot PoE inline faults, low PoE budget headroom, StackWise half-ring or member sync issues, and PSU or thermal sensor faults. |
| **Resources and storage** | Detect low flash filesystem space, buffer pool allocation failures, high CPU load, and ASIC TCAM utilization pressure. |
| **Reliability and logs** | Review abnormal reload history, crashinfo artifacts, clock synchronization gaps, and Smart Licensing communication failures. |

If a capture produces **zero findings**, review **Reports → Evidence and coverage** to confirm which baseline commands were present or missing in your capture. For command coverage details, see [Evidence used by the checks](docs/capture-assessment.md).

---

## Trace a finding

In **Alerts**, filter by severity (`All`, `Critical`, `Warning`, `Info`) or search by interface, VLAN, rule ID, or command. Selecting any row opens the detail overlay with the triggered CLI snippet, potential impact, engineering observation, and verification commands.

![Err-disabled warning for Gi1/0/12 with the flagged CLI line, explanation, and four verification commands](docs/images/sample-alert.jpg)

- **Verify timing:** An err-disabled status reflects the state at capture time, whereas syslog entries record historical events. Compare log timestamps against interface tables before escalating.
- **Jump to raw evidence:** Select **Open in Raw Evidence** inside any finding to open **Raw evidence** (<kbd>Ctrl</kbd> + <kbd>5</kbd>) scrolled directly to the matching command section and line number.

![Raw Evidence viewer jumped directly to line 7 of show interfaces status for Gi1/0/12](docs/images/sample-raw-evidence.png)
- **Hand off next checks:** Use **Copy summary** for ticket notes or **Copy checks** to copy read-only verification CLI commands for live device triage.

---

## Diagnostics explorer

Open **Diagnostics Explorer** (<kbd>Ctrl</kbd> + <kbd>4</kbd>) to inspect operational switch data organized into five practical views:

![Diagnostics Explorer showing organized operational tables across interfaces, hardware, and resources](docs/images/sample-diagnostics.png)

| View | Operational Use Case |
| :--- | :--- |
| **Interfaces & Layer 2** | Review interface status, err-disabled ports, packet drops/anomalies, MAC flaps, MAC address tables, Spanning Tree, and CDP neighbors. |
| **Hardware & Power** | Check hardware modules, power supply redundancy, PoE inline budgets, optical transceivers, environmental sensors, and StackWise status. |
| **CPU, Memory & Storage** | Monitor CPU utilization, memory pools, flash storage capacity, top processes, and TCAM utilization. |
| **Redundancy & Crashes** | Audit reload history, crashinfo files, and chassis redundancy state. |
| **Logging & Licenses** | Review retained syslog activity, NTP/clock synchronization, and Smart Licensing status. |

---

## Reports

Open **Reports** (<kbd>Ctrl</kbd> + <kbd>6</kbd>) to export finished handovers and review **Evidence and coverage** and the **Security and Layer 2 audit posture**:

![Reports page with the four export buttons, the report branding with an example logo, and the list of missing commands](docs/images/sample-reports-page.png)

| Deliverable | Format | Use Case |
| :--- | :---: | :--- |
| **Assessment PDF** | `.pdf` | Executive and customer handover report with health scorecard, severity summary, device telemetry, CLI evidence, and coverage notes. |
| **Editable Word** | `.docx` | Customizable Microsoft Word document for adding team commentary, remediation owners, or change-window notes. |
| **Standalone HTML** | `.html` | Self-contained browser-readable report for easy offline sharing and quick evidence navigation. |
| **Structured JSON** | `.json` | Machine-readable export for ticket automation, SIEM/CMDB workflows, or custom internal tooling. |

**Add your branding (optional):** under **Report identity and branding** on the same page, enter an organization, a site and an assessing engineer, and select a logo (PNG, JPEG, BMP or WebP, up to 10 MB). They appear at the top of the PDF, Word and HTML reports, and the organization also in the page header of PDF and Word. The app remembers them on your computer. JSON exports do not contain them.

> [!CAUTION]
> **Sanitize before external sharing:**
> By default, HTML and JSON exports include the full captured command sections. Clear **Include full command output in HTML and JSON exports** on the Reports page to keep only the findings with their evidence excerpts and the parsed tables, which include log messages. If your capture contains `show running-config`, review and redact credentials or sensitive site details before distributing externally.

<details>
<summary><b>See the first page of the sample PDF</b></summary>

![First page of the sample PDF with an example logo and organization, the warning counts, the switch identity, memory and storage](docs/images/sample-report.png)

</details>

---

<a id="about-updates-and-support"></a>

## Support and license

Cisco Tech Support Analyzer is closed-source freeware created and maintained by **Yash Nalawde**. Personal and commercial use and redistribution of unmodified official packages are permitted under the terms of the [EULA](EULA.txt) and [License](LICENSE.md).

- **Bug Reports & Feature Requests:** Include the application version, finding title, command name, and a short redacted CLI excerpt. [GitHub Issues](https://github.com/LazyAutomatar/CiscoTechSupportAnalyzer/issues) · [Security Reporting](SECURITY.md) · [Changelog](CHANGELOG.md) · [Third-party notices](THIRD-PARTY-NOTICES.txt)
- **Connect & Contribute:** Want to collaborate, share real-world Cisco diagnostic edge cases, or contribute ideas to the project? Reach out directly via [LinkedIn](https://www.linkedin.com/in/yash-nalawde), connect on [GitHub](https://github.com/LazyAutomatar), or open a discussion/issue in the repository.
- **Support the Project:** [Buy Me a Coffee](https://buymeacoffee.com/yashn0303)

Cisco, IOS and Catalyst are trademarks or registered trademarks of Cisco Systems, Inc. and/or its affiliates. This app is not affiliated with or endorsed by Cisco.
