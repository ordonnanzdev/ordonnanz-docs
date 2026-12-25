# Desktop client

`apps/ordonnanz-desktop` is the Tauri 2 Rust host; `ui/desktop` is the React 19 + TypeScript
+ Vite webview. The host exposes only named bridge commands over the daemon Unix socket;
the capability manifest (`apps/ordonnanz-desktop/capabilities/default.json`) grants
`core:default` and no shell, filesystem, HTTP or process permissions. The window stays
hidden until setup shows it and uses a strict self-only CSP.

The **alpha** badge beside the app name in the sidebar marks an early version of the desktop client.

The silent demos show the macOS desktop with simulated service responses.
The orange ring marks each action. Other platforms show their own controls.

## Desktop layout

Compact **Connection** keeps the everyday flow in front: current status, selected profile,
**Connect** or **Disconnect**, the shared **Live traffic** chart with its legend and four real
metrics, and an action row for profile tests, network testing, export and import. The chart
shows an honest empty state while disconnected and a waiting message until real samples arrive.
**Profile and group**, **Profile test and connection tests**, and **Connection mode** open from
labelled disclosures when needed; errors, ongoing actions and **Emergency recovery** on a stuck
or failed session remain visible. **Session details** sits beside the chart in both layouts by
default and can be collapsed from **Details**. Detailed adds roomier spacing, a taller chart
and wider help text without changing the controls. Circled **!** help opens the same contextual
popover in both layouts. Logs and Profiles place lower-frequency export and add actions in
**More actions** menus, keeping destructive actions separate.

The desktop opens in **Compact** by default. Find **Connection**, **Profiles**,
**Connections**, **Routing Core**, **DNS**, **Optimizer**, and **Settings** together at the top
of the sidebar. **Optimizer** sits directly above **Settings** in both layouts. On a narrow
window, select **Open navigation** beside the page title. On desktop, an accessible
collapse/expand button beside the page title switches the sidebar between its full width
and a slim 72 px icon-only rail. The rail keeps every destination available with icons,
tooltips and accessible names, hides no focusable controls, and restores profile quick
access when expanded; the preference is remembered across navigation and reload, stays out
of phone and tablet drawers, restores when returning to desktop width, and mirrors in RTL.
On Compact fine-pointer desktops the rail uses compact 40 px icon targets and a thin
scrollbar so every destination stays visible even at 720 px window height; coarse pointers
and Detailed keep 44 px targets.
The **Connection** page shows traffic
above the test tools. On desktop the page header keeps the title, essential status and
contextual actions together, while **Documentation** and **Shortcuts** form a quiet utility
group. On tablet and phone those utilities move into the header's **More** menu so the title,
status, notification bell and contextual actions stay readable without crowding. The
**Settings** and **Core** pages use grouped vertical section rails on desktop (borderless,
with semantic section icons, group labels and a quiet tonal active row) and a labelled
section selector on tablet and phone. Other tabbed pages and editor modes use borderless
horizontal tabs with icons and a soft accent underline; horizontal sets stay content-sized
on desktop and wrap onto additional rows on narrow screens instead of hiding destinations
off-screen or scrolling sideways. Category and filter buttons use borderless tonal chips
while keeping group/pressed semantics rather than tab navigation.
Throughout Compact, sections are separated by dividers and related controls
use less space. Warnings, required instructions, and results stay beside the
controls they refer to. Select a circled **!** beside a label, field, or section
to open help in a popover. Click outside, select the icon again, or press
**Escape** to close it.
Action menus share one row layout with optional icons and separators, danger actions kept
last, arrow/Home/End navigation, same-trigger toggle, outside-click and Escape dismissal, and
a phone-friendly sheet when the viewport is narrow. A closing menu keeps its exit until the
animation finishes even if its trigger is clicked again. Text triggers include a subtle chevron
that rotates when expanded; row actions keep the shared **Actions** icon. The **Notifications** bell opens an inbox
that marks individual items read or unread, dismisses single items, confirms **Clear all**, and
shows an honest empty state. Dialogs keep their title and actions visible while long content
scrolls, become bottom sheets on phones, and restore focus when closed. Dialogs, sheets,
action menus and notification previews fade or slide closed with their inert state removed
from focus immediately. Conditional dialogs retain their last committed view for the short
exit while action handlers, saves and parent state changes complete without waiting; the
backdrop fades only its background color, and the mobile drawer backdrop fades independently
while the closed drawer is inert. Page content enters only on a real route change rather
than on telemetry ticks. Motion uses the shared 150 / 220 / 320 ms duration tokens, with
panels and dialogs at 260 ms and exit timers synchronized to the closing animation, and
reduces to near-zero when reduced motion is preferred; OS and in-app reduced motion
disable looping animations while keeping static status, and looping motion pauses offscreen
or while the window is hidden.

The **Font size** preference also scales inherited typography, controls, card padding and
header spacing within bounded limits while keeping touch targets at least 44 px on touch and
narrow layouts. System or browser zoom continues to work normally; the app never multiplies
raw device pixel ratios.
Dialogs also use the circled **!** beside their title for general help. In
**Logs & events**, refresh and pause are grouped separately from the actions
that export, copy, or clear log entries.
For more explanation, open **Documentation** in the Compact header. The
guide opens in your browser while the app keeps your current page open.

In Compact, the **Tools** and **System** sidebar groups stay collapsed until you open them.
To return to the original layout, open **Settings → Appearance → Desktop layout**
and choose **Detailed**. The choice takes effect immediately and is remembered
on this desktop. Detailed shows every navigation group expanded and its page summary
under the title. Both layouts use the same pages, actions, profiles, settings,
and shortcuts.

The sidebar also provides profile quick access for the selected group. Choose a group
to change the list, search when there are many profiles, and select a profile to open
**Connection** with that profile selected. Selecting a profile does not connect or
reconnect. **Import profile** opens the import dialog in **Profiles**.

The sidebar also shows a compact connection quick-access panel directly below
**Import profile** on every page except **Connection**, including the mobile and tablet
drawer. It reports honest core status, the active profile when known, real session rates
or totals while connected, and a guarded **Connect** or **Disconnect** action. Direct
connection changes validate the selected valid profile, mode capability and native setup
before dialing; disconnecting an active system-proxy session uses the same confirmation
dialog as **Connection**, and starting cancels safely while stopping stays disabled.
Unavailable or unknown core status, missing valid profiles or a held profile-switch guard
fall back to explicit **Open Connection** navigation instead of attempting an unsafe
toggle. In the collapsed desktop rail, one accessible status shortcut replaces the
expanded panel and uses the same guarded action. Turn the panel off under
**Settings → Appearance → Sidebar connection panel**; the preference is on by default for
existing preferences and remembered on this desktop. Leaving **Connection** reveals the
panel with a calm upward motion, and returning or disabling it animates it out before
removing its controls, unless reduced motion is preferred.

Routing Core separates its flow preview from the outbound, balancer, rule and final-fallback
stack on wide windows, with reset and syntax checks below and summary cards at the bottom.
Its feedback live region stays mounted for error announcements but is hidden while empty, so
there is no blank gap above the panels.
DNS groups resolver choices, network path and site testing in the main column beside the active
pipeline; Routing System pairs balancer health with the OS network map. Wide tables remain
contained and Compact stacks these workspaces into one readable column.

Navigation, Connection dashboard controls, sidebar profile quick access and shared dialogs use
one local outline icon set with consistent stroke weight and sizing. Keyboard shortcut labels
keep standard platform modifier symbols, and the origami app logo and bundled gaming artwork
are unchanged. Page summaries, panel descriptions, help text, errors and empty-state messages
wrap inside their cards; identifiers, paths and dense table cells shorten with an accessible
tooltip instead.

Switches use one shared pill track that stays 44–52 × 24–28 px as the font-size preference
scales, centered inside a larger 48 × 44 px touch target on phone and coarse pointers. The
thumb moves from inline-start to inline-end in both LTR and RTL, and reduced motion removes
its transition.

The **Basic** and **Advanced** interface modes still control which options you see.

Under **Settings → Appearance → Switch state labels**, choose **Left of switch**
or **Right of switch** to show **On** and **Off** beside switches, or **Hidden**
to hide the labels. The choice applies immediately in both layouts and is
remembered on this desktop.

## Placement and alignment contract

Every screen and dialog uses the same placement rules through the shared `AppShell`, `Panel`,
`Toolbar`, `Tabs`, `Dialog`, `Field`, table and action-menu primitives. Use existing spacing,
radius, control and typography tokens; do not add per-screen margins or visual order hacks
that disagree with keyboard order.

| Region | Desktop | Tablet | Phone | Direction and alignment |
| --- | --- | --- | --- | --- |
| App header and page title | Title, optional subtitle and page status leading; page actions and utilities trailing; vertically centered on the header row. | Title and status leading; utilities collapse into **More**; essential actions trailing. | Navigation trigger and title leading on the first row; essential status at the leading title or next line; essential actions trailing on the next row. | LTR: leading is left, trailing is right. Mirror the whole layout in RTL. Keep technical numbers, protocol names, addresses and paths isolated LTR. |
| Page actions and toolbars | One toolbar row: context or status leading; secondary/tertiary actions, then primary action trailing; overflow at the trailing edge when present. | Actions wrap in the same order; primary stays visible; low-priority items move into the existing overflow menu. | Actions wrap to a second row or stack full-width when needed instead of squeezing a button wall. | Keep the same priority order in both directions. Never duplicate a page action in the header and a panel. |
| Panels, cards and forms | Shared content grid with aligned card boundaries and predictable master-detail workspaces. Panel heading leading, panel actions trailing. | One or two responsive columns; rails collapse where the screen defines it; keep status and primary action visible. | Single column; panel heading first and actions wrap trailing; labels, controls, hints and collocated errors share one start edge. | Logical inline start/end only. Field hints and errors stay attached to their control; errors replace optional hints and remain visible. |
| Tabs and section navigation | Horizontal tabs and editor modes use borderless icon-and-label controls with a soft accent underline; Settings and Core use borderless grouped vertical rails with quiet tonal active rows. | Vertical rails become labelled section selectors; horizontal tabs wrap with 44 px touch targets and no enclosing box. | Labelled section selector or wrapped borderless tabs; never hide a tab, widen the page or box the controls in a tray. | Tabs are navigation (`role="tab"`, `aria-selected`, arrow/Home/End keys with RTL direction). Filters use `role="group"` and `aria-pressed`, not tab semantics, and render as borderless tonal chips. Shortcuts 1–8 select Core sections on desktop and through the narrow selector. |
| Tables and lists | Text leading, numeric values trailing with tabular figures, row actions trailing, row selection leading. | Contained horizontal scroll where needed; keep touch-sized rows and controls. | Prefer compact list/detail or contained scroll; no page-level horizontal overflow. | Mirror columns in RTL; numeric cells and technical identifiers remain direction-safe. Shared row selection uses `aria-selected` at the leading edge. |
| Dialogs and sheets | Title top leading, close top trailing; footer dismiss/cancel leading and secondary then primary trailing. | Same header; footer actions wrap in priority order. | Bottom sheet with title top leading and close top trailing; footer stacks with cancel/secondary before a full-width primary. | Preserve focus trap, Escape, initial focus and focus return. Follow existing native platform dialog conventions where they differ. |
| Status and warnings | Critical status, permission, error, security, disconnection and routing warnings stay beside the control or panel they affect and are never placed only in overflow. | Same warning placement; essential status stays visible in the header or toolbar. | Same warnings remain inline and readable before secondary content. | Optional tips and notification dismissal never hide critical warnings. Status uses the shared status badge rather than a clickable-looking button. |

**Action priority.** Inside a page toolbar or panel action group, place secondary and tertiary
actions before the primary action at the trailing side. Keep destructive actions separated by
the existing confirmation flow and danger styling. Put **More**/overflow at the same trailing
edge on every screen; row actions remain trailing icon menus. Use one dominant primary action
per task surface.

**Callout and card edges.** Tips, discovery callouts, empty states, notifications,
summary cards and ordinary panels use a calm uniform 1px neutral border or subtle neutral
surface. Never decorate a card or callout with a colored vertical side stripe
(`border-inline-start`/`border-inline-end`, a left/right accent bar, or an inset horizontal
`box-shadow` bar). Real warnings, errors and status differences keep their meaning through a
uniform semantic border, readable heading and small semantic icon — never color alone.
Preserve ordinary 1px neutral layout dividers, focus rings, selection affordances, graph
series and meaningful indicators. Use the shared `Panel`, `ContextHelp`, discovery/notification
components, `EmptyState`, `ErrorBanner` and tokens rather than adding one-off callout styles.

**Responsive behavior.** Desktop breakpoints follow the shell and screen rules already in
`ui/desktop/src/components/shell.css`, `ui.css`, `compact.css` and screen styles: the
navigation rail collapses at `64rem` (1024 px), tablet/phone header stacking starts at
`45rem` (720 px), forms and workspaces reflow at their existing container or screen
breakpoints, and phone sheets apply at `40rem` (640 px). Touch and coarse-pointer layouts keep
44 px targets, reduced-motion preferences disable animation, and long titles, labels,
descriptions and errors wrap with `overflow-wrap: anywhere`. Wide tables use a contained
scroll region instead of widening the page. Direction rules live in `components/rtl.css` and
use logical properties (`inline-start`, `inline-end`, `text-align: start/end`,
`margin-inline-*`, `padding-inline-*`, `border-inline-*`); do not add physical left/right
layout overrides.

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

In **Core & app**, search for `connection startup` to see how long each core
startup step took. On macOS, the message **Installing tunnel routes, firewall
rules and DNS capture** corresponds to `routes` in the logs. It includes
creating the tunnel interface, installing the network rules and setting up DNS.
The following `readiness` step measures the VPN server check. Timing starts
when the core begins the attempt, after any desktop permission prompt. See
[Diagnose a slow macOS TUN connection](troubleshooting.md#diagnose-a-slow-macos-tun-connection)
for how to compare the stages.

The **About ordonnanz** panel in **Diagnostics** shows the build of the open
desktop window beside its version. Use this to distinguish test packages that
share the same version number.

Select **Export diagnostics report** from **Diagnostics** or **Logs & Events**.
Choose **Core & app**, **Routing**, **Events**, and **Connection and network
details** as needed. **Preview report** shows the exact JSON, including any
unavailable sources. It may contain profile names, domains, IP addresses, and
resolver and route information. Inspect the preview before selecting **Save
report** to create the file in Downloads. The app saves the file locally.


## Typed desktop-to-daemon bridge (UI-04)

`apps/ordonnanz-desktop/src/bridge.rs` exposes one typed `DesktopBridge` plus Tauri commands
(`bridge_execute`, `daemon_status`, `daemon_up`, `daemon_down`, `daemon_apply`,
`daemon_profiles`, `daemon_resolve_route`, `daemon_dns_status`, `daemon_dns_flush`,
`daemon_probe`, `daemon_logs`, `daemon_events`) over `DaemonClient`/Unix socket. The Core
page uses separate native commands (`core_install_status`, `core_install_core`,
`core_uninstall_core`, `core_configure_path`) implemented in `apps/ordonnanz-desktop/src/core_install.rs`.
Calls run
off the UI thread with a bounded timeout and optional cancellation flag; failures use one
structured `BridgeError` (stable `code`, message, optional hint, CLI `exit`, transport `kind`)
with `ordonnanz-observe::redaction::redact` applied to daemon and bridge messages.
`ui/desktop/src/bridge` mirrors the DTOs, normalizes errors at the IPC boundary, and keeps a
committed `bridge-contract.json` fixture checked by both `cargo test -p ordonnanz-desktop`
and the TypeScript typecheck.

## Component kit and theme provider (UI-14)

`ui/desktop/src/components/ui.tsx` provides the accessible primitives used by every screen
(Button, IconButton, Panel, Toolbar, Badge/StatusBadge, TextField/TextAreaField/SelectField, Switch,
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

`i18n.tsx` provides the English message dictionary with interpolation and fallback,
explicit layout direction resolution (LTR by default, RTL when selected),
locale-aware number, byte and duration formatting, an `I18nProvider` that sets
`lang`/`dir` on its root and `documentElement`, and an `ltrValueProps` helper
for URLs/IPs/code inside RTL layouts. Component CSS uses logical properties
with RTL adjustments.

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
launch and quit avoid external process helpers on every platform. Windows uses native
Service Control Manager, process snapshot, termination and registry APIs instead of
PowerShell, `tasklist.exe` or `taskkill.exe`; macOS uses `proc_pidpath` and
`KERN_PROCARGS2`; Linux reads `/proc`; Unix signals use `kill(2)` instead of the `kill`
command. macOS surfaces-agent setup and auto-reconnect preparation run in the background
after the window can open. On launch the host attaches to a running `ordonnanzd` or starts
the bundled `ordonnanzd serve`
next to the desktop executable with `--socket <control socket>` and waits for the socket
to answer. The daemon runs the connection gate with configured probe
destinations and a 15-second probe timeout. The Linux and Windows helper paths require
the full probe set. The macOS helper uses the startup checks described below.
The host starts the daemon with a watched stdin pipe (`--watch-stdin`): if the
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
the quit tip offers to enable it before exiting. It also points to **Core → Install & PATH**
if the desktop-managed tools need to be installed or added to your shell. **Don’t show again**
remembers the dismissal. Closing a window that is set to hide to the tray keeps the app open.

With the background option off,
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
a sidebar, showing one settings section at a time. The Settings page contains only
app-side preferences: Appearance, Shortcuts, Window and tray, Language, Backup & restore,
Tips and **Onboarding** on every platform, plus macOS widgets & controls only on macOS and
Linux desktop only on Linux; the backup section list hides the macOS widgets section on
other operating systems, and daemon-backed options live on the Core page.
Platform-specific panels, modes, copy and tips are gated by
`ui/desktop/src/platform.ts` and omitted completely on other operating systems.

The Windows **Permissions** page includes a Windows-only **Windows helper service** card
whose native host command reads the installed/stopped/missing service state and installs or
starts it through Windows' own UAC elevation prompt (`ShellExecuteExW` with `runas`).
Background commands, including PowerShell probes and the version checks after a live
update, run without opening a console window. Windows still displays requests for
administrator approval. Review those prompts before continuing.
`TUN only` already provides full-device VPN capture on Windows through the helper-owned
Wintun adapter; a separate Native Windows VPN profile in Windows Settings requires the
signed MSIX VPN plug-in package and is not offered until that package is available.

On first launch, the app starts in the recommended **Basic** interface mode and **Compact**
layout, with the existing system/default theme. **Welcome** offers optional **Basic/Advanced**
and **Compact/Detailed** display preferences that save only those view choices; networking,
permissions, routing and security are never changed from here. Returning users keep their
saved choices. The Welcome step also shows the current mode if supported, or suggests one
available on this computer. Choose **Continue** to review **Check this computer** and
**Connection mode**; an optional **Use** shortcut rechecks and saves a different suggested
mode and goes straight to **Ready to connect**. You still choose a profile and connect
yourself.

**Ready to connect** summarizes the mode and valid profiles, and provides links to
Profiles, Connection and Permissions. When no valid profile exists yet it offers **Import a
profile** instead of an empty start; otherwise **Start using Connection** takes you to
Connection.

Closing the dialog or choosing **Skip onboarding** leaves the app available and writes only
the onboarding outcome, not display or connection preferences. The desktop remembers the
outcome locally. Return through **Settings → Onboarding → Run onboarding again** or **Start
guided onboarding** on Permissions.

Optional discovery tips appear one at a time in context on Connection, Profiles, Optimizer,
Network Testing and Settings. Each explains a feature in plain language and offers
**Learn more**, an optional safe action such as opening the relevant settings or import
dialog, **Not now** to hide it for the current session, and **Don't show again** to persist
the dismissal. **Settings → Tips** lists each optional tip and restores one with **Show tip
again** or all tips on a page. In wide Compact windows the tip uses a compact two-column layout with its actions trailing; narrow windows and Detailed keep wrapped rows with every action visible. These dismissals never hide critical mode, permission, error,
security, disconnection or routing warnings, and are separate from notification dismissal.

## Keyboard shortcuts and the Shortcuts page

{{#include media/shortcuts.html}}

In **Settings → Shortcuts**, each switch has its own row. Turn the switch on or
off using its label or the control at the right edge.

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
effect. Button and tab shortcuts move focus to the control before activating it.
Field shortcuts focus and reveal a field. Section shortcuts scroll to a panel and highlight
it while it has keyboard focus. Page shortcuts skip hidden and disabled controls.
When dialogs are stacked, only controls in the frontmost dialog respond.

On **Connection**, press **1** for connection status, **2** for **Network testing**, or **3** for
**Traffic**. Open or close the extra tests in the **Network testing** panel with **Connection tests**
in Compact or **Advanced · Connection tests** in Detailed.
When a tab has focus, use the left and right arrows to switch tabs or **Home** and **End**
to jump to the first or last tab. This also applies to the Profile and Routing Core editors.

`desktop.element-hints` (default `F2`) assigns temporary single-key hints to controls
in view, up to the number of available hint keys. It exposes these hints through
`aria-keyshortcuts`. Pressing the shown key clicks a button or
focuses a field. Escape, a click, scroll or resize cancels the mode and restores the
regular shortcut labels for assistive technology. Scroll to other controls and press
**F2** again to show their hints. `App.tsx` listens for `keydown` globally, checks desktop
actions before the active page's actions, keeps `F1` help available, blocks background actions
while another modal is open, and skips shortcuts while typing in an input, textarea, select, editable region or a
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
registry value without expanding existing `%VAR%` references. **Remove from PATH** deletes only the selected shell's Ordonnanz
block or the exact Windows user PATH entry. Terminal commands remain installed.
If the shell profile has its own entry, edit that line in the profile. **Uninstall core** removes the per-user
commands, manual pages and guide after confirmation. It also removes the marked shell
profile blocks on macOS and Linux or the exact Ordonnanz user PATH entry on Windows.
Your configuration, profiles, desktop app and system helper remain available. Reopen
your terminal afterward to pick up the PATH change. The remaining tabs contain
the moved daemon settings: **Connection** (capsule mode selector with capability gating and
native setup tip, local proxy port, MTU, IPv6 policy, allow LAN, insecure TLS),
**Connection limits**, **Testing defaults**, **Subscriptions** (including secret HWID/custom
parameters), **Logging**, **Integrations** (API metadata, update channel and automatic
checks) and **Core behavior** (background core and automatic reconnect). On desktop the
section navigator is a grouped vertical rail (**Runtime**, **Defaults**, **System**) with
semantic icons and a neutral selected surface; on tablet and phone it becomes a labelled
section selector. The 1–8 shortcuts select the matching section in either layout. All tabs share the
Settings Save/Reset toolbar and the same validated settings document; backup/restore stays
on Settings so portable backups still cover every section.

## Profiles, profile editor modal and subscriptions (UI-21–UI-24)

{{#include media/import.html}}

Select a group to view its profiles. Open **Add** to create a local group or add
a profile by hand. The same toolbar groups import and subscription actions
together, with **Test profiles** and **Refresh** in a separate group.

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

Choose **Columns** in the toolbar above the table, or right-click a table header
to open the **Table columns** dialog.
**Profile** and **Group** always appear. Use the arrow buttons to change the order
or drag a header in the table. Changes save as you make them. Choose **Done** to
close the dialog. The layout applies across groups and is included when **Appearance**
is selected in a settings backup.

Open a row's **Actions** menu to edit, test, export, move or delete an eligible profile.
Click the same **Actions** trigger or **Add** button again to close its menu.
Local profiles can move between local groups. For a subscription profile, choose
**Copy to local group** and give the copy a unique name. To import selected
profiles from another installed client, use **Import from other VPN apps**.

Use **Test profile** on a row or **Test profiles** for the selected group. Enter
your own HTTP or HTTPS test address for URL and ping. **Test all** also runs TCP
and UDP checks and a DNS query. Leave the DNS override blank to use the profile's
DNS settings, or enter a UDP resolver such as `udp://1.1.1.1:53`. Each test uses
the selected profile without switching your running connection. When the VPN is
connected, choose how to reach the profile server. The URL and ping action on
**Connection** also asks for the network path while connected. **Use direct internet**
opens a separate session to the selected profile server through the physical network.
**Use current VPN** tests traffic through the active connection when you select its
profile. For any other profile, this option reaches that profile's server through the
active VPN first. The kill switch and connection modes can restrict direct access.
Tests use the selected path without falling back. If the connection changes, the
remaining checks stop. The result names the path you selected and reports when
that path could not reach the server.
macOS Native VPN uses one prepared exit. Profiles that require outbound
routing across several exits need a mode that supports it.
If the VPN works while the test fails, see
[Profile test fails while connected](troubleshooting.md#profile-test-fails-while-connected).

Starting a test from **Profiles** closes the setup dialog. You can visit other
pages while the tests run and return to **Profiles** to see progress or select
**Cancel tests**. Each row’s **Test result** column shows its latest status for
the current desktop session. Select **Details** beside **Columns** to see the
latest checks for all tested profiles across groups in one dialog. Select
**Details** on a row to see that profile's checks. If the
column is hidden, enable **Test result** under **Columns** or use **View test result**
in the row menu. Use **Clear test result** in a row’s menu or details to clear
one result. **Clear group results** clears completed results in the current group.
In **All profiles**, the same action is called **Clear test results**. On narrow
windows, scroll the table to reach the other columns.

### Test VLESS Vision UDP

1. In **Edit profile → Normal**, check that **Flow** uses Vision, the transport is
   **Raw TCP** and **UDP forwarding** is **Automatic** or **XUDP**. The server
   needs to support XUDP.
2. From the profile row, choose **Test profile → Test all**. When comparing two
   runs, use the same test URL and network path. Leave **DNS resolver (optional)**
   empty to test the profile's configured DNS.
3. Open **Details** and read **UDP download** and **UDP upload**. A pass shows
   that the profile relayed test datagrams and received a reply from the test
   endpoint. The built-in STUN check measures a short probe exchange. Use
   separate checks for UDP/443, device-wide routing and sustained throughput.

If TCP passes and UDP does not, check **UDP forwarding**, server support and the
UDP test endpoint. If DNS times out while TCP works, try a configured DoH or
DoT resolver through the profile. See [encrypted DNS and UDP capability](routing-and-dns.md#encrypted-dns-and-udp-capability).

Use **Details** to tell where a test stopped. A timeout while opening the
profile connection points to the connection to the profile server. A timeout
while waiting for response headers or receiving a body means the test got past
that opening step. To give a slow endpoint more time for another attempt,
adjust **Core → Testing defaults → Timeout seconds**.

URL and ping tests can also report profile TLS errors. If the certificate key
type is unsupported, check the profile's server name and ask the provider what
certificate that server presents. Keep certificate verification enabled.
If the test reports an unsupported TLS fingerprint, match the provider's
settings against the choices in the profile editor.

### Subscription updates

{{#include media/subscriptions.html}}

Subscription settings show **On** or **Off** beside each switch. **Auto-update**
refreshes the subscription at the chosen interval. Enable private or loopback
destinations only for providers hosted on the computer or local network.

In **Profiles**, choose **Add subscription** beside **Import profile** to open the
provider form. You can also switch to **Add subscription** from the shared import dialog in **Profiles** and **Connection**
and carry over an HTTP or HTTPS provider URL you already pasted. The form fetches
the provider link and creates a group when you submit it.
Select that group to update or delete the subscription. **Edit settings** opens a
dialog for its link, interval and filters. Provider URLs remain in daemon settings. The feed can contain
JSON profile data or newline-separated share links, including base64-encoded lists.
Legacy `#profile-editor` and `#subscriptions` links still open Profiles.

## Windows support (ADR-0024, WIN-01)

Windows support is specified in ADR-0024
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

The Connection dashboard shows the selected or active profile, one primary **Connect**,
**Disconnect** or **Cancel connection** action, and an honest route diagram for the current
mode and phase. During an active connection, the route uses separate blue **Upload** and gold
**Download** lanes driven by real session byte rates: upload moves from **This device** to
**Internet**, download returns, and both directions mirror in RTL. Each direction shows a
bounded visual density of 0–3 packets from its measured rate band, and the overall active
connection count can cap that number without creating motion on a zero-rate direction.
Packet timing stays calm at 3.4 / 2.5 / 1.7 seconds for low / medium / high, mobile widths
display fewer packets, and rates expire after counters stop changing so a quiet connection
stays a steady connected route instead of implying traffic. A packet is a visual activity
cue, not one real network packet or connection. Setup uses a gentle non-traffic pulse,
stopping drains without claiming flow, and errors stay static. Tunnel and direct modes prefer
decision-scoped counters when the core reports them and label aggregate totals otherwise;
proxy-only modes use proxy-routed counters when available and otherwise keep the route steady
without attributing aggregate bytes to proxied apps. Reduced-motion preferences show static
colored markers instead of moving packets. Optimizer only shows a direct device-to-Internet
route; proxy-only modes note that apps which do not use the proxy connect directly. The
diagram does not claim protection beyond the state reported by the core. **Live traffic** shows
download and upload rates calculated from the core's session byte counters while connected,
the active duration, and latency after a URL / Ping test; when disconnected it shows
**Connect to see live traffic** and preserves lifetime totals in **Session details**.

Select **Details** in the header to open or close the **Session details** inspector, and use
**Pin** or **Close** inside it. The inspector shows connection security (key exchange and peer
authentication), Traffic Proxy and Direct totals, session and lifetime bytes, runtime
generation, open connections and, in Advanced mode, mode and identity details. Lifetime
data remains visible while disconnected.

For local groups, **Import profile** and **Export profile** are attached to the
group and profile picker.

Under **Settings → Connection protection**, **Route private networks directly**
is on by default so local devices and names such as `printer.local` use the
Direct route. On Windows, macOS and Linux the firewall guard also permits built-in
private IPv4 and IPv6 ranges automatically, so on-link LAN addresses such as a router
panel stay reachable without adding them to **Windows OS bypass prefixes**. To use your
own rules for those destinations, turn the switch off, save and reconnect. Include
**Connection defaults** in a settings backup to carry that choice to another installation.
[Private destinations](routing-and-dns.md#private-destinations)

Under **Settings → Connection protection**, **Kill switch** is off by default and
available with helper-based TUN on macOS, Windows and Linux. Turn it on and save while
disconnected to block direct internet while the VPN is disconnected, starting or
unavailable. The firewall permits traffic through the VPN and limits physical DNS
during setup to lookups for the VPN endpoint. **Disconnect** stops VPN recovery
and keeps the block. Turn off **Kill switch** and save while disconnected to
restore normal internet access. After a reboot, the core reapplies the setting at
startup. On Windows the guard also survives a helper restart. Turn off the kill switch to
use automatic private-network access again; on Windows this also re-enables Windows bypass
prefixes.

Under **Settings → Window and tray**, **Reconnect after a network interruption**
is on by default for helper-based TUN sessions on macOS, Windows and Linux.
The core waits when the network route or VPN server hostname is temporarily
unavailable and retries in the background. Select **Disconnect** to stop recovery,
or turn the setting off to require a manual connection after future interruptions.

With helper-based TUN on macOS, Linux and Windows, **Optimizer only** is also offered.
It needs no VPN profile or server: the helper captures packets for priority scheduling,
the local DNS pipeline optimizes direct resolvers and every flow routes directly without
starting a proxy or dialing a VPN outbound. Select **Optimizer only** as the connection
mode, choose no profile if none exists and press **Connect**. The mode is disabled when the
TUN helper capability is unavailable.

### What happens after Connect

Choose a group, select a valid profile and press **Connect** once (Optimizer only needs
no profile). While connected, choose a different profile in **Profile to use** and select **Switch profile**.
With helper-based TUN on macOS, Linux and Windows, ordonnanz prepares the next
server address while the current connection is up and places the firewall in a protected
state before replacing the tunnel. A failed switch holds protection so you can retry
or select **Disconnect** to release it. An enabled **Kill switch** continues
to block direct internet after disconnect. Native VPN and proxy-only modes use their
own connection handling. The current profile stays visible until the switch starts. The key exchange and peer
authentication are shown side by side after the new session connects. The desktop starts the
request immediately and shows elapsed time. The core prepares the selected
profile, resolves the server, starts the resolver and asks the helper to apply
the routes and firewall rules. The screen shows the current operation while
the core is starting. Short steps may finish between status updates.

On Windows, TUN checks DNS through the local Ordonnanz resolver before showing
**Connected**. The check follows the profile's DNS rules while **Strict Route**
keeps direct DNS blocked. If the DNS check fails, review the profile's resolver
under **Routing Core → DNS** and reconnect.
If an app closes a UDP DNS request before the reply arrives, the local resolver
keeps its UDP listener running for the next request. If the browser reports that
it cannot find a name after TUN connects, follow the
[Windows TUN name checks](troubleshooting.md#windows-tun-shows-connected-but-names-fail).

Windows TUN also sends a 1400-byte test message through the tunnel and checks
that the same bytes come back. If the TCP connection closes early or reports
another temporary network error, Ordonnanz tries once more within the startup
timeout. If it still cannot verify the echo, it closes the tunnel and records
the reason under `LI-13 TCP echo` in the diagnostics export.

On macOS, **TUN only** and combined TUN modes use the helper. They build a
session from the selected profile without creating a separate system VPN
entry. The native VPN mode has its own setup and permission flow.

The helper uses port 53 on the Mac's loopback address for DNS capture. If
Ordonnanz reports that this port is in use, stop the other local DNS service
or disconnect the other VPN before reconnecting.

The helper applies DNS for enabled services in the current macOS network
location in one system update. It saves the original DNS server addresses
before applying changes and restores the addresses it still owns on disconnect.
If you change a service's DNS independently, recovery preserves the newer setting.

The macOS helper path checks the permitted server and requests an IPv4 answer
for `example.com` through the local resolver in parallel. The server check
opens a TCP connection for TCP profiles or verifies a QUIC handshake for
QUIC profiles.
The DNS query follows the profile's rules. The desktop also makes DNS-only
checks for selected public domains when their routes allow tunneled DNS.
Sites blocked by policy or sent directly are skipped. The checks send no
web requests.

The transport and tunnel safeguards determine readiness. The DNS checks run
in the background and never delay connection. While connected,
**DNS warning** can report an unusable startup answer, an optional name that
the provider's resolver could not resolve, or a local or reserved address
returned for a public name. Such an address can come from filtering
or a modified DNS response. Configured host overrides and FakeIP answers are
expected. Check **Routing Core → DNS** or run the DNS test in **Network Testing**
if domain names still fail to open.

On macOS, **Core → Connection limits → TUN DNS timeout** sets the wait per
DNS upstream and for the startup server check. Choose 3, 5 (default), 10 or
15 seconds. The startup DNS deadline is twice this value plus one second
to allow fallback. The check returns as soon as the answer arrives. If the
check fails, review the profile's DNS rules and resolver availability before
increasing the timeout. Save and reconnect to apply the change.

### Cancel or recover a connection

On macOS, if the TUN helper stops unexpectedly, it restores saved DNS when
it starts again. With **Reconnect after a network interruption** enabled in
**Settings**, the core can retry the connection after cleanup is confirmed.
During a normal disconnect, the core retries temporary cleanup errors. Wait
for **Ready to connect** before starting another connection.

After an outage, macOS first waits for a default route and then checks whether
the VPN server answers on the restored network. A route can return before
internet access is ready. Ordonnanz backs off between checks and keeps trying
without rebuilding the tunnel or using up a reconnect attempt. Disconnect
cancels this wait. Once the server answers, the usual tunnel and safeguard
checks run. Earlier failures remain in **Connection diagnostics** under recent
events after recovery.

While **Connecting**, choose **Cancel connection** or use the tray connection toggle.
Wait for **Ready to connect** before choosing another profile. A permission prompt or
a system call may need to finish first. Repeated requests for the same pending profile
share one attempt. Conflicting starts can return a busy error. A cancelled attempt
cannot publish a late connected result.

In **Connection**, choose **Emergency recovery** if connecting or disconnecting
stalls, or if the core becomes unavailable. The button stays available during
**Disconnecting**. While **Recovering…** is displayed, the app clears the saved
reconnect request and gives the core a limited time to stop the session. If the
core started by the current app session has exited or stops responding, the app
restarts it so the platform's interrupted-session cleanup can run. After cleanup
reports idle, Emergency recovery reconnects the same profile (or Optimizer mode)
and runs Auto Recovery again. A dedicated recovery dialog shows the current status and
activity in plain language, with a detailed recovery log in Advanced mode; any required
confirmation appears inside that same dialog. After recovery completes or is cancelled,
the dialog closes automatically and a notification confirms that the recovery logs were
recorded in **Logs & events**. Emergency recovery start, finish, and failure events are
also written to the daemon log and event history.

On Windows, macOS and Linux the desktop host also watches startup automatically. A
managed core whose startup stays in a stage past its bounded grace period (30 seconds,
plus two seconds for each configured Windows OS bypass prefix on the routes stage) is
restarted and reconnected once within the automatic recovery limits. At most two
automatic recoveries run in ten minutes. A helper command that hangs is stopped after
20 seconds so it cannot hold the helper connection open indefinitely. If the connection
still does not start, use **Emergency recovery** and check the helper service and port
53 (Windows and macOS) before reconnecting.

**Auto Recovery** is on by default under **Settings → Window and tray**. When a desktop
connect attempt fails before becoming active, the daemon diagnoses it against the known
scenario catalog, applies safe local repairs through the privileged helper, verifies the
result and retries once within strict limits. When an application or service is holding
the DNS port 53 on Windows or macOS, Auto Recovery opens a confirmation dialog that names
the owner, shows its process/service details and PID, explains what closing it will do,
and states whether network discovery (SSDP Discovery, Function Discovery, UPnP or ICS on
Windows; Bonjour on macOS) will be affected and which Microsoft component is involved.
Only after you confirm does Ordonnanz close the application or stop the service, verify
that port 53 is released, and retry the connection. Stopped Windows and launchd services
are restored after disconnect, closed applications are not reopened automatically, and
OS-protected services stay guide-only. Linux uses an nftables DNS redirect without
binding loopback port 53, so its equivalent stale firewall, resolver, proxy and helper
state is reconciled without stopping unrelated DNS apps. OS authorization steps and
other findings show the exact next step. The desktop host also starts or reattaches its
app-managed core when a bridge request finds the daemon endpoint unavailable, and reports
the managed-core startup failure instead of the generic unavailable hint. **Connection**
shows the recovery result and **Diagnostics** shows the latest report, pending
confirmations and a read-only **Run diagnosis** action. Repeating the same failures
escalates to confirmation or guidance instead of retrying indefinitely. The shipped
artifacts are unsigned; unsigned builds work normally for TUN, proxy and Optimizer modes,
while native macOS VPN setup hands off to the existing user-local signing flow and never
signs automatically.

Wait for **Ready to connect** before reconnecting. The app checks that the core
reports idle. Check network access and system proxy settings as well, because
traffic can use the ordinary network after disconnection. If recovery reports an
error, see [Recover a stalled connection](troubleshooting.md#recover-a-stalled-connection).

| Interruption | What happens |
| --- | --- |
| App exits unexpectedly | A core watching the app’s input pipe receives EOF and requests teardown. A detached or externally managed core can continue running. Reopen the app to check its status. |
| Core exits during startup or shutdown | The next core reads the interrupted state and attempts cleanup. If both processes exited, reopen the app. An interrupted start alone does not request automatic reconnection. |
| Windows | Recovery uses the saved proxy snapshot and asks the configured tunnel helper to release its session, including routes, DNS rules and firewall changes. |
| Linux | The helper cleans up on control socket loss. Startup checks saved resolver and desktop proxy snapshots. |
| macOS | The TUN helper restores saved DNS after a helper restart. System-proxy recovery clears matching loopback endpoints. If the original proxy snapshot was lost, restore custom proxy settings manually. Native VPN sessions use the system extension stop action. |

If cleanup reports an error, check helper availability and permissions, then retry
**Emergency recovery**. The core blocks new starts while interrupted cleanup is pending.

### Update an older core

At the bottom of **Connection**, the app checks the running core's version and
executable size against the core bundled with the desktop app, and checks any
per-user core commands installed from the Core screen. When they differ, an
**Update app core** offer shows the old and new core version and size. Select
**Update core and reconnect** while connected, or **Update core** while
disconnected. Updating first tries the active session's live-update handoff when the
connection and running core support it. New connections move to the updated worker while
existing connections finish on the previous one, so the connection stays up and the
promoted core version and size are shown for that session. The live result is shown as
a success rather than a reconnect error. After updates and on a periodic sweep, the
desktop host also removes orphaned Ordonnanz update workers and duplicate daemon or
Windows session-host processes for the same control socket while protecting the active
managed or external core. When live update is
unavailable (for example an idle session, a different core version on disk or a proxy
session), updating disconnects an active or starting connection first, waits for
cleanup, stops the app-managed old core and any duplicate core for the same control
socket, installs the bundled core, refreshes per-user core commands when they are
installed, starts the new core and reconnects the previous profile. When disconnected it
leaves the connection off and never connects or disconnects. If another program manages
the running core, the offer explains that you must restart it with that service
manager. If the update fails, the notice shows a recovery checklist for the current
operating system only: Windows covers reopening the app, install-folder security and
`%LOCALAPPDATA%\ordonnanz` permissions; macOS covers moving the app to Applications,
restarting the background agent and `~/.local/bin`; Linux covers distribution-package
updates, the `ordonnanzd` user service and `~/.local/bin`. Each checklist points to
**Connection → Emergency recovery** and **Diagnostics** export if the error repeats.

### Connection controls and tests

Start with **Groups**. **Active profile** lists validated profiles from the selected
group. Connection remembers the last profile and opens its group when available.
Disconnect before switching groups or profiles. Use **Refresh** to reload the list
after changing profiles elsewhere.

For any local group, **Import profile** opens a dialog for a share link or JSONC
configuration and saves it to that group. **Export profile** shows a share link and
QR code for the selected profile. Both contain credentials. Share them only with
devices and people you trust. To update a subscription group, open **Profiles**, select the group and choose **Update now**.

Under **Network testing**, enter a public HTTP or HTTPS address in **Profile test URL** and
select **Test URL & ping**. While disconnected, only the test request uses the
selected profile. While connected, **Use current VPN** sends the active profile's
test through the current connection. **Use direct internet**, if available,
opens a separate session from the physical network to the profile server.
Wait for connection changes or recovery to finish before testing.

The last profile check stays visible when you return to **Connection** in the
same desktop session. While connected, open **Connection tests** in Compact or
**Advanced · Connection tests** in Detailed for URL / Ping, TCP and UDP speed tests,
and DNS checks. The test address has its own field and preset selector. In Compact,
the selector shows preset names and the address field shows the selected URL.
The transfer checks confirm that sample traffic can pass through the
profile. The reported rate describes the short sample.

- **TCP download and upload** each use one request to a built-in HTTPS test
  endpoint. A valid response carrying or acknowledging up to 4 KiB is enough to pass.
- **UDP download and upload** each send three probes and pass on the first
  matching reply. They use the built-in STUN endpoint or an optional
  `udp://host:port` echo endpoint.

If a result is **Unknown**, open its details. See [Transfer test timeouts](troubleshooting.md#transfer-test-timeouts)
for help interpreting a timeout after URL / Ping passes.

**Test all** runs the full suite in order
and keeps running when you navigate to another screen. Use **Clear profile test**
or **Clear result** to remove a completed check. **Clear results** clears the
advanced results together.

For a VLESS Vision profile, the UDP tests use XUDP through the profile server.
The server must support XUDP. Standard Vision rejects UDP to port 443. Use the
UDP/443 flow only when the profile needs that traffic and the server allows it.

**Traffic Proxy** and **Traffic Direct** show the bytes sent and received
through each route. The counts stay visible after disconnect and reset on the
next connection attempt. **0 B** means the core recorded no bytes for that
route. A dash means the core did not provide the breakdown. Try opening a site
while connected and check which route's counters increase.
The Traffic panel also shows overall session and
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

### Reusing tunnel connections

When your VPN uses VLESS with TLS and XHTTP stream-one over HTTP/2,
ordinary browsing, streaming and downloads can reuse the connection to
the VPN server automatically. Gaming priority can stay off. This works
for TUN, single-profile connections and the local HTTP and SOCKS proxy.
A live update worker starts its own cache.

The first connection still requires setup. Each later TCP destination
gets its own HTTP/2 stream on a matching verified connection when one
is available. Closing one stream leaves its siblings running. The app
still handles HTTPS to its destination. The client stores no page content
or media in this cache.

Each dialer keeps up to four transports available for reuse for up to
30 seconds from setup. The client shares a transport across up to eight
streams and respects lower limits announced by the server. If a download
fills the only slot, another request can use a different transport or open
a fresh connection. The cache size does not cap total connections. Existing
streams can finish after the cache entry expires. Routing decisions still
apply per destination, and reuse requires the same exit, configuration
and routing generation. UDP, direct connections and other transports
keep their existing behavior.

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

**Refresh** and **Pause** sit beside the update status above the flow data.
In **Compact**, routing outcomes and traffic totals are followed by
the flow filters and the active and recent lists. Select a destination in
either list to see the source, application, routing rule, and other flow details.
Session outcome totals appear only when the daemon reports them. Per-app and
monthly usage are below the flow lists.

`ConnectionsScreen.tsx` polls traffic/connection snapshots plus `GET /v1/traffic/usage`,
computes live up/down rates, shows session and lifetime totals, filters flows by
transport/search and shows semantic connection rows with bytes/age, pause/resume,
stale/error notices and empty states. A Monthly usage panel selects any recorded UTC month
(`YYYY-MM`) and shows month uploaded/downloaded/total plus a per-profile/config breakdown
table. `ProfilesScreen.tsx` loads the same usage ledger and shows lifetime traffic used
per profile (upload/download) in both Basic and Advanced modes and in the selected profile
detail. The daemon persists lifetime per-profile and monthly totals in `daemon-state.json`
and attributes live bytes to the active profile while connected.

At the bottom of **Connections**, **Recommendations** can suggest a Direct rule
for an identified torrent app or an operating system update destination. The app
checks flows that started in the last five minutes and requires data in both
directions over Direct for the destination and transport it shows. It uses
observed traffic and sends no extra requests. Update suggestions depend on the
desktop OS and, on Linux, the recognized distribution repository in the flow.
Update hosts and mirrors outside the recognized list do not produce suggestions.

Direct uses your regular connection outside the VPN. If you choose a Direct rule
in **Routing Core**, scope it to the checked destination and transport. Other
destinations and networks can behave differently. Some VPN servers restrict
torrent traffic. Use a server that allows peer-to-peer traffic if you want to
keep your public IP hidden from peers. Recommendations leave routing decisions
to you.

## Gaming

**Optimizer** includes the original Gaming tools. Choose a [traffic preset](gaming.md#traffic-presets)
to favor short exchanges or playback. The category buttons filter the
library without changing traffic. Select **Communication** for Telegram
and WhatsApp, **Social** for social networks or **Gaming** for games and launchers.

[Supported games](gaming.md#supported-games) and [supported applications](gaming.md#supported-applications) include the service test host for each title.
A check on an icon means **Original** and a pencil means **Unofficial**.
Read the [icon source](gaming.md#icon-sources) under **Title settings**.
Both labels describe the artwork. Use **Live connections** to check which
app or browser owns the traffic.

Open **System → Optimizer** with **Command+Shift+G** on macOS or **Ctrl+Shift+G**
on Windows and Linux. Connect a TUN profile and start a game. **Auto select**
follows a priority game first, then other games and active clients within
the current filters. Choose **Games** to hide launchers and chat apps or
**Applications** to focus on them. **More filters** combines publisher
group, running status and saved preferences. The library count includes
matching titles even when closed. **Clear filters** restores the full list.
Filters affect the display only. Hidden games retain their priority.
See [desktop game detection](gaming.md#desktop-game-detection) for platform
requirements and missing titles. **Running now** shows a separate connection count and scheduling status
for every recognized title. Select a card to inspect its sockets or edit
settings under **Title settings**. The [library overview](gaming.md#finding-a-game-or-application)
shows the selected title's traffic totals. Selection never transfers priority from one title to another.
You can start service tests for different titles independently. Results
stay with their own title even when tests finish out of order. Queued tests
keep waiting for a worker. Disconnecting or switching tunnels clears the
displayed timings and discards late results. Saved preferences stay in place.

Incoming UDP replies keep an association alive even if the game sends
nothing for a while. A dropped outgoing packet cannot extend its lifetime.

Open **Game or app** and type a name or short ID. The list and search
results appear alphabetically by display name, with numbered editions in
numeric order. Pick a suggestion with
the mouse or arrow keys and Enter. Clear filters and choose **Use custom** for a local title
that is missing from the list. Up to 64 custom titles can store notes.
Custom titles do not create process matches, test hosts or routing rules.
The LAN entry has no public test.

Open **Region** to search suggestions or type a value. The list includes
common labels, any region hints from the selected title's live flows and its
saved region. These are suggestions. Availability depends on the game.
Enter the ping reported by the game as a whole number in milliseconds.
Choose **Save for this title** to store the region, ping and priority choice
locally in the daemon across restarts. Save each title separately before
leaving the page. Region and ping never override matchmaking or routing.

For recognized games, **Priority for this game** can opt an individual game
out of the main switch. Saving updates scheduling for open sockets. The
master switch must be on for a game to receive priority. Launchers keep
ordinary scheduling and the temporary update filter remains session-wide.

While the page is visible, the daemon checks running names about every five
seconds. Only recognized titles appear here. Socket ownership is resolved
separately. A client can be running while the game has no identified flows.
Process permissions, sandboxing, shared runtimes and ambiguous names can
prevent detection. On Linux a translated game may only expose a runtime or
a shortened name. The daemon skips ambiguous matches and never reads game
memory. A game can also own login, voice and download sockets.

### Advanced connection view

The full-width **Live connections** table sits below **Title settings**
and **Service test**, above **Service routes**. It shows up to three rows
at a time. Scroll inside the table to see more. Column headings stay in
view as you scroll down. Long destinations and exit names end in an
ellipsis. Hover over a shortened value to read it in full. Source and
region appear below the destination, and scheduling hints appear below
the exit. The count includes matching rows outside the visible area.

Expand **Advanced connection view** and choose **Source** to separate
**App** connections from **Web** service matches. Web can include
background requests. Under **Title settings**, expand
[Browser detection lists](gaming.md#browser-detection-lists) to check
GeoSite and GeoIP availability or load missing lists. An IP estimate
keeps standard priority. Combine it with
a TCP or UDP filter, or search destinations, exits and DNS region hints.
See [Gaming detection](gaming.md#desktop-game-detection) for examples.
Sort by first reply, priority, downloaded bytes or uploaded bytes. Connections
without a reply appear last when sorting by first reply. Totals include all
matching connections, including rows outside the visible area. **Reset view**
clears the search, filters and sorting. These controls never move an open connection.

### Service routes

Select a title in **Running now** or **App & game library**. **Service routes**
shows that title's services. For longer lists, select **Tested**, **Untested**
or **Direct rules** to narrow the results. **All routes** clears that filter.
Switch back to review its previous comparisons
in the same tunnel session. Titles that share a host also share its route
and measurements. Direct options require the kill switch to be off.

Under **No eligible address observed**, choose **Add by domain**. Review
the host and scope before confirming. For example, `steamcontent.com`
includes its subdomains. The [Discord voice entry](gaming.md#discord-service-routes)
also covers regional subdomains on TCP 443. Look for `*.` beside the host.
A separate CDN entry like `steampipe.akamaized.net`
covers only that exact host. Each requires its own approval. The preview
sends no probe and adds no fixed IP, GeoIP or GeoSite list.

- Domain direct choices are saved on this device separately from the routing
  document. With TUN connected, the choice applies immediately to new matching
  TCP connections, including when the scheduling DNS hint is older or shared:
  the saved name still identifies the service host. Without TUN, it is stored
  for the next desktop TUN session, whichever profile connects. Saved choices
  survive reconnect, daemon restart and routing resets.
- Optimizer is the source of truth for saved direct domains. If their routing
  rules are removed or changed elsewhere, Routing Core restores them and shows
  a tip that the domain must be removed or disabled in **Optimizer → Service
  routes** to return it to normal routing.
- **Remove domain rule** deletes the saved choice and its generated routing
  rule so new connections return to the configured route. Address approvals
  remain independent. Existing connections keep their path. A failed direct
  dial revokes the matching approval and retries the VPN.
- A matching connection from **any app** can reveal your public IP to
  the destination. The daemon checks the actual address and DNS match
  when a connection starts. An approved domain can still be untested.

For address comparisons, connect TUN and open the store, sign in or start
a download. The list separates
store, sign-in, online API, community, friends and downloads where supported.
A service without a matching address stays untested. Game connections are
listed separately using the game's own observed sockets. A store test cannot
tell you whether matchmaking, a voice call or a UDP relay is reachable.

The list uses specific service names such as `store.steampowered.com`,
`api.steampowered.com`, the download domain `steamcontent.com` and its
subdomains, and `download.epicgames.com`. It keeps up to four endpoints
per category and service. Routing directly requires a public address, a recent
unambiguous DNS record and a default VPN route on TCP 443. Explicit rules,
including local blocks, appear as read-only when identified. Private DNS,
shared IPs and other ports can prevent identification.

- **Compare with direct** opens a preview for a domain. **Test address**
  opens it for a single observed endpoint. Opening the preview sends no
  requests. With TUN connected, use the service to populate addresses.
  **Start comparison** requests HTTPS headers at the same host and
  address on both paths. The direct request exposes your public IP to
  the host. The test sends no account credentials. HTTP 403 means the
  request was denied. A CDN can reject requests for its root path while
  still serving files. Timeouts and TLS errors alone cannot establish
  country-level filtering. Previous results remain visible after DNS
  expires, with changes paused until a fresh match.
- **View results** shows the last comparison. **Previous results** means
  the test is historical and DNS no longer uniquely confirms this address.
  Core requires a matching observation less than 60 seconds old. A shared
  IP can also prevent a match. Existing sessions can continue. A 404 for
  the root path says nothing about a specific attachment or UDP call.
  Use **Compare again** when the address becomes eligible.
- **Use direct** is your choice even before testing or after a failed test.
  Both paths returning 2xx with direct at least 20 ms and 10% faster
  highlights the option for two minutes. This measures response time.
  File throughput can differ. The comparison never switches the route.
- Each approved address uses a named session outbound. New connections
  from any app to that matching host and address on TCP 443 bypass the VPN.
  Approving a download leaves store, login and game routes unchanged.
  If direct TCP setup fails, the daemon removes that approval, reports the
  failure and retries the configured VPN path.
- **Remove direct route** restores the configured route for new connections.
  Open transfers keep their path. Disconnecting or replacing the routing
  generation ends approvals and clears the results.

### Reading the results

- **Test latency** contacts the displayed HTTPS host through the active
  profile on request. **VPN setup** times the outbound connector. **TLS**
  covers the remaining trust preparation and secure handshake with the service.
  **Response** runs from the request through the final response headers.
  **HTTPS total** already includes all three. For example, 208 ms of setup
  within 859 ms total leaves 651 ms for TLS and response together.
  On desktop TUN, repeat the service test within 20 seconds. **Reused HTTPS
  connection** means the daemon sent another HEAD request over the existing
  verified connection. **Reused** in the setup and TLS rows means
  encryption is still active and no new handshake was needed. After 20 seconds
  idle or 30 seconds total, the next test opens a fresh connection and checks
  the server certificate again. Repeating tests cannot extend that 30-second
  limit. A closed socket or a change of exit also requires a new connection. A server may decline HEAD requests. Up to
  four idle service connections are held in memory per tunnel. No response
  body, account cookies or game data is cached. Direct comparisons still
  establish separate connections on both paths. The service and the match
  may use different routes.
- **Live connections** shows the observed TCP or UDP peer, selected outbound,
  byte counts and elapsed time from the first metered upload to the first
  metered reply. This includes application processing. The peer may be a
  relay. A check mark beside an exit means gaming changed the group choice.
- **Region** explains where to look in the game. A DNS region hint is a literal
  label from a hostname and can describe a shared edge. Use the game's own
  display for match region and ping. The daemon sends no match addresses
  to a location service.

### How priority works

**Enable traffic priority** starts enabled and can be changed for the running
daemon. It affects identified TUN games across the library. Launchers keep
normal scheduling. If a game, chat client and launcher are active together,
each scheduling round serves up to three game replies, one interactive
reply and one turn of the ordinary scheduler. **Interactive UDP** calls
and short app exchanges share the interactive turn. Empty queues skip their turn.
The chat hint only affects reply scheduling and eviction order in TUN.

An identified communication app needs a small UDP upload and at least three
small replies on the same socket. Packets above 512 bytes or a gap of
more than two seconds since upload reset the hint. This pattern can include
non-voice traffic. No packet content is inspected to identify a call.
Disabling priority clears the chat hint and cancels the update filter.
Toggling priority keeps established flows on their current path.

A game can queue eight extra outgoing UDP packets during a brief burst
(40 in total per association). Ordinary flows keep their 32 slots. When
the table is full, new associations can replace ordinary ones. Active
associations for known games, launchers, communication apps, Spotify and SoundCloud are
protected from this replacement even if scheduling priority is off.
Silence starts an asynchronous socket check for those associations after
the UDP idle interval. Core checks again after 30 seconds if the owner
is present or the lookup is inconclusive. Two missing or changed owner
reports at least three seconds apart release the mapping. Permission
errors do not count as closure. A sustained overload can still drop
packets. No queued packet is retransmitted by this feature.

**Optimizer → Other** controls detected traffic types that have no application owner:
downloads, video streaming and media. Each switch is saved locally and changes live TUN
scheduling without changing routes or replacing open connections. Prioritized apps, games
and calls normally stay ahead of detected downloads; **Prioritize downloads above apps** is
a separate tick independent of **Always prioritize** that gives downloads up to four first
turns each round while apps, games and calls keep bounded turns. Recognized download, media
and transfer hosts also use larger bounded per-flow rings, deeper upload and download
queues, 16 KiB bulk reads and extra shared queue slots for higher download and upload
throughput.

Priority TCP games use immediate acknowledgments on the local TUN side.
Turning priority off restores the original acknowledgment delay without
restarting the stream. This does not change the remote server's TCP settings.

After normal capacity and the TCP burst allowance are used, each protocol
has its own Gaming reserve. Core rounds one slot per 32 configured flows
up to a whole number, with a minimum of two and a maximum of 32. Apps can
use the first half, rounded down. Priority games can use the entire reserve.
The owner check runs off the packet loop. Each protocol can hold up to
32 lookups for up to 250 ms, keeping one TCP SYN or up to four UDP packets
per lookup. Unidentified flows cannot claim extra slots.

### Choosing an exit for everyday traffic and games

For a routed Linux or macOS helper tunnel, or a routed local proxy, configure
a random, round-robin or least-ping group. Include its members in the existing
observer and choose a reachable probe URL. Background monitoring reuses the
last five attempts. For burst monitoring choose a window of at least three.
No extra requests or subscription are needed.

New connections compare fresh results after at least three attempts per
exit. Only an alternative with no failures in its window can replace the
selected exit. A failed window or missing UDP capability can trigger that
change without a latency threshold. With healthy paths, small differences
keep the original selection.

| Traffic | Time compared | Minimum improvement |
| --- | --- | --- |
| Ordinary VPN or local proxy | Mean plus one standard deviation | Both 15 ms and 20% |
| Identified priority TUN game | Greater of latest time and mean plus twice the standard deviation | Both 10 ms and 10% |

If the choices differ, TUN can wait up to 5 ms for the socket owner. Late
identification still enables queue priority. Turning off game priority keeps
the ordinary comparison active. The `measured` stage indicates an ordinary
exit change and `gaming` indicates a game choice. Existing flows keep their
exit. Direct and reject decisions, least-load and failover policies, the
designated fallback, group membership and destination stay in force.

A failed HTTP probe can reflect a service error. Use the game's own network
display to check packet loss and ping during a match. Probe timings cannot
guarantee a lower match ping or move a player to another region.

The Windows TUN driver and macOS Network Extension use a fixed prepared exit.
Single-exit profiles and profiles without suitable measurements keep their
configured route. Queue priority and timing still work when attribution and
the test connector are available.

### Temporary Windows download filter

On Windows, enable **Pause Windows Update downloads** while connected with
priority on. For up to 30 minutes the daemon rejects new TUN flows to known
download hosts while a prioritized game has received a reply
in the last 10 seconds. The filter
requires a fresh, unambiguous DNS association under
`download.windowsupdate.com` or `dl.delivery.mp.microsoft.com`. Shared
addresses, other hosts, existing transfers and traffic outside TUN can still
carry downloads. The switch arms the filter, so it may resume during another
game within that time. Turn it off or disconnect to clear it. Windows services,
update settings and firewall rules stay untouched.

## Background tests and results

You can switch desktop pages while a profile test, connection test, DNS check,
route trace, outbound server check or routing validation runs. Return to the
page where you started it to see the progress or result. Desktop results are
kept for the current app session. **Network Testing → Connection tests** reads
its job list from the running core.

| Where you started | Where to find and clear the result |
| --- | --- |
| **Profiles** | The **Test result** column shows each profile’s status. Open **Details** or the row menu for **Clear test result**. Use **Clear group results** in a group or **Clear test results** in **All profiles**. |
| **Connection** | Use **Clear profile test** under **Test** for the standalone result. If you chose a network path while connected, reopen the test dialog and use **Clear test result** there. Under **Advanced · Connection tests**, use **Clear result** for one check or **Clear results** for the suite. |
| **Network Testing → Connection tests** | Use **Clear** on a finished job or **Clear finished jobs** for the list. The jobs are hidden from this desktop view until the current app session ends. |
| **Network Testing → Route trace** | The result appears under **Decision** and **Evaluated rules**. **Clear trace** keeps the destination, transport and port ready to use again. |
| **Routing Core → Routing** | Clear an outbound’s last test from its row menu, or use **Clear server result** in its editor. **Clear validation** clears the report for the routing draft. |
| **Routing Core → DNS** | Use **Clear site results** for the site lookup batch. **Clear resolver results** clears the public resolver check so you can run it again with **Check public resolvers**. |

Clear actions apply to finished results. To stop the current profile batch,
use **Cancel tests** in **Profiles**. To stop a running network test job,
select **Cancel** next to it in **Network Testing**.

## Network Testing (UI-28 and UI-30)

Open **Network → Network Testing**. The default shortcut is **Command+6** on
macOS and **Ctrl+6** on Windows and Linux. The page has two tabs. Switching tabs
keeps your inputs and results. The default keys **8** and **9** open the two
tabs when you are on this page. Other test shortcuts act on the selected tab.

### Connection tests

Choose **Connection tests** to run URL, latency, TCP ping, exit IP, TCP/UDP
transfer checks, DNS, service or compound tests through the active profile. Choose a
test URL preset or enter your own address. **Run test** and **Refresh** sit at
the right of the testing panel in English. Tests keep running when you leave the
page. The job list shows queued, running and finished tests and lets you cancel
a job. **Clear** removes a finished job from the desktop view for the current
session. **Clear finished jobs** clears all finished rows. Open a result to see its
measurements or why a result is unknown. For a transfer timeout, check the
[stage shown in the result](troubleshooting.md#transfer-test-timeouts).

{{#include media/testing.html}}

### Route trace

Choose **Route trace** to check how the active router would classify a domain
or IP without sending traffic to it. Enter the destination, TCP or UDP, and a
port. **Decision** shows the matched rule or final fallback, the outbound and
the route generation. **Evaluated rules** shows which rules the router
checked. The latest trace and its inputs are available when you return to
**Route trace** during the same desktop session. Select **Clear trace** to clear
the result and keep the destination ready for another trace. Hover over a shortened outbound
name or focus it with Tab to read it.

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

### Recommendations in Routing Core

Next to **Bypass lists**, select the circled **!** beside a recommendation in
Compact, or expand the recommendation in Detailed, to inspect its destinations
and transport. In Compact, section headings also provide help. Select a step in
the **Routing flow preview** to inspect its details.

**Select all** includes both **Direct** and **Block**. To block
ads alone, select the ad rows individually. **Add to draft** appends the
selected rules. **In document** means the draft already contains the rule.

Review **Routing rules** and choose **Validate route**. This checks the
document. Choose **Apply** and confirm to fetch missing lists and activate
the draft. If a list fails to load, review the error and retry or remove the
affected rule. **Reset changes** discards all unsaved edits. To undo an
applied rule, remove it in the editor and apply again.

Direct downloads use your regular connection and can reduce VPN data usage.
Update presets are available before any traffic is observed. Check access
on your network first. Windows Update and Apple software downloads use
GeoSite. On Linux, select Ubuntu, Debian, Fedora, openSUSE, Arch Linux or
Alpine Linux for the listed package hosts. Ubuntu and Debian also offer
separate reporting controls. A recent two-way Direct exchange from a recognized torrent
app enables a rule for that IP and transport across all apps and ports.
Peers can see your public IP on Direct.

Google Ads, other ad networks and telemetry have separate block rules.
**Broad ad blocking** uses `geosite-category-ads-all` and can overlap with
individual network lists.
GeoSite matches domain lists when the router knows the hostname. GeoIP rules can block listed
phishing and malware addresses even when the hostname is unavailable.
The public tracker
rule sends tracker requests outside the VPN and exposes your public IP to
trackers. Peer connections follow separate rules.
Blocking can affect sponsored links, site features and crash
reporting. Content served from other domains can still appear.

Use **Network Testing → Route trace** to check which rule wins. Domain
matches normally precede IP matches. Within each stage, earlier rules take
priority. Make a fresh request and check its actual decision in **Connections**.

### Routing editor controls

- **Routing flow preview** shows the draft from capture through the routing
  decision to direct, proxy or reject. Select a node to inspect its details
  and open an action such as adding a rule or outbound, editing the fallback
  or opening DNS.
- **Outbounds**, **Outbound groups** and **Routing rules** use tables. Open
  the row’s **Actions** menu for its available actions. The outbound reachability
  check keeps running when you leave the page. Return to the row to see the last
  result for its server address and port, including tests started in the outbound
  editor. Clear an individual server result from the outbound’s actions.
  Use **Move up** or **Move down** to change rule priority. The first matching rule wins.
- **Add rule**, **Edit rule** and **Edit final fallback** open dialogs. Rule
  matchers still support suggestions and tokens for domains, IP/CIDR, GeoIP,
  Geosite, network, protocol and process. Saving a dialog updates the draft.
  Bypass Iran adds a managed Geosite tag for a supplemental list of Iranian-hosted domains.
  Keep the generated tag as entered. Reapply Bypass Iran if a syntax check flags that tag after an edit.
  **Validate route** checks the current draft in the background. Return to the
  same draft to see the result. **Clear validation** removes the report. **Apply**
  activates the draft.

With no proxy outbound defined, unmatched traffic follows the final fallback,
which defaults to `direct`. **Reset to default** keeps custom rules and bypass
rules, reads saved Optimizer direct domains separately and adds them as direct
rules while restoring a proxy fallback. **Full reset** replaces the document
after confirmation and re-adds the saved Optimizer direct domains as direct
rules. **Reset changes** restores the last applied document.
Both editing modes keep bypass preset downloads, custom sources, job progress
and daemon readback of the applied document.

`RoutingSystemScreen.tsx` (Routing System) displays the live read-only OS network map from
`GET /v1/network/map`: hostname/platform, interfaces and addresses, default and full routing
tables, DNS servers/search domains and system proxy state with collector notes. On Windows,
the daemon collects the map and software diagnostics in one PowerShell session per refresh.
If a query fails, the page displays the available data and identifies the missing check.
Long lists scroll inside their panels. Tab to a list to scroll it with the keyboard. The
**Other VPN and proxy software** panel lists software found by name (running/not running,
category, path, local ports and evidence) together with warning notes for possible
conflicts and leftovers. Select **Review cleanup** in the panel header to see which items
are eligible. The dialog also reports when there is nothing to clean. After confirmation,
the daemon rechecks the selected items while ordonnanz is disconnected.
If a VPN is using a route, disconnect it in that app or in system settings and refresh.
On macOS, select **Remove route** beside an interface-scoped IPv6 tunnel default in
**Default routes** to remove that single entry. Confirm the interface and gateway,
then approve the macOS administrator prompt. The app rechecks the exact route before
removing it. Reconnect the VPN that configured it to restore the route. Profiles adds an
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
section's panel underneath. Unsaved draft edits persist across tab switches, and
**Reset** and **Save** appear in the bottom bar while there are unsaved changes.
**Reset** opens a confirmation before restoring defaults. Inactive panels stay mounted
with the native `hidden` attribute so each tab's `aria-controls` target exists while
only the selected panel is visible.
Backup & restore lets
you choose exact settings sections, choose whether **Include secrets in backup** is on
(off by default; a visible note explains that plain backups with secrets are readable and
that excluding secrets keeps current local secrets on restore), optionally encrypt the
backup with a passphrase (ChaCha20-Poly1305 + PBKDF2-HMAC-SHA256), and restore only the
included sections while displaying schema-1/2 validation errors clearly.
**Export backup** and **Restore backup** sit directly below the **Backup JSON** editor.
In Compact, use the circled **!** beside **Include secrets in backup** for details.
A warning appears when the export includes secrets without encryption.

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

If a Monitoring refresh is still collecting data, another refresh shares that
collection. The next refresh after it completes requests new data. **Routing
System** also shares overlapping network map requests and collects a fresh map
after cleanup or route removal.

## Routing Core DNS tab (UI-31)

{{#include media/dns.html}}

In the demo, **Test sites** compares two names entered on separate lines.
Read **Route**, **Resolver** and **Path** for each answer. The sample policy
sends `wiki.team.example` directly to local DNS and resolves `outside.example`
through the tunnel. Your active rules determine which path each name uses.

In Compact, open **DNS** from the sidebar. In Detailed, open **Network →
Routing Core → DNS**. The Compact path map shows whether queries use the
physical network or the VPN, with the protocol beside the remote resolver.
Select the circled **!** beside a heading or field for explanations. Expand
**Pipeline details** to inspect resolver IDs and the pipeline generation.

In Compact **Test DNS**, enter domains on separate lines or separate them
with commas. Choose **A (IPv4)** or **AAAA (IPv6)** beside **Test sites**.

Old `#dns` links still open this tab.
If a previous core is still running after an update, the DNS tab keeps site tests
and pipeline status available. Restart the updated core when it is safe to disconnect
to restore resolver choices and the path map. On macOS, follow the
[local update verification steps](desktop-distribution.md#verify-a-local-update-on-macos)
if reopening the app leaves the previous core running.

### Choose resolvers

In **Edit DNS choices**, set the two paths independently.

- **Remote DNS (proxied names)** uses the VPN. The **Global DNS** group lists public
  resolvers, including IPv6 addresses where available. For a profile that carries
  only TCP, choose **Automatic**, DoH or DoT. **Custom DNS** accepts a UDP IP address
  on UDP-capable profiles, an HTTPS DoH URL or a `tls://` DoT address.
- **Local DNS (direct names)** uses the physical network. Choose **Automatic**,
  **System DNS (captured before tunnel)**, a UDP preset or **Custom DNS**. A custom
  address such as `192.0.2.53` uses UDP port 53. To specify a port on IPv6, use
  brackets, for example `udp://[2001:db8::53]:53`. Applying **Bypass Iran** adds
  **Iran DNS** to the list. Some of those addresses work only on specific networks.

Choose **Apply DNS choices** to save. An active helper-based tunnel reconnects.
On Linux and macOS, disconnect before changing DNS choices if the kill switch is
enabled. On macOS, Native mode uses the saved choices on its next connection.

### Automatic DNS with a country bypass

In helper-based desktop TUN, **Local DNS → Automatic** gives priority to the
country of the applied **Bypass Iran**, **Bypass China** or **Bypass Russia**
preset. For example, with Bypass Iran applied, the app prefers working Iranian
resolvers even if the public IP would suggest another country. If the regional
resolvers fail, it can use captured System DNS or a public direct resolver.

With no country bypass applied, Local Automatic can use a short HTTPS lookup
to estimate the country of the physical connection. The app keeps the country
code and skips the lookup while the kill switch is enabled. **Remote DNS →
Automatic** measures public DoH and DoT independently through the session's
primary VPN outbound. Profile DNS rules still govern names that match them.
[Resolver selection and fallback](routing-and-dns.md#dns-pipeline)

### Verify the selected resolver

1. Connect the profile and wait for **Active**. Automatic checks start after
   connection.
2. In **Active DNS pipeline**, choose **Refresh status** to see the current
   **Local server** and **Remote server**. Use **Final server** to see the
   configured pipeline fallback.
3. Enter a direct-routed name and a proxied name on separate lines under
   **Test DNS for multiple sites**, then choose **Test sites**. Compare **Route**,
   **Resolver** and **Path** on each result. A matching DNS rule or a fallback
   can cause an individual lookup to use a different resolver. **Source** shows
   when a result came from cache.
4. Choose **A** to request IPv4 answers or **AAAA** to request IPv6 answers.
   Either record type can be requested from a resolver addressed over IPv4 or
   IPv6.

**Flush cache** clears saved answers if you need to repeat a lookup. Site tests
continue in the background. **Clear site results** and **Clear resolver results**
clear their respective results independently. On a TCP-only profile, the DNS tab
also checks the public DoH and DoT endpoints and shows which answer through the
active profile.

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
launches and reboots. Reconnecting waits for the installed service without requesting
administrator approval again. If the helper needs repair after an update, disconnect
when convenient and choose **Permissions → Install TUN helper once**. Reopening the
desktop checks for a running background core before launching another one and retries
reading settings and profiles while the core becomes ready. An active session takes
precedence over a saved reconnect request.

If you see **Tunnel cleanup could not be confirmed**, wait before reconnecting.
The core retries automatically while the helper restores DNS, routes and firewall
rules. A pending cleanup blocks a new tunnel. The warning clears when the core
confirms recovery or reports a new active connection. If the warning persists,
check the connection log before trying again.

While connected the helper also watches the physical default route
read from the routing table (ignoring the tunnel's own scoped and split default routes, so
its own route changes are never mistaken for a network change) and repairs the bring-up
state after a real interface or gateway change; the daemon health monitor detects route
changes, a closed helper connection or a stopped flow loop, and can reconnect the active
profile with backoff (waiting while no default route exists), and records diagnosed
reconnect/network events for the Diagnostics screen. In TUN mode the captured resolver uses
split DNS: direct-routed names resolve through the local/system resolver captured before
DNS capture (on the physical interface, with a helper direct permit), while proxied names
use the remote resolver through the VPN tunnel (`udp://1.1.1.1:53` when no profile DNS
section is configured); explicit DNS rules and `detour` tags select their configured path,
and unsupported schemes fail closed. The daemon periodically probes the VPN server so it
reconnects after a network change even when the default route looks unchanged. The physical default-route interface and gateway are discovered at
runtime and re-read as the network changes. Direct sockets bind the current physical
interface. The helper keeps a recovery record of the DNS addresses it changes and
removes the record after successful restoration. TUN flows follow the active routing/bypass rules for TCP and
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
If the widget shows **Unavailable** after an upgrade, open ordonnanz from
Applications. Opening the window requests a new widget timeline even when the
background connection has stayed active. With missing or stale data the widget
requests a retry after one minute. macOS schedules the actual refresh. The macOS installer
registers the bundled widget for the signed-in user. An older copy of the app in
Applications can keep its widget running even after an upgrade. Keep backups
as ZIP archives outside Applications. If the desktop still shows the old
widget, remove it from the desktop and add it again from the widget gallery.
This does not change your VPN settings.

While connected, ordonnanz samples status and traffic every second. Click the
circular **Refresh** arrow on any size of widget to read the latest sample.
This works even if you have turned off connection controls. **Next check**
(the timer icon on small widgets) counts down in minutes and seconds to the
next scheduled request. At zero, macOS may still be waiting to refresh the
display. Check **Updated** for the age of the displayed sample. Changing the
connection also requests a refresh.

On the **small macOS widget**, click **Group** to open a list of groups with
valid profiles. Pick a group to see only its profiles. Each page shows up to
four rows. Use the bottom arrows for more pages, the top arrow to change
groups, or **×** to return to status. Browsing leaves your VPN untouched.
Selecting a profile switches to it if connected, or sets the target for the
next connection if idle. The power button still connects or disconnects.

The picker requires a fresh status, visible profile names and enabled widget
actions under **Settings → macOS widgets & controls**. It appears when the
background worker has supplied at least one valid group. For very large lists
use **Profiles** in the app. Small widgets share the same open list.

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
snapshot refresh. Selective backups include the `native_surfaces` section. In Compact,
select the circled **!** beside the section heading for availability and refresh details.
Native macOS VPN profile support uses the signed Network Extension system extension described in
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
pointer targets and token contrast. Real screen-reader/browser verification remains a
separate manual step.

## Security review (UI-38)

Desktop security boundaries are covered by regression tests for least-privilege
capabilities/CSP, bridge path validation/redaction, deep-link confirmations, secret-free
fixtures, bounded extension IPC and signed update validation.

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
| Network jitter management | **Adaptive** or Fixed thresholds | Adaptive accounts for changes in the gaps between arrivals. Try fixed thresholds to compare on a stable connection. Both modes forward ready data immediately. |
| Shared TCP streaming buffer | Off, 1, **4**, 8 or 16 MiB | Limits extra queued download payload across the tunnel. Try 1 MiB to conserve memory or 8 MiB if several busy downloads compete. Off keeps only the base TCP queues. |
| Tunnel polling interval | 5, **10** or 20 ms | Controls timer checks such as TCP retransmissions and idle cleanup. Incoming packets and ready TCP or UDP replies wake the tunnel immediately. Try 20 ms for fewer timer wakeups. |

Bold values are the defaults. Change one setting at a time and compare the
same workload after reconnecting. For example, 32 KiB buffers and 8 chunks
give each TCP connection 64 KiB of socket buffers and up to 192 KiB of queued
payload before borrowing from the shared pool. The queues fill on demand.
The displayed capacities exclude protocol
state, in-flight data and other memory used by the core.

When a TCP connection closes, the tunnel frees its buffers and reports its
final byte counts to diagnostics without keeping another copy in the packet loop.

For help choosing settings, see [Video playback in TUN mode](troubleshooting.md#video-playback-in-tun-mode).

### Local proxy buffer budget

The local mixed proxy uses **Proxy buffer budget** in Core → Connection limits.
Each unit of the existing `connection.max_connections` setting supplies 8 KiB
(default 384 units, or 3 MiB). Each connection starts with 2 KiB per direction.
At the default setting, up to 768 light clients can share the read buffers.
Sustained uploads and downloads can each grow to 64 KiB in steps after
consecutive full reads. Growth above 8 KiB requires at least twice the
proposed size free in the pool to leave room for other connections.
Small requests are forwarded without waiting to fill a buffer.
When growth would exceed the budget, the transfer continues at its current size.
When even the initial buffers are unavailable, new connections wait for space.
The OS backlog and client timeouts limit how long requests can wait. A client
that sends no initial byte for ten seconds releases its slot. Socket memory,
request headers and protocol state are separate from this budget.
The control API's
log, routing-log and event rings and the TUN flow table remain bounded as documented above.

### Tunnel traffic priority

Open **Core → Connection limits → Advanced tunnel settings** and find
**Tunnel traffic priority**. Choose **Save**, then reconnect. If the controls
are missing, update the desktop app and core together. **Restore tunnel
defaults** resets the priority controls along with the other tunnel settings.

| Control | How to choose |
| --- | --- |
| Priority order | Choose any of the six orders. The default is **Playback → Upload → Download**. The first ready group gets the first turn in a batch. |
| Priority strength | **Strong** gives the first group up to four turns before the others and favors the second over the third two to one. **Moderate** gives the first group two turns and alternates the other two. **Equal turns** rotates through all three in the chosen order. |
| Ordinary traffic turn | A waiting ordinary reply gets a turn after at most 1, 2 or **4** priority packets. Try 1 or 2 when browsing feels slow during a transfer. |

For example, choose **Upload → Playback → Download** when sending large files
while watching a video. Try **Download → Upload → Playback** for a workstation
that mostly receives files. If the preferred activity is idle, the next one
can use the available turns. The core continues to detect changes in traffic
automatically. These controls apply to TUN traffic only.

### TUN reply priority

By default, TUN favors likely playback first, then active uploads,
then downloads. This works automatically with both jitter settings. For
example, when you send a large file while downloading another, acknowledgments
for the upload get an earlier turn. Small interactive replies keep a separate
place in the queue. The tunnel does not reserve bandwidth or cache media.
On a saturated link, other transfers can take longer.

The core measures recent TCP and UDP traffic in each direction. It halves
the weight of older bytes every 125 ms and resets the estimate after 500 ms
of inactivity. A direction with at least 16 KiB of weighted traffic and twice
the volume of the other direction counts as active. A connection can switch
from upload to download without reconnecting. This also works for encrypted
files and does not require the file name or type.

With the default settings, up to four playback packets go before a
waiting transfer packet. When both transfer directions compete, two upload
replies go before one download reply. A waiting ordinary packet gets a turn
after at most four higher-priority packets. Empty queues are skipped and
packets stay in order within a flow. These ratios describe packet order,
not guaranteed speeds or shares of the link.

When both halves of a connection are ready, the relay checks whichever of
upload or download comes earlier in the order. A busy TCP writer gives the
reader a turn after about 64 KiB of queued writes. When download comes
first, a busy TCP reader yields after eight reads. The preferred UDP
direction yields after 16 datagrams. Short requests can go immediately.

For plaintext HTTP/1.0 or HTTP/1.1, the core examines at most the first 8 KiB
of the TCP response stream for a complete 200 or 206 header block. It forwards
bytes as they arrive, skips unrelated header values and never scans the body
for more headers. Only the first response on a reused connection is eligible
for this check. Header values are not logged by the classifier.

| Response hint | Initial classification window up to |
| --- | --- |
| Video, audio, HLS or DASH content type | 2 MiB |
| 206 with a byte range in `Content-Range` | 1 MiB |
| Attachment, or `application/octet-stream` with a declared size of at least 128 KiB | 512 KiB |
| Image content type | 256 KiB |

An explicit file attachment uses download priority even for a video file.
Audio, video and streaming playlists otherwise use playback priority. Images,
generic byte ranges and binary file hints use download priority.
The largest matching allowance applies. A declared `Content-Length` or
valid byte range caps the allowance at the end of the response. Conflicting
lengths disable the header hint. These are scheduling limits, not memory
allocations. With **Adaptive** enabled, eligible TCP downloads can qualify
for shared buffer space after 2 KiB in the sampling window instead of 4 KiB.
The same pool limit applies. **Off** still disables borrowing.

With HTTPS, including HTTP/3, the core cannot read `Content-Type` or `Range`.
When a cached DNS name has a label such as `media`, `video` or `download`,
TCP and UDP flows can get priority through the first 256 KiB if received
bytes are at least eight times sent bytes. A visible HTTP response type
takes precedence over a name. For example, a page served as `text/html`
on a video host does not get playback priority from its hostname.

At the start of a flow, the scheduler uses a name only if the session
resolver observed it within the last 60 seconds. A stale answer returned
when the upstream resolver is unavailable cannot grant priority. If different names shared
the address during that time, the scheduler ignores the name until the
conflict expires. The session map holds up to 4,096 addresses. It removes
older entries in batches when full. Scheduling does not issue extra DNS
queries or select a route.

| TUN path | Which answers can inform scheduling |
| --- | --- |
| Windows | Successful queries through the local DNS listener on port 53. |
| Linux | Queries reaching the tunnel resolver, regardless of which system resolver manager the distribution uses. |
| macOS helper | Queries reaching the helper session's local resolver. |
| macOS Network Extension | Successful A and AAAA answers queued for the extension through its IPv4 UDP DNS listener. A new session starts with an empty map. |

An application can reuse an address from before the tunnel started, connect
by IP or use its own encrypted resolver. In those cases a name may be
unavailable. The core can still use recent traffic direction, timing and
visible HTTP response headers. A missing name alone does not mean the
tunnel failed.

At the start of a burst, short replies can use the ordinary queue while
growing transfers get download priority through the first 64 KiB. If at least
32 KiB arrived before a pause of at least 80 ms and under 15 seconds, the next burst
gets priority for up to 2 MiB. A short outgoing request during a continuous
download can also start this window, for example when you seek in a video.
Adaptive mode raises the minimum pause to as much as 160 ms when TCP or UDP
arrivals are uneven, so ordinary variation is less likely to trigger a new segment.
The tunnel schedules whole connections. It cannot move a new video segment
ahead of earlier bytes on the same TCP stream. These signals can indicate segmented playback.
Other transfers with similar timing and byte counts can match too.
After a temporary hint expires, recent transfer activity still counts.

### TUN queues under load

If the tunnel writer falls behind, the shared UDP reply queue holds 256 packets.
Each blocked association can hold one more packet while it waits for space.
The upload side can still forward acknowledgments. Prolonged congestion can
still cause losses upstream. Closing the tunnel discards pending replies.

TUN TCP downloads start with a 2 KiB read buffer. Two consecutive full reads
double the next read size, up to 8 KiB. After eight small reads (1 KiB or less)
or five seconds waiting for data, the buffer returns to 2 KiB. Receiving
4 KiB within 40 ms lets a full download queue borrow extra space for 150 ms
when the shared buffer is enabled. Each qualifying burst renews that window.
Fixed thresholds allow up to one extra queue depth. Adaptive mode tracks
changes in read wait times, excluding time spent waiting for queue space.
It can extend the sample to 120 ms, the borrowing window to 470 ms and the
extra depth to twice the base depth. These windows control eligibility for
buffer space. They do not delay playback to fill a buffer. As the flow
stabilizes the allowances fall back toward the fixed values. The shared
budget defaults to 512 slots of 8 KiB each. Unused reservations expire
with the window. Queued bytes keep their slots until the tunnel takes them.
When space runs out, only that reader waits. The default base queue holds 32 chunks per
direction (up to 16 KiB each for uploads and 8 KiB for downloads). The bridge
combines already queued upload data into writes of up to 16 KiB. When a full
upload queue drains, the tunnel can resume forwarding before its next timer tick.
The bridge
keeps at most one partial download chunk outside those queues. These limits cover
queued data only. Total memory also depends on the number of open connections,
socket buffers and the selected protocol.

The shared data-plane limits are the same on Windows, Linux and macOS. TUN TCP termination
uses the configured ring size (default 64 KiB per direction) for the normal
flow budget (default 1024). An extra 25% of TCP flows can start with rings of
up to 16 KiB per direction. At saturation the client can retry its SYN when
space opens. The UDP relay normally uses the original flow limit and
expires ordinary idle associations after 60 seconds by default. Both protocols have
a bounded [Gaming reserve](#how-priority-works) for identified owners. The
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

On Windows and Linux, **Settings → Window and tray → Start minimized to tray**
keeps the webview unloaded on the next launch. The tray and core start as usual.
Open the app from the tray to load the interface. If the tray cannot start, the
window opens automatically. Once you have opened it, **Close to tray** hides the
window and leaves its webview loaded. On macOS, **Start minimized to tray** starts
with the window hidden while WebKit loads.

On macOS, open **Settings → Window and tray → Show in Dock**, choose an option
and save your settings. In Compact or a narrow Detailed window, select the
circled **!** beside the selector for guidance. **Always** keeps the standard Dock icon.
**Only when the window is visible** hides it when you minimize or hide the
window. Switching to another app leaves the icon in place. **Never** keeps the
icon hidden even with the window open. Hiding the icon also removes ordonnanz
from Command-Tab. Click the menu bar icon to bring the window back. If the menu
bar icon is unavailable, ordonnanz keeps the Dock icon visible.

To keep the app running when you click the red close button, enable **Close to
tray** separately. The Dock setting does not change the VPN or quit behavior.

On macOS, **Settings → Window and tray → Previous Mac version** shows whether
the installer saved an earlier app. It keeps at most one ZIP outside Applications.
Use **Delete previous version** and confirm to free that space. This leaves your
current app, profiles and active connection untouched.

Windows and Linux have no previous-version ZIP to delete in Settings. On Windows,
Setup checks for unused session files after a successful install. If an older
session is still connected, leave its files in place. Setup checks again at the
next upgrade. On Linux, use your distribution's package manager to review cached
packages. Clearing the package cache can affect offline reinstalls.

On Windows, opening the launcher again in the same session shows the existing
window. This also opens the first window of an app that started in the tray.
WebView2 on Windows and WebKit on Linux and macOS can run several processes
for one open interface. Use **System → Monitoring** to check how much memory
the application and its background core are using.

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
