---
sidebar_position: 4.6
---

# Putting items in the Inbox

The Inbox app, which comes with Threads, is one place for what's waiting for a person. It lists
their threads, and beside them the items of any package that provides the **Inbox Source** contract.
Tasks does: the tasks someone has captured and not filed yet. Provide it when your package has
things a person needs to look at and then deal with.

A source implements two contracts, both declared in the Threads package:

| Contract | Id | What it does |
|---|---|---|
| Inbox Source, version 1 | `00my3oaj54ys9lvc2axinymy9` | Lists your items, and moves them out of the Inbox or back |
| Inbox Item, version 1 (a [UI contract](ui-contracts.md)) | `00my3oaj5r5jgayhjm5a5ctwf` | Draws one item beside the list |

Both are beta: their shape changes in place, each addition optional. They need Threads 0.8.1 or
later.

## Providing Inbox Source

Generate your copies of both declarations:

```bash
npx peers-package contract add ../threads/src/contracts/inbox-source.ts#InboxSource
npx peers-package contract add ../threads/src/contracts/inbox-item-ui.ts#InboxItemUI --name InboxItemUI
```

Then implement the source. This one keeps a `Bills` table whose rows have a `status` of `new`,
`later` or `paid`:

```ts
import { definePackage, deviceVar, implementContract, whenRowsChange } from "@peers-app/peers-sdk/define";
import { InboxItemUI } from "./contracts/inbox-item.v1";
import { InboxSource, type InboxSourceObservables } from "./contracts/inbox-source.v1";
import { Bills } from "./tables";

const source = deviceVar<InboxSourceObservables["source"]>("inboxSource", {
  defaultValue: {
    title: "Bills",
    itemName: "Bill",
    iconClassName: "bi bi-receipt",
    color: "#e0a458",
    archivedLabel: "Moved to Later",
  },
});

export const BillsInboxSource = implementContract(InboxSource, {
  tools: {
    "inbox-source-list-items": async ({ limit }, ctx) => ({ items: await newBills(ctx, limit) }),
    "inbox-source-get-archived": async ({ itemIds }, ctx) => ({ items: await laterBills(ctx, itemIds) }),
    "inbox-source-move-items": async ({ itemIds, to }, ctx) => ({ moved: await moveBills(ctx, itemIds, to) }),
  },
  observables: { source },
  // Peers sends this when the rows change, here or by sync, without starting your package.
  autoEmit: { itemsChanged: whenRowsChange(Bills, { where: { status: "new" } }) },
});

export default definePackage((pkg) => {
  pkg.provides(BillsInboxSource);
  pkg.provides(InboxItemUI);
});
```

The Inbox finds your package in every group it's installed in. Nothing is copied: **what you list is
what's in the Inbox.** It asks again whenever `itemsChanged` says to.

## Items

| Field | |
|---|---|
| `itemId` | The item's id in your package, at most 200 characters. |
| `title` | What it is. |
| `snippet` | One line of plain text under the title. Take out any markdown. Optional. |
| `place` | Where it is in your app, such as the task it's under. Optional. |
| `at` | When it came in, epoch ms. The list is newest first. |
| `completable` | Whether the list can mark it done. Leave it out when finishing it asks a question. Optional. |
| `link` | The route that opens it in your app, such as `package-nav/<packageId>/app?billId=…`. Optional. |

## The tools

- **`inbox-source-list-items`** (Reader) returns the items waiting for the person asking
  (`ctx.callerUserId`), newest first. In a shared group, leave out other members' items.
- **`inbox-source-get-archived`** (Reader) takes the ids of items the person archived from the
  Inbox, for its Archived list. Return the ones still put away, and leave out any that are back in
  the Inbox, have moved on since, or are gone.
- **`inbox-source-move-items`** (Writer) takes `itemIds` and `to`, and returns how many `moved`:
  - `archived` puts them away without finishing them.
  - `done` finishes them. Refuse one that isn't `completable`.
  - `inbox` puts them back, undoing either.

The Inbox shows a move at once and offers Undo, so make each one reversible. A person may act on a
list that's a moment old: skip an item that has since moved somewhere else, rather than moving it
from there. Your copy of the declaration keeps the types but not the limits, so check that a call
names at most 200 items.

## Drawing an item

Register the `item` piece in your UI bundle, as for any [UI contract](ui-contracts.md):

```tsx
import { implementPiece } from "@peers-app/peers-ui";
import type { InboxItemUI } from "./contracts/inbox-item.v1";

export const BillInboxItem = implementPiece<typeof InboxItemUI, "item">(
  "00my3oaj5r5jgayhjm5a5ctwf",
  1,
  "item",
  ({ props, groupId }) => <BillDetails billId={props.itemId} groupId={groupId} />,
);
```

The Inbox draws the heading above it, with what it is, a link that opens it in your app, Done and
Archive, so start with the item itself. It can be as tall as it needs: the Inbox scrolls it. If the
item moves to another group, send `emit.moved({ itemId, groupId })`.
