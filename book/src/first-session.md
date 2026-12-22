# Your first desktop session

Start here if you have the desktop app and want to know which traffic will use it. You can follow the first two steps without changing your network.

On the welcome screen, read the mode shown before choosing **Use**. Setup keeps
your current mode if available. Otherwise it suggests an available option.
**TUN only** covers the computer. **Local proxy only** covers just the apps you
configure to use it. Choose **Review options** to inspect service readiness and
select a different mode.

Setup rechecks the mode before saving and leaves your profiles in place. If
options changed, refresh setup. You still choose a profile and press **Connect**
yourself. Skip setup any time and return through **Settings → Onboarding**.

## Watch a desktop session

These silent demos use the desktop interface with simulated service responses.
The orange ring points to the next control. All profiles, checks and traffic are
fictional. No tunnel was started during recording. Use full screen to read small labels.

{{#include media/session.html}}

**Connect and disconnect.** On **Connection**, choose the **local** group,
select **Demo Harbor** under **Active profile**, then set **Connection mode**
to **Local proxy only** and press **Connect**. Once **Active** appears, configure the app you want to use with the
local proxy. That separate step happens outside ordonnanz. After testing, press
**Disconnect**, wait for **Idle** and restore the app’s original settings.

## 1. Check what you have

| What you have | Next step |
| --- | --- |
| The app and a profile from an administrator | Open **Profiles**. Continue below. |
| The app but no server details | Ask your administrator for a profile and the name of a service you should be able to reach. You can practice with the [local example](quick-start.md) in a source checkout. |
| Source files only | Follow [Install](install.md), then the [desktop build instructions](desktop.md#build-prerequisites). |
| A server administration token | Keep it in the administration tool. Ask for a separate client profile. |

For orientation, **DNS** looks up a name such as `wiki.team.example`. A **route**
chooses how a request travels. A **proxy** forwards requests for apps that use it.
A **flow** is one network exchange you can inspect in **Connections**.

A **profile** describes how to reach a server and where to send traffic. A share link or QR code can contain the credentials for that profile. Treat both like a password. Keep a working profile intact while trying another one.

## 2. Import without connecting

{{#include media/import.html}}

1. Open **Profiles**, select a local group and choose **Import profile**. Paste the share link or configuration you received.
2. Check that the server and port match what you were given. If they differ, cancel and confirm the details with the sender.
3. Keep the name suggested by the link or edit it, then press **Import & validate**. A **loss report** identifies settings that changed or could not be carried over. Stop if a certificate, authentication, routing or DNS setting you depend on is missing.
4. On **Connection**, select the group and then the profile under **Active profile**. Importing alone leaves the network unchanged.

A successful check tells you that the program understands the configuration. The server can still be offline, the account can expire and a network can block the connection.

## 3. Choose what should use the connection

Only use modes offered on your device. Start with one of these choices.

| Goal | Choose | What you must do |
| --- | --- | --- |
| One app with its own proxy setting | **Local proxy only** | Enter the local address and port shown by ordonnanz in that app. Record its original settings first. |
| Apps that follow the operating system proxy | **System proxy (proxy only)** | Allow the change and check the particular app you care about. Some apps ignore this setting. |
| Capture device traffic through a virtual network interface | **TUN only** | Open **Permissions** and check helper readiness. Review direct routes and DNS policy before connecting. |

TUN is a virtual interface that lets the routing engine see device traffic. A rule can still send selected traffic outside the tunnel. A local proxy accepts requests only from apps that use its address. If device-wide capture is required and unavailable, stop and resolve the permission issue.

The combined modes add a local proxy listener to TUN. Choose **TUN + local proxy** when a particular app also needs a manual proxy, or **TUN + system proxy** when apps need the operating system setting. Leave these for later unless you need both behaviors.

## 4. Test one request you recognize

1. Press **Connect** once. Wait for startup to finish. If it fails, record the short error and open [Troubleshooting](troubleshooting.md).
2. For TUN, check that startup verification succeeded. For proxy-only modes, an active listener means the local proxy is ready to receive requests.
3. Open **Connections**. From the app you configured, make a fresh request to an approved test destination. A cached page might generate no traffic.
4. Find the new flow by time and destination. Compare its decision with the intended route.

{{#include media/flows.html}}

**Find one request.** In this simulated session, **Connections** shows
one active proxy flow. Enter `outside.example` in **Search flows** and read the
**Active flows** row from left to right. **Demo Browser** entered through **Local proxy**
and reached the **Proxy** decision for port 443. The arrows show 8 KiB sent and
128 KiB received. On your device, search for the actual destination you tested.

| Decision | Meaning | What to do |
| --- | --- | --- |
| Proxy | The rule selected a configured outbound. | Confirm the request completes and the flow transfers data. |
| Direct | The request is intended to leave outside the tunnel. | If unexpected, stop sensitive activity and inspect the matching rule. |
| Reject | Policy blocked the request. | Check the rule in **Network Testing → Route trace** before editing it. |
| No matching flow | This request has not been observed. | Check the app's proxy settings, mode and whether it made a fresh request. |

One working request proves only that case. Check DNS separately if you depend on an internal name. Repeat with a second app if your goal covers several apps.

## 5. Leave the device in a known state

Press **Disconnect** and wait for the session to stop. Restore any proxy settings you entered manually. Check the operating system proxy if you enabled it. Closing a window can leave the managed core running, depending on **Core → Core behavior**.

**Next exercise** — [Predict one routing decision](route-lab.md) or [diagnose a failed connection](troubleshooting.md).
