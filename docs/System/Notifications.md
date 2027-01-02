---
sidebar_position: 12
---

# Notifications

Peers keeps its own notifications. A package asks for one at an attention level, Peers stores it
for each recipient, and each recipient's devices present it the closest way they can. The desktop
app shows OS notifications, sets the dock or taskbar badge, and keeps a priority alarm going
until the user deals with it (up to 30 minutes). In Peers, the
[notifications view](#the-notifications-view) lists them all.

Dealing with a notification on one device clears it on the user's other devices. A notification
stays in the history for 90 days after it's dealt with; one nobody deals with is removed 90 days
after it arrives.

## The notifications view

- **On a phone or in a narrow window**, pull the header down, or tap the notifications at its
  right end. The view fills the screen. Push it up by the bar at its foot, or use Android's Back
  button, to close it. With a mouse, choose **×**. In the installed app on Android, start the pull
  on the header itself: one that starts right under the status bar opens Android's notifications.
- **On a computer**, select the bell. The view opens down the right side and closes on a click
  outside it or <kbd>Esc</kbd>.

In the Full-screen layout there's a bell instead, which opens the same view.

The phone's header shows the icons of the apps with something waiting, newest first, and how many
notifications there are. Gray icons without a number mean only quiet ones are new. They take the
place of the network status, which is then at the top of the view. With nothing new, there's a
bell and the network status.

The view has one card for each thing that's waiting. Notifications from the same app and group with
the same title share a card, with their number on it. Select it to see each one. Quiet
notifications are one line each. What you've already dealt with is listed under them, by day.

An app can add a picture and buttons such as **Reply** to a card. A button that asks for words
opens a field in the card: press <kbd>Enter</kbd> to send, or <kbd>Esc</kbd> to close the field.
Peers keeps your draft if you close the view or the send fails. Reloading the window discards it.

A button acts on the notification beside it. Once it's dealt with, that notification moves into
history. A link just opens and leaves the notification waiting. If something goes wrong, the card
says why. If the app finished but Peers couldn't acknowledge the notification, pressing again
repeats the action.

Ringing alarms appear at the top. App buttons such as **Stop** act on the first alarm shown.
**Snooze** and **Acknowledge** act on every alarm that's ringing.

| To                                         | On a touch screen               | With a mouse                      |
| ------------------------------------------ | ------------------------------- | --------------------------------- |
| Open what it's about                       | Tap it                          | Click it                          |
| Clear it                                   | Swipe left                      | Point at it and choose **×**      |
| Snooze it                                  | Swipe right, then pick how long | Point at it and choose the clock  |
| Choose how loud that kind is, or turn it off | Press and hold                | Right-click it, or choose **⋯**   |

Quiet ones can't be snoozed. After a clear, **Undo** is at the bottom for five seconds, or until you
clear something else or close the view. **Clear all** clears everything except a ringing alarm. The
moon at the top turns on Do Not Disturb for an hour or until tomorrow morning, and the gear opens
the settings.

The same list is in the Notifications app, beside its settings.

## Attention levels

| Level        | What the recipient gets                                                                                  | Badge                 |
| ------------ | -------------------------------------------------------------------------------------------------------- | --------------------- |
| `priority`   | An alarm: a popup that stays, a repeating sound, and a banner until it's acknowledged, snoozed, or dismissed. | Adds to the number    |
| `loud`       | One popup with sound.                                                                                    | Adds to the number    |
| `quiet`      | One popup without sound.                                                                                 | A dot, until seen     |
| `background` | Nothing outside the Notifications list.                                                                  | Unchanged             |

Priority stops ringing after 30 minutes even if it has not been dealt with. It stays in the
list and badge. Snoozing asks for attention again when the snooze ends.

A notification more than a few minutes old when it reaches a device doesn't pop up or make a
sound; it waits in the list. A fresh one pops up 3 seconds after it reaches the device, and not
at all if it's been dealt with by then, so a message you read where it arrived doesn't flash
up. The badge changes at once. A level is a request: each device does the closest it can, never
louder.

## Sending notifications from a package

Declare System Notifications as an optional consume and call `notify` from a tool handler with
that call's `ctx`:

```ts
import { SystemNotifications } from "@peers-app/peers-sdk/define";

// In the package declaration:
pkg.consumes(SystemNotifications, { optional: true });

// Inside a tool handler:
await SystemNotifications(ctx).tools.notify({
  recipientUserIds: [threadAuthorId],
  level: "loud",
  title: "Mark replied in #general",
  body: "Sounds good, see you at 6",
  kind: "reply",
  key: `message:${messageId}`,
  link: `package-nav/${packageId}/app?threadId=${threadId}`,
});
```

- **`recipientUserIds`**: members of the group the call runs in. Omit it to notify only the
  signed-in user (a timer going off, say). Ids that aren't members are skipped. In the personal
  context only the signed-in user can be notified.
- **`level`**: `priority`, `loud`, `quiet`, or `background`.
- **`title`** is required; **`body`** is optional. Long text is shortened.
- **`kind`**: your name for this sort of notification, such as `reply` or `assigned`. Users can
  set a level for one kind.
- **`key`**: your id for what the notification is about, so you can withdraw it later (see
  [Withdrawing notifications](#withdrawing-notifications)). It can't start with `$`.
- **`once`**: with a `key`, send it once per recipient. Each recipient's copy gets the same id
  wherever it's sent from, so the same notification sent from several of the sender's devices
  (or sent again) is one notification, and arrives once. Later calls with that key do nothing for
  that recipient, even after they've dealt with it, so make the key name exactly one occurrence:
  `reminder:<eventId>:<occurrence>:<minutes before>`, not `reminder:<eventId>`. Use it for
  something every device does for itself, such as a reminder each device books with System
  Scheduler, since bookings don't sync. A Peers that doesn't know `once` ignores it and stores
  each copy.
- **`link`**: the route that opens what it's about. It must start with
  `package-nav/<your package id>/`. Clicking the notification switches to its group and opens
  the link, so read any query parameters in your screen to show the right thing. Switching
  groups reloads the app, so a screen that shows any of the user's groups itself can declare
  `opensAnyGroup` on its route
  ([Screens that show any group](../Packages/declaring-a-package#screens-that-show-any-group)).
  The link then opens in place, with `groupId=<the notification's group>` added, when the
  active group has your package too. Without a
  link, selecting it shows its whole text where it's listed, without switching groups.
- **`expiresAt`**: epoch milliseconds after which it no longer shows as active.

`notify` returns `{ queued }`, the number of recipients it is on its way to. It returns as soon
as the signed-in user's own notification is stored; other people's are delivered in the
background, including to devices that are offline when you call it. Call it after your own
write succeeds, and don't let a failure to notify fail your tool: wrap it in `try`/`catch`.

Like other system contracts, `notify` can only be called inside a tool run, not from `onStart`
or a table watch.

## Buttons and a picture

Provide the **Notification Actions** contract to add buttons to cards and ringing alarms, and a
picture to a collapsed card. Keep calling `notify` as usual. Peers asks the user's own copy of
your package what to show and runs the button the user presses there.

Needs Peers 0.35.23 or newer, and `@peers-app/peers-sdk` 0.35.23 to build. Older versions of Peers show
your notifications without them.

```ts
// src/notification-actions.ts
import { implementContract, NotificationActions } from "@peers-app/peers-sdk/define";
import { Messages } from "./data/tables";
import { react, sendReply } from "./messages";

const messageIdOf = (key = "") => /^message:(.+)$/.exec(key)?.[1] ?? "";

export const MyNotificationActions = implementContract(NotificationActions, {
  tools: {
    listNotificationActions: async ({ notifications }, ctx) => {
      const found = await Promise.all(
        notifications.map(async (notice) => {
          const message = await Messages(ctx).get(messageIdOf(notice.key));
          if (!message || message.deleted) return undefined;
          if (message.authorId !== (notice.fromUserId ?? ctx.callerUserId)) return undefined;
          return {
            notificationId: notice.notificationId,
            pictureFileId: message.photoFileId,
            actions: [
              {
                actionId: "reply",
                label: "Reply",
                icon: "bi-reply",
                asksFor: `Reply to ${message.authorName}`,
              },
              { actionId: "heart", label: "❤️" },
            ],
          };
        }),
      );
      return { notifications: found.filter((one) => one !== undefined) };
    },
    runNotificationAction: async ({ notification, actionId, text }, ctx) => {
      const message = await Messages(ctx).get(messageIdOf(notification.key));
      if (!message || message.deleted) throw new Error("That message isn't there any more.");
      if (message.authorId !== (notification.fromUserId ?? ctx.callerUserId))
        throw new Error("This notification didn't come from the message's author.");
      if (actionId === "reply") {
        if (!text?.trim()) throw new Error("Write a reply first.");
        await sendReply(ctx, message, text);
      } else if (actionId === "heart") await react(ctx, message, "❤️");
      else throw new Error("That button isn't available any more.");
      return { ok: true };
    },
  },
});

// src/package.ts
pkg.provides(MyNotificationActions);
```

Both tools run in the group the notification is from. They get its `notificationId` and the `key`,
`kind` and `link` you sent it with, so give each notification a `key` that says what it's about.
When Peers calls these tools, `fromUserId` identifies the sender it verified. Peers leaves it
out for the user's own notifications. In that case the example checks against `ctx.callerUserId`.

- **Use only the notification ids in the request.** Peers asks about up to 50 of your newest
  notifications per group at a time. Leave out any that have nothing to add. Peers asks again
  when its list changes, so an answered question loses its buttons once you leave it out.
- **Answer quickly.** A card shows at once, and its buttons appear when you answer. Read your own
  tables, and don't wait for another device.
- **Each button** has an `actionId` and a short `label`, and can have a Bootstrap `icon`. Set `main`
  on the likely choice, which is drawn filled. Two or three buttons fit on a phone's card in one row.
- **`asksFor`** asks for some words first, in a field with that hint, and passes them on as `text`.
- **`url`** opens an `http(s)` or `peers://` link and runs nothing. A button with any other kind
  of link isn't shown.
- **Return `{ ok: true }` once the action succeeds.** Peers then acknowledges the notification
  across the user's devices. Throw an error to keep it waiting and show the error's message.
  Check that the button still applies. Another device may have got there first, or the user may
  be trying again after an acknowledgement failed.
- **A button that settles other notifications withdraws them itself,** with
  [`retractNotifications`](#withdrawing-notifications): a reply to the last of three messages, say,
  answers the two before it.
- **`pictureFileId`** is a file saved with [System Files](./Files) in the notification's group. Set
  `isVideo` when it's a still from a video. For one that was
  [mailed to the user](./Files#sending-a-file-to-another-person), set `pictureFromUserId` to who sent
  it. Use a small picture, since it's read whole.
- **For a button only a person may press, check [`ctx.caller`](../Packages/declaring-a-package#ctx-caller).**
  Peers ignores clicks and keys sent by script, but other packages and the CLI can call the tool
  directly. Require both `ctx.caller.kind === "screen"` and `ctx.caller.packageId` equal to your
  package's id.
- **Check who sent it before a button does something that matters.** A member of the group can
  notify the others with any `key`, and words of their own. Before you show "Yes, delete it", say,
  check that `fromUserId` is who wrote the message the `key` names.

The phone's own notifications, which show while Peers is closed, don't have these buttons.

## Withdrawing notifications

When what a notification was about is over (the timer was dismissed, the message deleted),
withdraw it with the same `key`, from a tool handler:

```ts
await SystemNotifications(ctx).tools.retractNotifications({
  key: `timer:${timerId}:${wentOffAt}`,
  recipientUserIds: alertedUserIds,
});
```

- It withdraws your package's unhandled notifications with that key in the current group: the
  signed-in user's, and, on their own devices, those of each member in `recipientUserIds`.
  Withdrawn notifications stop asking for attention and move down to the ones dealt with.
- It doesn't matter which member sent them. Any member can withdraw a key for everyone it went
  to, so whoever dismisses the timer clears the alarm on everyone's devices. Keep the list of
  people you notified (store it with your row), and pass it here.
- Other members' copies are withdrawn in the background, like deliveries, including on devices
  that are offline now. A copy that arrives shortly after it was withdrawn is withdrawn too.
- Notifications created more than a few minutes after the withdrawal aren't touched, so a key
  that names one occurrence (`timer:<id>:<when it went off>`) is safest.
- To replace a notification with a newer one, give the new one a `key` of its own and withdraw the
  old one's. Sent again under a key you've just withdrawn, it arrives withdrawn, and nobody sees it.
- It returns `{ retracted }`, how many of the signed-in user's own notifications it withdrew.
- Withdraw a notification as soon as the user has seen what it's about on screen. Within 3
  seconds of it arriving, it never pops up on that device.
- Devices on Peers 0.33.3 or older don't receive withdrawals from other members. Give
  notifications that should end on their own an `expiresAt`.

## What recipients control

The recipient's settings decide what actually reaches them:

- **Levels by source**: a level (or Off) for a group, an app, a kind, or a person.
- **Priority from people**: a notification another person caused arrives as loud unless the
  recipient allows that person to use priority. An app's priority notifications about the
  user's own things, such as their timers, come through as asked.
- **Do not disturb**: while paused, loud notifications arrive without sound. Priority still
  comes through.
- **When you're away**: how long without input before a computer counts you as away, so loud
  and priority notifications also go to your phone. See [When you're away](#when-youre-away).

Settings are in **Notifications → Settings**, which the gear in the notifications view opens, and
sync across the user's devices. A notification's own card can set the level of its kind too, for
everyone, one person or one group.

## When you're away

While you aren't using any of your devices, loud and priority notifications also go to your
phone, and to any other browser where you turned notifications on. That way you can walk away
from your computer and still hear about what matters.

- A computer counts you as away when its screen locks, when it sleeps, or after a few minutes
  without keyboard or mouse input: 5 by default, set under **When you're away** in
  **Notifications → Settings**.
- The Peers app in a browser counts you as there while its page is showing.
- Loud notifications go to your phone only while you're away from every device. Priority ones
  always do.
- If a notification arrived in the last few minutes before you walked away from your computer
  and you didn't look at it, it goes to your phone then.
- A notification you snoozed counts as new when its snooze ends: a priority one goes to your
  phone again, and buzzes again even if its earlier notice is still showing.
- Snoozed loud and priority notifications can reach your phone even if all your devices are
  asleep when the snooze ends. Dismissing the notification first cancels the push. Do Not
  Disturb that covers the snooze's end holds a loud one's push back; if you resume before the
  snooze ends, it goes out as usual.
- Each notification goes to your phone once, and your phone shows its title and text. Your own
  device encrypts that for your phone's browser, so neither Peers Services nor the browser's
  push service can read it.
- Your phone needs notifications turned on (see [In the browser](#in-the-browser)), and your
  computers need to be connected to Peers Services, which sends the push.

## From the CLI

The tools are on the `System Notifications` contract:

```bash
peers tools run notify '{"level":"loud","title":"Build finished"}'
peers tools run listNotifications '{"activeOnly":true}' --json
peers tools run actOnNotifications '{"action":"dismiss","all":true}'
```

`notify` with `-c <groupId>` and `recipientUserIds` notifies members of that group.

## Where it works

- **Desktop** (Windows, macOS, Linux): OS notifications, the badge, and the priority alarm,
  while the app is running. On macOS, whether a popup stays on screen also depends on the
  Peers alert style in System Settings → Notifications.
- **PWA** (installed web app or a browser tab): browser notifications and the app badge while
  the app is open where supported, and a push while it is closed: when you're away from your
  other devices, or when something arrives and none of your devices is online. See below.

## In the browser

The PWA shows notifications through the browser once you allow it: open **Notifications →
Settings** and, under **This device**, choose **Turn on**. The browser asks for permission. From
then on:

- While the app is open, fresh notifications appear as browser notifications (silent for quiet
  ones, requesting a persistent popup for priority), and supported installed apps show an icon badge. Clicking
  one opens what it is about.
- While the app is closed and you're away from your other devices, a loud or priority
  notification shows with its title and text ([When you're away](#when-youre-away)). Clicking it
  opens the app and what it is about.
- While the app is closed and none of your devices is online, Peers Services sends your browser
  an empty push when something arrives for you. The browser shows **"New activity in Peers"**;
  opening it starts the app, which fetches what was waiting and shows the real notifications.
- Either way, Peers Services and the browser's push service never learn what a notification
  says: the empty push carries nothing, and the text in the other is encrypted for your browser
  by your own device.

What you need:

- **Registered with Peers Services** (Identity → Account). The push subscription is tied to your
  account; without it, **Turn on** explains what to do.
- **Notification permission.** If you once blocked it, the browser remembers: allow notifications
  for the site in the browser's site settings, then come back.
- On iOS, the app must be added to the Home Screen; Safari tabs can't receive push.

**Turn off** stops browser popups and removes this browser's push subscription. The permission
stays with the browser. Signing out also removes the subscription; after signing in again,
choose **Turn on** to enable notifications for that account.

A device or browser that goes a long time without opening Peers may lose its subscription
(browsers drop them; the service drops ones the browser reports gone). When a browser replaces
the subscription itself (Chrome tells Peers), Peers subscribes again and registers the new one
the next time the app runs. Opening the app also refreshes an existing subscription. If
notifications show as **Off**, choose **Turn on** again.

Priority alarms don't repeat their sound outside the app. Browsers that support persistent
notifications may keep the popup on screen; the in-app banner rings while the app is open.

**On Android, your phone decides how a notification gets your attention.** Chrome gives
peers.app its own notification category (**General**, under Peers, if you installed the app).
By default it plays the notification sound, but it doesn't vibrate or pop up as a banner. With
the phone on vibrate, you get only a short, light buzz instead of the sound. For a longer buzz,
whether the phone is on vibrate or the ringer is on, long-press a Peers notification, open its
settings, and turn on **Vibration** (and **Pop on screen** if you want a banner). **This
device** in **Notifications → Settings** says this on Android. Peers can't change these
settings or how long the buzz lasts. Do Not Disturb and bedtime modes silence it like any other
app's notification.

Pushes can arrive late when the phone's connection to its push service has dropped. Each time
one arrives, the app logs `[notifications] away push arrived Ns after it started`
(`peers logs -q "away push arrived" --device <phone>`), so a late one shows whether the delay
was on the phone's side.
