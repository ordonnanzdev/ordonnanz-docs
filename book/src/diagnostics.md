# Diagnostics

Every diagnostic carries a stable code, a severity, a JSON Pointer and one line of message.
Codes are never reused for a different meaning, because suppressions and CI baselines
reference them by name.

For connection symptoms without a checker code, start with [Troubleshooting](troubleshooting.md).
The prefix identifies the kind of check. A file check alone cannot establish the live route,
resolver behavior or platform readiness.

## Layers

{{#include media/check.html}}

| Prefix | Layer | What to inspect |
| --- | --- | --- |
| `ORD1xxx` | Syntax | Syntax and duplicate keys |
| `ORD2xxx` | Schema | Field names, values and types |
| `ORD3xxx` | Semantics | References, duplicate tags and conflicting ports |
| `ORD4xxx` | Routing | Ordering, shadowing and rule conditions |
| `ORD5xxx` | Leaks | Potential unintended egress in routing or DNS policy |
| `ORD6xxx` | Platform | Requested capabilities and target requirements |

## Implemented today

| Code | Severity | Meaning | Fix |
| --- | --- | --- | --- |
| `ORD1001` | error | The document is not parseable | no |
| `ORD1002` | error | Two members of one object share a key | remove either definition |
| `ORD1005` | error | A string or block comment never terminates | close it |
| `ORD2001` | warning | A key is not part of the schema | rename to the closest known field |
| `ORD2003` | error | `config_version` is not understood by this build | set `config_version` to the supported version (or run `ordonnanz migrate`) |
| `ORD2007` | error | A value has the wrong type or an unknown enum member | replace a numeric or boolean string with the literal it spells |
| `ORD3101` | error | An inbound, outbound or resolver has an empty tag | no |
| `ORD3102` | error | Two definitions share one tag | rename the duplicate (`tag-2`, …) |
| `ORD3103` | error | Two listeners bind the same address and port | no |
| `ORD3104` | error | A route matcher value cannot be compiled (invalid `domain_regex` or `ip_cidr`) | no |
| `ORD3105` | error | A reference points at a tag that is not defined | use the closest defined tag (edit distance ≤ 2) |
| `ORD3108` | error | An outbound chain loops instead of terminating | point the cycle's detour at `direct` |
| `ORD3110` | error | An outbound group or its probe settings cannot be used | check group tags, route targets, and probe coverage |
| `ORD3111` | error | The selected connection path cannot enforce required post-quantum key exchange | choose an authenticated TLS profile on a supported runtime |
| `ORD3112` | error | A TLS fingerprint is malformed or combined with REALITY | supply 64 hexadecimal digits for pinned TLS or use REALITY authentication |
| `ORD3201` | warning | An outbound is defined but never selected | no |
| `ORD4102` | warning | A rule can never match because an earlier rule covers every flow it accepts | no |
| `ORD4104` | warning | A rule's conditions contradict each other (e.g. `protocol: http` with `network: udp`) | no |
| `ORD4105` | warning | A referenced rule-set has no freshness metadata | no |
| `ORD4106` | warning | A referenced rule-set is older than the freshness limit | no |
| `ORD4107` | warning | A rule-set metadata sidecar is incomplete, unsigned or has an invalid date | no |
| `ORD5201` | error | A direct rule resolves its name through a tunneled resolver | no |
| `ORD5202` | error | A tunneled rule or final outbound resolves its name through a physical/local resolver | no |
| `ORD5301` | warning | A TUN inbound routes IPv6 by CIDR and nothing captures IPv4 | no |
| `ORD5302` | warning | A TUN inbound routes IPv4 by CIDR and nothing captures IPv6 | no |
| `ORD5303` | warning | A TUN inbound is configured but no rule or final selects a tunnel outbound | no |

The shadowing check (`ORD4102`) is conservative: it proves coverage from domain matchers
(suffixes, keywords, exact names), CIDR containment and the network/process/protocol gates,
and never claims a rule-set or regex rule is shadowed. The leak layer covers direct-with-
tunneled-resolver and tunneled-with-physical-resolver DNS exit mismatches, both uncaptured
address families and a TUN profile with no tunnel outbound. `ordonnanz check --rule-sets <dir>`
(optionally `--as-of YYYY-MM-DD` and `--max-age-days`, default 30) loads `<tag>.meta.json`
sidecars and reports missing metadata (`ORD4105`), stale sets (`ORD4106`) and incomplete,
unsigned or future-dated metadata (`ORD4107`); the check takes an explicit date so reports
stay deterministic. A check
without a fixture is not accepted: the corpus in `tests/fixtures` is the specification, and
a new false positive fails as loudly as a missed error.

Machine-applicable repairs are carried by the syntax codes and by the schema and semantic
codes listed above; the JSON report exports them as edited ranges and the language server
serves them as quick fixes. A semantic repair is offered only when the target is
unambiguous (a closest field or tag within two edits, or a literal a string clearly
spells); otherwise the diagnostic carries no fix rather than guessing.

## Why a JSON Pointer

Tools should never parse line numbers out of a message. The pointer identifies the value
(`/route/rules/0/outbound`); byte spans and line numbers are added by the lossless parser and
by the SARIF renderer, from the same table.
