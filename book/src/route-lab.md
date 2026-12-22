# Predict a routing decision

Check three destinations without opening a connection. This exercise uses the local CLI, a fictional server and two rules. It needs no account, external rule files or administrator privileges.

## Make a prediction

Suppose team sites normally go direct, one team host is blocked and everything
else goes through a proxy. Which rule should win for `ads.team.example`?
Both the exact name and the wider suffix match. Within the domain stage, order
decides which one takes effect.

## Create the sample

Build the CLI from [Install](install.md). The commands below assume `ordonnanz`
is on your PATH. From the workspace root you can replace `ordonnanz` with
`cargo run --locked -p ordonnanz-cli --` in each command.

Save this as a new file named `route-lab.ordn` in a practice directory.
Keep it separate from active profiles. The server name is a placeholder.

```json
{
  "config_version": 1,
  "outbounds": [
    {"type": "vless", "tag": "proxy", "server": "edge.example.com", "server_port": 443}
  ],
  "route": {
    "rules": [
      {"domain": ["ads.team.example"], "outbound": "reject"},
      {"domain_suffix": ["team.example"], "outbound": "direct"}
    ],
    "final": "proxy"
  }
}
```

The outbound tag `proxy` is a local name for the example exit. The reserved actions
`direct` and `reject` mean use the direct path and block the flow respectively.
The `final` field supplies a destination only when no rule chooses one.

## Run the three checks

```bash
ordonnanz check route-lab.ordn
ordonnanz explain route-lab.ordn --domain ads.team.example --port 443
ordonnanz explain route-lab.ordn --domain wiki.team.example --port 443
ordonnanz explain route-lab.ordn --domain outside.example --port 443
```

Expect zero errors and warnings. In each JSON report read the `decision` object
before the detailed trace. Rule indices start at zero.

| Input | matched_rule | stage | outbound | Why |
| --- | --- | --- | --- | --- |
| `ads.team.example` | `0` | `domain` | `reject` | The exact exception appears first. |
| `wiki.team.example` | `1` | `domain` | `direct` | Only the suffix matches. |
| `outside.example` | `null` | `final` | `proxy` | Neither rule applies. |

The report always includes `decision.final`. Read `decision.outbound` for the
actual choice. A null rule index is expected on a fallback.

## Compare two decisions on desktop

{{#include media/trace.html}}

Open **Network Testing → Route trace**. Keep **TCP** and port **443**, enter `ads.team.example`
and press **Trace route**.
Under **Decision**, desktop rule **#1** corresponds to CLI index `0`. It selects
`reject`. Replace the destination with `outside.example` and press **Trace route**
again. **Matched rule** now reads **final** and **Outbound** reads **proxy**.

The desktop evaluates the active configuration. Saving the practice file alone
does not load it into the app. Your results can differ. To see what actually
happened to a request, [find its flow in Connections](first-session.md#4-test-one-request-you-recognize).

## Change one input

```bash
ordonnanz explain route-lab.ordn --ip 192.0.2.10 --port 443 --network tcp
```

There is no hostname in this query. Neither domain rule can match, so the
fallback selects `proxy`. The CLI simulates the supplied fields. It does not look
up an address, start the tunnel or send a test packet.

## Apply the lesson to your own profile

1. Keep a working copy and check the candidate before applying it. In particular,
   confirm every direct exception is intentional.
2. If a rule refers to a geographic list, supply the matching catalog directory
   with `--rule-sets`. The checker can accept a valid reference even when the
   simulator has no local data for it. Missing data is a reason to stop the comparison.
3. Use **Network Testing → Route trace** with a real, approved destination and the same transport
   and port. Compare the active profile, DNS answers and observed flow in
   **Connections**. A static prediction is only as accurate as its inputs.
4. If the live decision differs, restore the known working profile before sending
   sensitive traffic. Follow [Names and routes](troubleshooting.md#names-and-routes).

For the matcher stages and resolver choices see [Routing and DNS](routing-and-dns.md).
