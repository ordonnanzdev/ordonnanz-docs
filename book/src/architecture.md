# Architecture

## Shape

{{#include media/layers.html}}

One workspace, dependencies pointing inward:

```text
core <- protocols <- transport
  ^         ^            ^
  +----- route ----------+
  |         |            |
client-core server-core  dns
      \        |        /
       \       |       /
        config, control, observe, ipc, platform
                     |
                    apps
```

- A codec sees bytes, a target and credentials. It never sees a routing decision.
- Client and server cores never depend on each other; shared behaviour moves down a layer.
- Only apps choose a concrete platform implementation.
- Crate code never reads the environment, which keeps tests hermetic.

`cargo xtask check` proves the crate-level edges and scans for environment reads. Module
level imports are a review rule.

## Runtime model

One multi-threaded tokio runtime, bounded channels for backpressure, immutable snapshots
published through `arc-swap`, and a privilege split where a small helper owns the TUN device,
routes, firewall rules and DNS capture while everything that parses untrusted bytes runs
unprivileged.

## TLS and REALITY ClientHello

ADR-0012 replaced the TLS deferral in ADR-0007 with a client-only pure-Rust TLS 1.3
implementation in `ordonnanz-transport::tls`. `tls::hello` builds browser-shaped
ClientHellos for the Chrome, Firefox and Safari fingerprint profiles; every profile places
the hybrid `X25519MLKEM768` key share before the optional `X25519` share because REALITY
servers since v26.9.9 reject classical-only hellos. Under REALITY the session ID is sealed
from X25519(standalone key share, `pbk`) with `Hello.random[..20]` under info `REALITY`,
matching the reference offset-39 layout. `tls::handshake` runs the RFC 8446 client
handshake (hybrid or X25519 key exchange, AES-128-GCM/SHA-256, AES-256-GCM/SHA-384 or
ChaCha20-Poly1305/SHA-256 records, CertificateVerify and Finished checks) with a pluggable
certificate verifier; `RealityVerifier` checks the HMAC-SHA512 certificate signature and,
when `pqv` is configured, the ML-DSA-65 extension over the REALITY transcript. The returned
`TlsClientStream` implements `AsyncRead`/`AsyncWrite`. `ordonnanz-client-core::outbound`
composes this with XHTTP stream-one and the VLESS request/response headers into a client
outbound stream over raw TCP or XHTTP; the daemon pins the resolved single-hop endpoint,
runs the flow loop over the helper TUN descriptor, and sends the DNS resolver upstream and
STUN probe through VLESS associations. Golden fixtures live in `tests/fixtures/tls/` and
loopback tests run against OpenSSL and in-process mock servers. For ordinary VLESS TLS,
it matches an exact certificate
against its configured SHA-256 fingerprint and verifies CertificateVerify using the
certificate key. Ordinary TLS also supports ML-DSA-65 for that proof of possession.
See the [TLS signature scheme registry](https://www.iana.org/assignments/tls-parameters/)
and [ML-DSA X.509 encoding](https://www.rfc-editor.org/rfc/rfc9881.html).
ADR-0015 records the structural Xray/REALITY interop checks
and the accepted ClientHello byte differences (ECH/extra GREASE extensions and per-connection
randomness/key shares).

The TLS 1.3 server API takes a DER certificate chain and its signing credential. It
supports Ed25519, P-256 and ML-DSA-65 and selects a hybrid share when the client sends
one. A listener can require hybrid exchange. The library hands off the stream only
after it verifies the client's Finished message. Trojan listeners can use this API
with their configured certificate or REALITY credentials. REALITY forwards
unauthenticated input to the listener's explicitly configured fallback.
It handles full handshakes with offered key shares. [TLS 1.3 handshake messages](https://www.rfc-editor.org/rfc/rfc8446.html#section-4)

### Post-quantum key exchange and peer identity

A peer can record encrypted traffic today and keep it for a future attempt to recover
the session keys. Hybrid key exchange combines classical and post-quantum algorithms
when creating those keys. The TLS client already offers X25519MLKEM768. The protection
of a particular session depends on the group that both peers actually use. A REALITY TLS
profile can require the hybrid group before sending application data. Peer identity has its
own check, including the ML-DSA-65 extension when configured. The daemon reports those
observations separately for each outbound. See
[operating guidance](operations.md#post-quantum-connection-policy).

For QUIC and daemon HTTPS, ADR-0027 selects a rustls key exchange group backed by the
same ML-KEM implementation. Certificates still use the existing verification paths.
QUIC and the daemon's fetchers observe the group inside the connector that completed
the handshake. The HTTPS probe reports its own TLS group separately from the outer
tunnel's group.

## XHTTP framing

`ordonnanz-transport::xhttp` holds the stream-one framing the REALITY profile uses.
`XhttpConfig` normalizes the path, parses the padding range (default `100-1000`, a zero
upper bound falls back to the default as in Xray) and resolves `auto` to `stream-one` under
REALITY. Under REALITY/TLS the client opens stream-one over HTTP/2 through
`H2Session::open`. The request uses the normalized XHTTP path and derives
`:authority` from the host override or TLS/REALITY server name. HTTP/2 flow
control applies to the upload and download bodies. Plaintext
non-TLS XHTTP keeps the HTTP/1.1 chunked path (`stream_one_request_head`,
`stream_one_response_head`, `ChunkedDecoder`). `validate_stream_one_request` checks method,
path and padding the same way the reference server does. The codec is tested against
`tests/fixtures/xhttp/stream-one.json`; ADR-0015 records the Xray interop/live acceptance
evidence.

### Connection reuse

Routing runs before `connector::connect_pooled`. For VLESS over TLS and XHTTP
stream-one, `XhttpPool` matches the exit tag, routing generation and full
connector configuration. The routed TUN, single-profile dialer, local proxy
and live update worker each own their cache. One-off worker health checks
open fresh connections. Direct, rejected and UDP flows bypass this pool.

A dialer retains up to four transports for reuse. Entries stop qualifying
30 seconds after creation. Each transport admits up to eight simultaneous
streams for reuse, subject to a lower limit advertised by the HTTP/2 peer.
If no matching transport has room, the connector can establish a fresh one.
Each target gets a separate VLESS request. Active streams retain the shared
driver after cache eviction. Retirement only affects admission of new
streams. It does not rotate keys on an active stream. Closing one stream leaves its siblings running.

The desktop [service test](desktop.md#reading-the-results) has a separate
cache for up to four idle HTTPS connections per tunnel. It matches the
catalogue host, connector configuration and routing generation. A fresh
`HEAD /` request measures the current response on each run. Reuse ends after 20 seconds
idle or 30 seconds from HTTPS setup, whichever comes first. Returning a
connection resets only the idle timer. An in-flight test can finish within
its timeout. The next test opens a new connection on demand with TLS session
resumption disabled so the server certificate is verified again. If a reused request fails or stalls for
two seconds, the daemon can retry once on a new verified connection within
the original timeout. [Direct comparisons](desktop.md#service-routes)
open separate connections on both paths.

## WebSocket framing

`ordonnanz-transport::ws` implements RFC 6455 upgrades and binary framing over any
`AsyncRead + AsyncWrite + Unpin` stream (TCP or the TLS 1.3 stream). Clients mask every
frame with a fresh 32-bit key from `getrandom`; servers reject unmasked client frames and
clients reject masked server frames. Control frames (ping, pong, close) are handled in the
data path and fragmented or oversized control frames are refused; data frames support the
7-bit, 16-bit and 64-bit length encodings with a 16 MiB payload cap. Xray's early-data
trick is supported: when the first write fits `WsConfig::early_data` (default 2560, max
8192 bytes) the client sends it base64url-no-padding in `Sec-WebSocket-Protocol` and the
server echoes that header and queues the decoded bytes before the first frame; a server that
does not echo the header fails the handshake closed instead of losing the first bytes.
Handshake vectors and early-data encoding are pinned in
`tests/fixtures/transports/ws-handshake.json`; the reference-client interop run against
Xray remains open.

## HTTPUpgrade framing

`ordonnanz-transport::httpupgrade` implements the bare HTTP/1.1 upgrade transport: a
`GET` request with `Connection: Upgrade`, `Upgrade: websocket`, `Sec-WebSocket-Key` and
`Sec-WebSocket-Version: 13`; the server answers `101 Switching Protocols` with the matching
`Sec-WebSocket-Accept` when a key was sent, then both sides exchange raw protocol bytes with
no WebSocket framing. Request and response heads are read byte-by-byte so bytes following
the handshake are never over-read. Path and Host validation match the reference server; a
nonzero `early_data` threshold sends the first write immediately after the request head,
before the client reads the 101 response. Vectors are pinned in
`tests/fixtures/transports/httpupgrade.json`.

## Binary rule-set importers

`ordonnanz-route::ruleset` imports binary rule-set containers into the native
`RuleSetCatalog`: `insert_srs` decodes sing-box SRS v1–5 (`SRS` magic, zlib stream,
LEB128 rule count, default rules with domain succinct-matcher, keyword and `ipset` CIDR
items ended by `0xFF`/invert; regex expressions compile into bounded patterns, while
unsupported rule items such as logical rules, ports/processes, source CIDRs or invert fail
with a named error). `insert_geosite_dat` and `insert_geoip_dat` (plus per-tag variants)
decode Xray protobuf `GeoSiteList` and `GeoIPList`, converting Substr/Regex/Domain/Full
domain kinds, `@attr`/`@!attr` filters and IPv4/IPv6 CIDRs.

`insert_ordr` verifies legacy v1 Ed25519 signatures over the SHA-256 payload
digest. `insert_ordr_v2` requires both independently trusted public keys and
verifies Ed25519 and ML-DSA-65 over the v2 header followed by the same payload
digest. The common payload carries CBOR metadata, domains, suffixes, keywords
and CIDR ranges. The catalog records the verified signature version alongside
freshness metadata. A JSON sidecar supplies provenance claims. The catalog
sets verification status only after checking a container's signatures.

When publishing a v2 rule-set, provision the two public keys through a trusted
channel and keep the signing keys with the publisher. Use `sign_ordr_v2` on
the encoded payload. Use the v2 import entry point when you need both
signatures to be required. Older v1 rule-sets still verify through the legacy
import entry point and report a legacy verification warning.

Fixtures live in `tests/fixtures/rulesets/binary/`. Tests cover malformed
containers, unsupported rules, wrong keys and tampering in either signature.

## gRPC transport

`ordonnanz-transport::grpc` implements gRPC transport framing (`T-03`): Xray service-name
normalization and `/{service}/Tun` or `/{service}/TunMulti` paths (custom absolute paths
split by `|` and escaped with `url.PathEscape` rules), `Hunk`/`MultiHunk` protobuf
encoding, gRPC frame headers (`0 | length(4 BE) | protobuf`) with compressed-flag
rejection, message and buffer limits, and a streaming `FrameDecoder`. `GrpcConfig`
configures service name, multi mode, optional HTTP/2 initial stream/connection window,
maximum message and buffer sizes and user agent. `connect`/`accept` run real `h2` HTTP/2
bidirectional streams over any `AsyncRead + AsyncWrite` transport (including the TLS 1.3
client stream with `h2` ALPN): sends reserve and wait for flow-control capacity in
bounded chunks, receives release capacity after buffering, and validate POST paths and
`application/grpc` content types. `send_hunk`/`recv_hunk` and
`send_multi_hunk`/`recv_multi_hunk` carry the two services. Path cases and frame bytes
are pinned in `tests/fixtures/transports/grpc.json`; loopback HTTP/2 tests cover both
services including a 200 KB payload over a 16 KB initial window, and malformed frames,
invalid paths and configuration limits are tested directly. Live Xray interop is not yet
run.

## VMess AEAD

`ordonnanz-protocols::vmess` implements VMess AEAD request and response framing. Auth IDs
are a single AES-128 block over `timestamp(8 BE) | random(4) | crc32(4)` under
`KDF16(cmdKey, "AES Auth ID Encryption")`; servers reject negative timestamps, ±120 second
skew and replayed auth IDs for 120 seconds. The request envelope is auth ID, sealed 18-byte
length, 8-byte connection nonce and sealed inner header, using AES-128-GCM with the nested
HMAC-SHA256 KDF and the auth ID as associated data. The inner header carries the version,
body IV/key, response auth byte, option, padding/security nibble, command, SOCKS5 target
(unless Mux), padding and FNV1a checksum. Response headers use response keys derived by
SHA-256 from the request body key/IV and seal a length plus `{response_auth, option, 0, 0}`;
body chunks are length-prefixed with a 2^14 byte cap and `0x0000` terminator. Vectors from
an independent Go implementation (KDF, auth ID, sealed request and response headers) are
pinned in `tests/fixtures/vmess/aead.json`.

## macOS platform backend

`ordonnanz-platform::macos` provides the macOS backend behind the `Platform` seam:
`UtunDevice` opens a `utun` kernel-control interface, strips/prepends the 4-byte
address-family header on packet I/O and sets the MTU; `MacosNetwork` issues
`route`/`ifconfig`/`networksetup`/`pfctl` actions; `MacosPlatform` implements
`install_drop_rule` (PF anchor `ordonnanz` blocking all traffic except lo0, the tunnel
interface and permit endpoints), `apply_routes` (family default routes plus an IPv6
blackhole under `Ipv6Policy::Block`), `install_dns_capture` (port 53 only; other ports need
a signed Network Extension), permits and teardown with the drop rule retained. Command
construction is unit-tested through an injected runner. The privileged utun test is
`#[ignore]` and requires root on macOS (`cargo test -p ordonnanz-platform -- macos --ignored`).
The command-backed backend is wired to the macOS privileged `ordonnanz-helper`: the
helper is installed once by the desktop app as a per-user root LaunchDaemon after the
administrator authorization prompt, opens the
`utun` device and passes its descriptor over the helper socket, configures the point-to-point
address, permits the server route through the physical default gateway, installs PF rules,
sets system DNS to loopback and forwards port 53 to the daemon resolver; teardown or
connection loss removes all state. The helper also polls the physical default route while a
session is active and repairs the server permit route after an interface or gateway change;
the daemon health monitor watches the flow loop and default route and rebuilds the session
with bounded backoff when either fails, recording actionable diagnostics. The signed
`NEPacketTunnelProvider` system extension remains the separate optional native VPN profile
path. The extension
bridge shares `ordonnanz_platform::ne_ipc` with the daemon: `ordonnanzd serve --ne-socket
PATH` creates an owner-only socket, activates the profile, pins and returns the resolved
outbound server in the Start/Ack handshake so the provider can exclude it from tunnel
routes, then runs the TCP terminator and IPv4 UDP/53 DNS interception for the framed packet
stream. Control-API `down` signals the session to close; malformed frames and socket-path
mismatches fail closed.

## Windows platform backend

`ordonnanz-platform::windows` implements the Windows backend (`WindowsPlatform`) behind
the `Platform` seam. Wintun is loaded from an explicit absolute signed-DLL path
(`WintunCreateAdapter` + `WintunStartSession` with the 4 MiB ring); `WintunDevice`
implements `TunDevice` and treats a full ring (`ERROR_BUFFER_OVERFLOW`) as a silent
packet drop rather than backpressure, with configurable session capacity validation and
MTU checks. Routes and DNS actions go through absolute PowerShell paths
(`New-NetRoute`/`Remove-NetRoute` split-default routes, IPv6 blackhole and optional bypass
routes, NRPT `Add-DnsClientNrptRule` capture/split DNS); the fail-closed outbound guard is a
persistent WFP sublayer/filter backend (`windows_wfp.rs`) with loopback/DHCP/Wintun/server/
direct permits and strict-route port 53/853 blocks, never a Windows Firewall profile
mutation. `sc.exe` service install/control commands
build the `ordonnanzd` service definition. All command shapes, state transitions,
DNS-port refusals, service paths and the Wintun ring-drop/error contract are covered by
unit tests with an injected command runner and mock Wintun backend, and the crate passes
a cross-target `cargo check`/`clippy` for `x86_64-pc-windows-gnu`; live Windows driver,
firewall and service verification still requires a Windows host with signed `wintun.dll`.

The baseline primitives above are not the production Windows contract. ADR-0024
(`spec/adr/0024-windows-platform-integration.md`) settles the target architecture planned
through `WIN-01`..`WIN-15`: a privileged SCM helper
service owns Wintun, WFP fail-closed guard/permits, split routes, direct-egress interface
binding, DNS/NRPT snapshot capture and crash reconciliation; the unprivileged daemon
connects over an owner-ACL named-pipe control plane and helper IPC packet-frame channel and
keeps profiles, routing decisions, FlowLedger and probes; Windows 10 1809+/Windows 11 are
support-gated at runtime while Windows 8.1/7 are explicitly refused. Native Windows VPN
profiles use a signed MSIX VPN plug-in only behind the `WIN-08` feasibility gate (never a
fake built-in protocol profile), Windows 11 gets a packaged Widgets Board provider while
every supported Windows version gets a tray compact panel, and signing/MSIX distribution
remains contributor-local with no committed identity.

The shared A4 session orchestration now runs on Windows through
`apps/ordonnanz-daemon/src/driver_windows.rs`: the helper owns the Wintun adapter and moves
bounded IP packet frames over two owner-ACL local pipes (helper-to-daemon `down` and
daemon-to-helper `up`), while `HelperTunDevice` implements the shared `TunDevice` trait and
the daemon keeps the routed flow loop, domain cache, probes and FlowLedger. The verified F2
baseline brings up the persistent WFP guard, split-default routes with IPv6 block/tunnel
policy, NRPT capture to the daemon loopback resolver on `127.0.0.1:53`, and the server permit
in order; optional bypass prefixes add physical routes/WFP permits, the default private-network
preference automatically permits built-in private ranges in the WFP guard without adding
physical routes, and direct flows bind the physical source address with
`IP_UNICAST_IF`/`IPV6_UNICAST_IF` and receive a permit route.
Clean disconnect removes owned routes/NRPT/WFP filters and the adapter; a crash keeps the
persistent guard in place until startup/repair reconciliation. Route-aware split DNS keeps
proxied names in the tunnel while direct names use captured system/local resolvers through
helper `AllowDirect` permits and physical-interface binding; strict route blocks
non-permitted port 53/853 with DoH/443 documented as out of scope. Per-user WinINET system
proxy with registry snapshot/restore and crash recovery is implemented under `WIN-07`. The
remaining Windows VPN plug-in/feasibility and tray/widget surfaces stay scheduled under
`WIN-08`..`WIN-12` and their modes stay capability-disabled until implemented and verified.

The control-plane transport seam (`WIN-02`) is implemented in
`crates/ordonnanz-control/src/transport.rs`: the same HTTP/1.1 JSON control API runs over a
mode-`0600` Unix socket on Unix and an owner-DACL Windows named pipe
(`\\.\pipe\ordonnanz-control-<sanitized-user-scope>`) on Windows, where the listener verifies
the client user SID before serving and clients handle stream read timeouts with
`PeekNamedPipe`. Application edges (daemon, CLI, MCP, agent and desktop bridge/core) resolve
the endpoint through the shared pure `control_endpoint` helper. Live Windows 11 ARM64 VM
verification passed the CLI/MCP/daemon named-pipe round trip, desktop host start of the
sibling daemon with a CLI status query over the same user-scoped pipe, and cross-user
rejection: a different account opening the owner-DACL pipe receives Windows
`ERROR_ACCESS_DENIED` (os error 5) and the CLI reports daemon unavailable with exit 69
(`WIN-02` closed).

## OpenWrt platform support

`ordonnanz-platform::openwrt` implements the OpenWrt backend (`OpenWrtPlatform`) behind
the `Platform` seam using absolute `/sbin/ip` and `/usr/sbin/nft` paths with an injected
runner in tests. Routes install default tunnel routes with the netifd metric, an IPv6
loopback blackhole when IPv6 is blocked, and host routes for server permits; the
nftables `inet ordonnanz` table enforces a default-drop output policy with loopback,
tunnel, mark and server permit exceptions; DNS capture accepts port 53 only and delegates
to the system resolver (never rewriting `/etc/resolv.conf`). The OpenWrt package files
under `packaging/openwrt/` provide the netifd proto handler (`/lib/netifd/proto/
ordonnanz.sh`) with `peerdns`/`defaultroute`/`metric` options, procd supervision of the
helper/daemon and profile activation over the control socket, a procd init service, a
sample UCI config, an OpenWrt 25.12 apk feed Makefile (musl, `kmod-tun`, `nftables`,
`firewall4`) and constraints notes. `tests/e2e/openwrt.sh` syntax-checks and simulates
the proto handler contract; the platform crate passes cross-target `cargo check` for
both `x86_64-unknown-linux-musl` and `aarch64-unknown-linux-musl`. Real OpenWrt device
flash/feed builds remain hardware-specific.

## Parser fuzzing

`fuzz/fuzz_targets/jsonc.rs` checks the JSONC checker is panic-free and deterministic, and
`fuzz/fuzz_targets/protocol_frames.rs` feeds arbitrary bytes to every protocol decoder
(WireGuard, Shadowsocks 2022, VLESS, Vision, Hysteria 2, TUIC, VMess AEAD, AnyTLS,
mKCP, Mux.Cool, address and REALITY helpers). The stable
mutation smoke tests cover the same decoders with 20 000 fixed-seed cases each, while the
CI `fuzz` job installs nightly + cargo-fuzz and runs both targets for 20 000 runs each.

## MCP server

Use `ordonnanz-mcp --stdio` (the default) for a trusted local host. The host can
plan, validate, confirm, apply and verify profiles over its private process pipes.
Only give this access to a host you trust to ask for consent. The host itself can mint
a confirmation via `ordonnanz/confirmPlan`. Each confirmation covers one plan and
config hash and is consumed before the first apply attempt, including a dry run.
Request a fresh confirmation before retrying. The daemon socket is set with `--socket`.
An applied profile still needs passing verification evidence before claiming success.

For a native client that only needs recommendations and validation, start
`ordonnanz-mcp --http 127.0.0.1:8765`. Generate 32 random bytes in a secret manager,
encode them as 64 hex digits and supply the same value to the server process as
`ORDONNANZ_MCP_TOKEN` and to the client as its bearer token. Keep this credential
separate from provider keys and out of shell history, logs and project files.
Restart both ends with a fresh token to rotate it. HTTP is local only. Do not forward
the port. Send `POST /mcp` using HTTP/1.1, the exact local host and port,
`Authorization: Bearer <token>`, JSON content type and a content length. Requests
with an Origin header are refused. A 401 means the token was missing or incorrect.
A 403 can indicate an untrusted host, browser origin or restricted operation.
Only `profile.validate` with a configuration and `protocol.select` are available over HTTP.

Both transports accept this example request to rank the protocols available on a server.

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"protocol.select","arguments":{"server_supports":["proto.vless.xhttp","proto.wireguard"],"udp_permitted":false,"loss_percent":2,"rtt_ms":90}}}
```

Supply only protocols that both endpoints support on reachable ports. Use
`udp_permitted: false` when UDP availability is unknown. Optional `port_443_only`
affects scoring and does not verify port availability. The selector uses a
leak-sensitive laptop profile. The first ranked entry is a recommendation.
If no candidate qualifies, the tool returns an error. It never probes the network,
calls a model provider, applies a configuration or establishes a tunnel.
Tool schemas are pinned in `tests/fixtures/agentic/mcp-tools.json`.

## Daemon persistence and wiring

`ordonnanzd serve` wires the client-core `ProfileStore`, `SubscriptionGroup`, `Runtime`
snapshot, `ordonnanz_observe::EventLog` and `MetricsRegistry` into the control backend.
State is persisted atomically to `$XDG_STATE_HOME/ordonnanz/daemon-state.json` (`0600`)
with schema version 1 and recovered on startup: profile files resync into the
`ProfileStore`, the active pointer and rollback history survive, `up` switches through
`ProfileStore::switch`, `down` deactivates the pointer, subscription groups are loaded and
preserved, metrics export/restore preserves counters and gauges, and the active
router/DNS runtime is rebuilt from the active profile at its persisted generation.
Startup recovery is fail-closed for a missing or invalid active profile (`error` state,
routes unavailable) and preserves a corrupt state file as `daemon-state.corrupt.json`.

## Agentic selection, evaluation and skill

`ordennanz-agent` also carries the deterministic protocol selector (`A-05`): it filters
the catalog by server capability and hard conditions (`UDP` requirement, server support),
scores survivors with integer weights over reachability, leak resistance, performance fit
and resource cost, and keeps the primary plus runner-up fallback. `evaluation.rs` (`A-07`)
runs the scripted scenarios pinned in `tests/fixtures/agentic/evaluation.json` (selector
choices plus evidence-bundle contract cases) and scores them in basis points; `ordennanz-mcp
--eval` runs it as a dry run without daemon or network access. Evidence bundles expose both
`verified` (all requested suites passed with a bound config hash) and `contract_complete`
(all four contract suites: leak, dns, throughput, latency); `profile.apply` only reports
`claimed_success: true` for an applied, non-dry-run bundle satisfying the full contract.
The agent procedure skill lives in `skills/ordonnanz-agent/SKILL.md`.

## VLESS mux and XUDP

`ordonnanz-protocols::mux` implements the Mux.Cool frame codec (`P-08`): a 2-byte
metadata length (max 512), metadata (`session_id`, status New/Keep/End/KeepAlive, option
bits, and for New a target network plus port-then-address), and an optional 2-byte payload
length plus payload when `OPTION_DATA` is set. `MuxSessionTable` tracks open sessions and
enforces a configurable concurrent-session limit (`DEFAULT_MAX_SESSIONS = 256`), rejecting
duplicate or unknown sessions. `XudpPacket` carries UDP datagrams in the same outer frame
with `New`/`Keep` statuses, an optional replacement destination on Keep, and an 8-byte
keyed-BLAKE3 global id on New (`xudp_global_id`). Byte layouts are pinned in
`tests/fixtures/mux/mux-cool.json`; malformed frames and session limits are covered by
unit and mutation-smoke/fuzz inputs.

## WireGuard key exchange

Standard WireGuard uses X25519 and accepts an optional pre-shared key. A
configured pre-shared key adds symmetric protection. The connection still
uses standard WireGuard key exchange, so the daemon classifies it as classical.
For the selection rules, see the
[connection security policy](configuration.md#connection-security-policy).

ADR-0029 defers a managed companion exchange. Before it can support **Require**,
the daemon needs to confirm that both peers completed the companion exchange
and that the current WireGuard handshake used its fresh key.

## TUIC v5 protocol

`ordonnanz-protocols::tuic` implements TUIC v5 (`P-14`): commands start with
`VER=0x05 | TYPE` for Authenticate (`UUID(16) | TOKEN(32)` with constant-time token
verification and a `TlsExporter` abstraction deriving the token from RFC 5705 label=
UUID/context=password), Connect, Packet, Dissociate and Heartbeat. Addresses support the
None type, length-prefixed UTF-8 domains, IPv4 and IPv6 with big-endian ports. Packet
framing carries `assoc_id`, `packet_id`, fragment total/id, 16-bit payload size, the
first-fragment address/`None` for later fragments and payload bytes; decoding returns
bytes consumed so TCP stream data or concatenated commands are preserved. UDP
fragmentation and a bounded concurrent reassembler (keyed by association and packet id,
with out-of-order, duplicate, size and pending-cap handling) implement fragmentation
reassembly. Command layouts and fragment splits are pinned in
`tests/fixtures/tuic/protocol.json`; malformed fields, auth debug redaction and error paths
are covered by unit tests plus mutation-smoke/fuzz decoders. QUIC transport I/O remains
with `T-06` and live reference-server interop is not yet run.

## Hysteria 2 protocol

`ordonnanz-protocols::hysteria2` implements Hysteria 2 framing (`P-13`): QUIC varints
(1/2/4/8-byte forms up to 62 bits), HTTP/3 authentication header models (`Hysteria-Auth`,
`Hysteria-CC-RX`, `Hysteria-UDP`, `Hysteria-Padding`, `233 HyOK` success check, constant-
time credential verification), TCP request/response framing (`0x401`, address/padding,
status/message/padding with 2048/4096-byte bounds), UDP datagram framing
(`sessionID | packetID | fragID | fragCount | varint addr | addr | payload`),
fragmentation at a datagram size budget, single-packet defragmentation, deterministic
padding ranges, and Salamander BLAKE2b-256 `psk || salt` XOR obfuscation with an 8-byte
salt prefix. Frames are pinned in `tests/fixtures/hysteria2/protocol.json`; malformed
lengths, UTF-8, fragment metadata, truncation and short keys are covered by unit and
mutation-smoke/fuzz tests. QUIC transport I/O and HTTP/3 transport remain with `T-06` and
live reference-server interop is not yet run.

## VLESS Vision flow

`ordonnanz-protocols::vision` implements the VLESS Vision stream layer (`P-09`) used by
`xtls-rprx-vision`: blocks are `command(1) | contentLen(2 BE) | paddingLen(2 BE) |
content | padding`, with the first block prefixed by the 16-byte VLESS user UUID and
commands `Continue` (0x00), `End` (0x01) and `Direct` (0x02). `compute_padding_len` and
`build_block` apply the reference seed formula (`long_padding` targets
`seed[2] + rand(seed[1]) - content_len` for short content, otherwise `rand(seed[3])`) and
clamp padding so a block never exceeds the 8192-byte buffer minus 21 bytes of UUID/header
overhead. `VisionWriter` prefixes the first block once and emits `Continue` blocks until a
chunk is a complete TLS application-data record, then emits `End` or, with XTLS splice
enabled, `Direct` and passes later writes through raw. `VisionDecoder` is streaming (any
split boundary), verifies the UUID prefix, discards padding, and switches to raw
passthrough after `End`/`Direct`. Byte layouts, pad lengths and clamp cases are pinned in
`tests/fixtures/vless/vision.json`; truncation, wrong UUID, unknown commands and malformed
TLS records are covered by unit tests plus mutation-smoke/fuzz decoders.
`ordonnanz-client-core::outbound` wires that layer onto raw-TCP VLESS streams when the
profile flow is `xtls-rprx-vision`: the request addons advertise the flow, writes pass
through `VisionWriter` and reads through `VisionDecoder` after the VLESS response header.
Vision UDP uses a single XUDP Mux session over the Vision stream. It shares the
client connector across platforms. Vision with XHTTP fails closed. Live reference
interop requires the oracle run.

## mKCP framing and ARQ

`ordonnanz-protocols::mkcp` implements mKCP (`T-07`): UDP packets carry
`fnv1a32(4 BE) | length(2 BE) | segments`, with Data (`0x01`), ACK (`0x00`),
Terminate (`0x02`) and Ping (`0x03`) segments in the v2ray/Xray byte layout (including
`ts/sn/una` data headers, ACK window/receiving-next/timestamp plus up to 128 numbers, and
command-only `sending_next/receiving_next/peer_rto` fields). `MkcpSession` provides a
sending window with MSS splitting, buffer/in-flight/remote-window caps and RTO
retransmission, and a receiving window that ACKs duplicates, buffers out-of-order
segments and delivers only contiguous sequence numbers. FNV mismatch, length mismatch,
truncation, unknown commands/options and oversized ACK/payload inputs are refused.
Packets are pinned in `tests/fixtures/mkcp/packets.json`; the decoder is part of the
mutation-smoke and cargo-fuzz targets.

## AnyTLS protocol

`ordonnanz-protocols::anytls` implements AnyTLS (`P-15`): the authentication request
(`sha256(password) | padding0_len(2 BE) | padding0`, constant-time verification), the
seven-byte session frame header for commands 0..=10 (Waste, SYN, PSH, FIN, Settings,
Alert, UpdatePaddingScheme, SYNACK, heartbeat pair and ServerSettings), deterministic
settings maps, and the `stop=N`/range/`c` padding scheme with MD5 fingerprint and wasted
frame shaping (`split_write` mirrors the reference per-write packet sizing).
`SessionState` tracks client/server negotiation (v1 vs v2 server settings and padding
updates on MD5 mismatch), monotonic stream ids with a concurrent stream limit, SYN-before-
Settings rejection with `cmdAlert`, duplicate-SYN errors, stream data/close, SYNACK
accept/reject outcomes and heartbeat responses. Layouts and the auth vector are pinned in
`tests/fixtures/anytls/protocol.json`; malformed frames, settings and padding inputs are
covered by unit tests plus mutation-smoke/fuzz decoders.

## Metrics

`ordonnanz-observe::metrics` provides a small thread-safe registry of counters and gauges
with label validation and escaping, and deterministic Prometheus text exposition
(`text/plain; version=0.0.4`). The control API serves it at `GET /metrics` without a bearer
token (it exposes counters only, never client secrets), and a middleware counts every HTTP
request as `ordonnanz_http_requests_total{method, path, status}` using the matched route
pattern so path parameters cannot create unbounded series. Per-flow spans (`O-02`) are
recorded by the daemon flow loop and exposed through `GET /v1/spans` and
`GET /v1/stream/spans`; the event log mirrors daemon lifecycle events as described below.

## Monitoring events

`ordonnanz-observe` defines the event stream a GUI or supervisor reads: one flattened JSON
record per event (`seq`, RFC 3339 `t` with one shared UTC offset, profile `revision`,
`ev` and the variant fields) for `outbound.latency`, `conn.open`, `conn.close`, `rule.hit`,
`dns.query`, `state` transitions and mirrored `daemon` lifecycle events. `EventLog` assigns
sequence numbers, refuses an earlier
timestamp with `OutOfOrder`, retains a bounded window while keeping cumulative counters, and
serves catch-up with `since(seq)`. `snapshot()` returns counters (open/closed connections,
bytes, rule hits, DNS cache ratio, probe failures, state changes) from the same records, so
the stream and the counters cannot disagree. The JSON Schema is committed as
`spec/schema/monitoring-event.schema.json` (`cargo xtask schema`), and
`tests/fixtures/events/stream.jsonl` round-trips through the model. The daemon persists an
`EventLog` in `daemon-state.json`, records state transitions in it, and mirrors every daemon
`push_event` as `Event::Daemon { kind, detail }` while keeping the wire-compatible
`EventEntry` window behind `/v1/events` and `/v1/stream/events`.

## TCP and UDP termination

`ordonnanz-client-core::netstack` terminates client TCP flows from the TUN device with
`smoltcp` 0.12 (ADR-0013, 0BSD): the interface runs with `AnyIP` plus a configured client
subnet (IPv4 and IPv6 addresses, prefixes and default routes), creates a listener per new
SYN tuple, and once established bridges each flow to a `FlowDialer` over bounded channels.
The real dialer wraps `connect_vless_outbound`; remote
FIN maps to the outbound writer shutdown, outbound EOF maps to TCP FIN, dial failures reset
the connection, and `FlowSummary` reports byte accounting when the flow is reaped.

`ordonnanz-client-core::datagrams` adds the userspace UDP relay (ADR-0018): direct IPv4 and
IPv6 UDP packets map to one bounded `connect_vless_udp` association per five-tuple with
concurrent writer/reader halves, bounded upload/reply queues, least-recently-seen eviction
and idle expiry (`udp_idle_secs`). Replies are rebuilt with swapped endpoints and valid
IPv4/IPv6 UDP checksums; oversized replies drop. Unsupported dialers fail closed through the
default `FlowDialer::open_datagram`.

`run_flow_loop` drives a `TunDevice` and polls both terminators on a 10 ms ticker;
teardown aborts every task and removes every socket and association. IPv4/IPv6 TCP and
direct IPv4/IPv6 UDP packets are terminated; IP fragmentation, IPv6 extension headers and
multi-queue batching remain open.

## Client profiles

`ordonnanz-client-core::profiles` models a connection profile (`id`, `group`, protocol `type`,
`engine`, `outbound { server, port, flattened credentials }`, optional routing/DNS profile,
`chain`, `revision`, `updated_at`, `origin` manual or subscription with `url_hash`/`etag`).
`Profile::validate` refuses an unsupported engine or protocol, an empty field, port `0`, a
missing per-protocol credential (Trojan password; Shadowsocks 2022 method and password;
WireGuard keys) and a self-chain. Credentials never appear in `Debug`.

Subscription feed normalization accepts the JSON profile document plus plain or
base64-encoded share-link lists, generates stable safe profile ids from link fragments,
stamps a subscription-owned group, and materializes imported configs under the daemon state
directory so the same profiles endpoint and activation path can use them; providers the
build cannot run remain listed with honest diagnostics.

`ProfileStore::switch(id)` validates the profile and resolves its detour chain first — every
member must exist, use the same protocol, not loop and stay within 16 hops. Only then does it
write a new `revision`, push the previous pointer onto the history and swap the active
pointer; a refused switch leaves the active profile and its revision untouched.
`rollback()` re-validates and restores the previous pointer. `remove` refuses the active
profile and anything a chain references. `ordonnanzd` syncs profile files into the
`ProfileStore`, persists it in daemon state, exposes profile and subscription control
routes, and reconciles enabled subscriptions on a background scheduler.

`Profile` also carries local metadata that providers never overwrite: `pinned` survives
every update, and `last_test` (ok, latency, timestamp) is kept while the provider content is
unchanged and cleared when it changes.

`ordonnanz-client-core::subscriptions` holds a `SubscriptionGroup` (`name`, `url_hash`,
`etag`, ordered `profiles`) and a `Provider` transport seam. `update(provider)` sends the
stored ETag and leaves the group untouched on `304`, on a body with no profiles, on
malformed JSON, on any invalid profile, or on a provider error. A valid update stamps group
name and subscription origin (URL hash + ETag) on every profile, deletes profiles the
provider no longer lists, replaces provider-owned fields (undoing local edits), keeps pins,
keeps test results only for unchanged content, clears stale results for changed content,
and adopts the provider's order. The scripted provider tests drive conditional requests
against `tests/fixtures/subscriptions/provider.json`.

## Runtime snapshot swap

`ordonnanz-client-core::snapshot` holds the client's live configuration as one immutable
`RuntimeSnapshot` (`generation`, compiled `Router`, and its own `Pipeline` DNS instance with
its FakeIP pool and cache). `Runtime::snapshot()` clones an `Arc` under a brief read lock;
a flow keeps that snapshot to completion, so a reload never changes a decision or DNS
answer midway. `replace(router, dns)` labels the router with the next generation and swaps
the pointer under a write lock; `reload(compile)` runs compilation outside every lock and
swaps only on success, leaving the previous snapshot in service on error. The tests reload
50 times while four workers create 2,000 flows and resolve DNS: every flow survives in the
flow table, every decision matches its snapshot generation, and old snapshots keep their
own DNS allocations. `ordonnanzd` rebuilds the active runtime snapshot from the active
profile file at its persisted generation on startup and, when running with a watched
profile, recompiles and swaps the snapshot on change while keeping the previous generation
on failure.

## Compatibility canonical model

`ordonnanz_config::canonical` (M-01) is the format-independent `CanonicalConfig` shared by
compatibility importers and exporters: source metadata, endpoints with host/address,
redacted-in-Debug credentials, security (none/TLS/REALITY), transport (TCP/WS/gRPC/
HTTPUpgrade/QUIC/XHTTP/unsupported), UDP mode, multiplex mode and source provenance, plus
route policy, DNS policy and the structured loss report. `CanonicalConfig::validate` checks
unique endpoint tags, `from_root_config` maps native profiles for export, and
`tests/fixtures/compat/canonical.json` verifies JSON round-trip and the generated schema.
`ordonnanz_config::compat` imports a sing-box JSON subset, an Xray-core JSON subset and
`wg-quick` INI into that model with pointer-tagged losses: unsupported outbounds/protocols are
`Rejected`, insecure flags are `Lossy` and ignored, and all wg-quick hooks (`PreUp`,
`PostUp`, `PreDown`, `PostDown`) are recorded as inert `Ignored` entries that are never
executed.

## Hot reload

The client `Runtime` snapshot swaps routing and DNS together through one pointer change;
`ordonnanzd up --profile` watches the profile file (`src/reload.rs`) and, when its bytes
change, revalidates and recompiles the router and DNS pipeline before swapping. A failed
reload logs the error and keeps the running generation and old answers. The captured local
resolver takes a runtime snapshot per query (`spawn_runtime_resolver`), so DNS follows the
swap without rebinding. On the server, `PUT /api/v1/routing` is the hot reload trigger for
the `HotServerRouter`, with compile-before-commit generation bumps and rollback.

## Agent knowledge base

The control-plane store (migration v10) carries `kb_record` with typed columns (kind, claim,
mechanism, JSON conditions, confidence, primary source URL, retrieval date, observed date and
self-referencing `supersedes`) and an FTS5 `kb_search` virtual table kept in sync by
triggers. `ordonnanz_control::knowledge` seeds the bundled sourced records atomically
(`crates/ordonnanz-control/seeds/knowledge-base-v1.json`): high-confidence records must carry
an `https://` primary source, conditions and sources are required, and superseding a missing
record fails. Lookup is typed filtering by kind first, quote-escaped full-text search second.

## Tracing spans

`ordonnanz-observe::spans` keeps per-flow spans keyed by `flow_id`; each span carries optional
inbound, outbound, user and resolved-target attribution plus ordered rule, DNS, dial and close
milestones. Span export is deterministic NDJSON sorted by `flow_id`, with duplicate flow ids,
unknown flows and backward timestamps refused; spans never include credentials or payloads.
`tests/fixtures/events/spans.json` drives the export fixture.

The client `FlowObserver` seam reports only open/close lifecycle metadata from TCP and UDP
terminators; UDP span ids set the high bit so both transports share one id space. The daemon
`FlowLedger` assigns public flow ids across capture origins, retains at most 512 completed
flows (active flows are bounded by flow limits), and records a `Dial` milestone on open and
`Close` with byte counters and reason on close. Each flow span also carries optional
structured metadata for transport, source/destination, ingress, decision, attribution,
app, domain, rule and stage when the observer provides it. `GET /v1/spans` returns sorted
retained spans and `GET /v1/stream/spans` emits bounded snapshot NDJSON lines (`interval_ms`,
`limit`); spans are process-local and never include payload bytes or credentials.
`GET /v1/connections` projects the same ledger into active flows, bounded recent closed
flows, active/session outcome summaries and bounded per-app session usage;
`GET /v1/stream/connections` streams that snapshot. TCP and UDP terminators report live
byte deltas through `FlowObserver::metered` while a flow is open; `FlowLedger` reconciles
only the remaining bytes at close and feeds decision-tagged deltas to `TrafficCounters`,
whose session buckets (`direct`, `proxy`, `blocked`, `unknown`) are reused by the
connections summary. Routed dialers report structured `FlowRouteInfo` (outcome, outbound,
rule, stage and the domain snapshot captured at decision time) before forwarding bytes;
the native macOS extension's VLESS dialer reports a final `Proxy` decision for each observed
TCP flow or UDP association as well;
local/system-proxy flows enter the same ledger with their client-side attribution tuple,
and blocked attempts are terminal, excluded from active counts and retained as zero-byte
recent flows with a rejection reason. `EventLog` also records
`Event::Daemon` control events and its generated schema is
`spec/schema/monitoring-event.schema.json`.

Best-effort process attribution lives in `ordonnanz-platform::attribution`: macOS reads
libproc socket/process tables (and a bundle identifier when an executable is inside `.app`),
Linux reads `/proc/net` inode tables plus `/proc/<pid>/fd` and `/proc/<pid>/exe`, and the
default platform factory reports `Unsupported` where no adapter exists. The daemon runs
lookups on a bounded two-worker queue (256 pending requests) with short-lived owner/process
caches; flow admission only enqueues the client-side tuple and never waits on OS tables.
Flows start as `pending` attribution, then become `resolved` with name, full executable
path, bundle id and PID, or `unknown`/`unsupported` without guessing. Resolving a flow moves
its already-metered bytes and session flow count from the pending group to the resolved app
aggregate exactly once; duplicate or late results are ignored. The lookup process, daemon,
helper and desktop identities are excluded. Executable paths and process names are returned
only in live API/spans snapshots and are never written to routing logs, event logs or
persisted daemon state; `visibility.app_attribution` in `/v1/settings/capabilities` reports
whether the current platform supports the lookup.

## DNS capture on Linux

When the helper's `SetDnsCapture` arrives after a firewall is installed, it rebuilds the
guard table with port-level capture rules (`udp/tcp dport 53` and `udp/tcp dport 853` drop)
placed after loopback, tunnel-interface, marked-transport and the explicit server permits.
Plain DNS and DoT/DoQ to any other destination therefore cannot leave the host (LI-3
fail-closed drop). When the request carries a `redirect_port`, the guard table also adds a
NAT output chain (`priority -100`) that DNATs UDP/TCP 53 and TCP 853 to
`127.0.0.1:<redirect_port>`; loopback, the resolver upstream mark (`4243`) and the transport
mark (`4242`) return before the redirect, so the resolver's own upstream query is not
looped back into its listener. Disabling capture rebuilds without both chains. The helper
remembers the last firewall rules and marks so toggling capture never forgets them, and if
applying the rebuilt table fails it restores the previous ruleset and reports the `nft`
error.

`ordonnanz-client-core::dns_server` runs that loopback resolver (UDP and TCP on the same
port) for a profile. It parses A/AAAA queries, answers through the shared
`ordonnanz-dns` pipeline (split rules, cache, blocklist policy, FakeIP), and selects the
resolver path for each query. Explicit rules choose their configured server; otherwise a
direct-routed name selects a local slot and a proxied name selects a tunneled slot, with
fallback candidates restricted to the same path. The resolver bounds live request work to
64 concurrent queries across UDP and TCP and accepts at most 64 TCP connections at once:
excess queries receive SERVFAIL and extra TCP connections wait for a free slot, keeping
blocking workers, tasks and socket buffers bounded on every platform. `SplitDnsUpstream`
sends `local` (captured
system resolver servers) and `direct`-detour queries over the physical interface (bound to
the physical default interface, with a helper direct permit on macOS and a transport mark
where supported), while remote and proxy-detour resolvers use a VLESS UDP association over
the tunneled outbound (`VlessDnsUpstream`). Schemes that are not wired yet fail closed
instead of leaking to the physical path. When an imported share-link profile has no DNS
section, `--probe-dns` supplies the resolver used by the captured local resolver for the
identity probe. The Linux container tests verify captured redirect, upstream answers, and
the live REALITY+XHTTP profile reaching a public resolver through the tunnel.

## Decisions

Read `spec/adr/` before changing a boundary, a dependency or a protocol decision. Each
record states the context, the choice and what becomes harder; the consequences section is
the part that keeps a decision honest.
