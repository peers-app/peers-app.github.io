---
sidebar_position: 3.6
title: Isolated screens
---

# Isolated screens

Each package's screens run in a sandboxed frame of their own, apart from the Peers window and from
every other package. Your screen can't read another app's page, state, storage or variables, and
no other app can read yours. Your UI bundle gets React, the SDK, `zod` and the package APIs of
`@peers-app/peers-ui` from its frame. Keep using your existing imports.

What a screen reaches, and how, is what this page is about.

## What your screen reaches

- **The contracts your package declares.** A screen's `hostContract` calls reach the contracts
  your package provides and consumes (`pkg.consumes(...)`, API and UI). Except for the four system
  contracts below, it calls as your package, at the user's role in each group. Declare any other
  contract your screens use, including System HTTP, or the call is refused with `Permission
  denied: package … doesn't consume …`. When both devices are up to date, another device treats
  your screen's tool calls as your package's, just as it treats your handler's. See
  [Remote tool calls across devices](./contracts#remote-tool-calls-across-devices).
- **A new version arriving.** When a device gets a new version of your package, its screen can
  open a moment before the device has loaded that version in the group. Its calls then wait for
  the load, up to about 10 seconds. If the version still hasn't loaded, the screen reaches only
  the four system contracts below, and only to read, even ones your package declares. Its other
  calls are refused with the same `Permission denied` until it has; a retry after that goes
  through.
- **What Peers' own components use.** Mention chips and the editor's mention picker, group colors
  and icons, pieces, and `useFileUrl` work in every screen without declaring anything. Without a
  declaration, the built-in providers for System Mentions, System Groups, System Contract Catalog
  and System Files give the screen read-only access. To save a file from a screen, declare
  System Files (`pkg.consumes(SystemFiles)`). Otherwise the save is refused with `Permission denied: 'startSave'
  needs Writer (40): package … doesn't consume …, so its screens can only read it`. A screen
  reaches these four as the signed-in user, on this device. Omit the target device when calling
  them. An isolated screen can only read Peers' group looks, even when your package declares
  System Groups. People change colors and icons in the group switcher or Group details.
- **Admin tools.** A tool that refuses package callers also refuses a screen calling as its
  package. Use Peers or the CLI for System Packages and App Updates.
- **The tables Peers shares with screens, read only.** `Groups`, `GroupMembers`, `Users`,
  `Devices`, `Packages` and `PackageVersions` can still be read from a screen, and your own
  package's tables read and written. Other legacy calls, such as `dbQuery` or writes to those
  tables, are refused. Prefer contracts: these reads will move to them.

## Variables and storage

- **Persistent variables** you declare in a screen (`deviceVar`, `userVar`, `groupVar` and the
  rest) are your package's own: they're stored under your package's id, the same variables your
  worker gets when it declares one with the same name. A screen can read, but not change, the few
  Peers keeps for every screen: this device's id, the active group, and the theme.
- **Secret variables** (`{ isSecret: true }`) can be set from a screen but never read there, so a
  settings screen can save an API key. While one is set, a screen reads `••••••••` in its place,
  and while it's empty, its empty value. Writing `••••••••` back leaves it as it is (that exact
  string never changes any screen variable), and writing an empty value or deleting it clears it.
  Your package's code can't read it either: name it in a
  [`pkg.network` credential](../System/HTTP#credentials), and Peers adds it to your requests to
  the hosts you declare. Declare it as a `userVar` or `deviceVar` (the scopes a credential reads),
  with `isSecret: true` in every screen that declares it. A variable an older version of your
  package stored plain is stored encrypted the next time its value changes. Versions of Peers
  older than the one that lets screens set secrets refuse a screen's secret variable, so raise your
  package's Peers requirement when a screen declares one.
- **`localStorage`** works as usual and is your package's own. Two tabs of your app don't see each
  other's changes until one of them is opened again. `sessionStorage` lasts as long as the screen.
- There are no cookies and no IndexedDB in a screen.

### Unsaved work when Peers closes

To have people asked before they lose unsaved work, add a `beforeunload` handler while there is some,
and remove it once it's saved:

```ts
const ask = (event: BeforeUnloadEvent) => event.preventDefault();
window.addEventListener("beforeunload", ask);
// Once saved:
window.removeEventListener("beforeunload", ask);
```

In the desktop app, closing the window or choosing **Quit** then asks "Close Peers with unsaved
changes?". A reload, an update, a restart and `peers app quit` go ahead without asking, so save
drafts as people type if losing them would hurt. Before Peers 0.35.16, a handler like this silently
stopped the desktop app from closing.

## Navigation, links and the keyboard

- `mainContentPath`, `goToTabPath`, `updateActiveTabTitle` and `closeCurrentTab` from
  `@peers-app/peers-ui` work as before: they act on your screen's own tab.
- `openLink(url)` and `openMention(...)` work as before. A plain link (`<a href="https://…">`,
  another app's such as `obsidian://…`, or a `peers://` link) opens as
  [`openLink`](./declaring-a-package#opening-a-link) opens it, and a `#path` link navigates your tab.
- Your own keyboard shortcuts work while your screen has focus. A ⌘ or Ctrl key your screen doesn't
  handle (it doesn't call `preventDefault`) goes on to Peers, so ⌘K and the other app shortcuts work
  from inside your screen. Call `preventDefault` for a shortcut you take over. For a shortcut that
  works from any app, register a [command](./global-widgets#commands).
- On an Android phone held upright, your screen gets shorter while the phone's keyboard is up, so a
  text box at the bottom of it stays in view. On its side, on an iPhone, and in Peers 0.35.13 and
  earlier, the keyboard covers part of the page, which slides to the focused field instead.
- `alert`, `confirm`, file inputs, downloads and the clipboard work.

## What a screen can't do

- Reach `window.parent`, the Peers window's DOM, or another app's.
- Make requests of its own: `fetch`, `XMLHttpRequest` and `WebSocket` to the network are blocked.
  Call System HTTP from your provider code instead. Images and media from the web still load.
- Load scripts, styles or fonts from URLs. Bundle what your screen needs into your UI bundle.
  (In the desktop app a frame may load scripts from `peers-runtime:`, which serves only Peers'
  own runtime.)
- Load an external web page in a frame. Use `<Piece>` to embed another package's UI.
- Draw over other apps. Declare a [global widget](./global-widgets) instead;
  `registerGlobalOverlay` from a screen draws only inside your own screen.
- Use the camera. A frame's origin is opaque, and browsers refuse it media. The microphone works
  through Peers ([below](#the-microphone)).
- Use the Peers window's own parts from `@peers-app/peers-ui`. In a screen it holds what these
  docs describe for packages: the controls, hooks, groups, mentions, commands, navigation and UI
  contracts. Peers' layout, tabs bar, Operator console and UI inspection functions (`inspectUI`)
  aren't there, and their names are `undefined`.
- Make a folder grant. Place [Peers' folder picker](../System/Local-Folders.md#asking-for-a-folder-from-a-screen)
  (`LocalFolderPicker`) instead: Peers draws the button, and your screen gets the grant.

## The microphone

Declare it, with a sentence on why your package listens:

```ts
pkg.microphone = { reason: "Listens for its wake word, then to what you ask it" };
```

Then call `navigator.mediaDevices.getUserMedia({ audio })` from your screen as usual. The first
time, Peers asks the person whether your package may use the microphone on this device, and shows
your reason. Peers keeps the answer, and the person can change it in your package's details.

- **What you get** is a `MediaStream` with one audio track. It works with an `AudioContext`, a
  `MediaRecorder` or an `RTCPeerConnection`, as a microphone's stream does. Stop every track
  (`track.stop()`), copies included, when you're done, and the microphone closes. It also closes
  when your screen does.
- **Turned off or unplugged:** if the person turns the microphone off in your package's details
  while your screen listens, or the microphone is unplugged, the stream goes silent and its track
  doesn't end. Calling `getUserMedia` again is refused while it's off, and after an unplug opens
  the microphone that's there now.
- **Constraints:** Peers applies `echoCancellation`, `noiseSuppression`, `autoGainControl` and
  `sampleRate` (`true` or `false` for the three switches, a number of Hz for `sampleRate`, or an
  `{ exact }` or `{ ideal }` value) as preferences: an `exact` value the microphone can't meet isn't
  refused, so check the track's `getSettings()` when it matters. It ignores the rest, `deviceId`
  included: the stream comes from the device's default microphone, with one channel. Its track's
  `getSettings()` reports the microphone's own settings, its `deviceId` among them, so settings you
  keep per microphone still match.
- **Refusals** are the `DOMException`s a browser throws. `NotAllowedError` means the package doesn't
  declare the microphone, the person said no, or the device's own permission refused it.
  `NotReadableError` means the microphone couldn't be opened. `video` is refused.
- **Starting:** a browser may hold the sound until the person taps or presses a key in your screen
  (Safari and the iPhone always do). Open the microphone from a tap where you can, as a Talk
  button does. In the desktop app, it starts at once.
- **Delay:** the sound reaches your screen about 2 to 10 ms later than it would in a page of its
  own, about 20 ms when you ask for a `sampleRate` of 16 kHz, and more on a phone. Wake words and
  speech don't notice.
- A package that runs a version with no stored manifest (a folder-loaded build) is refused until
  it's promoted, since Peers reads the declaration from that manifest.

Without `pkg.microphone`, `getUserMedia` refuses every call. Versions of Peers older than the one
that added the field refuse a manifest that has it, so raise your package's Peers requirement when
you declare it.

## Styles

Your stylesheets apply only inside your own frame, so they can't restyle another app, and another
app's can't restyle yours. Peers' theme (light or dark), Bootstrap and its icons are in every
frame; the theme's styles for Peers' own window, such as its tab strip and Apps screen, aren't.
Keep prefixing your class names anyway: a few packages still run in the Peers window (below), and
so do Peers' own screens.

Your screen fills its tab. Peers draws the tab's padding inside your frame, as before, so rules
that cancel it (`.p-3 > .my-app`) still line up. A screen whose route sets `fillsTab` gets no
padding and scrolls inside itself ([Routes](./routes-and-ui)).

## How a screen starts

Peers makes your screen's frame and hands it the frame runtime: React, the SDK, peers-ui's package
APIs, `zod`, Bootstrap and its icons, the same for every package. Then it sends your UI bundle, and
your screen renders. You don't need to do anything for any of this, and nothing about it changes what your
screen sees. A few things keep it quick:

- **Frames can reuse the compiled runtime.** Peers can prepare the runtime in a hidden frame at
  idle. If it finishes before you open a screen, even your first screen can start faster. The
  hidden frame runs only Peers' runtime and receives no package code or data.
- **In the desktop app, frames load the runtime themselves** from `peers-runtime:`, a scheme the
  app serves that has that one file and nothing else. That's the only change to a frame's policy:
  scripts from that scheme are allowed too. In the web app (PWA) Peers still hands each frame the
  runtime itself.
- **Screens and widgets can reuse a verified UI bundle.** While Peers has your version's bundle
  in memory, opening another screen or widget can skip the file read. The same package and
  permission rules apply.
- **The icon font is woff2 only.** Every browser Peers runs in uses it.
- **The editor and the markdown renderer each load on first use.** A frame loads the editor the
  first time your screen draws `MarkdownEditor`, and the markdown renderer the first time it
  draws `MarkdownWithMentions` (or uses another markdown helper), so a screen waits only for what
  it uses.
- **`zod` is the SDK's own.** The schemas you build with the frame's `zod` are made by the same zod
  the SDK checks with, in the desktop app and the web app alike.

If your screen is slow to appear, look for its `frame.boot` line. `initMs` is when Peers starts
sending your bundle to the frame. `drawnMs` is when Peers hears that the screen rendered. The
difference includes delivery, loading the frame's user context, running your bundle and its
first render. Compare phases across frames with `frames.boot.ms` in
[Telemetry](../System/Telemetry.md#metrics-peers-keeps).

## Full screen

`document.documentElement.requestFullscreen()` (or the body's) takes the whole window full screen
with your screen covering it, tab bar included, and the pieces in your screen stay with
it. Call it from a tap or a key press, as in any page; it fails without one, and you can ask
again on the next tap. In Safari, framed screens stay in their tabs even after a tap.
While it's on, `document.fullscreenElement` is your document's root,
`document.exitFullscreen()` brings the window back, and `fullscreenchange` fires as it starts and
ends, including when the person presses Esc. The `:fullscreen` CSS selector doesn't match your
root, so style full screen with a class of your own. Peers' command palette and dialogs still
open over a full-screen screen. Any other element, such as a video, goes full screen the
browser's way, over your screen's full screen if it's on; when it ends, your screen is full
screen again.

On Android, Chrome shows how to leave full screen each time it starts, over the bottom of your
screen for 10 seconds. To avoid that, keep the phone's own bars (the clock and the home line):

```ts
document.documentElement.requestFullscreen?.({ navigationUI: "show" }).catch(() => undefined);
```

Your screen then covers Peers' bars without the browser's full screen, and the phone's bars turn
black where the browser lets Peers color them. Everything else works as above, with these
differences:

- It works in Safari too, and where the browser has no full screen for pages. So don't check
  `document.fullscreenEnabled` first, and ask on `documentElement`, not the body.
- If the browser already has your screen full screen, it stays that way.
- It's allowed after a tap or a key press, and for 5 seconds after the phone is turned.
- Esc and Back don't end it. Give people a way out: a button, and a
  [`CloseWatcher`](https://developer.mozilla.org/en-US/docs/Web/API/CloseWatcher) for Back on
  Android.
- It's meant for phones. On a computer your screen covers Peers' window at its size, under the
  window's own buttons.
- On a Peers before this was added, Android goes full screen with Chrome's message, and a browser
  without full screen for pages has no `requestFullscreen`, hence the `?.`.

## Pieces

A [UI contract's piece](./ui-contracts) runs in a frame of its own too, acting as its provider.
When your screen embeds one, the piece's frame sits in your screen's layout, in the piece's box,
and Peers hands its emits back to your `<Piece>`. Nothing changes in how you embed or implement a
piece.

The frame is part of your page, so it behaves as a frame on any web page does:

- What your screen draws over the piece's box, such as a drawer, a menu or an overlay, covers the
  piece.
- A piece that takes its own height draws past its box while Peers' mention picker is open in it
  and it has the focus, over your screen's content around the box, as a dropdown menu would. It
  goes no farther than your screen shows around the box (a scrolling area of yours cuts it off),
  and it's back in its box once the picker closes or the focus leaves the piece.
- A mouse wheel, a trackpad or a finger over a piece scrolls the piece when it can scroll that way,
  and your screen when it can't.
- Tab moves into the piece's controls and out again in your screen's order.

Your screen owns the piece's box: it can cover, move, hide or remove it. It can't read the piece's
page or act as the piece, and the piece can't read yours.

If your package provides pieces:

- Ask for confirmation inside your piece before it does something that can't be undone. The
  screen around it decides where your piece sits and what covers it, and Peers doesn't ask for
  you.
- Give a scrolling area in your piece `overscroll-behavior: contain` to keep the wheel inside it
  even at its end. Leave your piece's `html` at the default `overscroll-behavior` (`auto`):
  `contain` or `none` there keeps the wheel over the piece from ever reaching the screen around
  it.

## Packages that still run in the Peers window

Family Hub still runs in the Peers window, for the web pages it shows, which a frame can't. Every
other package, yours included, runs isolated.

## Testing

Nothing about isolation needs a different test. `mockHostContract` and `mockPiece` stand in for
Peers in unit tests as before. To try your screen in Peers, open it: it's isolated already.
`peers ui inspect` and `peers ui click` reach inside screens; an element in a screen's frame has a
selector that starts with `peers-frame:<frameId> >>> `.

## Related topics

- [Global widgets and commands](./global-widgets)
- [Routes and UI](./routes-and-ui)
- [UI contracts](./ui-contracts)
- [Contracts](./contracts)
- [Declaring a package](./declaring-a-package)
