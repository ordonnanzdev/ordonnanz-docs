# Implementation map

This is the single entry point to what is implemented in the workspace, where
each capability lives, and which entry point reaches it. It covers the stack from
the shared library core to the desktop UI, CLI/TUI, mobile bindings, editors and
packaging. It is a map, not a duplicate manual: detailed behaviour lives in the
linked book chapters, specs and generated contracts.

> **Verification note.** This map is derived from the current source tree, the
> project instruction files and the recorded docs. It does not re-run the test
> suites. The local gate is `cargo xtask check --strict`; Linux TUN/helper suites
> run in the container harness; UI checks require Node; signed builds, store
> packages, on-device tunnel runs and live reference-oracle interop are
> environment/credential-gated (see [Verification and limits](#verification-and-limits)).

## System at a glance

```text
                      +-------------------------------------+
                      |  apps/ordonnanz-desktop (Tauri 2)   |
                      |  ui/desktop (React 19) + Core page  |
                      +------------------+------------------+
                                         | bridge / control endpoint
                                         v
+----------------+          +-----------------------------+          +-----------------------+
| apps/          |  /v1     | apps/ordonnanz-daemon       |  helper  | apps/ordonnanz-helper |
| ordonnanz-cli  +--------->| profile store, runtime,     +--------->| privileged TUN/route  |
| CLI + TUI      |          | flow ledger, local proxy,   |   IPC    | firewall/DNS/proxy    |
+----------------+          | control API, NE/TUN/session |          +-----------+-----------+
                            +--------------+--------------+                      |
                                           |                                     v
               +---------------------------+------------------------+      OS network state
               |                           |                        |      (utun / TUN / Wintun,
               v                           v                        v       nftables/PF/WFP, DNS)
       ordonnanz-client-core        ordonnanz-route           ordonnanz-dns
       (flows, netstack, NAT,       (rules, rule-sets,        (resolver catalog,
        proxies, DNS server,         server router, hot        blocklists, DoH,
        leaks, probes)               swap, trace)              per-country policy)
               \                           |                        /
                +----------> ordonnanz-protocols <--- ordonnanz-transport
                             (framing: VLESS, VMess,     (TLS/REALITY, QUIC,
                              Trojan, SS2022,             XHTTP, WS, gRPC,
                              WireGuard, Hysteria2,       HTTPUpgrade)
                              TUIC, AnyTLS, mKCP, mux)
                                           |
                                           v
                                    ordonnanz-core
                         (shared vocabulary, crypto facade, ids,
                          targets, time, errors)
```

Adjacent surfaces:

```text
apps/ordonnanz-server  -- HTTP API + SQLite + inbounds -> ordonnanz-server-core,
                          ordonnanz-route, ordonnanz-protocols, ordonnanz-control
apps/ordonnanz-mcp     -- MCP tools over the control/agent layer
apps/ordonnanz-bindgen -- UniFFI binding generation from ordonnanz-mobile
crates/ordonnanz-lsp   -- edits/check language server used by editors/
bindings/              -- generated Swift/Kotlin bindings + Android/iOS apps
ui/panel               -- server control panel (React 19 + Vite)
tools/xtask            -- codegen, checks, packaging, release and cleanup
```

The dependency direction is enforced: `core <- protocols <- transport`, with
`route`/`dns`/`client-core`/`server-core` above them; only `apps/*` may depend on
`ordonnanz-platform` or another app; crate source does not read process
environment variables. See [`docs/book/src/architecture.md`](book/src/architecture.md)
and [`AGENTS.md`](../AGENTS.md).

Editable diagram: [`docs/diagrams/system-overview.excalidraw.json`](diagrams/system-overview.excalidraw.json)
(validated structurally; open with a local Excalidraw-compatible editor or drag
it into excalidraw.com only when the material is authorized for upload).

## Workspace inventory

### Library crates (`crates/`, 17 crates)

| Crate | What it owns | Main source paths | Read more |
| --- | --- | --- | --- |
| `ordonnanz-core` | Shared errors, IDs, time, target/address vocabulary and crypto facade | `crates/ordonnanz-core/src/` | [Architecture](book/src/architecture.md) |
| `ordonnanz-protocols` | Native protocol codecs: address, VLESS, VMess, Trojan, Shadowsocks 2022, WireGuard, Hysteria2, TUIC, AnyTLS, mKCP, mux, Vision, REALITY helpers | `crates/ordonnanz-protocols/src/` | [Architecture](book/src/architecture.md), [QUIC](book/src/quic.md) |
| `ordonnanz-transport` | Client TLS 1.3/REALITY, QUIC, XHTTP stream-one, WebSocket, HTTPUpgrade, gRPC framing/streams | `crates/ordonnanz-transport/src/` | [Architecture](book/src/architecture.md), [QUIC](book/src/quic.md) |
| `ordonnanz-route` | First-match rule model/matcher, geosite/geoip/rule-set import, hot router, server router, trace | `crates/ordonnanz-route/src/` | [Routing and DNS](book/src/routing-and-dns.md) |
| `ordonnanz-dns` | Resolver catalog, split DNS policy, DoH, blocklist profiles/audit, DNS cases | `crates/ordonnanz-dns/src/` | [Routing and DNS](book/src/routing-and-dns.md) |
| `ordonnanz-config` | Lossless JSONC CST/parser, schema, validation, diagnostics, formatting, migrations, templates, share-link and foreign-config import, leak analysis | `crates/ordonnanz-config/src/` | [Configuration](book/src/configuration.md), [Diagnostics](book/src/diagnostics.md) |
| `ordonnanz-client-core` | Client profiles/subscriptions, outbound composition, TUN seam, flow loop/netstack, NAT, UDP datagrams, splice, local DNS server, leak probes, snapshots | `crates/ordonnanz-client-core/src/` | [Architecture](book/src/architecture.md), [Routing and DNS](book/src/routing-and-dns.md) |
| `ordonnanz-server-core` | Server engine: inbound session/AEAD flow, TCP termination/relay, quotas and counters | `crates/ordonnanz-server-core/src/` | [Operations](book/src/operations.md) |
| `ordonnanz-control` | SQLite migrations/store, generations, typed clients/inbounds, auth/tokens/sessions/CSRF, rate limiting, audit, backups, subscriptions, server routing policy, accounting, daemon control API backend | `crates/ordonnanz-control/src/` | [Operations](book/src/operations.md), [OpenAPI](../spec/openapi/openapi.json) |
| `ordonnanz-observe` | Redaction, metrics, monitoring events, flow ledger contract, spans | `crates/ordonnanz-observe/src/` | [Architecture](book/src/architecture.md) |
| `ordonnanz-platform` | Platform seam and implementations: Linux (TUN, resolver, system proxy, network), macOS (utun/PF/Network Extension), Windows (Wintun/PowerShell helper primitives), OpenWrt, helper client, attribution adapters | `crates/ordonnanz-platform/src/` | [Architecture](book/src/architecture.md), [Desktop distribution](book/src/desktop-distribution.md) |
| `ordonnanz-ipc` | Helper IPC framing/envelopes | `crates/ordonnanz-ipc/src/` | [Operations](book/src/operations.md) |
| `ordonnanz-lsp` | LSP features: incremental sync, diagnostics, completion/hover, code actions, symbols, semantic tokens | `crates/ordonnanz-lsp/src/` | [Editors](book/src/editors.md) |
| `ordonnanz-agent` | Agentic evaluation/selection and policy helpers | `crates/ordonnanz-agent/src/` | [Architecture](book/src/architecture.md) |
| `ordonnanz-gaming` | Gaming discovery, measurement, modes, NAT, pause and profile helpers | `crates/ordonnanz-gaming/src/` | [Gaming mode](book/src/gaming.md) |
| `ordonnanz-mobile` | UniFFI-facing mobile boundary | `crates/ordonnanz-mobile/src/` | [Mobile bindings](book/src/mobile.md) |
| `ordonnanz-testkit` | Local probe servers and conformance helpers | `crates/ordonnanz-testkit/src/`, `tests/` | [Architecture](book/src/architecture.md) |

### Applications (`apps/`, 7 apps)

| App | Binary | Responsibility | Key source | Entry points |
| --- | --- | --- | --- | --- |
| `ordonnanz-cli` | `ordonnanz` | User/operator CLI: config checking, formatting, migrations, templates, route explain, link import, paths, resolver/route policy, LSP stdio, daemon control, completions, version and TUI dashboard | `apps/ordonnanz-cli/src/{main,daemon_cli,dns_cli,paths,tui}.rs` | `ordonnanz <subcommand>`; routes in [CLI/TUI](#cli-and-tui) |
| `ordonnanz-daemon` | `ordonnanzd` | Client daemon: control socket, profile store, runtime/session orchestration, helper/TUN/NE drivers, local proxy, DNS, routing logs, traffic ledger, tests, attribution, import/orphan detection, subscriptions | `apps/ordonnanz-daemon/src/` | `ordonnanzd serve` / `ordonnanzd up`; routes in [Control API](#control-api-surfaces) |
| `ordonnanz-helper` | `ordonnanz-helper` | Privileged helper: TUN device, routes, firewall/drop ordering, DNS capture, permitted marks, OS proxy/resolver operations | `apps/ordonnanz-helper/src/{linux,macos,windows}.rs` | platform service/socket; see [Operations](book/src/operations.md) |
| `ordonnanz-server` | `ordonnanz-server` | Server control API, SQLite migrations, inbound listeners, token/backup operations | `apps/ordonnanz-server/src/{main,control}.rs` | `serve`, `check`, `token`, `backup`, `restore`; routes in [Server API](#server-api) |
| `ordonnanz-desktop` | `ordonnanz-desktop` | Tauri 2 host: typed bridge, daemon supervision, core install/PATH, deep links, tray, updater, native macOS surfaces/signing, NE host | `apps/ordonnanz-desktop/src/` | native commands in [Desktop bridge](#desktop-host-and-bridge) |
| `ordonnanz-mcp` | `ordonnanz-mcp` | MCP server/tools over the control and agent surface | `apps/ordonnanz-mcp/src/main.rs` | MCP stdio; see [Architecture](book/src/architecture.md) |
| `ordonnanz-bindgen` | `ordonnanz-bindgen` | Binding generator entry point | `apps/ordonnanz-bindgen/src/main.rs` | `cargo xtask bindings` |

### UI, bindings and editors

| Surface | Stack and source | What exists | Read more |
| --- | --- | --- | --- |
| Desktop webview | React 19 + TypeScript + Vite, `ui/desktop/src/` | 14 screens in four navigation groups, theme packs/system appearance, RTL/i18n, shortcuts, connection modes, routing editor, system map, DNS, core installer, diagnostics, monitoring, accessibility tests | [Desktop client](book/src/desktop.md), [UI map](UI-MAP.md) |
| Server panel | React 19 + TypeScript + Vite, `ui/panel/` | Token sign-in, inbounds, clients, stats; consumes `ui/shared/api.d.ts` | [Operations](book/src/operations.md) |
| Shared API types | `ui/shared/api.d.ts` | Generated from OpenAPI (`npm run api:types` in `ui/panel`) | [Operations](book/src/operations.md) |
| Design tokens | `ui/tokens/tokens.json`, `ui/tokens/contrast.json`, generated `ui/tokens/dist/tokens.css` | Palette, type, spacing, radius, motion, theme packs, contrast data; themed scrollbars; shared by desktop and panel | [Design tokens](book/src/design-tokens.md) |
| Mobile bindings/apps | `bindings/`; generated `bindings/generated/swift/`; Android Compose app in `bindings/android/`; iOS SwiftUI/NEPacketTunnelProvider in `bindings/ios/` | UniFFI boundary from `ordonnanz-mobile`, native shells, contract tests | [Mobile bindings](book/src/mobile.md) |
| Editors | `editors/vscode/`, `editors/nvim/` | Thin clients launching `ordonnanz lsp` | [Editors](book/src/editors.md) |
| Agent skill | `skills/ordonnanz-agent/SKILL.md` | Project procedure skill for agents | [Architecture](book/src/architecture.md) |

## Entry points and paths

### CLI and TUI

`ordonnanz` subcommands (from `apps/ordonnanz-cli/src/main.rs`):

| Command | Purpose |
| --- | --- |
| `check` | Parse and validate config; human, JSON or SARIF output; exit codes distinguish invalid vs unreadable |
| `fmt` | Rewrite in canonical form while preserving comments |
| `migrate` | Migrate a config to the current `config_version` |
| `template` | List or print shipped templates |
| `explain` | Trace route decisions against the shared matcher |
| `import` | Import a share link into a canonical profile and report losses |
| `paths` | Print XDG path table/search order |
| `dns` | Resolver catalog list and measurement |
| `route` | Update persisted split-routing policy |
| `lsp` | Serve LSP over stdio |
| `status`, `up`, `down`, `apply`, `profile list`, `logs`, `probe`, `events` | Query/control the running daemon over its control endpoint |
| `completions` | Bash/Zsh/Fish completion generation |
| `tui` | Terminal dashboard over the daemon control socket |
| `version` | Build version |

TUI (`apps/ordonnanz-cli/src/tui.rs`) has four tabs — Dashboard, Profiles,
Connections, Logs — plus modal confirm/details/help views. It uses the shared
shortcut grammar (`settings.shortcuts`, desktop and `tui.*` actions), ignores
bindings while a modal/input is active, keeps `Ctrl+C` as quit, and has its own
tests. Details: [Operations](book/src/operations.md) and
[Desktop client](book/src/desktop.md#keyboard-shortcuts-and-the-shortcuts-page).

### Daemon and desktop state paths

Default XDG paths are documented in `docs/book/src/operations.md`:

| Purpose | Default |
| --- | --- |
| User config | `~/.config/ordonnanz/config.toml` |
| Profiles directory | `~/.config/ordonnanz/profiles` |
| State directory | `~/.local/state/ordonnanz` |
| Cache | `~/.cache/ordonnanz` |
| Control socket | `$XDG_RUNTIME_DIR/ordonnanz/control.sock`, falling back to `~/.local/state/ordonnanz/run/control.sock` |
| Windows control endpoint | owner-DACL named pipe `\\.\pipe\ordonnanz-control-<sanitized-user-scope>` |
| Server SQLite default | `$XDG_STATE_HOME/ordonnanz/control.db` (`--database` overrides) |
| Daemon persisted state | `daemon-state.json` inside the state directory (mode `0600`, atomic write; corrupt file backed up as `daemon-state.corrupt.json`) |
| Subscription seed | `subscriptions.json` inside the state directory |
| Rule-set runtime dir | `<state_dir>/rule-sets` |
| Desktop core record | `core.pid` and `core.reconnect.json` beside the control socket (mode `0600`) |

Desktop-managed daemon startup/supervision is in `apps/ordonnanz-desktop/src/core.rs`;
the daemon control backend and state machine are in
`apps/ordonnanz-daemon/src/control.rs` and `crates/ordonnanz-control/src/daemon.rs`.
The control API is local-only: Unix socket mode `0600` or owner-ACL named pipe;
remote HTTP is the separate server product (`ordonnanz-server`), not the daemon.

### Connection modes and platform surfaces

Modes accepted by the daemon (`connection.mode`) are `tun`,
`tun+system-proxy`, `tun+local-proxy`, `system-proxy`, `local-proxy`,
`optimizer` (Optimizer only: helper TUN capture with all flows direct, local DNS
optimization and packet priority, no VPN profile or server) and `native`
(macOS Network Extension when available). Capability checks and plain
language gating live in `apps/ordonnanz-daemon/src/control.rs` and
`ui/desktop/src/connectionModes.ts`; the full flow is in [FLOWS.md](FLOWS.md).

| Platform | Standard TUN | OS system proxy | Local mixed proxy | Native VPN profile | Native UI surfaces |
| --- | --- | --- | --- | --- | --- |
| macOS | helper utun/PF/DNS capture | macOS networksetup snapshot/restore | yes | signed Network Extension system extension (gated) | WidgetKit/Control Center/menu bar/App Intents |
| Linux (systemd/OpenRC) | helper nftables + TUN; distro resolver integration | GNOME/KDE gsettings (runtime detected) | yes | — | tray/window; distro-aware settings |
| Windows 10 1809+/11 | helper service/Wintun; WFP hardening work is roadmap-gated where not shipped | WinINET/system proxy work is roadmap-gated where not shipped | yes (helper service runtime) | packaged VPN plug-in only behind feasibility gate | tray panel; Windows 11 widgets provider planned/gated |
| OpenWrt | netifd/procd + nftables/package | — | — | — | — |
| Android/iOS | native shells around UniFFI core | — | — | iOS `NEPacketTunnelProvider` | native apps |

For what is implemented now versus roadmap/gated per platform, read
[`docs/specs/windows-support/specs.md`](specs/windows-support/specs.md),
[`docs/specs/tun-transparency/specs.md`](specs/tun-transparency/specs.md),
[`docs/specs/desktop-client/specs.md`](specs/desktop-client/specs.md) and
[`docs/book/src/desktop-distribution.md`](book/src/desktop-distribution.md).

### Control API surfaces

The daemon control API is implemented in
`crates/ordonnanz-control/src/daemon.rs` (`dispatch`), with the daemon-specific
backend in `apps/ordonnanz-daemon/src/control.rs`. Desktop reaches it through
`apps/ordonnanz-desktop/src/bridge.rs`; the CLI uses `DaemonClient`.

| Area | Endpoints |
| --- | --- |
| Status/connect | `GET /v1/status`, `POST /v1/up`, `POST /v1/down`, `POST /v1/apply`, `POST /v1/probe` |
| Profiles/subscriptions | `GET /v1/profiles`, `PUT /v1/profiles/{name}`, `POST /v1/profiles/check`, `POST /v1/profiles/format`, `POST /v1/profiles/import`, `GET /v1/profiles/{name}/export`, `GET/POST /v1/profiles/groups`, `POST /v1/profiles/{name}/group`, `GET/POST /v1/subscriptions`, `PUT /v1/subscriptions/{name}`, `DELETE /v1/subscriptions/{name}`, `POST /v1/subscriptions/{name}/update`, `POST /v1/subscriptions/{name}/cancel` |
| Settings/backups | `GET/PUT /v1/settings`, `POST /v1/settings/reset`, `GET/POST /v1/settings/backup`, `POST /v1/settings/restore`, `GET /v1/settings/capabilities` |
| Traffic/connections | `GET /v1/traffic`, `GET /v1/traffic/usage`, `GET /v1/connections`, `GET /v1/spans`, streaming `/v1/stream/{status,traffic,connections,spans,logs,events}` |
| Routing/DNS | `GET /v1/routing/config`, `GET /v1/routing/bypass/catalog`, `POST /v1/routing/bypass`, `POST /v1/routing/bypass/jobs`, `GET /v1/routing/bypass/jobs/{id}`, `GET /v1/routes/resolve`, `GET /v1/routes/trace`, `POST /v1/outbounds/test`, `GET /v1/dns`, `POST /v1/dns/query`, `POST /v1/dns/flush` |
| Network map/import | `GET /v1/network/map`, `GET /v1/import/sources`, `POST /v1/import/clients`, `GET /v1/system/monitoring`, `GET /v1/proxy` |
| Tests | `GET/POST /v1/tests`, `GET /v1/tests/{id}`, `POST /v1/tests/{id}/cancel` |
| Logs/events | `GET /v1/logs`, `GET /v1/routing/logs`, `GET /v1/events`, `POST /v1/logs/clear`, `POST /v1/routing/logs/clear`, `POST /v1/events/clear` |
| Network Extension | `POST /v1/ne/attach` |

All paths are local control endpoints (owner-only socket/pipe); there is no
daemon HTTP bearer auth layer. The bridge applies path allowlisting and
structured/redacted errors. Full request/response semantics and examples are in
[`docs/book/src/operations.md`](book/src/operations.md) and the pinned contract
fixture `tests/fixtures/daemon/control-api.json`.

### Server API

Implemented by `ordonnanz-control::api` and started by `apps/ordonnanz-server`:

| Surface | Endpoints |
| --- | --- |
| Public probes | `GET /healthz`, `GET /metrics`, `GET /docs`, `GET /docs/openapi.json` |
| Auth/identity | `POST /api/login`, `POST /api/logout`, `GET /api/me` |
| Clients/inbounds/stats | `GET/POST /api/v1/inbounds`, `DELETE /api/v1/inbounds/{tag}`, `GET/POST /api/v1/clients`, `PUT/DELETE /api/v1/clients/{email}`, `POST /api/v1/clients/{email}/rotate`, `GET /api/v1/stats`, `GET /api/v1/stats/clients`, `GET /api/v1/stats/online`, `GET /api/v1/accounting/export` |
| Generations/routing | `GET /api/v1/generations/current`, `POST /api/v1/generations/{id}/activate`, `GET/PUT /api/v1/routing` |
| Subscription feed | `GET /sub/{sub_id}` (capability URL; no bearer token) |

Bearer tokens carry `read`/`write` scopes; cookie sessions use CSRF headers.
Server commands and backup/restore are documented in
[`docs/book/src/operations.md`](book/src/operations.md). Generated OpenAPI lives
at [`spec/openapi/openapi.json`](../spec/openapi/openapi.json).

### Desktop host and bridge

`apps/ordonnanz-desktop/src/bridge.rs` exposes typed Tauri commands over the
daemon control API:

- `bridge_execute`, `daemon_status`, `daemon_up`, `daemon_down`, `daemon_apply`,
  `daemon_profiles`, `daemon_resolve_route`, `daemon_dns_status`,
  `daemon_dns_flush`, `daemon_probe`, `daemon_logs`, `daemon_routing_logs`,
  `daemon_events`;
- core/integration commands: `core_install_status`, `core_install_core`,
  `core_configure_path`, `native_extension_*`, `native_profile_*`,
  `native_signing_*`, `native_install_tun_helper`, `native_open_*`,
  `native_request_local_network_permission`, `native_choose_widget_icon`;
- window/lifecycle/deep links handled in `apps/ordonnanz-desktop/src/main.rs`,
  `core.rs`, `deep_link.rs`, `instance.rs`; native surface/signing code in
  `native_surfaces.rs`, `macos_surfaces_agent.rs`, `signing.rs`.

Capabilities are intentionally minimal (`capabilities/default.json` grants
`core:default` only, no filesystem/shell/HTTP/process permissions); the webview
polls the daemon through the typed bridge. UI screen-to-API mapping is in
[UI-MAP.md](UI-MAP.md). Bridge types/contract are mirrored in
`ui/desktop/src/bridge/` and `ui/desktop/src/bridge/bridge-contract.json`.

## Generated artifacts and source-of-truth boundaries

| Artifact | Source of truth | Regenerate with |
| --- | --- | --- |
| `spec/schema/config.schema.json` (+ example) | Rust config model in `ordonnanz-config` | `cargo xtask schema` |
| `spec/schema/route-trace.schema.json` | `ordonnanz-route::trace` | `cargo xtask schema` |
| `spec/schema/monitoring-event.schema.json` | `ordonnanz-observe` | `cargo xtask schema` |
| `spec/openapi/openapi.json` | `ordonnanz-control::api` annotations | `cargo xtask openapi` |
| `ui/tokens/dist/tokens.css` | `ui/tokens/tokens.json` + `contrast.json` | `cargo xtask tokens` |
| `bindings/generated/*` | UniFFI definitions in `ordonnanz-mobile` | `cargo xtask bindings` |
| `ui/shared/api.d.ts` | OpenAPI document | `npm --prefix ui/panel run api:types` (after openapi) |

Do not hand-edit generated outputs; edit the source and regenerate. Details:
[`README.md`](../README.md#generated-artifacts) and
[`docs/book/src/design-tokens.md`](book/src/design-tokens.md).

## Verification and limits

| Layer | How it is checked | Status framing |
| --- | --- | --- |
| Rust workspace | `cargo xtask check --strict` (fmt, clippy warnings denied, tests, artifact drift, layering/environment scan, cargo-deny when available) | Local gate documented in README/AGENTS |
| UI | `npm --prefix ui/desktop run test:all`; `npm --prefix ui/panel test`; panel `npm run test:e2e`; `cargo test -p ordonnanz-desktop` | Requires Node |
| Linux TUN/helper/firewall/netns | `tests/e2e/docker-linux.sh` (with `/dev/net/tun`, `CAP_SYS_ADMIN`; TUN test is `#[ignore]` by default and selected with `-- --include-ignored`) | Runs in container/CI, not on a macOS host |
| Server/CLI/daemon integration | Crate integration tests in `apps/*/tests/`, fixtures in `tests/fixtures/` | Part of the gate where the target supports it |
| Reference-oracle conformance | `tests/conformance/` + `tests/conformance/oracles.json` | Binary presence via env vars; live interop is CI/credential-gated and not claimed from local checks |
| Desktop packaging/signing | `cargo xtask package --check`, `macos-setup`/signing workflow with user's own credentials, `release --dry-run` | Signing/notarization/store builds need external credentials; never claimed from a host check |
| Mobile/editors | Android Gradle/Swift tests and LSP tests exist; real device/editor hosts vary | See [Mobile](book/src/mobile.md) and [Editors](book/src/editors.md) |

Known honest limits (see README/AGENTS and linked specs):

- Live reference-oracle interop for protocols is not proven by the host check;
  ADR-0015 and `docs/goals/connect-reality-xhttp.md` record the one live
  REALITY/XHTTP acceptance run and its scope.
- Signed/notarized macOS extension/provider, store packages, Windows VM/device
  runs and emulator tunnel sessions depend on external hardware/credentials.
- Non-direct server outbound transports are not implemented; only `direct` is
  accepted today ([Operations](book/src/operations.md)).
- Windows/macOS/Linux parity work is tracked in specs and the local board; the
  existing baseline primitives are not the same as a completed live device
  verification.

## Where to change what

| If you are changing… | Start here | Then update |
| --- | --- | --- |
| Config syntax/semantics | `crates/ordonnanz-config/src/` | schema via `cargo xtask schema`, fixtures, [Configuration](book/src/configuration.md), [Diagnostics](book/src/diagnostics.md) |
| Protocol framing or transport | `crates/ordonnanz-protocols/`, `crates/ordonnanz-transport/` | fixtures under `tests/fixtures/`, [Architecture](book/src/architecture.md), relevant ADR |
| Routing/DNS behavior | `crates/ordonnanz-route/`, `crates/ordonnanz-dns/` | [Routing and DNS](book/src/routing-and-dns.md), trace fixtures |
| Client flow/runtime | `crates/ordonnanz-client-core/`, `apps/ordonnanz-daemon/src/` | [Architecture](book/src/architecture.md), [Operations](book/src/operations.md), daemon tests |
| Desktop UI | `ui/desktop/src/` + `apps/ordonnanz-desktop/src/bridge.rs` | `ui/desktop` tests/typecheck, [Desktop client](book/src/desktop.md), [UI map](UI-MAP.md) |
| Daemon control API | `crates/ordonnanz-control/src/daemon.rs`, `apps/ordonnanz-daemon/src/control.rs` | contract fixture `tests/fixtures/daemon/control-api.json`, desktop bridge types, docs |
| Server API/store | `crates/ordonnanz-control/`, `apps/ordonnanz-server/` | `cargo xtask openapi`, `ui/shared/api.d.ts`, [Operations](book/src/operations.md) |
| Platform backend | `crates/ordonnanz-platform/`, `apps/ordonnanz-helper/`, platform drivers | relevant ADR (0008/0021/0022/0023/0024), platform tests, container/device checks |
| Design tokens | `ui/tokens/tokens.json` | `cargo xtask tokens`, [Design tokens](book/src/design-tokens.md), contrast fixtures |
| Mobile bindings | `crates/ordonnanz-mobile/` | `cargo xtask bindings`, mobile app tests, [Mobile](book/src/mobile.md) |
| Docs/navigation | `docs/` | [Documentation hub](README.md), `docs/book/src/SUMMARY.md`, links check |

## Related reading

- [Documentation hub](README.md)
- [End-to-end flows](FLOWS.md)
- [Compatibility and core choices](COMPATIBILITY.md)
- [Decisions](DECISIONS.md)
- [UI map](UI-MAP.md)
- [Operator/developer book](book/src/introduction.md)
- [Generated config schema](../spec/schema/config.schema.json)
- [Generated OpenAPI](../spec/openapi/openapi.json)
