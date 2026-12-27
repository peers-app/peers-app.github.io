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
| `title` | A title, when the other app gives one. |
| `files` | An array of `File` objects in the order shared. Peers skips empty files. A share can include both files and a link. |

- **Read it when your screen opens, once.** Reading it removes it. If Peers reloads before your
  screen has read it, it can't be read after. Keep what you need, in a draft, before anything can
  reload your screen.
- **Expect a fresh start.** Android closes the installed app's window before it delivers a share, so
  Peers starts again even when it was open. Save drafts as people type, not when they leave.
- **Ask where to send it before publishing.** Choosing Peers leaves the group or recipient up to
  the person sharing.

Peers normally keeps the share on the device until your screen reads it. If your screen never
reads it, Peers removes it the next time someone shares to Peers at least a day later.

If the browser has cleared Peers' offline support, it can send the share to Peers Services.
Services opens Peers without reading or saving the share. Let Peers load online, then try
sharing again.

## Which app opens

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
