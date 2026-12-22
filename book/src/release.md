# Release process

## Versioning

One workspace version, inherited by every crate (`version.workspace = true`). Semantic
versioning, because operators reason about compatibility; the configuration schema carries
its own `config_version` independent of the crate version. `Cargo.lock` is committed and CI
builds with `--locked`.

## Tag convention

`vMAJOR.MINOR.PATCH`, created from a commit where `cargo xtask check --strict` is green and
`cargo xtask release --dry-run` reports every artifact consistent. The tag message is the
CHANGELOG section for that version.

## Documentation website

The documentation is published at [ordonnanzdev.github.io](https://ordonnanzdev.github.io/).
Run **Deploy documentation** in the [website repository](https://github.com/ordonnanzdev/ordonnanzdev.github.io)
with the reviewed workspace commit. The workflow verifies the website revision
pinned by that commit before deploying.

## Desktop release candidates

Use **Actions → Desktop release candidates → Run workflow** on `main` to test
the pipeline without creating a tag. An existing annotated `vMAJOR.MINOR.PATCH`
tag also starts the workflow when pushed, except for the first release as
described below. A push to `main` does not start candidate builds. The tag must
point to a commit on the history of `main`. Its version must match the workspace
and its message must contain exactly the corresponding dated changelog section,
including the `## [MAJOR.MINOR.PATCH] - YYYY-MM-DD` heading. Keep the notes under
Unreleased until a release has been approved.

Run **Actions → Prepare build prerequisites → Run workflow** on `main` before a
candidate build when the caches may be cold. That workflow also runs weekly and
when dependency, toolchain or packaging inputs change on `main`. It prepares and
caches the pinned Tauri CLI, npm dependencies and Rust build artifacts for
the desktop runners; candidate build jobs restore those caches
and install a missing tool only as a fallback. The verify job builds the
platform-independent desktop frontend once and shares it with every build job.
macOS builds use the supported Apple Silicon `macos-15` runner for both
architectures: Apple Silicon is native and Intel is cross-compiled with the
`x86_64-apple-darwin` Rust target. Automated macOS candidate jobs are
temporarily disabled while macOS packages are prepared locally; the desktop
candidate matrix currently builds Linux and Windows only. Restore the macOS
group and matrix entries when hosted macOS runners are available again.

Before enabling the workflow, configure the workspace repository as follows.

1. Give the workflow read access to the workspace repository through its scoped
   GitHub Actions token. Keep credentials out of the repository and release files.
2. Protect `main` and the `v*` tag namespace. Configure the
   `desktop-candidates` environment with required reviewers and restrict it to
   the approved branch and tags. Review the exact revision and workflow before
   approving builds. A workflow environment name alone does not enforce review.
3. Enable hosted Windows, macOS and Ubuntu runners for x64 and ARM64. The
   Windows build needs access to the pinned tunnel library and the web runtime.
   The tunnel library must pass the digest check before the desktop build.

The jobs keep prerequisites, builds and executable packages separate. The
`source` job validates the ref, component versions and requested platform group,
and runs the release automation tests. The `verify` job installs the pinned
check tools, tests the installer scripts, desktop and panel, and runs the strict
workspace, packaging and conformance checks. The native `build` jobs then
restore the prepared prerequisite caches, build the UI, core programs and
desktop host, and package each platform. The native jobs build the targets in
order, and each inspects its packages and runs the release dry run against the
populated build tree before uploading. The `assemble` job verifies every package
in the requested group and emits the final candidate artifact.

| Host | x64 and ARM64 output per architecture |
| --- | --- |
| Windows | Dedicated Live Update NSIS setup EXE, requires an installed web runtime |
| macOS (temporarily built locally) | PKG with locally signed app, cross-compiled Intel on Apple Silicon |
| Ubuntu | DEB, RPM and portable AppImage |

The Windows job tests replacement and rollback with synthetic files, builds
`packaging/windows/installer.nsi` and checks for the embedded live swap script.
Before approving a signed release, perform a connected upgrade with a real TUN on
each target. Keep a TCP stream and UDP association open, verify DNS and new traffic
on both workers, and check cancellation and failed promotion. A loopback worker
test alone cannot verify the native installer or tunnel.

Download the final `ordonnanz-v<version>-<commit>-unsigned` Actions artifact
within seven days. It appears only after all jobs pass. With macOS temporarily
disabled it contains eight installers, `manifest.json` with the source commit,
sizes and digests, and `SHA256SUMS`. Run `sha256sum --check SHA256SUMS` from the
extracted directory on Linux. A missing file, an unexpected file or a changed
digest stops assembly.
Individual job artifacts are intermediate results.

These unsigned files are for verification only. Public repository artifacts can
be downloaded by other users. Approve a build only for material cleared for public access. The workflow has read-only repository
access. It does not create tags, drafts or releases. A successful build still
requires native install, upgrade and rollback testing, independent reproducibility
checks, security review and the release checklist. Apply platform signing and
notarization where required, then regenerate digests and sign the final bytes
before preparing a separately approved draft.

## Native Linux distribution candidates

Run **Native Linux release candidates** from the same commit as the desktop workflow.
This protected GitHub Actions workflow builds the command-line tools, daemon, server,
and network helper in the target distribution, then installs and removes the package
inside that distribution. The dedicated desktop DEB, RPM and AppImage remain in the desktop
workflow.

| Distribution used for the build | Output | Architectures |
| --- | --- | --- |
| Debian 12 and Ubuntu 24.04 | DEB, built per distribution | x86_64, ARM64 |
| Fedora 43 and Rocky Linux 9 | RPM, built per distribution | x86_64, ARM64 |
| openSUSE Leap 16 and Tumbleweed | RPM, built per distribution | x86_64, ARM64 |
| Arch Linux | pacman package | x86_64 |
| Alpine 3.23 | APK for Alpine Linux and OpenRC | x86_64, ARM64 |

Use the combined `ordonnanz-v<version>-<commit>-native-linux-unsigned` artifact for
review. It contains one package per matrix target plus the manifest and SHA-256 sums.
Verify that both workflow manifests reference the same commit. Apply the authorized
release signing process before staging installers for publication. The Alpine candidate
uses a disposable package key for installation checks. A public Alpine package requires
the authorized packaging signature.

NixOS uses the flake definition. OpenWrt uses a separate SDK and architecture-specific
package feed. The hosted workflow checks OpenWrt integration scripts. Downloadable Nix
closures and OpenWrt router packages require their own builds. The Alpine APK is a Linux
package. The release workflow has no Android installer job.

## First release v0.1.0

Run both candidate workflows manually against the same reviewed revision before
creating the tag. Publish the approved packages for manual download from GitHub
Releases with SHA-256 checksums. This release has no publisher signature and
includes no auto-update manifests. The desktop updater continues to require
signed update manifests. Record the installer verification results and any
platform limitations in the release notes.

## Local desktop upgrade verification

On 2026-12-22, fresh ARM64 builds of version `0.1.0` were installed over
existing desktop installations. The version number stayed the same.

| System | Verified after installation | Verification still pending |
| --- | --- | --- |
| macOS on Apple silicon | The installed app passed strict code-signature verification. The desktop and daemon started, and the previously active VPN profile reconnected. The helper file matched the package. | Restart of the privileged helper service. |
| Windows 11 ARM64 in Parallels | The installed files matched the inspected setup package. The Wintun Authenticode signature was valid, the helper service was running, and the desktop window and daemon started. A subsequent upgrade run as `SYSTEM` kept the helper assigned to the desktop user, and the previously active VPN profile reconnected. | — |

`npm --prefix ui/desktop test` passed all 265 tests.
`ordonnanz-desktop --smoke` passed on both installed builds. This headless
check verifies basic startup. The desktop launch and VPN checks above were
performed separately.

The macOS app was ad-hoc signed for local installation. Public release
qualification still requires platform signing, notarization where applicable,
and install, upgrade and rollback coverage on the target platforms.

## Before a release

{{#include media/release.html}}

```bash
cargo xtask check --strict
cargo xtask release --dry-run
```

The dry run verifies the generated artifacts and the layering rules, scans `target/release`
for reference-oracle binary names or markers when that directory exists, and reports the
signing tooling, reproducible-profile and upgrade-path status. The storage upgrade test opens
a v1 database, applies the full migration chain preserving legacy rows, rolls back to v1, and
upgrades again; backing up before a migration remains required because down migrations drop
new columns. `cargo xtask conformance` validates the pinned oracle manifest in
`tests/conformance/oracles.json` and reports which CI oracle variables are configured; no
oracle binary is ever downloaded or shipped.

## Reproducible builds

`cargo xtask reproducible [--target <triple>] [--source-date-epoch <seconds>]` builds all
five release binaries twice into isolated target directories
(`target/reproducibility/a` and `target/reproducibility/b`) and compares their SHA-256
manifests. The command pins the release profile (`codegen-units = 1`, no LTO, debug info or
incremental state), sets `SOURCE_DATE_EPOCH` (default `0`), removes compiler wrappers,
and remaps workspace, Cargo home, Rust sysroot and target paths via
`--remap-path-prefix`, so differing host/container paths cannot change the bytes. It writes
`target/reproducibility/report.json` and fails if any size or hash differs. Signing
(`O-06`), reproducible verification (`O-07`), the upgrade path (`O-08`) and packaging
(`X-07`) are in place: `cargo xtask package --check` validates the distribution
definitions and `cargo xtask package --format all --profile release` writes the Debian
package, deterministic static archive and artifact metadata under `target/packages`; a
real release still requires the full release checklist (`O-10`).

## Signing

Release artifacts are signed with Ed25519 over their SHA-256 digest and ship a
`<artifact>.sig.json` envelope (`scheme: ed25519-sha256-v1`, artifact name, digest, public
key and signature hex). Generate a seed once with `cargo xtask sign-keygen --output
signing.key` (the file is written `0600`; keep it out of the repository), sign each artifact
with `cargo xtask sign target/release/ordonnanzd --key-file signing.key`, and verify with the
caller-pinned public key: `cargo xtask verify-signature <artifact> --signature
<artifact>.sig.json --public-key <hex>`. Verification refuses a wrong scheme or artifact
name, a mismatched public key, a digest mismatch or a bad signature; the signing tests cover
the round trip, tampering and key mismatch.

Generate desktop update metadata from an approved checkout after producing the final
signed and, where required, notarized package. `sign-update` uses that checkout's workspace
version and the same authorized Ed25519 key. For example, with release files and the key
already staged by the operator:

```bash
cargo xtask sign-update PACKAGE --key-file SIGNING_KEY --channel stable \
  --target macos-aarch64 --url https://updates.example/packages/PACKAGE \
  --notes-file RELEASE_NOTES > macos-aarch64.json
```

The command writes only JSON to standard output. Place the manifest under the channel and
target path described in [desktop distribution](desktop-distribution.md) when publishing to
the approved audience. The artifact URL should identify one immutable versioned package.

For the public Stable channel, set the repository build variable
`ORDONNANZ_UPDATE_PUBLIC_KEY` to the authorized public key before building the
installer. Leave `ORDONNANZ_UPDATE_FEED` empty so the app reads the signed
manifests published under `https://ordonnanzdev.github.io/download/stable/<target>.json`.
After platform signing and notarization, use `sign-update` with the final installer
and its versioned GitHub download URL. Attach the manifest as
`ordonnanz-update-<target>.json` beside its installer. Verify both assets in
the draft before publishing it as the latest stable release. The Pages build copies
those release assets into the download-page update feed. After publishing, run
**Deploy documentation** so installed apps read the new manifests from the public
download page.

Use format-qualified targets when a platform has more than one package format:
`linux-x86_64-deb`, `linux-aarch64-deb`, `linux-x86_64-rpm` and
`linux-aarch64-rpm` alongside the existing macOS, Windows, Android and legacy
`linux-<arch>` targets. Each manifest's signed URL must end in the package
extension matching the target format.

For snapshot-based distribution, attach the manifest as `ordonnanz-update-<target>.json`
and the package using its exact signed filename. The URL in the manifest must use
`<feed>/packages/<version>/<filename>`. From the distribution host, prepare a snapshot
for one channel and target using a GitHub CLI installation and an
`ORDONNANZ_GITHUB_RELEASE_TOKEN` issued to the Ordonnanz release reader. Supply the release
public key that has already been pinned in the client.

```bash
cargo xtask mirror-update NEW_DIRECTORY --feed https://updates.example/feed \
  --public-key PUBLIC_KEY --channel stable --target macos-aarch64
```

The command selects the latest stable release by default. Supply `--tag vVERSION` for a
specific release and for Beta. Repeat `--target` to prepare several platform builds in the
same snapshot. It reads release assets from GitHub and creates a new local directory only
after verifying every requested manifest and package. Serve that directory from the
configured private HTTPS distribution service for the approved users.

For Android, sign the APK with the established Ordonnanz Android release key and increase
its Android version code. Use `android-aarch64`, `android-x86_64` or `android-universal`
when preparing the manifest. The filename and signed URL must end in `.apk`. Use the same
target when importing the signed release from the workspace repository. The website
publishes these signed manifests at `/download/stable/<target>.json` for the app's
default update base. iOS builds, when planned, will follow App Store and TestFlight
update distribution rather than a side-loaded installer manifest.

## Changelog

`CHANGELOG.md` follows Keep a Changelog. One line per user-visible change, written so a user
can understand it. No dates in unreleased entries; the release entry gets the date its tag
is created.
