# P-11 REALITY server decision

- **Status:** deferred / closed from the current scope
- **Date:** 2026-12-16
- **Decision owner:** autonomous loop after P-01/P-05/P2 closure
- **Related:** ADR-0012, goal `connect-reality-xhttp`, task P-11

## Evaluation

P-11's acceptance is "An Xray client connects" to an ordonnanz REALITY server. That needs
three things that are not present:

1. A TLS 1.3 **server accept** stack (ClientHello parsing, key-share selection, certificate
   signing and CertificateVerify/Finished generation, record encryption and close handling).
   ADR-0012 deliberately built a client-only stack; it states the server side is a separate
   later task and is not required to reach the REALITY server in the connectivity goal.
2. REALITY server-side authentication and fallback: decrypting/sealing the session id with
   the REALITY private key, producing the HMAC-SHA512 certificate proof under the auth key,
   forwarding unauthenticated ClientHello bytes to a configured target without buffering
   assumptions, and generating a certificate compatible with the target's SNI.
3. Xray-interoperable server tests against the pinned Xray-core REALITY implementation.

## Decision

Close P-11 as deferred/out of current scope rather than claiming a server implementation.
The current product and the urgent profile goal are client-only (VLESS + REALITY + XHTTP
client); no daemon/server firewall, release or mobile path exposes a REALITY inbound. The
client implementation, pinned fixtures and client tests remain in place. If server-side
REALITY is reprioritized, start with a server TLS 1.3 accept ADR (and custom ClientHello
session-id handling if built on top of rustls/quinn), then implement P-11 against Xray.

## Evidence

- `spec/adr/0012-pure-rust-tls-client.md` records the client-only scope.
- `docs/goals/connect-reality-xhttp.md` lists client-only TLS/REALITY requirements for the
  goal and states the server side is not required.
- No source files or tests were changed for P-11; the card is closed with this recorded
  scope decision, not with an acceptance pass.