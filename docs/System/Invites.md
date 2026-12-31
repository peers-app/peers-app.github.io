---
sidebar_position: 7
---

# Invites

Invites are how people connect on Peers: adding a [contact](./Contacts.md),
inviting someone into a [group](./Groups.md), or joining a group from a link.
One model covers all of them so that every flow works the same way and none of
them require both people to be online at once.

Adding one of your own devices is different — it transfers your account secret —
and uses [device pairing](./Device-Pairing.md) instead.

## The invite token

An invite is a small signed token. It carries the inviter's public identity,
what it grants (a contact connection, or membership in a specific group with a
role), how it can be used (once or many times, until an expiry), and the
inviter's signature. The token is encoded once and can be shown as a QR code, a
link, or plain text:

| Form | Example | Use |
|------|---------|-----|
| Link | `https://peers.app/i#eyJ…` | Messaging apps, email, QR codes |
| Deep link | `peers://i#eyJ…` | Opens the installed desktop app directly |
| Code | `eyJ…` | Paste anywhere; devices without a camera |

The token lives after the `#` in the link. Browsers never send URL fragments to
the server, so the `peers.app` web page that hosts the link can display and
hand it to the app without ever seeing it.

Because the token is signed, whoever accepts it can verify who issued it before
doing anything. Because it names the grant, it cannot be used for anything
else: a contact invite cannot join a group, and a group invite cannot grant a
higher role than it states.

## Invite modes

**Contact invites** connect two people. A one-off invite is used once and
expires after seven days by default. Your **profile QR** (**Identity → People →
Share my profile**) is a long-lived, reusable variant that produces contact
*requests* you confirm individually.

**Group invites** have a role and a mode:

- **Direct** — the inviter picks an existing contact. The contact sees a
  ready-to-accept invite; no link changes hands. This is the simplest path once
  two people are connected. A contact who's already in the group, or already has
  a direct invite to it waiting, can't be invited again: to offer a different
  role, revoke the waiting invite in **Identity → Activity**, then send a new one.
  If the contact has since joined through your link, you can take back the outstanding
  direct invite and they stay in the group.

  A direct invite grants the membership when it's sent, so the contact is listed in the
  group while the invite waits. Declining or revoking it takes the membership back, unless
  you [blocked](./Groups.md#blocking-someone) them meanwhile: then they stay blocked. An
  invite that expires unanswered leaves it, because an acceptance may not have reached
  your device, so the contact stays listed. While the expired invite is in **History**,
  you can invite them again with the same role or another from the CLI (`peers groups invite`)
  or the Invites tools. Peers refuses a new invite if you changed their role, another Admin
  approved them or changed their role, they joined through your link, or one of their
  devices has been seen in the group since you sent the invite.

  If the unanswered invite is gone from **History**, remove the contact from the group's
  member list before inviting them again. Do this too if you're inviting from the member
  list, which offers only contacts who aren't listed.

  If you've [removed the group](./Groups#removing-a-group) when a direct invite is declined or
  revoked, the group stays removed. The invite ends at once, and one of your devices takes the
  membership back after you restore the group, usually within an hour. A membership another
  Admin has granted since then stays.
- **Link, approve each join** — anyone with the link can *request* to join. The
  inviter approves or denies each request. Default lifetime seven days.
- **Link, anyone joins** — anyone with the link is admitted automatically as
  long as the link is valid. Default lifetime one day, maximum 30 days. Use it
  for a quick "everyone in this room" moment and let it expire. The join screen
  may briefly show **Finishing your automatic join** while the request and
  membership packet travel; no person needs to approve it. Each automatic join
  appears in your Activity history.

A link never lowers a role. Someone who [removed the group](./Groups#removing-a-group) from
their list is still a member, so if they come back through a link they keep a role that's
higher than the link's. To give them another one, choose the role when you approve the request
(`peers invites approve <inviteId> --role writer`), or change it on the group's **Members**
screen.

Only Admin or Owner members can issue group invites, and a link cannot grant a
role above the issuer's own.

Your request must reach one of the inviter's devices before the link expires. If their
approval arrives later, you still join automatically while your request is in **History**.
Once the request leaves History (30 days after it expires), look for a direct invite in
**Identity → Activity** and accept it to join.

Only the person who issued the link can approve or deny your request. Ask them for a
fresh link if their identity keys change while your request is pending, or if you want
to ask again after a denial.

## Pending invites

Every invite you issue or receive is a row in your personal `Invites` table,
synced across your devices. **Identity → Activity** is the one inbox:

- **Needs your attention** — contact requests, direct group invites, join
  approvals, and other rows with a decision you can make now.
- **Waiting on others** — invites you sent and requests that are not yours to
  decide yet. Unsupported future device admissions stay here until actions
  exist.
- **History** — accepted, declined, expired, and revoked rows. Activity opens on the
  invites that wait; `#identity/activity?view=history` opens History. In a filtered
  view, **Show all** clears the filter and keeps you on Pending or History.

Section badges count only rows that need your attention. Resource screens link
into Activity when relevant rows exist, but do not keep their own history. The
CLI shows the same rows with `peers invites`.

When someone invites you directly into a group, scans your profile code, or asks to join
through a link that requires your approval, you get a loud notification, once, however many
of your devices are on. Open it to answer in **Identity → Activity**, from whichever group
you're in. Answering on any device clears the notification across your devices. It also
clears when the invite expires, and when its sender takes it back and word of that reaches
you; if it doesn't, the invite stays until it expires. These notifications use the `invite`
kind.

Each person can ask once through an approval link or profile code. To ask again after a
denial, they need a fresh link or code. If someone you've accepted scans your profile code
again while your answer is in **History**, Peers sends another confirmation without asking
you twice. After your answer leaves History, use **Add person** to send them a one-off link.

Peers tells people apart by user ID and key together. Someone who asks under another
person's user ID doesn't use up that person's request: you see two requests, and denying
one leaves the other.

The blue count on the tab bar's **Use Invite** shortcut shows how many invites need your
answer. Select it to open Activity. When none need an answer, it opens the page for pasting
or scanning an invite. **Use Invite** in the network status popover always opens that page.
See [Layouts](../Layouts.md).

`#invites` opens Activity. `#invites/accept` and `#identity/activity/accept`
open the shared paste-and-scan screen. Older `#contacts`, `#groups`, and
`#devices` links open the matching Identity section.

Rows are `pending` until resolved, then `accepted`, `declined`, `expired`,
or `revoked`. Pending rows expire with their token (inbound requests
after 30 days) and resolved rows are purged after 30 days. A declined or revoked direct
invite stays until its membership has been taken back. For a group you still
have, an expired direct invite can stay in History longer so you can invite the
contact again. If you remove the group, the invite can disappear from History
even if you restore the group later.

Actions on a row:

| Row | Actions |
|-----|---------|
| Inbound direct group invite or contact request | Accept · Decline |
| Inbound join request for my link | Approve (optionally with a different role) · Deny |
| My outstanding invite | Revoke |

**Regenerate** on **Identity → People → Share my profile** revokes *every* token
you have issued by bumping an invite epoch that all your tokens carry.

## Delivery

Accepting an invite sends a reply to the inviter. Peers tries, in order:

1. a direct connection to any of the inviter's devices;
2. the Peers mesh, addressed to the inviter's user so any of their devices or
   a shared group peer can forward it;
3. the Peers **mailbox** on `peers.app`;
4. otherwise the reply is kept locally as `queued` and retried when connections
   change and every five minutes.

On each device, reconnects, periodic polling, and the `syncMailbox` tool share
one mailbox sync at a time. A trigger during a sync requests another pass before
the sync finishes, so restored connectivity and newly queued sends are picked up
without posting a completed invite again.

Peers retries pending requests and queued answers, including group approvals and
acceptances of contact requests or direct invites. Keep in mind that requests can
expire and retries stop when the answer leaves **History**. If the request reaches
one of the inviter's devices before the link has synced to it, Peers tries again
later. Opening the same pending group link again also retries the request.

A reply sent directly or through the mesh counts as delivered only when one of
the recipient's devices signs for it. Otherwise it goes to the mailbox or stays
`queued`.

If a device can't save an invite or reply, it leaves the message in the mailbox
so another device can handle it. Once you've freed up space or fixed the problem,
wait for the next sync or run `peers invites sync`. If a join request is still
missing after your devices have synced, ask the person to open the link again
while it's valid.

A join request can't add a group to your list. Your devices ignore requests for
links someone else issued, even if you're an Admin. If you
[remove a group](./Groups#removing-a-group), requests through your own links wait
without reopening the group or admitting anyone. They can go through when you
restore the group if the link is still valid. A request that already waits for your approval
can be approved only after you restore the group.

Replies are signed by the sender and encrypted to the recipient's key before
they leave the device. The mailbox stores only that ciphertext, for at most 30
days, with per-sender rate limits and per-recipient quotas. An account can opt
out of receiving mailbox messages (`PUT /api/v1/mailbox/settings`); invites then
still work whenever both parties share a connection or a mesh route.

Using the mailbox requires the account to be registered with `peers.app`. The desktop
app and the PWA register you as you create an account, or, when you sign in to one you
have, once you've finished or skipped the welcome screen. If
`peers.app` can't be reached then, they try again every five minutes, and invites that
waited for the mailbox go out as soon as it works. **Identity → Account** shows whether
you're registered. A headless host registers only with `--register-services`.
Peers renews your 30-day account token automatically a week before it expires,
and once more if the service rejects it. The service rejects a token as soon as the key that signed in for it
is rotated out, replaced by a recovery, or revoked, so the old key's holder
loses the mailbox at once.

None of this requires `peers.app`. Two devices on the same network, or any
chain of connected Peers devices, can complete every flow described here.

Each rung is exercised end to end by real processes in `peers-e2e`:
`contacts-group.e2e.test.ts` covers the direct and mesh paths with no cloud at
all, including an automatic group join that completes after its route returns.
`invites-services.e2e.test.ts` runs the real `peers-services` to cover the
mailbox while one party is offline, open-link admission through the mailbox,
the `queued` state during a service outage and its retry, and the relay between
two users who share no direct connection. See
[End-to-end fleet testing](./E2E-Testing.md).

## Opening an invite link

`https://peers.app/i#…` opens a small page that says who sent the invite and what
it's for. It reads the token from the fragment on the client and never sends it
anywhere.

- **On an Android phone:** **Install Peers** opens the browser's own install dialog, or, in a
  browser that has none, says where to look in its menu. Open Peers from the Home screen
  afterwards, and the invite is waiting there. **Not now, use the browser** goes on in the
  browser instead. The installed app and the browser share one account, so you can install
  later.
- **On an iPhone or iPad:** the page shows how to add Peers to the Home Screen: **Share**, then
  **Add to Home Screen**. Open Peers from there, and the invite is waiting. Create your account in
  that app, not in Safari: the two keep their data apart. Two Peers icons are apart as well, so
  add only one.
- **In another app's own browser** (Instagram's or Messenger's, for example), which can't add
  Peers: open the page in Safari or Chrome, from that app's menu or with **Copy the link**. An
  account you make with **Continue here anyway** stays in that app.
- **On a computer:** **Open in Peers** for the installed desktop app, **Open in the web
  app**, and the token as a QR code and as text for another device.

An expired invite says so, and you can still create an account.

### If you're new to Peers

One screen asks for your name. Its button creates your account, names the device (Peers
fills in a name, such as "Pixel 9" or "Mac", and **Change** edits it), accepts the invite and
adds whoever sent it at the [default trust](./Trust.md#without-a-level-set).
You're then in the group, or connected to that person. If the inviter has to approve you, the
screen says so and opens the group by itself once they do. You can use Peers meanwhile.

### If you already have an account

The token lands on the **Accept an invite** screen, which shows the inviter and the grant
before you confirm, and lets you pick a trust level for them if they're new to you.

On an iPhone or iPad, the link opens in your browser. Tap **I already use Peers**.
If you use Peers in that browser, tap **I use Peers in this browser**. For the Home Screen
app, tap **Copy the link**, then open Peers. In **Identity**, tap **Invite** (**Use invite**
on wider screens) and paste the link.

## Security notes

- A signed token proves *who issued it*; it does not prove who is holding it.
  Treat unused one-off links like a key and send them to one person.
- An answer to an invite (accepting, declining, denying, or taking it back) counts only
  when it is signed with the key the invite names for the other person. Holding a link or
  code lets someone use it for themselves; it doesn't let them answer someone else's
  request, even under that person's user ID. The one exception is a one-off link nobody
  has used yet, which whoever holds it can turn down. A request or invite that waits on
  your answer is only yours to accept: the person who sent it can't accept it for you.
- An answer also says which device it came from, and nothing proves that part. If your device
  knows the ID as someone else's, such as a member of one of your groups, the invite goes
  through but the device isn't recorded as the sender's.
- Someone who asks to join under the user ID of a contact, a member, or anyone with a profile
  in one of your groups is admitted only with that person's key, or with a new key
  that person's [anchors](./Identity.md#how-peers-decide-which-key-is-yours) confirm. Holding
  a link doesn't let anyone take over another member's place in the group. A person who
  recovered a lost key can join through a link once your device accepts their new key.
- An invite proves which key its sender holds, not that the user ID in it is theirs. When your
  device already knows that user ID, as a contact or as a member of one of your groups, accepting
  the invite is refused unless the key is that person's, or a new one their anchors confirm. The
  same goes for an answer to your own invite. Nothing is saved, and a request or invite that was
  waiting in **Activity** stays there.
- Accepting an invite leaves the new contact at the default trust, New User for
  their first week and then Known, unless you pick a level. Trust is always a
  local decision.
- Group approvals include the group's encryption secret boxed to the joiner, so
  a new member can read and write group data immediately. Only an Admin or
  Owner who holds the secret can produce an approval.
- Before admitting someone automatically, the inviter's device checks that the
  link is still pending in **Activity**. It also checks the signature, expiry,
  invite epoch, and the inviter's current role, and that the person isn't
  [blocked](./Groups.md#blocking-someone) from the group.
