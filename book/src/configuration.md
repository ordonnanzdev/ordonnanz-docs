# Configuration

## Format

The canonical format is JSON with `//` and `/* */` comments and trailing commas, stored as
`.ordn` (JSONC). It is parsed into a lossless tree so comments and unknown fields survive a
read-modify-write, and validated into a typed value before anything can be applied.

Comments and trailing commas are accepted. The parser keeps a byte range for every node,
so a diagnostic points at `line:column` instead of making you search for the value. A hard
syntax error stops the parse and reports one `ORD1xxx` diagnostic; duplicate keys are
recoverable and come with two alternative repairs.

## Shape

| Section | Purpose |
| --- | --- |
| `config_version` | Document shape version. Unknown versions are refused, not guessed |
| `log` | Level and whether records carry a timestamp |
| `inbounds` | Listeners this process owns: `mixed`, `socks`, `tun`, `vless`, `trojan`, `shadowsocks`, `wireguard` |
| `outbounds` | Named egress paths: WireGuard, VLESS, VMess, Trojan, Shadowsocks 2022, Hysteria 2, TUIC, AnyTLS, SOCKS, HTTP |
| `dns` | Named resolvers, split rules and the fallback resolver |
| `route` | Ordered rules plus the `final` outbound |

Reserved tags: `direct` leaves through the host, `reject` drops the flow, and `local` is the
operating system resolver in `dns`. A configuration references tags, never credentials: a
server-side client is a row in the database, and a client-side secret lives in the profile.

Outbounds carry typed protocol fields so an imported profile checks without unknown-field
warnings: `uuid`, `flow`, `encryption`, `tls { server_name, fingerprint, certificate_sha256,
reality { public_key, short_id, spider_x, pqv } }`, and `transport { type: raw|xhttp|ws|grpc|httpupgrade|http|quic,
path, mode, x_padding_bytes, host }`. A missing `server_name` stays unset; it is never
copied from the host.

### VLESS server address

Put a hostname or a literal IPv4 or IPv6 address in `server` and enter the port
separately in `server_port`. For an IPv6 literal, enter the address without
brackets, such as `2001:db8::1`. The client uses literal addresses directly and
looks up hostnames through the system resolver.

### Pinned TLS for a VLESS outbound

Set `tls.server_name` to the server's TLS name and `tls.certificate_sha256` to the
64 hexadecimal digits of the SHA-256 digest of its DER leaf certificate. Obtain the
fingerprint from the server operator over a trusted channel. The client matches the
whole certificate and verifies that the peer holds its private key. This mode uses
the configured fingerprint as its trust source. Replace the pin when the server
renews or replaces the leaf certificate. Use either the pin or REALITY authentication.
Pinned TLS accepts Ed25519, ECDSA P-256 and ML-DSA-65 server certificates. A server
needs a certificate and private key for ML-DSA-65 to use that signature scheme.

VLESS and Trojan share links preserve the pin as `certificate_sha256` when
`security=tls`. The desktop daemon connects VLESS outbounds with the pin. The
profile's `warn` or `require` policy still controls TLS key exchange independently.

### VLESS Encryption

If your provider supplies a value beginning with `mlkem768x25519plus.native.1rtt.`,
paste the entire value into the VLESS Encryption field. The text after the last
dot is the provider's public key. Leave Flow unset. A successful connection
uses both ML-KEM-768 and X25519 before sending the VLESS request. The profile
can use this inner protection alone or combine it with TLS. With **Require**
selected and TLS configured, TLS must also negotiate hybrid key exchange.

Use an empty field or `none` for providers without this setting. Ordonnanz
supports one public key per profile and starts a fresh handshake on each
connection. Share links carry the same setting.

### Connection security policy

Choose a default under **Settings → Post-quantum security**. A profile can
set its own policy in the editor or with `security.post_quantum_policy`.
**Require** in either place takes precedence. With neither setting configured,
the daemon uses **Warn**.

```json
{
  "security": {
    "post_quantum_policy": "warn"
  }
}
```

`warn` prefers hybrid key exchange and keeps older peers usable. With
`require`, an authenticated hybrid exchange must complete before a managed
connection can send application data. The daemon returns `ORD3111` when an
outbound lacks that capability. The mobile runtime currently rejects
`require`. Reconnect to apply a policy change to an active profile.
See [post-quantum connection policy](operations.md#post-quantum-connection-policy).

The daemon logs a warning before reporting connected for a managed outbound
with a known non-hybrid path. Standard WireGuard uses classical X25519.
VMess and Shadowsocks 2022 rely on long-lived shared credentials. SOCKS5
and plain HTTP CONNECT have no encrypted key exchange. **Require** refuses
these paths before dialing. HTTP CONNECT over verified TLS can negotiate
hybrid key exchange. Trojan, AnyTLS, TUIC and Hysteria 2 depend on their
authenticated transport. The actual TLS group is tracked separately from
how the server proves its identity.

With Shadowsocks 2022, use the 256-bit AES or ChaCha20 mode when both peers
support it and you can provision the matching key. AES-128 remains usable
with **Warn**, with a smaller margin than the 256-bit modes. VMess remains
available for existing profiles in **Warn**. Both native modes derive session
keys from long-lived credentials without forward secrecy. See the
[Shadowsocks 2022 specification](https://shadowsocks.org/doc/sip022.html).

## Importing share links

{{#include media/link.html}}

`ordonnanz import <link> [--output FILE] [--json]` imports `vless://`, `trojan://`, `ss://`,
`vmess://` and `hysteria2://`/`hy2://` links, with one round of percent-decoding per
component, validates the fields each scheme defines (server, port, credentials, security
and transport) and writes a profile with one outbound and `route.final` pointing at it.
Without `--output` it writes `$XDG_CONFIG_HOME/ordonnanz/profiles/<tag>.ordn` with mode
0600; export (`export_share_link`) covers the same five outbound kinds. Parameters that
are not applied are named in the loss report with a pointer such as `?extra` or `?alpn`:
certificate-validation flags are reported `lossy` and never applied, and `extra` duplicating
`x_padding_bytes` and unknown parameters are `ignored`.

VLESS profiles accept `packet_encoding` in JSONC and `packetEncoding` in share links.
In the desktop profile editor, this setting is **UDP forwarding**.

| Desktop choice | JSONC value | Share-link value | When to use it |
| --- | --- | --- | --- |
| **Automatic** | Omit the field | Omit the parameter | Vision uses XUDP. Other VLESS profiles use ordinary UDP framing. |
| **XUDP** | `xudp` | `xudp` | The provider confirms that the server supports XUDP. |
| **Ordinary VLESS UDP** | `length-prefixed` | `none` | The server expects the original VLESS UDP association and the profile has no Vision flow. |
| **Disabled** | `disabled` | `disabled` | The profile should carry TCP only. |

Vision requires a raw TCP connection to the server. With `xtls-rprx-vision`,
the profile can relay UDP on supported destination ports. Choose
`xtls-rprx-vision-udp443` only if you need UDP on destination port 443, for
example for QUIC, and the server allows it. Share links that request
`packetaddr` are rejected with an unsupported-encoding error.

For VLESS TLS, **Random browser** (`fp=random` in a share link) selects one
supported browser fingerprint and reuses it until the core restarts. The
`randomized` value is currently unsupported. Server authentication applies to
both fixed and randomly selected browser fingerprints.

## Unknown fields

Unknown keys are preserved in `extensions` and re-emitted on write, so a profile written by
a newer build is not silently truncated by an older one. The schema pass reports each one as
the warning `ORD2001`, with a suggestion when a known key is one edit away; the rest of the
profile still applies.

## Schema

`spec/schema/config.schema.json` is generated from the Rust types and committed. Point your
editor at it for completion and inline documentation; the same document backs the language
server, so editor and CLI cannot disagree.

```bash
cargo xtask schema
```

Never edit the artifact by hand: change the type or its doc comment, regenerate, and commit
both.

## Templates, formatting and migration

`ordonnanz template` lists the three shipped profiles — `bypass`, `full-tunnel` and
`server` — and prints one by name. Every template is a fixture, so a template that stops
validating fails CI.

`ordonnanz fmt` rewrites a profile in canonical form and keeps every comment: comments are
re-emitted from the spans recorded by the parser, never reworded. `--check` exits with code
1 when the file is not formatted, which is what a pre-commit hook runs; `--write` rewrites
the file in place.

`ordonnanz migrate` applies forward-only steps from the declared `config_version` to the
current one. Each step replaces only the bytes that describe the version, so comments, key
order and unknown fields survive. A version newer than this build understands is refused
with `ORD2003` rather than guessed, and `--check` exits 1 when a migration is needed.
