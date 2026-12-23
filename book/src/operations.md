# Operations

For a first deployment, follow [Verify a server change](operator-checklist.md) to separate API health, listener readiness, per-client traffic and recovery.

## Paths

`ordonnanz paths [--format human|json]` prints the XDG path table and the configuration
search order. Every writable path derives from the XDG base directories with the
specification defaults; relative `XDG_*` values are ignored, and `XDG_CONFIG_DIRS` entries
are filtered to absolute paths (default `/etc/xdg`). Separate directories with a colon
on Unix and a semicolon on Windows. Use drive-qualified paths such as
`C:\Config;D:\Defaults` on Windows so each directory is absolute.

| Purpose | Default path | Mode |
| --- | --- | --- |
| Config (user) | `~/.config/ordonnanz/config.toml` | 0644 |
| Config (vendor default) | `/etc/xdg/ordonnanz/config.toml` | 0644 |
| Profiles | `~/.config/ordonnanz/profiles` | 0600 |
| State, history, counters | `~/.local/state/ordonnanz` | 0700 |
| Keyring fallback | `~/.local/share/ordonnanz/keys` | 0600 |
| Cache | `~/.cache/ordonnanz` | 0700 |
| Control socket | `$XDG_RUNTIME_DIR/ordonnanz/control.sock` or `~/.local/state/ordonnanz/run/control.sock` | 0600 |
| Autostart entry | `~/.config/autostart/ordonnanz.desktop` | 0644 |
| System config | `/etc/ordonnanz/config.toml` | 0644 |
| System state | `/var/lib/ordonnanz` | 0700 |
| Helper remembered approvals | `/var/lib/ordonnanz-helper` | 0700 |

The configuration search order is `ORDONNANZ_CONFIG` (when set to an absolute path), the
user config file, each `XDG_CONFIG_DIRS` entry, then `/etc/ordonnanz/config.toml`. When
`XDG_RUNTIME_DIR` is unset the control socket uses the state fallback and the JSON output
reports `runtime_fallback: true`. A missing or relative `HOME` is refused with exit code 78
(`EX_CONFIG`).

## Resolver catalog CLI

`ordonnanz dns list --country cz`, `ordonnanz dns test --country cz --exit CZ`, and
`ordonnanz route set --dest streaming --mode tunnel --exit CZ` operate on the control SQLite
database (`--database <path>`, default `$XDG_STATE_HOME/ordonnanz/control.db`); the first
invocation installs the bundled resolver catalog when it is empty. `dns list` prints the
country coverage and national/global resolvers or one JSON document with `--json`; `dns
test` sends UDP probes to each candidate, aggregates p95/failure/consistency, ranks by the
deterministic score and exits 1 when `--exit` disagrees with the selected resolver's
country; `route set` validates the exit country and resolver against the catalog, bumps the
policy epoch and reports the update. All three keep one JSON document on stdout with
`--json` and return non-zero on validation or measurement failures.

## Server

{{#include media/access.html}}

The server owns one SQLite file, migrated on start to the schema version this build knows.

```bash
ordonnanz-server serve --database /var/lib/ordonnanz/control.db --listen 127.0.0.1:8787
ordonnanz-server check --database /var/lib/ordonnanz/control.db
```

| Endpoint | Purpose |
| --- | --- |
| `GET /healthz` | Liveness |
| `GET /metrics` | Prometheus scrape (public text exposition; HTTP request counters) |
| `GET /docs` | Swagger UI for the generated OpenAPI document (public; assets from unpkg) |
| `GET /docs/openapi.json` | The generated OpenAPI document (public) |
| `GET /api/v1/inbounds` | List inbounds (never their credential) |
| `POST /api/v1/inbounds` | Create an inbound; `secret` is stored and never returned |
| `DELETE /api/v1/inbounds/{tag}` | Remove an inbound and its clients |
| `GET /api/v1/stats` | Per-inbound bytes, connections and rejections |
| `GET /api/v1/stats/clients` | Per-client bytes and connections, attributed by credential |
| `GET /api/v1/stats/online` | Clients with active authenticated connections right now |
| `GET /api/v1/accounting/export` | Per-user traffic series with `window=raw\|hour\|day` and optional `from`/`to` bounds |
| `GET /sub/{sub_id}` | Public subscription feed (no token; the id is the capability) |
| `GET /api/v1/clients` | List clients (never their secrets) |
| `POST /api/v1/clients` | Create a client; omit `secret` to generate one; optional `total_bytes` and `expires_at` |
| `PUT /api/v1/clients/{email}` | Replace limits (`total_bytes`, `expires_at`, `ip_limit`) and `enabled` |
| `POST /api/v1/clients/{email}/rotate` | Replace a client's secret with a fresh random one (keeps `sub_id`; never returns the secret) |
| `DELETE /api/v1/clients/{email}` | Remove a client |
| `GET /api/v1/generations/current` | The generation the server runs |
| `POST /api/v1/generations/{id}/activate` | Switch generations, which is also the rollback |

## Server routing policy

`ordonnanz-server serve` loads the stored server routing policy at startup, compiles it
into a `HotServerRouter` and shares it across every served inbound. `GET /api/v1/routing`
returns the active document and generation (generation 0 with a default direct policy before
the first update); `PUT /api/v1/routing` validates and compiles egresses, rules, balancers,
named `outbounds` and the final action before committing the document, bumps the generation
and swaps both the live router and outbound registry atomically so in-flight flows keep their
snapshot. Invalid policies return `400 invalid_routing` naming the failing rule, egress or
outbound and leave storage and live state unchanged. `direct` is the built-in dialer; each
named outbound uses `kind: "direct"` with optional fixed `source`, `interface` and `mark`.
Source bind, interface and mark are applied to the outgoing socket together; Linux applies
`SO_MARK` and `SO_BINDTODEVICE`, macOS applies `IP_BOUND_IF`/`IPV6_BOUND_IF` and rejects
marks, and failures close the dial. Only `direct` outbound kinds are accepted today.

Set a rule or the final action to `{"kind":"balancer","tag":"exits"}` to choose an
outbound from a named group. Give the group exact `members` in preference order
or a list of case-sensitive `selector` prefixes. For example, `["exit-"]` finds
`exit-a` and `exit-b` in the order they appear in `outbounds`. Use `round_robin` to
take turns, `random` to choose at random, or `failover` to prefer the first eligible
member. Set `fallback` to a concrete outbound if connections should have a backup when
the group cannot select an eligible member.

| Strategy | How it chooses | Probe requirement |
| --- | --- | --- |
| `failover` | First eligible member in preference order | Optional |
| `round_robin` | One eligible member at a time in circular order | Optional |
| `random` | Random choice from eligible members | Optional |
| `least_ping` | Lowest recent response time among reachable probed members | At least one member monitored |
| `least_load` | Choice among the most stable measured members | At least one member monitored. Use burst mode for a rolling sample |

With failover and round-robin, a fresh unreachable result excludes the member.
Random selection uses fresh unreachable results to exclude members when the group
has a backup. Pending and stale results leave those members eligible. The measured strategies use
fresh successful observations. If none qualifies, the group uses its configured
backup or closes the flow. A policy update starts a fresh observation window. An
already-open flow keeps its selected path.

This example tests two named exit paths and uses the built-in direct path as backup.
Replace the example interface names and probe destination with ones available on
your server. Point the probe at a small endpoint you operate which returns a
successful status from every working exit path.

```json
{
  "outbounds": [
    { "tag": "exit-a", "kind": "direct", "interface": "uplink-a" },
    { "tag": "exit-b", "kind": "direct", "interface": "uplink-b" }
  ],
  "balancers": [
    {
      "tag": "exits",
      "selector": ["exit-"],
      "strategy": "least_load",
      "settings": { "expected": 1, "max_rtt": "1s", "tolerance": 0.3 },
      "fallback": "direct"
    }
  ],
  "observatory": {
    "mode": "burst",
    "subject_selector": ["exit-"],
    "probe": {
      "destination": "https://probe.example/health",
      "interval": "10s",
      "sampling": 10,
      "timeout": "5s",
      "http_method": "HEAD"
    }
  },
  "final_action": { "kind": "balancer", "tag": "exits" }
}
```

In background mode, set `probe_url` and optionally `probe_interval`. It keeps the
most recent GET attempt for each outbound. Burst mode keeps up to 1024 recent attempts
and accepts HEAD or GET. Each request uses the named outbound's source address,
interface and mark. HTTPS verifies the destination using the server's system
certificate roots. A 2xx or 3xx HTTP status counts as reachable, and the probe stops
at the response instead of following redirects.

Read `GET /api/v1/routing/balancers` with a read-scope token to see each group's resolved
members, health, latest latency and sample counts in the active generation. Pending
means the first probe has not finished. Stale means the last report is too old for
selection. `/metrics` reports aggregate current probe health and cumulative member,
fallback and unavailable decisions. Check the inbound counters separately for relayed
traffic.

## Authentication

Every API endpoint except `/healthz`, `/metrics`, `/sub/{sub_id}`, `/docs`,
`/docs/openapi.json` and `POST /api/login` needs a bearer token or a login session cookie.
Tokens carry the `read` and `write` scopes and are stored hashed: the secret is printed once,
at creation. Every mutating endpoint appends an audit row with the token name as actor and no
secret material in the detail.

`POST /api/login` exchanges an API token for a random 256-bit session cookie stored hashed in
the `sessions` table (migration v8); the cookie is `HttpOnly; SameSite=Strict; Secure; Path=/`
and expires after 12 hours (30 days with `"remember": true`), and every login issues a fresh
secret so a client-supplied session id cannot be fixed. The response body carries a per-session
CSRF token; cookie-authenticated mutations must send it in `X-CSRF-Token` or receive `403
csrf_invalid`. `GET /api/me` reports the token name, scopes, whether a session is in use and
its expiry. `POST /api/logout` revokes the session (CSRF-protected for cookies) and clears the
cookie with `Max-Age=0`; expired and revoked sessions never authenticate, and deleting a token
cascades its sessions. Because the cookie is `Secure`, browsers need the TLS-terminating
reverse proxy described below; bearer tokens still work over loopback.

```bash
ordonnanz-server backup --database control.db --to control.2026-12-15.db
ordonnanz-server restore --database control.db --from control.2026-12-15.db
```

`backup` copies with `VACUUM INTO` and refuses to write over an existing file. `restore`
checks the copy's integrity first, moves the current database to `control.replaced`, removes
stale WAL sidecars, copies the backup in and migrates it. Stop the server first: SQLite
allows one writer.

```bash
ordonnanz-server token create --database control.db --name panel --scopes read,write
ordonnanz-server token list --database control.db
ordonnanz-server token revoke --database control.db --id 1
```

```bash
curl -H "Authorization: Bearer <secret>" http://127.0.0.1:8787/api/v1/clients
```

The API rate limits requests per token (120 per minute) and failed authentication per client
address (5 per minute), answering `429` with `Retry-After`. There is no built-in TLS, so
`serve` refuses a non-loopback address unless `--allow-remote` is passed explicitly. The
supported remote deployment path is a trusted TLS-terminating reverse proxy on loopback:

```nginx
server {
    listen 443 ssl;
    server_name control.example.net;
    ssl_certificate     /etc/ssl/control/fullchain.pem;
    ssl_certificate_key /etc/ssl/control/privkey.pem;
    location / {
        proxy_pass http://127.0.0.1:8787;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;
    }
}
```

Keep `ordonnanz-server serve` bound to `127.0.0.1:8787` (pass `--allow-remote` only when
an isolate/network policy enforces that backend access), terminate TLS at the proxy, and
configure the proxy to drop any request bearing a path outside the documented API. This
deployment path is documented here; do not expose the plain HTTP listener directly to an
untrusted network.

It exposes the control plane on it: inbounds, typed clients,
quotas, statistics, certificates, subscriptions and routing, with every mutation audited and
every generation reversible. The parity matrix and API contract are in
`60-server-control-plane.md`; the commands below are the intended surface and are marked
with the task that makes them real.

## Inbounds

{{#include media/provision.html}}

### TLS and REALITY on Trojan listeners

Start the server with `--tls-credentials-dir DIR` to allow a listener to read
credential files from that directory. Keep the directory writable only by its
operator. In the create-inbound API for a `trojan` row, include the Trojan shared
secret and choose an optional `settings.tls` mode:

- `certificate` uses `certificate_chain` with leaf-first DER certificate file names,
  `signing_key` with the credential file name, and `key_kind` of `ecdsa_p256`,
  `ed25519`, or `ml_dsa65`. Use PKCS#8 DER for P-256 and a raw 32-byte seed for
  the two other formats.
- `reality` uses the raw 32-byte X25519 `private_key` file, hexadecimal
  `short_ids`, allowed `server_names`, and a `fallback` socket address.
  An optional `pqv_key` file contains the raw 32-byte ML-DSA-65 seed.
  Keep the client and server clocks synchronized so the timestamp proof can pass.

Set `require_hybrid` in either mode to refuse classical negotiation. Restart
`ordonnanz-server` after provisioning the listener. Invalid credentials or a missing
credential directory prevent that TLS listener from binding. The credential
files stay on the server. The control API uses its own reverse-proxy configuration.

The server engine listens once per inbound, authenticates the protocol, relays a CONNECT to the
target with half-close in both directions, replays an unauthenticated connection to a
configured fallback, and refuses UDP associate until the datagram path exists. Counters per
inbound (bytes up and down, connections, rejections) are recorded when a flow closes.

`serve` starts one listener per `trojan` inbound row that has a port and a stored credential,
registers its counters under `/api/v1/stats`, and stops the listeners with the API. A row
with another protocol, no port or no credential is reported and skipped rather than guessed.
The credential is accepted on create and never returned by the API. The engine authenticates
the inbound credential and every enabled client of that inbound, which is what subscription
links carry; a flow authenticated by a client's own credential is additionally recorded under
that client's email and reported by `/api/v1/stats/clients` (the shared inbound credential
contributes only to the inbound totals).

## Client limits

A client row carries a traffic allowance (`total_bytes`, `0` means unlimited), usage
(`used_bytes`) and an expiry time (`expires_at`, Unix seconds). The engine checks expiry and
remaining quota when a client authenticates: an expired or exhausted client is closed without
a reply and without fallback, and its subscription feed returns `404`. Each authenticated
flow is metered incrementally and cut mid-stream when the allowance is reached or the expiry
time passes, so the total never exceeds `total_bytes`; the server callback receives the
partial totals when the cut flow closes and persists them to `used_bytes`, while a process
crash mid-flow can still lose the current flow's unsaved bytes. `ip_limit` caps the
number of distinct source addresses active at once (`null`/`0` means unlimited): connections
from an already-active address do not consume another slot, a new address is refused without
fallback while the limit is full, and the slot frees when its last connection ends.
`total_bytes`, `expires_at` and `ip_limit` can be set on create or replaced with
`PUT /api/v1/clients/{email}`, which also sets `enabled`.

## Accounting export

Every closed client flow updates `clients.used_bytes` and writes a timestamped
`traffic_sample` row (migration v9). `GET /api/v1/accounting/export` returns a stable
`{ "window", "from", "to", "series" }` document with points sorted by `(email, sampled_at)`;
`window` is `raw` (default), `hour` or `day`, and `from`/`to` are inclusive bounds on the
UTC timestamp string. `ordonnanz_control::accounting::prune_before` removes old samples
without touching cumulative client usage. `tests/fixtures/accounting/samples.json` pins the
raw, hourly and daily aggregates.

## Subscriptions

Each client gets a random 128-bit subscription id, so `GET /sub/{sub_id}` works without a
bearer token: the id is the capability, and a disabled client returns `404`.

| Query | Meaning |
| --- | --- |
| `format` | `plain`, `base64` (default) or `clash` |
| `host` | Host advertised when the inbound listens on a wildcard address; otherwise the inbound's own address is used, then the request `Host` header |

Share links are generated only for protocols the core implements with complete settings:
`trojan` and Shadowsocks 2022 (`ss` with `settings.method` set to one of the
`2022-blake3-*` names). Any other row produces no link rather than a guessed one. The
subscription feed is rate limited per subscription id.

## Panel

`ui/panel` is the web panel (React 19 + TypeScript + Vite). It uses the generated
`ui/shared/api.d.ts` types from `npm run api:types` and the design tokens in
`ui/tokens/dist/tokens.css`.

```bash
cd ui/panel
npm ci
npm run build
ORDONNANZ_API_TARGET=http://127.0.0.1:8787 npm run preview -- --port 4176 --strictPort
```

`dev` (port 4175) and `preview` (port 4176) proxy `/api`, `/sub` and `/healthz` to
`ORDONNANZ_API_TARGET` (default `http://127.0.0.1:8787`). Sign in with a bearer token; it is
kept in `sessionStorage` for the tab only. The screens are Inbounds (list/create/delete),
Clients (list/create/delete with limits, usage, expiry and the public `/sub/{id}` link) and Stats (polled
per-inbound and per-client engine counters, with a client appearing once it has
authenticated a connection). `npm test` runs the unit tests and `npm run test:e2e` walks the real
binary in headless Chromium.

## Backup and restore

{{#include media/restore.html}}

| Action | Command | Status |
| --- | --- | --- |
| Backup | `ordonnanz-server backup --database control.db --to control.backup.db` (`VACUUM INTO` + integrity check) | `CP-08` |
| Restore drill | `ordonnanz-server restore --database rehearsal.db --from control.backup.db` | `CP-09` |
| Select an earlier generation | `POST /api/v1/generations/{id}/activate` with write access | `CP-03` |

For a generation change, record the current ID first. Use the target generation ID
in the request path, then read `GET /api/v1/generations/current` again. A missing
generation returns 404. Check the live service separately. A pointer change does
not restore database rows or confirm that a listener restarted.

A restore drill is performed from a verified backup before a release is accepted, not
described in a runbook and hoped for.

## Post-quantum connection policy

An active connection shows **Key exchange** and **Peer authentication**
separately. Hybrid verified means the observed managed exchange completed
with both classical and post-quantum components. A classical authentication
label describes how the server proved its identity. **Unverified** means the
daemon has insufficient evidence for the summary, such as a connection
that has yet to dial its upstream. `ordonnanz status` reports the same
distinctions. [Profile and Settings policy](configuration.md#connection-security-policy).

The daemon also offers hybrid key exchange on HTTPS subscription downloads, bypass and
rule-set downloads, and HTTPS test probes. When the relevant profile requires hybrid
exchange, a classical HTTPS server is refused before the request is sent. With the
default policy, check the fetcher logs for classical or unknown results and the test
probe detail for its handshake group. A URL starting with `http://` explicitly requests
plaintext HTTP and has no HTTPS handshake to verify.

In **Warn**, the Connection, Profile editor and Outbound editor can show
separate guides for known non-hybrid paths. **Don't show this again** hides
only the guide in that section. Go to **Settings → Tips** to show an
individual guide again. The security section of a settings backup includes
the policy and hidden guides. Reset restores the default policy and guide
visibility. An older backup without a security section retains your
current security settings.

Use the daemon logs to see warnings for a configured outbound with a
known non-hybrid path. A TLS or QUIC entry reports the observed group after
a successful authenticated handshake. A hybrid entry describes key exchange.
Server authentication can still use a classical certificate or proof.


## Polkit authorization

The privileged helper authorizes peers before reading any request. On Linux the helper
socket is `/run/ordonnanz/helper.sock` inside a helper-owned `/run/ordonnanz` directory
(mode `0755`); the socket file itself is mode `0666` so an unprivileged per-user daemon can
reach the authorization step. Peer identity is always checked with kernel `SO_PEERCRED`:
a peer whose uid matches the helper's effective uid is trusted; every other peer is checked
with `pkcheck --action-id org.ordonnanz.helper.manage --process <SO_PEERCRED pid>
--allow-user-interaction` from a fixed absolute candidate list (`/usr/bin/pkcheck`, then
`/bin/pkcheck`), never through `PATH`. The shipped action definition is
`packaging/polkit/org.ordonnanz.Helper1.policy` (defaults `auth_admin` / `auth_admin_keep`)
and annotates `org.freedesktop.policykit.owner` with `unix-user:ordonnanz-helper`: the
helper runs as the dedicated non-root `ordonnanz-helper` user, and polkit only lets uid 0,
the same identity, or the action owner call `CheckAuthorization()` for a subject belonging
to another identity (the per-user daemon). Without the action-owner annotation polkit
rejects the check with `NotAuthorized` before showing any authentication prompt.
A successful `pkcheck` approval is remembered for that peer UID in the helper-owned
`/var/lib/ordonnanz-helper/authorized-uids` file (directory mode `0700`, file mode `0600`,
created by systemd `StateDirectory=ordonnanz-helper` and distro package scripts for OpenRC).
The file contains only numeric UIDs; subsequent helper sessions, reconnects, disconnects and
desktop restarts from the same user skip the polkit prompt. An administrator revokes the
remembered approval by removing the file and restarting `ordonnanz-helper`; missing,
corrupt, wrong-owner or group/other-writable trust files are ignored and fall back to a
fresh polkit check. The helper keeps listening after a session `Request::Shutdown` or
client disconnect, tears down all routes/firewall/TUN state, and resets the IPC snapshot
sequence for each new connection.
A missing `pkcheck`, a non-zero exit, or missing peer credentials is an explicit denial: the
helper logs the refusal, replies with the structured `permission_denied` reject reason, and
`ordonnanzd up` maps that denial to exit code `77` with an authorization hint instead of the
generic failure code. There is no setuid helper and no implicit sudo fallback; a system
without polkit uses the documented same-user/root helper fallback (for example running the
helper as the invoking user or as root manually), never an unauthenticated socket path.

## Init units and package install contract

Shipped units live under `packaging/`:

- `packaging/systemd/user/ordonnanzd.service`: user unit, `Type=simple`,
  `ExecStart=/usr/bin/ordonnanzd serve`, `Restart=on-failure`, `RuntimeDirectory=ordonnanz`
  (`0700`) so the control socket lands at `$XDG_RUNTIME_DIR/ordonnanz/control.sock`.
- `packaging/systemd/system/ordonnanz-helper.service`: privileged helper with only
  `CAP_NET_ADMIN` and `CAP_NET_RAW`, a dedicated user/group, `NoNewPrivileges=yes`,
  `ProtectSystem=strict`, `PrivateDevices=no` (it needs `/dev/net/tun`), `RuntimeDirectory`
  `ordonnanz` mode `0755`, `StateDirectory=ordonnanz-helper` mode `0700` for remembered
  peer approvals, and `/run/ordonnanz/helper.sock` as its argument. The helper process
  stays running across disconnect/reconnect sessions. Package install/upgrade scripts
  restart an already-active helper service so protocol changes in a new binary take effect
  immediately; the Ubuntu VM install script does an explicit `systemctl restart` for the
  same reason.
- `packaging/openrc/ordonnanzd` and `packaging/openrc/ordonnanz-helper`: OpenRC scripts
  using `supervisor="supervise-daemon"` with respawn delay/max, `command_user` for the
  dedicated `ordonnanz` and `ordonnanz-helper` users, explicit daemon paths
  (`--socket /run/ordonnanz/daemon/control.sock --profiles-dir /etc/ordonnanz/profiles
  --state-dir /var/lib/ordonnanz --helper-socket /run/ordonnanz/helper.sock`), and shared
  `checkpath` ownership: `/run/ordonnanz` owned `ordonnanz-helper` mode `0755`,
  `/run/ordonnanz/daemon` owned `ordonnanz` mode `0700`, `/var/log/ordonnanz` owned
  `root:ordonnanz` mode `0750`, `/var/lib/ordonnanz` owned `ordonnanz` mode `0700`, and
  `/var/lib/ordonnanz-helper` owned `ordonnanz-helper` mode `0700` for remembered
  approvals. On Alpine the package applies file capabilities
  `cap_net_admin,cap_net_raw+ep` to `/usr/libexec/ordonnanz-helper`; without them the helper
  fails closed with an explicit permission error rather than falling back to root silently.

Package-manager script contract (implemented by the distro package definitions):
create system users/groups `ordonnanz` and `ordonnanz-helper` (no login shell/home);
create `/etc/ordonnanz` (mode `0755`), `/etc/ordonnanz/profiles` (owned `ordonnanz`,
mode `0750`), `/var/lib/ordonnanz` (owned `ordonnanz`, mode `0700`),
`/var/lib/ordonnanz-helper` (owned `ordonnanz-helper`, mode `0700`), and runtime paths from
the init scripts; stop/disable services on removal; keep `/etc/ordonnanz`,
`/var/lib/ordonnanz` and `/var/lib/ordonnanz-helper` on normal removal and delete them on
purge; remove users/groups only when no package-owned data remains; install only the init
system's own files (systemd units for systemd distros, OpenRC scripts for Alpine) plus the
shared polkit policy.

`tests/e2e/init-units.sh` (run by `tests/e2e/docker-linux.sh`) parses the OpenRC scripts,
starts the daemon through the daemon unit's exact `ExecStart` arguments, checks the control
socket mode and status over the CLI, and starts the real helper on a disposable socket
checking its mode `0666`.

## Linux system resolver integration (UI-59)

While a Linux tunnel is active, DNS is captured by the helper's nftables port-53/853
redirect to the daemon's local resolver and the captured tunnel gateway address `10.0.0.1`,
so queries traverse the tunnel link even when the unprivileged daemon does not modify host
resolver settings. The per-user desktop daemon runs without root: changing systemd-resolved,
openresolv/resolvconf or `/etc/resolv.conf` would trigger interactive polkit administrator
prompts on connect and disconnect, so it deliberately reports `packet_capture_only` and
never asks for resolver passwords. A root-run daemon (for example a root service or manual
run) additionally uses provider detection order: systemd-resolved (`resolvectl dns <iface>
10.0.0.1` and `resolvectl domain <iface> ~.`, reverted on teardown, never touching
`/etc/resolv.conf`), then openresolv/resolvconf (entry `ordonnanz.<iface>`, removed on
teardown), then a snapshot-backed plain `/etc/resolv.conf`. The resolver snapshot is written
atomically with mode `0600` to `linux-resolver-state.json` under the daemon state directory
before changes, verified by readback, and restored on disconnect or on the next daemon start
after a crash. A symlinked `/etc/resolv.conf` is refused fail-closed; a root-owned or
unwritable regular file is left untouched and reported as `packet_capture_only`; an external
edit during the session is never clobbered and keeps the snapshot for diagnosis. An
unprivileged daemon discards stale resolver state without running privileged resolver
commands so a stale state file can never block daemon startup. The same lifecycle applies to
`ordonnanzd up` and long-lived `serve --helper-socket` sessions.

In Linux TUN modes the daemon's control-plane outbound copy (used by the Connection/Testing
DNS test, URL/speed tests and a local proxy alongside TUN) receives the same transport
`SO_MARK` as the tunnel dialer once the helper session is active; unmarked sockets would be
routed back into the TUN device and time out. The profile server is resolved once and reused
for the helper permit, driver dialer and control-plane outbound, and the three bring-up
probes (DNS, STUN, TCP canary) run concurrently with their individual timeout so a slow
probe does not multiply the connect delay. A DNS test uses a slightly shorter inner resolver
timeout than the outer test budget so its concrete resolver error is reported.

Linux connections normally work without touching NetworkManager. Because NetworkManager's
connectivity check is bound to the physical interface it cannot leave through the
firewall, so GNOME/KDE may show a question-mark/limited indicator even though the tunnel
works. As an optional alternative, **Settings → Linux desktop** exposes
`connection.linux_networkmanager_connectivity_workaround` (default **off**). When enabled,
the helper temporarily suspends NetworkManager's connectivity check through its D-Bus
`ConnectivityCheckEnabled` property (`busctl`/`dbus-send`/`gdbus`) and stores the previous
enabled state in a mode-0600 marker under `/var/lib/ordonnanz-helper`; NetworkManager then
reports full connectivity automatically for that session. The packaged polkit rule
`/usr/share/polkit-1/rules.d/50-ordonnanz-helper.rules` allows that action only for the
`ordonnanz-helper` user. Teardown restores the previous value, and a helper restart after a
crash recovers from the marker before serving. The option applies on the next connection.
No connectivity-probe destination is added to the firewall allowlist, so the kill switch
and DNS leak protection remain unchanged.

## Linux system proxy (UI-60)

Linux system-proxy mode is enabled only for runtime-detected GNOME-family sessions with
`gsettings` or KDE Plasma sessions with `kwriteconfig`/`kreadconfig`; detection uses
`XDG_CURRENT_DESKTOP` plus tool availability and never compile-time OS alone. The endpoint
`127.0.0.1:<proxy_port>` is applied to GNOME proxy keys (`mode`, HTTP/HTTPS/SOCKS host/port)
or KDE `kioslaverc` `[Proxy Settings]`, verified by readback, and rollback is attempted on
partial failure. The pre-existing non-secret values are snapshot to mode-0600
`linux-system-proxy.json` under the daemon state directory before mutation, restored on
disable/safe close and recovered on the next daemon start after a crash. Existing
`ignore-hosts`/`NoProxyFor` entries and authentication fields are never modified, and
snapshots contain no credentials. Headless sessions, XFCE and other desktop environments
report `connection.system_proxy` unsupported with an actionable detail and use local-proxy
mode or documented `http_proxy`/`https_proxy`/`no_proxy` variables manually.

## Windows system proxy (WIN-07)

Windows system-proxy mode configures the current user's WinINET LAN settings through
`InternetSetOptionW` with `INTERNET_PER_CONN_OPTION_LIST` for HTTP, HTTPS and SOCKS, then
sends WinINET settings-changed and refresh notifications. Before mutation it snapshots
`ProxyEnable`, `ProxyServer`, `ProxyOverride`, `AutoConfigURL`, and the effective
connection flags (including PAC and auto-detect state) to mode-0600
`windows-system-proxy.json` under the daemon state directory; the active session disables
PAC/auto-detect so manual proxy precedence is deterministic, verifies registry readback
and rolls back on partial failure. Disconnect restores the exact previous registry values
and WinINET flags, and the next daemon start recovers a snapshot left by a crash. If
`ProxySettingsPerUser=0` machine-wide policy is set or the policy key is inaccessible,
`connection.system_proxy` is reported unsupported with an actionable detail and no proxy
state is changed; per-user settings are never written over machine-wide policy. The
network map reads the Windows proxy keys including SOCKS entries, and orphan cleanup
clears only stale manual loopback endpoints that match the dead host/port while preserving
PAC/auto-detect state. WinHTTP-only services that ignore WinINET are not redirected; use
their documented WinHTTP configuration or TUN mode when full-device capture is needed.

## Client daemon

{{#include media/monitoring.html}}

`ordonnanzd up` owns tunnel state, the local control API and the probes. With `--profile` it
loads and validates the same JSONC profile `ordonnanz check` reads, selects the VLESS
outbound named by `route.final`, maps it to the real VLESS/REALITY/XHTTP or raw-TCP Vision
connector, marks transport sockets through the privileged helper (the daemon passes the
socket descriptor with `SCM_RIGHTS` over the authenticated helper connection; the helper
verifies it is a socket and applies only the allowlisted `SO_MARK` values, so the
unprivileged daemon needs no `CAP_NET_RAW` or `CAP_NET_ADMIN`), and starts the
smoltcp TCP flow loop plus bounded userspace UDP relay over the helper's TUN descriptor
(nonblocking `AsyncFd` reads and writes). UDP flows map one VLESS UDP association per
IPv4/IPv6 five-tuple with idle expiry and checksummed replies; unsupported UDP shapes drop
fail-closed. With a profile it also binds a loopback DNS resolver (UDP/TCP) fed by the shared
route-aware split DNS pipeline: proxied names resolve through the remote resolver inside the
VLESS tunnel (UDP association for UDP-capable outbounds, or DoH/DoT over VLESS TCP for
TCP-only profiles), while direct-routed names use the system resolver captured
before tunnel changes or a chosen local UDP resolver bound to the physical interface with
`SO_BINDTODEVICE` and a helper direct permit. The helper redirects captured 53/853 traffic to
the split listener with nftables DNAT (without a profile capture stays drop-only). An
imported share-link profile without a DNS section uses `--probe-dns` as the resolver for the
captured pipeline. The resolved server endpoint is pinned after profile validation and used
for the helper permit and the outbound dial, so the tunnel never re-resolves its server
through captured DNS. The helper assigns the TUN address, installs the split default routes
in table `4242`, and adds the policy rules that send marked transport traffic through the
host's physical table. TUN flows follow the active
routing/bypass rules for TCP and UDP through the shared routed flow dialer: direct rules ask
the helper for a per-destination nftables permit and priority-90 `lookup main` policy rule
and bind the direct socket to the physical default-route interface with `SO_BINDTODEVICE`,
reject rules fail closed, domain rules match recently resolved answer IPs through the bounded
domain cache, and applying/bypassing routing rules hot-swaps the live runtime. Raw-TCP VLESS profiles
using `flow = xtls-rprx-vision` carry Vision-framed payloads and use XUDP for UDP
associations. The server must support that mode. Vision requires the raw TCP transport.

`--server` may be omitted when the profile supplies the endpoint; when both are given they
must resolve to the same socket address. Without a profile the daemon stays in probe-only
mode and still exits with code 3. In every mode "connected" means the probes passed: a
failed verification is reported as a failure even if the handshake succeeded. With a
profile, LI-12 reads back effective proxy configuration (environment proxy variables,
`/etc/environment` and `environment.d` files) and fails if automatic proxying is still
configured; LI-11 carries the STUN binding request inside a VLESS UDP association over the
configured XHTTP/TLS stream and compares the observed exit address with the resolved
single-hop server endpoint. LI-13 drives a 1400-byte canary through the TUN/netstack/VLESS
path and verifies that the reply contains the full payload with the same bytes. The echo
server can keep its TCP connection open after sending the reply. LI-4 queries the captured
local resolver (whose upstream is tunneled) for the DNS
identity probe. A missing or failed probe stays inconclusive, never pass, so a profile run
exits 3 unless every invariant has evidence. A REALITY+XHTTP profile can complete with exit
0 and report "connected; every leak invariant passed" when all probes pass and teardown
removes routes and nftables state; the goal acceptance log is recorded in
`docs/goals/connect-reality-xhttp.md`.

### CLI commands and exit codes

`ordonnanz` commands: `check`, `fmt`, `migrate`, `template`, `explain`, `import`,
`paths`, `lsp`, `version`, plus daemon-facing `status [--watch[=SECS]]`, `up [PROFILE]
[--detach|--wait[=SECS]]`, `down [--force]`, `apply <FILE|-> [--dry-run]`, `profile list`,
`route set|list|test`, `dns list|test|status|flush`, `probe`, `logs [--follow] [--since N]`,
`events`, `completions <bash|zsh|fish>` and `tui [--once] [--json] [--interval-ms N]`.
`--json` writes one JSON document and logs/progress stay on stderr. Exit codes follow the
specification: `0` success, `1` runtime failure, `64` usage error (clap help/version still
exit `0`), `69` daemon unavailable, `77` missing privilege/denied peer, `78` invalid
configuration.

`ordonnanz tui` opens the interactive terminal dashboard on Linux, macOS and Windows
terminals (pure-Rust `ratatui` + `crossterm`, alternate screen and raw input, nothing is
printed when stdin/stdout are not a real terminal). Tabs are Dashboard (state, profile,
traffic, DNS), Profiles, Connections and Logs; the footer shows the active keys and `?`
opens the shortcut help modal. Default keys are `q` quit, `?` help, `r` refresh, `d`
details, `Tab` / `Shift+Tab` or `1`–`4` switch tabs, `Enter` activates the selected profile
(Dashboard toggles the connection) and `Space` connects or disconnects; `Ctrl+C` always
quits. Up/Down arrows move the selection and Left/Right arrows switch tabs as fixed
terminal navigation on every OS (they still work when configurable shortcuts are off,
unbound or rebound, and modified combinations such as Option+arrow are left to the
terminal). With **Enable Vim-style terminal keys** on (default), `j`/`k` move down/up,
`h`/`l` switch to the previous/next tab, `g` jumps to the first (Dashboard) tab and `G`
(`Shift+G`) jumps to the last (Logs) tab. Connect, disconnect and profile activation open a
confirmation modal first (`Enter`/`y` confirms, `Esc`/`n` cancels); `d` opens a details
modal for the selected profile or connection; action results and failures open a
dismissible message modal. A modal owns the keyboard while open so background tab shortcuts
do not fire behind it. These terminal bindings and the desktop bindings live in the daemon
`shortcuts` settings section (overrides only; each OS resolves its own defaults) and are
edited in the desktop app under **Settings → Shortcuts** (toggle shortcuts, hints or Vim
keys, rebind, clear, reset, conflict warnings). The same settings page and the desktop
`F1` help overlay show the complete searchable shortcut directory for the desktop app,
every page and the terminal; each desktop page also has scoped section and action shortcuts
plus an **Element shortcuts** key (`F2` by default) that temporarily labels every visible
control so any button, tab, switch or field can be reached from the keyboard. `--once`
prints one plain snapshot and `--json` prints one JSON snapshot for scripts and tests.

### Daemon state and recovery

`ordonnanzd serve --state-dir DIR` (default `$XDG_STATE_HOME/ordonnanz`) keeps durable state in
`daemon-state.json` (mode `0600`, written atomically via a temp file). The document contains
the control status, the `ProfileStore` (profiles, active pointer and rollback history), loaded
`SubscriptionGroup` records, logs/events, the `EventLog` (records + cumulative counters),
applied config generation/document, mirrored `EventLog` records and exported metric samples.
Per-flow tracing spans (at most 512 completed; active bounded by flow limits), recent flow
history and per-app session aggregates are process-local and are not persisted across
restart; executable paths and process names stay out of routing logs, event logs and
`daemon-state.json`. On startup the daemon syncs
`--profiles-dir` files into the `ProfileStore` (canonical VLESS profiles map to `vless`
entries with the `uuid` credential reference), loads subscription groups from the state or a
`subscriptions.json` seed, restores metrics and the event log, and rebuilds the active runtime
snapshot (router + DNS pipeline) from the active profile file at its persisted generation. A
profile that disappeared or became invalid leaves the daemon in `error` state with the
recovery failure recorded and routes unavailable (fail-closed); corrupt state is copied to
`daemon-state.corrupt.json` and replaced with a fresh idle state with a recovery log entry.

`POST /v1/up` with `wait: false` validates and loads the profile synchronously, records
`starting`, and completes proxy/tunnel activation in the background. Slow OS operations
(such as macOS `networksetup` proxy application for the active default-route service, with
bounded parallel endpoint workers) run outside the daemon state lock, so `/v1/status`,
profiles, logs and streams stay responsive while connecting; the client polls `starting` ->
`active`/error. `POST /v1/down` records `stopping` while resources are torn down outside the
lock and then persists `idle`. The desktop header shows the live core state, active profile
and generation on every screen, and the Connection screen reports the same phase end to end.

A persisted active macOS system-proxy session cannot restore its in-memory OS proxy snapshot
across a daemon restart: startup clears only proxy endpoints pointing at the configured local
listener, clears the recovered runtime and leaves state `error` so the profile must reconnect.

### Daemon control socket

`ordonnanzd serve [--socket PATH] [--profiles-dir DIR] [--helper-socket PATH] [--ne-socket PATH] [--no-os-proxy]` owns the local control socket
(default `$XDG_RUNTIME_DIR/ordonnanz/control.sock`), creates it with mode `0600`, and refuses
any peer whose kernel-reported uid differs from the daemon's effective uid (`SO_PEERCRED` on
Linux, `getpeereid` on macOS). Requests are HTTP/1.1 with JSON bodies under `/v1`; errors
use one envelope `{"error":{"code":"EPRIV","message":"...","hint":"...","exit":77}}`
and the CLI maps `exit` straight to its process status (69 daemon unavailable, 77 denied,
78 invalid configuration).

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/v1/status` | state, optional startup stage, profile, since, bytes, resolver, last exit reason, last connected profile, generation |
| POST | `/v1/up` | `{profile?, wait?}` activate a validated profile runtime |
| POST | `/v1/down` | `{force?}` tear the active runtime down |
| POST | `/v1/apply` | `{config, dry_run}` validate/diff and optionally apply a config document |
| GET | `/v1/profiles` | profile list with active/valid/group/outbound status |
| GET | `/v1/profiles/groups` | profile groups with member counts |
| POST | `/v1/profiles/groups` | `{name}` create an empty profile group |
| POST | `/v1/profiles/{name}/group` | `{name}` assign a profile to a group |
| POST | `/v1/profiles/import` | `{source, name?}` import a share link or JSONC config with losses/diagnostics |
| POST | `/v1/profiles/check` | `{source}` validate a JSONC config document |
| GET | `/v1/profiles/{name}/export?format=link\|config` | export a profile as share link or config text |
| GET | `/v1/routes/resolve?target=&network=&port=` | matched rule, outbound, stage and generation |
| GET | `/v1/network/map` | live OS interfaces, routes, DNS and system proxy map plus detected third-party VPN/proxy software, conflict warnings and orphan leftovers |
| POST | `/v1/network/orphans/cleanup` | recheck and clean the exact orphan findings selected by the user |
| GET | `/v1/import/sources` | detected importable VPN/proxy client data sources with per-profile importable/skipped detail |
| POST | `/v1/import/clients` | `{source_id, profile_ids?, delete_source?}` import profiles from a detected client source; opt-in source-file deletion for standalone profile files only |
| GET | `/v1/routing/bypass/catalog` | built-in bypass presets and accepted input formats |
| POST | `/v1/routing/bypass` | `{preset?|source?, base_config?, apply?, allow_private?}` synchronously download, expand and optionally apply a bypass profile |
| POST | `/v1/routing/bypass/jobs` | start a background bypass download/apply job and return its initial progress |
| GET | `/v1/routing/bypass/jobs/{id}` | poll bypass job stage, progress, downloaded files/bytes, result or error |
| GET | `/v1/dns` | selected remote/local preferences, resolver options, servers with `local`/`tunnel` paths, effective local/remote/final tags, DNS rules, cache entries, `udp_dns_available` and `encrypted_dns_fallback` |
| POST | `/v1/dns/preferences` | `{remote?, local?}` validate and persist DNS resolver choices; reconnects an active tunnel to rebuild its split DNS path |
| POST | `/v1/dns/flush` | drop cached entries |
| POST | `/v1/dns/probe` | probe public Cloudflare/Quad9/Google DoH/DoT endpoints through the active outbound and report which answer |
| POST | `/v1/probe` | `{timeout_secs?}` probe results |
| GET | `/v1/logs?follow=&since=` | NDJSON app/core log entries |
| GET | `/v1/routing/logs?since=` | NDJSON routing/connection log entries (router, inbound, outbound, dns, connection) |
| GET | `/v1/events` | NDJSON state-change events (mirrored into the persisted monitoring EventLog) |
| GET | `/v1/subscriptions` | subscriptions with status, interval, filters, profile ids and redacted errors |
| POST | `/v1/subscriptions` | `{name, url, interval_secs?, enabled?, allow_private?, filters?}` add a subscription |
| PUT | `/v1/subscriptions/{name}` | update interval, enabled, filters, allow_private or URL (resets feed state) |
| DELETE | `/v1/subscriptions/{name}` | delete a subscription and its profiles |
| POST | `/v1/subscriptions/{name}/update` | fetch and reconcile now (filters, ETag/304, bounded time/size) |
| POST | `/v1/subscriptions/{name}/cancel` | cancel an in-flight update |

| GET/PUT | `/v1/settings` | typed persisted settings document (appearance, locale, window, connection, testing, subscriptions, logging, integrations, updates) and capability flags |
| POST | `/v1/settings/reset` | reset settings to defaults |
| GET | `/v1/settings/backup` | portable plain settings backup with secrets excluded by default |
| POST | `/v1/settings/backup` | `{sections?, passphrase?, include_secrets?}` export selected sections (including HWID/custom secret params only when `include_secrets` is true), plain (schema 1) or passphrase-encrypted (schema 2) |
| POST | `/v1/settings/restore` | validate and restore a plain or encrypted settings backup atomically; applies only included sections, restores included secret values, and keeps local secrets when the backup did not include them |
| GET | `/v1/settings/capabilities` | honest supported/unsupported feature flags |
| GET | `/v1/system/monitoring` | storage/config footprint with exact paths and per-component CPU/RAM/disk/GPU measurements |
| GET | `/v1/routing/config` | persisted applied routing/configuration document and generation |

Typed settings reject unknown fields and invalid values with `EINVAL` (exit 64) without
changing the previous document. Secret fields (subscription HWID/custom parameters) are
never logged. Backups include them only when the caller explicitly sets
`include_secrets: true` (Settings -> Backup & restore -> **Include secrets in backup**);
without that flag secrets are cleared from the backup and restore preserves the current
local secret values. Backups that include secrets record `include_secrets: true` and restore
those values (including empty values) instead of preserving local ones. Plain backups with
secrets are readable by anyone with the file; encrypt them with a passphrase or keep them
private.
Backup section selection validates known keys (unknown keys fail with `EINVAL`); omitted
sections keep their current values on restore. The `connection.private_direct`
setting defaults to enabled. A connection settings backup can restore an explicit
true or false value. If that field is absent, restore keeps the current choice.
Encrypted backups use schema version 2,
ChaCha20-Poly1305 authenticated encryption, PBKDF2-HMAC-SHA256 with 120000 iterations, a
random 16-byte salt and 12-byte nonce; passphrases require at least 8 characters, are never
stored or logged, and wrong passphrases or tampered ciphertext fail closed with a generic
`EINVAL`. `GET /v1/system/monitoring` is read-only, reads only metadata and standard OS
process tables (Unix `ps`/`/proc`, native Windows process APIs), and reports unavailable
disk/GPU counters as null with collector notes instead of estimating.

| GET | `/v1/traffic` | live lifetime/session traffic snapshot, rates derived from incremental flow deltas, and active connection count |
| GET | `/v1/traffic/usage` | session/lifetime totals, lifetime per-profile usage and monthly per-profile breakdown |
| GET | `/v1/connections` | live flow table snapshot with bounded recent flows, outcome summaries and per-app session usage |
| GET | `/v1/stream/status` | NDJSON status stream (bounded `interval_ms`, optional `limit`) |
| GET | `/v1/stream/logs?since=&follow=` | NDJSON log stream with replay/follow |
| GET | `/v1/stream/events?since=&follow=` | NDJSON event stream with replay/follow |
| GET | `/v1/stream/traffic` | NDJSON traffic samples with computed rates |
| GET | `/v1/stream/connections` | NDJSON connection table snapshots |
| GET | `/v1/spans` | bounded per-flow tracing spans with optional flow metadata (process-local, no payloads; active + completed sorted by public flow id) |
| GET | `/v1/stream/spans` | NDJSON span snapshot stream (bounded `interval_ms`, optional `limit`) |
| GET | `/v1/tests` | network test job list and concurrency |
| POST | `/v1/tests` | queue `url`/`latency`/`exit_ip`/`speed`/`services`/`compound` test |
| GET | `/v1/tests/{id}` | one network test job with result/service statuses |
| POST | `/v1/tests/{id}/cancel` | cancel queued or running test |
| POST | `/v1/outbounds/test` | timed daemon-side DNS + TCP reachability check for an outbound server and port |

| GET | `/v1/routes/trace` | full route trace: matches, counters, final decision and generation |
| POST | `/v1/dns/query` | `{name, qtype?}` resolve through the active route-aware split DNS pipeline and report route, resolver, path and latency |

DNS preferences are stored in daemon state (`dns_preferences`) and applied whenever a profile
is loaded or reloaded. `POST /v1/dns/preferences` accepts `remote` (`auto`, Cloudflare/Quad9/
Google DoH, DoT or UDP) and `local` (`system` or Cloudflare/Quad9/Google UDP); unknown ids and
plain UDP remote presets on TCP-only outbounds fail with `EINVAL`. If a tunnel is active the
daemon reconnects it so the local resolver permits and split DNS listener are rebuilt.

While `/v1/status` reports `state: starting`, `startup_stage` identifies the current
operation. Tunnel stages include `server` for address resolution, `resolver` for
local DNS setup and `routes` for network setup. During macOS helper checks,
`dns_reply` and `server_reply` identify the check still pending after the other
has finished. The field is omitted outside startup. Pollers may miss brief stages.

DNS cache status and flush operate on the active runtime pipeline cache. The
resolver releases the cache lock while waiting for an upstream, so another
lookup can finish independently. Flushing also prevents requests already in
flight from restoring pre-flush cache entries. `/v1/dns/query`
returns `ok`, `blocked` or `error` with answers, source, server, remaining cache entries,
`route_outbound`, `route_rule`, `route_stage`, `resolver_address`, `resolver_path` (`local`,
`tunnel` or `blocked`) and `latency_ms`, so a query can be compared with the routing decision
that live TUN traffic would take.

| GET | `/v1/proxy` | local mixed HTTP/SOCKS5 inbound status and active configured mode |

Connection modes are `tun` (TUN only), `tun+system-proxy` (TUN + system proxy),
`tun+local-proxy` (TUN + local mixed proxy), `system-proxy` (proxy only: local mixed proxy +
OS proxy), `local-proxy` (local mixed listener only) and `optimizer` (Optimizer only: no VPN
profile or server; TUN capture routes every flow directly while local DNS optimization and
packet priority stay active). The daemon starts the tunnel only for TUN and optimizer modes,
the local mixed listener only for proxy modes and OS proxy settings only for OS-proxy modes.
Optimizer mode never dials a VPN outbound and refuses a profile endpoint. Changing TUN or
optimizer participation while a session is active is refused with `EINVAL` (disconnect first);
proxy-only mode changes apply to the active session.

On macOS, OS-proxy modes also apply HTTP, HTTPS and SOCKS proxy settings to all
`networksetup` services pointing at `127.0.0.1:<proxy_port>` and restore the captured
per-service snapshot on disconnect, settings change or teardown (pass `--no-os-proxy` to
keep tests/manual runs from touching host settings). Other platforms report the capability
as unimplemented while still exposing the local mixed inbound in proxy modes.

Application attribution is best-effort and local-only: macOS uses libproc socket/process
tables and Linux uses `/proc` socket/process tables on a bounded background worker, and
`GET /v1/settings/capabilities` reports `visibility.app_attribution` honestly for the
current platform. Flows begin as `pending` and become `resolved` with app name, full
executable path, bundle id where known and PID, or stay `unknown`/`unsupported` without a
guess when a socket is missing, hidden, permission-denied or belongs to the daemon, helper
or desktop host. `/v1/connections` includes bounded per-app session usage; a slow lookup
never blocks flow admission and already-metered bytes move to the resolved app exactly once.
The desktop Connections screen presents that snapshot with scope labels for live active
counts and rates, session-scoped counts/bytes and lifetime totals, an outcome summary table,
a bounded per-app usage table, active flows and bounded recent closed/blocked flows with
attribution state, ingress, endpoints, domain, decision/outbound, rule/stage, byte counters,
age and close reason; older daemon payloads without the additive fields show explicit
unavailable states instead of invented values. Connections and Routing System share one
pure search model: whitespace-separated AND tokens match `tcp`/`udp`, `direct`/`proxy`/`blocked`,
IP literals or IPv4/IPv6 CIDR prefixes, and case-insensitive domain, app name/path, outbound,
rule index/stage or close-reason text (case-insensitive, metadata only, no payloads/secrets).
Connections shows matched/total flow counts and active tokens with reset on zero matches;
Routing System shows the network overview as a pan/zoom flow-chart canvas of DOM nodes and
SVG edges (Device & apps -> TUN/Local proxy/OS proxy -> Routing Core -> Direct/Tunnel/Blocked
outcomes -> Internet/OS network) with active/configured/inactive/blocking states, edge labels,
zoom/fit/reset controls, keyboard focus/selection and drag/arrow-key panning; a closed-by-
default table view exposes equivalent nodes, edges and rule matchers. It highlights matching
rules, capture layers and outcome lanes, states when live flow filtering is unavailable with
the core offline while saved-rule and OS-map search remain available, and opens Connections
with the filter applied (`#connections?q=...`).

The local mixed proxy listens on the configured `connection.proxy_port` (default `2090`,
loopback by default, `0.0.0.0` only when `allow_lan` is enabled) while a profile is active in
any mode that uses the local proxy (`local-proxy`, `system-proxy`, `tun+local-proxy`,
`tun+system-proxy`). It supports SOCKS5 TCP CONNECT and HTTP CONNECT/plain `http://`
forwarding and follows the active route decisions (direct/reject/proxy); unsupported methods
fail closed.

Network tests normally use the active VLESS outbound with bounded timeout and cancellation.
For a standalone check, send `POST /v1/tests` with
`{"kind":"url","profile":"work","url":"https://example.com/","timeout_secs":10}`.
Use a saved profile name. While idle this opens only a test stream without enabling
system routing. While connected the name must match the active profile. There is
no direct fallback. A missing profile, transition or pending cleanup can prevent the test.

URL tests send a GET including the query string. Avoid secrets in the address.
HTTPS verifies the server against system roots. The result reports `connect_ms`
through submission of the profile stream request (TCP ping, not ICMP),
`latency_ms` through the final HTTP headers and `status_code`. Responses from 200
through 399 pass. Redirects are not followed. The separate `ping` job measures
stream setup only.

The `tcp_download` and `tcp_upload` jobs each send one request through the profile
and measure up to 4 KiB. A 2xx response must carry the download sample or
acknowledge the upload. The defaults use HTTPS. For an API request, supply an
HTTP or HTTPS `url` to choose another endpoint.

The `udp_download` and `udp_upload` jobs each send three probes and pass on the
first matching reply. The default sends padded STUN requests through the
profile's UDP association to `stun.l.google.com:19302`. A custom
`udp://host:port` endpoint must echo the payload. The reply window is two
seconds after sending the probes, within the overall job timeout. A test with
no matching reply reports **Unknown**. The displayed rates describe the short
TCP transfer or UDP round-trip sample.

DNS tests resolve through the active profile's DNS pipeline and fall back to a
tunneled public resolver (`1.1.1.1:53`) when no resolver rule or final resolver is
configured.

Subscription URLs are stored only in the owner-only daemon state and are never returned,
logged or included in errors. Private/loopback destinations are rejected unless
`allow_private` is set; redirects are disabled and responses are capped at 2 MiB. A
background scheduler checks enabled subscriptions every 30 seconds against their interval.

Subscription bodies may be the daemon JSON `{ "profiles": [...] }` document, a JSON array
of profile objects or share links, or plain/base64-encoded newline-separated share links
(`vless://`, `trojan://`, `ss://`, `vmess://`, `hysteria2://`). Each subscription owns a
profile group with the same name. Share-link configs are validated through the config
importer and materialized under `<state-dir>/subscription-profiles/` (owner-only) so the
profiles endpoint and daemon activation can load them; providers whose config the daemon
cannot run yet remain listed in their group with an explicit diagnostic instead of being
silently dropped or reported as runnable. Deleting a subscription removes its profiles and
materialized configs.

CLI clients: `ordonnanz status`, `up`, `down`, `apply`, `profile list`, `route test`,
`dns status`, `dns flush`, `probe`, `logs` and `events` accept `--socket PATH`.

When `serve` is given `--helper-socket`, `POST /v1/up` runs the Linux helper/TUN/resolver/
probe lifecycle: the runtime is reported `active` only after every leak invariant passes,
and any failure tears the machine down and returns `ETUNNEL` with the state left
`error` and a redacted reason. When probe flags are omitted, `serve` uses its built-in DNS, STUN and
TCP echo destinations, canary domain and 15-second timeout. Explicit flags can override
these settings. The probes check DNS, observed egress and TCP reachability for the
session. Network operators can still identify or block tunnel traffic after these
checks pass.

On macOS with a signed Network Extension, `serve --ne-socket PATH` binds an owner-only
IPC socket (refusing to replace regular files or another live server) and serves one
provider session. The provider sends `Start` with an optional profile name; the daemon
activates the profile, resolves and pins the VLESS outbound server before tunnel routes
exist, and replies `Ack` with that server IP so the provider can exclude it from the tunnel.
Framed IP packets then flow through the userspace TCP terminator and intercepted IPv4 UDP
port-53 DNS queries resolve through the active DNS pipeline/VLESS UDP upstream. `Stop`,
provider disconnect or `POST /v1/down` closes the session and tears daemon state down.
Native NE mode skips OS system-proxy and local mixed-proxy startup. The shared UDP relay
handles general IPv4/IPv6 datagrams while intercepted IPv4 DNS still uses the active DNS
pipeline; IPv4/IPv6 TCP is also terminated, while fragmentation, IPv6 extension headers and
batching remain open. The provider claims the IPv6 default route so unsupported IPv6 traffic
fails closed. Live
signed-extension smoke requires Developer ID signing/provisioning documented in
`desktop-distribution.md`.

Without `--helper-socket` or `--ne-socket`, `serve` runs the control-plane routing/DNS
runtime only; on non-Linux hosts helper/TUN mode fails closed with `ETUNNEL` instead of
pretending to tunnel. An active tunnel is never recovered automatically after restart.

## Logs and secrets

No log line, error message or crash report contains key material, a password or a UUID.
`ordonnanz_observe::redaction` masks credential fields (tokens, secrets, passwords, cookies,
authorization and CSRF headers), UUIDs, long hex/base64 token material and PEM private-key
blocks, and `scan` reports residual patterns; the CLI, daemon and server error paths pass
their messages through it. `tests/fixtures/logs/redaction.json` pins synthetic secret cases
and asserts that redacted output scans clean.

Routing logs are a separate stream from the app/core `/v1/logs` feed. When a profile is
activated the daemon clears the previous session's routing entries and records session
lifecycle lines plus live traffic lines from the local mixed proxy, the TUN flow observer
(TCP/UDP dial and close events) and DNS resolution paths. Each `RoutingLogEntry` has `at`,
`level`, `category` (`router`, `inbound`, `outbound`, `dns` or `connection`) and a redacted
`message`. The store keeps the newest 2048 entries in memory and persists them with daemon
state on lifecycle writes; messages never contain request bodies, payload bytes, URLs with
paths, credentials or raw DNS query packets.
