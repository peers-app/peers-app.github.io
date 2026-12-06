---
sidebar_position: 3.6
title: Isolated screens
---

# Isolated screens

Each package's screens run in a sandboxed frame of their own, apart from the Peers window and from
every other package. Your screen can't read another app's page, state, storage or variables, and
no other app can read yours. Your UI bundle doesn't change: it gets `React`, the SDK, peers-ui and
`zod` from its frame exactly as it got them from the window, and its components render the same
way.

What a screen reaches, and how, is what this page is about.

## What your screen reaches

- **The contracts your package declares.** A screen's `hostContract` calls reach the contracts
  your package provides and consumes (`pkg.consumes(...)`, API and UI). Except for the four system
  contracts below, it calls as your package, at the user's role in each group. Declare any other
  contract your screens use, including System HTTP, or the call is refused with `Permission
  denied: package … doesn't consume …`. When both devices are up to date, another device treats
  your screen's tool calls as your package's, just as it treats your handler's. See
  [Remote tool calls across devices](./contracts#remote-tool-calls-across-devices).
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
  Peers keeps for every screen: this device's id, the active group, and the theme. Secret
  variables aren't available to screens; keep secrets in your provider code.
- **`localStorage`** works as usual and is your package's own. Two tabs of your app don't see each
  other's changes until one of them is opened again. `sessionStorage` lasts as long as the screen.
- There are no cookies and no IndexedDB in a screen.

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
- `alert`, `confirm`, file inputs, downloads and the clipboard work.

## What a screen can't do

- Reach `window.parent`, the Peers window's DOM, or another app's.
- Make requests of its own: `fetch`, `XMLHttpRequest` and `WebSocket` to the network are blocked.
  Call System HTTP from your provider code instead. Images and media from the web still load.
- Load scripts, styles or fonts from URLs. Bundle what your screen needs into your UI bundle.
- Embed frames of its own.
- Draw over other apps. Declare a [global widget](./global-widgets) instead;
  `registerGlobalOverlay` from a screen draws only inside your own screen.
- Use the microphone or the camera: a frame's origin is opaque, and browsers refuse it media.
- Make a folder grant. Place [Peers' folder picker](../System/Local-Folders.md#asking-for-a-folder-from-a-screen)
  (`LocalFolderPicker`) instead: Peers draws the button, and your screen gets the grant.

## Styles

Your stylesheets apply only inside your own frame, so they can't restyle another app, and another
app's can't restyle yours. Peers' theme (light or dark), Bootstrap and its icons are in every
frame. Keep prefixing your class names anyway: a few packages still run in the Peers window
(below), and so do Peers' own screens.

Your screen fills its tab. Peers draws the tab's padding inside your frame, as before, so rules
that cancel it (`.p-3 > .my-app`) still line up.

## Pieces

A [UI contract's piece](./ui-contracts) runs in a frame of its own too, acting as its provider.
When your screen embeds one, Peers draws the provider's frame over the piece's box in your screen
and hands its emits back to your `<Piece>`. Nothing changes in how you embed or implement a piece.

The frame follows the box as your screen's layout moves. A mouse wheel or trackpad over a piece
scrolls the piece if it can scroll that way when the gesture starts, and your screen if it can't.
The whole gesture scrolls the same one: at the end of a list in a piece, pause, then scroll again
to move your screen. Dragging with a finger over a piece doesn't scroll your screen yet.

If your package provides pieces, give a scrolling area in one `overscroll-behavior: contain` to
keep the wheel inside it even at its end. Leave your piece's `html` at the default
`overscroll-behavior` (`auto`): `contain` or `none` there keeps the wheel over the piece from ever
reaching the screen around it.

## Packages that still run in the Peers window

Operator, Voice Hub and Family Hub still run in the Peers window, for things isolated screens
can't do for them yet (the microphone, a secret variable written from a screen, other apps'
widgets by id, Family Hub's web pages). Every other package, yours included, runs isolated.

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
