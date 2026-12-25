# Security and distribution

Analysis runs on your computer in C#/.NET. The app does not upload captures,
findings or reports. Reports can contain sensitive device data; review exported
files before sharing them.

## When the app uses the network

- **Update check.** On Windows, Linux and macOS the app checks the configured
  update feed shortly after it starts. This is on by default and can be turned
  off under **About & System** > **Update feed and settings**. The server
  receives ordinary web request data, including your IP address and the app
  version.
- **Update download.** The Windows app downloads an available installer in the
  background by default; this can be turned off in the same place. The Linux and
  macOS app downloads a package when you ask it to, or in the background if you
  turn that on. Nothing is installed without an action from you.
- **Live SSH.** On Windows, Linux and macOS the app connects to the device you
  enter when you start an SSH assessment, and runs diagnostic commands that do
  not change the configuration. It remembers each device's SSH host key on first
  connection and refuses a changed key before credentials are sent.

## Files the app keeps

Settings, the optional report branding (names and logo), a log file, the remembered SSH host keys (`known_hosts.json`) and
downloaded update packages are stored in your user profile: under `%AppData%`
and `%LocalAppData%` on Windows, `~/.config` and `~/.local/share` on Linux, and
`~/Library/Application Support` on macOS, in a `CiscoTechSupportAnalyzer`
folder. Captures and reports are saved only when you save or export them.

## Protecting the offline core

Keep the source repository private. Share only the files selected by the release
scripts from `artifacts/release`, never a source checkout or the entire build tree.
Release packaging uses pinned Obfuscar 2.2.50 to rename internal implementation
and hide string literals before bundling the core into the desktop executable.
Public contracts and property names remain compatible with the UI and JSON.
The transformed core must pass the core regression suite before an archive is
created. Packaging fails if protection fails; there is no unprotected fallback.

Source, PDB symbols, protection configuration and name maps are excluded from
public packages. Name maps stay in the private build tree under
`artifacts/protected`; retain them privately if needed for diagnostics.
Normal development builds and the development CLI are not obfuscated.

This raises the effort required for casual decompilation. It does **not** make
offline code non-extractable, prevent determined reverse engineering or encrypt
all runtime data. Single-file .NET bundles can be unpacked. Strong secrecy of an
algorithm would require keeping it off the user's machine. Do not embed secrets
or private keys in either public or obfuscated code.

## Input, exports and updates

- Capture reads reject files over 64 MiB, decoded text over 32 Mi characters,
  lines over 128 Ki characters, over 500,000 lines or over 4,096 sections. Many
  parser searches also have a time limit, but not all of them. These bounds
  reduce the risk of resource exhaustion; this is not a sandbox for hostile
  native dependencies.
- HTML exports escape capture text and restrict active content with a CSP.
- Updates require HTTPS, size/hash/type checks and restricted redirect hosts.
  Local manifests must use absolute local paths; UNC/device paths are rejected.
  The Windows installer is reverified while holding a file handle through launch.
  On Linux and macOS the package is verified again and exactly those bytes are
  unpacked; links and paths outside the package are refused.
- SHA-256 proves consistency with the selected manifest, **not publisher
  identity**. Someone controlling that feed can replace both hashes and files.
  Authenticode signing and macOS notarization are not configured. Use a trusted
  feed; future signing keys belong in a protected signing service or secret store.
- NuGet dependencies have committed lock files and CI uses locked restore.
  Advisory audit failures stop restore; Dependabot checks dependencies weekly.
  GitHub Actions are pinned to commits and use read-only repository permissions.

## Reporting an issue

Do not report a security problem in a public issue. If the
[public repository](https://github.com/LazyAutomatar/CiscoTechSupportAnalyzer/security)
offers **Report a vulnerability**, use it; otherwise contact the maintainer
privately through [LinkedIn](https://www.linkedin.com/in/yash-nalawde). Give the
version, the platform and a minimal redacted way to reproduce it. Do not post
credentials or customer captures.
