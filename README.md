# ordonnanz documentation

Choose a path by the result you want. If the app is already installed, start with a
profile. A source checkout is needed for the developer examples that use Cargo.

| Experience | Start here | Practice | Check the result |
| --- | --- | --- | --- |
| Beginner | [First desktop session](book/src/first-session.md) | Import a profile and choose a mode | [Troubleshoot one request](book/src/troubleshooting.md) |
| Intermediate | [Check a sample](book/src/quick-start.md) | [Run the routing lab](book/src/route-lab.md) | [Compare DNS and route policy](book/src/routing-and-dns.md) |
| Advanced | [Server verification](book/src/operator-checklist.md) | [Operate the service](book/src/operations.md) | [Trace the implementation](FLOWS.md) |

Source links outside this guide refer to the Ordonnanz workspace. The walkthroughs and explanations are available directly in the documentation.

## How the pieces fit together

The **desktop** and **CLI** are ways to control the client. The **daemon** runs
the connection. A **helper** handles operations that need elevated privileges.
A **profile** names the server, credentials and rules. **DNS** finds addresses,
while **routing** chooses where a request goes. The **server** manages accounts
and accepts supported connections.

Follow a single request through the [flow diagrams](FLOWS.md), find its modules
in the [implementation map](IMPLEMENTATION.md), then read [why the project owns its core](COMPATIBILITY.md). The same profile can pass a syntax check, have an
unreachable server and still produce a valid routing prediction. Each check
answers a different question.

## Documentation website

The same documentation set can be built as a static site for GitHub Pages from
[`website/`](../website/README.md) using Docusaurus. The site adds a landing page,
tutorials, a blog, a releases/downloads page and a dedicated agent section with
`llms.txt`, `llms-full.txt`, Markdown copies and raw agent files. It is built from this
repository's canonical docs with
[`website/scripts/sync-docs.mjs`](../website/scripts/sync-docs.mjs), so this folder and
`docs/book/src` remain the source of truth.

```bash
npm --prefix website ci
npm --prefix website run start   # http://127.0.0.1:4173
npm --prefix website run build   # sync + build + post-build verification
```

Deployment is `.github/workflows/pages.yml`. See
[`website/README.md`](../website/README.md) for content authoring, base URL handling and
verification details.

## Start by question

| Question | Read |
| --- | --- |
| What is this project and how do I run the first check? | [`README.md`](../README.md), [Introduction](book/src/introduction.md), [Quick start](book/src/quick-start.md) |
| How do I install the desktop, choose a connection mode or update an active tunnel? | [Desktop installers](book/src/install.md#complete-desktop-installers), [Linux package detection](book/src/install.md#linux-first-install-assistant), [First session](book/src/first-session.md), [Live Update](book/src/desktop-distribution.md#live-update) |
| What is implemented from infrastructure to UI, and in which files? | [Implementation map](IMPLEMENTATION.md) |
| How does startup, import, connect, traffic, DNS, teardown or the server API flow end to end? | [End-to-end flows](FLOWS.md) |
| Why is there an own Rust core? Why not embed/link an existing core? What does compatibility mean and what are its limits? | [Compatibility and core choices](COMPATIBILITY.md) |
| Why was a particular design choice made? What is superseded or still open? | [Decisions](DECISIONS.md), [`spec/adr/`](../spec/adr/) |
| Which desktop screens, routes, modals, APIs and tests exist? | [Desktop UI map](UI-MAP.md), [Desktop client book chapter](book/src/desktop.md) |
| How do I configure/check a profile, route a flow or read diagnostics? | [Configuration](book/src/configuration.md), [Diagnostics](book/src/diagnostics.md), [Routing and DNS](book/src/routing-and-dns.md) |
| How do I run the server, API, panel, backups and packages? | [Operations](book/src/operations.md), [Install](book/src/install.md), [Desktop distribution](book/src/desktop-distribution.md) |
| How do the platform integrations work on macOS/Linux/Windows/OpenWrt? | [Architecture](book/src/architecture.md), [Desktop distribution](book/src/desktop-distribution.md), [Linux spec](specs/tun-transparency/specs.md), [Windows spec](specs/windows-support/specs.md) |
| Why does a repeat request take less time? | [Tunnel connection reuse](book/src/desktop.md#reusing-tunnel-connections), [Timing checks](book/src/troubleshooting.md#slow-first-request-or-repeated-tls-setup), [HTTP/2 implementation](book/src/architecture.md#connection-reuse) |
| Which games and apps can Optimizer recognize? | [Supported games](book/src/gaming.md#supported-games) and [supported applications](book/src/gaming.md#supported-applications) |
| What do the check and pencil on an icon mean? | [Optimizer icon sources](book/src/gaming.md#icon-sources) |
| Why does a browser connection appear under an app? | [App and Web detection](book/src/gaming.md#desktop-game-detection) and [optional GeoSite and GeoIP lists](book/src/gaming.md#browser-detection-lists) |
| Can I route a download separately from a game? | [Gaming on desktop](book/src/gaming.md#desktop-workflow), [Service routes and privacy](book/src/desktop.md#service-routes) |
| How do mobile, editors, MCP agents and gaming features work? | [Mobile bindings](book/src/mobile.md), [Editors](book/src/editors.md), [Architecture](book/src/architecture.md), [Optimizer and Gaming](book/src/gaming.md) |
| What is planned, deferred or environment-gated? | [Decisions: open/deferred](DECISIONS.md#open-deferred-or-gated-decisions), [Specs](#specs-task-ledgers-and-research-dossier), [Release process](book/src/release.md), [`tests/e2e/README.md`](../tests/e2e/README.md), [`tests/conformance/README.md`](../tests/conformance/README.md) |

## Documentation map

### Core project guides (this folder)

| File | What it answers | Source of truth used |
| --- | --- | --- |
| [`IMPLEMENTATION.md`](IMPLEMENTATION.md) | Complete layer/component inventory, apps, UI/bindings/editors, entry points, state paths, API surfaces, generated artifacts, verification limits and "where to change what" | Source tree, project instructions, book, specs/ADRs |
| [`FLOWS.md`](FLOWS.md) | End-to-end flows with triggers, code paths, failure branches and state/evidence: build, startup/supervision, profile/subscription ingest, routing, connect/probes/teardown, TUN/proxy/DNS/ledger, network map/orphan/import, server API/inbound/subscription, UI navigation, gated release checks | Source tree + specs/ADRs |
| [`COMPATIBILITY.md`](COMPATIBILITY.md) | Why the core is owned Rust, why existing cores are not embedded, what "compatibility" covers (config/link import, wire protocols, platform behavior), data-only import/loss rules, oracle isolation, licence/provenance, honest interop limits | [`80-compatibility-and-upstream.md`](../examples/specs/full-core-spec/80-compatibility-and-upstream.md), ADRs, `ordonnanz-config`, `tests/conformance` |
| [`DECISIONS.md`](DECISIONS.md) | One-line digest of architecture decisions, supersession/interaction map, non-ADR operating decisions and open/deferred gates | [`spec/adr/`](../spec/adr/) and specs |
| [`UI-MAP.md`](UI-MAP.md) | 14 desktop screens: hash routes, source files, main regions, tabs/modals, API calls, platform gating and tests; plus native host surfaces and daemon endpoint list | `ui/desktop/src/`, `apps/ordonnanz-desktop/src/`, `daemonApi.ts` |

### Operator and developer book (`docs/book/src/`)

Start at [`book/src/SUMMARY.md`](book/src/SUMMARY.md) or
[`introduction.md`](book/src/introduction.md). Chapters:

- [Your first desktop session](book/src/first-session.md), [Troubleshooting](book/src/troubleshooting.md)
- [Routing lab](book/src/route-lab.md), [Server verification](book/src/operator-checklist.md)
- [Install](book/src/install.md), [Quick start](book/src/quick-start.md),
  [Configuration](book/src/configuration.md), [Diagnostics](book/src/diagnostics.md)
- [Routing and DNS](book/src/routing-and-dns.md), [Operations](book/src/operations.md),
  [Release process](book/src/release.md)
- [Desktop client](book/src/desktop.md),
  [Desktop distribution and signing](book/src/desktop-distribution.md),
  [Design tokens and theme packs](book/src/design-tokens.md)
- [Optimizer and Gaming](book/src/gaming.md), [Mobile bindings](book/src/mobile.md),
  [QUIC transport](book/src/quic.md), [Editors](book/src/editors.md)
- [Architecture](book/src/architecture.md)

### Specs, task ledgers and research dossier

| Document | Scope |
| --- | --- |
| [`specs/desktop-client/specs.md`](specs/desktop-client/specs.md) + [`specs/desktop-client/a11y-validation.md`](specs/desktop-client/a11y-validation.md), [`security-review.md`](specs/desktop-client/security-review.md) | Desktop client architecture, screens/flows, settings inventory, accessibility and security boundaries |
| [`specs/tun-transparency/specs.md`](specs/tun-transparency/specs.md) + [`task/tun-transparency/tasks.md`](task/tun-transparency/tasks.md) | Flow ledger, attribution, Connections/Routing System, cross-platform TUN, secret reveal/transparency roadmap |
| [`specs/windows-support/specs.md`](specs/windows-support/specs.md) + [`task/windows-support/tasks.md`](task/windows-support/tasks.md) | Windows 10 1809+/Windows 11 runtime gate, helper/Wintun/WFP, named-pipe IPC, native VPN plug-in feasibility, widgets/packaging, verification matrix |
| [`specs/post-quantum-cryptography/specs.md`](specs/post-quantum-cryptography/specs.md) + [`task/post-quantum-cryptography/tasks.md`](task/post-quantum-cryptography/tasks.md) | PQ threat model, hybrid KEX/signatures, TLS/QUIC/VLESS encryption, rollout policy and tips |
| [`../examples/specs/full-core-spec/`](../examples/specs/full-core-spec/) | Research dossier and original build plan: [README](../examples/specs/full-core-spec/README.md), [brief](../examples/specs/full-core-spec/00-brief.md), [blueprint](../examples/specs/full-core-spec/85-implementation-blueprint.md), [roadmap](../examples/specs/full-core-spec/84-roadmap.md), [task catalog](../examples/specs/full-core-spec/87-task-catalog.md), [compatibility/upstream](../examples/specs/full-core-spec/80-compatibility-and-upstream.md), [synthesis](../examples/specs/full-core-spec/90-synthesis.md), [sources](../examples/specs/full-core-spec/91-sources.md) |
| [`goals/connect-reality-xhttp.md`](goals/connect-reality-xhttp.md) | Recorded VLESS + REALITY + XHTTP live acceptance run and explicit limits |
| [`p11-reality-server-decision.md`](p11-reality-server-decision.md), [`p2-exit-gate.md`](p2-exit-gate.md), [`security-review.md`](security-review.md) | Deferred server-side REALITY, P2 exit evidence, security review |

### Architecture decision records (`spec/adr/`)

[`spec/adr/TEMPLATE.md`](../spec/adr/TEMPLATE.md) is the template; the digest is
in [DECISIONS.md](DECISIONS.md). Records:

- Foundations: [0001 language](../spec/adr/0001-language.md),
  [0002 repository layout](../spec/adr/0002-repository-layout.md),
  [0003 config format](../spec/adr/0003-config-format.md),
  [0004 routing engine](../spec/adr/0004-routing-engine.md),
  [0005 SQLite control plane](../spec/adr/0005-sqlite-control-plane.md),
  [0009 config→route analysis](../spec/adr/0009-config-depends-on-route.md),
  [0010 bundled SQLite](../spec/adr/0010-bundled-sqlite.md),
  [0016 Tauri desktop](../spec/adr/0016-tauri-desktop.md)
- Crypto/TLS/transport: [0006 crypto provider](../spec/adr/0006-crypto-provider.md),
  [0007 TLS deferral (superseded)](../spec/adr/0007-tls-provider.md),
  [0011 ML-DSA-65 pqv](../spec/adr/0011-ml-dsa-65-pqv.md),
  [0012 pure-Rust TLS 1.3 client](../spec/adr/0012-pure-rust-tls-client.md),
  [0013 smoltcp TCP](../spec/adr/0013-smoltcp-tcp-termination.md),
  [0014 QUIC](../spec/adr/0014-quic-transport.md),
  [0015 REALITY/XHTTP wire compatibility](../spec/adr/0015-reality-xhttp-wire-compatibility.md),
  [0017 subscription HTTP](../spec/adr/0017-daemon-subscription-http.md),
  [0018 userspace UDP relay](../spec/adr/0018-userspace-udp-relay.md)
- Control/observation/serve: [0019 server outbound registry/egress](../spec/adr/0019-server-outbound-registry-and-egress.md),
  [0020 flow spans and EventLog mirror](../spec/adr/0020-flow-spans-and-eventlog-mirror.md)
- Platforms: [0008 Linux network CLI](../spec/adr/0008-linux-network-cli.md),
  [0021 native macOS surfaces](../spec/adr/0021-native-macos-surfaces.md),
  [0022 native macOS profile](../spec/adr/0022-native-macos-profile.md),
  [0023 Linux distribution integration](../spec/adr/0023-linux-distribution-integration.md),
  [0024 Windows platform integration](../spec/adr/0024-windows-platform-integration.md),
  [0030 Portable AppImage candidate](../spec/adr/0030-portable-appimage-candidate.md),
  [0031 Download-page update feed](../spec/adr/0031-download-page-update-feed.md)

### Diagrams and generated contracts

- Editable diagrams: [`diagrams/system-overview.excalidraw.json`](diagrams/system-overview.excalidraw.json)
  + [metadata](diagrams/system-overview.metadata.md),
  [`diagrams/connection-lifecycle.excalidraw.json`](diagrams/connection-lifecycle.excalidraw.json)
  + [metadata](diagrams/connection-lifecycle.metadata.md),
  [`diagrams/windows-support.excalidraw.json`](diagrams/windows-support.excalidraw.json),
  [`diagrams/post-quantum-cryptography.excalidraw.json`](diagrams/post-quantum-cryptography.excalidraw.json).
- Generated contracts (do not hand-edit):
  [`spec/schema/config.schema.json`](../spec/schema/config.schema.json),
  [`spec/schema/route-trace.schema.json`](../spec/schema/route-trace.schema.json),
  [`spec/schema/monitoring-event.schema.json`](../spec/schema/monitoring-event.schema.json),
  [`spec/openapi/openapi.json`](../spec/openapi/openapi.json),
  [`ui/tokens/dist/tokens.css`](../ui/tokens/dist/tokens.css),
  [`ui/shared/api.d.ts`](../ui/shared/api.d.ts),
  [`bindings/generated/`](../bindings/generated/).
- Man pages: [`man/man1/ordonnanz.1`](man/man1/ordonnanz.1),
  [`man/man1/ordonnanz-mcp.1`](man/man1/ordonnanz-mcp.1),
  [`man/man8/ordonnanzd.8`](man/man8/ordonnanzd.8),
  [`man/man8/ordonnanz-helper.8`](man/man8/ordonnanz-helper.8),
  [`man/man8/ordonnanz-server.8`](man/man8/ordonnanz-server.8).

### Component and test guides

- [`../ui/desktop/README.md`](../ui/desktop/README.md),
  [`../ui/panel/README.md`](../ui/panel/README.md)
- [`../bindings/README.md`](../bindings/README.md),
  [`../bindings/android/README.md`](../bindings/android/README.md),
  [`../bindings/ios/README.md`](../bindings/ios/README.md)
- [`../editors/README.md`](../editors/README.md),
  [`../editors/vscode/README.md`](../editors/vscode/README.md)
- [`../packaging/openwrt/README.md`](../packaging/openwrt/README.md),
  [`../packaging/static/README.md`](../packaging/static/README.md)
- [`../tests/e2e/README.md`](../tests/e2e/README.md),
  [`../tests/conformance/README.md`](../tests/conformance/README.md),
  [`../tests/fixtures/README.md`](../tests/fixtures/README.md)
- [`../skills/ordonnanz-agent/SKILL.md`](../skills/ordonnanz-agent/SKILL.md)
- [`../AGENTS.md`](../AGENTS.md), [`../SECURITY.md`](../SECURITY.md),
  [`../CHANGELOG.md`](../CHANGELOG.md)

## The short answer on core compatibility

- **The product runs its own core.** Protocol framing, transports, the routing
  and DNS engine, leak invariants/probes, config checker/LSP, control plane and
  platform adapters live in this workspace in Rust. Audited libraries are reused
  for crypto primitives, TLS/QUIC plumbing, SQLite, HTTP, CLI/LSP, FFI and UI.
- **Existing cores are reference implementations, not runtime dependencies.**
  They are pinned under the research dossier/`tests/conformance/oracles.json`
  for differential tests, and are kept out of shipped artifacts. The reasons are
  in [COMPATIBILITY.md](COMPATIBILITY.md): product ownership of the routing/DNS/
  leak/control contract, data-only import security, licence/provenance control,
  memory/portability constraints, and the need for honest per-feature evidence.
- **"Compatibility" means working with foreign inputs and wire protocols**, not
  linking a foreign core: supported subsets of sing-box/Xray JSON, `wg-quick`,
  share links and protocol wire formats, with explicit loss reports and accepted
  limitations. Live reference-oracle interop is claimed only where a recorded run
  exists (see [ADR-0015](../spec/adr/0015-reality-xhttp-wire-compatibility.md)
  and [`goals/connect-reality-xhttp.md`](goals/connect-reality-xhttp.md)); most
  live oracle/device checks remain environment-gated.

## Source-of-truth hierarchy and maintenance

1. **Code and tests** in `crates/`, `apps/`, `ui/`, `bindings/`, `editors/`,
   `tools/xtask/` and `tests/`.
2. **Generated contracts** from that source: schema, OpenAPI, tokens, bindings,
   API types. Change the source and regenerate with `cargo xtask`.
3. **ADRs and specs** for decisions and scope; the research dossier is read-only
   reference and is not edited for product changes.
4. **Book and project guides** explain and connect them; this hub maps the
   paths.

When code and prose differ, the code/generated contract wins and the prose should
be corrected. Do not hand-edit generated files. For user-visible changes update
`CHANGELOG.md` and the matching book page; for boundary/decision changes add or
supersede an ADR; for new flows/screens update this hub, `FLOWS.md`/`UI-MAP.md`
and the relevant book page.

Local documentation checks (none of these are a substitute for the project
gate):

```bash
cargo xtask check --strict
cargo xtask package --check
npm --prefix ui/desktop run test:all
npm --prefix ui/panel test
tests/e2e/docker-linux.sh   # Linux-only container suite
```

The docs hub was verified by resolving every relative Markdown link in
`docs/README.md`, `docs/IMPLEMENTATION.md`, `docs/FLOWS.md`,
`docs/COMPATIBILITY.md`, `docs/DECISIONS.md` and `docs/UI-MAP.md`, and by
structurally validating the two new Excalidraw diagrams; visual/browser and
mdBook rendering were not run in this check.
