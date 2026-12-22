# Verify a server change

Use this checklist before handing a new endpoint to a client. Work on loopback with a disposable database first. The commands assume the server binary is on PATH.

## Separate the four questions

{{#include media/access.html}}

| Question | Evidence | What remains unproven |
| --- | --- | --- |
| Is the management process responding? | `GET /healthz` returns 200. | Authentication, traffic listeners and client access. |
| Can the operator read the API? | A read-scoped request to `GET /api/v1/stats` returns 200. | Whether a configured account can carry traffic. |
| Did the intended listener start? | The expected inbound appears in stats and the process owns the expected address and port. | Whether the client credential works or a remote network can reach it. |
| Did a specific client use the intended route? | A controlled request completes, its route matches policy and the same client's usage changes. | Other clients, transports, DNS paths and failover behavior. |

The **control plane** stores configuration and answers management requests.
The **data plane** accepts connections and forwards traffic. The two have separate
addresses, credentials and failure modes. A subscription URL supplies profile data.
Anyone holding it may be able to retrieve a credential.

## Follow a change from storage to traffic

{{#include media/provision.html}}

1. Record the active generation, expected bind address, port, routing policy and
   existing usage. Check `GET /api/v1/generations/current`, `/api/v1/inbounds`,
   `/api/v1/clients` and `/api/v1/stats/clients` with authorized read access.
   Keep raw responses private.
2. Before a write, take a verified backup. Plan for interruption and preserve a
   management path independent of the tunnel you are changing.
3. Read the saved inbound back. This server starts Trojan listeners for rows with
   a port and stored inbound credential. Specify the listen IP explicitly. A
   missing or invalid address can select all IPv4 interfaces. The API's
   `--listen` parameter controls a different socket.
4. The server loads listeners and enabled client credentials at startup. After
   provisioning, restart the lab server with the same database. For an existing
   deployment schedule the restart and account for interrupted sessions. Inspect
   startup errors, the listening socket and stats before distributing a profile.
5. Test one enabled client with a distinct credential. Use a controlled destination,
   then compare per-client byte counters before and after. An idle connection may
   disappear from the online list before you inspect it. Quotas depend on the
   client identity, so avoid using a shared inbound password for this check.
6. Verify the intended network path, including DNS and both address families in
   scope. Record the deployed version, observed results and unresolved gaps.

## Interpret failures

| Result | First check |
| --- | --- |
| Connection refused on the API | Confirm the process and API bind address before rotating any token. |
| 401 on stats | Confirm the bearer credential belongs to the database in use and has not been revoked. |
| 403 on a write | Check write scope or the session CSRF requirement. Use the minimum scope needed. |
| 429 | Respect the retry delay and check for a retry loop. |
| Empty stats list | Compare configured rows with eligible listeners at startup. Check for bind errors and missing credentials. |
| Subscription returns 404 | Verify the subscription identifier privately, then check whether the client is enabled, unexpired and within its allowance. |
| Subscription works but traffic fails | Check the advertised host from the client's network. Loopback on a second machine refers to that second machine. Verify the listener separately. |

## Rehearse recovery without replacing the live database

{{#include media/restore.html}}

Use a private lab directory. Choose new file names. Stop the lab server and keep
the original database intact. Backups contain credentials and require the same
access controls as the database.

```bash
ordonnanz-server backup --database control.db --to control.backup.db
ordonnanz-server restore --database rehearsal.db --from control.backup.db
ordonnanz-server token list --database rehearsal.db
```

Check that the expected token names and scopes exist. The list omits their secrets.
Start the restored copy **only in an isolated environment** after verifying the
stored listener addresses. Changing the management port alone does not change
inbound ports. Confirm the expected records, authentication, listener count and
a controlled request. Stop the rehearsal instance before returning to the original.

A generation change selects stored configuration. A database restore replaces data,
including credentials and usage at the backup time. Before a real restore, stop all
writers, preserve the current state and reconcile credentials revoked since the
backup. Check quotas and access again before reopening service.

## Continue into the implementation

- [Operations](operations.md) covers remote administration, sessions, backups and the panel.
- [End-to-end flows](../../FLOWS.md) follows the request through the server and routing engine.
- [Core design and limits](../../COMPATIBILITY.md) separates profile import, protocol support and interoperability evidence.
- [Release process](release.md) describes the evidence required to ship a build.
