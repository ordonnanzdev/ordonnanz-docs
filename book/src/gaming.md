# Optimizer and Gaming

Open **System → Optimizer** to see games, calls, AI tools and other apps
together. For ordinary browsing and streaming, [tunnel connection reuse](desktop.md#reusing-tunnel-connections)
works automatically on eligible profiles even with game priority off.

Browse [supported games](#supported-games) or [supported applications](#supported-applications)
to check a title before connecting. On the website, search either list by
name, ID, group or icon source. Optimizer shows the test host for the selected title. For example,
enter `Unofficial` to see community artwork or `Web only` to find services
that require a recognized browser. Select a name to open the artwork source.
The two searches are independent.

## Traffic presets

Connect TUN, keep **Enable traffic priority** on and start with **Auto**.
For example, open Telegram and an AI coding assistant during a download.
**Optimizer only** mode starts the same packet scheduler without a VPN profile or
server: every flow routes directly while DNS optimization and traffic priority stay
active. Concurrent direct connections share one physical-interface lookup, and a failed
lookup is reused briefly instead of starting a PowerShell process for every flow.
**Running now** shows the active connections. **Short replies** means
small exchanges can go earlier in a busy queue. **Media startup** favors
the start of playback and recurring segments. These labels describe
eligibility. A large file in a chat does not get continuous call priority.

| Traffic preset | Extra application scheduling |
| --- | --- |
| Auto | Short replies for Communication, Social, AI & Agents and Development, plus Streaming playback |
| Balanced | Short replies for Communication |
| Gaming | No extra application boost beyond the existing game and voice scheduling |
| Developer | Short replies for Development and AI & Agents |
| Work | Short replies for Communication and AI & Agents |
| Streaming | Playback starts and recurring bursts in Streaming |
| Custom | Short replies for selected apps, or playback for selected streaming apps |
| Custom Auto | Pick categories like Auto: Streaming uses media startup, other chosen categories use short replies |

Select **Custom Auto** to build your own Auto from any combination of activity
categories. It starts with Auto's combination — Communication, Social, AI &
Agents, Development and Streaming — and the category chips let you add or
remove Gaming, Communication, Social, AI & Agents, Development, Streaming and
Downloads. **Streaming** gets media startup; other chosen categories favor
short replies. The selection is saved on this device and applies live to new
and existing TUN flows without changing their route. Games keep their own
**Priority for this game** switch. **Always prioritize** and **Custom** remain
independent from Custom Auto.

Applications remain in their **Streaming** and **Downloads** groups. Separately,
Optimizer has an **Other** section for detected traffic types that do not belong
to an app: **Downloads**, **Video streaming** and **Media**. Each type has a
priority switch; see [Other detected traffic types](#other-detected-traffic-types).

### Downloads and direct Steam traffic

Core recognizes content-delivery download hosts and labels them as bulk
downloads instead of normal requests or media playback. The built-in list
includes `steamcontent.com`, `steampipe.akamaized.net`, Epic download hosts
and Windows Update delivery hosts. A label such as `download` or `downloads`
also counts. Other hosts still use the response headers and transfer pattern.

A saved Optimizer direct domain applies by its name for known service hosts
on new TCP connections, even when the scheduling hint is older, the address
is shared or the service uses another port. This is the domain-rule approach
that made a single `steamcontent.com` rule work for every Steam content
subdomain; approving one observed IP alone only covers that address while it
is fresh. Explicit routing rules still take precedence. Use **Add by domain**
in **Service routes** for Steam downloads so `steamcontent.com` and its
subdomains stay direct.

Recognized download flows also get the larger rings and deeper queues
described under [Other detected traffic types](#other-detected-traffic-types),
so they can use available bandwidth while games, calls and prioritized apps
keep their turns.

### Other detected traffic types

The **Other** section in Optimizer controls traffic types detected without an
application owner:

| Traffic type | Detection | Priority effect |
| --- | --- | --- |
| Downloads | Recognized download/CDN hosts or bulk transfer patterns | Bulk downloads and uploads use the transfer lanes too |
| Video streaming | Video/HLS/DASH responses, recurring playback bursts or media hosts | Playback start and recurring segments get priority |
| Media | Audio or image responses | Media responses get priority ahead of ordinary traffic |

Each type is on by default and can be switched off. When off, that detected class
goes to ordinary traffic. Prioritized apps, games, calls and voice stay stable.
**Prioritize downloads above apps** is a separate switch, independent of
**Always prioritize**: it gives detected downloads the first four turns each
round while games, calls and apps still keep bounded turns. It requires
**Prioritize downloads** and is disabled otherwise. The switches take effect on
live TUN scheduling and are saved locally. They do not change routes or reset
open connections.

Recognized download, media and transfer hosts also get a larger per-flow TCP
ring (up to 512 KiB for at most 32 enlarged flows), an upload queue up to twice
as deep, a 16 KiB read chunk for bulk downloads, and up to four times the base
queue depth. They can borrow extra shared transfer slots, improving both
download and upload throughput while the ordinary scheduler keeps its bounded
turns. The shared buffer setting and configured flow budget still cap total
memory. Connections already open keep their buffers and path.

The preset is saved on this device. Changing it updates existing TUN flows
without switching their route. Games keep their separate priority switch.
Small two-way voice traffic can still qualify in every preset. Ordinary
traffic keeps a turn. Bulk uploads and downloads follow the existing
transfer settings. Network congestion and remote processing still matter.

In **Title settings**, turn on **Always prioritize this app** (directly above
**Include in Custom preset**) and click **Save for this title** to give a
supported non-game app short replies — or media startup for Streaming apps — in
every traffic preset, including Custom. This switch is separate from **Include
in Custom preset**, which only adds the app to the Custom preset. Always
prioritize applies even while another preset is selected, and Custom remains
its own preset. Games keep their own **Priority for this game** switch.

Open the **Priority overview** tab to see which tools and apps take priority in
each traffic preset. Pick a preset and an app category to filter the list; each
entry shows why it is prioritized, such as **Always prioritize**, **Short
replies**, **Media startup**, **Custom**, **Custom Auto**, or **Game priority**. In **App & game
library → More filters**, **Prioritized only** narrows the current library to
titles that receive priority in the active preset. The tab remains visible when
the current core does not report preset data and explains that preset
information is unavailable while existing game priority settings remain in
Optimizer. The **Overview**, **Gaming**, **Communication**, **Social**,
**AI & Agents**, **Development**, **Streaming** and **Downloads** filters stay
visible; when an older core omits category metadata they are disabled with an
explicit note. **Other** in Optimizer is a separate section for detected traffic
types, not an application category.

To build a **Custom Auto** preset, choose **Traffic preset → Custom Auto** and
toggle the category chips shown there. Each toggle saves immediately; empty
selection leaves non-game apps on ordinary scheduling. Custom Auto is separate
from the app-by-app **Custom** selection.

To build a **Custom** preset, select an app, turn on **Include in Custom
preset** under **Title settings**, and click **Save for this title**.
Repeat for each app, then select **Custom**. Selecting a category such
as **Gaming** or **Social** only filters the view. Choose **Overview** to
browse all categories. Custom labels only store notes.

## Desktop game detection

The library lists titles recognized by Core. A listing does not guarantee
that the publisher offers a native build for your operating system.
Start the game itself, clear the library filters and allow a few seconds
for **Running now** to refresh. The desktop checks process names and
executable paths without reading game arguments.

| Platform | What the desktop checks | Why a title may be missing |
| --- | --- | --- |
| Windows | A native process snapshot. Only ambiguous filenames need a path lookup. No PowerShell window opens for this check. | If access is denied, a shared executable such as `Client-Win64-Shipping.exe` cannot be attributed to Wuthering Waves by name alone. |
| macOS | Full command names from the system process list. For a recognized Wine runtime, Core also checks the process name reported by macOS. | The system may expose only the runtime or hide the game name. |
| Linux | The executable link in `/proc`, with the process name as a fallback. Optimizer skips parent process lookups. | Process visibility can be restricted. Wine or Proton may expose only a shortened name. |

For a recognized Wine runtime, the reported name must include a complete,
known `.exe` filename. A partial name is insufficient. Opening the launcher
alone does not identify a game. On Windows, `Discovery.exe`, `Discovery-d.exe`
and `Discovery-e.exe` are treated as THE FINALS even when the executable path
is hidden by permissions, and also when the path uses the game's usual
`THE FINALS`, `TheFinals` or `Discovery` folder. THE FINALS boots
`Discovery-d.exe` or `Discovery-e.exe` from `Discovery\Binaries\Win64` at
launch. A readable path in an unrelated folder stays unidentified. Selecting
a title manually lets you save notes or test its website without assigning
unidentified traffic to it.

### Custom apps and destination discovery

Expand **Custom apps** in Optimizer to add any application by display name
and executable file name, such as `AnyDesk` or `tool.exe`. Paths are reduced
to the file name. Up to 64 custom apps are saved locally across restarts.
Each app has a route:

| Route | Behavior for new TUN flows |
| --- | --- |
| Configured routing | Keep the existing rules and profile route |
| Direct | Dial matching flows directly outside the VPN |
| VPN | Force matching flows through the configured proxy outbound |
| Discover destinations | Keep the route and record observed hosts and IPs |

Route choice uses the same executable attribution as **App** and **Web**
counts. The daemon waits up to 5 milliseconds for attribution before dialing a
new TUN flow and uses the same rule on each new connection. Existing flows
keep their route. Removing the app returns its traffic to configured routing.
Let the app run while connected to see **Observed destinations** for the
selected app. The list is bounded to 24 destinations per app and resets when a
new tunnel connects. Choose **Direct rule** or **VPN rule** on a host or IP;
each app stores up to 32 destination rules, and rules match that executable
only. A destination rule matches the exact host, a domain suffix or the IP.
The **Priority overview** and title switches still apply to custom apps.
Local-proxy mode carries no process attribution, so these app routes apply to
TUN flows.

**Live connections** uses active rows from **Connections**, including
identified local proxy connections. **Running now** separates **App** and
**Web** counts. The overview includes both sources. Closed connections
and blocked attempts do not count.

- **App** means the operating system identified the game, application or
  one of its recognized helpers as the socket owner.
- **Web** means a recognized browser owns the socket and the domain or
  a labeled IP estimate suggests a supported service. A Web row can appear
  even if the desktop app is closed. Background requests and shared IPs
  can make this estimate imprecise. Core does not read tabs or decrypt HTTPS.
  A missing domain, unknown owner or ambiguous catalogue host can leave a
  browser connection visible only in **Connections**.

For example, open Discord and its website, then choose **Discord** in
**Running now**. Under **Live connections → Advanced connection view**,
choose **Source → Web** and **Protocol → UDP** to inspect browser datagrams.
With priority enabled, small two-way UDP exchanges to a recognized Discord
voice domain can receive the **Interactive UDP** hint automatically.
This requires the same traffic pattern as the native app. Other Discord
browser traffic keeps its normal scheduling. Web matches cannot reserve
game slots, pin idle sockets or change routing.

### Browser detection lists

Select a service in **Optimizer → Title settings** and expand **Browser
detection lists**. This option appears for 46 services with 47 GeoSite
and four GeoIP lists. The daemon reuses supported lists from the local
routing cache. **Load missing lists** contacts the rule-set mirror for
the displayed missing tags. The mirror can see the request and its source
address. The downloaded files persist in a separate local cache across
restarts. Loading them does not add a Direct or Block rule.

- **GeoSite** in Live connections means the built-in browser catalogue had
  no match and an exact domain or domain suffix matched a service list.
  The selected traffic preset can then favor that service. The detector
  skips keywords, regular expressions and conflicting service matches.
- **GeoIP estimate** appears only when the domain is unavailable and a
  public address matches one supported service. Shared addresses can be
  misleading. These rows keep standard priority. If a domain becomes
  available, it replaces the IP estimate even when it has no match.
- For example, Telegram offers both lists. WhatsApp uses GeoSite. A shared
  network for several social apps does not identify a WhatsApp connection.

The daemon checks open browser connections again after loading. **Loaded**
means usable entries were indexed. To limit memory, each service file is
limited to 2 MiB, with up to 4,096 entries each for exact domains and
suffixes or 2,048 network entries. IPv4 prefixes shorter than /16 and
IPv6 prefixes shorter than /32 are skipped. A missing list leaves built-in
detection available.

If a running title shows zero, start an online action and check the owner
in the active list under **Connections**. A pending lookup can appear on
the next refresh. Service tests still require a TUN connection. If the whole Optimizer page is unavailable after an update,
check that the running Core and desktop app are from the same release.

## When the tunnel is busy

**Enable traffic priority** covers TCP and UDP. A game can use either
protocol or both. For total activity, check **Connections** in the title
overview. **UDP** shows only part of that count.

When normal slots fill, Core checks the socket owner before using extra
capacity. With the default flow budget, TCP and UDP each have 32 extra
slots. Native Gaming and Communication apps, Spotify and SoundCloud can
use the first 16. Browser visits, AI tools and sync clients cannot claim them.
The remaining 16 are for priority games. Launchers keep normal packet
scheduling even when they use an extra slot.

The reserve is bounded. An unknown owner, a slow system lookup or a full
reserve can still mean a TCP retry or a dropped datagram. Turning priority
off disables the reserve for new flows. Turning it off for one game
removes that game's priority. See [How priority works](desktop.md#how-priority-works).

### Staying connected in a lobby

Core keeps identified TUN game, launcher and communication connections during quiet
periods, including when you turn priority off. A full table does not evict
those sockets. TCP follows normal connection closure. For UDP, after the
idle interval, Core asks the operating system whether the original process
still owns the socket. Two consecutive missing or changed owner reports
allow cleanup. New traffic cancels the pending check.

This is local protection. It sends no extra packets to a game server.
A server timeout, network failure or stopping the tunnel can still end a
session. If the OS cannot confirm closure, a quiet association may remain
until a later check or tunnel shutdown. Unidentified flows use normal limits.

## Desktop workflow

1. Connect a TUN profile. In **Running now**, select a title to inspect its
   connections. Selection changes the view. Use **Priority for this game**
   and **Save for this title** to change its scheduling preference.
2. Run **Test latency** for the selected service. Repeat within 20 seconds
   to check for **Reused HTTPS connection**. Each run asks the server for
   fresh headers. TLS stays active. After 20 seconds idle or 30 seconds total,
   the next test opens a new connection and verifies the server again.
   Check the game's own network display for match ping and loss.
3. If downloads compete with a match, open **Service routes**. Look for
   the download address separately from the store and sign-in addresses.
   Switch titles to view their own results and switch back to review earlier
   tests. Before any address appears, use **Add by domain** to preview a rule.
   Confirm only if you want new matching connections from any app to expose
   your public IP. Without TUN this queues for the next tunnel session.
   Review [scope and removal](desktop.md#service-routes).
4. **Compare with direct** opens the domain preview. Select **Test address**
   for a specific endpoint. **Start comparison** reveals your public IP to
   the host. Review both
   results before choosing **Use direct**. The choice applies to new TCP 443
   connections from any app to that matching host and IP. Choose **Remove
   direct route** to undo it. Disconnecting clears session choices and keeps
   saved title preferences.

See [service eligibility and restrictions](desktop.md#service-routes),
[interpreting timings](troubleshooting.md#slow-first-request-or-repeated-tls-setup)
and the [temporary Windows download filter](desktop.md#temporary-windows-download-filter).

## Discord service routes

Select **Discord** in **Applications** and open **Service routes**.
Optimizer lists invite links, the gateway, voice signaling, attachments,
updates, status, and support separately. Each service needs its own
approval. Check the current host in Optimizer before starting a comparison.

[Discord voice connections](https://docs.discord.com/developers/topics/voice-connections)
can use a different regional host after switching channels.
Voice packets use UDP and signaling can use another port. Both stay on
their configured paths. An HTTPS timing cannot measure call quality.
Check **Live connections** for observed traffic. A missing address here
does not mean the call is blocked.

## Other shared services

The list separates services such as [launcher downloads and sign-in](https://www.epicgames.com/help/c-36624475/a15422130),
[service status](https://status.riotgames.com/) and [account access](https://support.2k.com/hc/en-us/articles/115015202748-2K-Account-FAQ).
For example, THE FINALS and ARC Raiders share a sign-in service. A direct
rule for its host applies across both titles and other apps, including
a browser. Keep sign-in on the VPN if you only want direct downloads.
A listing identifies a possible service. It does not imply that every
edition uses the host or that the host carries match traffic.

## Finding a game or application

Open **App & game library** and search by title or short ID. Icons appear in the
suggestions, on running cards and beside **Title settings**. They load from
the app. A letter or edition number stands in for missing artwork.

Select a card in **Running now** to update the overview. **Connections**
counts the selected title’s active flows, including the **UDP** subset.
**Sent** and **Received** total the bytes on those flows. The totals can
fall when a connection closes. A dash means the tunnel is unavailable.

Choose **Games** or **Applications** in **App & game library**. These buttons
also filter the searchable library. To find an installed Anno game, choose
**Games**, open **More filters**, select **Ubisoft** and type `Anno` in
**Game or app**. Choose **Running only** to show processes and recognized
connections, or **Saved only** for titles with local preferences. If there
are no matches, use **Clear filters**. These filters leave traffic unchanged.

In **Live connections**, open [Advanced connection view](desktop.md#advanced-connection-view)
to filter by source or protocol, search for an exit or sort by traffic volume. To
review approved bypasses, use **Direct rules** in **Service routes** when
the route filters are available.

Publisher groups are shortcuts for browsing. **All** includes entries
without a group, LAN and custom notes. Availability of online features
varies by edition. For example, the Anno service test can measure the
publisher website without an active multiplayer session. Approving its domain affects that exact host
across applications. It does not choose the host of a co-op session.

## Genshin Impact and related games

Choose **Games** and open **More filters**. Select **HoYoverse** to find
Genshin Impact, Honkai Impact 3rd, Honkai: Star Rail and Zenless Zone Zero.
Search by short ID such as `hsr` or `zzz`. **Kuro Games** groups
Punishing: Gray Raven and Wuthering Waves. Clear the publisher filter to
find Arknights: Endfield, Infinity Nikki and Tower of Fantasy.

Start the game itself for automatic detection. Both `GenshinImpact.exe`
and `YuanShen.exe` identify Genshin Impact. Each HoYoverse game has its
own website test. The account and community hosts are shared, so a direct
rule for either host applies across titles. Check the game for your server
region and ping. The website timing measures a separate HTTPS request.

## Fighting and strategy games

Use **Game or app** to search by series or edition. Try `Tekken 8`, `MK 11`
or `Civ 7`. Select the edition before saving its region, ping and priority.

| Series | Desktop catalogue |
| --- | --- |
| TEKKEN | 7 and 8 |
| Mortal Kombat | 1, 11, X / XL, Komplete Edition, Arcade Kollection and Legacy Kollection |
| Civilization | II, III, IV, IV: Colonization, V, VI, VII and Beyond Earth |

**Test latency** checks the series website or support site. A redirect or
an error from that website tells you little about a match. Editions using
the same host share its address comparisons and direct rules. A direct
website rule does not select a multiplayer region or reroute the entire game.

Use **Live connections** to inspect the selected game's observed peer or
relay. Check latency in the match itself. Detection needs a recognized game
executable. A generic launcher or emulator alone cannot identify the game.
Catalogue entries do not imply that online services are still available
for older releases or that every edition runs on every desktop platform.

## Gaming library

The following modules provide building blocks and test fixtures. Desktop
controls are described above. For example, the desktop update filter acts
on new TUN flows and leaves operating-system update settings unchanged.

| Task | Module | What it proves |
| --- | --- | --- |
| G-01 | `ordonnanz_gaming::profile` | JSONC profile schema and validation (`tests/fixtures/gaming/profile.jsonc`) |
| G-02 | `ordonnanz_gaming::discovery` | Labelled observations, source policy, TTL expiry, shared-CDN/DNS-front exclusion (`discovery.json`) |
| G-03 | `ordonnanz_gaming::measure` | Idle/loaded median, p95, loss and RFC 3550 jitter over a fixed window (`measurement.json`) |
| G-04 | `ordonnanz_gaming::select` | Weighted scoring, disqualification, sustained-switch hysteresis, cooldown, hourly cap, session pin (`selection.json`) |
| G-05 | `ordonnanz_gaming::qos` | nftables DSCP script and `fq_codel`/`cake` qdisc command plan |
| G-06/G-07 | `ordonnanz_gaming::pause` | Snapshot-first restore tokens, bounded 15..240 minute windows, automatic expiry, crash recovery, read-back verification on Windows/macOS/Linux with injected runners (`pause.json`) |
| G-08 | `ordonnanz_gaming::nat` | NAT type/regression checks and UPnP/NAT-PMP/PCP console port guidance (`nat.json`) |
| G-09 | `ordonnanz_gaming::modes` | One-toggle simple mode, expert changed markers, honest diagnostic decomposition (`modes.json`) |
| G-10 | `ordonnanz_gaming::evidence` | Sealed before/after/control bundles, verdict rules, no claim without a verified improved bundle, one-command rollback (`evidence.json`) |

## Claims and limits

{{#include media/gaming.html}}

- "Improved" requires at least `min_samples` samples per window, non-empty sample hashes, a
  control window when configured, control drift below `control_drift_ratio` of the claimed
  gap, and improvement in both median and p95.
- The library's pause tests model Windows Update, Delivery Optimization/BITS,
  macOS update scheduling, Linux apt timers and supported launcher sessions.
  They exclude security updates. Injected command runners verify planning,
  rollback and read-back without changing the host. These tests do not
  demonstrate live operating-system update deferral.
- The gaming crate is a library layer; profiles are parsed with `parse_profile` and
  measurement/selection/evidence results are data that the panel or daemon can surface.

## Reading the catalogue

Ordonnanz 0.1.0 · 22 December 2026

The desktop library includes 121 games and 79 applications and web services. **All** also
shows LAN and custom notes. Neither counts as a supported title. User-added
custom apps are saved separately. Detection
depends on the executable and the process information available to the OS.
A launcher can appear alongside a game without receiving game priority.

Use the search ID to distinguish editions. A dash means the title has no
publisher filter. The service test measures a public HTTPS host. A successful
test cannot confirm that a match server is reachable or that an older
edition still offers multiplayer.

### Icon sources

Icons are stored locally. Check the lower right of each icon in the
desktop library or the website catalogue.
A check means **Original** artwork from a publisher, project or store listing.
A pencil means **Unofficial** artwork from a community collection. Hover
over an icon or open **Title settings** to read the full label. It describes
the image source only. It does not verify the app or change traffic priority.
Custom initials have no source badge. The website prints the source below
each name. In the Markdown lists, unmarked entries use original artwork.

Of the 200 entries, 192 use original artwork and eight use community artwork.
The aria2 icon is by [selfh.st](https://github.com/selfhst/icons) under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The EA, Epic Games,
Medium and Ubisoft icons come from [Simple Icons](https://simpleicons.org/).
A Way Out and The Division 2 use the linked community catalogue entries.
These images were rasterized where needed, resized and packaged as PNG
and WebP. Linked names open the external source for the
artwork. Some entries use a publisher or site logo, a mobile listing icon
or a representative edition (such as Battlefield 2042). Civilization II
uses the franchise mark. Codex uses the publisher icon from its extension
listing. Artwork and trademarks belong to their
respective owners.

### Detection and test hosts

Entries marked **Web only** use browser detection. Other entries
have an executable matcher. This does not imply a native app for every OS.
The Group column gives the activity category for the new entries and the
publisher when listed for older launchers. Icons are bundled locally. Custom notes use initials.
Desktop uses WebP and the guide uses PNG. Source resolution varies. The app
does not fetch icons while browsing the library.

For tools such as Claude Code, OpenCode or [ZCode](https://zcode.z.ai/en/docs/install),
the socket may belong to a shared runtime, proxy or container. Core does
not infer an agent from a generic Node or Python runtime. A container
connection may appear under Docker instead of the tool inside it.
A web match on a developer website can indicate an ordinary documentation
visit. The public test host does not measure model response time or
identify the provider configured in a tool.

## Supported applications

| Application | Search ID | Group | Service test |
| --- | --- | --- | --- |
| ![](media/gaming-icons/antigravity.png) [Antigravity](https://antigravity.google/) | `antigravity` | AI & Agents | Available |
| ![](media/gaming-icons/anydesk.png) [AnyDesk](https://anydesk.com/) · Unofficial | `anydesk` | Communication | Available |
| ![](media/gaming-icons/aparat.png) [Aparat](https://www.aparat.com/) · Web only | `aparat` | Streaming | Available |
| ![](media/gaming-icons/aria2.png) [aria2](https://github.com/selfhst/icons/blob/main/png/aria2.png) · Unofficial | `aria2` | Downloads | Available |
| ![](media/gaming-icons/bnet.png) [Battle.net](https://apps.apple.com/us/app/battle-net/id1241040030) | `bnet` | — | Available |
| ![](media/gaming-icons/bluesky.png) [Bluesky](https://bsky.app/) · Web only | `bluesky` | Social | Available |
| ![](media/gaming-icons/cargo.png) [Cargo](https://doc.rust-lang.org/cargo/) | `cargo` | Development | Available |
| ![](media/gaming-icons/chatgpt.png) [ChatGPT](https://chatgpt.com/) | `chatgpt` | AI & Agents | Available |
| ![](media/gaming-icons/claude.png) [Claude](https://apps.apple.com/us/app/id6473753684) | `claude` | AI & Agents | Available |
| ![](media/gaming-icons/claude-code.png) [Claude Code](https://claude.com/) | `claude-code` | AI & Agents | Available |
| ![](media/gaming-icons/codex.png) [Codex](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt) | `codex` | AI & Agents | Available |
| ![](media/gaming-icons/cursor.png) [Cursor](https://cursor.com/) | `cursor` | AI & Agents | Available |
| ![](media/gaming-icons/deepseek.png) [DeepSeek](https://www.deepseek.com/) · Web only | `deepseek` | AI & Agents | Available |
| ![](media/gaming-icons/discord.png) [Discord](https://discord.com/) | `discord` | Communication | Available |
| ![](media/gaming-icons/disneyplus.png) [Disney+](https://www.disneyplus.com/) · Web only | `disneyplus` | Streaming | Available |
| ![](media/gaming-icons/docker.png) [Docker](https://www.docker.com/company/newsroom/media-resources/) | `docker` | Development | Available |
| ![](media/gaming-icons/dropbox.png) [Dropbox](https://apps.apple.com/us/app/id327630330) | `dropbox` | Downloads | Available |
| ![](media/gaming-icons/ea.png) [EA app](https://github.com/simple-icons/simple-icons/blob/14.15.0/icons/ea.svg) · Unofficial | `ea` | EA | Available |
| ![](media/gaming-icons/element.png) [Element](https://app.element.io/) | `element` | Communication | Available |
| ![](media/gaming-icons/epic.png) [Epic Games](https://github.com/simple-icons/simple-icons/blob/14.15.0/icons/epicgames.svg) · Unofficial | `epic` | — | Available |
| ![](media/gaming-icons/facebook.png) [Facebook](https://apps.apple.com/us/app/id284882215) | `facebook` | Social | Available |
| ![](media/gaming-icons/faceit.png) [FACEIT](https://apps.apple.com/us/app/faceit-cs2-command-centre/id1105879914) | `faceit` | — | Available |
| ![](media/gaming-icons/gemini.png) [Gemini](https://gemini.google.com/) | `gemini` | AI & Agents | Available |
| ![](media/gaming-icons/git.png) [Git](https://git-scm.com/) | `git` | Development | Available |
| ![](media/gaming-icons/github.png) [GitHub](https://github.com/) | `github` | Development | Available |
| ![](media/gaming-icons/gitlab.png) [GitLab](https://gitlab.com/) | `gitlab` | Development | Available |
| ![](media/gaming-icons/gdrive.png) [Google Drive](https://drive.google.com/) | `gdrive` | Downloads | Available |
| ![](media/gaming-icons/meet.png) [Google Meet](https://meet.google.com/) · Web only | `meet` | Communication | Available |
| ![](media/gaming-icons/grok.png) [Grok](https://grok.com/) · Web only | `grok` | AI & Agents | Available |
| ![](media/gaming-icons/instagram.png) [Instagram](https://apps.apple.com/us/app/id389801252) | `instagram` | Social | Available |
| ![](media/gaming-icons/jdownloader.png) [JDownloader](https://jdownloader.org/) | `jdownloader` | Downloads | Available |
| ![](media/gaming-icons/kick.png) [Kick](https://kick.com/) · Web only | `kick` | Streaming | Available |
| ![](media/gaming-icons/mistral.png) [Le Chat](https://mistral.ai/) · Web only | `mistral` | AI & Agents | Available |
| ![](media/gaming-icons/line.png) [LINE](https://line.me/) | `line` | Communication | Available |
| ![](media/gaming-icons/linkedin.png) [LinkedIn](https://apps.apple.com/us/app/id288429040) · Web only | `linkedin` | Social | Available |
| ![](media/gaming-icons/mastodon.png) [Mastodon](https://mastodon.social/) · Web only | `mastodon` | Social | Available |
| ![](media/gaming-icons/medium.png) [Medium](https://github.com/simple-icons/simple-icons/blob/11.15.0/icons/medium.svg) · Unofficial · Web only | `medium` | Social | Available |
| ![](media/gaming-icons/messenger.png) [Messenger](https://messenger.com/) | `messenger` | Communication | Available |
| ![](media/gaming-icons/copilot.png) [Microsoft Copilot](https://copilot.microsoft.com/) | `copilot` | AI & Agents | Available |
| ![](media/gaming-icons/teams.png) [Microsoft Teams](https://teams.microsoft.com/) | `teams` | Communication | Available |
| ![](media/gaming-icons/netflix.png) [Netflix](https://www.netflix.com/) | `netflix` | Streaming | Available |
| ![](media/gaming-icons/npm.png) [npm](https://github.com/npm) | `npm` | Development | Available |
| ![](media/gaming-icons/gfn.png) [NVIDIA / GeForce NOW](https://play.google.com/store/apps/details?id=com.nvidia.geforcenow) | `gfn` | — | Available |
| ![](media/gaming-icons/onedrive.png) [OneDrive](https://onedrive.live.com/) | `onedrive` | Downloads | Available |
| ![](media/gaming-icons/opencode.png) [OpenCode](https://opencode.ai/) | `opencode` | AI & Agents | Available |
| ![](media/gaming-icons/perplexity.png) [Perplexity](https://apps.apple.com/us/app/id1668000334) | `perplexity` | AI & Agents | Available |
| ![](media/gaming-icons/pinterest.png) [Pinterest](https://www.pinterest.com/) · Web only | `pinterest` | Social | Available |
| ![](media/gaming-icons/postman.png) [Postman](https://www.postman.com/) | `postman` | Development | Available |
| ![](media/gaming-icons/primevideo.png) [Prime Video](https://www.primevideo.com/) · Web only | `primevideo` | Streaming | Available |
| ![](media/gaming-icons/qbittorrent.png) [qBittorrent](https://www.qbittorrent.org/) | `qbittorrent` | Downloads | Available |
| ![](media/gaming-icons/quora.png) [Quora](https://www.quora.com/) · Web only | `quora` | Social | Available |
| ![](media/gaming-icons/reddit.png) [Reddit](https://www.reddit.com/) · Web only | `reddit` | Social | Available |
| ![](media/gaming-icons/riot.png) [Riot Client](https://www.riotgames.com/) | `riot` | — | Available |
| ![](media/gaming-icons/rockstar.png) [Rockstar Games](https://www.rockstargames.com/) | `rockstar` | — | Available |
| ![](media/gaming-icons/signal.png) [Signal](https://apps.apple.com/us/app/id874139669) | `signal` | Communication | Available |
| ![](media/gaming-icons/slack.png) [Slack](https://app.slack.com/) | `slack` | Communication | Available |
| ![](media/gaming-icons/snapchat.png) [Snapchat](https://web.snapchat.com/) | `snapchat` | Social | Available |
| ![](media/gaming-icons/soundcloud.png) [SoundCloud](https://soundcloud.com/) | `soundcloud` | Streaming | Available |
| ![](media/gaming-icons/spotify.png) [Spotify](https://open.spotify.com/) | `spotify` | Streaming | Available |
| ![](media/gaming-icons/steam.png) [Steam](https://store.steampowered.com/) | `steam` | — | Available |
| ![](media/gaming-icons/telegram.png) [Telegram](https://telegram.org/) | `telegram` | Communication | Available |
| ![](media/gaming-icons/threads.png) [Threads](https://apps.apple.com/us/app/id6446901002) · Web only | `threads` | Social | Available |
| ![](media/gaming-icons/tiktok.png) [TikTok](https://apps.apple.com/us/app/id835599320) | `tiktok` | Social | Available |
| ![](media/gaming-icons/transmission.png) [Transmission](https://transmissionbt.com/) | `transmission` | Downloads | Available |
| ![](media/gaming-icons/tumblr.png) [Tumblr](https://www.tumblr.com/) · Web only | `tumblr` | Social | Available |
| ![](media/gaming-icons/twitch.png) [Twitch](https://apps.apple.com/us/app/id460177396) | `twitch` | Streaming | Available |
| ![](media/gaming-icons/ubisoft.png) [Ubisoft Connect](https://github.com/simple-icons/simple-icons/blob/14.15.0/icons/ubisoft.svg) · Unofficial | `ubisoft` | Ubisoft | Available |
| ![](media/gaming-icons/viber.png) [Viber](https://apps.apple.com/us/app/id382617920) | `viber` | Communication | Available |
| ![](media/gaming-icons/vimeo.png) [Vimeo](https://vimeo.com/) · Web only | `vimeo` | Streaming | Available |
| ![](media/gaming-icons/vscode.png) [Visual Studio Code](https://code.visualstudio.com/) | `vscode` | Development | Available |
| ![](media/gaming-icons/vk.png) [VK](https://vk.com/) · Web only | `vk` | Social | Available |
| ![](media/gaming-icons/webex.png) [Webex](https://web.webex.com/) | `webex` | Communication | Available |
| ![](media/gaming-icons/wechat.png) [WeChat](https://www.wechat.com/) | `wechat` | Communication | Available |
| ![](media/gaming-icons/whatsapp.png) [WhatsApp](https://www.whatsapp.com/) | `whatsapp` | Communication | Available |
| ![](media/gaming-icons/x-social.png) [X / Twitter](https://apps.apple.com/us/app/id333903271) | `x-social` | Social | Available |
| ![](media/gaming-icons/xbox.png) [Xbox](https://www.xbox.com/) | `xbox` | — | Available |
| ![](media/gaming-icons/youtube.png) [YouTube](https://www.youtube.com/) | `youtube` | Streaming | Available |
| ![](media/gaming-icons/zcode.png) [ZCode](https://zcode.z.ai/) | `zcode` | AI & Agents | Available |
| ![](media/gaming-icons/zoom.png) [Zoom](https://apps.apple.com/us/app/id546505307) | `zoom` | Communication | Available |

## Supported games

| Game | Search ID | Group | Service test |
| --- | --- | --- | --- |
| ![](media/gaming-icons/awayout.png) [A Way Out](https://lutris.net/games/a-way-out/) · Unofficial | `awayout` | EA | Available |
| ![](media/gaming-icons/albion.png) [Albion Online](https://store.steampowered.com/app/761890/) | `albion` | — | Available |
| ![](media/gaming-icons/anno117.png) [Anno 117: Pax Romana](https://store.steampowered.com/app/3274580/) | `anno117` | Ubisoft | Available |
| ![](media/gaming-icons/anno1404.png) [Anno 1404](https://store.steampowered.com/app/1281630/) | `anno1404` | Ubisoft | Available |
| ![](media/gaming-icons/anno1503.png) [Anno 1503](https://store.steampowered.com/app/2820110/) | `anno1503` | Ubisoft | Available |
| ![](media/gaming-icons/anno1602.png) [Anno 1602](https://store.steampowered.com/app/2820130/) | `anno1602` | Ubisoft | Available |
| ![](media/gaming-icons/anno1701.png) [Anno 1701](https://store.steampowered.com/app/2820140/) | `anno1701` | Ubisoft | Available |
| ![](media/gaming-icons/anno1800.png) [Anno 1800](https://store.steampowered.com/app/916440/) | `anno1800` | Ubisoft | Available |
| ![](media/gaming-icons/anno2070.png) [Anno 2070](https://store.steampowered.com/app/48240/) | `anno2070` | Ubisoft | Available |
| ![](media/gaming-icons/anno2205.png) [Anno 2205](https://store.steampowered.com/app/375910/) | `anno2205` | Ubisoft | Available |
| ![](media/gaming-icons/apex.png) [Apex Legends](https://store.steampowered.com/app/1172470/) | `apex` | EA | Available |
| ![](media/gaming-icons/arc.png) [ARC Raiders](https://store.steampowered.com/app/1808500/) | `arc` | — | Available |
| ![](media/gaming-icons/arena.png) [Arena Breakout](https://store.steampowered.com/app/2073620/) | `arena` | — | Available |
| ![](media/gaming-icons/endfield.png) [Arknights: Endfield](https://apps.apple.com/us/app/id6752642477) | `endfield` | — | Available |
| ![](media/gaming-icons/acmirage.png) [Assassin's Creed Mirage](https://store.steampowered.com/app/3035570/) | `acmirage` | Ubisoft | Available |
| ![](media/gaming-icons/acodyssey.png) [Assassin's Creed Odyssey](https://store.steampowered.com/app/812140/) | `acodyssey` | Ubisoft | Available |
| ![](media/gaming-icons/acshadows.png) [Assassin's Creed Shadows](https://store.steampowered.com/app/3159330/) | `acshadows` | Ubisoft | Available |
| ![](media/gaming-icons/acvalhalla.png) [Assassin's Creed Valhalla](https://store.steampowered.com/app/2208920/) | `acvalhalla` | Ubisoft | Available |
| ![](media/gaming-icons/bg3.png) [Baldur's Gate 3](https://store.steampowered.com/app/1086940/) | `bg3` | — | Available |
| ![](media/gaming-icons/bf.png) [Battlefield](https://store.steampowered.com/app/1517290/) | `bf` | EA | Available |
| ![](media/gaming-icons/bl2.png) [Borderlands 2](https://store.steampowered.com/app/49520/) | `bl2` | 2K | Available |
| ![](media/gaming-icons/bl3.png) [Borderlands 3](https://store.steampowered.com/app/397540/) | `bl3` | 2K | Available |
| ![](media/gaming-icons/bl4.png) [Borderlands 4](https://store.steampowered.com/app/1285190/) | `bl4` | 2K | Available |
| ![](media/gaming-icons/cod.png) [Call of Duty](https://store.steampowered.com/app/1938090/) | `cod` | — | Available |
| ![](media/gaming-icons/civ2.png) [Civilization II](https://civilization.2k.com/) | `civ2` | 2K | Available |
| ![](media/gaming-icons/civ3.png) [Civilization III](https://store.steampowered.com/app/3910/) | `civ3` | 2K | Available |
| ![](media/gaming-icons/civ4.png) [Civilization IV](https://store.steampowered.com/app/3900/) | `civ4` | 2K | Available |
| ![](media/gaming-icons/civ4col.png) [Civilization IV: Colonization](https://store.steampowered.com/app/16810/) | `civ4col` | 2K | Available |
| ![](media/gaming-icons/civ5.png) [Civilization V](https://store.steampowered.com/app/8930/) | `civ5` | 2K | Available |
| ![](media/gaming-icons/civ6.png) [Civilization VI](https://store.steampowered.com/app/289070/) | `civ6` | 2K | Available |
| ![](media/gaming-icons/civ7.png) [Civilization VII](https://store.steampowered.com/app/1295660/) | `civ7` | 2K | Available |
| ![](media/gaming-icons/civbe.png) [Civilization: Beyond Earth](https://store.steampowered.com/app/65980/) | `civbe` | 2K | Available |
| ![](media/gaming-icons/cs2.png) [Counter-Strike 2](https://store.steampowered.com/app/730/) | `cs2` | — | Available |
| ![](media/gaming-icons/cyberpunk.png) [Cyberpunk 2077](https://store.steampowered.com/app/1091500/) | `cyberpunk` | — | Available |
| ![](media/gaming-icons/dbd.png) [Dead by Daylight](https://store.steampowered.com/app/381210/) | `dbd` | — | Available |
| ![](media/gaming-icons/delta.png) [Delta Force](https://store.steampowered.com/app/2507950/) | `delta` | — | Available |
| ![](media/gaming-icons/destiny2.png) [Destiny 2](https://store.steampowered.com/app/1085660/) | `destiny2` | — | Available |
| ![](media/gaming-icons/dota2.png) [Dota 2](https://store.steampowered.com/app/570/) | `dota2` | — | Available |
| ![](media/gaming-icons/fc.png) [EA Sports FC](https://store.steampowered.com/app/3405690/) | `fc` | EA | Available |
| ![](media/gaming-icons/eawrc.png) [EA Sports WRC](https://store.steampowered.com/app/1849250/) | `eawrc` | EA | Available |
| ![](media/gaming-icons/eldenring.png) [Elden Ring](https://store.steampowered.com/app/1245620/) | `eldenring` | — | Available |
| ![](media/gaming-icons/f124.png) [F1 24](https://store.steampowered.com/app/2488620/) | `f124` | EA | Available |
| ![](media/gaming-icons/f125.png) [F1 25](https://store.steampowered.com/app/3059520/) | `f125` | EA | Available |
| ![](media/gaming-icons/farcry5.png) [Far Cry 5](https://store.steampowered.com/app/552520/) | `farcry5` | Ubisoft | Available |
| ![](media/gaming-icons/farcry6.png) [Far Cry 6](https://store.steampowered.com/app/2369390/) | `farcry6` | Ubisoft | Available |
| ![](media/gaming-icons/forhonor.png) [For Honor](https://store.steampowered.com/app/304390/) | `forhonor` | Ubisoft | Available |
| ![](media/gaming-icons/fortnite.png) [Fortnite](https://apps.apple.com/us/app/fortnite/id6483539426) | `fortnite` | — | Available |
| ![](media/gaming-icons/genshin.png) [Genshin Impact](https://apps.apple.com/us/app/id1517783697) | `genshin` | HoYoverse | Available |
| ![](media/gaming-icons/grb.png) [Ghost Recon Breakpoint](https://store.steampowered.com/app/2231380/) | `grb` | Ubisoft | Available |
| ![](media/gaming-icons/grw.png) [Ghost Recon Wildlands](https://store.steampowered.com/app/460930/) | `grw` | Ubisoft | Available |
| ![](media/gaming-icons/gta.png) [Grand Theft Auto V](https://store.steampowered.com/app/3240220/) | `gta` | — | Available |
| ![](media/gaming-icons/helldivers2.png) [Helldivers 2](https://store.steampowered.com/app/553850/) | `helldivers2` | — | Available |
| ![](media/gaming-icons/hi3.png) [Honkai Impact 3rd](https://apps.apple.com/us/app/id1336342304) | `hi3` | HoYoverse | Available |
| ![](media/gaming-icons/hsr.png) [Honkai: Star Rail](https://apps.apple.com/us/app/id1599719154) | `hsr` | HoYoverse | Available |
| ![](media/gaming-icons/hunt.png) [Hunt: Showdown 1896](https://store.steampowered.com/app/594650/) | `hunt` | — | Available |
| ![](media/gaming-icons/nikki.png) [Infinity Nikki](https://apps.apple.com/us/app/id6502622570) | `nikki` | — | Available |
| ![](media/gaming-icons/ittakestwo.png) [It Takes Two](https://store.steampowered.com/app/1426210/) | `ittakestwo` | EA | Available |
| ![](media/gaming-icons/lol.png) [League of Legends](https://www.leagueoflegends.com/) | `lol` | — | Available |
| ![](media/gaming-icons/madden26.png) [Madden NFL 26](https://store.steampowered.com/app/3230400/) | `madden26` | EA | Available |
| ![](media/gaming-icons/mafiade.png) [Mafia: Definitive Edition](https://store.steampowered.com/app/1030840/) | `mafiade` | 2K | Available |
| ![](media/gaming-icons/mafiaold.png) [Mafia: The Old Country](https://store.steampowered.com/app/1941540/) | `mafiaold` | 2K | Available |
| ![](media/gaming-icons/marvel.png) [Marvel Rivals](https://store.steampowered.com/app/2767030/) | `marvel` | — | Available |
| ![](media/gaming-icons/minecraft.png) [Minecraft](https://apps.apple.com/us/app/minecraft-play-with-friends/id479516143) | `minecraft` | — | Available |
| ![](media/gaming-icons/mk1.png) [Mortal Kombat 1](https://store.steampowered.com/app/1971870/) | `mk1` | — | Available |
| ![](media/gaming-icons/mk11.png) [Mortal Kombat 11](https://store.steampowered.com/app/976310/) | `mk11` | — | Available |
| ![](media/gaming-icons/mkak.png) [Mortal Kombat Arcade Kollection](https://steamcommunity.com/app/205350) | `mkak` | — | Available |
| ![](media/gaming-icons/mk9.png) [Mortal Kombat Komplete Edition](https://store.steampowered.com/app/237110/) | `mk9` | — | Available |
| ![](media/gaming-icons/mklegacy.png) [Mortal Kombat Legacy Kollection](https://store.steampowered.com/app/3454980/) | `mklegacy` | — | Available |
| ![](media/gaming-icons/mkx.png) [Mortal Kombat X / XL](https://store.steampowered.com/app/307780/) | `mkx` | — | Available |
| ![](media/gaming-icons/nba2k24.png) [NBA 2K24](https://store.steampowered.com/app/2338770/) | `nba2k24` | 2K | Available |
| ![](media/gaming-icons/nba2k25.png) [NBA 2K25](https://store.steampowered.com/app/2878980/) | `nba2k25` | 2K | Available |
| ![](media/gaming-icons/nba2k26.png) [NBA 2K26](https://store.steampowered.com/app/3472040/) | `nba2k26` | 2K | Available |
| ![](media/gaming-icons/nba2k27.png) [NBA 2K27](https://store.steampowered.com/app/4356430/) | `nba2k27` | 2K | Available |
| ![](media/gaming-icons/nfsheat.png) [Need for Speed Heat](https://store.steampowered.com/app/1222680/) | `nfsheat` | EA | Available |
| ![](media/gaming-icons/nfsunbound.png) [Need for Speed Unbound](https://store.steampowered.com/app/1846380/) | `nfsunbound` | EA | Available |
| ![](media/gaming-icons/ow2.png) [Overwatch 2](https://store.steampowered.com/app/2357570/) | `ow2` | — | Available |
| ![](media/gaming-icons/palworld.png) [Palworld](https://store.steampowered.com/app/1623730/) | `palworld` | — | Available |
| ![](media/gaming-icons/poe2.png) [Path of Exile 2](https://store.steampowered.com/app/2694490/) | `poe2` | — | Available |
| ![](media/gaming-icons/pga2k25.png) [PGA TOUR 2K25](https://store.steampowered.com/app/2385530/) | `pga2k25` | 2K | Available |
| ![](media/gaming-icons/phasmophobia.png) [Phasmophobia](https://store.steampowered.com/app/739630/) | `phasmophobia` | — | Available |
| ![](media/gaming-icons/pubg.png) [PUBG](https://store.steampowered.com/app/578080/) | `pubg` | — | Available |
| ![](media/gaming-icons/pgr.png) [Punishing: Gray Raven](https://apps.apple.com/us/app/id1571685286) | `pgr` | Kuro Games | Available |
| ![](media/gaming-icons/repo.png) [R.E.P.O.](https://store.steampowered.com/app/3241660/) | `repo` | — | Available |
| ![](media/gaming-icons/r6extraction.png) [Rainbow Six Extraction](https://store.steampowered.com/app/2379390/) | `r6extraction` | Ubisoft | Available |
| ![](media/gaming-icons/siege.png) [Rainbow Six Siege](https://store.steampowered.com/app/359550/) | `siege` | Ubisoft | Available |
| ![](media/gaming-icons/rdr2.png) [Red Dead Redemption 2](https://store.steampowered.com/app/1174180/) | `rdr2` | — | Available |
| ![](media/gaming-icons/roblox.png) [Roblox](https://www.roblox.com/) | `roblox` | — | Available |
| ![](media/gaming-icons/rocket.png) [Rocket League](https://store.steampowered.com/app/252950/) | `rocket` | — | Available |
| ![](media/gaming-icons/rust.png) [Rust](https://store.steampowered.com/app/252490/) | `rust` | — | Available |
| ![](media/gaming-icons/skate.png) [skate.](https://store.steampowered.com/app/3354750/) | `skate` | EA | Available |
| ![](media/gaming-icons/skullbones.png) [Skull and Bones](https://store.steampowered.com/app/2853730/) | `skullbones` | Ubisoft | Available |
| ![](media/gaming-icons/splitfiction.png) [Split Fiction](https://store.steampowered.com/app/2001120/) | `splitfiction` | EA | Available |
| ![](media/gaming-icons/battlefront2.png) [Star Wars Battlefront II](https://store.steampowered.com/app/1237950/) | `battlefront2` | EA | Available |
| ![](media/gaming-icons/tekken7.png) [TEKKEN 7](https://store.steampowered.com/app/389730/) | `tekken7` | — | Available |
| ![](media/gaming-icons/tekken8.png) [TEKKEN 8](https://store.steampowered.com/app/1778820/) | `tekken8` | — | Available |
| ![](media/gaming-icons/crew2.png) [The Crew 2](https://store.steampowered.com/app/646910/) | `crew2` | Ubisoft | Available |
| ![](media/gaming-icons/motorfest.png) [The Crew Motorfest](https://store.steampowered.com/app/2698940/) | `motorfest` | Ubisoft | Available |
| ![](media/gaming-icons/division.png) [The Division](https://store.steampowered.com/app/365590/) | `division` | Ubisoft | Available |
| ![](media/gaming-icons/division2.png) [The Division 2](https://lutris.net/games/tom-clancys-the-division-2/) · Unofficial | `division2` | Ubisoft | Available |
| ![](media/gaming-icons/finals.png) [THE FINALS](https://store.steampowered.com/app/2073850/) | `finals` | — | Available |
| ![](media/gaming-icons/sims4.png) [The Sims 4](https://store.steampowered.com/app/1222670/) | `sims4` | EA | Available |
| ![](media/gaming-icons/witcher3.png) [The Witcher 3: Wild Hunt](https://store.steampowered.com/app/292030/) | `witcher3` | — | Available |
| ![](media/gaming-icons/wonderlands.png) [Tiny Tina's Wonderlands](https://store.steampowered.com/app/1286680/) | `wonderlands` | 2K | Available |
| ![](media/gaming-icons/titanfall2.png) [Titanfall 2](https://store.steampowered.com/app/1237970/) | `titanfall2` | EA | Available |
| ![](media/gaming-icons/topspin2k25.png) [TopSpin 2K25](https://store.steampowered.com/app/1785650/) | `topspin2k25` | 2K | Available |
| ![](media/gaming-icons/tof.png) [Tower of Fantasy](https://apps.apple.com/us/app/id1601586278) | `tof` | — | Available |
| ![](media/gaming-icons/trackmania.png) [Trackmania](https://store.steampowered.com/app/2225070/) | `trackmania` | Ubisoft | Available |
| ![](media/gaming-icons/valorant.png) [Valorant](https://playvalorant.com/) | `valorant` | — | Available |
| ![](media/gaming-icons/war.png) [War Thunder](https://store.steampowered.com/app/236390/) | `war` | — | Available |
| ![](media/gaming-icons/warframe.png) [Warframe](https://store.steampowered.com/app/230410/) | `warframe` | — | Available |
| ![](media/gaming-icons/watchdogs2.png) [Watch Dogs 2](https://store.steampowered.com/app/447040/) | `watchdogs2` | Ubisoft | Available |
| ![](media/gaming-icons/wdlegion.png) [Watch Dogs: Legion](https://store.steampowered.com/app/2239550/) | `wdlegion` | Ubisoft | Available |
| ![](media/gaming-icons/winds.png) [Where Winds Meet](https://store.steampowered.com/app/3564740/) | `winds` | — | Available |
| ![](media/gaming-icons/wow.png) [World of Warcraft](https://worldofwarcraft.blizzard.com/) | `wow` | — | Available |
| ![](media/gaming-icons/waves.png) [Wuthering Waves](https://store.steampowered.com/app/3513350/) | `waves` | Kuro Games | Available |
| ![](media/gaming-icons/wwe2k24.png) [WWE 2K24](https://store.steampowered.com/app/2315690/) | `wwe2k24` | 2K | Available |
| ![](media/gaming-icons/wwe2k25.png) [WWE 2K25](https://store.steampowered.com/app/2878960/) | `wwe2k25` | 2K | Available |
| ![](media/gaming-icons/wwe2k26.png) [WWE 2K26](https://store.steampowered.com/app/3717070/) | `wwe2k26` | 2K | Available |
| ![](media/gaming-icons/xcom2.png) [XCOM 2](https://store.steampowered.com/app/268500/) | `xcom2` | 2K | Available |
| ![](media/gaming-icons/xcom.png) [XCOM: Enemy Unknown / Enemy Within](https://store.steampowered.com/app/200510/) | `xcom` | 2K | Available |
| ![](media/gaming-icons/zzz.png) [Zenless Zone Zero](https://apps.apple.com/us/app/id1606356401) | `zzz` | HoYoverse | Available |
