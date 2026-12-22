# Security review (O-09)

Status: closed with no open high-severity findings.

Scope: `crates/*`, `apps/*`, generated artifacts, packaging definitions, container/CI scripts.
Reference implementations under `examples/specs/full-core-spec/repos/` are out of scope.

## Method

- Walked each trust boundary: configuration parsing, privileged helper IPC/polkit, daemon
  control socket, server control API/auth, profile/state persistence, MCP stdio/HTTP tools,
  protocol codecs/transports, platform command execution and release/signing paths.
- Verified that secrets are redacted in `Debug`, errors, logs, control responses and
  persisted state; that privileged subprocesses use fixed absolute paths and arguments; and
  that every mutating surface has an authorization or confirmation boundary.
- Regression tests were added for every fixed finding below.

## Fixed findings

| Id | Severity | Finding | Fix / regression |
| --- | --- | --- | --- |
| SEC-01 | High | `ordonnanzd` wrote its state file (which can contain profile credentials) before restricting it to `0600`, leaving a umask-dependent window. | The temp file is now created exclusively with `OpenOptionsExt::mode(0o600)` and synced before atomic rename; daemon restart tests assert state mode `0600`. |
| SEC-02 | High | `ordonnanz-mcp --http` accepted any bind address with no authentication, letting a remote caller reach mutating tools (including confirmation/apply). | The listener requires loopback and a dedicated bearer token. HTTP exposes validation and local recommendations only. Binary tests cover these restrictions. |
| SEC-03 | High | The root helper resolved `pkcheck` through `PATH` when authorizing peers. | Default authorization uses the absolute `/usr/bin/pkcheck` path; authorizer tests assert the default path and explicit allow/deny/missing behavior. |
| SEC-04 | High | macOS privileged platform actions invoked `route`, `ifconfig`, `networksetup` and `pfctl` by bare name, which could be hijacked by `PATH` in a root helper. | `SystemRunner` maps these commands to `/sbin/...` and `/usr/sbin/...`; unit test pins the mapping while injected-runner tests remain deterministic. |
| SEC-05 | High | Helper peers were authorized only when uid equalled the helper's effective uid; there was no polkit path or explicit denial envelope, and `ordonnanzd up` reported a generic failure instead of `EX_NOPERM`. | Added the `org.ordonnanz.helper.manage` action XML with the `org.freedesktop.policykit.owner` annotation for `unix-user:ordonnanz-helper` (polkit only permits uid 0, same identity or action owner to check another identity), `SO_PEERCRED` + `pkcheck --process` authorization, explicit `RejectReason::PermissionDenied` replies, and daemon exit `77` with an authorization hint; helper/daemon denial tests run in the Linux container. |
| SEC-06 | Medium | MCP evidence could mark success for a partial suite with no full verification contract. | Evidence bundles now expose `contract_complete` (leak/dns/throughput/latency + bound config hash); `claimed_success` requires applied, non-dry-run and full contract completion; an empty/partial/failed/unbound bundle never claims success. |

## Residual risks and accepted boundaries

- Native TLS 1.3 supports configured certificate and REALITY authentication on
  client and server paths. Native clients trust configured pins or REALITY identity
  keys. System-verified transports use their own trust path. Managed secure
  listeners currently serve Trojan. See [ADR-0026](../spec/adr/0026-post-quantum-cryptography.md).
- The server control API has no TLS; `serve` refuses non-loopback binds without
  `--allow-remote`, and TLS termination belongs to a trusted reverse proxy (documented).
- The custom TLS client can offer hybrid key exchange. Coverage depends on the
  negotiated group and the specific transport. Peer authentication has separate
  evidence. The policy rollout and trust boundaries for local credentials, release
  signing and externally terminated TLS are tracked in
  [ADR-0026](../spec/adr/0026-post-quantum-cryptography.md).
- MCP HTTP trusts local native clients holding the dedicated token. Keep the process environment private and never forward this port. The stdio host controls confirmations and must be trusted.
- Local same-user processes can reach the daemon Unix control socket by design (mode 0600 +
  peer-uid check); different uids are refused.
- Systems without polkit must use the documented privileged helper fallback; there is no
  setuid binary and no implicit sudo path.

## Post-quantum migration boundary review

The local candidate covers managed outbound key exchange, secure inbound
Trojan, signed rule sets, DNS audit anchors and desktop policy controls.

| Boundary | Enforcement and evidence |
| --- | --- |
| Profile-to-dialer policy | Profile and per-user settings are validated before connector construction. Require wins in either source. Legacy paths fail admission before dialing. TLS and QUIC verify the selected group at the secure transport. Direct routes stay explicit. |
| Negotiation-to-status | The daemon summarizes observed connector evidence separately from peer authentication. Mixed or pending evidence stays unverified. Desktop guidance uses closed tip IDs, and changes to their visibility use the owner-authorized local settings endpoint. |
| Inbound credential-to-listener | The named credential directory supplies TLS or REALITY material. The listener authenticates before decoding Trojan requests. Fallback forwarding applies to the explicitly configured destination and has a separate connection outcome. |
| Native VLESS Encryption | The versioned wire policy uses a full native 1-RTT exchange and verified application records. The library acceptor owns a bounded replay store. Its caller is responsible for a fresh credential on restart and consistent per-key replay state. See [ADR-0028](../spec/adr/0028-vless-native-encryption.md). |
| Artifact producer-to-verifier | Legacy v1 signatures retain their own read paths. V2 ORDR and DNS anchors bind the version in the signed data and verify both signatures under independently configured keys. Audit verification also checks the record chain. |
| Device and deployment trust | A host run verifies host behavior. Signed packages, native device execution and external control API TLS each need evidence from their own trust boundary. WireGuard companion provisioning remains deferred under [ADR-0029](../spec/adr/0029-wireguard-companion-key-exchange.md). |

Focused positive, denial, tamper, backup and restart results are recorded per
card in the [verification ledger](task/post-quantum-cryptography/tasks.md).

The final macOS candidate passed the strict workspace check with 1,122
tests and seven skips. Separate tests exercised real application relays
against the pinned REALITY and VLESS Native Encryption reference.
Linux musl, Android and Windows compile checks passed for the config,
transport and client core crates. The Linux container gate passed
1,114 tests and verified init units, network namespaces and packaging.
Three privileged TUN and network cases passed separately. The bounded
parser smoke ran 256 inputs. Instrumented fuzzing and signed or on-device builds remain
unverified. The ledger records the loopback latency, transcript size
and process memory measurements with their workload.

## Evidence

- `cargo xtask check --strict` — green (fmt, clippy, workspace tests, artifact drift,
  layering, cargo-deny).
- `tests/e2e/docker-linux.sh` and targeted Linux container tests — green (helper, daemon,
  init units, namespace smoke).
- `cargo test -p ordonnanz-mcp` — stdio/HTTP/eval and non-loopback refusal tests pass.
- `cargo test -p ordonnanz-platform -- macos` — macOS command/frame tests pass; privileged
  utun integration test remains ignored without root.
- Secret redaction/log-scan fixture (`tests/fixtures/logs/redaction.json`) remains green.
