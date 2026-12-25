# Network Health Reporter UI transfer

Reference: `Majordean0303/Network-Health-Reporter` main at
`3e1549f6870f59de3ad5287fe03dd6053ef2647b` (including the v2.2.0 UI fixes).
This application remains C#/.NET; no Python UI is introduced.

Windows, macOS and Linux packages are built from the Avalonia project. The earlier
Windows (WPF) project is no longer packaged; it stays because the Avalonia project compiles the view models, models and services of the WPF project
and has its own XAML for the same seven pages. `PageParityTests` fails when a
page's text, commands, bindings or table columns differ between the two, so change
both pages together.

| Reference fix | Analyzer implementation |
| --- | --- |
| Title-bar spacing and native window controls | 48px title bar; macOS leading and Windows trailing clearance; compact 28px actions; own window buttons on Linux |
| Zoom controls and drag conflicts | Dedicated drag/double-tap title region; Ctrl +/-/0 for 70–150% scale in the Avalonia app |
| Small/high-DPI display sizing | Physical working area converted to logical units, window fitted to screen; sidebar collapses to icons based on available width after zoom |
| Theme contrast and bundled typography | Dynamic light/dark brushes, explicit hover/pressed accent foregrounds, bundled fonts with Segoe UI and Consolas letter widths in the Avalonia app, System/Light/Dark selection |
| Rounded badges and grouped actions | Theme-aware badges, responsive toolbars and finding status labels |
| Table readability and long names | Star-sized resizable columns with minimum widths, automatic row heights, wrapped text and horizontal scrolling |
| Full empty state | Entire finding layout hidden when no findings match; guidance points to coverage |
| Finding inspector | Separate observation, affected context and verification cards; selectable text; copy checks / inspection; raw output retained in dedicated source viewer |
| Larger useful viewport | Collapsible capture context and section summary; responsive sidebars; scrollable inspector and About page |
| About, changelog and update details | Build/platform details, embedded changelog, feed settings, release-note preview, explicit check/download/install in both native desktop editions |
| Update resilience | Proxy-aware HTTPS, bounded transfers, cancellation, semantic version ordering, checksums, file-type validation and explicit installer handoff |

Topology canvas routing, port bubbles, WLC/AP diagrams, live discovery controls,
Excel audit layout and Network Health Reporter's domain-specific tabs do not
exist in this analyzer. Their fixes have no matching UI here. The analyzer keeps
its troubleshooting dashboards and exact command-line evidence navigation.

Validation uses synthetic captures: light/dark rendering, compact panels at
150% zoom, wide tables, title-bar actions, empty-state behavior and evidence
navigation. Native system chrome, monitor transitions, clipboard integration and
an end-to-end Windows install/restart still require interactive platform checks.
