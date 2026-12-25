# Compatibility and core choices

This page explains one of the project's load-bearing decisions: **ordonnanz ships
its own Rust core, reads foreign configurations as data, and keeps reference
implementations out of the shipped product.** It also defines exactly what
"compatibility" means here — and what it deliberately does not mean.

## Short answer

A VPN core is not just a protocol library. In this product it also owns the
routing decision, DNS path selection, leak invariants, config validation,
control-plane state and platform integration. Those pieces have to agree before a
single byte is sent, and the product promises to prove that agreement (fail
closed, report the real path, never report a tunnel that did not pass its probes).

Embedding an existing core would move those decisions into a program whose
configuration dialect, lifecycle, logging, licence and failure behaviour were
designed around a different product. Instead, ordonnanz:

- **owns the data plane**: protocol codecs, transports, one routing engine, one
  DNS engine, leak probes and platform adapters in Rust;
- **buys infrastructure**: crypto primitives, TLS record/QUIC plumbing, SQLite,
  HTTP, CLI, LSP framing, FFI generation and the UI stack;
- **reads foreign configurations and share links as inert data**, with an explicit
  loss report per field;
- **uses pinned reference implementations only as test oracles**, outside the
  shipped workspace path, and never claims live interop until that run has
  happened.

The source research dossier records the original decision in
[`examples/specs/full-core-spec/00-brief.md`](../examples/specs/full-core-spec/00-brief.md),
[`10-language-choice.md`](../examples/specs/full-core-spec/10-language-choice.md),
[`14-dependency-selection.md`](../examples/specs/full-core-spec/14-dependency-selection.md),
[`80-compatibility-and-upstream.md`](../examples/specs/full-core-spec/80-compatibility-and-upstream.md)
and [`90-synthesis.md`](../examples/specs/full-core-spec/90-synthesis.md). The
repository-level non-negotiables are in [`README.md`](../README.md) and
[`AGENTS.md`](../AGENTS.md).

## Decision at a glance

| Question | Decision | Where it lives |
| --- | --- | --- |
| What runs on the shipping path? | Rust code in this workspace, with one async runtime and one set of engines | `crates/`, `apps/`, `ui/` |
| Do we link or embed an existing VPN core? | **No.** No foreign core is a dependency, subprocess or downloaded artifact on the shipping path | `README.md` non-negotiable 1; `tests/conformance/`; `tools/xtask` release scan |
| Do we reuse libraries? | **Yes** for audited infrastructure: crypto primitives, TLS/QUIC plumbing, HTTP, SQLite, CLI/LSP, FFI, UI shell | [`Cargo.toml`](../Cargo.toml), [`docs/book/src/architecture.md`](book/src/architecture.md) |
| What do we build ourselves? | Protocol framing, transports, routing, DNS policy, config/schema/diagnostics/LSP, leak invariants and probes, control plane, platform integration | `crates/ordonnanz-{protocols,transport,route,dns,config,client-core,server-core,control,platform}` |
| What does "compatible" mean? | Foreign **config formats**, **share links**, **wire protocols** and **platform network behaviour** work within documented limits | `crates/ordonnanz-config/src/{compat,share_link}.rs`; `crates/ordonnanz-protocols/`; ADRs |
| How are incompatible or unsupported fields handled? | Explicit loss entries with a JSON/INI/URI pointer; refused or marked unsupported, never silently dropped | `LossSeverity` in `crates/ordonnanz-config/src/share_link.rs`; `compat.rs` |
| How is byte-level correctness proved? | Golden fixtures, property tests, mutation/fuzz smoke and optional pinned reference oracles in CI | `tests/fixtures/`, `tests/conformance/`, `fuzz/` |

## Why not use an existing core as the product core

Six concrete reasons drove the choice; they reinforce each other.

### 1. The product promise spans layers an external core does not own

The product's differentiator is not a single protocol handshake. It is the
combination of:

- one routing and DNS engine shared by client and server
  ([ADR-0004](../spec/adr/0004-routing-engine.md));
- a schema-first JSONC configuration with lossless formatting, stable
  diagnostics, migrations, templates and an LSP
  ([ADR-0003](../spec/adr/0003-config-format.md));
- fail-closed leak invariants and runtime probes before "connected" is reported
  ([`docs/book/src/architecture.md`](book/src/architecture.md),
  [`docs/book/src/routing-and-dns.md`](book/src/routing-and-dns.md));
- a SQLite control plane with typed clients, generations, quotas, audit,
  backups and a server API
  ([ADR-0005](../spec/adr/0005-sqlite-control-plane.md),
  [`docs/book/src/operations.md`](book/src/operations.md));
- desktop, CLI/TUI, mobile bindings, editor clients, MCP and native OS surfaces
  that all use the same typed knowledge.

Those layers need one vocabulary, one config model and one decision engine.
Wrapping an external core would leave two sources of truth: the core's runtime
behaviour and ordonnanz's config, validation, observability and platform
expectations.

### 2. Compatibility requires reading data, not executing other programs

A `wg-quick` file can carry shell hooks (`PreUp`, `PostUp`, `PreDown`,
`PostDown`); a Shadowsocks URI can name a plugin executable; rule-sets can point
at remote URLs; a config can contain unsupported routing actions. Treating such
input as executable behavior is an execution-authority bug, not a feature.

The compatibility layer therefore parses every format into an inert canonical
model and records every non-representable field:

- `import_singbox`, `import_xray`, `import_wg_quick` in
  `crates/ordonnanz-config/src/compat.rs`;
- `import_share_link` / `export_share_link` in
  `crates/ordonnanz-config/src/share_link.rs`;
- loss severities `lossy`, `approximated`, `ignored`, `rejected` with a pointer
  (`$.outbounds[1].type`, `[Interface] PostUp`, `?sni`, …) and a reason.

Unknown or unsafe fields are surfaced to the user rather than passed to a foreign
runtime. The design is documented in
[`80-compatibility-and-upstream.md`](../examples/specs/full-core-spec/80-compatibility-and-upstream.md)
and exercised by `tests/fixtures/compat/` and the unit tests beside the importers.

### 3. Leak integrity and TLS behaviour must be auditable in one place

The core's security claim is "no verified tunnel means no traffic". That requires
the firewall drop ordering, route snapshots, DNS capture, TLS/REALITY client
handshake, outbound dialer and probe comparison to be one inspectable system.
Importing a foreign TLS stack or core to match its fingerprint would also import
its bugs, licence obligations and trust decisions.

Instead, TLS 1.3 is a client-only pure-Rust implementation in
`crates/ordonnanz-transport/src/tls/`; REALITY `pqv` verification uses ML-DSA-65
([ADR-0011](../spec/adr/0011-ml-dsa-65-pqv.md)); the daemon pins and permits the
resolved server endpoint before installing routes; the fail-closed ordering and
leak invariants are tested in the Linux container harness. ADR-0012 supersedes
ADR-0007 and records that the stack has no TLS accept side and no WebPKI CA
validation.

### 4. Licence and provenance boundaries are clearer with an owned core

The project ships under AGPL-3.0-or-later. The pinned reference tree under
`examples/specs/full-core-spec/repos/` contains projects under MPL-2.0,
GPL-3.0, GPL-2.0, MIT/Apache-2.0, BSD and at least one with no detected licence.
`repos/MANIFEST.md` states the reuse policy:

- permissive source may be ported only with a provenance ledger entry;
- weak-copyleft source is read and reimplemented;
- strong-copyleft source is read/reimplemented only, never copied into the
  product;
- a repository with no detected licence is behavior reference only.

Keeping the runtime implementation in this workspace makes every boundary
reviewable and prevents a reference binary or GPL source tree from entering a
release by accident. `tests/conformance/README.md` states the oracle rule, and
the release path scans for oracle markers.

### 5. Footprint, portability and mobile constraints

The data plane runs inside small footprints and across targets: privileged
helpers on desktop OSes, mobile network extensions and routers. The project chose
Rust for compile-time data-race safety, no garbage collector in the per-packet
path and UniFFI bindings for Kotlin/Swift without a C shim
([`10-language-choice.md`](../examples/specs/full-core-spec/10-language-choice.md),
[`90-synthesis.md`](../examples/specs/full-core-spec/90-synthesis.md)). The
recorded release measurements in `docs/book/src/desktop.md` are around 11 MB RSS
at 150 concurrent local-proxy flows, and the desktop bundle is self-contained
without Node.js or a dev server.

The dependency rule is explicit: **buy** solved infrastructure (tokio, rustls,
quinn, RustCrypto, rusqlite, async-lsp, UniFFI, Tauri/React), **build** what
defines this product (protocol framing, routing, DNS policy, leak model, config
checker, control plane).

### 6. Honest conformance beats inherited claims

An upstream core passing its own test suite does not prove that our client can
import a config without changing its meaning, that our TUN path obeys the same
route decision, or that our server API enforces quotas and audit rules. Those
claims need their own evidence. Reference implementations are useful as
differential oracles, so they stay pinned and isolated:

- `tests/conformance/oracles.json` lists pinned commits and environment
  variables for optional oracles;
- `tests/conformance` is a separate workspace member with no dependency from
  core crates or apps;
- `spec/adr/0015-reality-xhttp-wire-compatibility.md` records what was compared
  and the accepted differences;
- [`docs/book/src/introduction.md`](book/src/introduction.md),
  [`tests/conformance/README.md`](../tests/conformance/README.md) and
  [`AGENTS.md`](../AGENTS.md) state that live oracle interop, signed/notarized
  builds, store packages and on-device tunnel runs are environment-gated and
  never claimed from a laptop run.

## What compatibility does mean

Compatibility is a boundary contract in four layers.

### 1. Configuration and share-link import

The supported ingress formats are implemented in `crates/ordonnanz-config`:

| Input | Implemented entry point | Behaviour |
| --- | --- | --- |
| sing-box JSON (supported subset) | `compat::import_singbox` | Maps outbounds/TLS/transport and `route.final` into `CanonicalConfig`; unsupported outbound types and unsupported route fields become losses |
| Xray JSON (supported subset) | `compat::import_xray` | Maps VLESS/REALITY/XHTTP, supported routing rules (domain/domain_regex/geosite, IP/CIDR/geoip, inbound, network, protocol, outbound/balancer and direct/reject targets) and balancing into `CanonicalConfig`; unsupported protocols/conditions become losses where applicable or a pointer-tagged refusal |
| `wg-quick` INI | `compat::import_wg_quick` | Imports interface/peer fields; hooks (`PreUp`, `PostUp`, `PreDown`, `PostDown`) and unsupported keys stay inert as `Ignored`/`Lossy` losses |
| Share links | `share_link::import_share_link` | Supports `vless://`, `trojan://`, `ss://`, `vmess://`, `hysteria2://`/`hy2://`; exports the same five outbound kinds |
| Native ordonnanz configs | JSONC load/format/migrate/check | Schema-validated and diagnosable; source comments and formatting preserved |

Every import returns a loss report. Examples of intentional refusals/reporting:

- unknown VLESS flow/encryption/security values are rejected by share-link
  import rather than guessed;
- `insecure` certificate flags are surfaced as `lossy` and **not applied**;
- unknown query parameters are `ignored` and named;
- unsupported foreign rule actions and transport/obfuscation features are
  reported as rejected/unsupported for that endpoint, never silently activated.

The canonical model lives in `crates/ordonnanz-config/src/canonical.rs`; the
schema and config reference are in
[`docs/book/src/configuration.md`](book/src/configuration.md) and
`spec/schema/config.schema.json`.

### 2. Wire protocols and transports

The protocol surface is implemented as native Rust codecs and transports, with
pinned wire fixtures and tests:

- protocols in `crates/ordonnanz-protocols`: VLESS, VMess AEAD, Trojan,
  Shadowsocks 2022, Hysteria2, TUIC v5, AnyTLS, WireGuard, mKCP, VLESS mux,
  Vision and REALITY helpers;
- transports in `crates/ordonnanz-transport`: raw TCP, WebSocket, HTTPUpgrade,
  XHTTP, gRPC, QUIC and the client-only TLS 1.3/REALITY stack;
- vectors in `tests/fixtures/` (`vless`, `vmess`, `ss2022`, `wireguard`,
  `hysteria2`, `tuic`, `anytls`, `mkcp`, `transports`, `xhttp`, `tls`, …).

"Compatible" here means implemented according to the protocol's specification or
pinned behavioural reference, and tested. It does not mean byte-identical
ClientHello against every desktop client or live interop with every server
distribution; those are recorded separately as accepted differences or open
verification work. For example ADR-0015 records structural parity and accepted
ClientHello differences, and `docs/goals/connect-reality-xhttp.md` records one
live acceptance run with its explicit limits.

VLESS Vision UDP uses XUDP over raw TCP to a server that supports it. The
reference suite verified client-to-server UDP round trips over authenticated
TLS on macOS ARM64. The daemon also passed compile checks for Windows MSVC
and Linux glibc and musl on x64 and ARM64. Native Windows TUN and
per-distribution Linux installation were outside this verification.
See [profile settings](book/src/configuration.md#importing-share-links)
and [the desktop test](book/src/desktop.md#test-vless-vision-udp).

### 3. Platform behaviour

Platform compatibility is about truthful, equivalent behavior across OS
surfaces, not shipping one OS's binary on another:

- **macOS**: privileged helper with utun/PF/DNS capture, optional signed Network
  Extension native VPN profile, WidgetKit/Control Center surfaces
  ([ADR-0021](../spec/adr/0021-native-macos-surfaces.md),
  [ADR-0022](../spec/adr/0022-native-macos-profile.md));
- **Linux**: privileged helper/polkit, nftables capture and marks, optional
  distro resolver/system-proxy integrations, distro packages and OpenRC/init
  units ([ADR-0023](../spec/adr/0023-linux-distribution-integration.md));
- **Windows**: privileged helper service, Wintun, named-pipe control transport,
  WFP fail-closed guard and packaged native surfaces, with Windows 10 1809+ and
  Windows 11 as the runtime-gated target matrix
  ([ADR-0024](../spec/adr/0024-windows-platform-integration.md));
- **OpenWrt**: netifd/procd integration and an apk feed, verified at the
  script/build level where hardware is unavailable;
- **mobile/editors**: UniFFI bindings and native Kotlin/Swift shells, plus LSP
  clients for editors.

Capability flags from the daemon and host platform helper keep unavailable modes
disabled with a plain-language reason; platform-specific settings are omitted on
other OSes.

### 4. Compatibility gaps are visible

The documentation explicitly separates:

- **implemented and locally tested** (unit, integration, fixture and headless
  smoke checks);
- **container-verified** (Linux TUN/helper/firewall suites in
  `tests/e2e/docker-linux.sh`);
- **environment/credential-gated** (signed/notarized macOS builds, store
  packages, on-device/emulator tunnel sessions, live reference-oracle interop);
- **unsupported/refused** (unsupported imports, unsupported platform versions or
  missing helpers).

If a claim is not covered by one of those categories, the docs should say so
rather than upgrade it to "compatible".

## How to keep this boundary healthy

1. **Do not add an upstream core as a dependency or subprocess.** Reference
   binaries belong only in `tests/conformance` and CI oracles.
2. **Do not copy source from the reference tree without a ledger entry**, and
   never copy from strong-copyleft or unlicensed repositories.
3. **Extend the canonical model and loss report first** when adding an import
   field; keep parsing data-only and never execute foreign hooks/plugins.
4. **Add a vector or fixture** before claiming a new wire or import behaviour.
5. **Update the relevant ADR or spec** when a compatibility boundary or platform
   contract changes.
6. **Do not claim live interop from a local check.** Record the oracle commit,
   run environment and accepted differences, as ADR-0015 does.

## Related reading

- [Documentation hub](README.md)
- [Implementation map](IMPLEMENTATION.md)
- [End-to-end flows](FLOWS.md)
- [Decisions](DECISIONS.md)
- [Architecture](book/src/architecture.md)
- [Research dossier: compatibility and upstream](../examples/specs/full-core-spec/80-compatibility-and-upstream.md)
- [Conformance oracles](../tests/conformance/README.md)
- [Reference tree manifest](../examples/specs/full-core-spec/repos/MANIFEST.md)
