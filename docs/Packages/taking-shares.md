---
sidebar_position: 3.8
title: Taking what other apps share
---

# Taking what other apps share

On an Android phone with Peers installed from Chrome, Peers is in the system's Share list. When
someone shares a link, some text, photos, videos or audio with Peers, it opens the screen of an app
that takes shares. Yours can be one: say so on its route, and read the share when it opens.

Needs Peers 0.35.14 or newer. Older ones ignore the route's field and never offer your screen a
share.

## Say your screen takes shares

```ts
// src/routes.ts
const appScreenRoute: IPeersUIRoute = {
  packageId,
  peersUIId: appScreenId,
  path: `package-nav/${packageId}/app`,
  uiCategory: "screen",
  takesShares: true,
};
```

Use your screen's tab path, such as `package-nav/<your package id>/app`, without a trailing
slash. Regular expressions can't receive shares. If several of your routes match that path,
give the screen that takes shares the highest `priority` among them.

Leave `shareId` out of the route. Peers supplies it for each share. If your path needs other
parameters, use `URLSearchParams` to format them so the path matches when Peers opens it.
For example, `new URLSearchParams({ mode: "save copy" }).toString()` gives `mode=save+copy`.

## Read the share

Peers adds `shareId` to the query in your screen's `path`, keeping any other parameters.
Watch the path for changes so you can take a share even when your screen is already open.

```tsx
import { type ISharedContent, mainContentPath, takeShare, useObservable } from "@peers-app/peers-ui";
import { useEffect } from "react";

export function useShares(onShare: (share: ISharedContent) => void) {
  const [path] = useObservable(mainContentPath);
  const shareId = new URLSearchParams(path.split("?")[1]).get("shareId");
  useEffect(() => {
    // Older Peers versions have no takeShare.
    if (!shareId || typeof takeShare !== "function") return;
    void takeShare(shareId).then((share) => share && onShare(share));
  }, [shareId]);
}
```

You can leave `shareId` in your path once it's used: `await takeShare(shareId)` gives you
`undefined` when the share is gone, such as after a restart of Peers. Otherwise you get an object
with these fields.

| Field | What to expect |
|---|---|
| `text` | What was shared as text. **Look for a link here first:** most Android apps, TikTok and YouTube among them, put it in the text, sometimes with words around it. |
| `url` | The link, from the few apps that send one separately. |
| `title` | A title, when the other app gives one: often what the link leads to, and sometimes only the app's name. It makes a good caption for a link shared without words. |
| `files` | An array of `File` objects in the order shared. Peers skips empty files. A share can include both files and a link. |

- **Read it when your screen opens, once.** Reading it removes it. If Peers reloads before your
  screen has read it, it can't be read after. Keep what you need, in a draft, before anything can
  reload your screen.
- **Expect a fresh start.** Android closes the installed app's window before it delivers a share, so
  Peers starts again even when it was open. Save drafts as people type, not when they leave: a share
  can end your screen at any moment, in the middle of a sentence. Keep each one on the device, such
  as in `localStorage` or a `deviceVar`, and put it back when your screen opens.
- **Ask where to send it before publishing.** Choosing Peers leaves the group or recipient up to
  the person sharing.

Peers normally keeps the share on the device until your screen reads it. If your screen never
reads it, Peers removes it the next time someone shares to Peers at least a day later.

If the browser has cleared Peers' offline support, it can send the share to Peers Services.
Services opens Peers without reading or saving the share. Let Peers load online, then try
sharing again.

## Send a link without your screen

Peers takes a few seconds to start on a phone. When the share is a link or some text, Peers can show
a **Send to** list at once instead, and send it through your app while the rest of Peers loads. The
person picks one or more people or groups, taps **Send**, sees **Sent**, and is back where they were.
Your screen never opens.

To offer it, provide the **Share Target** contract. It has two members: `shareChoices`, whom the
person can send to, and `sendShare`, which sends to one of them.

Needs Peers 0.35.15 or newer, and `@peers-app/peers-sdk` 0.35.15 to build. Older versions of Peers
open your screen with the share, as above, so keep `takesShares` on your route.

```ts
// src/share-target.ts
import {
  deviceVar,
  implementContract,
  type IShareChoices,
  ShareTarget,
} from "@peers-app/peers-sdk/define";
import { Posts } from "./data/tables";

const shareChoices = deviceVar<IShareChoices>("shareChoices", { defaultValue: { choices: [] } });

export const MyShareTarget = implementContract(ShareTarget, {
  tools: {
    sendShare: async ({ sendId, sentAt, url, text }, ctx) => {
      const posts = Posts(ctx);
      if (!(await posts.get(sendId))) {
        await posts.save({ postId: sendId, authorUserId: ctx.callerUserId, createdAt: sentAt, url, text });
      }
      return { ok: true };
    },
  },
  observables: { shareChoices },
});

// src/package.ts
pkg.provides(MyShareTarget);
```

Your screen keeps the choices current. In a screen, import `deviceVar` from
`@peers-app/peers-sdk`, not from `/define`: only that one is shared with the rest of your package.

```ts
// In your screen
import { deviceVar, type IShareChoices } from "@peers-app/peers-sdk";

const shareChoices = deviceVar<IShareChoices>("shareChoices", { defaultValue: { choices: [] } });

await shareChoices.loadingPromise;
shareChoices({
  choices: [
    { groupId: family.groupId, name: "Family", detail: "Ana, Ben and you", icon: "bi-house-heart" },
    { groupId: myUserId, name: "Only me", icon: "bi-lock-fill", color: "#8bd5ca" },
  ],
});
```

- **Peers reads the choices from your package in Personal,** and lists them in your order, so put
  whoever they send to most at the top. Your screen has to have run there once on that phone before
  the list has anyone in it. Until then, or when the list is empty, Peers opens your screen instead.
- **`sendShare` runs in the choice's own `groupId`,** once for each choice the person picked. Offer
  each group, and each person, only once: two choices with the same `groupId` and `toUserId` get the
  same `sendId`.
- **To offer one person,** set the choice's `toUserId`, and the `groupId` your app sends to people from.
  `sendShare` gets the `toUserId` and has to send it to them, for example by
  [System Mail](../System/Mail). Give it a few seconds to go: when `status` still says `queued`, answer
  `{ ok: true, waiting: true }`, and Peers says that it hasn't reached them yet instead of **Sent**.
  The example above only saves to groups, so it offers no people.
- **Offer only groups your package is installed in,** since `sendShare` runs there.
- **Save under `sendId`, and check for it first.** If the person closes Peers before it has finished,
  Peers sends again the next time it starts, with the same `sendId` and `sentAt`.
  A `sendId` doesn't sort by time, so order by `sentAt`.
- **Answer `{ ok: true }` once it's saved.** For a group, Peers then waits up to 8 seconds for
  another device to have it before it says **Sent**. Otherwise it says that it hasn't reached the
  group yet, and that it goes out the next time the person opens Peers. In Personal it says **Sent**
  within 3 seconds, whether or not another of their devices has it yet. If `sendShare` throws, Peers
  tries again the next time it starts, for a week.
- **A link that comes without words starts with the share's `title` as its caption,** which the person
  can change or clear, and `sendShare` gets it as `text`. A title that only names the site is left
  out. Versions up to 0.35.17 leave out every title.
- **Files still open your screen,** and so does **More options** on the list.
- **When several of your packages offer choices,** Peers lists those of the first one it finds.

## Which app opens

A link or text shows the **Send to** list when an app offers one. Everything else opens an app's
screen:

- **One app that takes shares** in the active group opens at once.
- **With several,** Peers asks which.
- **When the active group has none,** Peers switches to Personal and looks there.

If you close the list without choosing an app, Peers discards the share. If no app can take it,
Peers tells you and discards it. If Peers says it couldn't keep the share, check the free
space on your phone and try again.

## Where it works

Only Android, in Peers installed to the Home Screen from Chrome or another Chromium browser. A phone
that installed Peers before this release gets it when Chrome next updates the installed app, usually
within a day or two of opening it. Safari doesn't let web apps into the iPhone's Share sheet, so
offer a **Paste** button there: `navigator.clipboard.readText()` works from a tap.

## Related topics

- [Routes and UI](./routes-and-ui)
- [Isolated screens](./isolated-screens)
- [Files](../System/Files)
