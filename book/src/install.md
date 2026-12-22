# Install

Already have a desktop build? Go to [Your first desktop session](first-session.md).
A packaging definition describes how a build is made. Check that a release exists
for your operating system and CPU before looking for an installer. Obtain it from
an authorized distributor and follow the [signature verification instructions](release.md#signing).

## Complete desktop installers

Disconnect first and quit the desktop before a manual installation. Each package
includes the desktop, command line, daemon, network helper, server and MCP tools.
Only the network helper needs elevated privileges. Installation leaves the server
off and does not connect a VPN. Open the desktop as your usual user and import a
profile when you are ready.

| System | Installation | What to expect |
| --- | --- | --- |
| Windows | Run the setup EXE for your processor and approve the administrator prompt. | The installer registers the helper service, installs the tunnel library and adds the CLI to PATH. Open a new terminal to use it. |
| Debian or Ubuntu with systemd | Run `sudo apt install ./package.deb` in the download directory. | The package manager installs dependencies and enables the network helper. |
| Fedora with systemd | Run `sudo dnf install ./package.rpm` in the download directory. | The package manager installs dependencies and enables the network helper. |
| macOS | Open the PKG and approve Installer's administrator prompt. | The app goes in Applications. A local administrator signed in at the console gets a per-user tunnel helper. Other users authorize it on first use. |

Replace the example package name with the downloaded filename. On Linux, check
`systemctl status ordonnanz-helper.service` if TUN is unavailable. The helper
requires `/dev/net/tun` and the first connection can prompt for authorization
through polkit. On macOS, native VPN mode still requires system extension and VPN
approval. After an upgrade, restart the computer once disconnected to load the
new helper if the previous one was running.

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
