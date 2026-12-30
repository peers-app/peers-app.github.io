---
sidebar_position: 9
title: Devices
---

# Devices

**Identity → Devices** lists only installations signed in to the current
account. The personal `Devices` table can also contain devices observed for
other users, but those records never appear in this account-management view.
It is separate from [Network Viewer](./Network-Diagnostics.md): Devices is
where you name, pair, and forget installations; Network Viewer is the
connection diagnostic.

The current installation comes first, marked **This device** on the right.
Every other row shows its online/offline state and, when connected, its latest
path there. Each row shows the device's name and when it was last seen. Open a
row for its ID and management actions. **Forget** stays on the
detail screen rather than being a dominant list action. For another desktop
device, the detail screen also shows its app version and **Update & restart**
(see [Update another device](./App-Updates.md#update-another-device)).

## Add a device

**Add device** in the persistent Identity action bar (or **Settings → Add
another device**) opens
`#identity/devices/pair`. The new device must be signed out and showing a code.
See [Add another device](./Device-Pairing.md).

From a signed-in terminal:

```bash
peers devices pair 7-guitar-revenge-tunnel
peers pair 7-guitar-revenge-tunnel
```

Both commands are the same ceremony.

## Finding and reconnecting to devices

Peers starts connecting as soon as it has your identity and device lists, before every app
has loaded. It tries the devices it knows, from your own device list and each group's, and
keeps enough healthy connections to reach your data. On a desktop or headless host, local
connections start alongside Peers Services instead of waiting for it.

A desktop or headless host also publishes the local network addresses it accepts connections
on. They're signed with your account's key and stored with the device in your own device list
and in each of its groups. Other desktops and headless hosts can use those addresses to
reconnect directly, even while Peers Services is unavailable. If a device moves networks or
changes its address, Peers can find it through another connected device or Peers Services.
A device answering at an address must still prove it is the device expected. A connection from
another account that gives the ID of one of your devices, or of a group member's, is refused.
If Peers doesn't know yet whose ID it is, a connected device keeps its place when another account
gives the same ID, unless it's your own device that connects.
The phone app publishes no addresses; connecting to it needs another connected device or Peers
Services to relay the connection setup.

Desktops and headless hosts with WebRTC also publish a direct address for the phone app,
which carries the fingerprint of the desktop's own certificate. With your permission, the
phone uses it to connect straight to the desktop on the same Wi-Fi, with no Peers Services
(see [Your phone on your home network](./Phone-on-Home-Network.md)).

Members of a group can see the local network addresses of your devices in that group, and keep
them after you leave it. Each device also remembers, on itself only, which devices it connected
to recently and how, so after a restart it tries those first.

When you come back to the app, it checks its connections and reconnects at once, even after a
short absence. Healthy connections stay open. To catch up on a group's data, a device with
Writer access or above in that group needs to be online: Readers can't supply new group data.

A brand-new device may not know any of its group's devices yet. Pair it with an awake device,
or accept the group invitation while the inviting device is online: that device gives it its
first connection. When Peers knows no device to try, for example two of your own devices that
have never met, it falls back to a broadcast through Peers Services. It retries after a few
seconds, then less often. That fallback can miss when Services is busy, so keeping the
introducing device online is the reliable way to finish joining.

The phone app keeps its Peers Services connection up by reconnecting automatically. If it
can't connect, check its internet access, open an awake device that holds your data, and use
**Connections → Troubleshoot**.

## Devices on different Peers releases

Your devices don't all have to run the same Peers release. In **Network**, open a device's
**Details**. **Peers Release** shows the release and sync protocol reported for that connection.

A newer release can make a kind of change to your data that an older release doesn't
understand. An older device on sync protocol 1 or later keeps those changes and passes them on
to your other devices. Until it updates, it may show a row as it was before, or not show the
row at all. Once it updates, it applies what it kept. Editing the same field on the older
device before then replaces a change it couldn't show, as any later edit does.

A newer release can add a detail to something your devices already share, such as a new
setting on a group. A device on a release after 0.34.5 keeps that detail and passes it on, and
its own edits leave it in place, even before it updates. A device on 0.34.5 or earlier drops
it from its copy, and its edits can remove it for every device, so update those devices before
you rely on the new setting.

A newer release can also add a feature whose data an older release has nowhere to keep. An
older device doesn't keep that feature's data or pass it on to your other devices, and
everything else syncs as usual. It gets the data once it updates, and so do devices that sync
through it. So update a device before you rely on it for a new feature. A device on 0.34.2 or
earlier can also stop getting other updates from a device that has such data, until it
updates.

*Sync protocol 0* in **Details** can mean the peer runs an older release or reported a protocol
number this device couldn't read. This device sends it only the kinds of change protocol 0
understands. Check both devices for Peers updates.

Rarely, a release can't work safely alongside much older devices. A device on that release then
stops syncing with them and logs which one to update ("update Peers on that device"). In that
device's **Details**, **Peers Release** says *Too old for this device to sync with*. Everything
else still works over the connection, including updates and diagnostics, so you can update the
older device from another one ([Update another device](./App-Updates.md#update-another-device)).

## What is encrypted, on which transport

Peers authenticates both devices and encrypts all traffic after connection
setup, including RPC calls, sync traffic, and file streams. Encryption is
required on every supported transport; you don't need to enable it separately
for local connections, remote connections, or pairing.

| Transport | Used for | What to expect |
|---|---|---|
| `ws://` (LAN, headless, Electron) | Same-network devices, `peers-headless` hosts | Device traffic is encrypted even without TLS |
| `wss://` / `https://` (TLS WebSocket) | Direct peers and the Services signaling link; Services relays device messages, while sync needs a direct device connection | Device traffic is encrypted, with TLS providing additional protection |
| `wrtc://` (WebRTC data channel) | Peers whose listeners are unreachable; the PWA’s transport when it can’t connect directly | Device traffic is encrypted |
| `wt://` (WebTransport) | The PWA to a desktop on the same Wi-Fi ([Your phone on your home network](./Phone-on-Home-Network.md)) | Device traffic is encrypted, inside the session’s own TLS |
| Device pairing socket | Credential transfer to a new device | Encrypted, including the credential transfer; the rendezvous that sets it up runs through the Peers service (see [What the service can see](./Device-Pairing.md#what-the-service-can-see)) |

**Which transport two devices use.** Desktop and headless hosts prefer a WebSocket when either
can reach the other's listener (the desktop app listens on port 3333). WebRTC can connect them
when their listeners are unreachable. On a local network a WebSocket is usually several times
faster, so desktop and headless hosts periodically try to replace WebRTC with a WebSocket.
Allow inbound TCP port 3333 on desktop hosts to enable this on your LAN, and UDP port 3333
for the phone app's direct connections. `peers devices` shows each connection's address;
WebRTC ones start with `wrtc://`, and the phone app's direct ones with `wt://`. An upgrade can interrupt
calls in flight; see [Remote call failures](../Packages/contracts.md#remote-tool-calls-across-devices).

**Older devices.** A device on a build from before 0.25.7 can't encrypt frames,
so connections to and from it are refused with "Device … does not support frame
encryption; update Peers on that device to connect". Your other devices can't
connect to it, so update it on the device itself:

- **Desktop app:** it checks the release feed at launch, downloads the update,
  and installs it the next time Peers quits (see [App updates](./App-Updates.md)).
- **PWA:** it downloads the new version while it's open and runs it the next time it opens
  after every Peers tab and window in that browser has closed, including the installed app
  (see [App updates](./App-Updates.md#the-pwa)).
- **Headless host:** it doesn't update itself. Rebuild it from a current
  `peers-headless` (`npm run build`) and start it again.

`peers devices` ([CLI](./CLI.md#peers-devices--direct-connections)) marks each
verified connection `encrypted`.

Your own devices trust each other as Self, so you can control one from another (see
[Trust](./Trust.md)): administer its packages with `peers packages … --device <deviceId>`
(see [Administering your other devices](./Packages.md#administering-your-other-devices)),
inspect or screenshot its UI with `peers ui … --device <deviceId>`, and restart it with
`peers app restart --device <deviceId>` (see [System Host Shell](./Host-Shell.md)).

## Using Peers in a browser

The PWA runs one tab per account in a browser profile. Other tabs show **Peers is open in
another tab**. Choose **Use it here** to move the device to that tab. Peers finishes pending
work and saves its data before the new tab starts. The old tab then shows the same choice.
A window that opens because you shared something to Peers from another app moves the device to
itself without asking.
If the owner is frozen in the background, return to it so it can finish the handover.
Peers requires a browser with Web Locks to keep your data safe across tabs. If your browser
cannot start Peers, update it or use a supported browser.

A browser profile is signed in to one account at a time. Once a tab has signed in, a tab still
showing the sign-in screen can't sign in to another account. Reload it to open the account that is
signed in. To switch accounts, sign out first.

Peers keeps your data in the browser's file storage and reads only what it needs, reducing
pauses when opening large groups and saving changes. Data from an earlier version of Peers
moves into file storage the first time you open each group, so a large group may pause briefly
that once. Peers asks the browser to retain this data when space runs low, but the browser
may decline. Keep another device synchronized with data you need to preserve. Safari, and
private windows in some browsers, keep your data the earlier way, in memory and saved after
each change, which is slower for large groups. If Peers says it can't open your data in this
browser right now, reload the page. If that doesn't help, sign out and sign back in: Peers
then syncs your data again from your other devices. Signing out removes local account data,
so make sure another device has it first. Databases used by another account still open in a
different tab stay until that account also signs out.

Sandbox packages run while the PWA is open, and pause when the browser freezes it. Scheduled
work catches up when the page resumes or the app is reopened. Privileged packages require
desktop or headless. Packages that use the internet fetch from the browser, so they reach only
sites that allow it. Weather can refresh and Voice Hub can call OpenAI with your configured key.
News's default feeds fail with a browser read error; see [System HTTP in a browser](./HTTP#in-a-browser).

## Devices and people from code

Two read-only system contracts list the devices and people a data context knows of, for the
[CLI's prompt](CLI.md#repl), the [Console](Console.md) and agents:

- **System Devices** has one table, `Devices`: each device's `deviceId`, its owner's `userId`,
  the `name` you gave it, the `reportedName` it gives itself, its `trustLevel`, and when it was
  `firstSeen` and `lastSeen`. Your Personal one has every device you know of. A group's has its
  members' devices. In a group, `lastSeen` estimates when the device was last connected, using
  that device's clock. It updates on connection if the time is at least an hour old, then about
  hourly while connected. A device that's running but not connected to that group can also
  update it, for example when its network address changes.
- **System Users** has one table, `Users`: each person's `userId` and `name`.

You can read them with `get`, `list`, `count` and `findOne`, or follow them with `dataChanged`,
at Reader. You can't write them: pairing, sync and each person's signed profile keep them. A
filter, sort or text search reads only these fields. How to dial a device, keys and signatures
aren't shown.

At the prompt they're `peers.Devices.devices` and `peers.Users.users`, and `Devices` and `Users`
name what's in them:

```js
peers.Devices.devices.list({ userId: "<userId>" }, { sortBy: ["-lastSeen"] })
Devices.pc                     // your PC: its fields, and the tools it has
Users.blair.devices.phone      // Blair's phone
```

## Pending device invites

Device admission uses the same `Invites` table as [contacts](./Contacts.md) and
[groups](./Groups.md), with `type: "device"`. Nothing creates those rows yet.
No admission actions exist for those rows yet, so they stay out of
**Needs your attention** and the Devices badge. The UI will surface them only
when a real decision flow exists.
