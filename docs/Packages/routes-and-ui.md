---
sidebar_position: 2
title: Routes and UI
---

# Routes and UI

To make a screen that opens from Apps, declare its navigation entry, give the tab path a screen
route, and export the component with the UI id named by that route. For initial project setup,
see [Getting started](./getting-started).

## appNavs, routes, and UI bundles

Declare **appNavs** with `pkg.appNavs` in `src/package.ts`. Each entry adds an app to the
[Apps screen](../System/Packages.md#the-apps-screen) so users can find and open it.
An `IAppNav` has a `name`, an optional `displayName`, an
`iconClassName`, a `navigationPath`, and an optional `color`
([App icons](./declaring-a-package.md#app-icons)), and no executable code.

**Routes** (`routes.bundle.js`) map tab paths to screen ids. For an app with
`navigationPath: "games"`, give its screen the path `package-nav/<your package id>/games`.
Peers runs your routes bundle each time it starts, before it opens a screen, so keep it small.

**UI** (`uis.bundle.js`) contains your React components. When someone opens the tab, Peers
renders the component your package exports under the route's `peersUIId`. Screen ids are local
to a package. Two packages can use the same id for different screens. Peers reads the UI bundle
when it first draws something from it: a screen someone opens, a [UI contract](./ui-contracts)
piece another screen shows, or a [global widget](./global-widgets), which draws from startup.

## Authoring routes

Create a `src/routes.ts` file with your route definitions. This file should contain **no React imports** — it is built as a separate webpack entry to keep the bundle small. From the [peers-package-template](https://github.com/peers-app/peers-package-template):

```typescript
import type { IPeersPackageRoutes, IPeersUIRoute } from "@peers-app/peers-sdk";
import { appScreenId, packageId } from "./consts";

const appScreenRoute: IPeersUIRoute = {
  packageId,
  peersUIId: appScreenId,
  path: `package-nav/${packageId}/app`,
  uiCategory: "screen",
};

const routes: IPeersPackageRoutes = {
  routes: [appScreenRoute],
};

declare const exportRoutes: (routes: IPeersPackageRoutes) => void;
exportRoutes(routes);
```

Key points:

- **`packageId`** — your package's 25-character peer ID. Used to associate the route with your UI bundle.
- **`peersUIId`** — a stable ID that maps to a specific React component in your UI bundle.
- **`path`** — the URL path this route handles. For package app screens, use `package-nav/{packageId}/{navPath}` to match the tab navigation path.
- **`uiCategory`** — set it to `"screen"` to open the route in a tab. If you used `"*"` for a tab in Peers 0.35.1, change it to `"screen"`. Peers now ignores every other category. To show your UI inside another package's screen, provide a [UI contract](./ui-contracts) piece.
- **`opensAnyGroup`** — optional, for a screen that shows any of the user's groups itself rather than the active group. Opening a notification from another group then goes to its link in place, with `groupId` added, instead of switching groups (which reloads the app). See [Screens that show any group](./declaring-a-package#screens-that-show-any-group).
- **`fillsTab`** — optional, for a screen that fills its tab edge to edge and handles its own spacing. Peers then leaves off the padding it puts around a screen (`p-3`, `p-2` on a phone), and the screen scrolls inside itself, so it can keep a header or a toolbar in place while its content scrolls. Peers versions before 0.34.17 ignore it and keep the padding.
- **`takesShares`** — optional, for a screen that takes what other apps share with Peers, such as a link from the phone's Share list. See [Taking what other apps share](./taking-shares). Peers 0.35.13 and earlier ignore it.
- **`declare const exportRoutes`** — tells TypeScript about the function that the runtime injects when evaluating the bundle. Do not import it.

Build the routes bundle with a dedicated webpack config (entry: `src/routes.ts`, output: `dist/routes.bundle.js`). The template includes a working `webpack.routes.config.js`.

## Authoring UI components

Create a `src/uis.ts` file that collects your React components. From the [peers-package-template](https://github.com/peers-app/peers-package-template):

```typescript
import type { IPeersPackageUIs } from "@peers-app/peers-sdk";
import { AppScreenUI } from "./ui/app";

const uis: IPeersPackageUIs = {
  uis: [AppScreenUI],
};

declare const exportUIs: (uis: IPeersPackageUIs) => void;
exportUIs(uis);
```

Each component is wrapped as an `IPeersUI` object in the component file (`src/ui/app.tsx`):

```typescript
import type { IPeersUI } from "@peers-app/peers-sdk";
import { appScreenId } from "../consts";

export function AppScreen() {
  // Your React component
}

export const AppScreenUI: IPeersUI = {
  peersUIId: appScreenId,
  content: AppScreen,
};
```

- **`peersUIId`** — must match the ID used in the corresponding route definition, or in a [global widget](./global-widgets).
- **`content`** — the React component to render.

Peers renders a UI for its own package's screens and global widgets. After 0.35.1, Peers ignores
the deprecated `propsSchema` field and the SDK lets you omit it. SDK 0.35.1 and earlier require
it on every UI entry. Keep it, even when you build with a newer SDK, while your package must also
run on Peers 0.35.1 or earlier: there, a UI drawn in the Peers window rather than in a frame
shows a props validation error without it (every screen did before Peers 0.34.0).

Build the UI bundle with a dedicated webpack config (entry: `src/uis.ts`, output: `dist/uis.bundle.js`). The template includes a working `webpack.uis.config.js`. React, `@peers-app/peers-sdk`, `@peers-app/peers-ui`, and `zod` must be listed as **externals** since the runtime provides them as globals.

For spreadsheet-style package screens, see [Editable grids and lookups](./editable-grids) for observable-backed cell editing, sorting, and relationship typeahead.

## Theme colors

Use the theme's Bootstrap classes and CSS variables for your screens. Use `bg-body`
for page areas and `.card` for content surfaces; use `var(--bs-body-bg)`,
`var(--bs-body-color)`, and `var(--bs-border-color)` when you need custom styles.
Avoid hard-coded white or black backgrounds, text, and borders. Your screen will
then follow the user's light or dark mode automatically, with content surfaces
distinct from the page in light mode. Keep Bootstrap button classes for actions.

Show a group with its own color and icon (`useGroups`, `GroupIcon`), and draw icons that come
from data with `Icon`: see [Groups, colors and icons](./declaring-a-package.md#groups-colors-and-icons).
peers-ui also exports the pickers Peers uses, `ColorPicker` and `IconPicker`.

## Formatting in the markdown editor

`MarkdownEditor` from `@peers-app/peers-ui` edits markdown text; [Mentions in your
screens](./mentions.md#mentions-in-your-screens) covers its value, mentions, links and headings.
By default it has a toolbar above the text. For a quieter editor, such as a message box or a
document that should be just its text, hide the toolbar and offer formatting two other ways:

```tsx
import type { Observable } from "@peers-app/peers-sdk";
import { type IEditorEffects, MarkdownEditor, MarkdownFormatRow } from "@peers-app/peers-ui";
import { useRef, useState } from "react";

// A press on your own button shouldn't take focus from the editor (and a phone's keyboard).
const keepFocus = (event: { preventDefault: () => void }) => event.preventDefault();

function MessageBox(props: { text: Observable<string>; onMakeNote: (text: string) => void }) {
  // One effects object per editor, kept for the editor's life.
  const effects = useRef<IEditorEffects>({}).current;
  const [showFormatting, setShowFormatting] = useState(false);
  // Older Peers versions don't have the row.
  const canFormat = typeof MarkdownFormatRow === "function";
  return (
    <>
      <MarkdownEditor
        value={props.text}
        hideToolbar
        selectionToolbar
        selectionActions={[
          {
            iconClass: "bi-journal-plus",
            label: "Make note",
            onClick: () => props.onMakeNote(effects.getSelectedText?.() ?? ""),
          },
        ]}
        effects={effects}
      />
      {canFormat && showFormatting ? <MarkdownFormatRow effects={effects} /> : null}
      {canFormat ? (
        <>
          <button type="button" onPointerDown={keepFocus} onMouseDown={keepFocus}
            onClick={() => setShowFormatting(!showFormatting)}>Aa</button>
          <button type="button" onPointerDown={keepFocus} onMouseDown={keepFocus}
            onClick={() => effects.insertText?.("@")}>@</button>
        </>
      ) : null}
    </>
  );
}
```

- **`selectionToolbar`** shows a small bar over selected text: bold, italic, strikethrough, link
  and code. It appears only with a mouse or trackpad, once the mouse button is up. On a touch
  screen the system's own menu owns the selection, so show a `MarkdownFormatRow` there instead.
- **`selectionActions`** adds your own buttons to that bar, after a divider. The selection stays
  while one is clicked, so its handler can read and replace the selected text with
  `effects.getSelectedText?.()` and `effects.replaceSelectionWithMention?.(...)`. They're on the
  mouse bar only: on a touch screen, offer the same actions somewhere of your own.
- **`MarkdownFormatRow`** is a row of the same buttons plus the three list kinds and quote, placed
  wherever you want it, such as above a phone's keyboard behind an **Aa** button. Give it the
  `effects` object you gave the editor. `formats` picks and orders the buttons (`INLINE_FORMATS`
  and `ALL_FORMATS` are the two standard sets). Each button shows as on while the selection has
  its format, and pressing it again takes the format off. Pressing one keeps the editor's focus,
  selection and keyboard. **Link** is the exception: it opens the link field (as ⌘⇧K does),
  where a link is added, edited or removed.
- **`effects.insertText(text)`** types at the caret, in place of any selection, and focuses the
  editor, as if the person had typed it. An **@** button inserts `@`: as with a typed `@`, the
  mention picker opens once they type a name after it, if the `@` starts a word. It's there once
  the editor has mounted, so call it with `?.`.

The bar's and row's styles come with Peers' theme. Keyboard shortcuts work with or without
them: ⌘B, ⌘I and ⌘⇧K (Ctrl on Windows and Linux), and markdown typed as you go (`**bold**`,
`- ` for a list, `> ` for a quote).

Older Peers versions ignore `selectionToolbar` and `selectionActions`, and have no
`MarkdownFormatRow`, `INLINE_FORMATS`, `ALL_FORMATS` or `effects.insertText`: check
`typeof MarkdownFormatRow === "function"` before showing an Aa or @ button, and call
`effects.insertText?.(...)`.

## How the editor's text looks

`MarkdownEditor` uses the same styles for documents and short messages. Quotes have a bar
down the side. Inline code keeps its tinted background even in a highlighted phrase.
Checked items use a muted text color. The line through checked items and struck-out text
is faint so the words stay readable. Blank lines separate paragraphs and lists by default.

In documents, heading sizes scale with the surrounding text. Levels 1–4 are larger than the
body text, level 5 is the same size and level 6 is smaller and uppercase.

Set the font size and line height on an element around the editor. To make the text sit flush
with its container, override the editor's default padding.

```css
.notes-doc {
  font-size: 16.5px;
  line-height: 1.66;
}
.notes-doc .editor-input {
  padding: 0 !important;
}
```

- **`titleLine`** is off by default. Turn it on to draw the first block as a bold title if
  it's a paragraph or a level 1–3 heading. A list or quote at the start keeps its usual style
  and the next paragraph stays ordinary text. Leave it off where the title shows separately,
  such as a task's description or a journal page under its date. To change the title's size,
  set `--peers-editor-title-size` on the element around the editor (`1.75em` by default).
- **Your own rules win** over Peers' for the editor's text. For example,
  `.notes-doc .editor-heading-h2 { font-size: 1.4em; }` sizes every level 2 heading in
  `.notes-doc`, including a title written as `## Title`. Paragraph styles also apply to a
  title written as a paragraph. The classes are
  `editor-heading-h1` to `editor-heading-h6`, `editor-paragraph`, `editor-list-ul`,
  `editor-list-ol`, `editor-quote` and `editor-text-code`.

Older Peers versions ignore `titleLine` and use Bootstrap's heading sizes unless your app
sets its own.

## Keep your CSS to your own classes

Your screens run in a frame of their own, so a stylesheet your UI bundle imports applies only
there ([Isolated screens](./isolated-screens#styles)). A few packages, and Peers' own screens,
still run in the Peers window, where styles are shared, so keep to these rules anyway:

- Give your classes a prefix for your app, such as `cal-` or `desk-`, and make every selector name
  one of them.
- Scope a state class to your own elements: `.desk-row.is-done` or
  `.is-done:where(.desk-row, .desk-link)`, never `.is-done` alone, or another app's element with
  the same class picks up your style.
- Don't style bare elements or Bootstrap's classes either (`h2`, `.btn`, `.card`); add your own
  class beside them.

A unit test that reads your stylesheets and fails on any selector without your prefix keeps it
that way.

## The status bar and home indicator

On a phone, Peers keeps your screen clear of the status bar, the notch or Dynamic Island, and the
home indicator: the room they take is outside your tab. So:

- Don't pad a bar or a message box in your screen by `env(safe-area-inset-bottom)` (or `-top`).
  The room is already there, and yours doubles it: a gap opens under the bar.
- Do pad by it something you fix to the screen (`position: fixed`), such as a full-screen photo
  viewer or a sheet that slides up from the bottom edge. That's drawn over Peers' own margins.
- Fill your tab (`height: 100%`) rather than sizing from the viewport (`100vh`, `100dvh`): the
  tab already excludes the header, and an app installed from an iPhone's Home Screen reports the
  viewport's height wrong.

## Global overlays

UI that stays visible **across all tabs and apps**, such as a running timer or an assistant's
button, is a [global widget](./global-widgets): declare it in `src/package.ts` with
`pkg.globalWidgets`, and Peers draws it over every app from startup, in a frame of its own.

`registerGlobalOverlay(id, Component)` from `@peers-app/peers-ui` is older. From an isolated
screen, an overlay draws only inside that screen; over every app it works only for the few
packages that still run in the Peers window
([Isolated screens](./isolated-screens#packages-that-still-run-in-the-peers-window)). In either
case, over the tab strip, add `peers-window-no-drag`: in the desktop app Peers has no title bar,
the window's buttons sit on the tab strip, and the strip's empty space moves the window, even
under something drawn on top of it. Bootstrap's `position-fixed` class, modals and offcanvas
panels already opt out, and Peers opts global widgets out.

## Route matching

A route with `uiCategory: "screen"` can open a tab under `package-nav/<your package id>/`, and
only there. Give each route its own UI id: when your routes bundle declares two routes with the
same `peersUIId`, only the last one counts.

- Set `path` to a prefix or a regular expression written `/pattern/flags`. A prefix also matches a
  longer path, including a query string.
- If several routes match, the highest `priority` wins. The default is zero.
- In a [shared-window package](./isolated-screens#packages-that-still-run-in-the-peers-window),
  `isMatch(props, context)` can return false to pass on a matching path. For an isolated screen,
  express the whole match in `path`. Read values such as a record id from the path in the screen.

## Showing another package's UI

To show another package's UI in your screen, use a [UI contract](./ui-contracts): your screen
depends on the contract rather than on a package's component id, gets the right version for each
group, and gets a fallback when nothing provides it.

After Peers 0.35.1, the SDK no longer provides `<PeersUI>` for embedding by id or by category
(`field`, `list`). Remove the `uiCategory: "other"` routes you declared for it. A bundle built
with an older SDK uses the SDK on the device. If it still renders `<PeersUI>`, the error can
stop the whole package screen.

## Why prefer route-based routing

Give a view its own path when someone should be able to open it from a link or notification.
Keep temporary choices, such as an expanded section, in component state. All screens you export
from the same UI bundle ship together.
