# Troubleshoot a connection

Find the first step that failed. Keep a copy of your last working settings and change one thing at a time. If traffic takes an unexpected direct path, pause sensitive activity while you investigate.

## Where did it stop?

{{#include media/diagnostics.html}}

| Symptom | Check first | Continue with |
| --- | --- | --- |
| Import failed or the profile cannot be selected | **Profiles → Edit profile → Check** | [Profile checks](#profile-checks) |
| A mode is missing or startup fails | **Permissions** and **Connection** | [Startup checks](#startup-checks) |
| Active, but one app fails | **Connections** during a new request | [Traffic checks](#traffic-checks) |
| A name fails or the wrong route wins | **Routing Core → DNS** and **Network Testing → Route trace** | [Names and routes](#names-and-routes) |
| Apps fail after disconnecting | Manual and operating system proxy settings | [Recovery](#recovery) |
| API health succeeds but a client cannot connect | Listener startup, account state and endpoint | [Server checks](operator-checklist.md) |

## Profile checks

Read the first error and its location. A pointer such as `/outbounds/0/server` means the
`server` field of the first outbound. Arrays count from zero. Fix that item in a copy,
then recheck before working through later errors.

- **ORD1002** means an object contains the same key twice. Keep the intended value once.
- **ORD2007** means a value has the wrong type or is outside an allowed set. A numeric port should have no quotation marks.
- **ORD3102** means a tag is reused. Rename the duplicate and check every rule that refers to it.

A warning during import can describe a setting that was left out. Compare the result
with the source before saving. See [Diagnostics](diagnostics.md) for other codes.

## Startup checks

{{#include media/permissions.html}}

If the app cannot contact its background service, check **Core** before changing any
profile. The daemon runs the connection. A helper performs operations that require
extra operating system permissions. A working daemon alone cannot supply missing
helper access.

For a failed tunnel probe, read the first failed or inconclusive check in **Logs & events**.
Check whether the network changed, the account expired or the server is unavailable.
Retry once after correcting the cause. Keep verification enabled. A successful
proxy-only test does not establish device-wide protection.

## Traffic checks

{{#include media/flows.html}}

Create a fresh request from the affected app and note the time. Compare that request
with a working one in **Connections**.

- **Neither appears.** Verify the selected profile and mode. For a manual proxy compare
  both host and port with the listener shown by the app.
- **Only one appears.** Check whether the other app follows system proxy settings or
  uses a different transport. Compare TCP and UDP separately.
- **A flow appears but fails.** Check its decision and transferred bytes. For a rejected
  flow inspect policy. For a proxied flow check server availability and account limits.
  A successful TCP check does not prove that UDP works.

## Names and routes

{{#include media/dns.html}}

1. In **Routing Core → DNS**, query the affected name through the active policy. Check A for IPv4
   and AAAA for IPv6. An empty AAAA result can be normal for an IPv4-only service.
2. In **Network Testing → Route trace**, use the same name, port and transport. Compare with the
   result for the returned IP. Some rules need a hostname and others need an address.
3. Compare both predictions with a fresh live flow. A cached answer, another active
   profile or a missing rule set can explain differences. Record the original result
   before flushing a cache.

For a reproducible example outside the running session, use the [route lab](route-lab.md).
For DNS policy and rule-set files see [Routing and DNS](routing-and-dns.md).

## Recovery

Disconnect using the app. Restore the previous manual proxy setting in each app
that you changed. Compare the system proxy and resolver with the settings you
recorded before connecting. On a managed device ask the administrator before
changing policy. Avoid deleting routes, clearing firewall rules or resetting a
database to troubleshoot one request.

## What to include in a support report

{{#include media/logs.html}}

Record the version, OS, mode, approximate time, last successful step, expected and
observed decision, short error code and whether disconnect restored connectivity.
Replace real destinations with examples. Review every line before sharing.
Keep profile files, QR codes, subscription URLs, tokens, account identifiers, raw
packet captures and database backups private.
