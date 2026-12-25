# Mobile bindings

`crates/ordonnanz-mobile` exposes the client-facing mobile API through UniFFI 0.33. One
Rust definition generates the Kotlin and Swift bindings under `bindings/generated/`.

## Boundary

- **Android data plane**: `attach_tun_fd(fd)` takes ownership of the detached `VpnService`
  descriptor once and `detach_tun()` closes it. A second attach is rejected with EBUSY.
- **Apple data plane**: `ingest(batch)` consumes a flat batch of
  `[u32 big-endian len][u8 family][payload...]` frames without retaining the borrowed
  buffer, and `drain(max_bytes)` returns ready outbound frames without splitting one.
- **UI API**: `CoreConfig`, `RouteRule`, `DnsConfig`, `Stats`, `LogEvent`, `LeakReport`,
  `CoreError` and `CoreEvent` are typed records/enums; `start`, `stop` and `probe_leaks`
  are async functions (`suspend fun` in Kotlin, `async throws` in Swift).
- **Profile import**: `import_profile(share_link)` runs the Rust share-link parser and
  returns the canonical profile plus structured losses; invalid links map to
  `CoreError::Import`.
- **Events**: one `CoreObserver.on_event` callback carries coalesced state, lifecycle stats,
  log and leak results. Stats and logs are also pollable via `snapshot_stats` and
  `tail_logs`. Stats are never emitted per packet.
- **Errors**: `CoreError` is a structured enum (`NotPrepared`, `PermissionDenied`,
  `Handshake { code }`, `Dns { server }`, `Config { field, code }`, `Io { errno }`,
  `InvalidState`, `InvalidBatch`); apps map variants to localized copy, so Rust carries no
  user-facing prose.
- **Leak suite**: `probe_leaks` returns all fourteen rows as `inconclusive` until a live
  platform probe supplies a snapshot; it never returns `pass` without evidence.

## Generation

{{#include media/mobile.html}}

```bash
cargo xtask bindings            # build libordonnanz_mobile and regenerate bindings
cargo xtask bindings --check    # regenerate into target/ and fail on drift
```

The generated Kotlin and Swift files are checked for drift and must not be hand-edited.
Rust interface tests in the crate exercise the same exported API from Rust.

## Native applications

- **Android** (`bindings/android`): Kotlin + Jetpack Compose app with `OrdonnanzVpnService`
  (`VpnService.Builder`, `detachFd`, blocking full-tunnel TUN, notification, Quick Settings
  tile, network callback), single-owner `TunnelController`/`CoreFacade`, Rust share-link
  import, permission flow and diagnostics. `VpnPlan` excludes the built-in non-loopback
  private IPv4/IPv6 ranges so local devices stay reachable: Android 13+ uses
  `VpnService.Builder.excludeRoute`, while Android 8–12 installs the equivalent public CIDR
  complement routes with public traffic still captured by the tunnel. TUN planning and
  establishment plus native core start/stop/probe/import and TUN attach/detach run on
  `Dispatchers.IO` with synchronized core creation, keeping the main thread free during app
  startup and service shutdown.
  `:app:testDebugUnitTest` runs host JVM contract tests including the real UniFFI Kotlin
  bindings against `libordonnanz_mobile`; `:app:assembleDebug` builds the debug APK.
- **iOS** (`bindings/ios`): SwiftUI app + `NEPacketTunnelProvider` extension with
  `PacketPump` (`ingest`/`drain` batches), `NETunnelController` (`NEVPNManager`
  permission/status), App Group `ProfileStore`, `RuleSetCache`, `LogRing`, on-demand
  rules and memory headroom sampling. Sources typecheck against both iPhone Simulator and
  iPhoneOS SDKs, and `Tests/BindingContractTests.swift` drives the real Rust library
  through the generated Swift bindings.

On-device/emulator permission and tunnel runs and signed store builds require a built
native library per ABI/XCFramework plus device signing assets; they are not available on
this host and are documented as a limitation rather than claimed.

## Android repository APK updates

With a configured release feed, opening the app checks for a newer signed stable
release. By default it reads `https://ordonnanzdev.github.io/download/stable/`
using the universal manifest first and an architecture-specific manifest as fallback.
Checks repeat every 30 minutes while the app stays open. Choose **Download** to fetch it
over your current connection. Once verified, disconnect and choose **Install verified
APK**. Android asks for final confirmation.

Set `ORDONNANZ_UPDATE_FEED` to override the default download-page base, and
`ORDONNANZ_UPDATE_PUBLIC_KEY` to the pinned hex Ed25519 public key at build time.
Use a numeric three-part `ORDONNANZ_ANDROID_VERSION` matching the manifest
and increment `ORDONNANZ_ANDROID_VERSION_CODE` for every upgrade.
The universal manifest takes precedence over an architecture-specific fallback.
Without a configured public key, use the manual option below.

iOS app updates, when a future iOS distribution plan exists, remain governed by the App
Store and TestFlight; the shared signed-manifest feed does not add a side-loaded iPhone
installer path.

Use the APK from the authorized Ordonnanz repository release. Disconnect the VPN, select
**Choose Ordonnanz update APK**, and pick the downloaded file. Android must allow installs
from Ordonnanz. The app checks that the package, version and signing certificates match
the installed app's update requirements before handing it to Android for confirmation.
