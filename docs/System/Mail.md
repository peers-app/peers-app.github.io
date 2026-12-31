---
sidebar_position: 12
---

# Mail

System Mail lets your package reach another person even when you share no group with them, and
even when none of their devices is online. You mail them a call to one of your tools. Peers
keeps it while it waits for delivery. The receiving device checks your identity and the
recipient's trust settings before running the tool in their Personal, as a call from you.

Mail is encrypted end to end. Only the recipient's devices can open the tool name, arguments
and preview. Anything that carries mail on the way, Peers Services included, sees who it's for
and how big it is, and can tell who sent it; it never sees what it says or which app it's for.

## Taking mail

A tool takes mail when its declaration says so with `mail`:

```ts
import { AccessLevel, defineTool, z } from "@peers-app/peers-sdk/define";

const receiveLetter = defineTool({
  name: "receive-letter",
  usageDescription: "Receive a letter from another person.",
  accessLevel: AccessLevel.None,
  mail: {},
  inputSchema: z.object({ letterId: z.string(), text: z.string() }),
  outputSchema: z.object({ ok: z.boolean() }),
  handler: async ({ letterId, text }, ctx) => {
    const from = ctx.callerUserId; // the verified sender
    // ... check that `from` may do this, then write the letter to your Personal table by letterId
    return { ok: true };
  },
});
```

- **`accessLevel: AccessLevel.None`.** The sender has no role in the recipient's Personal, so
  a tool that takes mail must admit callers at None. Anyone on the recipient's own device can
  call it too, as the recipient.
- **Calls your handler makes are the sender's too,** at None. It can read and write your
  package's own tables. Of Peers' contracts, it can ask System Identity's `getSession` whose
  device it runs on, but a tool that needs Reader, such as System Group Members' `getMembers`,
  refuses.
- **For mail, [`ctx.caller`](../Packages/declaring-a-package.md#ctx-caller) has kind
  `"device"`.** A live call from another device has the same kind. For mail, `deviceId` is
  the device the sender's letter names. Peers checks the sender's key, not their device, so
  don't allow anything on the device id alone.
- **Use `ctx.callerUserId` for the sender's id.** With the default `minTrust`, Peers checks
  the sender's key against the one the recipient knows. Use this id for rules such as allowing
  only the author to edit a message. Never rely on an id in the arguments. If you accept
  [mail from strangers](#who-may-mail) at `TrustLevel.Unknown`, a stranger's user id is a
  claim. Don't grant access on that id alone.
- **Write by your own ids, so a repeat does nothing new.** Mail is delivered at least once.
  Two of the recipient's devices can receive the same mail before either learns that the other
  handled it, and a person can accept a sender on two devices before those sync. If a device
  restarts during a call, it may run your tool again.
- **It runs in the recipient's Personal.** That's where your package's tables are written. A
  package that takes mail is installed in Personal like any other.
- **`minTrust`** (optional) sets how much the recipient must trust the sender for the mail to
  run at once. The default is `TrustLevel.Known`. See [Who may mail](#who-may-mail).
- A private tool can't take mail.

### Notifying the recipient

A tool that took mail can't call System Notifications' `notify` itself: the call is the sender's,
and `notify` acts only for the signed-in user. Instead, return `notification` and Peers notifies
the recipient, with the sender as the person who caused it:

```ts
return {
  ok: true,
  notification: {
    level: "loud",
    title: "Mark",
    body: text,
    key: `letter:${letterId}`,
    link: `package-nav/${packageId}/app?letterId=${letterId}`,
  },
};
```

It takes the same fields as [`notify`](./Notifications.md#sending-notifications-from-a-package),
without `recipientUserIds` and `once`, and the recipient's settings decide how loud it is,
including their setting for that person. Peers refuses a notification that names recipients or
sets `once`: the mail counts as handled, and the recipient isn't notified. Declare `notification`
in the tool's output schema.

One mail makes one notification, even when two of the recipient's devices take it or your tool
runs for it again. Each new mail makes its own, also when it has the same `key` as an earlier
one, such as a key for the whole conversation. Withdraw them later with `retractNotifications`
and that `key`, as for any notification your package sent.

## Sending mail

Declare System Mail as an optional consume and call `send` from a tool handler with that call's
`ctx`:

```ts
import { SystemMail } from "@peers-app/peers-sdk/define";

// In the package declaration:
pkg.consumes(SystemMail, { optional: true });

// Inside a tool handler:
const { mailId, state } = await SystemMail(ctx).tools.send({
  toUserId: blairUserId,
  contractId: LettersContract.contractId,
  version: 1,
  tool: "receive-letter",
  args: { letterId, text },
  key: `${letterId}:${revision}`,
  previewTitle: "Mark",
  previewBody: text,
});
```

- **`toUserId`**: the person. They must be a contact or in a group you share, since mail is
  sealed to the key you have for them. Add **`toDeviceId`** to have only that one of their
  devices take it.
- **`contractId`, `version`, `tool`**: the tool to run on their device, which must take mail.
  Usually it's your own package's contract, so the recipient needs your package too. Until they
  have it, the mail waits on their device.
- **`args`**: the tool's arguments. A mail is at most 64 KB once sealed, so send text and ids,
  not files. To send a file, send its
  [description](./Files.md#sending-a-file-to-another-person).
- **`key`** identifies one mail to this person across your devices. Use a fresh key or include
  a revision for each new send. For ordinary mail, repeating a key while the mail appears in
  `status` returns its current state. After that, Peers can send it again with the same
  `mailId`. A late receipt can make the new send look delivered, or the tool can run again
  if the recipient has forgotten the first mail. The recipient usually remembers it until
  about a day after its `expiresAt`.
- **`expiresAt`**: epoch milliseconds after which it's no longer delivered. The default, and the
  most, is 30 days.
- **`previewTitle`, `previewBody`**: a short description that the recipient's device may show
  before your tool runs.
- **`live: true`** is for information that goes stale quickly, such as a typing indicator.
  The sender tries a direct connection or the mesh, returns `delivered` or `failed`, and keeps
  no outbox entry. The recipient can still accept a request before it expires. Live mail
  expires within five minutes. Set an earlier `expiresAt` if the information goes stale sooner.

`send` returns once the mail is saved on your device: `state` is `queued`. Delivery goes on in
the background, across restarts, until a device of the recipient takes it or it expires.

### Knowing it arrived

Subscribe from your package's worker in the user's Personal to hear about its mail.
`delivered` means the sender received a signed receipt from the recipient. `expired` means
the sender had no receipt by the deadline. The tool may still have run.

```ts
import { type IMailDeliveryEvent, mailContractId } from "@peers-app/peers-sdk";

await ctx.subscribeConsumedEvent(mailContractId, 1, "delivered", async (payload, eventCtx) => {
  const { mailId, key, toUserId, deliveredAt } = payload as IMailDeliveryEvent;
  // ... mark your row delivered, with eventCtx
});
```

`status({ mailIds })` or `status({ keys })` reports where your mail is: `queued`, `sent`
(waiting in the recipient's mailbox at Peers Services), `delivered`, `expired`, or `canceled`.
Delivered, expired and canceled mail can disappear from `status` once it's a week old.
`cancel({ mailId })` withdraws mail that hasn't been delivered. Mail already in a mailbox may
still arrive. A package sees only its own mail.

A delivery receipt says that one of the recipient's devices took the mail. If you need to
know whether the person has seen it, have your package send a read receipt as mail back to
the sender.

## Who may mail

The recipient's trust in the sender decides what happens to mail, against the tool's
`minTrust`:

| The sender is | Their mail |
| --- | --- |
| At or above `minTrust` (by default Known and above) | runs at once |
| Below it, but not Untrusted: Unknown, a new user | waits as a **message request** |
| Untrusted or Malicious | is dropped |

The level is the one the recipient gave the sender (**Contacts →** the person **→ Trust
level**). When they haven't given one, a contact or someone in a group they share is New User
for their first week, then Known (see [Trust](./Trust.md#without-a-level-set)). Anyone else is
Unknown. A positive trust level applies only to mail signed with a key the recipient knows for
that person. Blocking the user ID also blocks requests claiming that ID.

A tool where people write to each other, such as Threads' direct messages, can set `minTrust`
to `TrustLevel.NewUser`, so a new contact's mail runs in their first week rather than waiting.
A request runs by itself once the sender's trust reaches the tool's `minTrust`, whether someone
sets a level or the week runs out, as long as it hasn't expired by then. The device that received
it checks every few minutes, so a request that arrived on a laptop that then sleeps waits for the
laptop. Accepting the sender on another of the recipient's devices runs the request there instead,
if that device has your package and the mail wasn't sent to the laptop alone.

Setting `minTrust` to `TrustLevel.Unknown` lets a stranger's call run immediately. Until
the recipient knows that person's key, their user ID and name are claims in their
self-signed profile. Take that into account before using either to grant access.

A message request waits on the recipient's device until they decide, unless it runs by itself as
above or expires first. Show requests for your tools in your own screen with
`listRequests({ contractId })`, passing your contract's id so you list only your own (each comes
with its `args` and any preview the sender supplied). The person accepts or blocks a sender from
the Peers Console or the CLI. System Mail's `acceptSender` and `blockSender` refuse calls from
package handlers and isolated screens. `acceptSender` records at least Known trust and lets the
sender's waiting requests run. Peers adds the sender to Contacts when their profile is available.
It drops waiting requests for the same user ID signed with a different key.
`blockSender` sets them to Untrusted and drops what of theirs is waiting.

## What to expect

- **Delivery** takes a direct connection to one of the recipient's devices if there is one,
  then the Peers mesh, then the recipient's mailbox at Peers Services, which keeps mail 30 days.
  Mail can wait on the sending device until a route becomes available. A connection or the mesh
  has taken mail only when one of the recipient's devices signs for the letter. An answer from
  any other device on the way doesn't count, and the mail goes on to the mailbox.
- **The sending device sends it.** Your other devices see its status, but only the device that
  sent it delivers it, so mail sent from a laptop that then sleeps waits for the laptop.
- **Store received mail in Personal** so it syncs to the recipient's other devices.
- **Size.** A mail is at most 64 KB once sealed; `send` refuses one that's larger.
- **Limits for each sender.** A recipient's device runs at most 600 arriving calls an hour from
  one sender. It keeps at most 100 of one sender's mails waiting, counting message requests and
  mail for a package that isn't installed, and not counting any that have expired. Mail over a
  limit stays `queued` or `sent`. With `live: true`, the send fails.
- **The mailbox** at Peers Services is used only when both people are registered there
  (creating an account does it, and so does **Identity → Account**). Without it, mail still goes whenever both people's
  devices can reach each other, directly or through the mesh.
- **A failing tool** can still result in a delivery receipt. Send a reply from your package
  when the sender needs confirmation that an action succeeded.
- **Older Peers.** A Peers from before System Mail refuses to load a package whose tool takes
  mail. Update all of the recipient's devices for reliable mailbox delivery.
