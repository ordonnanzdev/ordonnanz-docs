# Desktop client

`apps/ordonnanz-desktop` is the Tauri 2 Rust host; `ui/desktop` is the React 19 + TypeScript
+ Vite webview. The host exposes only named bridge commands over the daemon Unix socket;
the capability manifest (`apps/ordonnanz-desktop/capabilities/default.json`) grants
`core:default` and no shell, filesystem, HTTP or process permissions. The window stays
hidden until setup shows it and uses a strict self-only CSP.

The silent demos show the macOS desktop with simulated service responses.
The orange ring marks each action. Other platforms show their own controls.

## Notifications

{{#include media/notifications.html}}

After importing **Demo Bay**, the video opens the bell and selects **Mark all as read**.
The unread count disappears and the import confirmation remains visible.

Open the bell in the header on any page. The badge counts unread messages.
A brief preview disappears automatically. The newest 50 messages stay in
the center until you dismiss them, clear the list or reload or quit the app.
**Mark all as read** keeps the messages and resets the count.
Use **Dismiss notification** next to a message to remove only that entry,
or **Clear all** to empty the history.

**System notifications** is on by default. Turn it off under the bell to
keep connection messages inside the app. Page feedback such as saving a
profile stays inside the app. System alerts use fixed text without profile
names, addresses or error details. Allow notifications in system settings.
Use an installed desktop build on Windows or macOS. Linux needs a desktop
notification service on the session bus.

Connection alerts cover a network change, loss or return of a network route,
an interrupted VPN connection, a failed reconnect attempt and a confirmed VPN
reconnection. The system notification preference is remembered on this desktop.

Keep the desktop app running, including in the tray, to receive alerts.
During VPN use the app samples the default IPv4 route on Linux and macOS
or the active network profile on Windows every few seconds. A change that
keeps the same route or occurs between checks may go unnoticed. A network
return means a route is available. Wait for a separate VPN recovery message
or check **Connection** before assuming the tunnel is active. Alerts report
what the core did and do not initiate a reconnect.

## Monitoring and diagnostics

{{#include media/monitoring.html}}

Compare CPU and memory under the same workload. The storage totals describe files
on disk. They do not measure the memory currently used by the process.

{{#include media/diagnostics.html}}

For a timeout, record the time and open **Logs & events**. Check the surrounding
messages before attributing the failure to DNS or to the server.

## Typed desktop-to-daemon bridge (UI-04)

`apps/ordonnanz-desktop/src/bridge.rs` exposes one typed `DesktopBridge` plus Tauri commands
(`bridge_execute`, `daemon_status`, `daemon_up`, `daemon_down`, `daemon_apply`,
`daemon_profiles`, `daemon_resolve_route`, `daemon_dns_status`, `daemon_dns_flush`,
`daemon_probe`, `daemon_logs`, `daemon_events`) over `DaemonClient`/Unix socket. The Core
page uses separate native commands (`core_install_status`, `core_install_core`,
`core_configure_path`) implemented in `apps/ordonnanz-desktop/src/core_install.rs`.
Calls run
off the UI thread with a bounded timeout and optional cancellation flag; failures use one
structured `BridgeError` (stable `code`, message, optional hint, CLI `exit`, transport `kind`)
with `ordonnanz-observe::redaction::redact` applied to daemon and bridge messages.
`ui/desktop/src/bridge` mirrors the DTOs, normalizes errors at the IPC boundary, and keeps a
committed `bridge-contract.json` fixture checked by both `cargo test -p ordonnanz-desktop`
and the TypeScript typecheck.

## Component kit and theme provider (UI-14)

`ui/desktop/src/components/ui.tsx` provides the accessible primitives used by every screen
(Button, IconButton, Panel, Badge/StatusBadge, TextField/TextAreaField/SelectField, Switch,
Tabs, Dialog, EmptyState, ErrorBanner, Spinner, ProgressBar, LiveRegion, InlineCode, KeyValue).
Styles live in `components/ui.css` and consume only generated tokens and logical properties.
`ThemeProvider` resolves pack/appearance/accent/density/motion/transparency/font preferences,
writes data attributes and CSS variables on its root and `documentElement`, respects
`prefers-color-scheme`, and persists optional preferences by key.

## App shell and navigation (UI-15)

{{#include media/permissions.html}}

Status readouts use `StatusBadge` (`ui-status`): a non-interactive tone dot plus an
uppercase tracked label with no border or pill background, visually distinct from buttons;
`Badge` remains the compact tag/pill for categories, severities and protocol labels.

The shell in `components/AppShell.tsx` groups the screens in Connection, Traffic,
Network and System sections, resolves hash routes via `navigation.ts`, and provides a skip
link, landmarks, active `aria-current` state, a narrow-viewport drawer with Escape/backdrop
closing and logical/RTL-aware layout CSS.

## Theme engine and appearance runtime (UI-16)

`themeRuntime.ts` maps daemon appearance settings to/from ThemePreferences, exposes pack
metadata, resolves system dark mode and applies runtime attributes/CSS variables to the root.
Frost transparency uses token opacity with opaque and reduced-transparency fallbacks,
reduced motion disables transitions/animations, high-contrast packs thicken borders, and the
shared token stylesheet themes native scrollbars and `color-scheme` for light and dark
appearances.

## Internationalization and RTL (UI-17)

`i18n.tsx` provides English and Persian message dictionaries with interpolation and fallback,
system/locale direction resolution (`auto` mirrors Persian layouts), locale-aware number,
byte and duration formatting, an `I18nProvider` that sets `lang`/`dir` on its root and
`documentElement`, and an `ltrValueProps` helper for URLs/IPs/code inside RTL layouts.
Component CSS uses logical properties with RTL adjustments.

## Tray, menu bar and lifecycle (UI-18)

The Tauri host registers a tray/menu-bar icon with Show, Connect/Disconnect, Profiles,
Settings and Quit actions. The host reads the saved window/tray settings at startup, and
the webview pushes them with `set_window_behavior` after settings load, save, reset and
restore. **Close to tray** is off by default; when enabled, closing hides the window only if
the tray initialized, otherwise closing quits. `start_minimized` keeps the window hidden on
launch only when the tray is available. Tray setup failure is non-fatal, native title-bar
controls are explicitly enabled, and the main window is clamped to the monitor work area so
its controls remain reachable. Tray toggles call the typed daemon bridge from a worker
thread and the left-click tray action (or the Show menu item where click events are
unsupported) restores, unminimizes and focuses the main window. The primary desktop process
also owns an owner-only `desktop.sock` beside the control socket
(`apps/ordonnanz-desktop/src/instance.rs`): launching the app again through the desktop
launcher sends `show`, restores, unminimizes and focuses the existing window, and exits
without spawning a second daemon or hidden window. Stale activation sockets are replaced
safely, and launches carrying an `ordonnanz://` deep link keep the normal startup path.

The Tauri host also supervises the core daemon (`apps/ordonnanz-desktop/src/core.rs`):
on launch it attaches to a running `ordonnanzd` or starts the bundled `ordonnanzd serve`
next to the desktop executable with `--socket <control socket>` and waits for the socket
to answer. It starts the daemon with the leak-probe targets used by the connection gate
(`--probe-dns 1.1.1.1:53`, STUN `192.0.2.20:19302`, TCP echo canary
`192.0.2.30:4242`, `--canary-domain example.com`, 15-second probe timeout).
The Linux and Windows helper paths require the full probe set. The macOS helper
uses the startup checks described below. The host starts the daemon with a watched stdin pipe (`--watch-stdin`): if the
host exits unexpectedly or is killed, the pipe closes and the daemon runs its normal
teardown (forces an active session down, restores the system proxy, removes the control
socket) and exits instead of remaining orphaned. When
`window.keep_core_running_in_background` is enabled, the host requests detachment over
that pipe and waits briefly for the daemon to acknowledge it. Older cores use the original
one-way detach command. The host writes a mode-`0600` `core.pid` JSON record (`pid`, `binary`, `socket`,
`probe_config`) beside the control socket and only signals that pid after checking the
running executable. Reopening the desktop app attaches to the existing core, including a
core started by an earlier desktop version. New probe defaults apply the next time a
core starts. The System → Core page (**Core behavior**) exposes **Keep core running in
background** (`window.keep_core_running_in_background`, default off) and **Reconnect
automatically** (`window.auto_reconnect`, default on) and explains both in plain language. When Keep core
running in background is enabled, quitting the desktop app leaves the app-managed core (and
an active tunnel) running so reopening the app attaches to the same process and reads live
status, traffic, logs, profiles, routing config and settings from it. When it is disabled,
quitting the app runs a safe close: if a profile was active or starting it is recorded in a
mode-`0600` `core.reconnect.json` beside the control socket, the host forces
`POST /v1/down` (which restores the macOS system-proxy snapshot and closes the mixed
listener), then sends SIGTERM so the daemon's SIGTERM/SIGINT cleanup tears down any
remaining session, persists idle state and removes the socket. On the next launch, when the
core was not kept in the background and Reconnect automatically is enabled (and also for a
recovered daemon-restart interrupted system-proxy session), the host starts `POST /v1/up`
for the remembered profile so the connection returns without manual steps; turning Reconnect
automatically off always starts disconnected. Settings reset restores the default
`auto_reconnect = true`. If the daemon was killed before its snapshot could be restored,
startup recovery disables stale matching endpoints so the operating system's network is
not left pointing at a dead proxy. Externally managed daemons (for example a system service)
are left untouched.

## Deep links and QR share/import (UI-19)

The Tauri host parses `ordonnanz://` links in `deep_link.rs` with an allowlist (show screen,
import share link, connect with confirmation, route trace prefill), bounded parameters and
no automatic activation/import. `ui/desktop/src/deepLinks.ts` mirrors the parser for the UI;
`share.tsx` renders real local SVG QR codes with the `qrcode` package, a copyable share panel
with credential warning, QR image decoding via `BarcodeDetector` when available with a paste
fallback, and a confirmation dialog for deep-link import/connect.

## Settings screen (UI-20)

{{#include media/settings.html}}

`screens/SettingsScreen.tsx` loads/saves the typed settings document through the validated
daemon bridge, applies appearance/locale changes to the runtime providers, exposes theme
packs, locale/RTL direction, window/tray behavior (close to tray, start minimized),
macOS widget/Control Center preferences, interface mode, reset confirmation, and backup
export/restore with schema validation and an explicit user choice to include or exclude
secret fields. The **Settings** screen also contains a Linux-only **Linux desktop** section (absent on
macOS/Windows) with the optional NetworkManager connectivity-indicator workaround
(`connection.linux_networkmanager_connectivity_workaround`, off by default; takes effect
on the next connection; normal Linux use requires no change). Settings
section navigation is a row of tab-style action buttons at the top of the screen instead of
a sidebar, showing one settings section at a time. The System → Settings page contains only
app-side preferences: Appearance, Shortcuts, Window and tray, Language, Backup & restore,
Tips and **Onboarding** on every platform, plus macOS widgets & controls only on macOS and
Linux desktop only on Linux; the backup section list hides the macOS widgets section on
other operating systems, and daemon-backed options live on the Core page.
Platform-specific panels, modes, copy and tips are gated by
`ui/desktop/src/platform.ts` and omitted completely on other operating systems.

The Windows **Permissions** page includes a Windows-only **Windows helper service** card
whose native host command reads the installed/stopped/missing service state and installs or
starts it through Windows' own UAC elevation prompt (`ShellExecuteExW` with `runas`), hiding
the helper/PowerShell console windows; no terminal or command window is opened from the
desktop app. The desktop-spawned daemon and all of its Windows PowerShell/SERVICE child
processes use `CREATE_NO_WINDOW`, so opening the app does not flash a `cmd` window.
`TUN only` already provides full-device VPN capture on Windows through the helper-owned
Wintun adapter; a separate Native Windows VPN profile in Windows Settings requires the
signed MSIX VPN plug-in package and is not offered until that package is available.

Desktop onboarding is a step-by-step dialog shown automatically on first launch until the
user finishes or skips it: **Welcome**, **Check this computer** (live local-service and
capability readiness with exact supported/unavailable states and platform-specific helper/
TUN/system-proxy/native-profile explanations), **Connection mode** (supported modes enabled,
unsupported ones disabled with the exact capability reason, saving a supported fallback when
needed), and **Ready to connect** (saved mode, valid-profile count and links to Profiles,
Connection or Permissions). **Skip onboarding** is available on every step; closing the
dialog is treated as a skip and never blocks the app. **Settings → Onboarding** shows the
stored completed/skipped/pending state and offers **Run onboarding again** and **Skip
onboarding**, and the Permissions page has a **Start guided onboarding** button. Onboarding
state is desktop-local storage; it does not send data or fabricate daemon readiness.

## Keyboard shortcuts and the Shortcuts page

{{#include media/shortcuts.html}}

`shortcuts.tsx` defines one action catalog shared with the daemon defaults and the terminal
dashboard (`desktop.help`, `desktop.element-hints`, `desktop.nav.*`,
`desktop.connection.toggle`, the `tui.*` actions including `tui.details` for the terminal
details modal, and the Vim-style `tui.vim.*` actions), and combines it with the page-scoped
actions in `pageShortcuts.ts` for every screen: each screen has section jumps (for example
`1`–`8` to panels or tabs), primary actions (save, reset, refresh, connect, query, trace,
import, export, clear) and focused controls (search, filters, selectors, text fields).
Page actions use ids of the form `page.<screen>.<key>` and target elements marked with
`data-shortcut="<target>"`; because they are scoped to the active screen, the same key can
safely mean different things on different pages. `shortcutEffects.ts` applies the target
effect: `click` activates a button or tab, `focus` focuses and reveals a field, and
`section` scrolls to and highlights a panel heading. Disabled or `aria-disabled` targets are
skipped, and when a modal dialog is open only targets inside that dialog are allowed so page
shortcuts never mutate the background.

`desktop.element-hints` (default `F2`) covers every remaining interactive control on the
current page: it labels each visible button, tab, switch, link, input, select, textarea and
focusable element with a temporary single-key hint (up to the unique hint-key pool) and
exposes the hint through `aria-keyshortcuts`. Pressing the shown key clicks a button or
focuses a field; Escape, a click, scroll or resize cancels the mode. This means every page,
section, field and action is reachable from the keyboard even when it has no dedicated page
shortcut, and the hint keys never collide because they are assigned only while the mode is
active. `App.tsx` listens for `keydown` globally, checks desktop actions before the active
page's actions, keeps `F1` help available, blocks background actions while another modal is
open, and skips shortcuts while typing in an input, textarea, select, editable region or a
shortcut recorder. It also synchronizes `aria-keyshortcuts` on every `[data-shortcut]`
element, and `AppShell.tsx` adds `aria-keyshortcuts` to sidebar navigation and the header
**Shortcuts** button. Use that button to browse the current page's shortcuts and search by
action, page or key combination.

Numbered navigation shortcuts follow the sidebar order. Connections is **3**
and Logs & events is **8**. An unchanged legacy numbered preset keeps its
modifier, such as **Option** on macOS, and adopts the current numbers.

`components/ShortcutsHelpDialog.tsx` is the accessible shortcut directory overlay opened by
`F1` or the header **Shortcuts** button. It is searchable by page, section, action label,
description and displayed key, and lists the current page first (marked **Current page**),
then the desktop app, every other page and the terminal dashboard, so the full keyboard map
is available without leaving the current task. **Settings → Shortcuts** contains the same
complete searchable directory grouped by Desktop app, every page and the terminal dashboard
next to the recorder controls, and only renders its directory rows while that tab is open.
Platform-specific page actions are omitted from the directory and from conflicts on other
operating systems (macOS widgets and Native macOS permissions actions stay on macOS, Linux
desktop actions stay on Linux, and Windows sees neither).

Default bindings are OS-aware: macOS uses `meta` (displayed as ⌘) for navigation
(`⌘1`…`⌘0`, `⌘,` for Settings, `⇧⌘M`/`⇧⌘P`/`⇧⌘D` for monitoring, onboarding and
diagnostics) and `shift+meta+c` for connect/disconnect, while Windows and Linux use the
corresponding `ctrl+1`…`ctrl+0`, `ctrl+,` and `ctrl+shift+*` chords; macOS labels use
`⌘`/`⌥`/`⇧`/`⌃`. Terminal defaults are shared across operating systems (`j`/`k` for
down/up, `h`/`l` for previous/next tab, `g`/`G` for first/last tab) and gated by the
`vim_keys` switch. The daemon stores only per-action overrides so defaults resolve per
host OS, and validates the effective map (defaults plus overrides) against the canonical
chord grammar (`ctrl`, `alt`, `shift`, `meta` in that order plus one key) including
duplicate detection contextually for desktop, terminal and each page. The **Settings →
Shortcuts** tab toggles shortcuts, hints and Vim-style terminal keys, records a new chord
on click (Escape cancels, Backspace or Delete clears), resets one or all overrides to the OS
defaults, explains in plain language that keys do not fire while typing, that terminal
arrows always move/switch tabs, and that `Ctrl+C` always quits the terminal dashboard, and
blocks saving with a duplicate-binding warning. Settings are stored in `settings.shortcuts`
(`enabled`, `show_hints`, `vim_keys`, `bindings`), validated by the daemon and covered by
selective and encrypted settings backups.

## Core screen (System → Core)

{{#include media/core.html}}

`screens/CoreScreen.tsx` owns both the per-user core installer and every daemon-backed
setting. Its first tab (**Install & PATH**) loads `core_install_status` and shows the
platform, managed binary/manual/documentation directories, every core executable
(`ordonnanz`, `ordonnanzd`, `ordonnanz-helper`, `ordonnanz-server`, `ordonnanz-mcp`),
manual-page and documentation installation state (five man pages and 18 README/book pages),
and an **Install core** / **Reinstall / update core** action. Installation copies bundled
sources into `~/.local/bin`, `~/.local/share/man` and `~/.local/share/doc/ordonnanz` on
macOS/Linux (or `%LOCALAPPDATA%\ordonnanz\{bin,man,docs}` on Windows), never downloads
anything, preserves unrelated shell profile content, and fails honestly naming any missing
source binaries. Once the core is installed, an **Add core to PATH** panel appears: macOS
and Linux list zsh and bash profile targets with configured state and an **Add to PATH**
button that writes an idempotent marked `export PATH=...` block to `.zshrc` or
`.bash_profile`/`.bashrc` (preserving the rest of the file and its permissions); Windows
shows one Windows user environment target that updates the `HKCU\Environment` `Path`
registry value without expanding existing `%VAR%` references. The remaining tabs contain
the moved daemon settings: **Connection** (capsule mode selector with capability gating and
native setup tip, local proxy port, MTU, IPv6 policy, allow LAN, insecure TLS),
**Connection limits**, **Testing defaults**, **Subscriptions** (including secret HWID/custom
parameters), **Logging**, **Integrations** (API metadata, update channel and automatic
checks) and **Core behavior** (background core and automatic reconnect). All tabs share the
Settings Save/Reset toolbar and the same validated settings document; backup/restore stays
on Settings so portable backups still cover every section.

## Profiles, profile editor modal and subscriptions (UI-21–UI-24)

{{#include media/import.html}}

Select a group to view its profiles. Open the **Add** popover to create a local group, add a
profile by hand or add a subscription.

**Add profile** opens a draft. Pick a protocol to see its fields, or paste a share
link to fill them automatically. The protocol list includes VLESS, VMess, Trojan,
Shadowsocks, Hysteria 2, WireGuard, TUIC, AnyTLS, SOCKS5 and HTTP CONNECT. This
desktop core runs supported VLESS, VMess AEAD, Trojan, Hysteria 2 and TUIC
profiles and relays TCP through AnyTLS, Shadowsocks 2022, SOCKS5 and HTTP
CONNECT. Trojan and AnyTLS require verified TLS. Trojan and Hysteria 2 relay
UDP when the server enables it. Hysteria 2 and TUIC use QUIC and require a
certificate trusted by the operating system. Hysteria 2 currently uses plain
QUIC with no additional obfuscation. Shadowsocks 2022 accepts one base64 key
for the selected cipher. VMess AEAD relays TCP and UDP over raw TCP, with
optional verified TLS. WireGuard profiles can be saved and edited.
**Normal** shows protocol-specific fields and
**Advanced JSON** lets you edit the full configuration. **Import profile** is the
shorter path for one share link or JSONC document. The link can suggest a name,
which you can edit before importing. In the English desktop interface, dialog confirmations are on the right.
Cancel and Close are on the left.

To combine VLESS outbounds in a profile, use **Outbound groups** in **Normal** mode.
See [Outbound groups](routing-and-dns.md#outbound-groups) for member selection,
backup outbounds, health checks and the **Advanced JSON** workflow.

Right-click a table header or choose **Columns** to open the **Table columns** dialog.
**Profile** and **Group** always appear. Use the arrow buttons to change the order
or drag a header in the table. Changes save as you make them. Choose **Done** to
close the dialog. The layout applies across groups and is included when **Appearance**
is selected in a settings backup.

Open a row's **⋯** menu to edit, test, export, move or delete an eligible profile.
Local profiles can move between local groups. For a subscription profile, choose
**Copy to local group** and give the copy a unique name. To import selected
profiles from another installed client, use **Import from other VPN apps**.

Use **Test profile** on a row or **Test profiles** for the selected group. Enter
your own HTTP or HTTPS test address for URL and ping. **Test all** also runs TCP
and UDP checks and a DNS query. Leave the DNS override blank to use the profile's
DNS settings, or enter a UDP resolver such as `udp://1.1.1.1:53`. Each test uses
the selected profile without switching your running connection. The **Test
result** column shows each profile's latest result from the current screen.
Hover over a shortened result or focus it with Tab to read the full text.

{{#include media/subscriptions.html}}

**Add subscription** fetches the provider link and creates a group for the feed.
Select that group to update or delete the subscription. **Edit settings** opens a
dialog for its link, interval and filters. Provider URLs remain in daemon settings. The feed can contain
JSON profile data or newline-separated share links, including base64-encoded lists.
Legacy `#profile-editor` and `#subscriptions` links still open Profiles.

## Windows support (ADR-0024, WIN-01)

Windows support is specified in `docs/specs/windows-support/specs.md` and ADR-0024
(`spec/adr/0024-windows-platform-integration.md`), implemented by `WIN-01`..`WIN-15`. The
supported matrix is Windows 11 22H2+ (x64/ARM64) and Windows 10 1809+ (x64; 22H2 and LTSC
2019/2021 primary); Windows 8.1/7 and unknown builds are refused by the runtime gate with a
plain-language explanation and no capture side effects. Windows-specific Permissions,
Settings (tray panel/Windows 11 widgets), and the **Native Windows VPN profile (TUN)** mode
label are rendered only on Windows; macOS/Linux-only sections stay absent there. Every mode
stays disabled with an exact reason when its runtime capability is missing (helper service,
signed Wintun DLL, WinINET policy, packaged VPN plug-in, or Windows 11 widget package). See
[Desktop distribution](desktop-distribution.md#windows-support-and-distribution-adr-0024-win-01)
for the full compatibility and packaging matrix. The Windows helper service and standard TUN
baseline (`tun` and `tun+local-proxy`) are implemented and verified on a Windows 11 ARM64 VM;
configure the daemon's helper pipe to enable them. Windows per-user system proxy
(`system-proxy` and `tun+system-proxy` via WinINET with snapshot/readback/restore,
PAC/auto-detect preservation, policy refusal and crash recovery) is also implemented with
`connection.system_proxy` reported live; WFP/split-route/split-DNS, native VPN profile and
widget work remains scheduled and capability-disabled.

## Connection screen (UI-25)

{{#include media/session.html}}

Status labels stay on one line and use a dotted border and a light tint. Read the label to see
whether the core is idle, connecting, active or needs attention.

### What happens after Connect

Choose a group, select a valid **Active profile** and press **Connect** once. The desktop starts the
request immediately and shows elapsed time. The core prepares the selected
profile, resolves the server, starts the resolver and asks the helper to apply
the routes and firewall rules. The screen shows the current operation while
the core is starting. Short steps may finish between status updates.

On macOS, **TUN only** and combined TUN modes use the helper. They build a
session from the selected profile without creating a separate system VPN
entry. The native VPN mode has its own setup and permission flow.

The macOS helper path checks the permitted server and requests an IPv4 answer
for `example.com` through the local resolver in parallel. The server check
opens a TCP connection for TCP profiles or verifies a QUIC handshake for
QUIC profiles.
The DNS query follows the profile's rules. A local or synthetic answer can
satisfy it. If one finishes first, the screen identifies the remaining check.
Failure or cancellation tears down the attempted tunnel. **Active** means
these checks and the required local safeguards passed. Use **Test URL & ping**
to check an actual site through the profile. A TCP connection alone cannot
verify remote authentication or access to every site.

On macOS, **Core → Connection limits → TUN DNS timeout** sets the wait per
DNS upstream and for the startup server check. Choose 3, 5 (default), 10 or
15 seconds. The startup DNS deadline is twice this value plus one second
to allow fallback. The check returns as soon as the answer arrives. If the
check fails, review the profile's DNS rules and resolver availability before
increasing the timeout. Save and reconnect to apply the change.

### Cancel or recover a connection

While **Connecting**, choose **Cancel connection** or use the tray connection toggle.
Wait for **Ready to connect** before choosing another profile. A permission prompt or
a system call may need to finish first. Repeated requests for the same pending profile
share one attempt. Conflicting starts can return a busy error. A cancelled attempt
cannot publish a late connected result.

Use **Emergency recovery** if the session stalls or the core becomes unavailable.
This stops the session and clears the saved reconnect request. If the core started
by this app has exited, the app starts a replacement. A live but unresponsive core
or an unavailable external service must respond or be restarted separately.
Recovery checks the core status again before reporting idle. Idle describes the core.
Check network access and system proxy settings before reconnecting, because traffic
can use the ordinary network after disconnection.

| Interruption | What happens |
| --- | --- |
| App exits unexpectedly | A core watching the app’s input pipe receives EOF and requests teardown. A detached or externally managed core can continue running. Reopen the app to check its status. |
| Core exits during startup or shutdown | The next core reads the interrupted state and attempts cleanup. If both processes exited, reopen the app. An interrupted start alone does not request automatic reconnection. |
| Windows | Recovery uses the saved proxy snapshot and asks the configured tunnel helper to release its session, including routes, DNS rules and firewall changes. |
| Linux | The helper cleans up on control socket loss. Startup checks saved resolver and desktop proxy snapshots. |
| macOS | The tunnel helper handles session teardown. After a crash, proxy cleanup targets matching loopback endpoints. A lost in-memory proxy snapshot may require manual restoration. Native VPN sessions use the system extension stop action. |

If cleanup reports an error, check helper availability and permissions, then retry
**Emergency recovery**. The core blocks new starts while interrupted cleanup is pending.

### Connection controls and tests

Start with **Groups**. **Active profile** lists validated profiles from the selected
group. Connection remembers the last profile and opens its group when available.
Disconnect before switching groups or profiles. Use **Refresh** to reload the list
after changing profiles elsewhere.

For any local group, **Import profile** opens a dialog for a share link or JSONC
configuration and saves it to that group. **Export profile** shows a share link and
QR code for the selected profile. Both contain credentials. Share them only with
devices and people you trust. To update a subscription group, open **Profiles**, select the group and choose **Update now**.

Under **Test**, enter a public HTTP or HTTPS address in **Profile test URL** and
select **Test URL & ping**. While disconnected, only the test request uses the
selected profile. While connected, the test uses the active profile. Wait for
connection changes or recovery to finish before testing.

Open **Advanced · Connection tests** for URL / Ping, TCP and UDP speed tests, and
DNS checks while connected. The advanced test address has its own field and preset
selector. UDP tests default to the built-in STUN round-trip and also accept a
custom `udp://host:port` echo endpoint. **Test all** runs the full suite in order
and keeps running when you navigate to another screen.

**Traffic Proxy** and **Traffic Direct** show uploaded and downloaded bytes
recorded for those routing decisions in the current session. A dash means the
breakdown is unavailable. The Traffic panel also shows overall session and
lifetime totals, active duration, runtime generation and open connections.

**TCP ping** measures opening the profile stream in milliseconds. **URL time**
includes that setup, HTTPS verification when applicable and the wait for response
headers. A quick ping followed by a slow URL result can indicate a delay beyond
the profile server. A redirect counts as a reply and is not followed. Use an
address without private details. Profile tests always take the profile path and
ignore Direct routing rules; test a direct-routed site in the browser or another
client instead. A successful test does not check system routing or leak
protection.

**Why Connecting can take time.** The app validates the chosen profile once and
reuses it during tunnel setup. Server name resolution, system permissions and
route changes can still take time. Linux and Windows tunnel startup can wait for
network probes. On macOS, helper authorization or attachment to the native VPN
extension can add time. Wait for Connected before relying on the tunnel.
The native macOS provider allows 15 seconds for the core handshake and network
settings. If startup times out, check that the core is running and reconnect.
If macOS asks for approval, allow the extension in System Settings. If the
app reports a required restart, restart the Mac before trying again.
Each native VPN entry corresponds to one profile. If two entries match the
same name, remove the duplicate in System Settings before connecting.
When the app starts a native VPN session, it waits for both the core and
macOS to confirm the connection. A reconnecting provider appears as Starting.
If native mode is unavailable, check that the desktop core is running and that
the app contains its approved extension. Reopen Connection to refresh the checks.
While disconnected, open **Permissions → Native macOS VPN profile (TUN)**,
choose a validated profile and select **Install or update selected profile**.
The app switches to native mode after installation. Connect from **Connection**.
You can remove one VPN entry or confirm removal of all entries and the extension.
Both actions keep the local profiles. Connecting again can recreate a removed entry.

**Connect on demand over Wi-Fi** is off by default. Turn it on before installing
the profile to let macOS request a VPN connection on Wi-Fi. Other interfaces
are ignored by this rule. Keep the desktop app and core running in native mode
so the app can attach the core when macOS starts the tunnel. To clear the rule,
install the same profile again with the switch off. The switch describes the
next installation. The provider requests DNS for all domains through the tunnel
resolver. Live on-demand startup and DNS routing still need signed-device verification.

The screen also shows live traffic and
generation metrics, resolver/proxy identity, backend capability readiness,
loaded unavailable profiles with diagnostics and honest error/onboarding states. The Traffic
panel (Uploaded/Downloaded session, Lifetime uploaded/downloaded, Active duration,
Runtime generation, Open connections `active / limit`) is always visible, including in
Basic mode; session traffic resets on
every connect while lifetime totals persist, Active duration ticks locally every second
while active, and live byte totals come from daemon accounting (local mixed proxy chunk
counters and flow-observer closed-flow bytes) returned by `GET /v1/status`,
`GET /v1/traffic`, `GET /v1/traffic/usage` and streamed traffic samples. In Basic interface mode the technical Mode and identity/readiness panels and
expanded diagnostics are hidden; Advanced reveals them. Settings exposes the interface mode
selector (Basic/Advanced, stored locally) and a Tips panel; Core exposes the connection mode
selector and the other daemon-backed settings.

## Logs and events screen (UI-26)

{{#include media/logs.html}}

Open **System → Logs & events**. The default shortcut is **Command+8** on macOS
and **Ctrl+8** on Windows and Linux.

`LogsScreen.tsx` polls the daemon through the typed `daemon_logs`, `daemon_routing_logs`
and `daemon_events` bridge commands (NDJSON parsed line by line), filters by
level/search/hide pattern (regex when valid, substring fallback), supports follow/pause,
and renders semantic tables.
The screen keeps three tabs separate:

- **Core & app** — the daemon's existing app/core lifecycle logs from `GET /v1/logs`.
- **Routing** — the dedicated routing/connection stream from `GET /v1/routing/logs`, which
  starts recording when a profile is connected and shows router session lines, local mixed
  proxy inbound connections and active VLESS outbound results/failures, flow-loop inbound,
  outbound and connection-close events, and DNS exchanges or blocked policy decisions.
  Entries carry a category and level; the tab adds a category filter (`router`, `inbound`,
  `outbound`, `dns`, `connection`) alongside the shared filters.
- **Events** — state-change events such as up, down, apply and settings.

Choose **Export logs** to save one source or **All three sources** in Downloads. Plain
text is formatted for reading, CSV for spreadsheets, and JSON for tools. Leave
**Apply current filters** checked to export matching entries, or clear it to export
every retained entry from the selected sources.

Use a row’s copy icon to copy the full entry, including details shortened in the
table. **Copy logs** copies every matching entry in the active tab as plain text.
Hover or focus a copy button to see what it copies.

Each tab exposes a tab-specific Clear action with a confirmation dialog (Clear logs,
Clear routing logs, Clear events). Confirming calls the matching owner-only control
endpoint (`POST /v1/logs/clear`, `POST /v1/routing/logs/clear` or
`POST /v1/events/clear`), removes retained entries in memory and persisted daemon state,
shows how many entries were cleared, and leaves live recording active for new activity.

## Connections and traffic monitoring (UI-27)

{{#include media/flows.html}}

`ConnectionsScreen.tsx` polls traffic/connection snapshots plus `GET /v1/traffic/usage`,
computes live up/down rates, shows session and lifetime totals, filters flows by
transport/search and shows semantic connection rows with bytes/age, pause/resume,
stale/error notices and empty states. A Monthly usage panel selects any recorded UTC month
(`YYYY-MM`) and shows month uploaded/downloaded/total plus a per-profile/config breakdown
table. `ProfilesScreen.tsx` loads the same usage ledger and shows lifetime traffic used
per profile (upload/download) in both Basic and Advanced modes and in the selected profile
detail. The daemon persists lifetime per-profile and monthly totals in `daemon-state.json`
and attributes live bytes to the active profile while connected.

## Network Testing (UI-28 and UI-30)

Open **Network → Network Testing**. The default shortcut is **Command+6** on
macOS and **Ctrl+6** on Windows and Linux. The page has two tabs. Switching tabs
keeps your inputs and results. The default keys **8** and **9** open the two
tabs when you are on this page. Other test shortcuts act on the selected tab.

### Connection tests

Choose **Connection tests** to run URL, latency, TCP ping, exit IP, TCP/UDP
throughput, DNS, service or compound tests through the active profile. Choose a
test URL preset or enter your own address. **Run test** and **Refresh** sit at
the right of the testing panel in English. The job list shows queued, running
and finished tests and lets you cancel a job. Open a result to see its
measurements or why a result is unknown. UDP tests default to the built-in
STUN round-trip and can use a custom `udp://host:port` echo endpoint.

{{#include media/testing.html}}

### Route trace

Choose **Route trace** to check how the active router would classify a domain
or IP without sending traffic to it. Enter the destination, TCP or UDP, and a
port. **Decision** shows the matched rule or final fallback, the outbound and
the route generation. **Evaluated rules** shows which rules the router
checked. Hover over a shortened outbound name or focus it with Tab to read it.

{{#include media/trace.html}}

Existing `#testing` and `#route-tester` links open the corresponding tabs.

## Routing Core and Routing System (UI-29)

{{#include media/routing.html}}

The editor previews a policy. Switch to **Routing System** to see how the
current network and routing stages fit together.
Use **Outbound groups** in the visual editor to assign several VLESS outbounds
to a rule or to unmatched traffic. The [outbound group guide](routing-and-dns.md#outbound-groups)
covers the selection strategies and the settings shared between the form and **Advanced JSON**.

{{#include media/network.html}}

**Routing Core** has **Routing** and **DNS** tabs. The Routing tab retains the
visual editor and **Advanced JSON** for the same document. Advanced interface mode
opens the JSON editor by default. Switching to DNS keeps the routing draft.

- **Routing flow preview** shows the draft from capture through the routing
  decision to direct, proxy or reject. Select a node to inspect its details
  and open an action such as adding a rule or outbound, editing the fallback
  or opening DNS.
- **Outbounds**, **Outbound groups** and **Routing rules** use tables. Open
  the row’s **⋮** list for its available actions. The outbound reachability
  check reports its result next to the row. Use **Move up** or **Move down**
  to change rule priority. The first matching rule wins.
- **Add rule**, **Edit rule** and **Edit final fallback** open dialogs. Rule
  matchers still support suggestions and tokens for domains, IP/CIDR, GeoIP,
  Geosite, network, protocol and process. Saving a dialog updates the draft.
  **Validate route** runs the daemon checker and **Apply** activates the draft.

With no proxy outbound defined, unmatched traffic follows the final fallback,
which defaults to `direct`. **Reset to default** keeps custom rules and bypass
rules while restoring a proxy fallback. **Full reset** replaces the document
after confirmation. **Reset changes** restores the last applied document.
Both editing modes keep bypass preset downloads, custom sources, job progress
and daemon readback of the applied document.

`RoutingSystemScreen.tsx` (Routing System) displays the live read-only OS network map from
`GET /v1/network/map`: hostname/platform, interfaces and addresses, default and full routing
tables, DNS servers/search domains and system proxy state with collector notes. The
**Other VPN and proxy software** panel lists software found by name (running/not running,
category, path, local ports and evidence) together with warning notes for possible
conflicts and an orphan-leftovers section (removable leftovers are cleaned automatically
after a safety re-check, protected items owned by a running client app are kept, manual
items need your attention), explains the checks honestly, and gives a beginner tip for
what to do if a listed VPN or proxy keeps ordonnanz from connecting. Profiles adds an
**Import from other VPN apps** panel that lists detected client data sources and their
profiles (importable or skipped with the reason), imports them into ordonnanz, shows a
per-profile result summary, and offers a delete-source-files checkbox only for sources
whose standalone files can be deleted after a successful import (off by default, with a
plain-language irreversible-action warning; shared databases are always kept). A
**Network flow overview** graph at the top combines the map with `/v1/status`, `/v1/proxy`
and `GET /v1/routing/config`: Device/apps → capture layers (TUN, local mixed proxy, OS
system proxy and its bypass list) → Routing Core rules/bypass lists (`direct`/`reject`/
`tunnel` with matcher tags such as `geosite`, `geoip`, `ip_cidr`) → outcome lanes
(Direct/bypass, VLESS tunnel, Block/reject), with a DNS path row. Everything wraps inside
its node at desktop and mobile widths.
`SettingsScreen.tsx` Appearance defaults to System, follows the OS light/dark theme, and can
override to Light or Dark; selecting a theme pack also applies the pack's native mode (Light
for Daylight/Frost, Dark for Midnight/High contrast, System for the System card), so Midnight
and High contrast render dark even on a light OS while System tracks OS theme changes. All
form controls share one height formula. Settings is
tab-based through the shared accessible `Tabs` component: the section tablist lists every
settings section, **Appearance is active by default**, and clicking a tab reveals only that
section's panel underneath while the Save/Reset toolbar and unsaved draft edits persist
across tab switches. Inactive panels stay mounted with the native `hidden` attribute so
each tab's `aria-controls` target exists while only the selected panel is visible.
Backup & restore lets
you choose exact settings sections, choose whether **Include secrets in backup** is on
(off by default; a visible note explains that plain backups with secrets are readable and
that excluding secrets keeps current local secrets on restore), optionally encrypt the
backup with a passphrase (ChaCha20-Poly1305 + PBKDF2-HMAC-SHA256), and restore only the
included sections while displaying schema-1/2 validation errors clearly.

`MonitoringScreen.tsx` (System -> Monitoring) polls `GET /v1/system/monitoring` every two
seconds and shows managed storage totals, each storage location and config file with exact
paths/sizes, and every running component process with CPU, RAM, virtual memory, state,
uptime, executable path/size, disk counters and GPU utilization where measurable. The
summary shows **Core uptime** (daemon) and **App uptime** (desktop host) separately, and
each process row has its own **Process uptime** column, with a plain-language note that the
background core can keep running after the desktop app closes. On macOS
virtual memory is shown as unavailable ("—") with an explanatory note because the OS virtual
size includes hundreds of GiB of reserved address-space guard mappings and would otherwise
be misleading as memory usage; Linux and Windows keep showing it. Windows collects
component CPU, RAM, virtual memory, executable paths and disk counters from native process
APIs instead of relying on a Unix `ps` command; Linux reads full executable paths from
`/proc/<pid>/exe` and disk counters from `/proc/<pid>/io`. Unavailable counters and platform
limits are listed as honest collector notes; auto-refresh can be toggled and manually
refreshed.

## Routing Core DNS tab (UI-31)

{{#include media/dns.html}}

In the demo, **Test sites** compares two names entered on separate lines.
Read **Route**, **Resolver** and **Path** for each answer. The sample policy
sends `wiki.team.example` directly to local DNS and resolves `outside.example`
through the tunnel. Your active rules determine which path each name uses.

Open **Network → Routing Core → DNS**. Old `#dns` links still open this tab.
If a previous core is still running after an update, the DNS tab keeps site tests
and pipeline status available. Restart the updated core when it is safe to disconnect
to restore resolver choices and the path map. On macOS, follow the
[local update verification steps](desktop-distribution.md#verify-a-local-update-on-macos)
if reopening the app leaves the previous core running.

Choose **Edit DNS choices** to change the two resolvers. Select a preset or
**Custom DNS** independently for **Remote DNS** and **Local DNS**.

- **Remote DNS** resolves proxied names through the tunnel. A custom resolver
  can be a UDP IP address, a DoT endpoint such as `tls://resolver.example:853`,
  or a DoH endpoint such as `https://resolver.example/dns-query`. Use DoT or DoH
  if your profile can carry only TCP.
- **Local DNS** resolves direct names over the physical network. Use captured
  system DNS, a preset, or a custom UDP IP address such as `192.0.2.53` or
  `udp://[2001:db8::53]:53`. An address without a port uses UDP port 53.

**Apply DNS choices** saves the selection through `/v1/dns/preferences`.
An active tunnel reconnects to pick up the change. macOS native mode uses the
new choices on its next connection. The tab also shows a DNS network path map
for both lanes (routing decision, resolver, physical network or VLESS tunnel, plus explicit
DNS rules), and test multiple sites at once. Each site result shows its routing decision
(outbound, rule/final, stage), resolver tag/address, path (`Remote · VLESS tunnel`,
`Local · physical network`, cache/hosts or blocked before resolution) and latency, alongside
the existing active-pipeline summary, cache flush and resolver catalog. When the active
profile's outbound cannot carry UDP DNS (for example VLESS Vision), it explains that plain
DNS cannot work, recommends public DoH/DoT resolvers (Cloudflare, Quad9, Google), disables
plain UDP remote options and automatically probes `/v1/dns/probe` to show which endpoints
answer through the active profile. Local DNS choices use the system-captured resolver or an
explicit local UDP resolver bound to the physical interface on macOS, Linux and Windows.

## macOS Network Extension provider and IPC

`apps/ordonnanz-desktop/macos/NetworkExtension/PacketTunnelProvider.swift` is the
`NEPacketTunnelProvider` system extension built as
`Contents/Library/SystemExtensions/org.ordonnanz.desktop.packet-tunnel.systemextension`
(`CFBundlePackageType = SYSX`, `NEProvider.startSystemExtensionMode()`, provider class and
`NEMachServiceName` in Info.plist). `TunnelManager.swift` manages one
`NETunnelProviderManager` per ordonnanz profile, `SystemExtensionManager.swift` drives
`OSSystemExtensionRequest` activation, approval tracking, deactivation and installed
properties, `NetworkExtensionBridge.swift` exposes the bounded host C ABI, and
`PacketTunnelXPC.swift` hosts the signed provider's named XPC endpoint with daemon
code-signing team and `Contents/MacOS/ordonnanzd` path checks. Both sides use the framed
IPC codec shared with the daemon as `ordonnanz_platform::ne_ipc` (version 1, 8-byte header,
4096-byte bounded payload, Start/Stop/Status/Packet/Ack/Error).

With no override the desktop host starts `ordonnanzd serve --ne-mach-service
group.org.ordonnanz.desktop.packet-tunnel`; on Connect the host starts the native profile
through the Swift lifecycle bridge and the daemon's `POST /v1/ne/attach` connects to the
provider's XPC endpoint using the `NeXpc.swift` shim. The legacy development path remains
explicit: setting `ORDONNANZ_NE_SOCKET=<path>` starts `ordonnanzd serve --ne-socket <path>`
and configures the provider with that owner-only socket. In both transports the provider
sends `Start`, the daemon activates the profile, resolves and pins the VLESS outbound server
before routes change, and returns the resolved server IP in `Ack`. The provider then
installs IPv4 `10.0.0.2/24` default routing with the outbound server excluded, an IPv6
default route (direct IPv6 TCP and UDP terminate; fragments and extension headers fail
closed), DNS `10.0.0.1` and the configured MTU. Packet frames flow to the daemon's TCP
terminator and UDP relay; intercepted IPv4 DNS queries resolve through the active DNS
pipeline/VLESS UDP upstream. TCP and UDP flows terminated here report their VLESS `Proxy`
decision as soon as they start, so live Connections counts and session bytes appear under
Proxy instead of staying Pending. `Stop`, disconnect or a control-API `down` tears the session
down; malformed frames, invalid configuration/acks, invalid peer signatures and IPC
failures fail closed.

The **Permissions -> Native macOS VPN profile (TUN)** page automates setup: one action
requests system-extension activation, opens System Settings at General > Login Items &
Extensions > Extensions > Network Extensions when approval is needed (with an explicit
**Open Network Extensions in System Settings** button), polls while macOS waits for the
single approval, sets `connection.mode = native`, installs the non-secret native VPN
profile, and offers removal/deactivation (all ordonnanz native profiles). In Connection,
selecting the native mode before setup completes shows a setup-required tip with **Open
Permissions** and keeps Connect disabled until the extension is activated. The final
Network Extensions toggle is a macOS GUI security confirmation: scripts or `sudo` cannot
approve it, and `systemextensionsctl developer on` only relaxes the install-location check
without granting the restricted Network Extension entitlement. The connection mode
`Native macOS VPN profile (TUN)` is enabled only when the daemon reports
`connection.native_vpn`. On macOS the standard TUN / TUN + system proxy / TUN + local
proxy modes use the privileged `utun` helper: the desktop app installs it once on first
TUN use (or via **Install TUN helper once** on Permissions) with the standard macOS
administrator authorization prompt. Setup copies the helper to
`/Library/PrivilegedHelperTools/org.ordonnanz.tun-helper` and bootstraps a per-user
`/Library/LaunchDaemons/org.ordonnanz.tun-helper.<uid>.plist` LaunchDaemon running it as
root. The stable per-user socket is `/var/run/ordonnanz/helper-<uid>.sock`, owner-only and
bound to the invoking uid. The helper opens a `utun` interface, routes traffic through it,
pins the server route through the physical default gateway, installs the PF guard/permit
rules, forwards loopback DNS to the daemon resolver and restores routes/PF/DNS on
disconnect. It stays resident with all machine state removed after teardown across app
launches and reboots, so reconnect never asks for administrator authorization again; the
prompt only returns when a bundled app update changes the helper binary and the installed
copy must be refreshed. While connected the helper also watches the physical default route
read from the routing table (ignoring the tunnel's own scoped and split default routes, so
its own route changes are never mistaken for a network change) and repairs the bring-up
state after a real interface or gateway change; the daemon health monitor detects route
changes or a stopped flow loop, automatically reconnects the active
profile with backoff (waiting while no default route exists), and records diagnosed
reconnect/network events for the Diagnostics screen. In TUN mode the captured resolver uses
split DNS: direct-routed names resolve through the local/system resolver captured before
DNS capture (on the physical interface, with a helper direct permit), while proxied names
use the remote resolver through the VPN tunnel (`udp://1.1.1.1:53` when no profile DNS
section is configured); explicit DNS rules and `detour` tags select their configured path,
and unsupported schemes fail closed. The daemon periodically probes the VPN server so it
reconnects after a network change even when the default route looks unchanged. The physical default-route interface and gateway are discovered at
runtime and re-read as the network changes; direct sockets bind the current physical
interface, and captured DNS snapshots/restores each network service's original servers
rather than clearing custom DNS. TUN flows follow the active routing/bypass rules for TCP and
UDP: direct rules connect through the physical interface (with a helper PF permit and no
route hijack), reject rules fail closed, domain rules match recently resolved answer IPs,
and applying/bypassing routing rules hot-swaps the live runtime. Each per-flow TCP listener
is scoped to its destination address and port so a stale listener on a shared port cannot
steal another destination's handshake, and direct TCP dials retry with bounded timeouts on
fresh source ports. A network change also re-applies captured DNS and flushes
the system DNS cache. The app bundle declares `NSLocalNetworkUsageDescription` and
requests macOS Local Network permission for TUN mode; the Permissions TUN card shows
**Request Local Network access** and **Open Local Network settings** so a denied prompt
can be corrected in System Settings. Unsigned/ad-hoc
builds show an explicit signed-build requirement instead of a fake
activated state for the Network Extension mode, with **Sign with my Apple credentials…** opening the in-app signing helper
(auto-detected own keychain identity + matching provisioning profiles or file picker, staged
signing/verification, automatic swap/reopen, and standard macOS admin authorization only if
the app folder is not writable); system-proxy mode remains usable. Apple-issued provisioning
profiles must come from the user's own developer account and are detected from standard
profile folders when installed; the helper dialog lists the exact App IDs/capabilities and
has buttons for the Apple Developer portal, Xcode, the profiles folder, and refresh.

Live signed-extension smoke, notarization and system-extension approval are blocked until
a Developer ID Network Extension provisioning profile is available (UI-34); the local
Swift typecheck, plist validation, platform codec tests and daemon integration test run
without signing. The core terminates IPv4/IPv6 TCP and direct IPv4/IPv6 UDP datagrams and
intercepts IPv4 DNS; IPv4/IPv6 fragmentation, IPv6 extension headers and multi-queue
batching remain open.

## macOS widgets and Control Center controls

`OrdonnanzWidgets.appex` is the embedded WidgetKit
extension: a desktop/Notification Center widget (macOS 14+) and a Control Center/menu bar
control guarded for macOS 26+. The host worker or the headless background agent
(`apps/ordonnanz-desktop/src/native_surfaces.rs`) writes a bounded non-secret
`status.json` snapshot and processes validated command files from the extension; macOS
12-13 keep the window/tray fallback, and stale/unavailable snapshots never show connected.
The shared App Intents action layer lives in
`apps/ordonnanz-desktop/macos/Shared/Sources/NativeSurfaceActions.swift` and reports a
truthful failure when the surface snapshot is stale or actions are disabled instead of
pretending success.
When the app runs from its macOS bundle it installs and starts a per-user LaunchAgent
(`~/Library/LaunchAgents/org.ordonnanz.desktop.surfaces.plist`, label
`org.ordonnanz.desktop.surfaces`) that runs the bundled executable with
`--native-surfaces-agent`. The host worker and headless agent elect exactly one writer
through an owner-only `worker.lock` file: the agent waits while the desktop app owns the
worker, takes over when the app quits, keeps the daemon core available and continues
polling status, executing widget/control actions and refreshing WidgetKit/Control Center
while the GUI app is closed. When the LaunchAgent cannot be installed or loaded (for
example running the unbundled development binary), the embedded host worker remains the
fallback and quitting the app marks the snapshot unavailable as before.
The widget shows the current connection state and profile, a live relative timer for when
the status snapshot was last updated, session and total upload/download traffic, active
connection count, and a selectable list of valid profiles in the medium and large families
(replacing the old cycling profile-switch button). Selecting a profile persists it as
`native_surfaces.target_profile` and switches the active connection when already connected;
the Connect button connects the selected profile. The medium widget keeps the
selected profile in view. If the list changes, a button for a removed or hidden
profile cannot queue a selection. Quick actions also cover
connect/disconnect and open app. The Control Center/menu-bar toggle applies
immediately: its App Intent writes a bounded non-secret pending connection value and asks
WidgetKit/Control Center to reload, while `currentValue` prefers that pending value until
the host writes the confirmed snapshot and clears `pending.json` (the pending value also
expires after 20 seconds so a missed command never sticks).
If the worker stops responding, the control reports unavailable. An error
or disabled actions clear the pending toggle and restore the reported state.
The **Settings -> macOS widgets & controls** section edits `settings.native_surfaces`:
target profile for widget/control actions (active/last used or a picked profile),
interactive actions on/off, profile-name visibility, widget refresh interval
(5/15/30/60 minutes), and widget icon shown in the widget's top-right corner (the
workspace app icon by default, built-in macOS SF Symbols, or one user-selected image
converted and stored for the widget only; the app, Dock and menu-bar icons stay the
workspace artwork). Changes save through the daemon settings API and apply on the next
snapshot refresh; selective backups include the `native_surfaces` section. Native macOS
VPN profile support uses the signed Network Extension system extension described in
`spec/adr/0022-native-macos-profile.md` and the Permissions page above.

## Linux distribution support (UI-56..UI-65, ADR-0023)

Linux profiles are **app-managed ordonnanz profiles**: the desktop app and CLI list,
select, activate and report them through the existing typed daemon bridge/control API.
They do not appear in GNOME/KDE NetworkManager VPN menus and no NetworkManager VPN
plugin, keyfile or D-Bus service is shipped in this phase. The daemon reports the
`connection.linux_profile` capability only on Linux when a helper/TUN session is
configured and at least one ordonnanz profile exists; otherwise the detail gives the
actionable reason (no helper configured, no profiles configured, or non-Linux platform).
On Linux it also reports runtime `connection.linux_helper` (socket configured, polkit
authorization), `connection.linux_tools` (`ip`/`nft` presence), `connection.linux_init`
(systemd or OpenRC/Alpine detection and no GUI autostart toggle) and
`connection.linux_dns` (resolver provider order and capture address); `connection.tun`
requires both the configured helper socket and usable tools instead of compile-time OS
alone. The Permissions screen shows a Linux distribution setup panel with these live
cards and plain-language guidance for polkit prompts, systemd versus OpenRC/Alpine, DNS
capture, desktop-proxy limits, app-managed profiles and local-proxy fallback. Profiles
never carry credentials into capability details, bridge errors or helper IPC.

Linux distribution packaging follows `spec/adr/0023-linux-distribution-integration.md`:
Debian/Ubuntu, Fedora/RHEL-family, openSUSE, Arch and Alpine (CLI/daemon/helper/server/MCP
without desktop GUI). On systemd distributions the helper runs as `ordonnanz-helper` with
`CAP_NET_ADMIN`/`CAP_NET_RAW` and `/run/ordonnanz/helper.sock` is authorized per peer with
`SO_PEERCRED` plus polkit (`pkcheck` from fixed absolute paths; the action policy's
`org.freedesktop.policykit.owner` annotation trusts `unix-user:ordonnanz-helper` for
cross-identity peer checks). The first successful approval is remembered for that user in
the helper-owned `/var/lib/ordonnanz-helper/authorized-uids` file, so later connections,
reconnects and desktop restarts do not reprompt until an administrator removes the file and
restarts the helper; the helper itself keeps listening across disconnect/reconnect
sessions. Linux works without touching NetworkManager by default. An optional
**Settings → Linux desktop** switch
(`connection.linux_networkmanager_connectivity_workaround`, default off) temporarily
suspends NetworkManager's physical-interface connectivity check while a TUN session is
active (the packaged polkit rule allows only `ordonnanz-helper` to toggle that property)
and restores it on disconnect or after a helper crash, so GNOME/KDE does not show a
misleading question-mark indicator when needed without adding any direct-egress firewall
exception. DNS traffic is captured by the helper's
nftables redirect without extra resolver
admin prompts; a root-run daemon can also manage systemd-resolved, openresolv or a
snapshotted `/etc/resolv.conf` through `/v1/status`/logs. Transport/DNS `SO_MARK`
values are applied by the helper to socket descriptors the unprivileged daemon passes over
that authenticated connection (`SCM_RIGHTS`), restricted to allowlisted marks, so TUN-only
mode works without granting network capabilities to the daemon. On Alpine/OpenRC the same
helper user uses file capabilities, OpenRC scripts supervise the daemon and helper as
dedicated users, and package scripts create the users, groups and directories described in
`docs/book/src/operations.md`. DNS while connected, GNOME/KDE system-proxy support and
network fallback behavior are recorded in ADR-0023 and delivered by UI-59/UI-60.

## Test harness and end-to-end coverage (UI-36)

`testFixtures.tsx` provides shared settings/status/test fixtures and `renderWithProviders`.
`workflow.test.tsx` renders every screen inside the shell with landmarks/title assertions;
component tests cover each screen's states; `npm --prefix ui/desktop run test:all` runs
typecheck, Vitest and production build. The Rust integration test
`apps/ordonnanz-desktop/tests/desktop_smoke.rs` runs the built binary with `--smoke` and
checks capability/CSP/bundle invariants.

## Accessibility and design validation (UI-37)

Static/component accessibility checks cover accessible names, landmarks, labeled fields,
live regions, focus visibility, reduced motion/transparency, logical RTL properties, coarse
pointer targets and token contrast. See `docs/specs/desktop-client/a11y-validation.md` for
the verified checklist and the real screen-reader/browser limitation.

## Security review (UI-38)

The desktop threat model and security review are maintained in
`docs/specs/desktop-client/security-review.md`, with regression tests covering least-
privilege capabilities/CSP, bridge path validation/redaction, deep-link confirmations, secret-
free fixtures, bounded extension IPC and signed update validation.

## Live core status and profile editing

The desktop header polls `GET /v1/status` and shows the live core state, active profile and
generation on every screen; Connection polls faster during `starting`/`stopping` transitions
and `POST /v1/up` returns as soon as the daemon records `starting`, so other screens stay
usable while macOS applies system-proxy settings. The Profile editor modal loads the
selected profile's configuration when it opens, shows a loading or error state if the
daemon cannot provide it, and never hardcodes a profile name.

## Length-limited text and custom tooltips

`TruncatedText` (wrapped by panel titles, badges, key/value values, field hints, errors,
notices, table cells, profile paths and the core status profile) enforces a grapheme-aware
character limit (default 64, configurable per use) and CSS ellipsis when available width is
narrower. Truncated triggers are keyboard focusable, keep the full text in the accessible
name/content, and reveal it in a custom `role="tooltip"` portal positioned inside the
viewport on hover or focus; Escape and mouse leave close it. Native `title` tooltips are not
used for these values.

## Core memory bounds

Open **Core → Connection limits → Advanced tunnel settings** to adjust memory
and CPU use for TUN traffic. Choose **Save**, then reconnect. Proxy-only
connections keep their own limits. **Restore tunnel defaults** resets only
the tunnel tuning fields in the form, including the helper DNS timeout on
macOS. Save and reconnect to apply the reset.

| Setting | Choices | How to choose |
| --- | --- | --- |
| TCP buffer per direction | 16, 32 or **64 KiB** | Each connection has one send and one receive buffer. Try 32 KiB if many connections stay open. Raise it if transfers slow down. |
| TCP queue depth | 4, 8, 16 or **32 chunks** | Each direction has its own queue. Try 8 chunks to limit memory during bursts. A smaller queue pauses the sender sooner. |
| Tunnel polling interval | 5, **10** or 20 ms | Try 20 ms for fewer timer wakeups. Shorter intervals can reduce the wait for replies at the cost of more CPU wakeups. Incoming packets also trigger processing. |

Bold values are the defaults. Change one setting at a time and compare the
same workload after reconnecting. For example, 32 KiB buffers and 8 chunks
give each TCP connection 64 KiB of socket buffers and up to 192 KiB of queued
payload. The queues fill on demand. The displayed capacities exclude protocol
state, in-flight data and other memory used by the core.

The local mixed proxy caps concurrent client flows at `connection.max_connections`
(default 384, configurable 1..=4096 in Core → Connection limits): excess connections
are closed and a bounded warning is recorded in the routing log. The current open count is
reported on Connection. Each
proxied direction copies in 4 KiB chunks (`COPY_BUFFER_BYTES`), so idle and active local
proxy flows hold fixed small buffers instead of growing with traffic. The control API's
log, routing-log and event rings and the TUN flow table remain bounded as documented above.

When a TUN TCP transfer slows down, the core pauses reading once the queue fills
and resumes as the receiver catches up. The default queue holds 32 chunks per
direction (up to 16 KiB each for uploads and 8 KiB for downloads). The bridge
keeps at most one partial download chunk outside those queues. These limits cover
queued data only. Total memory also depends on the number of open connections,
socket buffers and the selected protocol.

The shared data-plane limits are the same on Windows, Linux and macOS. TUN TCP termination
caps active flows at `NetstackConfig::max_flows` (default 1024) with fixed per-direction
socket buffers (`tcp_buffer`, default 64 KiB); the UDP relay shares that flow limit and
evicts least-recently-seen associations while expiring idle ones after 60 seconds. The
loopback DNS resolver allows at most 64 in-flight queries across UDP and TCP and 64 live
TCP connections, returning SERVFAIL on query overload and applying accept backpressure on
TCP; IPv4 DNS over the Network Extension path is separately capped at 32 in-flight queries.
The Windows helper packet channel keeps bounded frame queues and drops excess inbound
packets instead of buffering without limit. On macOS arm64 release `ordonnanzd`, measured resident memory was about 8 MB idle, 9 MB
connected, **11 MB RSS / 4.0 MB physical footprint with 150 fresh concurrent local-proxy
connections** (still 11 MB after 8 KiB and 64 KiB echoes on every flow; 150 x 64 KiB echo
completed in 0.11 s), and it stayed at 11 MB across repeated 150-flow open/close batches.
Earlier 384-flow batches stayed around 16-18 MB, keeping the core well below the 30 MB
target during proxy use.

## Desktop webview memory and polling hygiene

The React webview keeps theme context setters stable (`useCallback`) so the App settings
effect cannot re-fetch and re-render in a loop. Periodic polling in the shell and screens
pauses while the document is hidden, status polling only replaces header state when a
displayed field (state, profile or generation) changes, unchanged log/proxy/traffic
snapshots keep their previous object identity, and inactive `Tabs` content is mounted only
when selected by default (Settings opts into `keepMounted` to preserve hidden panels).
Logs & events tables render at most the newest 250 matching rows per table with a visible
note. Export logs includes every entry in the chosen scope, even when the table is capped.

## Development

{{#include media/launch.html}}

```bash
npm --prefix ui/desktop install
npm --prefix ui/desktop run dev      # http://localhost:4180
cargo run -p ordonnanz-desktop       # Tauri window
cargo run -p ordonnanz-desktop -- --smoke   # headless startup check
# Native macOS tunnel provider session socket:
cargo run -p ordonnanz-daemon -- serve --ne-socket "$TMPDIR/ordonnanz-ne.sock"
ORDONNANZ_NE_SOCKET="$TMPDIR/ordonnanz-ne.sock" cargo run -p ordonnanz-desktop
```

## Build prerequisites

- macOS: Xcode command line tools and WebKit (system framework); no GTK packages needed.
- Linux: webkit2gtk 4.1, GTK 3, pkg-config and libsoup development packages. Tauri's GTK3
  binding transitive dependencies may need a documented `deny.toml` advisory exception;
  do not add one silently.
- Windows: Windows 10 1809+ x64 or Windows 11 x64/ARM64, WebView2 runtime and MSVC build
  tools; Windows 8.1/7 are refused by the runtime compatibility gate (ADR-0024).
- Always build the UI before a release bundle so `ui/desktop/dist` exists for Tauri's
  `frontendDist`; `cargo xtask check` itself does not run Node.

The UI tokens are shared with the panel via `ui/tokens/dist/tokens.css`; theme packs and
accessibility rules are in [Design tokens](design-tokens.md).
