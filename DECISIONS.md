# Decisions

This page is the map of recorded design decisions. The canonical decision records
are the ADR files in [`spec/adr/`](../spec/adr/); each ADR states context, decision,
consequences and alternatives. This page gives the one-line digest, groups the
records, records supersession and points to open/deferred decisions so a reader can
find "why is it like this?" without reading every file first.

## How decisions are recorded

- **Architecture decisions:** `spec/adr/NNNN-<slug>.md`, copied from
  [`TEMPLATE.md`](../spec/adr/TEMPLATE.md). Status is `proposed | accepted |
  superseded by ADR-NNNN | rejected`. One decision per record; alternatives and
  blast radius are part of the record.
- **Feature/spec decisions:** `docs/specs/<topic>/specs.md` and task ledgers in
  `docs/task/<topic>/tasks.md`; specs link the relevant ADR and diagrams.
- **Operating constraints:** [`AGENTS.md`](../AGENTS.md) and
  [`README.md`](../README.md) for rules that are process or product boundaries
  rather than architecture choices.
- **Clarifying copy and user-facing behaviour:** book chapters under
  [`docs/book/src/`](book/src/), `CHANGELOG.md`, and generated schema/doc comments.

## ADR digest

| ADR | Status | Date | Decision in one line | Main consequence / limit |
| --- | --- | --- | --- | --- |
| [0001](../spec/adr/0001-language.md) | accepted | 2026-12-14 | Implement the shipped core in Rust, edition 2024; Go only as a pinned conformance oracle | Audited crates for crypto/TLS; compile time is the cost; no Go on shipping path |
| [0002](../spec/adr/0002-repository-layout.md) | accepted | 2026-12-14 | One Cargo workspace with strict inward dependency layers and thin apps | Codecs cannot absorb routing; client/server cores never depend on each other; app-only platform choice |
| [0003](../spec/adr/0003-config-format.md) | accepted | 2026-12-14 | JSONC (`.ordn`) is the canonical config with a lossless CST and generated JSON Schema | Project owns grammar/formatter; comments & unknown fields survive; strict validation before use |
| [0004](../spec/adr/0004-routing-engine.md) | accepted | 2026-12-14 | One indexed, first-match routing engine shared by client, server and checker | Checker/trace and data plane cannot diverge; hot-path matcher needs benchmarks |
| [0005](../spec/adr/0005-sqlite-control-plane.md) | accepted | 2026-12-14 | SQLite (WAL) is the server control-plane store with immutable generations, audit and verified backup/restore | Single-host design; rollback is a pointer change; horizontal scale-out out of scope |
| [0006](../spec/adr/0006-crypto-provider.md) | accepted | 2026-12-14 | RustCrypto is the crypto provider behind `ordonnanz-core::crypto`; no hand-written crypto | C-toolchain-free musl/Android builds; TLS provider handled separately |
| [0007](../spec/adr/0007-tls-provider.md) | **superseded by ADR-0012** | 2026-12-14 | Initially deferred TLS until a provider cross-compiles; shipped the TCP/transport seam first | Superseded when pure-Rust TLS 1.3 client landed |
| [0008](../spec/adr/0008-linux-network-cli.md) | accepted | 2026-12-14 | Linux routes/firewall use `ip` and `nft` from the helper with argument vectors and stderr in errors | No raw netlink or shell; readable failures; depends on distro-shipped tools |
| [0009](../spec/adr/0009-config-depends-on-route.md) | accepted | 2026-12-15 | `ordonnanz-config` may depend on `ordonnanz-route` for analysis; reverse edge forbidden | Checker/explain share the real matcher; layer check allows exactly one edge |
| [0010](../spec/adr/0010-bundled-sqlite.md) | accepted | 2026-12-15 | Bundle SQLite (`rusqlite` bundled) with a small in-tree migration runner | Self-contained server binary; C toolchain needed for musl verified in container/CI; store excluded on Android |
| [0011](../spec/adr/0011-ml-dsa-65-pqv.md) | accepted | 2026-12-15 | Use `ml-dsa` 0.1.3 pure-Rust ML-DSA-65 verification for REALITY `pqv` | PQ certificate transcript check without C toolchain; verification path only |
| [0012](../spec/adr/0012-pure-rust-tls-client.md) | accepted | 2026-12-15 | Client-only pure-Rust TLS 1.3 with custom ClientHello (Chrome/Firefox/Safari), hybrid `X25519MLKEM768` first; supersedes 0007 | No TLS accept side or WebPKI CA validation; exact ClientHello byte parity tracked separately; REALITY certificate checks fail closed |
| [0013](../spec/adr/0013-smoltcp-tcp-termination.md) | accepted | 2026-12-15 | Use `smoltcp` 0.12 for client-side TCP termination in `client-core::netstack` | 0BSD added to allowlist; UDP added separately by 0018; fragmentation/extension headers handled fail-closed |
| [0014](../spec/adr/0014-quic-transport.md) | accepted | 2026-12-16 | QUIC uses `quinn` + `rustls` with `ring` provider, scoped to QUIC only; 0-RTT default Disabled | Two TLS configurations exist (custom stack for REALITY, rustls for QUIC); `ring` needs C/asm toolchain on musl/Android/Windows |
| [0015](../spec/adr/0015-reality-xhttp-wire-compatibility.md) | accepted | 2026-12-16 | Adopt Xray-compatible client wire behaviors for XHTTP over REALITY/TLS (HTTP/2 stream-one), VLESS/Mux address types, lazy headers and ClientHello structure | Structural parity + live interop recorded; byte-identical ClientHello (ECH/GREASE) not claimed |
| [0016](../spec/adr/0016-tauri-desktop.md) | accepted | 2026-12-16 | Desktop is Tauri 2 Rust host + React 19/TS/Vite webview, minimal capabilities, `DaemonClient` transport | Typed least-privilege bridge; package embeds runtime; adds WebKit/GTK build prerequisites |
| [0017](../spec/adr/0017-daemon-subscription-http.md) | accepted | 2026-12-16 | Daemon subscription fetching uses pinned `reqwest` + `rustls` `ring`, scoped to daemon; host resolution pinning, no redirects, 2 MiB cap, 0600 state URL | URL never returned/logged; tunnel/protocol crates don't depend on reqwest/rustls |
| [0018](../spec/adr/0018-userspace-udp-relay.md) | accepted | 2026-12-16 | Userspace UDP relay (`datagrams`) per five-tuple in bounded maps, IPv4/IPv6 replies, bounded queues | No fragmentation/extensions; excess/expired evicted; UDP `FlowDialer` fails closed when unsupported |
| [0019](../spec/adr/0019-server-outbound-registry-and-egress.md) | accepted | 2026-12-16 | Named direct outbounds + shared `OutboundRegistry`, hot swap with router; direct egress applies source/interface/mark together | Only `direct` outbound kinds accepted today; unsupported egress fails closed; no unbound fallback |
| [0020](../spec/adr/0020-flow-spans-and-eventlog-mirror.md) | accepted | 2026-12-16 | Bounded per-flow spans + `FlowObserver` lifecycle, UDP/TCP id namespacing, daemon span store and EventLog mirror of daemon events | Process-local bounded retention; no payloads/credentials; API/streams added |
| [0021](../spec/adr/0021-native-macos-surfaces.md) | accepted | 2026-12-17 | Sandboxed WidgetKit extension (macOS 14+) for desktop widgets + conditional Control Center control (macOS 26+), file-based snapshot/command bridge, App Intents | App stays macOS 12 baseline; extension built on macOS when Xcode available; full live install/signing gated |
| [0022](../spec/adr/0022-native-macos-profile.md) | accepted | 2026-12-17 | Native macOS VPN profile via signed Network Extension system extension, one `NETunnelProviderManager` per profile, XPC Start/Ack/Stop/Packet channel, device constants; legacy `--ne-socket` dev path only | Signed activation/notarization/device smoke gated; secrets never in NE prefs; unsupported/missing extension fails closed |
| [0023](../spec/adr/0023-linux-distribution-integration.md) | accepted | 2026-12-18 | Linux distro integration through one unprivileged daemon + privileged helper (polkit, `SO_PEERCRED`), runtime resolver selection, GNOME/KDE system proxy, distro-native packages incl. Alpine apk/OpenRC | Stacking/tier matrix; no NetworkManager VPN plugin this phase; GNOME/KDE proxy only; Alpine desktop GUI unverified; actual per-distro verification evidence recorded per tasks |
| [0024](../spec/adr/0024-windows-platform-integration.md) | accepted | 2026-12-19 | Windows support through SCM helper service + Wintun/WFP/ports/DNS, owner-ACL named-pipe IPC, native VPN plug-in only via MSIX restricted capability behind feasibility gate, Windows 11 widgets + tray, Win10 1809+/Win11 runtime gate | Windows 8.1/7 refused; VM evidence per row required; native VPN feasible only if `WIN-08` proves package/activation/packet flow; no fake built-in profile |
| 0025 | accepted | 2026-12-19 | Use an encrypted resolver over the VLESS TCP path when the configured flow cannot carry UDP | Resolver TLS uses system trust. The outer transport has a separate verification policy. |
| [0030](../spec/adr/0030-portable-appimage-candidate.md) | accepted | 2026-12-23 | Build an unsigned portable AppImage desktop candidate beside distro-native DEB/RPM packages | Review-only Linux artifact; no maintainer scripts or system service installation; DEB/RPM remain primary and updates stay with the package manager |
| [0031](../spec/adr/0031-download-page-update-feed.md) | accepted | 2026-12-23 | Publish signed update manifests under the public download page; clients default to `https://ordonnanzdev.github.io/download` | Website copies signed manifests from the latest stable release; pinned public key and OS installer consent remain required; Linux format-specific targets supported |

## Supersession and interaction map

- **ADR-0007 → ADR-0012:** pure-Rust client TLS 1.3 superseded the earlier TLS
  deferral.
- **ADR-0012 is scoped, not replaced, by 0014 and 0017:** QUIC uses
  `quinn`+`rustls`+`ring`; daemon HTTP subscription fetching uses `reqwest` with
  rustls/ring. VLESS/REALITY and other stream protocol TLS stay on the custom
  stack.
- **ADR-0013 is extended by 0018:** smoltcp handles TCP; UDP uses the bounded
  userspace datagram relay.
- **ADR-0008 is extended by 0023:** Linux still calls `ip`/`nft`; ADR-0023 adds
  helper authorization, resolver/proxy backends, packaging and distribution
  tiers.
- **ADR-0002/0009/0016 interact on layering:** `config → route` is the one
  analysis dependency; the desktop host depends on platform/control through
  apps only.
- **ADR-0021/0022 are both macOS-integration decisions:** 0021 covers widgets and
  Control Center surfaces over the desktop host; 0022 covers the signed Network
  Extension provider and its XPC profile channel. Both preserve the daemon as
  the single source of truth and fail closed when their signed components are
  unavailable.

## Decisions recorded outside ADRs

These are stable rules or scope decisions whose full rationale lives in the
research dossier/spec or instruction files:

| Decision | Source |
| --- | --- |
| No foreign core on the shipping path; reference implementations are pinned oracles only and never ship | [`README.md`](../README.md) non-negotiables; [`tests/conformance/README.md`](../tests/conformance/README.md); [COMPATIBILITY.md](COMPATIBILITY.md) |
| Foreign configurations and share links are **data only**, mapped into a canonical model with explicit loss reports (`lossy`/`approximated`/`ignored`/`rejected`) | [`examples/specs/full-core-spec/80-compatibility-and-upstream.md`](../examples/specs/full-core-spec/80-compatibility-and-upstream.md); `ordonnanz-config::{compat,share_link}` |
| Reference tree reuse follows licence/provenance rules (permissive with ledger; MPL/GPL read-and-reimplement; no-licence behaviour-only) | [`examples/specs/full-core-spec/repos/MANIFEST.md`](../examples/specs/full-core-spec/repos/MANIFEST.md) |
| Fail closed: a tunnel is reported connected only after required probes/invariants pass; teardown on any failure | `50-leaks-and-integrity.md`, [Architecture](book/src/architecture.md), [FLOWS](FLOWS.md) |
| Overlay/role split: unprivileged daemon owns profiles/routing/ledger; privileged helper owns device/routes/firewall/DNS/proxy state; webview has no shell/fs/network capabilities | ADR-0002/0016/0023/0024, `capabilities/default.json` |
| Platform-specific UI is omitted on other OSes (not disabled/dimmed); unavailable capabilities get plain-language reasons | [`AGENTS.md`](../AGENTS.md); `ui/desktop/src/platform.ts`, `connectionModes.ts` |
| Product copy stays neutral (no third-party client names or "X-compatible" claims) and gives plain-language explanations/tips | [`AGENTS.md`](../AGENTS.md) |
| Generated artifacts are committed and drift-checked; edit the source and regenerate via `cargo xtask` | [`README.md`](../README.md); [`tools/xtask/src/generate.rs`](../tools/xtask/src/generate.rs) |
| Dependency directions and hermetic crates (no env reads or argv in `crates/`) are enforced by `cargo xtask check` | [`AGENTS.md`](../AGENTS.md), ADR-0002 |
| Build artifacts have a cleanup budget; local `cargo xtask build/test/check` triggers it | [`docs/book/src/install.md`](book/src/install.md), `tools/xtask/src/clean.rs` |
| No commits/pushes/PRs without explicit approval; no stashing; preserve user changes | [`AGENTS.md`](../AGENTS.md) |

## Open, deferred or gated decisions

These are not silently decided by a doc; they are recorded as gates/roadmap
items until evidence or a new ADR closes them:

- **REALITY server (P-11):** deferred/closed from current scope; the product and
  urgent goal are client-only and there is no TLS accept stack or server-side
  REALITY implementation. Reopening requires a server TLS 1.3 accept ADR first
  ([`docs/p11-reality-server-decision.md`](p11-reality-server-decision.md)).
- **Windows native VPN plug-in feasibility (`WIN-08`):** ADR-0024 commits to an
  MSIX VPN plug-in only if the feasibility gate proves package identity,
  background activation, profile lifecycle, packet flow, IPC and sideload/store
  constraints; otherwise native mode stays capability-disabled. MSIX/widgets
  packaging, WFP interoperability, weak-host/hotspot, WinHTTP/non-WinINET proxy,
  Windows ARM64 live coverage and Windows 10 end-of-life testing are tracked in
  [`docs/specs/windows-support/specs.md`](specs/windows-support/specs.md) §10.
- **Linux NetworkManager VPN plugin:** explicitly out of this phase; would need
  a separate ADR. GNOME/KDE plasma system-proxy support only; other desktops/
  desktop-on-Alpine are unverified or use local-proxy/CLI
  ([ADR-0023](../spec/adr/0023-linux-distribution-integration.md)).
- **macOS signing/notarization and native extension activation:** credentials
  and provisioning are operator/environment inputs, never committed; unsigned
  or unapproved builds keep existing tray/system-proxy flows and report exact
  unavailability (ADR-0022, ADR-0021).
- **TUN transparency and local visibility roadmap:** daemon-owned FlowLedger,
  attribution, offline Routing System map, flow canvas, complete metadata and
  per-field secret reveal are specified in
  [`docs/specs/tun-transparency/specs.md`](specs/tun-transparency/specs.md);
  implementation state is tracked by its task ledger and the code map in
  [IMPLEMENTATION.md](IMPLEMENTATION.md)/[UI-MAP.md](UI-MAP.md). Do not infer
  unimplemented roadmap fields from the spec alone.
- **Post-quantum migration:** threat model, pure-Rust PQ primitive facade, hybrid
  key exchange, ML-DSA certificates/signatures, TLS server accept and policy
  rollout are planned in
  [`docs/specs/post-quantum-cryptography/specs.md`](specs/post-quantum-cryptography/specs.md)
  and the PQ roadmap phase; the current client already uses `X25519MLKEM768` in
  the custom TLS/REALITY ClientHello and ML-DSA-65 for `pqv`, but broader PQ
  migration is not claimed complete. Note: the PQ spec's individual per-section
  tip revert is a planned design; the current Settings → Tips UI resets tips per
  page together (see [UI-MAP.md](UI-MAP.md)).
- **Upstream compatibility questions:** canonical-model `Unsupported` import
  semantics, severity/acknowledgement UX, how much XHTTP semantics to canonicalise,
  vmess Base64 conventions, oracle separation and upstream field renames remain
  open questions in
  [`80-compatibility-and-upstream.md`](../examples/specs/full-core-spec/80-compatibility-and-upstream.md#open-questions).
- **Desktop spec open questions:** Frost transparency default, Windows system
  proxy namespace, and Tauri plugin least-privilege review are tracked in
  [`docs/specs/desktop-client/specs.md`](specs/desktop-client/specs.md) §10 as the
  implementation evolves.

## Adding or changing a decision

1. Copy [`spec/adr/TEMPLATE.md`](../spec/adr/TEMPLATE.md) to the next number.
2. Record context (constraints/evidence), the decision (present tense), consequences
   and rejected alternatives with concrete reasons.
3. If superseding an ADR, update that ADR's status to `superseded by ADR-NNNN`
   and add the new ADR to this digest and supersession map.
4. Link the code, spec or migration that depends on the decision; update the
   matching book page/CHANGELOG where the change is user-visible.
5. If a decision is still uncertain, record it under "Open, deferred or gated
   decisions" rather than turning a hypothesis into an accepted ADR.
