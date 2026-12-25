# Desktop UI map

This is the screen-level map of the desktop webview (`ui/desktop`, React 19 +
TypeScript + Vite, hosted by Tauri 2 in `apps/ordonnanz-desktop`). It records
each screen's hash route, source file, main regions/interactions, modals/tabs,
daemon APIs and tests, as implemented in the current source.

- Router/navigation: `ui/desktop/src/navigation.ts`, `App.tsx`
- Typed daemon client: `ui/desktop/src/daemonApi.ts`, `bridge/`
- Shell/components: `ui/desktop/src/components/`, `ui/desktop/src/screens/`
- UI tests: `ui/desktop/src/**/*.test.ts(x)`; run with
  `npm --prefix ui/desktop run test:all`
- Detailed behaviour narrative: [`docs/book/src/desktop.md`](book/src/desktop.md)
- End-to-end flows: [FLOWS.md](FLOWS.md)

## Shell, routes and cross-cutting behavior

### Screen inventory (13 screens, 4 navigation groups)

| Group | Screen | Hash route | Source |
| --- | --- | --- | --- |
| Connection | Connection | `#/connection` | `screens/ConnectionScreen.tsx` |
| Connection | Profiles | `#/profiles` | `screens/ProfilesScreen.tsx` |
| Traffic | Connections | `#/connections` (`?q=` supported) | `screens/ConnectionsScreen.tsx` |
| Network | Routing Core | `#/routing` (`?tab=dns` opens DNS) | `screens/RoutingWorkspace.tsx` |
| Network | Routing System | `#/routing-system` | `screens/RoutingSystemScreen.tsx` |
| Network | Network Testing | `#/network-testing` (`?tab=route` for Route trace) | `screens/NetworkTestingScreen.tsx` |
| System | Core | `#/core` | `screens/CoreScreen.tsx` |
| System | Logs & events | `#/logs` | `screens/LogsScreen.tsx` |
| System | Monitoring | `#/monitoring` | `screens/MonitoringScreen.tsx` |
| System | Optimizer (including Custom apps and Observed destinations) | `#/gaming` | `screens/GamingScreen.tsx` |
| System | Settings | `#/settings` | `screens/SettingsScreen.tsx` |
| System | Permissions | `#/onboarding` | `screens/PermissionsScreen.tsx` |
| System | Diagnostics | `#/diagnostics` | `screens/DiagnosticsScreen.tsx` |

Unknown hashes fall back to Connection. Legacy `#profile-editor` and
`#subscriptions` map to Profiles. Legacy `#testing` and `#route-tester` open the
corresponding Network Testing tabs. Legacy `#dns` opens the Routing Core DNS tab.
`AppShell` groups screens into the four nav
sections and renders a narrow-viewport drawer below the desktop breakpoint.

### Shared interaction rules

- **Typed bridge + structured errors:** all daemon traffic goes through the
  desktop bridge (`bridge/client.ts` → Tauri commands or injected test client);
  errors normalize to a stable `code`/`message`/`hint`/`exit`/`kind` shape and
  are redacted before display.
- **Theme/appearance:** `theme.tsx` / `themeRuntime.ts` consume generated tokens
  (`ui/tokens/dist/tokens.css`), support Daylight/Midnight/Frost/High contrast
  and System appearance, density, motion, transparency, font family/size, and
  sync with daemon settings. The shared stylesheet themes scrollbars and
  `color-scheme`.
- **i18n/RTL:** `i18n.tsx` provides the English dictionary, layout
  direction (`auto`/LTR/RTL), `lang`/`dir` attributes and RTL-aware layout;
  `ltrValueProps` keeps URLs/IPs/codes LTR. Screen-level labels also include
  functional English copy where not yet in dictionaries; the desktop docs
  state the English-only dictionary boundary.
- **Polling:** `polling.ts` pauses periodic calls while the document is hidden;
  status header only updates when state/profile/generation changes; screens
  stop timers on unmount.
- **Dialogs:** `Dialog` traps/restores focus and closes on Escape/backdrop when
  allowed. Panel and form actions align to the right in English. `DialogActions`
  puts confirmation on the right and dismissal on the left in LTR.
  Unsaved profile edits ask before discard. `AutoDismissNotice`
  clears transient notices after ~5 seconds; errors persist as banners.
- **Status and tooltips:** State labels stay on one line with a tinted fill and a dotted outline.
  `TruncatedText` keeps the full value accessible when text overflows. Copy controls
  share the same custom hover/focus tooltip and copy icon.
- **Shortcuts:** `shortcuts.tsx` holds the shared action catalog/grammar;
  global keydown handles desktop navigation and `Ctrl+Shift+C` toggle while
  ignoring inputs/dialogs. F1 or **Shortcuts** opens a searchable help dialog
  with the current page first. Settings → Shortcuts
  records/resets bindings and blocks duplicate chords.
- **Platform gating:** `platform.ts` detects host OS; macOS-only (native VPN
  mode, widgets/controls, signing panel) and Linux-only (Linux desktop section)
  surfaces are omitted on other OSes; capability flags disable modes with a
  reason. `connectionModes.ts` owns mode labels/descriptions/gating.
- **Deep links:** `deepLinks.ts` and `apps/ordonnanz-desktop/src/deep_link.rs`
  accept `show/<screen>`, `import?link=…` (share schemes only, with
  confirmation), `connect?profile=…` (confirmation, no auto-activation),
  `route/route-test?target=…` (prefill). Bounds and allowlists are tested.
- **Accessibility tests:** `a11y.test.tsx`, `workflow.test.tsx`,
  `security.test.ts`, `share.test.tsx`, component tests.

---

## Connection — `#/connection`

**Source:** `ui/desktop/src/screens/ConnectionScreen.tsx`,
`connectionModes.ts`, `connectionTests.tsx`.
**Purpose:** connect/disconnect, choose a profile and connection mode, see
truthful status/traffic/backend readiness, and run connection tests.

**Main regions / interactions**

- Connection status panel (state badge, active profile, phase, timing). Select a
  group before choosing an active profile. Local groups expose import and export
  dialogs. Empty states link to Profiles when no valid profile exists.
- During Connect, the panel shows the current startup operation and elapsed time.
  **Cancel connection** stays available during startup.
- Connection mode selector: `tun`, `tun+system-proxy`, `tun+local-proxy`,
  `system-proxy`, `local-proxy`, and macOS-only `native`; disabled mode reasons
  come from capability flags, native setup status or session availability.
  Mode selection updates settings (`PUT /v1/settings`) when allowed.
- Connect/Disconnect action with confirmation when system proxy is active.
- **Emergency recovery** is available during **Disconnecting** and all other
  connection phases. The button shows **Recovering…** while recovery runs.
- **Test** shows the profile test URL and TCP ping and HTTP results. **Advanced ·
  Connection tests** exposes URL/Ping, TCP and UDP speed tests, and DNS checks.
  The latest results are available when you return to Connection. **Clear profile
  test** clears the profile result. Advanced results can be cleared individually
  or together.
- Traffic shows proxy and direct traffic separately alongside session and lifetime
  totals. Mode and identity and Backend readiness provide further details.
- Contextual mode tips (dismissed per tip ID in local storage/daemon settings).

**Dialogs:** "Disconnect while system proxy is active?" confirmation.

**API calls:** `GET /v1/status`, `GET /v1/profiles`, `GET /v1/proxy`,
`GET /v1/settings`, `GET /v1/settings/capabilities`, `POST /v1/up`,
`POST /v1/down`. Emergency recovery uses the desktop host's `daemon_recover`
command. Test jobs use `/v1/tests` (`GET`, `POST`, `/v1/tests/{id}`,
`POST /v1/tests/{id}/cancel`).

**Tests:** `ConnectionScreen.test.tsx`, `connectionTests` (used by screen
tests), `App.test.tsx`, `workflow.test.tsx`, `shortcuts.test.tsx`.

---

## Profiles — `#/profiles`

**Sources:** `screens/ProfilesScreen.tsx`, `screens/ProfilesTable.tsx`,
`screens/ProfileTestsDialog.tsx`, `profileTests.ts`, `ProfileEditorDialog.tsx`,
`ProfileConfigForm.tsx`, `SubscriptionsPanel.tsx`, `ClientImportPanel.tsx`,
`share.tsx`.
**Purpose:** manage profiles, groups, share-link/config import/export, the
in-page profile editor, subscription feeds and imports from other clients.

**Groups and profile table**

- **Add** opens a popover for a profile, subscription or local group. Select a
  group to filter the table and access the settings and actions of its subscription.
- Use **Import profile** to paste a share link or JSONC document. Share links
  suggest an editable name. The result shows validation and the loss report.
- **Columns** opens a dialog for showing, hiding and moving columns. Profile and
  Group always remain visible. Drag table headers to reorder them directly. The
  preference is included in Appearance backups, and long test results stay
  inside their column.
- Open the row’s **Actions** menu to edit, test, export, move, copy or delete an
  eligible profile. Local profiles can move between local groups. Subscription
  profiles can be copied to local groups, and their source group refreshes through
  its subscription link.
- **Test profiles** opens the group test dialog. It supports URL, ping, their
  combined check, DNS with an optional resolver, and **Test all**, which adds
  TCP and UDP tests. **Test profile** opens the same controls for one row.
  Starting closes the dialog and continues the tests across page changes.
  The **Test result** column reports queued, running and finished states and
  opens details. **Cancel tests** stops the batch. **Clear test result** clears
  a finished row, and the toolbar can clear finished results in the current view.
- **Import from other VPN apps** opens a dialog listing installed sources,
  available profiles and import results.

**Profile editor modal**

- Wide in-page dialog opened from profile row/Edit profile.
- Modes: **Normal** (protocol-aware form fields with plain-language hints,
  selectable options, credential reveal/hide eye) and **Advanced JSON**
  (JSONC editor with line numbers, formatting/check/syntax hints); switching
  to Normal validates JSON first.
- Footer actions: Close, Discard, Export link, Import share link, Format,
  Check, Save. Discard requires confirmation when dirty.
- Share/QR panel displays the exported link and credential warning; share
  import uses explicit confirmation.

**Other dialogs:** Profile export with share link and QR code, move and copy
to a local group, discard/delete confirmation, and subscription settings.

**API calls:** `/v1/profiles`, `/v1/profiles/groups`,
`/v1/profiles/{name}/group`, `/v1/profiles/import`, `/v1/profiles/check`,
`/v1/profiles/format`, `/v1/profiles/{name}` (`PUT`),
`/v1/profiles/{name}/export?format=link|config`; `/v1/subscriptions`,
`/v1/subscriptions/{name}/update|cancel`, `DELETE /v1/subscriptions/{name}`;
`/v1/import/sources`, `/v1/import/clients`; also `GET /v1/status`,
`GET /v1/traffic/usage`; `POST /v1/tests`, `GET /v1/tests/{id}`,
`POST /v1/tests/{id}/cancel`.

**Tests:** `ProfilesScreen.test.tsx`, `profileTests.test.tsx`, `ProfileEditorDialog.test.tsx`,
`SubscriptionsPanel.test.tsx`, `ClientImportPanel.test.tsx`, `share.test.tsx`,
`profileConfig.test.ts`.

---

## Logs & events — `#/logs`

**Source:** `ui/desktop/src/screens/LogsScreen.tsx`.
**Purpose:** inspect core/app logs, routing logs and state-change events with
filters and safe export.

**Tabs**

- **Core & app** — daemon logs (`/v1/logs`).
- **Routing** — bounded routing log (`/v1/routing/logs`) with category filter.
- **Events** — daemon state events (`/v1/events`).

**Controls/interactions:** minimum level selector (`trace`…), search, hide-lines
filter (regex with literal fallback), and a category filter on Routing.
**Export logs** saves TXT, CSV or JSON to Downloads for one source or all three,
with optional filters. Each row has a copy button, and **Copy logs** copies all
matching entries in the active tab. Clear requires confirmation. Tables show at
most 250 matching rows, while copy and export include every matching entry.

**API calls:** `GET /v1/logs`, `GET /v1/routing/logs`, `GET /v1/events`;
`POST /v1/logs/clear`, `POST /v1/routing/logs/clear`, `POST /v1/events/clear`.

**Tests:** `LogsScreen.test.tsx`.

---

## Connections — `#/connections`

**Source:** `ui/desktop/src/screens/ConnectionsScreen.tsx`,
`ui/desktop/src/flowSearch.ts`.
**Purpose:** truthful flow visibility from the daemon-owned ledger: outcome
summaries, traffic, per-app usage, active and recent/blocked flows.

**Regions / interactions**

- Outcome summary cards for direct/proxy/blocked/pending/unknown with active
  and session counts and byte totals.
- Traffic and monthly usage panels (profile breakdown per month).
- Applications this session table (app/bundle/PID path, attribution, active and
  session flow counts, bytes); empty state when daemon reports no per-app data.
- Search/filter row with AND tokens (`tcp`, `udp`, `direct`/`proxy`/`blocked`,
  IP/CIDR, domain, app, outbound, rule, close reason) and matched/total count.
- Active flows table: transport, source, destination, outbound, rule, stage,
  decision, app/attribution, bytes, duration.
- Recent closed and blocked flows table with close reason; zero-byte blocked
  records are shown as recent, not active.
- Recommendations at the bottom use the unfiltered snapshot. Direct advice
  requires a recognized app or update destination, a flow started within five
  minutes and data in both directions. Paused and stale views suppress advice.
- Query param `?q=` initializes the search filter; deep links and Routing System
  can jump here with a prefill.

**API calls:** `GET /v1/traffic`, `GET /v1/connections`,
`GET /v1/traffic/usage`; polling paused when hidden.

**Tests:** `ConnectionsScreen.test.tsx`, `flowSearch.test.ts`,
`workflow.test.tsx`.

---

## Routing Core — `#/routing`

**Sources:** `screens/RoutingWorkspace.tsx`, `RoutingScreen.tsx`, `RoutingCoreEditor.tsx`,
`RoutingRecommendations.tsx`, `routingRecommendations.ts`, `connectionRecommendations.ts`,
`RoutingOutboundsTable.tsx`, `RoutingOutboundDialog.tsx`,
`routingFieldControls.tsx`, `routingFieldHints.ts`, `routingConfig.ts`,
`routingFlowCanvas.tsx`, `routingGraph.ts`.
**Purpose:** visual and JSONC authoring of routing profiles, outbounds, rules,
final fallback, bypass lists and validation, backed by daemon generations.

**Regions / interactions**

- Bypass lists panel: preset cards and custom source field; background
  download job with stage/progress/downloaded files-bytes; merges expanded
  geosite/geoip rule-sets into current document and applies when valid.
- Recommendations beside Bypass lists show Direct and Block options. Expand
  a row for GeoSite or GeoIP tags, domains or an observed torrent IP. Choose
  a Linux distribution for package rules. **Add to draft** appends selections
  to the same document shared by both editors.
- Routing profile editor header: mode tabs **Visual** and **Advanced JSON**
  (two-way sync; switching validates JSON first); Reset routing actions (rules
  and default/full reset with confirmation dialog); Apply button.
- Visual editor:
  - Flow preview canvas. Select a node to inspect its details and open
    related actions, including rule drafts, outbounds, DNS or Connection.
  - Outbounds table: tag/type/server/port/transport/security/actions; Edit,
    Test (server TCP reachability), Clear test result, Remove and Add outbound.
    The row and outbound editor share the latest check for the same server
    address and port, including progress and results after navigation.
  - Outbound dialog (4 sections): 1) Where it connects (tag/type/server/port),
    2) Security and transport (TLS/REALITY fields, transport-specific fields),
    3) Routing (detour/rule action), 4) Live test with latency/status/detail and
    draft validation diagnostics. Field-aware suggestions/syntax validation
    cover domains/suffixes/keywords/regex/IP/CIDR/geosite/geoip/process/protocol/
    port/detour.
  - Routing rules and outbound groups tables with row popovers. Rules can be
    reordered and edited in dialogs with the existing matcher controls.
  - Final fallback dialog and document syntax-check panel.
- DNS tab: view or edit the local and remote choices without discarding the
  routing draft.
- Rule summary panel (parsed from current text) and Validation panel.
  **Validate route** runs a dry run in the background. Return to the same draft
  to view the result, or select **Clear validation** to clear it. **Apply**
  shows the confirmation dialog before activating the draft.

**API calls:** `GET /v1/connections`, `GET /v1/routing/config`, `GET /v1/routing/bypass/catalog`,
`POST /v1/routing/bypass/jobs`, `GET /v1/routing/bypass/jobs/{id}`,
`POST /v1/outbounds/test`, `POST /v1/apply` (dry-run/commit).

**Tests:** `RoutingScreen.test.tsx`, `routingRecommendations.test.ts`, `RoutingOutboundDialog.test.tsx`,
`routingConfig.test.ts`, `routingFieldHints.test.ts`, `flowSearch.test.ts`.

---

## Routing System — `#/routing-system`

**Source:** `ui/desktop/src/screens/RoutingSystemScreen.tsx`,
`routingFlowCanvas.tsx`, `routingGraph.ts`.
**Purpose:** live read-only map of OS network state and the operating-system
path into the routing core, with conflict/orphan visibility.

**Regions / interactions**

- **Network flow overview** accessible canvas: nodes for Device & apps,
  Capture layers, Routing Core, Direct/bypass, VLESS tunnel, Blocked/reject,
  with live counts/search; opens Connections with the same filter.
- **Operating system network map** with Refresh; error state with Retry.
- Panels: Default routes, Interfaces and addresses (up/MTU/MAC/IPs), Routing
  tables, DNS configuration (source/server/domains), System proxy
  (source/HTTP/HTTPS/SOCKS/PAC/bypass).
- **Other VPN and proxy software** detected-apps list with source/evidence/
  running state.
- **Conflicts** (`role=status`): system-proxy conflict, port conflict, tunnel
  interface conflict with summary/detail.
- **Orphan leftovers** (`role=status`): detected unprotected processes or dead
  loopback proxy settings and status/reason; automatic cleanup runs every ~30s
  in the daemon with safety checks.
- Notes list from the OS collector.

**API calls:** `GET /v1/network/map` (plus `GET /v1/status`, `GET /v1/proxy`,
`GET /v1/routing/config`), Refresh.

**Tests:** `RoutingSystemScreen.test.tsx`, `routingGraph.ts` unit tests
(`flowSearch.test.ts` for shared search).

---

## Network Testing — `#/network-testing`

**Sources:** `screens/NetworkTestingScreen.tsx`, `screens/TestingScreen.tsx`,
`screens/RouteTesterScreen.tsx`.
**Purpose:** run connection tests or explain where a target would go under
the active routing policy.

- **Connection tests** offers URL, latency, TCP ping, exit IP, TCP/UDP
  throughput, DNS, service and compound jobs. The results panel shows
  measurements and status. Running jobs continue during navigation and can be
  cancelled. **Clear** hides one finished job from the desktop session view.
  **Clear finished jobs** hides the finished rows together.
- **Route trace** takes a destination domain or IP, TCP/UDP and port. The
  result includes matched rule or fallback, outbound, stage, generation and
  evaluated-rule details. It does not send traffic to the target.
- Route trace runs during navigation and restores the last submitted inputs
  and outcome when you return. **Clear trace** clears the result and keeps the
  inputs. Page shortcuts target the active tab. Use `#/network-testing?tab=route`
  to open Route trace directly.

**API calls:** `GET /v1/tests`, `POST /v1/tests`, `POST /v1/tests/{id}/cancel`;
`GET /v1/routes/trace?target=…&network=…&port=…`.

**Tests:** `TestingScreen.test.tsx`, `RouteTesterScreen.test.tsx`,
`shortcuts.test.tsx`, `AppShell.test.tsx`.

---

## Routing Core DNS — `#/routing?tab=dns`

**Sources:** `screens/DnsScreen.tsx` and `screens/DnsResolverChoices.tsx`.
**Purpose:** inspect the active DNS pipeline, send a query through the active
runtime, flush cache, and browse resolver catalog entries.

**Regions / interactions**

- The saved resolvers table shows Remote DNS and Local DNS. **Edit DNS choices**
  lets each use a preset or custom value. Remote supports UDP, DoT and DoH,
  while the physical local path accepts literal UDP IPs.
- Active DNS pipeline: mode/final server/cache entries/generation, configured
  servers table (tag, role, protocol/address, detour), empty state when no
  resolvers configured; Flush cache action with dropped-entry notice.
- **Test sites** accepts multiple domains and an A or AAAA record type. Each
  result shows the answers, routing decision, resolver, network path and
  latency. The batch runs during navigation and **Clear site results** clears
  the displayed results.
- **Check public resolvers** probes encrypted resolver reachability when the
  active profile needs encrypted DNS. Its results are scoped to the DNS
  configuration generation. **Clear resolver results** clears the display and
  a manual check can start a fresh run.
- Resolver catalog panel: role filter, country ISO filter, search (operator/
  ASN/id), table. In the current desktop host no catalog data source is wired
  (props default empty), so it renders the empty state unless catalog data is
  supplied by a host/test; the CLI/server-side catalog remains in
  `ordonnanz dns` / control plane docs.

**API calls:** `GET /v1/dns`, `POST /v1/dns/query`, `POST /v1/dns/probe`,
`POST /v1/dns/flush`, `POST /v1/dns/preferences`.

**Tests:** `DnsScreen.test.tsx`.

---

## Core — `#/core`

**Source:** `ui/desktop/src/screens/CoreScreen.tsx`; native commands in
`apps/ordonnanz-desktop/src/core_install.rs`.
**Purpose:** install bundled core/manuals/docs, configure PATH, and own the
daemon-backed settings moved out of Settings.

**Tabs**

1. **Install & PATH** — loads `core_install_status`; shows platform, managed
   binary/manual/doc directories, sourced executables (`ordonnanz`,
   `ordonnanzd`, `ordonnanz-helper`, `ordonnanz-server`, `ordonnanz-mcp`),
   man pages and docs installation state, missing sources, Install/Reinstall
   core action. After installation (or when installed), shows Add core to PATH
   for zsh/bash on macOS/Linux or user `HKCU\Environment` PATH on Windows.
2. **Connection** — mode selector with capability gating/tips, local proxy port,
   MTU, IPv6 policy, allow LAN, insecure TLS.
3. **Connection limits** — local proxy connection cap (1..=4096) and advanced
   TUN settings for TCP buffer size, queue depth and polling interval. The panel
   shows buffer and queue capacities per connection. On macOS it also offers the
   helper TUN DNS timeout. Save and reconnect to apply the tunnel settings.
4. **Testing defaults** — URL, timeout, concurrency, service checks.
5. **Subscriptions** — default interval, HWID, custom parameters (secret
   fields excluded from backups unless chosen).
6. **Logging** — level, hide lines, max lines.
7. **Integrations** — API metadata, update channel and auto-check.
8. **Core behavior** — Keep core running in background, Reconnect
   automatically, with plain-language explanations.

**Dialogs:** Reset all settings confirmation.

**API calls:** `settingsApi.get/update/reset`; native commands
`core_install_status`, `core_install_core`, `core_configure_path`; native
extension status for mode gating; `GET /v1/settings/capabilities`.

**Tests:** `CoreScreen.test.tsx`, `desktop_packaging.rs` tests for core
install/PATH behavior.

---

## Monitoring — `#/monitoring`

**Source:** `ui/desktop/src/screens/MonitoringScreen.tsx`.
**Purpose:** show storage/config footprint and measured resource usage of
ordonnanz components.

**Regions / interactions**

- System monitoring header: platform/hostname/generated time, refresh, summary
  notes; error banner with Retry when collector fails.
- Storage and configuration files: per-location totals/files/existence/note and
  per-file list (path/category/size/modified).
- Component processes table: role (daemon core/desktop host/helper/component),
  PID/PPID, exact executable/path, uptime, CPU %, RSS/virtual memory, disk
  read/write, notes; GPU devices table with utilization/memory/source.
- Empty states for no config files/processes/GPUs; values bounded and
  time-formatted.

**API calls:** `GET /v1/system/monitoring` (polled, paused when hidden).

**Tests:** `MonitoringScreen.test.tsx`.

---

## Optimizer — `#/gaming`

`screens/GamingScreen.tsx` shows recognized titles and their live flows.
`GamingCombo.tsx` handles searchable title and region choices.
`GamingServices.tsx` displays separate service endpoints, path results and
actions for each address.

- `GET /v1/gaming` reports the session, preset, title groups, flow sources, scheduling hints and preferences.
  `PUT /v1/gaming` saves a preset, updates priority, saves a title or changes one service route.
  A separate PUT with `load_geo` set to a supported title ID requests missing
  browser detection lists. The daemon returns `geo_tags` per title, `geo_match`
  per flow and `geo_loaded`, `geo_loading` and `geo_error` in the status.
  The Windows download filter appears on Windows only.
- **Test latency** creates a job at `POST /v1/tests` and polls
  `GET /v1/tests/{id}`. With `service_keepalive`, the screen requests
  `gaming_latency` and uses `reused_connection` to label the result.
  A tunnel change clears displayed timings and invalidates pending results.
- **Compare with direct** contacts a host outside the tunnel. **Use direct**
  requires a separate action. **Remove direct route** affects new connections.

See [Service routes](book/src/desktop.md#service-routes) and
`screens/GamingScreen.test.tsx`.

---

## Settings — `#/settings`

**Source:** `ui/desktop/src/screens/SettingsScreen.tsx`,
`theme.tsx`, `i18n.tsx`, `shortcuts.tsx`, `themeRuntime.ts`.
**Purpose:** app-side preferences, appearance, shortcuts, window/tray,
language, platform-native surface settings, backup/restore and tip resets.
Daemon runtime/connection/logging settings live on Core.

**Sections (tabs filtered by platform)**

- **Appearance:** theme pack cards (Daylight, Midnight, Frost, High contrast),
  System appearance option, accent, density, motion, transparency, font
  family/size; interface mode Basic/Advanced (Basic simplifies Connection/
  Profiles; Advanced reveals technical metrics, paths, diagnostics/export).
- **Shortcuts:** enabled/show-hints toggles, desktop and terminal action groups,
  recorder with Escape cancel/Backspace clear, per-action reset, reset all,
  duplicate-chord warning blocking save; links to help dialog.
- **Window and tray:** close-to-tray, start minimized, tray actions (bounded),
  macOS widgets/Control Center preferences where applicable.
- **Language:** English interface language, direction automatic/LTR/RTL.
- **macOS widgets & controls** (macOS only): target profile, allow actions,
  show profile name, refresh interval, widget icon choice including custom file
  picker via native command.
- **Linux desktop** (Linux only): optional NetworkManager connectivity-check
  workaround switch, off by default, with explanation that normal Linux use
  needs no change.
- **Backup & restore:** choose sections (platform-filtered), include-secret
  toggle, optional passphrase encryption; export backup JSON, parse/validate
  backup JSON, restore with optional passphrase; atomic daemon validation;
  secrets excluded unless explicitly chosen.
- **Tips:** list pages and reset hidden tips per page (`Reset all <page> tips`);
  current UI resets a page's tips together, not one tip at a time.

**Dialogs:** Reset all settings confirmation; shortcut help overlay
(`ShortcutsHelpDialog`); discard/backup interactions as above.

**API calls:** `settingsApi.get/update/reset/exportDocument/restoreDocument`
(capabilities from shell/daemon), plus native widget icon/system settings
commands where applicable.

**Tests:** `SettingsScreen.test.tsx`, `shortcuts.test.tsx`,
`themeRuntime.test.ts`, `i18n.test.tsx`, `tips.test.ts`, `lifecycle.test.ts`,
`a11y.test.tsx`.

---

## First-run setup dialog

`ui/desktop/src/screens/OnboardingWizard.tsx` opens on first launch and from
**Settings → Onboarding**. The Permissions page also offers **Start guided
onboarding**. The dialog has two paths.

- **Use** followed by the mode name rechecks the selection and goes directly
  to the summary. A supported saved mode takes priority. If the saved mode
  changed or the selection became unavailable, choose **Refresh setup**.
- **Review options** opens readiness checks and the manual mode picker.
  **Save mode and continue** uses the same checks as quick setup.

Both paths read current settings before writing a changed mode. Neither starts
a VPN. The local completion or skip state lives in `ui/desktop/src/onboarding.ts`.
See `ui/desktop/src/onboarding.test.tsx` for fallback, stale selection and
platform visibility checks.

## Permissions — `#/onboarding`

**Source:** `ui/desktop/src/screens/PermissionsScreen.tsx`; native signing and
extension commands in `apps/ordonnanz-desktop/src/{bridge,native_surfaces,
signing,macos_tun,ne_host}.rs`.
**Purpose:** platform readiness before connecting, native macOS extension/signing
setup, Linux distribution readiness and signing/helper actions.

**Regions / interactions**

- Backend readiness/load state and error retry.
- TUN/full-device VPN section: platform explanation and helper state; native
  macOS buttons to install/ensure the persistent utun helper, request Local
  Network permission, open Local Network settings; capability-driven messages.
- System proxy section and capabilities, with links to Connection/Profiles/
  Core/Settings.
- Linux distribution readiness panel (Linux only): helper/init-system/polkit/
  resolver/system-proxy capabilities with plain-language labels.
- Native macOS VPN profile (TUN): extension state (activated/needs approval/
  failed/idle), Set up native macOS VPN automatically (activates extension,
  writes settings mode `native`, installs native profile),
  Remove native macOS VPN setup, open System Settings; explanation for
  Login Items & Extensions (macOS 15+) vs older Privacy & Security locations.
- Apple signing dialog (macOS): signing identities, app/extension provisioning
  profile chooser, sign-and-relaunch with user's own credentials; links to
  Xcode/keychain/profiles; helper builds local signing files. Unsigned or
  mismatched builds are refused; no committed identity used.
- "Other backend capabilities" list for all flags not already rendered.

**Dialogs:** "Sign this build with your Apple credentials" signing dialog.

**API calls:** `GET /v1/settings`, `PUT /v1/settings` (mode changes),
`GET /v1/settings/capabilities`, `GET /v1/status`, `GET /v1/proxy`; native
bridge commands `native_extension_status/activate/deactivate`,
`native_profile_install/remove`, `native_signing_setup/identities`,
`native_sign_and_relaunch`, `native_open_signing_target`,
`native_pick_provisioning_profile`, `native_install_tun_helper`,
`native_request_local_network_permission`, `native_open_local_network_settings`,
`native_open_system_settings`.

**Tests:** `PermissionsScreen.test.tsx`, `security.test.ts`,
`desktop_smoke.rs`, `desktop_packaging.rs`.

---

## Diagnostics — `#/diagnostics`

**Source:** `ui/desktop/src/screens/DiagnosticsScreen.tsx`.
**Purpose:** read-only, redacted diagnostics for connection problems and support.

**Regions / interactions**

- **Connection diagnostics:** polls status + logs + events; `diagnoseConnection`
  turns recent errors/reconnect/network events into findings with severity
  (`ok`/info/warn/error), plus last exit reason and recent connection events.
- **About ordonnanz:** version/logo/platform host description.
- **Diagnostics and support:** points to Permissions (capabilities),
  Connection (live state) and Settings (safe settings backup) without embedding
  secrets in diagnostics.

**API calls:** `GET /v1/status`, `GET /v1/logs`, `GET /v1/events` (3s polling
while mounted).

**Tests:** `DiagnosticsScreen.test.tsx`.

---

## Desktop host native and shell surfaces (outside screen routes)

| Surface | Implementation | Notes |
| --- | --- | --- |
| Tray/menu bar | `apps/ordonnanz-desktop/src/main.rs` | Show, Connect/Disconnect, Profiles, Settings, Quit; tray actions from saved settings; click fallback; close-to-tray only if tray exists |
| Single-instance activation | `instance.rs` | `desktop.sock` owner-only; second launch sends `show`; deep-link launches still follow normal startup |
| Daemon supervisor | `core.rs` | Spawns/attaches `ordonnanzd serve` with probes + `--watch-stdin`; background keep/auto-reconnect/core.pid |
| Deep links | `deep_link.rs`, `deepLinks.ts` | Allowlisted actions, bounded params, import/connect require confirmation |
| Native macOS surfaces | `native_surfaces.rs`, `macos_surfaces_agent.rs`, `macos/` Swift sources | WidgetKit widgets, Control Center controls, App Intents, shared snapshot refresh (build/sign gated) |
| Native macOS profile/NE | `ne_host.rs`, `ne_ipc.rs`, `macos_tun.rs` | Provider socket/XPC, profile install/remove, helper install, local network permission |
| Core installer | `core_install.rs` | Copies bundled binaries/man/docs under user dirs; PATH block writing for zsh/bash or Windows user Path; no downloads |
| Updater/signing | `updater.rs`, `signing.rs`, `build.rs`, capabilities | Validates signed update manifests; own-credentials signing; minimal capability manifest and self-only CSP |

## API endpoints exercised by the desktop (from `daemonApi.ts` and the bridge)

| Area | Endpoints |
| --- | --- |
| Status/connection | `GET /v1/status`, `POST /v1/up`, `POST /v1/down`, `GET /v1/proxy`, `POST /v1/apply`, `POST /v1/probe` |
| Profiles | `GET /v1/profiles`, `GET/POST /v1/profiles/groups`, `POST /v1/profiles/{name}/group`, `POST /v1/profiles/import`, `POST /v1/profiles/check`, `PUT /v1/profiles/{name}`, `POST /v1/profiles/format`, `GET /v1/profiles/{name}/export` |
| Subscriptions | `GET/POST /v1/subscriptions`, `PUT/DELETE /v1/subscriptions/{name}`, `POST /v1/subscriptions/{name}/update`, `POST /v1/subscriptions/{name}/cancel` |
| Settings | `GET/PUT /v1/settings`, `POST /v1/settings/reset`, `GET/POST /v1/settings/backup`, `POST /v1/settings/restore`, `GET /v1/settings/capabilities` |
| Traffic/network | `GET /v1/traffic`, `GET /v1/traffic/usage`, `GET /v1/connections`, `GET /v1/spans`, `GET /v1/network/map`, `GET /v1/system/monitoring`, `GET /v1/import/sources`, `POST /v1/import/clients` |
| Routing/DNS | `GET /v1/routing/config`, `GET /v1/routing/bypass/catalog`, `POST /v1/routing/bypass`, `POST /v1/routing/bypass/jobs`, `GET /v1/routing/bypass/jobs/{id}`, `POST /v1/outbounds/test`, `GET /v1/routes/trace`, `GET /v1/dns`, `POST /v1/dns/query`, `POST /v1/dns/flush` |
| Tests | `GET/POST /v1/tests`, `GET /v1/tests/{id}`, `POST /v1/tests/{id}/cancel` |
| Logs/events | `GET /v1/logs`, `GET /v1/routing/logs`, `GET /v1/events`, `POST /v1/logs/clear`, `POST /v1/routing/logs/clear`, `POST /v1/events/clear` |

All calls go through the typed bridge; there are no direct webview HTTP,
filesystem, shell or process capabilities (`capabilities/default.json`).
