# Install

Already have a desktop build? Go to [Your first desktop session](first-session.md).
A packaging definition describes how a build is made. Check that a release exists
for your operating system and CPU before looking for an installer. Obtain it from
an authorized distributor and follow the [signature verification instructions](release.md#signing).

## Complete desktop installers

For an existing installation with an active session, use [Live Update](desktop-distribution.md#live-update).
On macOS and Linux, disconnect and quit before manual installation. Each package
includes the desktop, command line, daemon, network helper, server and MCP tools.
Only the network helper needs elevated privileges. Installation leaves the server
off and does not connect a VPN. Open the desktop as your usual user and import a
profile when you are ready.

| System | Installation | What to expect |
| --- | --- | --- |
| Windows | Run the setup EXE for your processor and approve the administrator prompt. | Choose whether to add a desktop shortcut for all users. Setup waits for the helper to start. The installer registers the helper service, installs the tunnel library and adds the CLI to PATH. Open a new terminal to use it. |
| Debian or Ubuntu with systemd | Run `sudo apt install ./package.deb` in the download directory. | The package manager installs dependencies and enables the network helper. |
| Fedora with systemd | Run `sudo dnf install ./package.rpm` in the download directory. | The package manager installs dependencies and enables the network helper. |
| macOS | Open the PKG, review the **Prepare your Mac** introduction and approve Installer's administrator prompt. Follow **Ready for a profile** to open the app. | The app goes in Applications. A local administrator signed in at the console gets a per-user tunnel helper. Other users authorize it on first use. |

Replace the example package name with the downloaded filename. On Linux, check
`systemctl status ordonnanz-helper.service` if TUN is unavailable. The helper
requires `/dev/net/tun` and the first connection can prompt for authorization
through polkit. On macOS, native VPN mode still requires system extension and VPN
approval. After an upgrade, restart the computer once disconnected to load the
new helper if the previous one was running.

For an active desktop TUN, use **Install and restart** in the app. It checks a
temporary worker before installing and keeps existing connections on their original
worker. See [Live Update](desktop-distribution.md#live-update) for supported packages,
first-time setup and [same-version development builds](desktop-distribution.md#live-updates-during-development).
In interactive Windows setup, save your edits first. Setup closes an idle desktop
and core and opens the app again after installation.

Live Update is automatic for supported active tunnels. The new core takes
new connections after a health check. Existing connections stay on their
original core until they close. The old transport process then exits.
A long-lived connection can keep it running.

**Tunnel session** holds the adapter, DNS, routes and connection state.
It and the network helper stay running across an update. A session started
before this feature was installed may still show an old daemon image until
its next normal restart. If Windows setup finds a VPN that is still connecting,
it gives the attempt a few seconds to finish. If it is still connecting,
setup cancels the attempt, installs the update, opens ordonnanz and retries
the same profile. If the last connection attempt failed, setup asks the core to finish
cleaning up before it replaces files and retries that profile. The VPN is unavailable until
the new attempt connects.

See [local desktop upgrade verification](release.md#local-desktop-upgrade-verification)
for the checks performed on macOS and Windows ARM64.

On Windows, start the first setup from the account that will use the desktop
and approve the administrator prompt. Setup needs that account to assign
access to the network helper. An upgrade keeps the existing helper owner,
including when Windows runs the upgrade as `SYSTEM`. Setup stops before
replacing files if it cannot identify a desktop user.

## Install on macOS

1. Open **About This Mac**. Choose the Apple silicon PKG for an Apple chip
   or the Intel PKG for an Intel processor.
2. In the download folder, run the commands below with the downloaded filename.
   Compare the SHA-256 digest with the published value and check that macOS
   reports a trusted installer signature. Also follow the
   [release signature verification instructions](release.md#signing).
3. Open the PKG and read **Prepare your Mac**. Approve the administrator
   prompt to set up the network helper. Open **Ordonnanz** from
   **Applications**, then follow [the first-session guide](first-session.md).
   Native VPN mode also needs the macOS permission prompts shown by the app.

```bash
shasum -a 256 ./package.pkg
pkgutil --check-signature ./package.pkg
```

If verification fails or macOS cannot verify a downloaded release, stop
before opening the installer. See
[Apple's guidance for downloaded software](https://support.apple.com/en-us/102445).
For a trusted unsigned build you prepared locally, use the separate
[local setup procedure](desktop-distribution.md#local-setup-script-own-credentials-no-committed-identity).

## Linux package formats

Choose a package that explicitly lists your distribution family and processor.
Run `uname -m` to check the processor. A listed format describes the packaging
available in the project. Check the release assets for actual downloads.

| Distribution | Package | Typical install command |
| --- | --- | --- |
| Debian and Ubuntu | DEB | `sudo apt install ./package.deb` |
| Fedora and RHEL-family | RPM for the matching distribution | `sudo dnf install ./package.rpm` |
| openSUSE | RPM for openSUSE | `sudo zypper install ./package.rpm` |
| Arch Linux | pacman package | `sudo pacman -U ./package.pkg.tar.zst` |
| Alpine Linux | Alpine APK with OpenRC services and core tools | `sudo apk add ./package.apk` after configuring the trusted package signing key |
| NixOS | Source flake | See [packaging definitions](#packaging). |
| OpenWrt | Router feed package | See [OpenWrt packaging](#alpine-linux). |

A static archive is available as a build format for manual core installation.
On Alpine, NixOS and OpenWrt, follow the corresponding packaging guide for the
available components and service setup.

## From source

{{#include media/build.html}}

You need Git, rustup and read access to the Ordonnanz repository. Run these commands in a new location. The pinned Rust toolchain is
selected by `rust-toolchain.toml`.

```bash
git clone --recurse-submodules https://github.com/ordonnanzdev/ordonnanz.git
cd ordonnanz
cargo xtask build --locked -p ordonnanz-cli
```

After pulling workspace changes, run `git submodule update --init --recursive`
to check out the matching documentation, website and editor revisions.

The minimum supported Rust version is 1.87. The workspace pins 1.98.0 with
`rustfmt` and `clippy`. The lockfile fixes dependency versions. Reproducible build
verification is a separate [release check](release.md#reproducible-builds).

| What you want | Build or open | How to check |
| --- | --- | --- |
| Validate a profile | The CLI command above | [Quick start](quick-start.md) |
| Desktop app | [Desktop prerequisites](desktop.md#build-prerequisites) and [development steps](desktop.md#development) | [First session](first-session.md) |
| Management service | `cargo xtask build --locked -p ordonnanz-server` | [Operator checklist](operator-checklist.md) |
| Mobile app | [Mobile bindings](mobile.md) | Verify the tunnel on the intended device. |

Debug binaries are under `target/debug` unless you configured another target
directory. Cargo does not install them on PATH. You can use the full executable
path or run commands through Cargo as in the quick start.

## Verification

```bash
cargo xtask check
```

This runs formatting, clippy with warnings denied, the test suite, generated-artifact drift,
the dependency-direction rules and — when `cargo-deny` is installed — the licence and
advisory check. Use `--strict` to make a missing `cargo-deny` a failure, as CI does.

Build-producing xtask commands (`check`, `build`, `test`, `bindings`, `package`,
`reproducible`, `macos-setup`) enforce a build-artifact budget after they finish. When the
combined size of `target/`, UI `dist/` bundles, native/Android build trees and `.DS_Store`
files exceeds `ORDONNANZ_CLEAN_BUDGET_MB` (default 10240 MiB), the guard trims rebuildable
incremental caches first, then debug artifacts, then release artifacts, and only then any
remaining regenerable outputs, keeping compiled caches whenever the budget allows; source,
`.git`, `.local`, `.opencode`, `node_modules` and the read-only reference tree are kept. `cargo xtask build [args...]` and
`cargo xtask test [args...]` wrap the matching Cargo command with the same guard. Preview
with `cargo xtask clean --dry-run`, remove immediately with `cargo xtask clean`, or only
remove above a custom threshold with `cargo xtask clean --if-over-mb <N>`.

Optional developer tools:

```bash
cargo install cargo-deny cargo-nextest --locked
```

## Packaging

Packaging definitions live under `packaging/`: Debian (`packaging/debian/`), RPM
(`packaging/rpm/ordonnanz.spec`), Alpine/OpenWrt apk (`packaging/apk/APKBUILD`), Arch
(`packaging/arch/PKGBUILD`), Nix (`packaging/nix/flake.nix`) and static archives
(`packaging/static/README.md`), with shared systemd/OpenRC units and the polkit policy.
`packaging/artifacts.json` is the artifact metadata source of truth: common files (polkit
policy), `systemd_files` (user daemon and system helper units) and `openrc_files` (Alpine
daemon/helper scripts) are split so Debian/RPM/Arch/Nix install systemd files only and
Alpine installs OpenRC files only; generic static archives include both. Package
definitions declare runtime dependencies (`iproute2`, `nftables`, recommended/optional
polkit and openresolv where available), create the `ordonnanz` and
`ordonnanz-helper` users and state directories (including the mode-0700
`/var/lib/ordonnanz-helper` directory used to remember the first polkit approval) in
maintainer scripts and clean data/users on purge/removal where documented. `tests/e2e/distro-matrix.sh` runs Debian/Ubuntu,
Fedora/openSUSE and Arch package build/install/verify/remove checks in containers;
`tests/e2e/alpine.sh` covers Alpine abuild/apk; both exit 77 when Docker is unavailable.
The Linux distribution integration contract, privilege model and compatibility matrix are in
`spec/adr/0023-linux-distribution-integration.md` (UI-56..UI-65).

Debian, RPM and Arch upgrade hooks leave the running helper in place while replacing its
binary on disk. A later service start loads the installed binary. An upgrade from a legacy
RPM can still restart the helper because RPM also runs the previously installed package's
removal hook. Verify the running release before attempting a connected upgrade.

```bash
cargo xtask package --check                 # validate definitions and metadata
cargo build --locked -p ordonnanz-cli -p ordonnanz-daemon -p ordonnanz-helper \
  -p ordonnanz-server -p ordonnanz-mcp
cargo xtask package --format all --profile release --output target/packages
```

`--format all` builds the Debian package and deterministic static `tar.gz` (fixed
tar/gzip metadata) plus SHA-256 metadata descriptors. `tests/e2e/packaging.sh` runs inside
the Linux container: it installs the `.deb` with `dpkg -i`, checks binaries, units,
OpenRC scripts, polkit and created service users, removes it with `dpkg -r`, extracts and
removes the static archive, and checks two static builds match byte-for-byte.

### Alpine Linux

`packaging/apk/APKBUILD` is a native Alpine/musl package (x86_64 and aarch64) built with
`abuild`: it declares `iproute2`, `nftables`, `openresolv`, `ca-certificates`,
`libcap-setcap` and `openrc`, installs the five CLI/daemon/helper/server/MCP binaries and
OpenRC service scripts (no systemd units and no desktop GUI), and uses bundled
`pre-install`/`post-install`/`pre-deinstall` scripts to create the `ordonnanz` and
`ordonnanz-helper` system users and directories and to apply
`cap_net_admin,cap_net_raw+ep` to the helper. `polkit-common` is optional for the polkit
prompt; without it only a same-user/root helper is accepted. The build supports vendored
crates (`vendor/` offline) or fetching crates through Alpine's `cargo`. Run
`tests/e2e/alpine.sh` to build/install/verify/remove the apk in an Alpine container; it
requires a reachable Docker daemon and exits 77 (blocked) when Docker is unavailable.
Normal package removal keeps `/etc/ordonnanz` and `/var/lib/ordonnanz` (purge manually if
desired); the pre-deinstall script stops and disables the OpenRC services.

OpenWrt 25.12+ uses the `packaging/openwrt/` feed package (`Makefile`, procd
`ordonnanz.init`, netifd `ordonnanz.sh` proto handler and UCI config). Builds are
musl-only; `cargo check -p ordonnanz-platform --target x86_64-unknown-linux-musl` and
`--target aarch64-unknown-linux-musl` verify the platform crate cross-compiles, and
`tests/e2e/openwrt.sh` verifies the netifd/procd contract.

## Linux first-install assistant

From a trusted source checkout on Linux with Python 3.10 or later, run
`python3 packaging/linux/install.py --detect`. This offline check shows the CPU,
package type and package manager without downloading or installing anything.

The assistant selects DEB for Debian and Ubuntu, RPM with DNF for Fedora and
RHEL, or RPM with Zypper for openSUSE. It also checks distribution ancestry.
Only x86_64 and ARM64 are supported. Detection alone does not establish that
a package is available or its dependencies can be installed.

Remote installation needs a configured [signed feed](desktop-distribution.md#linux-first-install-feed).
Until your distributor provides the feed and an independently trusted key,
use the local package instructions above. Run the assistant as your usual
user. After verification you can approve or decline installation. Only the
package manager requests administrator access. Use Live Update for upgrades.
