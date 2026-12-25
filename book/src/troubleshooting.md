# Troubleshoot a connection

Find the first step that failed. Keep a copy of your last working settings and change one thing at a time. If traffic takes an unexpected direct path, pause sensitive activity while you investigate.

## Where did it stop?

{{#include media/diagnostics.html}}

| Symptom | Check first | Continue with |
| --- | --- | --- |
| Import failed or the profile cannot be selected | **Profiles → Edit profile → Check** | [Profile checks](#profile-checks) |
| A mode is missing or startup fails | **Permissions** and **Connection** | [Startup checks](#startup-checks) |
| macOS TUN spends a long time installing routes and DNS | **Logs & events → Core & app** | [Diagnose a slow macOS TUN connection](#diagnose-a-slow-macos-tun-connection) |
| A game is missing or has no live connections | Start the game and clear Optimizer filters | [Desktop game detection](gaming.md#desktop-game-detection) |
| A closed app still appears in Optimizer | Check **Source → Web** for browser requests or a GeoIP estimate | [Browser detection lists](gaming.md#browser-detection-lists) |
| An icon has a pencil or says Unofficial | Check the artwork source in **Title settings** | [Icon sources](gaming.md#icon-sources) |
| Active, but one app fails | **Connections** during a new request | [Traffic checks](#traffic-checks) |
| The VPN works, but **Test URL** fails | **Profiles → Details** for the selected path and failure stage | [Profile test fails while connected](#profile-test-fails-while-connected) |
| Video stalls at startup or after seeking in TUN mode | TCP or UDP in **Connections** | [Video playback in TUN mode](#video-playback-in-tun-mode) |
| URL / Ping passes, but a TCP or UDP transfer check reports **Unknown** | The stage named in the test result | [Transfer test timeouts](#transfer-test-timeouts) |
| A name fails or the wrong route wins | **Routing Core → DNS** and **Network Testing → Route trace** | [Names and routes](#names-and-routes) |
| Windows TUN is connected, but the browser reports `ERR_NAME_NOT_RESOLVED` | Compare Windows DNS with the local resolver over TCP | [Windows TUN name checks](#windows-tun-shows-connected-but-names-fail) |
| The desktop stays on **Connecting** or **Disconnecting** | **Connection → Emergency recovery** | [Recover a stalled connection](#recover-a-stalled-connection) |
| Apps fail after disconnecting | Manual and operating system proxy settings | [Recovery](#recovery) |
| API health succeeds but a client cannot connect | Listener startup, account state and endpoint | [Server checks](operator-checklist.md) |

## Profile checks

Read the first error and its location. A pointer such as `/outbounds/0/server` means the
`server` field of the first outbound. Arrays count from zero. Fix that item in a copy,
then recheck before working through later errors.

- **ORD1002** means an object contains the same key twice. Keep the intended value once.
- **ORD2007** means a value has the wrong type or is outside an allowed set. A numeric port should have no quotation marks.
- **ORD3102** means a tag is reused. Rename the duplicate and check every rule that refers to it.

A warning during import can describe a setting that was left out. Compare the result
with the source before saving. See [Diagnostics](diagnostics.md) for other codes.

## Startup checks

{{#include media/permissions.html}}

If the app cannot contact its background service, check **Core** before changing any
profile. The daemon runs the connection. A helper performs operations that require
extra operating system permissions. A working daemon alone cannot supply missing
helper access.

For a failed tunnel probe, read the first failed or inconclusive check in **Logs & events**.
Check whether the network changed, the account expired or the server is unavailable.
Retry once after correcting the cause. Keep verification enabled. A successful
proxy-only test does not establish device-wide protection.

On Windows TUN, `LI-13` checks that the tunnel returns the contents of a
1400-byte test message. Ordonnanz retries a transient TCP error once within
the probe timeout. If the check remains inconclusive, startup stops and
**Logs & events → Core & app** records separate `probe DNS`, `probe STUN` and
`probe TCP echo` results, with the failed reasons repeated in the startup
error line (`LI-4 DNS`, `LI-11 STUN`, `LI-13 TCP echo`). When
`LI-4`, `LI-11` and `LI-13` are inconclusive together, the selected profile's
outbound is not carrying any probe traffic; check the profile's server
reachability and competing VPN software before changing probe settings.

On Windows, another VPN client's TUN adapter with a default route (such as a
`Wintun`, `TAP`, WireGuard or `neko-tun` adapter) can compete with the tunnel.
Ordonnanz prefers a physical hardware adapter for server permits and endpoint
DNS, falls back per address family to non-virtual adapters when no hardware
route matches, and reports a `tunnel-interface` conflict in the network map while
it is disconnected. Before helper setup, **Core & app** also lists active tunnel
adapters with a `network adapter:` line, reports any competing default route as
`network conflict:`, and warns when a system proxy is enabled. Once the local
resolver starts, Core & app logs `local DNS resolver bound on 127.0.0.1:53`
(Windows TUN) so DNS capture readiness is visible. If probes fail while another
VPN is active, close that VPN's TUN mode or clear its stale system proxy
settings, then reconnect.

### Diagnose a slow macOS TUN connection

Open **Logs & events → Core & app** and search for `connection startup`.
Use the entries from the affected attempt. Each line shows the time spent
in a step and the name of the next step.

| Log step | What it measures |
| --- | --- |
| `server` | Preparing the VPN server addresses, including hostname lookup when needed |
| `routes` | Setting up the tunnel interface, routes, firewall rules and DNS capture |
| `readiness` | Checking the VPN server after the helper setup |

If `routes` takes the most time, collect those timing lines and the exact
desktop build from **Diagnostics → About ordonnanz**. For a comparison across
Macs, use the same build, profile and network. A slow `routes` step occurs
before the server check, so increasing **TUN DNS timeout** does not speed it up.

## Traffic checks

{{#include media/flows.html}}

Create a fresh request from the affected app and note the time. Compare that request
with a working one in **Connections**.

- **Neither appears.** Verify the selected profile and mode. For a manual proxy compare
  both host and port with the listener shown by the app.
- **Only one appears.** Check whether the other app follows system proxy settings or
  uses a different transport. Compare TCP and UDP separately.
- **A flow appears but fails.** Check its decision and transferred bytes. For a rejected
  flow inspect policy. For a proxied flow check server availability and account limits.
  A successful TCP check does not prove that UDP works.

## Slow first request or repeated TLS setup

Connect a desktop TUN and open **System → Optimizer**. Choose one supported
title and run **Test latency** twice within 20 seconds, keeping the same
profile and network. Check the connection label before comparing totals.

| What you see | How to interpret it |
| --- | --- |
| **New HTTPS connection** | The test opened a connection. Add **VPN setup**, **TLS** and **Response** to check the total. For 859 ms total and 208 ms setup, the remaining 651 ms includes both TLS and response time. |
| **Reused HTTPS connection** | **Reused** means the existing TLS connection still protects the request. The response time still includes a fresh request to the service. |
| Two new connections | Check for 20 seconds of inactivity or 30 seconds since setup. The server may have closed the socket, the exit may have changed, or another test may have used the last cached slot. Repeat once on the same network. |
| Fast repeat test but slow gameplay | Check the live game endpoint and in-game packet loss. A service can use a different host or transport from a match. |
| One service fails while downloads work | Review each address under [Service routes](desktop.md#service-routes). A denied header request or timeout alone cannot establish filtering. Direct tests expose your public IP to the host. |

The label describes the HTTPS test socket. [Ordinary VPN reuse](desktop.md#reusing-tunnel-connections)
works independently between the client and the VPN server. A browser can
still need a new TLS handshake with a website.

## Profile test fails while connected

Select the active profile in **Profiles**, open **Test profile**, choose
**Use current VPN**, and test a public HTTP or HTTPS address you can open in
your browser. Open **Details** for the test result and confirm it shows
**Current VPN**. This checks traffic through the active profile. If you select
another profile, the current VPN first has to reach that profile's server.

| What the result says | What to check |
| --- | --- |
| Timed out while opening a stream through the current VPN | Compare the same URL with the active profile still connected. If another profile was selected for the test, check whether the active VPN can reach that profile's server. |
| Could not reach the profile server over direct internet | The test could not open the separate connection from the physical network. The active VPN can still be connected. Check whether the profile server is reachable from that network. |
| TLS handshake with the profile server failed | Check the profile's server name and TLS settings. This message concerns the connection to the profile server. |
| Establishing HTTPS to the test site, or waiting for HTTP response headers | Check the test URL and try the same address again. This stage concerns the destination website. |

Use **Use direct internet** when you specifically want to check reachability
from the physical network. The option is unavailable in macOS Native VPN and
when the kill switch blocks direct traffic. The test stops if the active
connection changes.

## Video playback in TUN mode

Play a video, jump forward and watch **Connections** as playback resumes.
Check which flows receive data during the pause. A player can reuse an open
connection, so a seek may produce no new row. For HTTPS video the tunnel
cannot see the media type or the requested playback position. It estimates
urgency from traffic patterns and available DNS hints.

If playback differs between devices, compare the same quality and connection
mode. A player may reuse an existing TCP or UDP connection after you change
networks. Reconnect the tunnel and open a fresh stream for comparison.
Shared addresses and cached or encrypted DNS can leave a flow without a
reliable name. See [TUN reply priority](desktop.md#tun-reply-priority) for
the DNS sources on each platform.

1. Start with **Network jitter management** set to **Adaptive** and the
   **Shared TCP streaming buffer** at **4 MiB**. Find both under
   **Core → Connection limits → Advanced tunnel settings**.
2. Repeat the same jump at the same video quality with other downloads paused.
   If playback improves, resume the downloads and use the table below to
   choose one change. Select **Save**, reconnect and repeat the test.

| What you see | What to try |
| --- | --- |
| Several TCP downloads compete and playback pauses briefly | Try **8 MiB**. Busy connections can borrow more space from the shared pool during bursts. Return to **4 MiB** if the pause stays the same. |
| Playback stalls after changing traffic priorities | Put **Playback** first in [Tunnel traffic priority](desktop.md#tunnel-traffic-priority). Try **Strong** and repeat the same jump with other transfers running. |
| UDP carries the video, as with HTTP/3 | Keep **Adaptive** for reply priority. The TCP buffer has no effect on UDP. Check UDP transfer results for the active profile. |
| Memory use matters more than absorbing bursts | Try **1 MiB**. **Off** disables extra TCP queue space while keeping the base queues and reply priority. |
| Playback stalls even with other downloads paused | Lower the video quality for one test. If that helps, compare sustained transfer speed with the playback rate. Extra queue space cannot supply missing bandwidth. |

The tunnel forwards ready bytes immediately. Its queues cannot replay an earlier
part of the video. Seeking back may require another download if the player
has discarded that part. See [how TUN prioritizes replies](desktop.md#tun-reply-priority).

## Transfer test timeouts

`Network test timed out` means a test stopped before it could finish. A
successful **URL / Ping** checks the selected URL. TCP transfer tests use
separate HTTPS endpoints, and UDP tests use a datagram endpoint. Each can
return a different result.

Open the result details in **Network → Network Testing → Connection tests** and
read the stage shown in the message.

| Stage in the result | What to check |
| --- | --- |
| Opening the profile connection or UDP association | Check that the selected profile is reachable. For UDP, check the profile's forwarding mode and the server's UDP support. |
| Establishing HTTPS to the speed test site | Retry the TCP test and check whether the active profile can reach the test endpoint over HTTPS. |
| Waiting for HTTP response headers or receiving the download body | The test passed the connection step. Rerun the affected TCP check on its own. |
| Waiting for a matching UDP reply | One valid reply is enough to pass. If no reply arrives, check the server's UDP support and try a working UDP echo endpoint if you have one. |

Use the [short transfer checks](desktop.md#connection-tests) to confirm sample
traffic. Their rates describe the brief exchange.

## Names and routes

{{#include media/dns.html}}

1. In **Routing Core → DNS**, query the affected name through the active policy. Check A for IPv4
   and AAAA for IPv6. An empty AAAA result can be normal for an IPv4-only service.
2. In **Network Testing → Route trace**, use the same name, port and transport. Compare with the
   result for the returned IP. Some rules need a hostname and others need an address.
3. Compare both predictions with a fresh live flow. A cached answer, another active
   profile or a missing rule set can explain differences. Record the original result
   before flushing a cache.

For a reproducible example outside the running session, use the [route lab](route-lab.md).
For DNS policy and rule-set files see [Routing and DNS](routing-and-dns.md).

### Windows TUN shows connected but names fail

Test a name allowed by your routing policy while TUN is connected. In PowerShell,
compare a normal Windows DNS request with a TCP request to Ordonnanz's local
resolver. Replace `example.com` with the affected name if needed.

```powershell
Resolve-DnsName example.com -Type A -DnsOnly
Resolve-DnsName example.com -Type A -DnsOnly -Server 127.0.0.1 -TcpOnly
```

If only the TCP request succeeds, the local resolver can answer over TCP.
Record both results for support so they can check whether Windows DNS is
reaching the local UDP listener. If both fail, check **Routing Core → DNS** for
the selected upstream and whether your policy allows the name.

Keep **Strict Route** enabled if you use it. After updating the app and
restarting its core, reconnect and repeat the normal Windows DNS request and
the browser request.

## Recovery

### Recover a stalled connection

For macOS desktop TUN, **Disconnecting** can remain visible while the core
retries a temporary cleanup failure. If the helper exited, its next start
restores the DNS server addresses saved before capture. Wait for **Ready to
connect** or use **Emergency recovery** if the operation remains stalled.

On Windows, macOS and Linux, Auto Recovery is on by default in **Settings → Window and
tray**. After a failed connect attempt it diagnoses the problem, applies safe local
repairs through the helper and retries once within bounded attempts. When an app or service
holds the DNS port 53 on Windows or macOS, a confirmation dialog names the owner and PID,
explains the impact of closing it (including whether network discovery services such as
SSDP Discovery, Function Discovery, UPnP or ICS on Windows, or Bonjour on macOS, are
affected and which Microsoft service is involved), and continues the connection only after
you confirm. A stopped Windows or launchd service is restored after disconnect; a closed
application is not reopened automatically, and OS-protected services and approval steps stay
manual. Linux uses an nftables DNS redirect without binding port 53, and its stale helper,
firewall, resolver and proxy state is reconciled automatically. **Diagnostics → Auto
Recovery** shows the latest report, pending confirmations and read-only **Run diagnosis**
findings. Unsigned builds remain normal for TUN/proxy/Optimizer modes; native macOS VPN
setup needs the existing user-local signing flow. The host starts or reattaches its managed
core when the daemon endpoint is unavailable, and also restarts a managed core whose
startup stays in a stage longer than its grace period and reconnects the same profile, up
to two times in ten minutes. If the connection still does not start, use **Emergency
recovery**, which cleans up, reconnects the same profile or Optimizer mode, and opens any
required confirmation dialog.

1. On the **Connection** screen, choose **Emergency recovery**. It is available
   during **Disconnecting** on Windows, macOS and Linux desktops.
2. Wait while the button shows **Recovering…** and the recovery dialog shows the current
   status and what Ordonnanz is doing. The app cancels automatic reconnection for the
   current attempt, asks the core to stop the session and restarts the core if needed
   when the current app session started it. In Advanced mode the dialog also shows the
   detailed recovery log; Basic mode shows the plain-language status.
3. The app then reconnects the same profile (or Optimizer mode). If an app or service
   still holds the DNS port, the required confirmation appears inside the same recovery
   dialog; confirm only when you accept the stated impact. If recovery succeeds or you
   cancel the confirmation, the dialog closes automatically and a message confirms that
   the recovery logs were recorded in **Logs & events**.
4. If you see **Ready to connect**, check that network access and system proxy
   settings work as expected before reconnecting.

On Windows, **Emergency recovery** also asks the helper to reconcile product-owned
WFP guard filters, firewall rules and outbound defaults, `ordnzt*` routes and
adapters, and NRPT DNS rules even when the recovery journal is missing. This includes
strict-route port 53/853 filters. It resets adapter DNS that points to `127.0.0.1`
and flushes the DNS cache. It does not remove another VPN client's adapters, routes
or DNS settings. A disconnect whose helper cleanup cannot remove these filters stays
pending/error instead of reporting idle, so retrying Emergency recovery finishes the
cleanup.

On Linux, **Emergency recovery** runs the helper's owned-state reconciliation, removes
stale product-owned nftables tables, route table 4242, policy rules and resolver or
system-proxy snapshots, restores services stopped for Auto Recovery after disconnect,
and flushes the DNS cache. The helper also clears stale session
artifacts on startup and reports nftables or route cleanup failures instead of marking
the session idle. On macOS, it runs the helper reconciliation, clears a stale
`ordonnanz` PF anchor and matching loopback proxy settings, restores DNS capture and any
stopped launchd service, and flushes the DNS cache. Strict route itself remains
Windows-only; Linux and macOS use their always-on fail-closed guard rules.

If recovery reports a busy operation, check for an operating system permission
prompt, then try again. If it reports that a separately managed core or helper
service is unavailable, check the service and its permissions. Restart it if
needed, or ask your administrator on a managed device, then retry **Emergency
recovery**. See [Cancel or recover a connection](desktop.md#cancel-or-recover-a-connection)
for platform cleanup details.

### Restore access after disconnecting

Disconnect using the app. Restore the previous manual proxy setting in each app
that you changed. Compare the system proxy and resolver with the settings you
recorded before connecting. On a managed device ask the administrator before
changing policy. Avoid deleting routes, clearing firewall rules or resetting a
database to troubleshoot one request.

## What to include in a support report

{{#include media/logs.html}}

Record the version, OS, mode, approximate time, last successful step, expected and
observed decision, short error code and whether disconnect restored connectivity.
Replace real destinations with examples. Review every line before sharing.
Keep profile files, QR codes, subscription URLs, tokens, account identifiers, raw
packet captures and database backups private.
