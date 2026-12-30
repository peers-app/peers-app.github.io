---
sidebar_position: 7
---

# Contacts

A contact is another Peers user whose public identity (user ID, signing key,
and encryption key) you have saved. Connecting does not share an account
secret or sign either person in on another device.

Contacts are made through [invites](./Invites.md). Both people do not need to
be online at the same time.

People you can connect with live under **Identity → People**. The underlying
records are still contacts.

## Invite someone

1. Open **Identity** and choose **Add person** from the persistent action bar.
2. Show the QR code, or use **Copy link** or **Share…** to send the link through
   any messaging app.
3. When they accept, they appear in your people list and you appear in theirs.

If they are not reachable when they accept, their reply is queued and delivered
when a route becomes available (a direct connection, a shared device, or the
Peers mailbox). Outbound and inbound invites are listed in **Identity →
Activity**, not on the people list. **Pending** is split into work that needs
your decision and work that is waiting on someone else. **History** shows
accepted, declined, expired, and revoked rows.

A one-off contact invite expires after seven days by default and can be used
once. Anyone who has the link before it is used can accept it, so send it only
to the person you mean.

People is a relationship directory, not an address book of raw identifiers.
Rows show whether someone is a contact or known through shared groups. User IDs
stay hidden unless duplicate display names need a short discriminator. Peers
does not create unsigned placeholder contacts from an ID; use a signed invite.
Open anyone in the list, contact or not, to see their profile. You set how far you
[trust](#trust) someone once they're a contact.

## Your profile QR

**Identity → People → Share my profile** shows a long-lived invite that you can
print, add to a business card, or keep on your phone. Anyone who scans it can
send you a contact **request**. Nothing happens until you confirm the request
in **Identity → Activity**.

**Regenerate** replaces the profile QR and revokes every invite link you have
issued so far. Use it if a code has leaked.

## Accept an invite

From any Identity section choose **Use invite**, then paste the link or code,
or use **Scan QR** on a device with a
camera. Peers verifies the inviter's signature and expiry and shows who is
inviting you before you accept. The new contact gets the
[default trust](./Trust.md#without-a-level-set), New User for their first week
and then Known, unless you pick a level there; you can change it later from the
person's details.

Links opened on a device where Peers is installed go straight to this screen.
See [Invites](./Invites.md#opening-an-invite-link) for what happens when a link
is opened elsewhere.

## A contact's details

Open a contact under **Identity → People** to see their name, user ID and keys, and to set how far
you [trust](#trust) them. The name and keys come from the profile they signed, so only they can
change them.

If you connect before someone chooses a name, you may see their user ID or `Unnamed_`
followed by its last five characters. Peers fills in their name when they share it through
a connection, invite or reply. A name from their signed profile stays until they change it.

## Inviting a contact to a group

Once someone is a contact, they can be invited into any of your groups directly
with no new link: see [Groups](./Groups.md#joining-a-group).

## Remove a contact

Open the person under **Identity → People** and choose **Delete**. Peers forgets them on all your
devices, along with the trust level you gave them. If you still share a group, they stay in it and
on your people list as a group member: take them out of a group from that group's members.

## Trust

Saving a contact does not grant them anything beyond the ability to address you
on the Peers network. Trust remains a local choice that you set on the contact.
Until you set one, a contact is New User for their first week, then Known (see
[Trust](./Trust.md#without-a-level-set)). Setting it to **Self** gives that account full control of your devices; see
[Trust](./Trust.md) for what that means and when to use it (a shared kitchen or family hub
signed in to its own account).

To sign in a new installation to your own account, use
[Add another device](./Device-Pairing.md) instead.
