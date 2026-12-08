---
sidebar_position: 2
title: Routes and UI
---

# Routes and UI

Peers packages split their browser-side code into two bundles with distinct loading strategies:

| Bundle | File | Loaded | Contains |
|--------|------|--------|----------|
| **Routes** | `routes.bundle.js` | Eagerly at startup | Path/context metadata, optional match logic |
| **UI** | `uis.bundle.js` | Lazily on first render | React components |

A third part, **`appNavs`**, declares the apps users can find and open on the Apps screen, without loading the UI bundle.

This architecture ensures that adding more packages does not degrade startup or runtime performance — only the screens a user actually visits get loaded into memory. For initial project setup, see **[Getting started](./getting-started)**.

## How it works

```mermaid
sequenceDiagram
  participant Startup as App startup
  participant RL as Route loader
  participant Registry as Route registry
  participant User as User navigates
  participant UIR as UIRouter
  participant UL as UI loader

  Startup->>RL: loadAllRoutes()
  RL->>Registry: Evaluate each package's routes bundle
  Note over Registry: All route metadata registered

  User->>UIR: Navigate to a path
  UIR->>Registry: Find matching route by path and context
  Registry-->>UIR: Matched route (peersUIId)
  UIR->>UL: Load UI bundle for owning package
  UL-->>UIR: React component
  UIR->>User: Render component
```

1. At startup, every installed package's **routes bundle** is evaluated in a sandbox, apart from the Peers window. Each bundle calls `exportRoutes()`, and only its routes come back, as data: `peersUIId`, `path`, `uiCategory`, `priority`, `opensAnyGroup` and `fillsTab`. Functions on a route (`isMatch`) and props schemas don't, and a package's screen routes match only its own paths (`package-nav/<packageId>/…`).
2. When the user navigates, `UIRouter` matches the current path and context against registered routes.
3. The first matching route identifies a `peersUIId`. The owning package's **UI bundle** is read and run in a sandboxed frame of the package's own, which registers its React components there ([Isolated screens](./isolated-screens)).
4. The component renders in that frame. Navigating within the app keeps the same frame.

## appNavs, routes, and UI bundles

These three concepts serve different purposes in the package lifecycle:

Declare **appNavs** with `pkg.appNavs` in `src/package.ts`. Each entry adds an app to the
[Apps screen](../System/Packages.md#the-apps-screen) so users can find and open it.
An `IAppNav` has a `name`, an optional `displayName`, an
`iconClassName`, a `navigationPath`, and an optional `color`
([App icons](./declaring-a-package.md#app-icons)), and no executable code.

**Routes** (`routes.bundle.js`) are a lightweight JavaScript bundle that registers URL-path-to-component mappings. Routes can contain logic (e.g., an `isMatch` function that parses a path and extracts an ID), which is why they must be a bundle rather than a JSON field. They are loaded eagerly so the runtime knows how to resolve any path before the user navigates.

**UI** (`uis.bundle.js`) contains the actual React components. This is typically the largest bundle and is loaded lazily — only when the user first visits a route that needs a component from it.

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
- **`uiCategory`** — `"screen"` for full-page views, `"field"` for inline field renderers, `"list"` for list views, etc.
- **`opensAnyGroup`** — optional, for a screen that shows any of the user's groups itself rather than the active group. Opening a notification from another group then goes to its link in place, with `groupId` added, instead of switching groups (which reloads the app). See [Screens that show any group](./declaring-a-package#screens-that-show-any-group).
- **`fillsTab`** — optional, for a screen that fills its tab edge to edge and handles its own spacing. Peers then leaves off the padding it puts around a screen (`p-3`, `p-2` on a phone), and the screen scrolls inside itself, so it can keep a header or a toolbar in place while its content scrolls. Peers versions before 0.34.17 ignore it and keep the padding.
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
import { zodAnyObjectOrArray } from "@peers-app/peers-sdk";
import { appScreenId } from "../consts";

export function AppScreen() {
  // Your React component
}

export const AppScreenUI: IPeersUI = {
  peersUIId: appScreenId,
  content: AppScreen,
  propsSchema: zodAnyObjectOrArray,
};
```

- **`peersUIId`** — must match the ID used in the corresponding route definition.
- **`content`** — the React component to render.
- **`propsSchema`** — a Zod schema that validates props before rendering. Use `zodAnyObjectOrArray` to accept any props, or define a specific schema for type safety.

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

When `UIRouter` receives a navigation request, it selects a route through the following steps:

1. **Context filtering** — routes are filtered by `uiEditMode`, `uiCategory`, and `uiSubcategory`. A route with `"*"` for any of these matches all values.

2. **Path matching** — if the route specifies a `path`:
   - If the path looks like a regex (`/pattern/flags`), it is tested against the current path.
   - Otherwise, it is treated as a prefix match.

3. **Schema validation** — if the route has a `propsSchema`, the caller's props must pass Zod validation.

4. **Custom matching** — if the route has an `isMatch` function, it receives the props and context. This function can also inject derived values into props (e.g., extracting an ID from the path):

   ```typescript
   isMatch: (props, context) => {
     const match = context.path.match(/^groups\/([a-zA-Z0-9]{25})$/);
     if (match) {
       props.groupId = match[1];
       return true;
     }
     return false;
   }
   ```

5. **Priority** — routes are sorted by `priority` (higher wins) at registration time. The first route that passes all checks is selected.

## Extensible rendering with `PeersUI`

To show another package's UI in your screen, use a [UI contract](./ui-contracts) instead: your
screen depends on the contract rather than on a package's component id, gets the right version
for each group, and gets a fallback when nothing provides it. `<PeersUI peersUIId=…>` still works
today, and is being replaced by UI contracts.

The `<PeersUI>` component (from `@peers-app/peers-sdk`) lets any package render a UI slot that other packages can fill.

**Rendering a slot** — a package requests a UI for a given context:

```tsx
import { PeersUI } from "@peers-app/peers-sdk";

// Render whatever component is registered for markdown fields
<PeersUI uiCategory="field" uiSubcategory="markdown" uiEditMode="view" props={{ value: content }} />
```

**Filling a slot** — another package registers a route that matches that context, and its component will be rendered in place.

This enables:
- **Field-level customization** — a package can provide a custom renderer for any data type.
- **Screen overrides** — a third-party package can replace a built-in screen by registering a higher-priority route for the same path.
- **Composable UI** — packages can render `<PeersUI>` slots within their own components, letting other packages extend them without coordination.

When using `<PeersUI>` with a specific `peersUIId`, it bypasses matching and loads the component directly — useful when you know exactly which component you want.

## Why prefer route-based routing

Many packages currently use in-memory component-based routing — importing all screens at the top level and switching between them with state. This works but has drawbacks as the ecosystem grows:

| | In-memory routing | Route-based routing |
|---|---|---|
| **Startup cost** | All components loaded immediately | Only route metadata loaded; components lazy |
| **Memory** | Every screen in memory even if unused | Only visited screens loaded |
| **Extensibility** | Other packages cannot override or extend | Any package can register routes for any path or context |
| **Scalability** | Each new screen adds to the initial bundle | New screens are isolated bundles loaded on demand |

For packages with a single simple screen, in-memory routing is fine. But for packages with multiple views — or any package that wants to participate in the cross-package extensibility system — route-based routing is the recommended approach.
