# VLESS, REALITY and XHTTP client acceptance

A live acceptance run on 2026-12-16 verified one VLESS profile using REALITY and
XHTTP in a Linux container with the tunnel helper.

## Implementation notes (2026-12-16)

The acceptance run exercised these implementation paths:

- `vless://` import accepts the profile's root URL path before the query (`host:port/?...`)
  while refusing other paths; imported profile checks with 0 errors/0 warnings and reports
  only the duplicate `?extra` as ignored.
- REALITY ClientHello fixes: RFC 8879 `compress_certificate` scheme-list byte length;
  Chrome-shaped TLS 1.3 hello with hybrid key share before X25519; ML-DSA-65 `pqv`
  verification.
- VLESS/Mux/XUDP address codec uses Xray's protocol type bytes (1 IPv4, 2 domain, 3 IPv6);
  the VLESS/Mux fixtures were corrected to the reference layout.
- XHTTP stream-one under REALITY uses HTTP/2 (`h2`) with the reference authority/headers
  and bidirectional flow-controlled bodies; plaintext XHTTP keeps HTTP/1.1.
- VLESS response headers are read lazily so request payloads/datagrams can be sent before
  the server flushes its first response.
- The daemon exposes TUN I/O through nonblocking `AsyncFd`, pins the resolved server
  endpoint before the firewall (and uses it for the helper permit), forwards the captured
  local DNS resolver through a VLESS UDP association (with `--probe-dns` as the resolver
  fallback when a share-link profile has no DNS section), and accepts line-delimited echo
  canaries while preserving the 1400-byte payload.
- ADR-0015 records the Xray interop evidence and the accepted structural (not
  byte-identical) ClientHello differences.

## Acceptance evidence

- The CLI imported and validated the profile with zero errors and warnings.
  The route explanation selected the imported outbound for the test destination.
- Tunnel activation passed the configured DNS, observed-egress, TCP echo and
  proxy settings checks. The DNS query and TCP echo traversed the tunnel.
- After teardown, the test routes and firewall rules were gone and the helper
  exited cleanly.
- A separate reference interoperability check exercised the handshake, HTTP/2
  transport, and TCP and UDP forwarding. See
  [ADR-0015](../../spec/adr/0015-reality-xhttp-wire-compatibility.md).

## Scope

This result covers one Linux helper session. macOS, Windows and OpenWrt
device paths were outside this run. The interoperability check established
structural compatibility for the tested configuration. Network operators can
still identify or block tunnel traffic even when every leak check passes.

The server-side REALITY inbound remains deferred. See the
[server decision](../p11-reality-server-decision.md).
