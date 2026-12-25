# macOS signing, notarization and distribution (UI-34)

No signing identity, notarization credential or provisioning profile is committed. The
signing manifest (`apps/ordonnanz-desktop/macos/signing-manifest.json`) pins the bundle IDs,
app group, entitlements and required pipeline steps; `ExportOptions.plist` is the Developer
ID export template.

## Packaging and auto-update (UI-35)

{{#include media/package.html}}

The macOS app includes the CLI, daemon, network helper, server and MCP tools
under `Contents/MacOS`. After building and signing the app, run
`make -f packaging/macos/Makefile` from the workspace root to create
`target/release/bundle/ordonnanz-<version>.pkg`. The build verifies the app,
builds a distribution archive with welcome and conclusion pages, expands
`desktop.pkg` inside it and compares the helper, installation script and
page resources. The PKG
still needs installer signing and notarization before distribution.

For Linux, run `cargo tauri build --bundles deb,rpm,appimage` from
`apps/ordonnanz-desktop` on a Linux build host. For Windows live updates, build the desktop
with `cargo tauri build --ci --no-bundle -- --locked` in the same directory on
Windows, then use the standalone NSIS definition below. It requires the web runtime
on the destination machine. The separate Tauri NSIS bundle includes an offline web
runtime installer and supports offline installation while the desktop and core are closed.

Open **Core → Integrations** to select Stable or Beta and save the setting. The desktop
checks the selected channel at startup and every 30 minutes while open when automatic checks
are enabled. **Check for updates** reads the saved channel on demand. A newer verified
release appears with its version and release notes. Select **Download update** to prepare
that exact release. You can stay connected during download. Select **Save installer** to
save a supported verified package to Downloads. Disconnect the VPN before opening the
installer yourself.

Choose **Download, install and restart** to approve all three steps together.
If you chose to download first, select **Install and restart** when ready. Approve
the operating system prompt if requested. The desktop rechecks the private copy.
Linux uses the system package tool for DEB or RPM; the portable AppImage candidate is
not installed by the updater. macOS accepts PKG or a
verified DMG containing the app in a writable installation directory. Windows
uses its signed installer and reopens the desktop after it finishes.

### Live Update

On Windows, macOS and Linux, choose **Install and restart** from the desktop
that started the active TUN. Keep the desktop open through the authorization
prompt. A temporary worker must pass an echo test over the configured outbound
before installation starts. New connections then use that worker. After installation
the desktop checks the installed versions and the daemon repeats the echo test
through the new worker. Existing TCP connections and UDP associations keep their
original worker until they close. The packet owner keeps the TUN, DNS and routes.

Windows requires the signed Live Update setup EXE. An older EXE or MSI cannot
perform a connected update. On Linux, check that the previous RPM has no helper
restart hook. On macOS, `update-installer.sh` in the local handoff uses the same
handoff when the installed CLI supports `live-update` and the background surfaces
agent is running; otherwise it closes the app and core for a standard install.
Local or system proxy sessions, native extensions, an attached-only desktop and
Alpine APK, Nix or OpenWrt package upgrades do not use the app handoff; save the
installer and wait until you can disconnect, or use the distribution package
manager while disconnected. Interactive Windows setup starts a handoff automatically. If the
VPN is still connecting after a short wait, setup cancels that attempt before
replacing the files and reconnects with the same profile after restarting the app.
The desktop verifies the session image against the installed daemon before
starting it. This process owns packet handling. The first transport worker
and its successors run separately. A retiring worker exits when its last
flow closes. The session host and helper load updates at their next restart.
Other saved packages require the updater to coordinate it.

If preparation fails, installation stops. If installation or the new worker fails,
the updater requests a return to the previous worker. An abandoned transaction
expires after 15 minutes. On cancellation, connections already using the
temporary worker can finish before that worker exits. If the installer lost
its reply, wait for the pending handoff to end, then retry from the same
desktop. Check the installed files before retrying because reverting
traffic does not undo a completed package transaction. Restart the packet owner and
helper after disconnecting to load changes to those processes.

### Live updates during development

Install a build with the `live-update` CLI and matching daemon once while disconnected.
For later builds, use Python 3.11 or newer from the workspace root as the desktop
user. The local installer accepts the same version again. Use only a reviewed build
and take both SHA-256 values from the build inspection record. The daemon digest
must cover the final packaged executable after stripping and signing.

```sh
python3 packaging/live_update.py "$PACKAGE" --version 0.1.0 \
  --sha256 "$PACKAGE_SHA256" --daemon-sha256 "$DAEMON_SHA256"
```

Choose the macOS PKG, Windows Live Update EXE, Linux DEB or RPM, or an Arch
`.pkg.tar.zst` for the installed layout. The Arch package updates core tools only.
The launcher copies the current CLI before replacing files and checks the installed
daemon digest before promotion. It leaves the desktop open. The currently running
interface continues to show its old build until you reopen it. The launcher
requires an active TUN and never falls back to disconnecting. Once a live update is
committed, a later live update can start while older connections finish on their
previous workers.

The local command uses the current user's control endpoint and passes only a
transaction ID and an action. The daemon selects its own executable. Digest checks
identify the reviewed bytes but cannot establish who built them. The desktop feed
continues to require a signed, newer release.

### Release verification

Release builds need `ORDONNANZ_UPDATE_PUBLIC_KEY` at build time. This is the
trusted Ed25519 public key as 64 hex digits. With a key configured, desktop builds
default to the public download page base `https://ordonnanzdev.github.io/download`
and read signed manifests from `https://ordonnanzdev.github.io/download/stable/<target>.json`.
The website build copies those manifests from the latest stable GitHub release's
assets; a signed manifest points to an immutable installer asset from the same
release. The app verifies the manifest, compares its version with the running
version, and checks the installer digest before handing the package to the native
installer.

Set `ORDONNANZ_UPDATE_FEED` to an HTTPS snapshot root for a custom distribution
or the Beta channel. The app then reads `<base>/<channel>/<target>.json`, and
the package endpoint serves a direct HTTPS response. Target names use the OS and
architecture, such as `macos-aarch64` or `windows-x86_64`. Linux desktop targets
also select the package format: Debian/Ubuntu use `linux-x86_64-deb` or
`linux-aarch64-deb`, Fedora/RHEL/openSUSE use the matching `-rpm` target, and the
unqualified `linux-<arch>` manifest remains a legacy fallback. Android uses
`android-universal`, `android-aarch64` or `android-x86_64`.
Manifests are limited to 32 KiB and packages to 1 GiB. Without a trusted key,
the app makes no update request. For a live local proxy connection, requests
use the daemon's loopback listener. A failed proxy request is reported in the app.

Schema 2 signs the UTF-8 byte sequence `schema=2\nversion=<version>\nchannel=<channel>\ntarget=<target>\nurl=<url>\nsha256=<hex>\nnotes=<notes>`.
Here `\n` means a single LF. After `notes=`, the payload ends with the notes exactly as
decoded from JSON. The manifest includes these fields with the numeric key
`schema_version`, plus `signature` as 128 hex digits. The artifact digest covers the final
package bytes. Keep the signing key with the release signer.

## Windows support and distribution (ADR-0024, WIN-01)

Windows integration is designed in ADR-0024
(`spec/adr/0024-windows-platform-integration.md`) and implemented by `WIN-01`..`WIN-15`. The
helper service (`F1`), standard TUN baseline (`F2`) and per-user WinINET system proxy
(`WIN-07`, with registry snapshot/readback/restore, PAC/auto-detect preservation, machine
policy refusal and crash recovery) are implemented and verified on a Windows 11 ARM64 VM;
the persistent WFP fail-closed guard (`WIN-04`), split routes, IPv6 policy, bypass prefixes,
direct source binding, strict-route DNS protection (`WIN-05`/`WIN-06`) are also implemented
and VM-tested; the remaining target items (native VPN profile and widgets) remain in
progress, so the matrix below is a contract and verification plan where those later tasks
are still pending rather than a claim of completed support.

| Tier | OS | Architecture | Contract |
| --- | --- | --- | --- |
| Primary | Windows 11 22H2/23H2/24H2/25H2 | x64 | Desktop host, standard TUN, system proxy, native Windows VPN profile when the signed MSIX plug-in package is usable, tray panel and Windows 11 Widgets Board provider. |
| Primary | Windows 11 22H2+ | ARM64 | Same features where the signed packages/Wintun ARM64 components and VM evidence exist; otherwise the capability reports the exact unavailable item. |
| Supported | Windows 10 1809–22H2, LTSC 2019/2021 (22H2 primary) | x64 | Desktop host, standard TUN, system proxy, native Windows VPN profile (sideload/Store constraints apply on 1809–1909), tray panel; no Windows 11 widgets. |
| Refused | Windows 8.1, Windows 7, earlier, unknown build/architecture | any | Clear compatibility message and no TUN/native capabilities; no service install, Wintun open or route/firewall/DNS mutation. |

The Windows package contract is a baseline Tauri NSIS/MSI installer bundling the desktop,
daemon, helper service, CLI/server/MCP and the signed Wintun DLL with one-time elevated
service registration, `ordonnanz://` deep link, PATH/Start Menu integration and uninstall
cleanup, plus an optional signed MSIX companion package for the Windows VPN plug-in and
Windows 11 widget provider. All signing uses operator-supplied credentials via
contributor-local scripts; no certificate, key, publisher identity, personal name or local
path is committed. Wintun redistribution requires an explicit signed-DLL version/hash and
licence provenance record. The native Windows VPN profile is capability-disabled unless the
`WIN-08` feasibility gate proves signed MSIX plug-in packaging and OS UI integration; a
built-in `Add-VpnConnection` profile is never presented as an ordonnanz VPN profile.

A contributor-local Windows test script mirrors the Ubuntu VM script:
`powershell -NoProfile -ExecutionPolicy Bypass -File tests\e2e\windows-vm.ps1` (or
`tests\e2e\windows-vm.cmd`). It verifies the Windows 10/11 compatibility gate, optionally
installs Rust/MSVC prerequisites with `-InstallDeps`, builds the release CLI/daemon/MCP
binaries, runs the control-plane named-pipe tests, drives a real `ordonnanzd` over a unique
named pipe through `ordonnanz.exe`, and writes redacted evidence to
`target\windows-test\evidence.txt`. The packaged source snapshot for a test laptop lives at
`target\windows-test\ordonnanz-windows-test.zip` with a matching `.sha256`; a prebuilt
MSVC static-CRT bundle for an external tester lives at
`target\windows-test\ordonnanz-windows-prebuilt-test.zip` and is exercised with
`windows-vm.ps1 -Prebuilt`, which selects `prebuilt\windows\x64` or
`prebuilt\windows\arm64` for the host architecture (core x64/ARM64 executables can be
cross-built on macOS with `cargo xwin build --target x86_64-pc-windows-msvc` or
`aarch64-pc-windows-msvc` and `RUSTFLAGS="-C target-feature=+crt-static"`). The standard TUN
baseline is exercised by the Windows VM integration test described below; WFP, split routes,
split/strict DNS, native VPN profiles and widgets remain pending later Windows tasks and are
not tested by this baseline harness. Windows per-user system proxy is covered by the
platform crate's injected WinINET/registry tests and a live ARM64 VM check of apply,
readback, browser-facing registry state, clean restore and crash recovery.

### Windows installer, upgrade and uninstall

The Windows package is a per-machine NSIS installer configured by
`apps/ordonnanz-desktop/tauri.windows.conf.json` and
`packaging/windows/package.json`, with the shared lifecycle hooks in
`apps/ordonnanz-desktop/windows/installer-hooks.nsh` and the standalone
`packaging/windows/installer.nsi` build definition. It installs into
`C:\Program Files\Ordonnanz` and bundles the desktop host, all five core executables
(`ordonnanz.exe`, `ordonnanzd.exe`, `ordonnanz-helper.exe`, `ordonnanz-server.exe`,
`ordonnanz-mcp.exe`), the Wintun DLL, the PATH integration script and both license texts.
The desktop app needs no separately installed core: it launches the sibling daemon and
discovers the same bundled executables in **Core → Install & PATH**.

- **Installer registration:** the installer refuses Windows versions older than Windows 10
  version 1809 (build 17763) and installs only when the package architecture matches the
  PC's native architecture. It creates the Start Menu shortcut under **Ordonnanz**, registers
  the `ordonnanz://` protocol handler, adds the install directory to the machine PATH, and
  registers only the owned `ordonnanz-helper` Windows service through the bundled helper
  (`install --binary ... --wintun-dll ...`). Browser/UAC prompts come from Windows itself;
  no terminal window is shown.
- **Connected upgrade** uses the dedicated NSIS live mode. Setup stages files in
  the installation directory, preserves the running service and its registered
  owner, and rolls back replacements if a file cannot move. Locked previous
  images can remain until reboot.
- **Offline upgrade and repair** require the desktop and daemon to exit first.
  Setup refreshes the owned helper service and registration. The helper repair
  command restores product-owned state after a crash.
- **Uninstall** requires the desktop and daemon to exit, runs helper repair and removes
  only its own `ordonnanz://` protocol key (after checking the command points into its
  install directory), removes only its own PATH entry while preserving every other entry,
  and deletes its installed files, Start Menu shortcut and uninstall registry key. It does
  not recursively delete unrelated files.
- **Wintun provenance and signing:** `packaging/windows/wintun.json` pins Wintun 0.14.1
  (`amd64` SHA-256 `e5da8447…dafce`, `arm64` SHA-256 `f7ba8900…3f80`) and
  `packaging/windows/wintun-LICENSE.txt` carries WireGuard LLC's prebuilt-binaries license.
  `node packaging/windows/stage-wintun.mjs` verifies the DLL hash before staging it and
  refuses a mismatch; it never downloads binaries. Code signing is operator-supplied with
  their own certificate or self-signed test certificate; no certificate, key, publisher
  identity or local path is committed. Verify installed files with
  `Get-AuthenticodeSignature` and record the signature status and DLL SHA-256 in release
  evidence; if signing credentials are unavailable, record that as a blocker instead of
  calling the package signed.

Build the standalone installer from a Windows release payload (with `makensis` 3.x):

```text
makensis -NOCD -DVERSION=0.1.0 -DARCH=arm64 \
  -DSOURCE_DIR=<release-dir> -DWINTUN_DLL=<verified-wintun.dll> \
  -DPATH_SCRIPT=packaging/windows/configure-path.ps1 \
  -DICON_FILE=apps/ordonnanz-desktop/icons/icon.ico \
  -DLICENSE_FILE=LICENSE \
  -DWINTUN_LICENSE_FILE=packaging/windows/wintun-LICENSE.txt \
  -DOUTFILE=target/windows/ordonnanz-0.1.0-arm64-setup.exe \
  packaging/windows/installer.nsi
```

The standalone definition fails at compile time if any required payload file is missing.
The Tauri Windows configuration uses the same payload layout and NSIS hooks; on Windows the
normal `cargo tauri build` flow stages the verified Wintun DLL before bundling. Release and
CI Windows builds link the static C runtime (`-C target-feature=+crt-static`) so the
installed executables import only Windows system DLLs and helper service registration does
not require a separately installed Visual C++ Redistributable. Earlier offline
verification on a Windows 11 build 26200 ARM64 VM with the official Wintun 0.14.1 ARM64 DLL
(Authenticode status Valid, hash matching the manifest) passed silent install, repeated
upgrade, upgrade while the helper service was stopped, silent uninstall and final reinstall:
the installed directory contained all eight payload files plus the uninstaller, the helper
service was running, `ordonnanz.exe --version` printed `0.1.0`, the `ordonnanz://` handler
and Start Menu shortcut existed, and the machine PATH contained exactly one install
directory entry. Uninstall removed only the owned directory, service, protocol key, PATH
entry, Start Menu shortcut and uninstall key. Signed public artifacts remain
operator-credential gated; this ARM64 verification used the unsigned test installer.

### Windows helper service and TUN baseline

`ordonnanz-helper` includes the Windows helper service and the standard TUN baseline. Run
these commands from an elevated (administrator) terminal for the one-time setup and service
controls:

```powershell
ordonnanz-helper install [--binary PATH] [--wintun-dll PATH]
ordonnanz-helper status
ordonnanz-helper start
ordonnanz-helper stop
ordonnanz-helper repair [--pipe PIPE]
ordonnanz-helper uninstall
```

- `install` registers only the `ordonnanz-helper` Windows service with automatic start,
  SCM restart recovery and the installing user's owner SID on the local helper pipe. It is
  safe to re-run after an update: an existing service is updated instead of duplicated,
  and later reconnects reuse it without asking for another UAC prompt. `uninstall` stops and
  removes only that service. Pass `--wintun-dll <absolute-path>` to record an explicit signed
  Wintun DLL path in the service command line; otherwise the helper loads `wintun.dll`
  beside its own executable. The desktop Permissions page also exposes a Windows-only
  helper-service card whose host command reads the native service state and installs or
  starts the service through Windows' own UAC elevation prompt (`ShellExecuteExW` runas,
  no terminal or command window). The desktop daemon and Windows PowerShell/service helper
  children run with `CREATE_NO_WINDOW`, so opening the app does not flash a `cmd` window.
- Normal unprivileged sessions and the desktop host check the service with
  `ordonnanz-helper probe` (or `--pipe <local-pipe>`) and the daemon's
  `connection.windows_helper` capability. The helper control pipe is local-only, restricted
  by an owner-ACL DACL, and verifies the connecting process's user SID and optional session
  before reading a request frame. Requests use the versioned `ordonnanz-ipc` envelope with
  bounded frames and never carry profile credentials. Two sibling local owner-ACL packet
  pipes (`\\.\pipe\ordonnanz-helper-packets-down` and `...-packets-up`) carry bounded IP
  packet frames between the helper-owned Wintun adapter and the daemon; the helper never
  sends packet payloads over the control pipe.
  If packet processing stops during an active session, the next status check
  reports **Error** and clears the displayed DNS resolver. A full receive queue
  can drop packets, but it still delivers a helper read error. A failed write
  also wakes the packet loop even when no incoming traffic arrives.
  Run `ordonnanz-helper probe` to check the service, then reconnect.
  The error alone does not remove the firewall guard. To end the session
  without reconnecting, use `ordonnanz down`.
- Standard TUN is available through the daemon when it is started with
  `--helper-socket \\.\pipe\ordonnanz-helper` (for example
  `ordonnanzd serve --helper-socket \\.\pipe\ordonnanz-helper ...` and `ordonnanz up <profile>`).
  The daemon owns profile credentials, routing decisions, the DNS pipeline, probes and the
  flow ledger; the helper owns the Wintun adapter, routes, firewall guard, NRPT capture and
  server/direct permits. `connection.tun` reports the implemented `tun` and
  `tun+local-proxy` baseline only when the helper pipe is configured; `connection.system_proxy`
  reports per-user WinINET support (or the exact policy blocker) independently of the helper
  service; `connection.windows_wintun` and WFP/native-VPN/widget modes stay
  capability-disabled until their tasks land.
- Crash recovery and service logs: the helper records product-owned network state (adapter
  alias, address, route families, IPv6 blackhole, NRPT capture, permits, firewall guard and
  its pre-guard profile snapshot) in the bounded journal
  `C:\ProgramData\Ordonnanz\helper-recovery.json` before and after each tunnel change and
  clears it after a clean teardown. On service start, stop or explicit `ordonnanz-helper
  repair`, stale owned firewall rules, routes, permit routes, `ordonnanz`-tagged NRPT rules,
  the recorded adapter and its address are reconciled without touching foreign adapters,
  firewall rules, routes or NRPT rules. Service lifecycle and error details go to the
  bounded, single-line, redacted file `C:\ProgramData\Ordonnanz\logs\helper-service.log`
  (never request payloads or profile secrets). The helper install command hashes
  `ordonnanz-helper.exe` into `helper-service-image.sha256` and reuses the running service
  when the path and image match, restarting it only when the binary changed. Packet-channel
  frames use an 8-byte magic/version/flags/length header and reject wrong-version, malformed,
  oversized or over-MTU packets before allocation; `ordonnanz-helper probe` uses the
  non-destructive `Ping` request so checking reachability never tears down an active tunnel.
- Baseline behavior and limits: the fail-closed guard is a dedicated persistent Windows
  Filtering Platform (WFP) sublayer with fixed ordonnanz filter keys: default outbound
  IPv4/IPv6 ALE connect blocks plus higher-weight permits for loopback, DHCP, traffic through
  the Wintun interface LUID, and explicit server/direct endpoint permits (address, protocol
  and port). Windows Firewall profile defaults are never changed; guard/permit updates are
  transactional and roll back on partial failure; at most 256 permits are kept with
  deduplication and direct permits can be revoked. The guard stays installed through route,
  DNS and permit teardown and is released only on clean disconnect after those are removed;
  crash state stays fail-closed until startup/repair reconciliation clears only ordonnanz
  keys/sublayer. Routes use split defaults (`0.0.0.0/1` + `128.0.0.0/1`, and `::/1` +
  `8000::/1` when IPv6 policy is `tunnel`; `block` installs the IPv6 blackhole and `nat64`
  is refused on Windows). When **Route private networks directly** is on (default), the WFP
  guard automatically permits built-in private IPv4/IPv6 ranges without adding OS bypass
  routes, so on-link LAN traffic is not dropped. Optional Windows-only **OS bypass prefixes**
  (off by default, up to 128 validated IPv4/IPv6 CIDRs) add physical routes and WFP bypass
  permits for other destinations; bypassed traffic is not captured or shown and large lists
  slow route changes. NRPT points `.` at
  the daemon loopback resolver bound on `127.0.0.1:53` without rewriting interface DNS or
  foreign NRPT rules; the daemon resolver performs route-aware split DNS for direct vs
  proxied names. `strict_route` defaults on and installs WFP blocks for non-permitted
  outbound UDP/TCP port 53 and 853; turning it off is explicit and DoH on 443 is not covered.
  Direct flows bind the physical source address and interface index
  (`IP_UNICAST_IF`/`IPV6_UNICAST_IF`) and receive a permit route; weak-host and Mobile
  Hotspot/ICS conflicts are logged as bounded warnings. The
  loopback resolver uses route-aware split DNS: proxied names resolve through the remote
  resolver inside the tunnel, while direct-routed names use the system resolver captured
  before tunnel changes or a chosen local UDP resolver via helper `AllowDirect` permits and
  the same physical-interface binding. Probe
  results gate active status strictly, and any bring-up or probe failure tears the session
  down. `ordonnanz-helper repair` clears stale helper session state after a daemon crash
  (the crashed state stays fail-closed until repair or the next session). The final WFP
  provider guard, strict DNS, split-default routes, network-change reconciliation and
  native-VPN integration are tracked by `WIN-03`..`WIN-09`; Windows per-user system proxy is
  implemented and VM-verified under `WIN-07`.
- Verified on a real Windows 11 ARM64 build 26200 administrator VM using an ARM64
  static-CRT helper/daemon and the official signed Wintun 0.14.1 ARM64 DLL (Authenticode
  status Valid): one-time elevated install registered the automatic LocalSystem
  `ordonnanz-helper` service with SCM restart recovery and the owner-SID pipe DACL. The
  desktop installation directory ships all five core executables (`ordonnanz.exe`,
  `ordonnanzd.exe`, `ordonnanz-helper.exe`, `ordonnanz-server.exe` and
  `ordonnanz-mcp.exe`) beside `ordonnanz-desktop.exe` and the signed `wintun.dll`; **Core →
  Install & PATH** discovers them and reports the bundled core ready to install. Repeated
  install/stop/start/uninstall calls stayed idempotent, service probes reconnected without
  reinstalling, and a wrong-owner client was rejected with `PermissionDenied`. The Windows
  TUN integration test (`cargo xwin test --no-run --target aarch64-pc-windows-msvc
  -p ordonnanz-daemon --test windows_helper`, then run with `ORDONNANZ_DAEMON_BIN`,
  `ORDONNANZ_HELPER_BIN` and `ORDONNANZ_WINTUN_DLL`) passed both cases: failed probes never
  report active and restore host state; a live session carries a proxy echo, resolves a
  captured DNS name through NRPT, records direct and rejected attempts with truthful ledger
  fields/counts/bytes (rejected flows stay zero-byte), blocks IPv6 via the blackhole, leaves
  the expected routes/rules/adapter while active, restores the exact firewall profile actions
  and removes all owned routes/NRPT/rules/adapter on normal disconnect, and after a simulated
  daemon crash keeps the firewall/NRPT/tun guard in place until `ordonnanz-helper repair`
  restores the baseline. Uninstall removed the service and local pipes cleanly; the helper
  service was then reinstalled on the VM for local review after verification.

#### Reading Windows TUN test failures

The `windows_helper` integration test checks each flow by its exact destination
address and port. The expected result depends on the routing decision.

- **Proxy and Block** each have eight seconds to appear in the closed flow list.
  On timeout, `matching active` counts open connections to the test destination.
  A nonzero count means the test saw a matching connection still open.
  `recent total` counts all recently closed flows, including unrelated traffic.
- **Direct** first checks that the local TCP handshake succeeds. It then waits
  up to ten seconds for a matching flow in either the active or closed list.
  A gateway can answer the test connection and keep it open. The test checks
  that traffic entered through TUN and took the direct route.

These timeout messages report the probe and counts without printing other
applications' connection records. The daemon also omits the destination from
the direct TCP timeout message.

## Signing manifest

`apps/ordonnanz-desktop/macos/signing-manifest.json` and `ExportOptions.plist` validate
locally with `plutil -lint` and `cargo test -p ordonnanz-desktop`; no secrets are stored.

## Prerequisites (provided by the release operator)

No signing credential, certificate common name, Team ID, Apple ID or personal name is stored
in this repository, committed to the board, written into docs, or required for contributor
checks. Each operator supplies their own gitignored environment variables at build time; use
an organization certificate where possible so a personal name is not embedded in distributed
artifacts.

- Contributor checks (any macOS machine, no Apple account): `cargo test -p ordonnanz-desktop`,
  Swift typecheck, `plutil -lint` on plists/entitlements and the local unsigned/ad-hoc app
  build with WidgetKit widget/control checks. These never require a Developer ID or
  provisioning profile.
- Signed system-extension activation is an environment-gated operator check because macOS
  requires a provisioning profile that authorizes
  `com.apple.developer.networking.networkextension` (`packet-tunnel-provider-systemextension`).
  Any operator may use their own Apple Development profile for local development, or an
  organization Developer ID for release; the project owner's personal Developer ID is never
  required.
- A Developer ID Application certificate in the login keychain referenced indirectly as
  `APPLE_SIGNING_IDENTITY`; do not paste the certificate common name (which often contains a
  personal name) into commands shown in docs, logs, issues, fixtures or verification output.
- `APPLE_TEAM_ID` with Network Extensions capability enabled for the app and extension IDs;
  the committed provider plist names the XPC endpoint as a child of the shared app group
  `group.org.ordonnanz.desktop`, which both signed targets declare through their profiles.
- A Developer ID provisioning profile for the host app's system-extension install
  entitlement (`com.apple.developer.system-extension.install`), the system extension
  entitlement `com.apple.developer.networking.networkextension`
  (packet-tunnel-provider-systemextension) and app group `group.org.ordonnanz.desktop`;
  profiles stay in the operator's local/keychain environment and are never committed.
- A notarytool keychain profile referenced by `NOTARYTOOL_PROFILE` (created locally with
  `xcrun notarytool store-credentials`; credentials never enter the repository or logs).
- Verification evidence records structured success/failure and bundle IDs only, never
  certificate common names, Team IDs, Apple IDs or other personal identifiers.

## Local setup script (own credentials, no committed identity)

Any contributor can build, verify and install the macOS app locally on their own machine
without Apple signing credentials or any owner identity:

```bash
cargo xtask macos-setup --check        # credential-free Rust/Swift/plist checks, no build/install
cargo xtask macos-setup                # build, ad-hoc sign, verify, back up and install locally
cargo xtask macos-setup --signed       # same, signing nested bundles with your own env credentials
cargo xtask macos-setup --install-dir ~/Applications
```

`--signed` reads `APPLE_SIGNING_IDENTITY` / `APPLE_TEAM_ID` (and optional
`APPLE_APP_PROVISIONING_PROFILE` / `APPLE_EXTENSION_PROVISIONING_PROFILE`) from the
operator's private environment only. The script never prints, stores or logs those values,
redacts them and the personal home path from captured command errors, keeps build output and
profiles gitignored, and uses an organization certificate where available so a personal name
is not embedded in distributed artifacts. No owner-specific certificate or name is required
for contributor checks or the unsigned local setup.

### Verify a local update on macOS

For a local handoff, run `bash ./update-installer.sh` beside the PKG. It verifies the
checksum when `SHA256SUMS.txt` lists the PKG, clears quarantine, and opens the PKG in
Installer. When an active TUN session supports Live Update and the macOS background
agent is running, it starts the handoff before Installer opens, promotes the installed
worker afterward, and reopens the new app while the connection stays up. Otherwise it
closes the old desktop and managed core, installs normally, and reopens the app;
closing the old app then ends the active connection, and reopening restores it when
**Reconnect automatically** is on. If a core stays running in the background or is
managed separately, the new app shows **Update app core** on **Connection** when it
differs from the bundled core. Use `--prepare-only` to verify and clear quarantine
without closing the app or opening Installer.

After installing, quit Ordonnanz and reopen it from the install directory you used.
A local rebuild can keep the same version number, so check the updated behavior in
the app. Open the bell in the header to find **System notifications**, then open
**Connection → Test** to find **Test URL & ping** and **DNS** to check for
**Remote DNS** and **Local DNS** choices. To verify macOS alert delivery, allow
Ordonnanz notifications in System Settings and check that macOS displays an alert
when the app reports a confirmed VPN reconnection.

For a local build with Vision UDP support, record the **Build** value in
**Diagnostics**, then run [the VLESS Vision UDP profile check](desktop.md#test-vless-vision-udp).
This profile check can run while disconnected, including on an ad-hoc local
build. Native macOS VPN mode requires the signed Network Extension.

The app and core restart separately. The macOS background agent can keep the
previous core running when you quit the app. If DNS says the running core does
not report resolver choices, save your work and disconnect when it is safe to do
so. Sign out of macOS, sign in again and open the updated app. This restarts the
per-user agent and app-managed core. If you run the core as a separate service,
update and restart it through its service manager instead.

On macOS, the installer and `macos-setup` keep one previous app as
`~/Library/Application Support/org.ordonnanz.desktop/Previous.noindex/ordonnanz.app.zip`.
Each successful archive replaces the older one. The ZIP stays outside Applications
so it cannot register another copy of the widget. To remove it, open
**Settings → Window and tray → Delete previous version** and confirm. This deletes
only the archive. To restore it, quit the app when it is safe to disconnect, extract
the ZIP and replace the app in Applications.

The macOS disk image update path uses a temporary rollback directory outside
Applications. During the swap, the old bundle ends in `.app.rollback`. Keeping
a second `.app` in a hidden folder can cause the wrong widget to run. With the
widget visible, run `python3 packaging/macos/check_widget.py` from the workspace
as the desktop user. Compare the displayed state and traffic with the app.

On Windows, the installer checks for obsolete session executables after a
successful install. It retains the current image, running images and files
whose names do not match their contents. An older image in use can remain
until a later upgrade. Locked `.old` files in the installer staging directory
can remain until Windows restarts. Let Setup manage these files.

Linux upgrades use native packages. The desktop leaves cached packages and
transaction history under the distribution's control. Neither Windows nor
Linux creates a persistent previous-app ZIP for Settings to delete.

## In-app signing helper (user's own credentials)

The local widget build checks all seven App Intent identifiers, including
`RefreshStatusIntent` and `BrowseGroupIntent`, before signing.
An ad-hoc bundle can verify metadata locally. Live gallery and Control Center
checks still require an installed app.

On the **Permissions → Native macOS VPN profile (TUN)** card, opening
**Sign with my Apple credentials…** explicitly starts the local identity and profile
lookup. A failed activation alone does not start that lookup. The dialog offers a native file picker for the
host app (`org.ordonnanz.desktop`) and Network Extension
(`org.ordonnanz.desktop.packet-tunnel`) profiles. The helper stages a copy of the installed app, embeds the profiles,
signs the widgets extension, Network Extension, daemon/desktop binaries and host app with
the committed entitlement templates, runs `codesign --verify --deep --strict`, then a
detached helper stops the old desktop/daemon, swaps in the verified bundle and reopens the
signed app. The staged bundle lives in the user's temp folder, so signing works even when
the Applications folder is read-only; only the final swap then asks for the standard macOS
administrator password/Touch ID prompt (never stored). Errors are redacted for the selected
identity, profile paths and home directory; credentials and paths are never stored or
printed. Apple issues provisioning profiles for the user's own developer account (Xcode or
the Apple developer portal) and they cannot be generated locally or with sudo; install them
by double-clicking and the helper detects them automatically. When profiles are missing the
helper dialog shows the exact two App IDs and capabilities, numbered creation/install steps,
and allowlisted buttons for the Apple Developer Identifiers page, Provisioning Profiles
page, Xcode, the local profiles folder, and refreshing auto-detection. Terminal users can run the installed
`ordonnanz-desktop --sign-self` with `APPLE_SIGNING_IDENTITY`,
`APPLE_APP_PROVISIONING_PROFILE` and `APPLE_EXTENSION_PROVISIONING_PROFILE` exported in
their own shell. The local unsigned helper cannot bypass Apple's signing requirement: the
user needs an Apple Development or Developer ID Application certificate plus provisioning
profiles whose App IDs carry the required Network Extension, System Extension install and
App Groups capabilities.

## Native runtime wiring

The desktop host also embeds and signs `Contents/MacOS/ordonnanz-helper` for the
privileged `utun` TUN modes. On first use (or from Permissions) it is installed once with
the standard macOS administrator prompt to
`/Library/PrivilegedHelperTools/org.ordonnanz.tun-helper` as the per-user LaunchDaemon
`org.ordonnanz.tun-helper.<uid>`; later launches reuse the resident helper without asking
again, with a prompt only when an app update changes the helper binary. The host merges
`Info.plist` for the Local Network usage description and starts `ordonnanzd serve
--helper-socket /var/run/ordonnanz/helper-<uid>.sock
--ne-mach-service group.org.ordonnanz.desktop.packet-tunnel`. The host build script compiles the Swift
lifecycle bridge (`TunnelManager.swift`, `SystemExtensionManager.swift`,
`NetworkExtensionBridge.swift`, `NetworkExtensionIPC.swift`) and builds the embedded
`OrdonnanzPacketTunnel.systemextension` (`PacketTunnelProvider.swift`,
`PacketTunnelXPC.swift`, `NetworkExtensionIPC.swift`, `main.swift`, Info.plist and
entitlements) under `Contents/Library/SystemExtensions/`. On a signed build the Permissions
page requests `OSSystemExtensionRequest` activation, waits for the user's single System
Settings approval, installs the selected `NETunnelProviderManager` profile and sets native mode.
Connect starts the provider, then the daemon's `POST /v1/ne/attach` opens the provider's
named XPC endpoint (`NEMachServiceName = group.org.ordonnanz.desktop.packet-tunnel`,
authenticated by the daemon's code-signing team and `Contents/MacOS/ordonnanzd` path).
Every XPC message carries one bounded IPC frame. For local unsigned development an explicit
`ORDONNANZ_NE_SOCKET=<path>` switches both host and daemon to the owner-only Unix socket
transport. After `Start`, the daemon resolves and pins the VLESS outbound server and returns
its IP in `Ack`; the provider excludes that IP before installing the default route, so the
daemon transport cannot loop through the tunnel. `Stop`, disconnect or control API `down`
closes the session. Native mode skips OS system-proxy and mixed-proxy startup; unsigned or
unapproved builds report the missing signed entitlement/provisioning profile explicitly.

## Linux distribution packaging and services

The Linux distribution contract is `spec/adr/0023-linux-distribution-integration.md`
(UI-56..UI-65). Packages ship the unprivileged daemon (systemd user service on systemd
distributions; OpenRC service under the `ordonnanz` user on Alpine) and the privileged
`ordonnanz-helper` running as the dedicated `ordonnanz-helper` user with only
`CAP_NET_ADMIN`/`CAP_NET_RAW`. The helper socket is `/run/ordonnanz/helper.sock` inside a
helper-owned `0755` directory, socket mode `0666`, with per-peer `SO_PEERCRED` plus polkit
(`pkcheck` from fixed absolute candidates) authorization. The shipped polkit action
annotates `org.freedesktop.policykit.owner` with `unix-user:ordonnanz-helper` so the
dedicated non-root helper user can check authorization for the daemon peer's identity;
OpenRC packages apply equivalent file capabilities to the helper binary or document the
explicit root fallback. The first successful approval is remembered per UID under
`/var/lib/ordonnanz-helper/authorized-uids` (helper-owned directory `0700`, file `0600`),
so disconnects, reconnects and desktop restarts do not ask for the polkit password again;
removing that file and restarting the helper revokes remembered approvals. Package
scripts create the service users/groups and directories, split systemd versus OpenRC files,
and install only the matching init system's units; Alpine ships CLI/daemon/helper/server/MCP
without the desktop GUI. The daemon's control socket stays owner-only; helper IPC never
carries profile credentials.

### Linux desktop bundles and launcher

`apps/ordonnanz-desktop/tauri.conf.json` includes `deb`, `rpm` and `appimage` targets
alongside the existing macOS `app`/`dmg` targets. All Linux bundles use
`apps/ordonnanz-desktop/linux/ordonnanz.desktop.hbs`, which creates a Network
category `.desktop` launcher with `MimeType=x-scheme-handler/ordonnanz;` so validated
`ordonnanz://` deep links open the app; `linux/ordonnanz.desktop` is the matching static
entry for repo-native distro packages. The DEB and RPM packages bundle the
core CLI/daemon/server/MCP/helper binaries, systemd units and polkit policy under the same
`ordonnanz` package. They require routing tools, nftables, polkit and WebKit/GTK runtime dependencies and
run the core maintainer scripts to create service users and profile/state directories. The
Tauri build command builds those core artifacts first, so installing the desktop package
installs or upgrades the daemon it spawns. The extracted test bundle in
`target/ubuntu-vm-packages/desktop-extract/` also carries the daemon next to the desktop
host. Packages install no autostart entry by default. All existing icons are reused for
hicolor sizes.

The AppImage is a portable review candidate alongside those distro packages. It embeds
the same core binaries, helper, systemd units and polkit policy paths plus
`linux/org.ordonnanz.desktop.metainfo.xml` for AppStream, and its SquashFS payload is
checked during candidate staging. It does not run maintainer scripts or install system
services, so the distro DEB/RPM packages remain the supported primary channel for the
privileged helper and package-manager updates. The candidate workflow smoke-tests the
AppImage with `APPIMAGE_EXTRACT_AND_RUN=1` and the headless `--smoke` start.

Alpine desktop GUI is not packaged (UI-63); its package ships the
CLI/daemon/helper/server/MCP only. Linux bundle build verification in a container is
tracked by UI-64/UI-65 and must be reported blocked when container/tooling is unavailable.

## Pipeline

1. Build the React UI (`npm --prefix ui/desktop run build`) and Tauri app/extension with
   hardened runtime enabled (or use `cargo xtask macos-setup`); the host app build links the
   Swift lifecycle bridge and the system-extension target embeds
   `OrdonnanzPacketTunnel.systemextension` with `PacketTunnelProvider.swift`,
   `PacketTunnelXPC.swift`, `NetworkExtensionIPC.swift`, `main.swift`, `Info.plist` and
   `PacketTunnelProvider.entitlements`.
   For an unsigned local install, build the production bundle with
   `cargo tauri build --bundles app --no-sign` and copy its `Contents/MacOS/ordonnanz-desktop`;
   never copy a bare `cargo build --release` binary into the app, because it lacks Tauri's
   production custom-protocol feature, keeps the `http://localhost:4180` dev URL and opens a
   white window.
2. Codesign nested binaries/extension then the app with `codesign --force --options runtime
   --timestamp --entitlements ... --sign "$APPLE_SIGNING_IDENTITY"`.
3. Verify with `codesign --verify --deep --strict --verbose=2` and
   `spctl --assess --type execute --verbose=4`.
4. Export using `xcodebuild -exportArchive ... -exportOptionsPlist ExportOptions.plist` or
   `ditto`/productbuild for DMG/PKG.
5. Submit with `xcrun notarytool submit <artifact> --keychain-profile "$NOTARYTOOL_PROFILE"
   --wait`, then `xcrun stapler staple <artifact>` and validate with `xcrun stapler validate`.
6. On a test Mac approve the system extension in System Settings > General > Login Items &
   Extensions > Extensions > Network Extensions (macOS 15+; on macOS 12-14 see Privacy &
   Security > Security, or `systemextensionsctl developer on` for development), then run the
   signed live smoke.

## macOS 26+ icon appearance

macOS 26 and later places transparent legacy `.icns` artwork that does not fill Apple's
rounded-square icon shape onto a light gray plate. `examples/ordonnanz-workspace-icon.png` is
the rounded-square workspace artwork (the golden bird on its system-shaped plate) and is the
source for `apps/ordonnanz-desktop/icons/` via `cargo tauri icon`; the bundled `icon.icns`
therefore fills the standard shape, renders as the workspace icon in Dock/Finder, and keeps
strict `codesign --verify` valid with no FinderInfo custom-icon data.

## Honest limitation

This environment has no Developer ID certificate, Network Extension provisioning profile or
notarization credentials, so signing, notarization, stapling and the live signed extension
smoke were not executed. The plist template and manifest validate locally
(`plutil -lint` and desktop tests); the unsigned skeleton and IPC packet session are tested.
The system-extension bundle, SYSX plist, entitlements, Swift lifecycle/XPC sources and
Rust/Swift framed IPC are compiled and checked locally, but live signed activation,
system-extension approval and packet exchange over the signed XPC endpoint are not
executed here. The provider claims the IPv6 default route; direct IPv6 TCP and UDP
terminate through the shared flow loop, while unsupported IPv6 fragments and extension
headers fail closed. IPv4/IPv6 fragmentation and multi-queue batching remain open; IPv4 DNS
queries are intercepted through the DNS pipeline and VLESS UDP upstream.

## Linux first-install feed

Configure a trusted HTTPS base URL in `ORDONNANZ_UPDATE_FEED` and an
independently verified 32-byte Ed25519 public key in hexadecimal in
`ORDONNANZ_UPDATE_PUBLIC_KEY`. No default remote is enabled. Run
`python3 packaging/linux/install.py` with OpenSSL 3 available.

The bootstrapper appends `/<format>/stable/linux-<arch>.json` to the base,
for example `/deb/stable/linux-aarch64.json` or
`/rpm/stable/linux-x86_64.json`. Each format has its own manifest. Use
the desktop schema 2 signing payload, a numeric three-part stable version,
target `linux-<arch>` and a direct HTTPS artifact URL ending in the package
extension. Redirects and query strings are rejected. Keep manifests within
32 KiB and packages within 1 GiB. The assistant checks the manifest signature
before downloading the package, then verifies SHA-256, architecture and
desktop, daemon and helper paths before requesting approval.
