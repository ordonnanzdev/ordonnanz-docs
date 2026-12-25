# Routing and DNS

Routing is one compiled matcher shared by the client, the server and the checker. Two
implementations would make "where does this packet go" and "where does the checker think it
goes" disagree exactly when a leak is being debugged.

## Precedence

1. A sniffed domain decides before IP rules.
2. IP rules apply only after the name stage misses, unless `ip_on_demand` is set.
3. DNS rules are evaluated in file order with `final` as the fallback.
4. The routing rules are first match over indexed fields: domain trie, CIDR radix tree,
   Aho-Corasick for keywords.

## Outbound groups

A group gives a route several possible outbound connections. Define groups under
`route.balancers`, list the outbound tags in `members`, and choose a strategy such as
`round_robin` to take turns among them. Use `balancer` on a rule or `final_balancer`
for unmatched traffic. An optional `fallback` names a backup outbound.

In **Profiles → Edit profile → Normal** or **Routing Core → Visual editor**, open
**Outbound groups** and choose **Add outbound group**.

1. Give the group a unique name. Under **How to choose members**, select
   **Choose outbounds** and check the VLESS outbounds you want. **Match tag prefixes**
   includes every outbound whose tag starts with one of your comma-separated prefixes.
2. Select a strategy. **Round robin** takes turns in the order you check members.
   **Random** picks an eligible member for each new connection. **Lowest latency**
   prefers the fastest recent response, and **Most stable** uses probe results to
   rank members by stability.
3. Optionally select a **Backup outbound**. The backup handles a connection when
   no member is eligible. If no backup is configured, that connection fails.
4. Choose **Save group** to update the draft. Select the group in a routing rule
   or choose **Use for unmatched traffic**. To use it on the next connection,
   save the profile.

For **Lowest latency** or **Most stable**, enable **Health checks** in the group
dialog and enter an HTTP or HTTPS URL without credentials that the members should
be able to reach. At least one member of the group must be monitored. The editor
shows which outbound tags match the probe prefixes. Changes to health checks
apply to all groups in the profile.

| Probe mode | Settings under **Advanced probe settings** |
| --- | --- |
| **Periodic reachability** | Set the time between checks (default `10s`) and the outbound prefixes. Enable **Check several outbounds at once** to probe in parallel. |
| **Rolling latency and failures** | Set the time between checks (default `1m`), timeout (default `5s`), and samples to keep per outbound (1–1024, default 10). Use **HEAD** by default or choose **GET** if your endpoint requires it. |

For **Most stable**, open **Ranking limits and costs** to tune the selection pool.
The preferred member count sets its size. Use `0` for automatic sizing. Set a
maximum round-trip time to exclude slow members, or leave it blank for no limit.
A failure fraction of `0.2` accepts up to 20% failed checks. Use `0` to turn off
that filter. Stability thresholds accept comma-separated durations such as
`50ms, 150ms`. Optional cost rules accept a JSON array, for example
`[{"match":"metered","value":2}]`. Higher cost values penalize matching outbounds.

In **Profiles → Edit profile → Normal**, select **Build a group from saved profiles** to
copy the outbound settings from two or more saved profiles into a round-robin group.
You can change the members or strategy before saving the draft. The source profiles
remain available to connect individually.

Switch to **Advanced JSON** to edit the same draft as JSONC. Group settings are under
`route.balancers`, and health checks are under `route.observatory`. Switch back to
**Normal** in Profiles or **Visual editor** in Routing Core after fixing any JSONC
syntax errors. Visual edits preserve comments and fields outside the changed values.
If an edit would remove or move a comment, the editor keeps the draft intact and
asks you to edit that section in **Advanced JSON**.

Use **Local proxy**, **System proxy**, or TUN mode on macOS and Linux to connect with a
group. Each new connection gets one member. Choose `least_ping` to prefer the member
with the lowest recent response time, or `least_load` to prefer stable members using a
recent sample window. Both need
`route.observatory` with `subject_selector` prefixes and an explicit HTTP or HTTPS probe
URL. Background mode uses `probe_url`, and burst mode uses `probe.destination` and supports
up to 1024 samples per member. Probes connect through the named outbound and stop when the
session stops or the policy is replaced. Leave `probe.connectivity` empty. Until the
first successful result, the group can use its explicit fallback.
If there is no eligible member or fallback, the connection returns an error.
Open **Routing System → Balancer health** to see each group's members, probe results,
latency and configured backup for the active profile. The latest decision shows which
member or backup a new connection was sent to, or whether the group had no eligible
outbound. Use probe results to check reachability.

`random` and `round_robin` work without probes in macOS and Linux TUN modes too.
Clear any active route overlay before using groups. Actual flow traces include the
group and selected path. **Network Testing → Route trace** reports the matched group
and shows its last recorded choice when available. Running a trace leaves the group's
rotation in place.
URL, latency and ping tests use the route for the test destination. Use
**Routing Core → DNS** to test routed DNS. A remote resolver without a named detour follows the route
for the queried name. When the group has no eligible member, check its health or set a
backup before retrying.

Add multiple VLESS outbounds with distinct tags and set `outbound` on each rule to
choose a path for that destination. Local proxy, system proxy and the macOS and Linux
TUN drivers support named paths. Reconnect after changing the addresses of TUN
outbounds so the helper can prepare the complete endpoint set.

Run `ordonnanz check PROFILE.ordn` to check the group and its probe settings. Use
`ordonnanz explain PROFILE.ordn --domain example.test` to see which group would
handle that destination. The explanation lists the group's members and reports health as
unknown because it uses the profile alone. Add `--inbound TAG` to evaluate an inbound filter.

## Bypass and full tunnel

Two templates ship with the checker: a bypass profile that sends `geosite:ir` and `geoip:ir`
direct and everything else through the exit, and a full tunnel profile that captures both
address families. Both are fixtures, so a template that stops validating fails CI.

The bypass profile is audited as a numbered, generated rule list
(`ordonnanz_config::audited_bypass_rules`, `render_bypass_audit`): private and link-local
CIDRs go direct, Iranian domains go direct by a domain rule, Iranian addresses go direct by a
separate address rule (never ANDed, so a domestic site behind a foreign CDN edge still stays
direct), ads/trackers are rejected, and the final outbound is the proxy. Each set-backed rule
carries provenance (upstream, source URL, licence and what the policy label means); the
`.ir` DNS suffix resolves through the local slot. `tests/fixtures/rulesets/bypass-probes.json`
exercises banks, maps, a CDN-hosted national site, a foreign site, an ad tracker, an Iranian
address, a private address and a foreign address through the real `explain` CLI.

## Desktop TUN platform requirements

Desktop TUN modes share one routed flow path in `ordonnanzd`: every new TCP/UDP flow takes
one runtime router snapshot, consults the bounded reverse-DNS domain cache for recently
resolved hostnames, reports its direct/proxy/reject decision to the flow ledger before data
moves, and follows hot-swapped routing rules and bypass overlays. Reject decisions fail
closed without opening a socket. Direct decisions request a single-destination helper
permit, bind the direct socket to the physical default interface, and leave outside the
tunnel; the profile server endpoint remains the only static tunnel permit.

If packet processing stops during connection checks, the daemon cancels startup
and begins restoring network settings without waiting for the checks to time out.
If this happens repeatedly, check the tunnel helper or service before reconnecting.

- **Linux** requires the packaged `ordonnanz-helper` service plus `iproute2` and `nftables`.
  The helper installs its nftables output drop rule before applying the split default
  routes in table `4242`, keeps marked transport sockets in the physical `main` table with
  fwmark `4242`, and captures DNS through nftables. A direct permit adds a priority-90
  `to <address> lookup main` policy rule and an nftables destination accept rule; the
  daemon binds the direct socket to the current IPv4 default-route interface with
  `SO_BINDTODEVICE`. Teardown restores the system resolver state, removes direct rules,
  routes and the guard table, and restores NetworkManager connectivity checking only when
  the optional compatibility workaround had suspended it. Without the helper or required
  tools the capability reports TUN unavailable instead of falling back to unguarded direct
  routing.
- **macOS** requires the privileged `utun` helper. Direct destinations receive a PF anchor
  permit and an `IP_BOUND_IF`/`IPV6_BOUND_IF` socket bind to the current physical default
  interface; direct DNS targets receive helper permits and local resolver sockets bind to
  that interface. The helper installs the PF drop rule ahead of routes and server permits
  and restores routes, PF and DNS state on teardown. Because the server permit route pins
  the whole server address to the physical interface, the PF server permit covers that
  address on any port, so other services on the same server (for example a provider panel)
  remain reachable while connected. DNS server addresses for enabled
  services in the current network location are staged together in SystemConfiguration,
  then committed and applied once. The helper saves the previous addresses before the
  commit and recovers them when it restarts. Recovery uses service identifiers and
  restores only addresses that still match the tunnel's DNS setting. The core retries
  a failed or unconfirmed cleanup before admitting another tunnel.
- **Windows** shares the same session orchestration and routed-dialer contract through the
  privileged helper service, which owns the Wintun adapter and exchanges bounded packet
  frames with the daemon over owner-ACL local named pipes. The helper installs a persistent
  WFP fail-closed guard before split-default IPv4 routes (`0.0.0.0/1` + `128.0.0.0/1`),
  IPv6 tunnel split routes or the guarded IPv6 blackhole, NRPT DNS capture to the daemon
  loopback resolver on port 53, and the server permit in order; direct flows bind the
  physical source address and interface index (`IP_UNICAST_IF`/`IPV6_UNICAST_IF`) and receive
  a physical permit route plus a WFP permit. Optional operating-system bypass prefixes add
  physical routes and WFP permits without entering the flow ledger; strict route defaults on
  and blocks non-permitted outbound port 53/853, with DoH on 443 documented as out of scope.
  Probes gate active status strictly, and teardown removes owned routes, DNS capture,
  permits and the adapter before releasing WFP; a daemon crash leaves the persistent guard
  installed until startup/repair reconciliation removes only owned state. Windows
  system-proxy mode uses
  per-user WinINET settings with registry snapshot/readback/restore and PAC/auto-detect
  preservation; machine-wide `ProxySettingsPerUser=0` policy is refused without overwriting
  settings. Baseline split DNS resolves direct-routed names through the captured system
  resolver (or a chosen local UDP resolver) using helper `AllowDirect` permits and
  `IP_UNICAST_IF`/`IPV6_UNICAST_IF` binding, while proxied names resolve inside the tunnel.
  The final WFP provider/sublayer, strict DNS, split-default routes, network-change
  reconciliation, and native-VPN modes remain scheduled hardening tasks
  (`WIN-03`..`WIN-09`); TUN modes stay capability-disabled without the helper service/pipe
  configuration.

The helper installs the drop rule before directing application traffic into the tunnel.
Startup order for the later steps depends on the platform. The Linux and macOS
helpers keep their guard drop rule installed through teardown, while the Windows baseline
restores its snapshotted firewall profiles on clean disconnect after routes, DNS and permits
are removed (a crash leaves the block in place until recovery). Any helper, route or permit
failure starts teardown and returns an error. On macOS, an unconfirmed cleanup stays
pending and is retried.

## Bypass lists (Routing Core)

{{#include media/lists.html}}

Routing Core downloads and applies bypass lists: built-in Bypass Iran, Bypass China and
Bypass Russia presets plus custom encoded route/remote-route links, profile JSON/rule
arrays or HTTP(S) URLs. `geosite-*` and `geoip-*` rule-set names resolve through a remote
`srslist.h` mirror map (with built-in fallbacks for the core country/ad sets), download as
`.srs` or source JSON, are cached under the daemon state directory, and compile through the
runtime rule-set catalog. Bypass rules support exact domains, suffixes, keywords, domain
regular expressions (`domain_regex`), CIDRs, rule-set references, private-IP matching,
network, protocol and process conditions. DNS hijack/sniff rules are skipped; conditions the
native route model cannot express fail closed with a named reason instead of being silently
ignored.
Manual route rules can also reference standard `geosite-*` and `geoip-*` tags directly;
applying a configuration or connecting a profile downloads any missing standard rule-sets
from the same mirror map and adds them to the cached catalog before compilation.
Route rules stay compact by referencing the cached `geosite`/`geoip` tags after the
rule-sets were parsed and counted; `POST /v1/routing/bypass` merges them into the current
(or template) configuration, validates it and optionally applies it in the same request.
Applying updates the active runtime router immediately when a profile is connected and
persists the route overlay so later connections use it; the system-proxy mixed listener
follows `direct`/`reject` route decisions per connection instead of tunneling every target.
For UI responsiveness, `POST /v1/routing/bypass/jobs` runs the same flow in the background
and reports stages (profile download, per-file rule-set download with byte progress,
validation, apply) through `GET /v1/routing/bypass/jobs/{id}`; Routing Core polls and shows
a fixed-height progress/status area so updates do not shift the page.

### Bypass Iran

In **Routing Core → Bypass lists**, select **Bypass Iran** to download and apply
the preset. The preset adds Iranian-hosted domains outside `.ir` to its
existing Iranian IP and domain rules. This gives those domains a **Direct**
route even when the existing country lists do not match them.
[Iran Hosted Domains releases](https://github.com/bootmortis/iran-hosted-domains/releases)

While Bypass Iran is applied, the daemon checks the latest release at startup
and once an hour. When the published checksum changes, the daemon downloads
and validates the list before applying it. If the check or download fails,
the last working list stays active.

To check a specific hostname, open **Network Testing → Route trace**.
Enter the hostname and look for **Direct** in the decision.

### Private destinations

**Settings → Connection protection → Route private networks directly** is on by default.
It sends private IPv4 and IPv6 destinations and local names such as `printer.local`
and `router.home.arpa` through the built-in Direct outbound. These built-in
`geoip:private` and `geosite:private` rules work offline.

On Windows, macOS and Linux the fail-closed firewall guard permits the built-in private
IPv4 and IPv6 ranges automatically while this switch is on. On-link LAN traffic such as a
router panel stays reachable through the physical interface without adding OS bypass
routes; on Windows, **Windows OS bypass prefixes** remain available for non-private
destinations. With **Kill switch** on, direct traffic including private networks stays
blocked until you turn it off, save while disconnected and reconnect.

On Android, the `VpnService` plan excludes the built-in non-loopback private IPv4/IPv6
ranges from tunnel capture so local devices stay reachable. Android 13+ uses
`VpnService.Builder.excludeRoute`; older supported releases install the equivalent public
CIDR complement routes, so public traffic remains captured by the tunnel.

Turn the switch off, save, and reconnect to use your own rules for private destinations.
A backup that includes connection settings can restore an explicit choice.
Backups created before this switch was added keep your current choice.

## Outbounds and live reachability (Routing Core)

Outbounds are named egress paths that routing rules or `route.final` select. An empty
`outbounds` list creates no proxy path automatically: unmatched traffic follows the final
fallback, which defaults to `direct` until a profile or document selects another outbound.
Routing Core warns when no proxy outbound exists or the final fallback is `direct`/unset and
offers two resets as stacked option rows. **Reset to default** keeps existing outbounds,
custom rules and bypass
rules (for example Bypass Iran), reads saved Optimizer direct domains separately and adds
them as direct rules, adds a `vless` proxy outbound only when none exists,
repairs rules that reference a missing outbound tag, and makes that proxy the final
fallback; **Full reset** asks for confirmation, rewrites the routing document to an empty
default, deletes custom outbounds, rules and bypass rules, and re-adds the saved Optimizer
direct domains as direct rules. Optimizer remains the source of truth for those domains:
removing or changing their rule in Routing Core restores it and shows a tip to remove or
disable the domain in **Optimizer → Service routes** to return it to normal routing. Toolbar
**Reset changes** only discards unsaved edits. Choose **Add outbound** or **Edit** in an outbound’s
**Actions** menu to open a dialog
that configures the server,
protocol credentials, TLS/REALITY and transport, optionally points the final fallback at the
outbound, and optionally appends a routing rule for chosen hostnames, domain suffixes,
IP/CIDR, GeoIP/Geosite codes or network. `POST /v1/outbounds/test` accepts
`{server, port, timeout_secs?}` and performs a timed daemon-side DNS lookup and TCP connect,
returning `reachable` or `failed` with latency and a plain-language detail; it does not use
credentials, run the proxy protocol handshake or send traffic. The modal's draft validation
runs the daemon checker in dry-run mode and never applies the configuration.

The **Routing flow preview** shows the rule outcomes and provides ways to add
a rule or outbound from the selected node. The rule table follows evaluation
order. Use the row’s **Actions** menu to edit, move or remove a rule.

## Routing System OS network map

{{#include media/network.html}}

`GET /v1/network/map` returns a read-only live map of the operating system network state:
interfaces (name, description/kind, state, MAC, MTU, IPv4/IPv6 addresses), default routes,
full routing tables, DNS servers/search domains and system proxy/PAC/bypass configuration,
with notes for any missing tool or partial collection. macOS reads `ifconfig`, `netstat`,
`scutil` and `networksetup`; Linux reads `ip -j`, `/etc/resolv.conf` and proxy environment
variables; Windows uses PowerShell NetTCPIP cmdlets and Internet Settings. Routing System
in the desktop Network navigation renders this map without changing any route or proxy.

The same response carries `detected_apps` and `conflicts`: a signature catalog of common
third-party proxy cores, VPN clients and proxy panels is matched by name against running
processes, local listening ports (attributed to their owning process) and installed
applications, services and binaries on macOS, Linux and Windows. Each detection reports
the factual name, category, running state, pids, ports, path, sources and evidence lines;
every process or installed entry is attributed to the first matching signature only, and
missing tools or permission gaps stay in `notes`. Conflicts are warnings only: the
operating system proxy points at a local proxy owned by detected software (or an unknown
local endpoint that is not ordonnanz's configured port), detected software listens on the
port configured for the ordonnanz local proxy, or the default route goes through a tunnel
interface while ordonnanz is not connected. Detection is read-only: it never inspects
traffic, reads configuration files, or stops or changes other software.

The response also carries `orphans` (kind `process`, `system-proxy` or `tunnel-route`;
target; optional pid/detail/owner; status `removable`, `protected` or `manual`; and a
plain-language reason). Interface-scoped macOS defaults stay in the route tables and
are excluded from conflict and orphan findings. Confirmed cleanup sends only the selected
findings to `POST /v1/network/orphans/cleanup`. The daemon rechecks each finding while
ordonnanz is disconnected. Unix process cleanup requests a graceful stop. Cleanup of a
stale local system proxy on macOS and Windows requires a matching setting and a loopback
endpoint that refuses connections. Windows preserves PAC and auto-detect settings.
Unscoped tunnel routes stay available for manual review. The response reports each
cleanup outcome. Importing profiles from other
installed clients is served by `GET /v1/import/sources` and `POST /v1/import/clients`: a
read-only SQLite profile database (sing-box-shaped outbound records) and a folder of
per-profile JSON files are read, converted through the share-link validator with loss
notes, and unsupported profile types are skipped with a reason. Source discovery never
reads credential values into listings or errors; `delete_source` defaults to false and only
removes standalone profile files after a successful import, never the shared database.

## DNS

The desktop DNS path view shows direct and proxied lookups side by side, with the
routing decision, resolver and network path listed for each.


{{#include media/dns.html}}

The resolver stack is a pipeline, not a setting: split policy above it, recursion inside it,
FakeIP and the cache beside it. The invariant that matters is that a query has exactly one
documented exit and cannot re-enter the resolver that produced it. Whether the query's exit
matches the connection's exit is checked by `ordonnanz explain` and, at runtime, by the probe
subsystem.

## DNS pipeline

`ordonnanz-dns` implements the decision pipeline in front of the transport seam (`Upstream`):

1. Names are normalized (lowercase, trailing dot removed) and validated (labels 1–63 bytes,
   total ≤ 253) — `DnsError::InvalidName` otherwise.
2. Predefined `hosts` answers win, filtered by record type.
3. A FakeIP pool (`198.18.0.0/15` default, deterministic allocation) answers A queries and
   remembers the reverse map; pools are bounded and report `FakePoolExhausted`.
4. Split rules (suffix on label boundaries, keyword, or a catch-all rule) select the primary
   resolver; no match uses `final`. The remaining configured servers are the fallback list.
5. A per-server/key/type LRU cache answers fresh entries before any query (capacities below
   1024 use the 4096 default). Empty or failed upstream answers move to the next server;
   after all servers fail, an expired entry inside the serve-stale window (3 days default) is
   served as `cached_stale`. There is no silent system-resolver fallback.
6. Answers are filtered to the requested record type and, when `reject_private` is set, drop
   loopback, private, link-local, unspecified and multicast addresses.

Resolver hostnames are resolved through `Pipeline::bootstrap_server`, which calls only
`Upstream::bootstrap` and never enters the pipeline; client queries call only
`Upstream::query`. The `ordonnanz-dns` crate has no network I/O: the runtime transports
live in `ordonnanz-client-core::dns_server` (`udp://` through a VLESS UDP association,
`tls://` DNS-over-TLS and `https://` DNS-over-HTTPS through VLESS TCP streams). FakeIP
currently allocates IPv4 only; AAAA queries go through rules.

### Encrypted DNS and UDP capability

A VLESS Vision profile can carry plain `udp://` DNS over XUDP when its server supports
it. DoH and DoT remain the automatic choices for Vision profiles without explicit
DNS settings. Profiles with UDP disabled use encrypted remote DNS.

- Resolver addresses accept `udp://host[:port]`, `tls://host[:port]` (DoT, default 853)
  and `https://host[:port]/path` (DoH, default 443 and `/dns-query`). DoT and DoH are
  opened over the active VLESS TCP outbound, so they traverse Vision profiles too; the
  inner TLS connection validates public certificates against the operating system trust
  store (ADR-0025).
- A Vision profile without a DNS section receives the public Cloudflare, Quad9 and Google
  DoH and DoT resolvers automatically (DoH first, then DoT). If a profile lists only
  plain `udp://` resolvers, those stay configured and the same public encrypted resolvers
  are appended as fallbacks; explicit encrypted resolvers are left unchanged.
- The pipeline remembers the last successful resolver and deprioritizes recently failed
  ones for 60 seconds, so a dead primary resolver does not add a timeout to every query.
- `GET /v1/dns` reports `udp_dns_available` and `encrypted_dns_fallback`.
  `POST /v1/dns/probe` sends a test query through the active outbound to each public
  provider's DoH and DoT endpoint and returns reachable/failed status with latency.
- The desktop DNS screen explains why plain UDP DNS cannot work for the active profile,
  lists the recommended public resolvers and shows which DoH/DoT endpoints answer.
- Users can choose separate **Remote DNS** (proxied names) and **Local DNS** (direct names)
  resolvers, saved in daemon state as `dns_preferences`:
  - **Global DNS** lists public resolvers under **Remote DNS**, including IPv6 addresses
    where known. Choose DoH or DoT on a TCP-only profile. An explicit selection sets
    the final tunneled resolver. Profile DNS rules still apply.
  - **Local DNS** keeps System DNS and the existing plain UDP choices. Apply **Bypass
    Iran** to show the separate **Iran DNS** group. Some addresses in that group are
    specific to an ISP or network. A manually selected address stays saved until changed.
  - In helper-based desktop TUN mode, select **Automatic** for each path you want to measure.
    Local Automatic gives priority to the country of the applied bypass preset
    (Iran, China or Russia). It tries responding resolvers for that country first
    and can fall back to System DNS or public direct resolvers. Without an applied
    country bypass, a short HTTPS connection to Cloudflare on the physical
    interface estimates the country. Only the country code is kept. If the lookup
    fails or the kill switch is enabled, the app uses the general candidates.
  - Remote Automatic compares public DoH and DoT resolvers through the VPN
    session's primary outbound. Profile DNS rules still select their configured
    resolver. Other names can use the configured final resolver while the checks
    run or whenever none of the measured resolvers answers successfully.
  - Measurements begin after the TUN connects and repeat on the current session.
    The app sends DNS queries for a fixed test hostname and compares response
    times within each group of eligible resolvers. Failed resolvers fall behind
    working ones on the same path.
    Use **Refresh status** in **Active DNS pipeline** to read the current
    selection. Use **Test sites** to check the resolver that served each name.

  [Country lookup](https://developers.cloudflare.com/privacy-proxy/get-started/) ·
  [DNS.WATCH addresses](https://dns.watch/) ·
  [FDN addresses](https://ipv4.www.fdn.fr/actions/dns/) ·
  [AliDNS addresses](https://www.alibabacloud.com/help/en/dns/free-service-disclaimer)

- `GET /v1/dns` reports the selected preferences, selectable resolver options with
  availability notes, effective local/remote server tags, every server's `local` or
  `tunnel` path, and DNS rules. `POST /v1/dns/preferences` validates and persists
  `{remote?, local?}` and reconnects an active tunnel so local permits and the split DNS
  resolver are rebuilt. `POST /v1/dns/query` uses the same route-aware split path as live
  TUN traffic and returns the matched route outbound, rule, stage, resolver address,
  resolver path (`local`, `tunnel` or `blocked`) and latency alongside answers and source.
- Local DNS sockets bind to the physical default interface on all three platforms: macOS
  `IP_BOUND_IF`/`IPV6_BOUND_IF` with a helper direct permit, Linux `SO_BINDTODEVICE` with
  the direct nftables permit, and Windows `AllowDirect` plus `IP_UNICAST_IF`/`IPV6_UNICAST_IF`.
  System DNS is captured before tunnel changes on macOS, Linux and Windows; an explicit
  local UDP preset is sent directly rather than through the tunnel.

The fixtures in `tests/fixtures/dns/cases.json` run the real pipeline against a scripted
upstream; cache, LRU, pool exhaustion and bootstrap isolation are unit-tested.

## Blocklists

`ordonnanz_dns::blocklist` compiles Hosts files, Adblock network rules (`||domain^`, with
`@@||domain^` as a suffix allow) and plain domain lists into a deterministic native artifact
(`# ordonnanz blocklist native v1` with `exact`, `suffix`, `allow-exact` and `allow-suffix`
lines). Entries are normalized and validated; IDs are lowercased, trailing dots stripped,
empty or oversized labels refused with a line-tagged reason. Unsupported filters (Adblock
modifiers, cosmetic rules, `|` anchors, multi-token garbage) are skipped with a reason rather
than guessed. Duplicates collapse, suffixes covered by a broader suffix are dropped, and
exact entries covered by a suffix are dropped.

`BlockPolicy::decide` applies the fixed ladder: `hard_deny` (profile-scoped), exact allow,
app-scoped allow, suffix allow, category block, default allow. The answer shape is
`nxdomain` (default), `refused` or `null_ip`; a block names its category and matched pattern.
The DNS pipeline takes an optional policy and evaluates it after name validation but before
hosts, FakeIP and resolver selection, so a blocked name never receives a synthetic address
or reaches an upstream (`DnsError::Blocked`). App-scoped exceptions are enforced on the same
ladder between exact allow and suffix allow: an app allowlist can unblock a category entry
for that application while other applications remain blocked, and hard deny still wins.
The pipeline does not yet pass app attribution because the data plane has none.

`ordonnanz_dns::profiles` ships the built-in category profiles `ads-trackers` (ads and
trackers), `telemetry` (OS/app telemetry, analytics and crash reporting) and the optional
`adult` profile. `default_policy()` enables ads-trackers and telemetry; the adult category
is opt-in and only appears when named in `policy_from_profiles`. Every bundled source is
declared in `profiles/SOURCES.json` with an allowed licence, input format, category and
attribution; `ledger()` validates the ledger and fails closed on unsupported licences,
formats, missing embedded text or unknown categories.

CNAME chain inspection runs after a name-level miss and only when the upstream returned
an answer. `UpstreamAnswer.cnames` carries the chain; each target is normalized and checked
against the same block ladder, so a blocked tracker behind a first-party-looking subdomain
returns `DnsError::BlockedCname { name, target, category, matched, .. }`. The chain is kept
with the cache entry so later cache hits are re-evaluated against the policy. FakeIP returns
before any upstream lookup and therefore never performs chain inspection.

### DoH and DoT bypass policy

`ordonnanz_dns::doh` (B-07) is the policy layer for resolvers that bypass DNS capture.
`DohPolicy` refuses known DoH bootstrap names (`dns.google`, `cloudflare-dns.com`,
`dns.quad9.net`, `dns.nextdns.io` and the other names in `DOH_BOOTSTRAP_NAMES`, including
their subdomains) with `REFUSED` attributed to `doh_bypass`, and always refuses the RFC 9462
DDR probe `_dns.resolver.arpa` unless `block_ddr` is turned off; an `enterprise_allow`
entry lifts a bootstrap-name block by exact name or label-boundary suffix but never the DDR
probe. When the pipeline carries a `DohPolicy` these checks run before hosts, FakeIP and
resolver selection. Port-443 address blocking is a separate opt-in (`block_resolver_443`
plus `resolver_addresses`) because resolver addresses on 443 are shared with other services;
`DOH_LIMITS` states the boundary plainly: capture stops 53/853 and discovery, but DoH over
HTTPS and an app with a hardcoded DoH URL plus its own resolution stay out of reach.
`tests/fixtures/dns/doh-bypass.json` pins the bootstrap, DDR, enterprise-allow and port-443
cases.

## Resolver catalog

The per-country resolver catalog lives in the control SQLite database (migration v6):
`country`, `network`, `resolver`, `endpoint`, `probe`, `score`, `policy` and
`local_observation`. `ordonnanz_control::catalog` loads a seed bundle atomically:
every resolver requires an `https://` operator source URL, an observed date, confidence
and coverage grade, and the bundle version must be strictly newer than the installed one,
so an older or malformed seed cannot roll the catalog back. `list_resolvers` and
`coverage` read the installed catalog; the bundled seed is
`crates/ordonnanz-control/seeds/resolvers-v1.json` and its fixture copy is
`tests/fixtures/dns/catalog-seed.json`. The bundled seed carries sourced entries with
`observed_at`, confidence and coverage levels: CZ.NIC ODVR (national, L1, CZ) plus the
Cloudflare, Google Public DNS and Quad9 global resolvers (L0, operator source URLs).

`ordonnanz_control::discovery` (D-02) parses DHCPv4 option 6, DHCPv6 DNS/RDNSS options
(23/25) and `resolv.conf` nameserver lines without network I/O, normalizes addresses in
first-seen order, and records them idempotently into `local_observation` with source and
timestamp; unspecified/multicast addresses and malformed options are refused.
`tests/fixtures/dns/discovery.json` pins the parsing and recording cases.

`ordonnanz_control::measurement` (D-03) aggregates probe samples into nearest-rank RTT
percentiles, failure rate, answer-set consistency against the most common normalized set,
DNSSEC evidence (AD bit and a bogus name returning SERVFAIL), CHAOS identity and ECS
behaviour; `tests/fixtures/dns/measurement.json` pins the report.

`ordonnanz_client_core::consistency` (D-07) checks the DNS-2 exit triple for each probe:
resolver identity, resolver-side query egress, connection egress, resolver country and exit
country. A query is clean only when every pair agrees with the expected triple; missing
fields are `Inconclusive` (never clean), mismatches list the exact differing values and
mismatch outranks inconclusive for a run. The same query-exit/connection-egress comparison
feeds LI-11 egress equality when both addresses are measured; `tests/fixtures/dns/consistency.json`
pins clean, country-mismatch, egress-mismatch, identity-mismatch and inconclusive cases.

`ordonnanz_control::scoring` ranks resolver observations deterministically (40% RTT term
against the best p95, 25% reliability, 15% answer consistency, 10% DNSSEC and 10% ECS
privacy) with ties broken by resolver id, and `Hysteresis` only switches when a challenger
wins by at least 0.08 three consecutive times spaced at least 15 minutes apart; an ordinary
sample without a qualifying win resets the streak. `tests/fixtures/dns/scoring.json` pins
the ranking and the no-flap timeline.

`ordonnanz_control::policy` (D-05) derives the resolver slot and firewall state from the
destination class's route action instead of a parallel DNS switch: `tunnel` maps to the
remote slot with 53/853 capture, `direct` maps to the local slot with capture released for
the destination, and `block` maps to no resolver and a reject with a synthesized local
answer. The built-in table covers `streaming`, `national-service`, `lan`,
`corporate-split`, `blocked` and `default`; stored `policy` rows keyed by matcher
override it, validate the exit country and resolver against the catalog (revoked resolvers
are refused, block rules cannot name a resolver or exit), and bump the policy epoch on every
write. `tests/fixtures/dns/policy-table.json` pins the class table.

## Tamper-evident audit and block counters

`ordonnanz_dns::audit` keeps policy changes in a hash chain: each `PolicyChangeRecord`
carries `seq`, `at`, `kind`, `actor`, `detail`, `prev_hash` and `hash`, where `hash` is
SHA-256 over canonical CBOR (RFC 8949 deterministic key order) of the other fields;
`PolicyAuditLog::verify` checks sequence, link and recomputed hash, so an edit, deletion or
reorder fails at that record. A signed `DailyRoot` can also detect truncation
of records it covers. Each anchor signs the UTC day, leaf count and Merkle
root. Verification recomputes the root and checks the full hash chain.

The legacy format uses Ed25519. An anchor with an omitted version is read
as v1. A v2 anchor explicitly identifies its format and requires both Ed25519
and ML-DSA-65 over a version-specific payload. Use `MerkleSigner::sign_day_v2`
to create it and `verify_daily_root_v2` to check it. Provision the expected
public keys through a trusted channel. Keep the two signing keys with the
audit publisher and provide only public keys to the verifier. Existing v1
anchors can still be checked with `verify_daily_root`.

The synthetic fixtures are `tests/fixtures/audit/policy-log.json` and
`tests/fixtures/audit/daily-root-v2.json`.

Block accounting stores counts keyed by `(day, category, decision)` and never accepts a
queried name; a coarse per-app dimension is recorded only in `BlockCounters::with_app_counters`.
`rows_for_day` exports one day in deterministic order.

## Trace a decision

{{#include media/trace.html}}

```bash
ordonnanz explain profile.ordn --domain cdn.example.ir --port 443
ordonnanz explain profile.ordn --ip 203.0.113.9 --port 53 --network udp
```

The trace names the rule index, the stage (`domain`, `ip` or `final`) and the outbound, so a
user can see why a flow went where it went. The command runs the same compiled matcher the
engine uses, so the trace and the data plane cannot disagree.

The JSON report carries a `trace` object (`Router::trace`), whose schema is committed as
`spec/schema/route-trace.schema.json` and generated by `cargo xtask schema`. Fields:

| Field | Meaning |
| --- | --- |
| `version` | Trace record schema version (`1`) |
| `flow` | `domain`, `ip`, `port`, `network`, `process`, `protocol` as evaluated |
| `matches` | Each rule the engine tested, in order: `rule`, `outbound`, `stage`, `result` (`hit`, `miss` or `skipped` when a gate excluded it) |
| `decision` | `action` (`route`), `outbound`, `rule` or `null`, `stage`, `final` |
| `counters` | `candidates` offered by the indexes or scans and `rules_checked` actually compared |

Stages the engine does not implement yet (sniff, resolve, timing budget) are omitted rather
than reported as zero.

## Status

The rule model, matcher, route trace and per-rule hit counters exist (`R-01`, `R-02`,
`R-08`, `R-10`), and `geosite`/`geoip` tags compile into the matcher from a text rule-set
catalog (`R-03`, `R-04`). `HotRouter` swaps compiled routers without disturbing in-flight
snapshots (`R-09`). `Router::decide` increments an atomic counter for the matching
rule (or the final outbound); `hit_counts`, `final_hits` and `outbound_hits` read them, and
`Router::trace` stays pure. Byte and last-hit-time metrics belong to the engine flow layer
and are not recorded by the router. Server-side balancers and per-user egress exist in
`ServerRouter` (`R-07`, `S-06`) and are wired to `serve` through the persisted
`/api/v1/routing` policy.

## Server routing

`ordonnanz_route::ServerRouter` is the server's policy engine: first-match rules over
`users` (client emails), `inbounds`, exact `domains`, `domain_suffixes`, `cidrs` and
`network`, with actions `Route { outbound }`, `Egress { egress }`, `Balancer { tag }` and
`Reject`.

- An **egress** names a source address, interface or mark. An empty egress is refused, and a
  source that is loopback, unspecified, multicast or broadcast is a policy error; a rule or
  final action referencing an undefined egress or balancer fails at compile time. The direct
  dialer applies all configured fields together: source bind, interface (`SO_BINDTODEVICE`
  on Linux, `IP_BOUND_IF`/`IPV6_BOUND_IF` on macOS) and mark (`SO_MARK` on Linux only).
  Unsupported options or missing privileges fail the dial closed instead of dialing
  unbound.
- A **balancer** has a tag, `round_robin` or `failover` strategy, member tags and an optional
  fallback. The caller feeds health with `set_healthy(member, false)`; selection skips
  unhealthy members, uses the fallback when none is healthy and reports `Unavailable` when
  there is no fallback.
- The engine consults the policy per authenticated CONNECT with the client email as `user`,
  the inbound tag and the target's domain or address. `Egress` binds its source on the dial,
  `Reject` and `Unavailable` close the flow without a reply and without fallback, and `Route`
  or a `Balancer` member resolves its tag in the inbound's named `OutboundDialer` table. A tag
  with no configured dialer still fails closed instead of dialing direct.

The control plane stores and validates routing policies through `GET/PUT /api/v1/routing`
(`server_policy`), compiles them to `ServerRouter` and atomically swaps the live
`HotServerRouter` on update. A policy may also declare named direct outbounds in
`outbounds`: each has a unique `tag` other than reserved `direct`, `kind: "direct"` and
optional fixed `source`, `interface` and `mark`. Rules and balancer members/fallbacks must
name `direct` or a declared tag or validation rejects the document before storage changes.
`ordonnanz-server serve` loads the policy, registers the built-in `direct` dialer plus one
`DirectDialer` per named outbound in a shared `OutboundRegistry`, and passes the shared
router and registry to every inbound. A routing update swaps both atomically through the
routing hook, so new flows use the new outbounds while in-flight flows finish. Other
non-direct outbound transports remain future `OutboundDialer` implementations.

## Hot reload

`HotRouter` holds the current compiled router behind an `Arc` snapshot. New flows call
`snapshot()` (or `decide`/`trace`), which clones the pointer under a brief read lock; the
flow then finishes against that generation even if a replacement lands mid-flow.
`replace(router)` bumps the generation under a write lock, and `reload(compile)` runs the
compiler outside every lock and swaps only when compilation succeeds, so a failed compile
leaves the old router and generation untouched. `Router::generation()` and the trace's
`generation` field identify which build answered. The server engine takes the shared
`Arc<HotServerRouter>` and snapshots it for each authenticated connection, so
`PUT /api/v1/routing` affects new flows without disturbing in-flight flows or the stored
row on a failed compile.

## Rule-set catalogs

```bash
ordonnanz explain profile.ordn --rule-sets ./rulesets --domain cdn.example.ir
```

The directory holds one file per tag:

| File | Format |
| --- | --- |
| `geosite.<tag>.txt` | Domain list: `domain:` (suffix), `full:` (exact), `keyword:`, bare name (suffix), `#` comments, optional `@attribute` |
| `geoip.<tag>.txt` | One CIDR per line, IPv4 or IPv6 |
| `<tag>.txt` | Treated as a domain list |

The text loader reports unsupported `regexp:` and `include:` entries with the file
and line. A missing tag produces an error with the rule index and tag.

In Routing Core, choose the full `geosite-` or `geoip-` name from the suggestions.
**Apply** fetches missing standard lists. The daemon stores downloaded files in
its rule-set cache and reads them again when loading the profile. Private network
and local domain sets are built in.

The binary SRS and Xray `geosite.dat` loaders support exact domains, suffixes,
keywords, domain regular expressions and IP ranges. Source-JSON rule-sets also
accept `domain_regex`; unsupported rule conditions fail with a named rule and
condition instead of being dropped. The loader compiles expressions during import
and rejects invalid or oversized pattern sets. An expression-only list needs a
hostname to match. Check a matching hostname and an unrelated one in **Route trace**.
For GeoIP, test an address inside the range and another outside it. Route rule
`domain_regex` and `ip_cidr` values are also checked during configuration validation
(`ORD3104`).
