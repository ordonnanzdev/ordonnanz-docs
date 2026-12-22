# QUIC transport

`ordonnanz-transport::quic` (T-06) wraps `quinn` 0.11 with an explicit TLS 1.3 and 0-RTT
policy (ADR-0014). It is a transport layer only; Hysteria 2 and TUIC protocol framing live
in `ordonnanz-protocols`.

## Configuration

{{#include media/quic.html}}

`QuicConfig` validates before use:

- non-empty ALPN identifiers (`1..=255` bytes);
- `max_idle_timeout` in `1ms..=600s` and an optional positive keepalive shorter than it;
- non-zero bidirectional and unidirectional stream concurrency limits;
- positive datagram receive buffer when datagrams are enabled;
- `initial_mtu` in `1200..=65527`.

`build_client_config` trusts exactly the supplied DER root certificates and requires TLS 1.3.
`build_server_config` takes a DER certificate chain and PKCS#8 key, ALPN and early-data
settings, and accepts peer address migration only when `allow_migration = true` (default
`false`).

QUIC offers hybrid X25519MLKEM768 first and accepts classical groups by default
under ADR-0027. Set `require_hybrid_key_exchange` on `QuicConfig` to refuse a
peer that cannot use the hybrid group. This requires `ZeroRttPolicy::Disabled`.
Check `QuicSession::key_exchange_group()` after the handshake for the group
actually used. The raw Quinn connection exposes `QuicHandshakeData` with ALPN,
server name and group. The certificate separately proves the server's identity.

## 0-RTT policy

| Policy | Behaviour |
| --- | --- |
| `Disabled` (default) | `enable_early_data` is off; the client waits for the full handshake |
| `Opportunistic` | Sends early data only when a resumption ticket exists, otherwise falls back to the full handshake; only idempotent application data belongs here |
| `Required` | Fails with `QuicError::ZeroRtt` when no resumption ticket exists or the server rejects early data |

`QuicSession::early_data_attempted()` and `zero_rtt_accepted()` expose the result; session
streams (`open_bi`, `accept_bi`, `open_uni`, `accept_uni`) and datagrams
(`send_datagram`, `read_datagram`) are thin, bounded wrappers over the connection.

## Migration assumptions

A client keeps its connection state across a local UDP address change; servers refuse peer
address changes unless `allow_migration` is enabled. Path validation is handled by quinn.
Application data must be idempotent if 0-RTT is enabled, because early data is replayable.

## Verification limits

Host tests cover configuration validation, a full handshake with stream and datagram echo,
handshake/stream recovery across a deterministic 1-in-7 packet-dropping UDP proxy, fail-closed
`Required` 0-RTT, `Opportunistic` fallback and a closed-endpoint failure. `ring` is a
C/asm provider, so musl/Android/Windows cross-compiles need a matching C toolchain and were
not run on this macOS host.
