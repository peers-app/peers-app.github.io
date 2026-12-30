---
sidebar_position: 6
title: Identity
---

# Identity

Identity is the account-management home for people, groups, your devices,
invites, and public account information. Open it as one top-level app; its
sections use distinct routes, so links, reloads, and browser back/forward keep
the selected place.

- **Activity** — requests that need your decision, work waiting on someone
  else, and invite history.
- **People** — contacts and people known through shared groups.
- **Groups** — shared spaces with member counts and your role.
- **Devices** — installations signed in to your account.
- **Account** — your public identity values and Peers Services registration.

Wide screens use a left sidebar. Narrow screens use a horizontal section strip.
The content pane is the only vertical scroll area, so long lists do not create
nested scrollbars.

## Common actions

The action bar remains visible while section content scrolls:

- **Add person** creates a signed contact invitation.
- **Create group** opens the route-backed group form.
- **Add device** starts the account pairing flow.
- **Use invite** previews a pasted, scanned, or opened invite and identifies
  whether it is for a contact or group before anything changes.

On narrow screens, the three add actions are grouped under **Add**.

## Routes

Canonical routes begin with `identity/`:

```text
identity/activity
identity/activity/accept
identity/people
identity/people/invite
identity/people/share
identity/people/:userId
identity/groups
identity/groups/new
identity/groups/:groupId
identity/devices
identity/devices/pair
identity/devices/:deviceId
identity/account
```

Older `contacts`, `groups`, `devices`, `invites`, and `account` links are
rewritten to these routes. Query parameters and detail IDs are preserved.

## Identity values and settings

**Identity → Account** is the place to copy your User ID, public signing key,
public encryption key, and current Device ID. These values are useful for
diagnostics but are not needed in normal lists.

**Settings → User** stays focused on editing the display name, adding another
device, and host-specific sign out. The app version appears in the persistent
Settings footer.

A new name, there or on a new device's welcome screen, changes only the name. You can
set it before the device has synced your profile: your anchors and earlier keys stay as
they are on your other devices.

### Signing key

The **Signing key** card on Identity → Account shows the current public key,
any earlier keys this host replaced (with when and why), and what the key
registry on Peers Services reports when it can be reached.

**Rotate signing key** publishes a new key through every anchor on the profile
that can be written to (Peers Services, during a recovery-email session). An
https anchor cannot be written to from here, so when one is on the profile the
card shows a document instead; place it at every https anchor, then **I've
published this** waits until every anchor lists the new key. Only then does
the host rotate and restart. Until then the current key keeps working. If the
card says it could not confirm the new key at Peers Services, Services may
already have retired the old key. Rotate again on the same device before
restarting Peers. A handshake that presents a different key is accepted only
when those anchors confirm it. The database
key is stored separately from the signing key, so a rotation does not
re-encrypt the database. Secret values (group keys, service tokens) are
re-encrypted under the new key; the old key stays in the credential store
until that finishes, so a crash mid-way is picked up at the next start rather
than leaving a value nothing can open. The memberships, group settings and package releases
you signed with the old key are re-signed with the new one in every group, and so are your rows
in packages' [signed tables](../Packages/declaring-a-package.md#signed-tables), including packages
that aren't running on this device, since other devices check those signatures against your
current key (see [Groups](./Groups.md#who-can-change-what)). Let your other devices sync with
this device before you rotate: a change they haven't sent yet is signed with the old key and
won't be accepted. Before anything changes, a rotation also makes sure this device's copy of
your signed rows is complete; if it can't (a database error, say), a routine rotation stops
without changing anything, so try again, while one for a compromised or lost key goes ahead and
leaves those rows as they were signed. When you publish the document by hand, that check comes
before the document is shown, and if the host restarts before you confirm, confirming changes
nothing: start the rotation again and publish the new document it shows. If rotation warns that some package rows couldn't be
re-signed, Peers tries them again when it restarts; a row it still can't re-sign is signed with
the new key the next time you change it. Your profile also carries the old key's signed
handover to the new one, so the memberships others granted to your old key still count for the
new key, even on devices that never saw the rotation. A recovered key has no handover: after a
recovery, ask each group's founder or an Admin to re-sign your membership. When a device is paired again onto an account whose
old database files it cannot open, those files are moved aside as
`<file>.stale-<timestamp>` rather than deleted.

A device that still holds the old key shows **This device holds an old key**
once an anchor has confirmed the new one. Pair that device again; the notice
clears on its next start, once the device holds the confirmed key.

To pair a desktop again, sign out first. Signing out deletes the signing key and
keeps the local databases, with their key in the system keychain. Secrets stored
only on that device, such as a package's device-scoped HTTP credential, are
re-encrypted under the database key at sign-out, and under your new key when the
device is paired. Synced secrets come from your other devices, already under the
new key.

`peers keys show` prints the key and the anchors. `peers keys rotate` does the
same as the card. See [CLI](./CLI.md#keys) and
[Key Registry](./Key-Registry.md#user-key-rotation).

### Recovery email

The **Recovery email** card binds a mailbox at Peers Services. **Send rotation
code**, then **Open session**, then **Rotate signing key** publishes the new
key there. The session lasts about ten minutes. If the profile also lists an
`https` anchor, open the session and then rotate from the **Signing key** card,
which shows the document to place there. Without a mailbox, Peers
Services refuses the write and the key on this device stays as it is, because
every anchor on the profile must list the new key. If the signing
key is lost and no mailbox is bound, there is no way back into the account.
Removing the mailbox opts out of that factor. A **passkey** on the same
screen opens the same kind of session. A passkey belongs to a website, so the
card works in the web app; the desktop window is not served from a site and
says so. See
[Writing to the peers-services anchor](./Key-Registry.md#writing-to-the-peers-services-anchor).

### Anchors

The **Anchors** card lists the places peers already trust for this account.
**Add** publishes the new list at those places, then stores it here. An https
address has to be serving the new list before the command finishes. **Remove**
does the same with the shorter list. With no anchors left, a lost key cannot
be recovered, and Peers doesn't add an anchor back by itself. You can add one
again later: that list is published at the anchors it names.
`peers keys anchors list`, `add --url`, and `remove --url` do
the same from a signed-in host. A contact adopts the new list, an empty one
included, only after an anchor already on record publishes it.

Your other devices take the new list when they sync. One that hasn't synced yet
can still save your profile with the old list. A device that has the new list
then asks the anchors, and if they publish the new one, puts it back on all your
devices. If the anchors can't be reached, the list saved last stays: check it
with `peers keys anchors list`.

For a contact with no anchors yet, the first list must be authorized by that contact's
identity key. Merely sharing an edited contact profile cannot add a recovery provider.

### How peers decide which key is yours

The key on your personal `Users` row is the key on record. The `anchors` on
that same row are the places peers ask before they believe a different key.
A new user with Peers Services configured starts with that service as the
only anchor. When you sign in or recover an account on a device with no copy of
your profile, it takes the anchor list Peers Services publishes for the
account, so an account that moved to other anchors, or removed them all, stays
that way. The device asks once it has started, so it doesn't wait on Peers
Services, and has Peers Services as the only anchor until the answer comes,
usually in well under a second. If Peers Services doesn't know the account or
doesn't answer, the new device keeps that anchor until another device's
profile syncs or you change the list.

If you turn services on for a device whose stored profile never had a list,
it also asks Peers Services. A list you set or sync while it waits stays in
place, even if it names only Peers Services. Check the list with
`peers keys anchors list` and change it with `add` and `remove`. With
services off, the list is empty and a different key is never confirmed. A
contact invite carries that list, and the new contact stores it with the key.
That is the list later checks use.

Your signature on the row covers your name and keys, not the anchor list.
The list on record is the anchors' decision, not the row author's, so a peer
that keeps its own list beside your profile still holds a row you signed,
and a peer on an older release that does not store the list at all still
verifies it.

A handshake, or a profile row from another device, that presents a new key
is checked against those anchors. One confirming answer and no veto accepts
a rotation immediately: the previous key co-signed the new one. Anything
else — a veto, no answer, or a new key nobody co-signed — leaves the old key
in place. A new anchor list on the row has no say in that. Once the row's key
is accepted, the list is judged by itself: it changes only when an anchor you
already trust publishes the new list. If those anchors publish another list,
the row keeps the list on record, and the rest of it (key, name, picture)
still applies. If none of them answers, the row waits. For a contact with no
anchors on record yet, Peers accepts the first list signed by the accepted
key; that is a trust decision made once, the same as the key itself.

A contact whose stored profile lists no anchors (one saved before anchors
existed, or an account that removed them all) has no anchors to ask. For that
contact a device with Peers Services on asks the key registry instead, and
accepts only a rotation the old key co-signed. A recovery, a veto, or no answer
from the registry leaves the old key in place. So does a contact who changed
keys more than once since this device last saw them, because the old key did
not co-sign their current one. Until a new key is accepted,
accepting an invite to a group that contact belongs to fails with "Key change
is not confirmed by the anchors on record".

Your own device, holding the old key, learns it has been replaced when an
anchor confirms the new one. It does not adopt that key. It has to be paired
again. The reverse case is handled at startup: when a device holds a key its
own profile row does not (a rotation that stored the new key but stopped
before re-signing the row, or credentials an operator replaced after
publishing the key), the row follows the device key once the anchors on
record confirm it. If they do not, the row is left as it is and the device
does not publish its key over it.

### Lost your key

A recovery is a new key that the anchors list without the old key's
signature. Peers that still hold the old key see a notice and wait 72 hours,
measured from when they first saw the anchors confirm the new key. Showing a
peer the key before an anchor lists it starts no wait, so the notice always
has its 72 hours.

A device that still holds the old key can sign a contest. It sends the
contest to contacts in the handshake and posts it to Peers Services when
available. Contacts remember the contest across restarts, even if it arrives
before they see the new key. A contest holds the new key until someone who
can see the notice accepts it. An attacker who controls an anchor
but not the old key cannot produce that contest.

When the wait ends, peers with Peers Services enabled check for contests
there once more. If they can't read the list, they keep the old key and try
again. With Peers Services off, peers rely on contests received in handshakes.
If nobody has contested the recovery, they adopt the new key.

On a signed-out desktop, `peers keys email session --user <userId>` mails a
code to the recovery mailbox, and the same command with `--code <code>` opens a
session. `peers keys recover --user <userId>` then publishes the new key at
Peers Services and signs this host in.

`peers keys recover --user <userId> --manual` prints a document for an operator
instead, and signs this host in once one of the anchors in it lists the new key.
Check that the document lists all the account's anchors before publishing it
at each one. A signed-out host copies the list from the document Peers
Services has for the account. If Peers Services is off, has no record of the
account, or has an outdated list, run the command with `--url` pointing to an
`https` anchor that lists them all. If the chosen anchor gives no answer or
no document for the account, the command stops without printing one.

After sign-in, the command names the other anchors in the document that
confirmed the new key. It leaves out Peers Services for a recovery by email,
or the anchor that confirmed a manual recovery. If it lists any addresses,
it also prints the document to publish at each one. Contacts refuse the new
key and their 72-hour wait can't start while any anchor they check serves a
document without it.

A headless host is never signed out; see
[Headless › Recovering a lost key](./Headless.md#recovering-a-lost-key).

Groups do not follow the recovered key; a member invites the device again.
Values wrapped under the lost key stay unreadable. The account screen shows
the same notice, with **Contest** on your own account and **Accept the new
key** for a contact.

A desktop window that was open on the sign-in screen stays there after the
recovery. Restart Peers to open the recovered account. Until then that screen
can't sign in to another account, or to this one with another key.

## Signatures and encryption

Your signing key is an Ed25519 key. It signs your profile, the memberships
and group settings you grant, your device rows, the package releases you
publish, and rows in packages' signed tables; every device checks those
signatures before it believes them. Your encryption key (derived from the
signing key) boxes device messages and secret values for one recipient, and
each connection between devices seals its traffic with its own keys.

Desktop, headless and browser devices use the same signing and encryption
formats. You can keep your existing keys, verify previously signed releases
and exchange encrypted messages across app versions without configuration.

A signature counts only in its standard form, as the Ed25519 standard
(RFC 8032) requires. Anyone can rework a valid signature into a second,
non-standard form that earlier versions of Peers also accepted; Peers now
refuses that form, so a row relayed with one is rejected. The original
signatures that Peers put on your rows and releases already meet this rule.

To test interoperability in a headless fleet, see
[Headless › Offline / test flags](./Headless.md#offline--test-flags).

## Host-only operations

The System Identity and System Invites contracts control sensitive local-host
operations such as sign in, sign out, pairing, and invite decisions. They are
available to the local UI and CLI host transport only. Mesh callers, including
another device with Self trust, cannot resolve these host contracts remotely.
Installed packages can't call them either, with one exception: a package that
declares System Identity may call `getSession` to learn who is signed in.

See [Contacts](./Contacts.md), [Groups](./Groups.md),
[Devices](./Devices.md), [Invites](./Invites.md), and
[Add another device](./Device-Pairing.md) for the individual flows.
