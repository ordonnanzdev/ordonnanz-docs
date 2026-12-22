# End-to-end flows

This page ties the implemented pieces together. Each flow names its trigger, the
code path it travels, the state or evidence it produces, and the failure branch.
For the full component inventory see [IMPLEMENTATION.md](IMPLEMENTATION.md); for
the UI screen-to-API table see [UI-MAP.md](UI-MAP.md); for the reasoning behind
the own-core and compatibility boundaries see
[COMPATIBILITY.md](COMPATIBILITY.md).

Editable overview diagrams:

- [`docs/diagrams/system-overview.excalidraw.json`](diagrams/system-overview.excalidraw.json)
  — component and decision map.
- [`docs/diagrams/connection-lifecycle.excalidraw.json`](diagrams/connection-lifecycle.excalidraw.json)
  — connect through probes, active state and teardown.

Both files are structurally validated; visual review has not been run.

---

## 1. Build, change and verification flow

**Trigger:** a developer or agent changes source, config schema, UI tokens,
bindings or docs.

```text
locate target -> read current source/neighbors -> smallest edit
      -> regenerate owned artifacts -> run targeted checks
      -> run the project gate -> update book/CHANGELOG/docs links
```

| Step | What happens | Paths |
| --- | --- | --- |
| 1. Locate | Search crates/apps/UI, read instructions and nearby pattern | `AGENTS.md`, `Cargo.toml`, `crates/`, `apps/`, `ui/` |
| 2. Edit | Keep boundaries: core has no workspace deps; protocols/transport don't know routing; client/server cores never depend on each other; only apps choose platform | [Architecture](book/src/architecture.md) |
| 3. Regenerate | Schema / OpenAPI / tokens / bindings are source-derived | `cargo xtask schema`, `openapi`, `tokens`, `bindings`; [`tools/xtask/src/generate.rs`](../tools/xtask/src/generate.rs) |
| 4. Targeted checks | Crate tests, UI tests/typecheck, fixture drift, relevant integration suite | `cargo test -p …`, `npm --prefix ui/desktop run test:all`, `npm --prefix ui/panel test` |
| 5. Local gate | fmt, clippy `-D warnings`, tests, artifact drift, layering/environment scan, deny | `cargo xtask check --strict` |
| 6. Linux-only paths | Netns/TUN/helper/firewall suites in a container | `tests/e2e/docker-linux.sh` |
| 7. Docs | Update the matching book page and `CHANGELOG.md` for user-visible change; keep doc links valid | `docs/book/src/`, `CHANGELOG.md`, this hub |

Failure branch: a failed check is new information. Fix the cause; do not edit
generated artifacts by hand or weaken a gate. External limits (signed builds,
store packages, device runs, live oracles) are recorded, not faked.

---

## 2. Desktop startup, daemon supervision and recovery flow

**Trigger:** user launches `ordonnanz-desktop`, opens it again, or closes/quits it.

```text
desktop launch
  -> single-instance check (desktop.sock)
       -> existing instance? send show/restore/focus, exit
  -> Tauri host setup (capabilities, CSP, tray/window behavior)
  -> find running managed daemon or spawn bundled ordonnanzd serve
       with control socket + probe targets + --watch-stdin
  -> wait until control socket answers GET /v1/status
  -> webview starts: GET /v1/settings, poll /v1/status (pausable when hidden)
  -> screen renders from hash route (navigation.ts)
```

| Concern | What happens | Source |
| --- | --- | --- |
| Single instance | Owner-only `desktop.sock` beside the daemon socket; a second launch sends `show` and exits; stale sockets replaced safely; deep-link launches keep the normal path | `apps/ordonnanz-desktop/src/instance.rs`, `deep_link.rs` |
| Daemon start | Host spawns sibling `ordonnanzd serve --socket …` with probe DNS/STUN/canary defaults and `--watch-stdin`; waits for the socket; legacy/mismatched probe config triggers a safe respawn | `apps/ordonnanz-desktop/src/core.rs` |
| Tray/window | Reads saved window/tray settings at startup, pushes after save/reset/restore; Close-to-tray only hides if tray initialized; startup minimized only when tray exists; window clamped to work area | `apps/ordonnanz-desktop/src/main.rs`, `ui/desktop/src/lifecycle.ts` |
| Webview boot | Loads settings once, applies appearance/locale/direction/shortcuts/window behavior; polls status and pauses when document hidden | `ui/desktop/src/App.tsx`, `polling.ts`, `themeRuntime.ts` |
| Background core | If `window.keep_core_running_in_background` is on, host writes `keep` on exit so daemon detaches and stays running; reopening attaches to the same daemon | `apps/ordonnanz-desktop/src/core.rs`, `apps/ordonnanz-daemon/src/main.rs` |
| Normal quit | Without background mode, host records active/reconnect intent in mode-`0600` `core.reconnect.json`, sends `POST /v1/down`, then SIGTERM; daemon tears down session/proxy/socket and persists idle state | `apps/ordonnanz-desktop/src/core.rs` |
| Reopen | When auto-reconnect is on and a profile was interrupted, host starts at the remembered profile; turning auto-reconnect off starts disconnected; stale system-proxy snapshots are restored | `apps/ordonnanz-desktop/src/core.rs`, `apps/ordonnanz-daemon/src/control.rs` |
| Watchdog | Closing stdin (crash/kill of host) triggers daemon teardown unless `keep` was written | `apps/ordonnanz-daemon/src/control.rs`, tests |
| Direct daemon recovery | On `serve`, loads `daemon-state.json`; corrupt state is backed up; interrupted active tunnel is not silently treated as active; stale Linux resolver/system-proxy snapshots are recovered | `apps/ordonnanz-daemon/src/control.rs`, `apps/ordonnanz-daemon/src/driver.rs` |

Failure branches: daemon unavailable → header/error state, bridge returns
structured `EUNAVAILABLE` with a hint; timeout → `ETIMEDOUT`; corrupt state → backup
file and recovery; no helper/TUN capability → mode remains disabled with a
plain-language reason.

---

## 3. Profile ingest, validation and subscription flow

**Trigger:** user adds/edits a profile, imports a share link or foreign config,
pastes a subscription URL, or runs CLI `import` / `check` / `fmt`.

### 3.1 Single profile / share-link import

```text
Profiles screen / CLI import
  -> source string: link | JSON/JSONC | foreign config | subscription body
  -> daemon POST /v1/profiles/import  OR  CLI ordonnanz import
  -> ordonnanz-config:
       share_link::import_share_link / compat::import_{singbox,xray,wg_quick}
       -> CanonicalConfig + Vec<Loss> (lossy | approximated | ignored | rejected)
       -> RootConfig (one outbound, final route pointing at it)
  -> diagnostics + loss report shown before/with save
  -> profile file written under profiles dir
  -> GET /v1/profiles lists it; POST /v1/profiles/check validates edits
```

| Stage | Details | Paths |
| --- | --- | --- |
| Ingress parser | Share links: `vless://`, `trojan://`, `ss://`, `vmess://`, `hysteria2://`/`hy2://`; foreign configs: supported subsets of sing-box JSON, Xray JSON, `wg-quick` INI | `crates/ordonnanz-config/src/share_link.rs`, `compat.rs` |
| Loss policy | Structural/formatted loss has pointer + reason; unsafe values (e.g. `insecure`, unknown flow/encryption) are rejected or reported, never silently applied; hooks/plugins stay inert | [COMPATIBILITY.md](COMPATIBILITY.md) |
| Canonical model | Shared model keeps endpoint, credential, security, transport, UDP/mux, provenance; config schema is generated from Rust types | `crates/ordonnanz-config/src/canonical.rs`, `model.rs`, `spec/schema/config.schema.json` |
| Check/format | Checker emits stable `ORD…` diagnostics with JSON Pointer; formatter preserves comments/trivia; migrations update version only | `crates/ordonnanz-config/src/{diagnostic,validate,cst,format,migrate}.rs`; [Diagnostics](book/src/diagnostics.md) |
| Save/edit/export | Profiles can be grouped, exported as link/config, edited in a modal (Normal vs Advanced JSON) with unsaved-change guard and share QR | `ui/desktop/src/screens/{ProfilesScreen,ProfileEditorDialog}.tsx`, `share.tsx`; `/v1/profiles*` |
| CLI path | `ordonnanz import <link> --output <file>` writes canonical profile; `check` returns 0/1/2 for valid/invalid/unreadable | `apps/ordonnanz-cli/src/main.rs` |

### 3.2 Subscription flow

```text
Profiles -> Add -> Add subscription (URL, interval, filters, allow_private)
  -> POST /v1/subscriptions: validate name/URL scheme/no embedded creds/interval/filter bounds
  -> fetch immediately through subscription runtime
       -> block private destinations unless allow_private
       -> bounded size/timeout/redirect handling
       -> normalize body: JSON profile | JSON array | plain/base64 share links
       -> filter by include/exclude/protocols
       -> group named after subscription; write materialized configs under state dir
  -> periodic refresh worker polls enabled subscriptions by interval (bounded worker tick)
  -> update-now / cancel / delete through /v1/subscriptions/{name}*
```

Relevant paths: `apps/ordonnanz-daemon/src/subscription_feed.rs`,
`crates/ordonnanz-client-core/src/subscriptions.rs`,
`apps/ordonnanz-daemon/src/control.rs` subscription handlers and background
worker, and `ui/desktop/src/screens/SubscriptionsPanel.tsx`.

Failure branch: fetch/parse/validation errors are stored redacted on the
subscription/profile view; the existing group is unchanged on a failed update; a
cancelled update reports it did not modify the subscription.

### 3.3 Routing configuration and bypass-rule-set flow

```text
Routing Core screen
  -> GET /v1/routing/config (active profile config + config generation)
  -> visual UI mode or JSONC mode (two-way sync, field suggestions, syntax checks)
  -> bypass/rule-set source or preset:
       POST /v1/routing/bypass (resolve) OR POST /v1/routing/bypass/jobs (background download)
       -> GET /v1/routing/bypass/jobs/{id} progress
       -> download/import rule sets -> merge into canonical rules
       -> validate -> optionally apply to runtime generation
  -> live reachability: POST /v1/outbounds/test
  -> apply document: POST /v1/apply (dry-run or commit) -> new generation
```

Paths: `ui/desktop/src/screens/RoutingScreen.tsx`,
`RoutingCoreEditor.tsx`, `RoutingOutboundDialog.tsx`,
`RoutingOutboundsTable.tsx`; `apps/ordonnanz-daemon/src/routing_bypass.rs`,
`control.rs`; `crates/ordonnanz-route/src/`; see
[Routing and DNS](book/src/routing-and-dns.md).

---

## 4. Connection bring-up and teardown flow

**Trigger:** Desktop Connection screen, CLI `ordonnanz up`, TUI connect, or
auto-reconnect. `POST /v1/up` (desktop bridge chooses the native provider path
separately when the mode is `native`).

### 4.1 Happy path (standard TUN-family or proxy-only)

| Stage | What happens | Source |
| --- | --- | --- |
| 1. Select profile | Explicit profile or remembered/single valid profile; missing profile → `EINVAL` with actionable hint | `ControlBackend::prepare_up` in `apps/ordonnanz-daemon/src/control.rs` |
| 2. Validate/load | Load profile with bypass overlay + rule-sets dir; compile runtime from router + DNS; invalid profile fails with `ORD…` diagnostics | `apps/ordonnanz-daemon/src/profile.rs`, `reload.rs`, `crates/ordonnanz-client-core` |
| 3. Start state | Session counters reset; status `starting`; event `up_starting`; persist | `mark_starting`, `status_snapshot` |
| 4a. TUN/helper path | Resolve server once and pin it; helper installs the drop guard, then routes/DNS capture/permits; daemon starts flow loop + local resolver + watcher | `activate_prepared`, `driver_session.rs`, `driver.rs` / `driver_macos.rs` / `driver_windows.rs` |
| 4b. Proxy path | Start local mixed HTTP/SOCKS5 listener; if mode uses OS proxy, snapshot and apply system proxy | `start_proxy_for`, `OsProxy::enable` in `control.rs` |
| 4c. Native macOS path | Desktop bridge starts NE provider over socket/XPC, then daemon attaches (`POST /v1/ne/attach`); provider owns tunnel session | `apps/ordonnanz-desktop/src/bridge.rs`, `ne_host.rs`, `apps/ordonnanz-daemon/src/ne_server.rs`, `ne_xpc.rs` |
| 5. Readiness | Linux and Windows require DNS, STUN and canary evidence. The macOS helper checks the server and local DNS in parallel before evaluating tunnel safeguards. A failed required check tears down the attempted session. | `driver_session.rs`, `driver_macos.rs` |
| 6. Commit | Switch active profile; set status `active` + generation; emit `up` event; persist state; metrics update | `activate_prepared` |
| 7. Visibility | The desktop polls `/v1/status` during startup and displays `startup_stage` with elapsed time. Flow ledger, traffic and connection streams update, and native surfaces refresh from the daemon snapshot. | `ui/desktop`, `/v1/stream/*` |

Failure branch: helper, proxy, OS-proxy or profile failure stops anything already
started (TUN, local proxy, OS proxy), sets status `error` with `last_exit_reason`
and an `up_failed` event, persists, and returns a structured `DaemonError`.
Assertions in `apps/ordonnanz-daemon/tests/` and container tests cover teardown.

### 4.2 Teardown flow

```text
POST /v1/down (or quit/watchdog/SIGTERM)
  -> status = stopping
  -> stop tunnel (helper teardown), disable OS system proxy / restore snapshot, stop local proxy
  -> deactivate traffic session/profile, clear runtime/DNS/outbound
  -> status = idle, emit "down" event + routing log, persist state
  -> control socket remains served (or process exits if host requested shutdown)
```

Native mode: bridge asks provider to stop, waits for status to leave `active`,
then falls back to `/v1/down` if needed (`bridge.rs::stop_network_extension`).

### 4.3 Mode/behavior matrix

| Mode | TUN/helper | Local proxy | OS system proxy | Native provider |
| --- | --- | --- | --- | --- |
| `tun` | yes | no | no | no |
| `tun+system-proxy` | yes | yes | yes | no |
| `tun+local-proxy` | yes | yes | no | no |
| `system-proxy` | no | yes | yes | no |
| `local-proxy` | no | yes | no | no |
| `native` (macOS, gated) | via NE provider | no | no | yes |

The desktop UI renders only the options for the current platform; capability
flags disable unavailable options with plain-language reasons
(`ui/desktop/src/connectionModes.ts`).

---

## 5. Data-plane flow: TUN traffic, local proxy, routing, DNS

**Trigger:** an application sends packets through TUN or connects to the local
mixed proxy; a DNS query enters the captured resolver.

```text
app -> TUN device (helper-owned) -> platform flow loop/netstack
                                         |              \
                                   TCP termination    UDP NAT/relay
                                         \              /
                                      target + metadata
                                             |
                                   Runtime route decision
                                   (first-match + final, snapshot)
                                      /       |        \
                                  direct    proxy     reject
                                    |         |          |
                              physical     VLESS +     zero-byte
                              path/permit  transport   blocked record
                                           + TLS/REALITY
                                    \         |          /
                                     FlowLedger + TrafficCounters
                                     + routing logs / spans / events
```

| Branch | Behaviour | Paths |
| --- | --- | --- |
| TUN TCP | Flow loop terminates TCP via `smoltcp` netstack per flow; forwards through routed dialer; half-close and splice handled; bounded flow table | `crates/ordonnanz-client-core/src/{netstack,flows,splice,tun}.rs`; `apps/ordonnanz-daemon/src/tun_routing.rs` |
| TUN UDP | Bounded IPv4/IPv6 UDP relay/NAT with datagram framing through VLESS association | `crates/ordonnanz-client-core/src/{datagrams,nat}.rs`, ADR-0018 |
| Local proxy | HTTP CONNECT + SOCKS5 mixed listener; each TCP target enters same route decision and ledger; admission and adaptive buffers share a byte budget derived from `connection.max_connections` | `apps/ordonnanz-daemon/src/local_proxy.rs`, `ui/desktop` Core connection limits |
| Direct | Physical-path dial with platform direct egress/binding/permit; never loops into TUN | `DirectEgress` implementations, helper permits |
| Proxy | Compose VLESS outbound with selected transport/TLS/REALITY; ping/pin server; follow selected outbound tag | `crates/ordonnanz-client-core/src/outbound.rs`, protocol/transport crates |
| XHTTP reuse | After route selection, eligible TLS stream-one flows can share HTTP/2. Each target has its own stream. Busy or closed transports can be skipped. | [Connection reuse](book/src/architecture.md#connection-reuse) |
| Reject | Connection refused/closed without dialing; recorded as zero-byte blocked flow (not active) | `route`, `local_proxy`, `FlowLedger` |
| DNS | `LocalResolver` parses queries; shared `ordonnanz-dns` pipeline chooses local vs remote/tunnel resolver from split policy; same-path fallback only; explicit rules/detour honored | `crates/ordonnanz-client-core/src/dns_server.rs`, `crates/ordonnanz-dns/`, [Routing and DNS](book/src/routing-and-dns.md) |
| Leak protection | Drop rule first; only loopback, tunnel, resolver/transport marks and explicit server permit escape; DNS capture on 53/853; IPv6 policy; physical-interface binding for direct/bypass | helper/IPC/platform modules, ADR-0008/0023/0024 |
| Accounting | Per-flow spans (`FlowSpan`) carry flow id, route decision/stage/rule/domain snapshot, ingress, attribution and bytes; `FlowLedger` retains bounded spans and closed flows; counters reconcile session/lifetime | `crates/ordonnanz-observe/src/{flows,spans,metrics}.rs`, `apps/ordonnanz-daemon/src/{traces,traffic}.rs` |
| UI/API | `GET /v1/traffic`, `/v1/traffic/usage`, `/v1/connections`, `/v1/spans`; NDJSON streams for live views; Connections screen shows outcome summaries, per-app usage, recent/blocked flows, search/filter | `ui/desktop/src/screens/ConnectionsScreen.tsx`, `flowSearch.ts`, `crates/ordonnanz-observe/src/flows.rs` |
| Telemetry privacy | Logs/events/spans never include payloads, credentials or request bodies; redaction applied before output/persistence; per-app paths only in live snapshots, not persisted routing logs | `crates/ordonnanz-observe/src/redaction.rs` and tests |

The routing/DNS decision is intentionally shared between the TUN path, local
proxy path, CLI `explain` and desktop **Network Testing → Route trace**, so the trace and the data plane
cannot disagree.

---

## 6. Network map, conflicts, orphan cleanup and client import flow

**Trigger:** Routing System screen loads `/v1/network/map`, daemon background
cleanup worker ticks, or user opens client profile import.

```text
GET /v1/network/map
  -> OS snapshot: interfaces, addresses, routes, DNS, system proxy, platform info
  -> platform observations + signal catalog (processes, ports, paths, apps)
  -> correlate detected apps + evaluate conflicts
       (system proxy conflicts, port conflicts, tunnel interfaces)
  -> detect_orphans: unprotected proxy processes / dead loopback system proxy
       (skips running-client-owned, installed-service and live-parent processes)
  -> return map { interfaces, routes, dns, proxy, detected_apps, conflicts, orphans }

every ~30s in serve:
  -> collect map again -> cleanup confirmed orphans with safety re-checks and log

Routing System -> import from other clients:
  -> GET /v1/import/sources (discover supported profile stores; source paths, profiles)
  -> POST /v1/import/clients {source_id, profile_ids, delete_source}
     -> convert supported profiles to ordonnanz profiles; write profiles dir
     -> report per-profile status; optional source deletion only when supported
```

Paths: `apps/ordonnanz-daemon/src/{network_map,detected_apps,client_import}.rs`,
`control.rs` (`spawn_orphan_cleanup_worker`, `import_from_client`),
`ui/desktop/src/screens/RoutingSystemScreen.tsx`,
`ClientImportPanel.tsx`, `crates/ordonnanz-platform/src/attribution/`.
Product copy describes behavior functionally; no third-party brand is used as a
compatibility claim.

---

## 7. Server API, inbound and subscription flow

**Trigger:** operator starts `ordonnanz-server serve` and clients call the HTTP
API or subscriptions.

### 7.1 Startup and request path

```text
serve --database control.db --listen host:port
  -> open SQLite, apply forward migrations to known schema version
  -> load stored routing policy -> compile HotServerRouter + outbound registry
  -> start one inbound listener per supported inbound row with stored credential
  -> start API router:
       /healthz, /metrics, /docs, /docs/openapi.json (public)
       /api/login, /api/logout, /api/me
       /api/v1/{inbounds,clients,stats,stats/clients,stats/online,
                  accounting/export,generations,routing}
       /sub/{sub_id} (capability URL)
request -> rate limit -> auth (bearer token or HttpOnly session cookie + CSRF)
       -> handler -> store/engine -> response; mutations append audit row
```

### 7.2 Client/proxy decision and accounting

```text
inbound accepts connection
  -> authenticate inbound credential or an enabled client credential
  -> check client enabled, expiry, total_bytes quota, IP limit
  -> ServerRouter/HotServerRouter decision: Route outbound | Egress | Balancer | Reject
  -> allowed: relay with half-close through direct dialer/egress; byte counters
  -> cut flow mid-stream when quota/expiry is reached; record used_bytes + traffic_sample
  -> Reject/unavailable/over-limit: close without reply and without fallback
```

### 7.3 Subscription feed and generation rollback

- `GET /sub/{sub_id}?format=plain|base64|clash&host=…` needs no bearer token
  (the random `sub_id` is the capability); disabled/exhausted/expired clients get
  `404`; only protocols with complete supported settings produce links
  (`trojan`, Shadowsocks 2022), otherwise the row produces no guessed link.
- `POST /api/v1/generations/{id}/activate` switches the server generation
  (also the rollback operation); `GET /api/v1/routing` shows active policy and
  generation; `PUT /api/v1/routing` validates/compiles before atomically swapping
  router and outbound registry.
- `backup` uses `VACUUM INTO` and verifies; `restore` checks integrity, moves the
  current DB aside, copies back and migrates.

Paths: `apps/ordonnanz-server/src/`, `crates/ordonnanz-control/src/{api,daemon,
server_policy,generations,backup,restore,accounting}.rs`,
`crates/ordonnanz-server-core/src/engine.rs`,
`crates/ordonnanz-route/src/server.rs`; details in [Operations](book/src/operations.md).

---

## 8. UI navigation and interaction flows

Desktop navigation is hash-based (`#/connection`, `#/profiles`, …) with grouped
sidebar/rail navigation:

| Group | Screens |
| --- | --- |
| Connection | Connection (`#/connection`), Profiles (`#/profiles`) |
| Traffic | Connections (`#/connections`) |
| Network | Routing Core (`#/routing`, DNS at `#/routing?tab=dns`), Routing System (`#/routing-system`), Network Testing (`#/network-testing`) |
| System | Core (`#/core`), Logs & events (`#/logs`), Monitoring (`#/monitoring`), Optimizer (`#/gaming`), Settings (`#/settings`), Permissions (`#/onboarding`), Diagnostics (`#/diagnostics`) |

Legacy `#profile-editor` and `#subscriptions` hashes resolve to Profiles.
`#testing` opens **Connection tests** and `#route-tester` opens **Route trace** in
Network Testing. `#dns` opens the DNS tab in Routing Core. The complete
screen/source/modal/API table is in [UI-MAP.md](UI-MAP.md).

Common cross-screen flows:

- **Compare a service** — Connect TUN → System → Optimizer → Service routes →
  select the address by its service label → **Compare with direct**.
  Comparison reveals the public IP to that host. Only **Use direct** changes
  the route. [Review scope and removal](book/src/desktop.md#service-routes).
- **Connect → investigate:** Connection (`/v1/up`) → status active → Connections
  (`/v1/connections`, `/v1/traffic`) → Logs & events (`/v1/logs`,
  `/v1/routing/logs`, `/v1/events`) → Network Testing → Route trace (`/v1/routes/trace`) →
  Routing System (`/v1/network/map`).
- **Edit profile:** Profiles → Edit profile modal → Normal/Advanced JSON modes
  → Check/Format/Save → Export share link/QR or import share link; unsaved
  changes prompt on close; clicking outside the dialog backdrop closes it.
- **Review recommendations** in Connections using recent two-way Direct traffic.
  In Routing Core, expand a preset → select rules → **Add to draft** →
  **Validate route** → **Apply**. The daemon fetches missing standard lists
  during application. Check the decision on a new flow in Connections.
- **Configure routing:** Routing Core → select a preview node or open a table
  action → edit the rule, outbound, group or fallback in its dialog → validate
  and apply the draft. The DNS tab saves separate remote and local resolver
  preferences through `POST /v1/dns/preferences`.
- **Backup/restore:** Settings → Backup & restore → choose sections and optional
  secrets/passphrase → export/restore encrypted/plain schema-validated document.
- **System capability checks:** Permissions (`/v1/settings/capabilities`,
  `/v1/proxy`) → platform-specific setup (macOS native extension, Linux helper/
  resolver/proxy, Windows helper); Diagnostics (`/v1/status`, logs, events);
  Monitoring (`/v1/system/monitoring`).

Platform-specific UI is omitted, not merely disabled, on other OSes
(`ui/desktop/src/platform.ts`).

---

## 9. External verification and release flow (gated steps)

```text
cargo xtask check --strict
cargo xtask package --check
cargo xtask release --dry-run
tests/e2e/docker-linux.sh (Linux container with /dev/net/tun + CAP_SYS_ADMIN)
npm --prefix ui/desktop run test:all
npm --prefix ui/panel test / test:e2e
cargo xtask conformance (oracle manifest + configured env binaries)
```

Gated/not claimed from a host check:

- signed/notarized macOS desktop + Network Extension/widget extensions;
- store/MSIX/distro packages that need external credentials or clean builders;
- live reference-oracle interop across every protocol/transport (one REALITY/
  XHTTP acceptance run is recorded in `docs/goals/connect-reality-xhttp.md`);
- on-device/emulator tunnel sessions and Windows VM verification;
- real OpenWrt device flash/feed builds.

See [IMPLEMENTATION.md](IMPLEMENTATION.md#verification-and-limits),
[`tests/conformance/README.md`](../tests/conformance/README.md) and
[`docs/book/src/release.md`](book/src/release.md).
