---
sidebar_position: 3.7
title: Global widgets and commands
---

# Global widgets and commands

Your screens draw in their tab. Some things belong over every app instead: a running timer, an
assistant's button. Declare those as **global widgets**, and give your shortcuts to Peers as
**commands**. Widgets are declared in `src/package.ts` and commands are registered through Peers;
nothing listens to the whole window.

## Global widgets

List the widget in your package's definition, and export the UI that draws it from your UI bundle:

```ts
// src/package.ts
export default definePackage((pkg) => {
  // ...
  pkg.globalWidgets = [
    { id: "timer", peersUIId: timerWidgetUIId, title: "The running timer" },
  ];
});
```

```ts
// src/uis.ts
exportUIs({
  uis: [
    AppScreenUI,
    { peersUIId: timerWidgetUIId, content: TimerWidget },
  ],
});
```

With SDK 0.35.1 or earlier, add `propsSchema: zodAnyObjectOrArray` to the widget UI entry and
import `zodAnyObjectOrArray` from `@peers-app/peers-sdk`.

- Start `id` with a lowercase letter. Use up to 40 lowercase letters, digits and dashes in total.
- `peersUIId` is a UI your UI bundle exports, from `newid()`. It needs no route.
- `title` is what the person sees in your package's details, where they can turn the widget off
  on a device.
- A package can declare up to four.

What to expect:

- **Peers draws it from startup,** once the first screen has drawn, in a frame of its own that
  acts as your package, as your screens do ([Isolated screens](./isolated-screens)). It reaches
  the same contracts and variables your screens do, and shares your package's variables with
  them, so a widget and a screen stay in step through a `deviceVar` or `userVar`.
- **Only from Personal.** Peers draws the widgets of packages installed in the person's Personal
  group, so a package another member adds to a shared group can't draw over their apps.
- **A package that still runs in the Peers window** ([Isolated screens](./isolated-screens#packages-that-still-run-in-the-peers-window))
  draws its widgets there too, from startup, loading your UI bundle and drawing the UI it exports
  under that `peersUIId`. It needs no route there either. If the active group lacks the package,
  the widget can be absent. If the group runs a different version, the widget can show that version.
- **Position it in the window.** Lay your widget out with `position: fixed`, as you would in the
  window: `right: 16px; bottom: 16px` puts it in the window's corner. `windowWidth()` and
  `windowHeight()` from `@peers-app/peers-ui` are the window's size, for clamping a drag;
  `isDesktop` is the window's too.
- **Keep related controls close together.** A corner button and an open panel share one
  rectangular frame. Clicks in the gap between them reach your widget. The app underneath
  receives clicks outside the frame.
- **Media queries read the frame.** The frame is only as big as your widget, so `vw`, `vh` and
  `@media` read its size, not the window's. Use `windowWidth()` instead.
- **Drag with pointer capture.** Call `setPointerCapture` on `pointerdown`, and move on
  `pointermove`. While your element holds the pointer, Peers lays your frame over the whole window,
  so the drag doesn't lose the pointer at the frame's edge.
- **It decides when it shows.** Peers always draws a declared widget; return `null` while there's
  nothing to show, and the frame takes no clicks.
- **The active tab is read-only.** Read `activeTabs` and `activeTabId` from `@peers-app/peers-ui`
  to know where the person is. Navigate with `goToTabPath`: an app's root path switches to its
  open tab.
- **A failed widget in a frame draws nothing.** Its error goes to the console (and the Console
  app). A widget that runs in the Peers window can show an error in the widget area.

`registerGlobalOverlay` from a screen still draws only inside that screen.

## Commands

Register a command with `registerCommand` from `@peers-app/peers-ui`. It shows in the command
palette (⌘K) under your package's name, and its shortcut works from any app:

```ts
import { registerCommand, unregisterCommand } from "@peers-app/peers-ui";

useEffect(() => {
  registerCommand({
    id: "summon",
    label: "Open the assistant",
    shortcut: isMac ? "Cmd+J" : "Ctrl+J",
    iconClassName: "bi bi-headset",
    action: toggleAssistant,
  });
  return () => unregisterCommand("summon");
}, []);
```

- **Register from your global widget** for a command that should work all the time: a command
  goes when the frame that registered it does, and your widget stays while your screens come and
  go.
- **A shortcut needs ⌘ or Ctrl,** as `Cmd+J` or `Ctrl+Shift+K`, with modifiers in the order Cmd,
  Ctrl, Alt, Shift. A shortcut another command already has is refused, so you can't take over ⌘K
  or another package's keys. So are the editing and browser keys, with any modifiers: A, C, F, L,
  N, O, P, Q, R, S, T, V, W, X, Y and Z.
- **The action runs in the frame that registered it.** Another of your package's frames, a
  screen, say, can run it with `executeCommand("summon")`.

## Versions of Peers

A package that declares global widgets needs a Peers release that knows them: older ones refuse
its manifest. Set your peer range to match.

## Related topics

- [Isolated screens](./isolated-screens)
- [Routes and UI](./routes-and-ui)
- [Declaring a package](./declaring-a-package)
