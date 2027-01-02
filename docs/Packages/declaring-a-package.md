---
sidebar_position: 1.5
title: Declaring a package
---

# Declaring a package

A package is its **tools**, **events**, **observables**, and **tables**, plus the **contracts**
it consumes and the contracts it provides. Those are the seams the Runtime checks; everything
else is internal to the package. Building a package starts with that list, and so does reading
one.

- **Tools** are calls in.
- **Events** are signals out.
- **Observables** are calls in and signals out for a single value.
- **Tables** are calls in and signals out over a collection of values of one type.
- **Contracts** let packages be built independently without breaking each other.

In code, `src/package.ts` lists those seams with `definePackage` from
`@peers-app/peers-sdk/define`, and the `peers-package` command turns the declaration into the
package's manifest. The manifest is plain JSON in Peers IR, so the Runtime learns what a package
declares without running any of its code. The same declaration is bundled for the sandbox, so
each tool's handler is registered under its declared name.

Every installed package uses this declaration model and is built with `peers-package`.
Start from the [package template](./getting-started#creating-a-new-package), or move an
existing package's declarations and handlers into `src/package.ts`.

## A package with only screens

A package can provide no contracts. Keep its navigation, routes, and UIs, and omit
`pkg.provides(...)`. For your own package, replace the example IDs with permanent values
generated once with `newid()`, keeping the same package and screen IDs across the examples:

```ts
import { definePackage } from "@peers-app/peers-sdk/define";

const packageId = "00mvvggkdhnt1sz53wxx4bza2";

export default definePackage((pkg) => {
  pkg.packageId = packageId;
  pkg.version = "1.0.0";
  pkg.appNavs = [
    { name: "Games", iconClassName: "bi-controller", navigationPath: "games" },
  ];
});
```

Register the route and UI in their usual separate bundles:

```ts
import type { IPeersPackageRoutes } from "@peers-app/peers-sdk";

const packageId = "00mvvggkdhnt1sz53wxx4bza2";
const screenId = "00mvvggkdh1oak7q3f544nds7";

declare const exportRoutes: (routes: IPeersPackageRoutes) => void;
exportRoutes({
  routes: [{ packageId, peersUIId: screenId, path: `package-nav/${packageId}/games`, uiCategory: "screen" }],
});
```

```tsx
import type { IPeersPackageUIs } from "@peers-app/peers-sdk";

const screenId = "00mvvggkdh1oak7q3f544nds7";

declare const exportUIs: (uis: IPeersPackageUIs) => void;
exportUIs({
  uis: [{ peersUIId: screenId, content: () => <p>Choose a game</p> }],
});
```

With SDK 0.35.1 or earlier, add `propsSchema: zodAnyObjectOrArray` to the UI entry and import
`zodAnyObjectOrArray` from `@peers-app/peers-sdk`.

A UI bundle can also export the pieces of [UI contracts](./ui-contracts) the package provides:
`exportUIs({ uis, pieces: [implementPiece(...)] })`. A package that provides only UI contracts,
with no tables, tools or worker hooks, has no worker either.

Build with `peers-package build` and build the routes and UIs as usual. With no tables,
provided contracts, or background hooks, this package runs no worker. Its screens can still consume
other packages' contracts through `hostContract`; declare those dependencies with
`pkg.consumes(...)`. See [Routes and UI](./routes-and-ui) for the complete screen setup.

A screen's `hostContract` calls act as its package and reach only what it declares, so declare
every contract the screens call with `pkg.consumes(...)` ([Isolated screens](./isolated-screens)).

Older versions of Peers refuse packages that provide no contracts. Update all of a group's
devices to the current Peers before promoting one to beta or stable. A contract you do declare
must still have at least one member.

### App icons

Each entry in `pkg.appNavs` is one app on the [Apps screen](../System/Packages.md#the-apps-screen):
a `name`, an optional `displayName`, a [Bootstrap Icons](https://icons.getbootstrap.com/) class in
`iconClassName`, its `navigationPath`, and an optional `color` for its icon:

```ts
pkg.appNavs = [
  { name: "Games", iconClassName: "bi-controller", navigationPath: "games", color: "violet" },
];
```

Set `color` to a palette name (`blue`, `teal`, `red`, `amber`, `purple`, `orange`, `green`,
`pink`, `violet` or `slate`) or a six-digit hex color (`#rrggbb`), such as `"#1f3b73"`.

The tile keeps your color in both themes, with a white or dark Bootstrap icon. Choose a color
that stands out on the light tab strip. In light mode the tab icon uses your color as given.
In dark mode Peers lightens the tab icon if needed.

If you omit `color`, Peers picks a palette color based on the package id and app name, the same
on every device. If you use an unrecognized string, `peers-package build` warns you and Peers
uses the same fallback.

Peers 0.33.9 through 0.35.13 show palette colors but use the fallback for `#rrggbb`. To see
custom colors, use a version newer than 0.35.13.

Peers 0.33.8 and earlier refuse a package whose app nav has `color`, or any other key they don't
know, so the package doesn't load there. Add `color` once every device that runs your package has
a newer Peers. Newer versions leave out app-nav keys they don't know, so a package built with a
later SDK still loads.

Keep `iconClassName` a Bootstrap class, such as `bi-controller`. Peers draws only its first `bi-`
class; other classes in it are ignored. Current Peers also reads an icon reference there
(`bi:controller`, or one emoji), but older versions draw nothing for one, and a package can't yet
say which Peers it needs.

## Layout

News, for example:

```
news/src/
  consts.ts                ids
  package.ts               the contract and the declaration
  data/feeds.ts            schema + table
  data/headlines.ts        schema + table
  tools/refresh.tool.ts    definition + handler
  tools/headlines.tool.ts  definition + handler
  logic/feed-xml.ts        parsing (internal)
  contracts/voice-skill.v2.ts  a generated copy of Voice Hub's declaration
  ui/news.ts               the UI's client for the contract
  ui/…                     screens and widgets
```

## Tables

A table is defined once, from a zod schema. The manifest carries its fields as Peers IR, and the
package's handlers use the same definition with a call's `ctx`:

```ts
// data/headlines.ts
import { defineTable, z, zodPeerId } from "@peers-app/peers-sdk/define";

export const headlineSchema = z.object({
  headlineId: zodPeerId.describe("Headline id."),
  feedId: z.string().describe("Feed this story came from."),
  title: z.string().describe("Story title."),
  link: z.string().optional().describe("Story URL."),
});
export type IHeadline = z.infer<typeof headlineSchema>;

export const Headlines = defineTable({
  name: "Headlines",
  description: "Latest stories fetched for the saved feeds.",
  primaryKeyName: "headlineId",
  schema: headlineSchema,
});
```

In a handler, `Headlines(ctx)` has `get(id)`, `list(filter?, options?)`, `count(filter?)`,
`findOne(filter?)`, `save(row, options?)`, and `delete(id)`. `list` takes the same filters and paging
options as any Peers table (`Headlines(ctx).list({ feedId }, { page: 1, pageSize: 20 })`);
page numbers start at 1.

To page through a list while rows change, end `sortBy` with the table's primary key so ties
stay in the same order. Use the same filter and sort on every page. Read the first page with
`Headlines(ctx).list({ feedId }, { sortBy: ["title", "headlineId"], pageSize: 50 })`.
For each following page, pass the last row you read as `skipPast` in
`Headlines(ctx).list({ feedId }, { sortBy: ["title", "headlineId"], pageSize: 50, skipPast: last })`.
The next page starts after that title and id even if the row was deleted. A row whose title
changes between reads can appear twice or be missed.

A filter is an object of field values. `{ feedId }` matches rows whose field equals the value, and
an operator object compares: `{ publishedAt: { $gte: since } }`. The operators are `$eq`, `$ne`,
`$gt`, `$gte`, `$lt`, `$lte`, `$in` and `$nin` (with a list), `$exists`, and `$matchWords`
(every word appears in the field); `$and` and `$or` take lists of filters. A string is always the
text itself, even one starting with `$`, so a value a user or another member typed can't change
what a filter reads. To compare with another field of the same row, name it with `$col`:
`{ readAt: { $lt: { $col: "updatedAt" } } }`. Any other object or a list as a value is refused.
`null` as the value means the field is unset: `{ readAt: null }` and `{ readAt: { $eq: null } }`
match rows without a value, and `{ readAt: { $ne: null } }` matches rows that have one. `$ne` and
`$nin` match the rows without a value too, unless what they rule out includes `null`:
`{ tag: { $nin: ["work"] } }` lists the untagged rows, and `{ tag: { $nin: ["work", null] } }`
doesn't. `$in` matches them only with a `null` in its list. In an
[`any` field](#schemas-in-the-manifest), filters and sorts see only values that are text.

`save` parses
the row with the schema first, so defaults apply and an invalid row is rejected in the package.
An optional field saved as `null` or `undefined` is stored unset, a field with a default gets
the default, and reads leave unset fields out ([Empty values](#empty-values)). `save` resolves
to the row as stored. Its second argument accepts these options, enabled by setting them to `true`:

- `weakInsert`: seed a default row that yields to any real write, even an older edit from another
  device that hasn't synced yet. It has no effect when updating an existing row. With
  `restoreIfDeleted`, the row replaces the delete and yields to any real write made after it.
- `insertOnly`: create the row if missing; otherwise leave it untouched and return the stored row.
  Combine it with `weakInsert` when seeding defaults.
- `saveAsSnapshot`: reset the whole row to this value, replacing earlier field changes from other
  devices even if they haven't synced yet. Later writes still win.
- `restoreIfDeleted`: save a row whose id was deleted before; without it, that save is refused.

In a filter, a field set to `undefined` matches rows where that field is empty, as `null` does:
`list({ tag: undefined })` lists the untagged rows. Anywhere else, in options and in rows, a
field left `undefined` is left out.

One reply can carry about 16 MB. A `list` too large for that fails with an error that says so:
page it (`list(filter, { page, pageSize })`), or keep large values out of rows read many at a
time.
Rows read from storage and passed to a table override follow the same empty-value rule,
including nested fields written by an older package build.

The manifest types each field from its schema: an enum or a string literal is `string`, a
number or boolean literal is `number` or `boolean`, `zodPeerId` is `id`, and `zodFileId` is `id`
with `subType: "file"` ([File fields](#file-fields)).
Enum and literal fields declared with `.nullish()`, with empty or nested array elements, or with
a transform keep `any`, so the host can accept every value the schema allows. The manifest also
describes nested objects and enum values ([Schemas in the manifest](#schemas-in-the-manifest)).

List a table on a contract (`tables` in [`defineContract`](#the-declaration)) to expose it to
other packages and the UI, or on `pkg.tables` to keep it private. Pass `localOnly: true` to keep its rows on each device,
declare [indexes](#indexes) for the fields you query by, declare the fields that hold
[file ids](#file-fields), make each row its owner's with
[`signedBy`](#signed-tables), and raise `versionNumber` when its fields
or indexes change.

**When devices run different versions.** Every device keeps every field of a row, whatever
version of your package it runs. Each version reads the fields it declares, and its saves change
only those: a row's other fields keep their values. So an earlier version of your package keeps
working after a newer one reaches the group, rolling back to an earlier version loses nothing,
and two builds that use the same `versionNumber` both work. When a device updates your package,
its rows already have the values other devices saved in the new fields.

Add fields to synced tables as optional. On an unsigned table, you can also add a required field
with a fixed default such as `.default(false)`. A version that declares the field reads the
default in rows that lack it, such as rows saved on an earlier version, and filters on it too;
saving such a row unchanged doesn't write the default into it, as long as the field's schema
returns the default unchanged: an object default whose keys have defaults of their own
(`z.object({ theme: z.string().default("light") }).default({})`), or a default a transform
changes, is written by the first save of each such row. Give the field the full value instead
(`.default({ theme: "light" })`). Choose a JSON value the field's type accepts.

Only text can fill a new required field marked [`any` in the manifest](#schemas-in-the-manifest).
This includes records, `z.any()` and unions of number literals. For a map with a default
of `{}`, declare the new field with `z.object({}).catchall(z.number())` if its entries
are numbers. For a number with a default of `2`, use `z.number()`. A text default
can't contain a NUL character (`"\0"`) or an unpaired surrogate; registering such a table fails.
For a computed value, a date, or an id with no valid default, add an optional field and fill it
in your package's code. New fields on [signed tables](#signed-tables) and
tables on a contract version that [also implements](./contracts#evolving-stable-contracts-with-alsoimplements)
an earlier version must be optional.

On a synced table, Peers refuses a version that adds a required field without such a default,
makes an optional field required, or removes the fixed default of a field that stays required.
It also refuses changing that default, since devices on different versions would fill the same
row with different values. The error names the field. If an earlier release accepted a
non-text default on a required `any` field, keep that default unchanged. Older rows that
lack the field still read `""`.

Local-only tables can add required fields without a fixed default. Rows saved before then
read the field type's empty value, such as `""`, `0` or `false` (`""` in an `any` field).

Peers also refuses a version that changes a field's type or array shape, on any table. Add a
field with a new name instead. Devices can skip releases, so reserve a removed field's name for
its original type. A version doesn't see a value of another type in a field it declares (one an
earlier dev build saved, say). The row keeps that value until that version saves one of its own
in the field. An id is stored as text, though, so a field declared as an id shows text another
build saved there.

When a version removes a field, the field's values stay in the rows, and a version that
declares it again sees them. To get rid of the values, clear the field in a version that still
declares it.

A whole-row save (`saveAsSnapshot`, or any save to a signed table) also changes only the fields
its version declares. Like any whole-row save, it replaces the row on every device with this
device's copy, so it can overwrite an edit that hasn't reached the device yet, in any field of
the row. Limits when versions differ:

- An earlier version can read a row holding an enum value it doesn't know, but its schema
  refuses to save that row. Add a new field rather than widen an enum that earlier versions
  check.
- A key added inside an object field is dropped by an earlier version's save, unless that
  version's schema keeps unknown keys (`.passthrough()`).
- An earlier version that requires an id field (a file's, say) reads a row without one as an
  empty id, which its schema refuses to save. Keep an id field required once it is, or give
  every row a value.
- Before deleting a row you may restore (`restoreIfDeleted`), keep a copy from a version that
  shows every value you need. Restore it through a version that can write those values. The same
  applies when moving a row by saving a copy elsewhere (into another group, say) and deleting
  the original. Fields missing from the copy go with the delete, including fields a later
  version added or the newest version dropped.

Whether a table syncs is the group's choice: `localOnly` changes only with a higher
`versionNumber`, and a device on an earlier version follows it. An earlier version that keeps the
table local-only with a unique index can't follow a newer one that syncs it, so the device refuses
that version's tables until the package is updated. Devices running an older release
of Peers don't keep fields their version doesn't declare, so keep Peers up to date on all of
them.

**Changing fields copies the table.** When the version a device runs has other fields than the
one before it (an update that adds, removes or changes a field, or a rollback), the
device copies the whole table the first time your package uses it. A new
index alone doesn't copy it. While the copy runs, the device's other data calls wait for it, your
package's and other apps' alike, and it needs about the table's size in free storage. Rough copy
times, for rows of about 500 bytes:

| Table | Desktop app | Web app on a laptop | Web app on an older Android phone |
|---|---|---|---|
| 10,000 rows (5 MB) | 0.1 s | 0.2 s | 1 s |
| 100,000 rows (50 MB) | 1.2 s | 2 s | 8 s |
| 1,000,000 rows (500 MB) | 12 s | 17 s | 1.5 minutes |

Keep a table whose fields you'll change under about 100,000 rows (50 MB), so phones don't wait
many seconds after an update that changes them. The web app's screen can freeze for part of the
copy; on iPhone and iPad, and in Safari on a Mac, it freezes for all of it. A copy that runs past
10 minutes on a phone (several million rows) can stop, and it starts over the next time Peers
opens, so a table that large can't change its fields there. If Peers closes during a copy,
nothing is lost: it starts over.

Every call on a table goes through the package, its own handlers' and its consumers' alike: a
UI's or another package's `save` reaches the package's table and is parsed with its schema, so
defaults apply to them too
([Every call goes through the package](#every-call-goes-through-the-package)).

### Indexes

`indexes` lists the fields your queries filter or sort by, each index in order. A field is its
name, or `{ name, order: "DESC" }` for descending. An index only speeds up reads; it doesn't
change what a query returns:

```ts
export const Headlines = defineTable({
  // …
  versionNumber: 2,
  indexes: [{ fields: ["feedId", { name: "publishedAt", order: "DESC" }] }],
});
```

Adding, changing or removing an index is a schema change, so raise `versionNumber`.

**One row per key.** Add `unique: true` to an index only on a `localOnly` table. Remove duplicate
values before adding it: if existing rows already repeat a value, the table's calls fail until a
later version removes the index. On a synced
table, two devices could each save a row the other's unique index refuses. To keep one row per
key on a synced table, derive the row's id from the key with `idFromKey` (on a
[signed table](#signed-tables), declare `signedKey` instead). Two devices saving the same key
then write the same row, and sync merges it:

```ts
import { idFromKey } from "@peers-app/peers-sdk/define";

await Stores(ctx).save({ storeId: idFromKey(`store:${name}`), name });
```

Start the key with what it identifies (`store:`), so ids for different kinds of rows can't
collide.

To seed a default row for a key:

```ts
await Stores(ctx).save(
  { storeId: idFromKey(`store:${name}`), name },
  { weakInsert: true, insertOnly: true },
);
```

Use both flags: `insertOnly` preserves a row already stored on this device, while `weakInsert`
lets an edit from another device win when it arrives, even if it was made before this seed.
A [signed table](#signed-tables) refuses `weakInsert`, so don't seed its rows: read a missing
row as its defaults.

### File fields

Declare a field that holds a [System Files](../System/Files) id with `zodFileId`, or an array of
them, so Peers knows which files your rows use:

```ts
import { defineTable, z, zodFileId, zodPeerId } from "@peers-app/peers-sdk/define";

export const Members = defineTable({
  name: "Members",
  description: "Family members.",
  primaryKeyName: "memberId",
  versionNumber: 2,
  schema: z.object({
    memberId: zodPeerId,
    name: z.string(),
    avatarFileId: zodFileId.optional().describe("The member's photo."),
    attachmentFileIds: z.array(zodFileId).optional(),
  }),
});
```

A `zodFileId` is a peer id like any other: it validates, filters and reads the same way.

Keep a file's id in one of these fields for as long as the row needs its contents. After the
last declared reference goes, each device starts its own retention period before freeing unused
contents. A reference added later can fetch them again from another device that still has them.
See [file retention and availability](../System/Files#what-to-expect).

- **Top-level fields only.** A file id inside an object field, in a plain string field, or in a
  package variable doesn't count as a use. To attach several files to a row with details about
  each, give them a table of their own, one row per file.
- **Synced tables only.** A `localOnly` table doesn't keep files. Put the reference in a synced
  table so the other devices know the file is used too.
- **Raise `versionNumber`** when you change a field to `zodFileId`: it changes the table's
  definition. If a stable contract exposes the table, publish the changed table in a new
  contract version too.
- **The build warns** when a top-level field is named like a file id (`avatarFileId`, `fileIds`)
  but isn't a `zodFileId`, and when a `zodFileId` is nested in an object field.

### Signed tables

In a group, any Writer's device can change any row of an ordinary table, including rows other
members wrote. When each row should belong to one member, declare the table `signedBy` a
field that holds the owner's user id (a required `zodPeerId`). Add `signedKey` when each owner
has one row per key, such as one row per branch:

```ts
export const Refs = defineTable({
  name: "Refs",
  description: "Each member's published branch tips.",
  primaryKeyName: "refId",
  schema: z.object({
    refId: zodPeerId,
    ownerUserId: zodPeerId.describe("The member whose ref this is."),
    repoId: zodPeerId,
    ref: z.string(),
    oid: z.string().optional().describe("Empty once the owner removes the ref."),
  }),
  signedBy: "ownerUserId",
  signedKey: ["repoId", "ref"],
});
```

Peers then enforces ownership on every device:

- **Only the owner writes a row.** `save` succeeds only when `ownerUserId` is the signed-in
  user; a row naming anyone else is refused with `Write not authorized`. Peers signs the row
  with the user's key as it's saved, whoever saves it: your handlers, a UI, or another package
  through your contract. Your code never handles keys. The signer is always the user of the
  device the save runs on: a tool that other members call on this device
  ([remote tool calls](./contracts#remote-tool-calls-across-devices)) saves rows as this
  device's user, not as its caller.
- **Peers sets each row's id from its owner.** So another member can't claim an owner's row
  id, even on a device that hasn't got that row yet. (Ids are 25 characters: a member who
  chooses part of your key, such as a repository they created, and spends heavily on computing
  could find a row of theirs with the same id. That would hide your row on some devices until
  you change its key, but never change it.)
  - With `signedKey`, the id comes from the owner and the key fields. Saving the same key
    again updates that row, and each member has their own row for a key. Pass a fresh id from
    `newid()` or the id from `Refs.rowId({ ownerUserId, repoId, ref })` when saving. `rowId`
    applies your owner and key field schemas as `save` does, including transforms, and gives
    the id to use for `get`. A row's key can't change: save a row under the new key, and mark
    the old one.
  - Without `signedKey`, give a new row an id from `newid()` as usual. Peers stores the row
    under an id made from that id and the owner, and `save` resolves to the row with its id.
    Use the returned row's id for later saves once that row is available on the device.
  - Either way, use the id of the row `save` returns, not one you chose, to link other rows to
    it.
- **Other members' devices verify it.** A row reaching a device through sync is stored only
  when its owner is a Writer (or above) in the group and the signature checks out against the
  owner's key. A row that was changed after signing, signed by someone else, signed by a
  member who has since left or is only a Reader, or stored under an id that isn't its owner's
  is refused, and the row on record stays as it was. A device that has a version of a row
  refuses an older version, so a copy served again can't roll it back. A device that hasn't
  stored the row yet may accept an old copy served as current, though, until the owner saves
  again. If your package depends on order (a branch tip that only moves forward), keep a
  counter in the row and don't act on a lower count than this device already has. Signatures
  apply only to the table and context where the owner saved the row. When an owner rotates
  their signing key ([Identity](../System/Identity.md)), Peers updates their rows' signatures
  for the new key. Only `signature` and `signedAt` change, but your watchers see those rows change.
- **Rows aren't deleted.** A delete can't be signed, so `delete` is refused on a signed table,
  locally and from sync. To remove something, have the owner save the row with a field that
  says so, such as `deleted: true` or an empty `oid`, and have readers skip those rows.

Reads work as before. Peers adds `signature`, `signedAt`, `signedContextId`, `signedTableId`,
and `signedIdSeed`; leave these out of your table schema and let Peers manage them. Consumers
don't need to declare these fields in their contract schemas. All text in a row, including
strings and keys inside object and array fields, must be well-formed Unicode. `save` refuses a
row with an unpaired surrogate, such as text cut in the middle of an emoji.

In the personal context, local saves still require the signed-in owner and are signed, and
`delete` is still refused. Synced writes between your own devices are unchecked, as for other
personal data.

A signed table can't be `localOnly`, and its primary key is a `zodPeerId` other than the owner
field (for one row per owner, use `signedKey: []`). Each `signedKey` field is a required
string, id, number, or boolean (an enum or a literal is fine). Its `save` refuses
`weakInsert`: a row counts from when its owner signs it, so read a row the owner hasn't saved
yet as its defaults instead of seeding one. A table is signed from its first version or never,
with the same `signedKey` and primary key: a later version that adds, removes, or changes
`signedBy`, `signedKey`, or `primaryKeyName` fails to load wherever an earlier version was
installed. Add new columns as optional fields without defaults so existing rows keep verifying.
A device still on an earlier version stores rows saved with the new columns as they are, and
when their owner saves one there, the new columns keep their values under the new signature.
To sign rows an existing table holds,
declare a new signed table and have owners save their rows into it. In a group, a signed table
can't be deleted (the Data Explorer's Delete refuses it), and its rows stay when the package is
uninstalled.

### Watching your own tables

A package can respond to changes in its own tables, whoever made them: its own handlers, a UI or
another package through a contract, or another device through sync. Pick the way by what the
response is:

- **To tell other packages and screens** that rows changed, bind one of your contract's events
  to the table with [`autoEmit`](#auto-emit). Peers emits the event itself, without your worker,
  and subscribing to it doesn't start your worker either.
- **To do work** when rows change, even while your worker is off, declare a
  [reaction](#reactions). Peers starts the worker for the changes that match.
- **Only while your worker runs anyway**, subscribe in [`pkg.onStart`](#background-work). The
  subscription starts and ends with the worker, and a package with `onStart` has its worker
  started by anyone subscribing to its events (an [`autoEmit`](#auto-emit) event aside).

```ts
pkg.onStart(async (ctx) => {
  await Requests(ctx).subscribe(async ({ op, dataObject }) => {
    if (op !== "delete" && dataObject.status === "pending") {
      await runRequest(ctx, dataObject);
    }
  });
});
```

- Changes arrive one at a time, in the order they happened. `op` is `insert`, `update`, or
  `delete`. `source` is `local` for a change made on this device and `remote` for one synced
  from another. `dataObject` is the row as `list` returns it.
- When two local saves of the same new id overlap and both succeed, the handler gets one
  local `insert` followed by one local `update`. If the row already exists, both writes
  arrive as local updates.
- Rarely, one edit arrives in two updates: when code in the Peers app changes a row again
  while saving it, the first update can already show the later edit, and the save that stores
  it sends it again.
- The package's own writes arrive too, including the ones the handler makes, so make sure a
  handler's write doesn't set it off again.
- A handler that throws is logged, and later changes still arrive.
- A handler gets the same deadline as a tool call. Past it, the overrun is logged and later
  changes stop waiting for it, so start long work without awaiting it in the handler.
- The subscription lasts until you call the function `subscribe` resolves to, or the worker
  stops. Changes made while the worker isn't running aren't replayed: subscribe first, then
  read what's already there.
- To watch only pending requests changed on this device, use
  `Requests(ctx).subscribe(handler, { source: "local", where: { status: "pending" } })`.
  Peers checks each change before it reaches the worker
  ([Getting only the changes you show](#filtered-subscriptions)).
- This is for the package's own tables. A UI or another package subscribes to a contract
  table's `dataChanged` instead ([Using the contract from a UI](#using-the-contract-from-a-ui)).
- Don't subscribe in `onStart` just to emit an event when rows change: that keeps your worker
  running for every subscriber, and its changes are missed while it's off. Bind the event with
  [`autoEmit`](#auto-emit).
- To act on changes while the worker is off, or on another package's table, declare a
  [reaction](#reactions). Peers starts the worker for matching changes. By default, the
  reaction [skips its own writes](#reaction-loops) on this device.

### Moving data from an old-style package

A package ported from the old host-backed style to `/define` gets new, empty tables: the new
tables are named after the package, the old ones after the table ids the old version chose. To
keep the data, the new version copies it once, on each device:

- **Read the old table from the package's UI.** The UI can still open it with the old table
  definition (`getTableContainer().getTable(oldMetaData, oldSchema)`). Save each row through
  the new table, keeping its id.
- **Copy only rows the new table doesn't have yet.** On a synced table every device runs the
  copy, and the copies merge because the ids match. Save each copied row with
  `{ weakInsert: true, insertOnly: true }`: `insertOnly` leaves a row this device already has
  alone, and `weakInsert` makes the copy yield to any real write, so a device that copies late
  can't undo an edit made after another device's copy. Still let the device sync first, so it
  copies current rows. A row this device deleted since stays deleted: its save is refused as
  deleted, so count it as skipped. Pause the package's writes during the copy.
- **For a big table, compare ids before sending rows.** Give the copy contract a Reader tool
  that takes a page of ids and returns the ones the new table lacks, and send only those rows.
  Once the first device's copy has synced, a later device only sends ids. Read the old table in
  pages by id (`{ taskId: { $gt: lastId } }`, sorted by id) rather than by page number, so rows
  syncing in meanwhile can't shift a page. Tasks copied about 29,000 rows this way in about
  30 seconds, 300 per call; a device whose rows were already copied took about 10 seconds.
- **Skip a row that won't parse** rather than failing its batch: count it, and name a few in
  the result so they can be looked at.
- **Put the copy tool on a contract of its own.** The later version that removes the copy then
  simply stops providing that contract. A tool on the package's main contract can't be removed
  once a stable release freezes that contract, only replaced by a stub.
- **Parse old rows leniently.** Rows read in the UI and sent to a tool come in their stored
  form: an object in an `any` field (a `z.record`, for one) is JSON text in rows an earlier
  release of Peers saved and an object in newer ones, and an empty field can be `null`. Give the
  copy tool a schema that drops `null`s, takes an object or its JSON text, and coerces dates
  (`z.coerce.date()`).
- **Copy into read-only tables through a tool.** A table whose class refuses consumers' saves
  ([read-only to its consumers](#overriding-table-methods)) takes the copy through a tool of
  your own: the UI reads the old rows in pages and passes them to it in batches, and the tool
  saves them with the table's package-only write method.
- **Record that the copy is done**, for example in a `groupDeviceVar`, and have background work
  wait for it.
- **Release the new version to the group**, so devices switch together. Until a device switches,
  it keeps writing the old table. Its new rows carry over when it switches, but an edit it makes
  to a row another device already copied doesn't. Deletions from the old table don't remove
  copied rows either, so keep the switch short.
- **Rehearse it in a throwaway group.** Install the old version there, add rows with its
  screens, then reload the new build in that group and check the copied rows before the real
  group switches. Turn off **Reload packages on page refresh** on that device first, or a page
  load selects your folder's new build in whichever group is active
  ([Avoid production folder reloads](./development-and-production#current-setup-caveats)).
- **Remove the copy code** in a later version, once every device has run it. The old tables
  stay in storage; nothing reads them any more.

Package settings stored with `deviceVar` and the like don't carry over either: new-style
variables are named per package. Copy the ones worth keeping the same way. The exception is a
variable the old version already named `<packageId>_<name>` with its own package id. A new-style
variable `<name>` in the same scope is stored under that name, so the new version reads the old
value with no copy. For the group scopes, that holds when the old version wrote it in the same
group.

### Mentionable rows

Give a table `mentions` to make its rows mentionable: `<` in any Peers editor finds them by
title, in every group, and a link to one shows its live title and opens your screen. Peers reads
the table itself for this; no package code runs. Add `trigger: "#"` to have `#` find them alone,
as a Labels package would. See [Mentions](./mentions).

```ts
mentions: { kind: "note", label: "Note", titleField: "title", route: "app?noteId={id}" },
```

### Overriding table methods

To change what a table does, give it a class, as you would any table class. Extend
`PackageTable` for the table's schema and override a method; `super` reaches Peers:

```ts
class FeedsTable extends PackageTable<typeof feedSchema> {
  async save(feed: z.input<typeof feedSchema>) {
    return super.save({ ...feed, title: feed.title.trim() });
  }
}

export const Feeds = defineTable({
  name: "Feeds",
  description: "RSS or Atom feeds shared with the group.",
  primaryKeyName: "feedId",
  schema: feedSchema,
  tableClass: FeedsTable,
});
```

- `Feeds(ctx)` returns a `FeedsTable`, and so does every consumer call your class changes, so
  an override is the logic every caller gets. `this.ctx` is that call's context.
- `super.save` parses the row with the schema (defaults and transforms apply) and stores it;
  `get`, `list`, `count`, `findOne`, and `delete` go straight to storage.
- `dataChanged(event)` sees each change on its way to one subscriber, with `this.ctx` carrying
  that subscriber. Return it, return a changed copy, or return `undefined` to drop it. By
  default it passes the change through.
- Consumers can call the six standard methods, each at a level
  ([Who can call a table's methods](#table-method-access)). Other methods on the class stay
  private to the package unless you add them with `@tableMethod`.
- The class runs in the package's worker, like the rest of its code, never in the host. A
  call it doesn't change doesn't need the worker, so Peers serves it without starting the worker
  ([Calls Peers serves without the worker](#calls-peers-serves-without-the-worker)).

A table can also be read-only to its consumers, when its rows must change through a tool. Hide
`save` and `delete` with `@tableMethod({ private: true })`
([Who can call a table's methods](#table-method-access)); your own tools still call them. Timers
does it the older way: a timer's row and its device schedule change together, in `write-timer`,
so its class refuses `save` and `delete` for every caller, its own code included, and the
package stores the rows it plans through a method of its own:

```ts
export class TimersTable extends PackageTable<typeof timerSchema> {
  async save(): Promise<never> {
    throw new Error("Timers change through the write-timer tool");
  }
  async delete(): Promise<never> {
    throw new Error("Timers change through the write-timer tool");
  }
  /** The package's own write. */
  write(timer: ITimer) {
    return super.save(timer);
  }
}
```

### Who can call a table's methods {#table-method-access}

A table on a contract is the contract's basic API for its data: other packages, screens, the CLI
and agents read and write it without a tool for each. It serves six methods, each at a level:

| Method | Level |
|---|---|
| `get`, `list`, `count`, `findOne`, and `dataChanged` subscriptions | Reader |
| `save` (inserts or updates) and `delete` | Writer |

Peers checks the caller's level before the call reaches your package, as it does for a tool, so
a group's Reader can read the table but not change it. Your package's own code (`Feeds(ctx)` in a
handler) reaches its tables directly and isn't held to these levels. Your screens are callers
like any other: they call through `hostContract` as the signed-in user, so a screen needs that
user to have the method's level and can't call a method you hide. Give the screen a tool for
that.

To change a level, hide a method, or add one, pass your class as `tableClass` to `defineTable`
and put `@tableMethod` on the method. If another decorator wraps that method, put `@tableMethod`
above it so the declaration applies to the wrapper. Below it, Peers doesn't see the declaration:
a standard method serves as if it weren't decorated, and a method you add isn't callable.

```ts
import { AccessLevel, PackageTable, tableMethod, z, zodPeerId } from "@peers-app/peers-sdk/define";

class FeedsTable extends PackageTable<typeof feedSchema> {
  @tableMethod({ accessLevel: AccessLevel.Admin })      // only admins delete a feed
  async delete(feedId: string) {
    return super.delete(feedId);
  }

  @tableMethod({ private: true })                        // callers can't call count
  async count(filter = {}) {
    return super.count(filter);
  }

  @tableMethod({                                         // a method of your own
    accessLevel: AccessLevel.Writer,
    description: "Give a feed a new title.",
    input: z.object({ feedId: zodPeerId, title: z.string().min(1) }),
    output: z.object({ title: z.string() }),
  })
  async rename({ feedId, title }: { feedId: string; title: string }) {
    const feed = await this.get(feedId);
    if (!feed) throw new Error("No such feed");
    const saved = await this.save({ ...feed, title });
    return { title: saved.title };
  }
}
```

- **A level** can be lower or higher than the default. A table of records might keep `delete` for
  Admins. A table other apps log to might take `save` at Reader, so a call held to Reader, such
  as one made under a Read only [delegate grant](../System/Delegates.md), can still add a row.
  A lower level doesn't change what a group shares: a group's Reader can then save, but those
  rows stay on that person's own devices, because other members' devices keep nothing a Reader
  writes ([Groups](../System/Groups.md)). If the person later becomes a Writer, the rows they
  saved as a Reader sync to the group too.
- **`private: true`** hides a standard method from callers; your own code still calls it. Hide
  `save` and `delete` to make a table read-only, so its rows change only through your tools.
  A table's `dataChanged` follows `list`: it needs the same level, and hiding `list` hides it too.
  An update that raises or hides `list` applies to subscriptions already open as well: one the
  new version wouldn't admit stops getting changes.
  Hiding one read doesn't hide what the others return: while `list` is open, a caller can still
  count rows or find one, so hide or raise those together.
- **A method of your own** takes one object argument, like a tool. Give it a `description`, an
  `accessLevel`, and a Zod object for `input`; your method runs only once the argument passes
  that schema. An optional `output` describes the result. Use one for an operation on this
  table's rows, and a tool for a workflow across tables or anything outside the table.
- **Callers call a method you add by name**, with its one argument: another package with
  `News(ctx).tables.Feeds.rename({ feedId, title })`, a screen through `hostContract`, and the
  REPL and agents the same way. `peers contracts add` doesn't generate its type yet, so
  TypeScript callers need a cast for now.
- The class's other methods, the ones `@tableMethod` doesn't add, stay private to your package.
- A subclass keeps its parent class's declarations: an override without `@tableMethod` serves
  at the level the parent declared, and one with it replaces the parent's.

**Levels and hiding are your package's policy**, as a tool's level is: changing them doesn't change
the contract, even a stable one. **A method you add is part of the contract**, as a tool is: adding
one to a stable contract needs a new version ([Evolving stable contracts](./contracts#evolving-stable-contracts-with-alsoimplements)).
Callers of the older version, which the new one also implements, don't see the new method, and
their calls to a method both versions have are checked against the older version's input.

A package whose table class uses `@tableMethod` needs a Peers host from the same release or later:
an older host refuses its manifest. A table without it runs on any host. `@tableMethod` is a
standard decorator, as TypeScript 5 compiles by default: leave `experimentalDecorators` off in
your `tsconfig.json`, or `@tableMethod` throws as soon as your table class loads.

## Tools

A tool's definition and its handler sit together. Name it as
[Naming tools and contracts](./contracts#naming) describes: camelCase, verb first.

```ts
// tools/refresh.tool.ts
import { AccessLevel, defineTool, z } from "@peers-app/peers-sdk/define";

export const refreshTool = defineTool({
  name: "refresh",
  usageDescription: "Fetch every saved feed and replace its headlines.",
  accessLevel: AccessLevel.Writer,
  timeoutMs: 90_000,
  inputSchema: z.object({}),
  outputSchema: z.object({
    updated: z.number().describe("Feeds that were fetched."),
    errors: z.array(z.string()).describe("Feeds that failed."),
  }),
  handler: async (args, ctx) => {
    // ...
    return { updated, errors };
  },
});
```

- The handler gets the input as `inputSchema` parses it, and its own `ctx`: host calls made
  through it act for that call's caller. Calls run concurrently, so a handler that reads and
  then writes shared state runs that change through a small queue
  ([Worker isolation](./contracts#isolated-contract-packages-electron)).
- An input with a `.default()` or `.catch()` is optional in the manifest, including one wrapped
  with `.refine()`, `.readonly()`, or `.brand()`. The guest applies the fallback before the
  handler runs, so it also works for calls through the tools catalog. A `z.preprocess` that
  fills in a missing value isn't visible to the manifest, so that input stays required.
- `accessLevel` is the level a caller needs (the manifest carries it as `suggestedAccessLevel`).
  `timeoutMs` is the call's deadline, up to 120 seconds; the call's `ctx.signal` aborts when it
  passes ([Stopping on time](#ctx-signal)).
- `outputSchema` describes the result for callers and the catalog; the result isn't parsed with
  it. Return every required output field yourself, including fields with schema defaults. The
  result is copied as JSON would carry it, so an optional field can be left `undefined`.
- An assistant's model sees a tool's inputs in full: nested objects and the values an enum
  allows ([Schemas in the manifest](#schemas-in-the-manifest)). An optional input sent as `null`,
  as models often do, is left out before the handler sees it ([Empty values](#empty-values)).
- A contract another package declares, such as [Voice Skill](./voice-skills), is implemented
  from its declaration ([below](#declaring-a-contract-other-packages-implement)). One you have
  only as IR can be declared with `inputFields` and `outputFields` instead of schemas; such a
  tool's input reaches the handler as sent, so a call from another package can pass `null` for
  an optional input.

### Where a call came from: `ctx.caller` {#ctx-caller}

Use `ctx.callerUserId` to tell who the call acts for and `ctx.caller` to tell what made it.
Peers sets `ctx.caller.kind` for the immediate caller. If A's screen calls B's tool and B's
worker calls yours on the same device, you see `"package"` with B's package id.

| `ctx.caller.kind` | The call came from | `packageId` | `deviceId` |
| --- | --- | --- | --- |
| `"screen"` | a package's [isolated screen or piece](./isolated-screens) in this device's Peers window | the screen's package | |
| `"package"` | a package's code (`ctx.callConsumedTool`), or Peers calling for it | the calling package | |
| `"delegate"` | a package acting for you under its "Acts for you" grant, such as Operator | the delegate | |
| `"device"` | another device, directly or [by mail](../System/Mail.md) | the package it called for, if it named one | the device |
| `"scheduler"` | a [System Scheduler](../System/Scheduler.md) wake-up | | |
| `"event"` | an event or subscription delivery, a subscription starting or ending, or a [telemetry alert](../System/Telemetry.md#alerts) your package declared | | |
| `"job"` | one of your [jobs](#jobs), started by Peers | | |
| `"reaction"` | one of your [reactions](#reactions), handed changes by Peers | | |
| `"local"` | this device's own Peers window, the `peers` CLI, a user-defined telemetry alert, or another local source not listed above | | |

To accept a button press only from your own screens and pieces, check both the kind and
the package id.

```ts
handler: async ({ messageId, action }, ctx) => {
  // Use the same packageId you assigned to pkg.packageId.
  if (ctx.caller?.kind !== "screen" || ctx.caller.packageId !== packageId)
    throw new Error("Press the button on screen");
  // ...
},
```

- **A screen can be driven by automation.** A direct call from `peers eval` on this device
  arrives as `"local"`. If `peers ui click` presses a button and the screen calls your tool
  directly on this device, you see `"screen"`.
- **The target device matters.** Passing `ctx.deviceId` to
  [`ctx.callRemoteTool`](./contracts#remote-tool-calls-across-devices) runs the tool here with
  the same provider and permissions as `ctx.callConsumedTool`. The tool sees `"package"` with
  your package id. On another device it sees `"device"`.
- **For a `"device"` call, treat `packageId` as a claim by the sending device.** For
  [mail](../System/Mail.md), `ctx.caller.deviceId` is a claim too. Use `ctx.callerUserId`
  for the sender. If your tool also accepts
  [mail from strangers](../System/Mail.md#who-may-mail) at `TrustLevel.Unknown`, the
  sender's user id alone doesn't prove who they are.
- `ctx.caller` is `undefined` in `onStart` and on Peers 0.35.5 and earlier.

## Schemas in the manifest

The manifest describes each schema (a table's rows, a tool's input and output, an event's
payload, an observable's value) as a list of Peers IR fields. Each field has a `name` and a
`type`: `string`, `number`, `boolean`, `id`, `Date`, `object`, `blob`, or `any`. The rest say
more about the value:

Peers IR is Peers' own on purpose. Its types match one to one what Peers stores and checks: ids,
dates, files, one rule for empty values, objects that stay open, a column per field. JSON Schema
and zod don't match that, so Peers owns the IR and the rules that convert it to and from them:
you write zod, and models and the Contract Catalog get JSON Schema generated from the IR.

| Key | Comes from | Means |
| --- | --- | --- |
| `optional` | `.optional()` or `.nullish()`; on a tool input, also `.default()` or `.catch()` | The value may be empty ([Empty values](#empty-values)). |
| `isArray` | `z.array(...)` | The value is an array; `type`, `fields`, and `enumValues` describe each element. `optional` applies to the whole array. |
| `fields` | `z.object(...)` | The object's own fields, nested up to 16 levels. |
| `enumValues` | `z.enum`, `z.nativeEnum`, a literal, or a union of literals | The only values allowed. |
| `defaultValue` | A top-level field on an unsigned table ending in `.default(value)` or `.default(value).describe(...)`. Use a fixed, non-null value that survives a JSON round trip unchanged. | The value Peers fills in for a row that lacks the field. |
| `defaultFrom` | A top-level field on an unsigned table ending in `.default(Date.now)` (a number) or `.default(newid)` (an id or string) | `"now"` or `"newid"`: Peers fills a row it saves without the field with the time in milliseconds, or a new id. A row that's read doesn't get one. |
| `min`, `max` | On a table's fields: a string's `.min()`, `.max()`, `.nonempty()` or `.length()`; a number's `.min()`, `.gte()`, `.nonnegative()`, `.max()`, `.lte()` or `.nonpositive()` | The shortest and longest a string may be, or the least and most a number may be, inclusive. On an array field, each element's. |
| `exclusiveMin`, `exclusiveMax` | On a table's fields: a number's `.gt()`, `.positive()`, `.lt()` or `.negative()` | A number the value must be above, or below. |
| `integer` | On a table's fields: a number's `.int()` | The value is a whole number. |
| `minItems`, `maxItems` | On a table's fields: an array's `.min()`, `.nonempty()`, `.max()` or `.length()` | The fewest and most elements the array may hold. |

```json
{
  "name": "place",
  "type": "object",
  "fields": [
    { "name": "city", "type": "string" },
    { "name": "unit", "type": "string", "enumValues": ["F", "C"] },
    { "name": "zone", "type": "string", "optional": true }
  ]
}
```

- When a value arrives, the Runtime checks a table row, a tool's input, or an event payload
  against `type`, `optional`, and `isArray`, and an observable's value against its
  `valueType`. A tool's input is also checked against each top-level field's `enumValues`,
  before your handler runs. A save Peers serves itself also checks a table field's length and
  range, and fills its default
  ([Calls Peers serves without the worker](#calls-peers-serves-without-the-worker)).
  Otherwise `fields`, `enumValues` and the length and range keys describe values for consumers
  and for the models that call tools; the package's schema enforces them when it parses. So a
  row synced from a device running a newer version of the package isn't refused for a value the
  older schema doesn't list, or for a length the older schema doesn't allow.
- An object keeps keys its `fields` don't list. An object with no fields of its own
  (`z.object({}).passthrough()`) is opaque: its entry has no `fields`, and any keys pass.
- Some schemas are described by type only: records (`z.record`), unions of objects, tuples,
  lazy schemas, a value inside a transform or a preprocess, and arrays of arrays.
- In a table row, a field described by type only is an `any` field, and so is a `z.union`, even of
  numbers. A read returns its value as it was saved, whether that's an object, a number or text.
  Filters, sorts and [indexes](#indexes) see only its text values. For example, `{ level: 2 }`
  can match the text `"2"` but misses the number `2`. In queries, non-text values count as unset
  for an optional field and as the default text (usually `""`) for a required field. Give fields
  you query by a type, such as `z.number()`. Rows saved by an earlier release of Peers keep the
  text they were stored as, such as an object's JSON
  ([Tables](../System/Tables.md#values-in-object-and-array-fields)). For a map in a row, such as
  item names to numbers, use `z.object({}).catchall(z.number())`: it's an `object` field, so it
  reads back as an object in every row.
- The IR can't say that an array's elements may be empty, and then lists no enum values for
  them. For now, avoid `null` or `undefined` elements and arrays of arrays in table rows and tool
  inputs: the Runtime refuses them even where the schema allows them.
- An observable's entry carries the value's full shape as `value`, beside the `valueType` the
  Runtime checks ([Observables](#observables)).
- Hand-written IR, for a contract defined elsewhere, can use the same keys. `peers-package`
  fails the build on a field key it doesn't know, so a typo doesn't go unnoticed, and on a
  length, range or `defaultFrom` key anywhere but a table's fields.
- A package built with an SDK that writes `fields`, `enumValues`, or `value` needs a Peers host
  from the same release or later; an older host refuses its manifest.

### Empty values

A field in Peers has one empty value: missing. Wherever the manifest describes a value (a table
row, a tool's input and output, an event payload, an observable's value, and the objects nested
in them), `null`, `undefined`, and a field left out all mean the same:

- An optional field that's `null` or `undefined` is left out, so your code doesn't receive `null`
  for one. The exception is a tool declared with `inputFields`: a call from another package
  reaches it as sent.
- A field with a default gets the default when it's empty, where the schema parses the value:
  table saves, tool inputs, event emits, and observable writes. A tool's result and an
  observable's source aren't parsed, so give their fields with defaults a value yourself.
- A required field without a default can't be empty.
- A table row saved with an empty field reads back without it.
- Values the manifest doesn't describe field by field, such as those inside `z.record`,
  `z.unknown()`, or `z.any()`, are left as they are, `null`s included.

Declare a field that may be empty with `.optional()`. `peers-package build` refuses
`.nullable()` unless the field is also optional (as with `.nullish()`) and has no default,
because the field would never hold `null`. An observable's whole value may still be `null`
([Observables](#observables)).

A tool can't tell "clear this field" from "leave it alone" by `null` versus a field left out.
When it needs to, take the fields to clear as an input, such as `clear: z.array(z.string())`.

## Calling contracts

`contractRef(contractId, version)` names a contract the package calls. Declare it with
`pkg.consumes(...)` and call it from a handler with that call's `ctx`:

```ts
import { newid, SystemHttp, SystemScheduler } from "@peers-app/peers-sdk/define";

const page = await SystemHttp(ctx).tools.request({
  requestId: newid(),
  method: "GET",
  url,
  responseType: "text",
});
```

`SystemHttp` and `SystemScheduler` are typed references to [System HTTP](../System/HTTP.md) and
[System Scheduler](../System/Scheduler.md); `SystemContractCatalog`
[lists every provider of a contract](#calling-every-provider-of-a-contract).
`SystemIdentity` exposes only `getSession()` to packages; the other System Identity tools
refuse package callers. `SystemGroupMembers.getMembers()` returns current membership of the
calling package's own context, with no group-id argument. `SystemFiles` saves and reads files
in that context ([System Files](../System/Files.md)). `SystemNotifications` notifies the
signed-in user or members of the package's group ([Notifications](../System/Notifications.md)).
`SystemGroups` lists the package's groups with their names, colors and icons
([below](#groups-colors-and-icons)). All eight references are exported from
`@peers-app/peers-sdk/define` and declared with `pkg.consumes(...)`.

```ts
import { SystemIdentity, SystemGroupMembers } from "@peers-app/peers-sdk/define";

// In the package declaration:
pkg.consumes(SystemIdentity);
pkg.consumes(SystemGroupMembers);

// Inside a tool handler, using that call's ctx:
const { userId } = await SystemIdentity(ctx).tools.getSession();
const { dataContextId, personal, members } = await SystemGroupMembers(ctx).tools.getMembers();
// members: [{ userId, name?, role, accessLevel }]
```

`getSession()` may have no `userId` while signed out. Membership includes the founder and
Readers; removed members and roles below Reader are omitted. Names are optional, from signed
user profiles. In the personal context, the list contains only that user. Use `accessLevel`
for permission comparisons and `role` for its display label. These are local-only contracts;
packages call them within a tool invocation, like System Scheduler.

### Groups, colors and icons

Each group has a color and an icon, which its admins set and each person can change for
themselves ([Groups → Colors and icons](../System/Groups.md#colors-and-icons)). Show a group with
them, so it looks the same in every app, instead of a color or icon of your own.

In a screen, pass your existing group row as `fallback`. It stays visible while the list loads
and on a host that predates group looks.

```tsx
import * as PeersUI from "@peers-app/peers-ui";
import type { ReactElement } from "react";

type GroupRowProps = { groupId: string; fallback: ReactElement };

export function GroupRow(props: GroupRowProps) {
  return typeof PeersUI.useGroup === "function" ? <GroupWithLook {...props} /> : props.fallback;
}

function GroupWithLook({ groupId, fallback }: GroupRowProps) {
  const group = PeersUI.useGroup(groupId);
  if (!group) return fallback;
  return (
    <span>
      <PeersUI.GroupIcon icon={group.icon} color={group.color} variant="tile" /> {group.name}
    </span>
  );
}
```

- `useGroups()` lists every group the person is in, with Personal first, then in the order they
  put their groups in ([The order of your groups](../System/Groups.md#the-order-of-your-groups)).
  Keep that order when you list groups, rather than sorting them by name. `useGroup(groupId)`
  gives one. Outside React, `groupsObservable()` is the same list as an observable.
- `GroupIcon` draws a group's icon in its color, or with `variant="tile"` on a square of the
  color. An emoji keeps its own colors, so beside a name use the tile or add a `ColorDot`, or the
  group's color won't show.
- `ColorDot` draws a small dot in a color, ringed so it shows on any page. `useResolvedColor(color)`
  gives a color's `fill`, `onFill` (for a glyph on it) and `accent` (for a dot or line on the
  page) in the current theme. Don't fill behind small text with a group color: put a dot or a
  stripe beside text in the normal text color.
- `Icon` draws any icon reference (`bi:house-fill`, one emoji) or Bootstrap class.
- People change a group's look in Peers: the group switcher's menu, and **Info → Change color
  and icon** on the group's page. Packages, their screens included, can read looks but not save
  them, so a package only shows looks and doesn't add a way in of its own.

When your package sends an icon to another app through a package contract, keep writing a
Bootstrap class so older versions of the receiving app can still draw it. Calendar 0.1.14 and
later draws a Calendar Source's `iconClassName` with `Icon`, so it would also take `bi:<name>` or
one emoji, but older Calendars draw the value as a class. For example, a Calendar Source can
publish this value.

```json
{ "title": "Tasks", "iconClassName": "bi bi-check2-square" }
```

In a tool, consume `SystemGroups` (optionally, so the package still runs on an older Peers):

```ts
import { SystemGroups } from "@peers-app/peers-sdk/define";

pkg.consumes(SystemGroups, { optional: true });

const { groups } = await SystemGroups(ctx).tools.listGroups();
```

A package in Personal sees every group the person is in; a package in a group sees only that
group. Every value is checked: `icon` is `bi:<name>` or one emoji, `color` is a palette name or
`#rrggbb`, and `colorHex` is the color as `#rrggbb`.

If the optional tool is unavailable, use the group's name and look your package already has.

Type your own references with the contract from
[`defineContract`](#the-declaration), imported with `import type` so none of the provider's code
comes along. A handler in News can reference its own contract this way:

```ts
import type { News } from "../package";

const NewsRef = contractRef<typeof News>(contractId, contractVersion);
await NewsRef(ctx).tools.refresh();
const latest = await NewsRef(ctx).tables.Headlines.list({}, { pageSize: 5 });
```

- Every tool and table is typed from the contract, and an id or version that doesn't match it is
  a compile error. A tool whose input has no required field can be called without one.
- `tables` has the same methods as the package's own table handle. Each call goes through the
  providing package's table (its class, if it has one), so `save` takes the schema's input and
  the provider's defaults and transforms apply.
- `observables` reads a contract's observables as this call's caller:
  `await Weather(ctx).observables.forecast.get()`, and `.set(value)` on a writable one.
  An empty whole observable value is `null` on the wire; check for it before using the result.
  To clear a writable whole value, declare a schema that allows `null` and pass `null`.
- Tool input and saved rows are copied as JSON would carry them: a field left `undefined` is
  omitted.
- A contract [declared on its own](#declaring-a-contract-other-packages-implement) is its own
  reference: `VoiceSkill(ctx).observables.widget.get()`, with no `contractRef`.
- Without the contract's types (another package's contract you don't have the source for), type
  just the tools, with the provider's tool signatures (`IHttpConsumer["tools"]`).

A package can call its own contract this way when the Runtime should check the caller again.
For example, Timer Controls calls Timers' `write-timer` through the Runtime for each change.

### Calling every provider of a contract

A call through a reference uses the provider selected by `pkg.consumes`, including its
provider preferences; calls to the package's own provided contracts use that package. A hub
that works with every installed provider, the way Voice Hub works with every voice skill, declares
`SystemContractCatalog` too, lists the providers, and passes `{ providerPackageId }` when it
calls the reference:

```ts
import { SystemContractCatalog } from "@peers-app/peers-sdk/define";
import { VoiceSkill } from "./contracts/voice-skill.v2";

const { providers } = await SystemContractCatalog(ctx).tools.listContractProviders({
  contractId: VoiceSkill.contractId,
  version: VoiceSkill.version,
});
for (const { packageId } of providers) {
  const widget = await VoiceSkill(ctx, { providerPackageId: packageId }).observables.widget.get();
  // ...
}

// The listing also includes the contracts each provider exposes.
// Call their tools as described under "Exposing your contracts through a hub's contract".
```

Declare the contract the providers serve with `pkg.consumes(...)` as well (`{ optional: true }`
when the package works with none installed). Tools and observables can pick a provider this way;
table calls can't yet, and fail if you pass one.

When each provider offers different tools, as they would to a command palette or an assistant,
the providers expose their own contracts through the hub's (see "Exposing your contracts through
a hub's contract").

## Package-internal state

A package keeps its own state in persistent variables, declared at module scope the same way
as in any Peers code: `deviceVar`, `userVar`, `groupVar`, `groupDeviceVar`, and `groupUserVar`,
from `@peers-app/peers-sdk/define`. They need no `ctx`.

```ts
import { deviceVar } from "@peers-app/peers-sdk/define";

const refreshSchedule = deviceVar("refreshSchedule", { defaultValue: "" });

const scheduleId = refreshSchedule(); // read
refreshSchedule(next.scheduleId); // write
await refreshSchedule.loadingPromise; // wait until the background write settles
```

- Each is an observable. `v()` reads, `v(value)` writes, and `v.subscribe(fn)` hears every
  change, including one made on another device (a `userVar` or `groupVar` synced in).
- The Runtime loads every variable declared at module scope when the package's worker starts,
  before the first call, so handlers can read them right away. A variable created later loads
  when it's created; await its `loadingPromise` before reading it.
- A callable write updates the value at once and is saved in the background, in order.
  `loadingPromise` waits for it to settle; a failed background save is logged.
  When a handler depends on persistence, use `await writePackageVar(v, value)` from `/define`:
  it returns the written value and rejects a failed save, even for an unchanged value.
  `await readPackageVar(v)` rereads storage and rejects read failures. Both retain the variable's
  value type. These helpers operate on package variables, and apply no observable schema;
  validate the value before writing when needed.
- `v.delete()` clears the stored value and goes back to the default. Writing `null` or
  `undefined` does the same. A screen that declares the variable reads its own default then.
- The variables are the package's own: the Runtime prefixes each name with the package's id,
  so they never clash with another package's. They aren't part of any contract; to share a value,
  expose an observable instead.
- Outside a worker (in tests, or while `peers-package` reads the declaration) a variable is an
  in-memory observable that starts at its default.

## Events

An event is a signal out. Define it with its payload schema, list it on a provided contract,
and emit it from anywhere in the package:

```ts
import { defineEvent, z } from "@peers-app/peers-sdk/define";

export const finished = defineEvent({
  name: "finished",
  description: "A timer finished.",
  payloadSchema: z.object({
    title: z.string().describe("The timer's label."),
    kind: z.string().default("timer").describe("What finished."),
  }),
});

export const Timers = defineContract({ /* … */ events: [finished] });

await finished.emit({ title: "Tea" }); // no ctx
```

- `emit` parses the payload with the schema first, so defaults apply and a bad payload fails in
  the package. It resolves once the host has accepted the event. An event without a payload is
  sent with `emit()`.
- It needs no `ctx`: the package emits for itself, from a handler, a timer, or other background
  work. An event listed on two provided contracts goes out on both.
- The payload is copied as it's sent, the way JSON would carry it: `undefined` fields are left
  out, and `undefined` array entries become `null`. Dates and `Uint8Array`s are kept. A value
  that can't be sent (a function, a `Map`, a cycle, `NaN`) fails `emit`.
- The manifest describes the parsed payload: an optional field may be empty, and subscribers
  receive it left out ([Empty values](#empty-values)). A field with a transform accepts any
  value.
- Events aren't replayed: subscribers get the ones emitted while they're subscribed.
- Outside a worker, `emit` checks the payload the same way and sends nothing.
- For a contract defined elsewhere, pass `payloadFields` (Peers IR) instead of a schema, or list
  the IR event in the contract's `events` directly when the package doesn't emit it.

**Subscribing doesn't start your worker** when your package has no `pkg.onStart`: nothing in it
would run because a subscriber arrived. Your code's `emit`s reach subscribers whenever the worker
runs for something else: a tool call, a job, a reaction. A package with `onStart` has its worker
started by the first subscriber, as before, so its start hook can emit. An event bound with
[`autoEmit`](#auto-emit) never starts it.

### Events Peers emits from your tables {#auto-emit}

When an event only says "these rows changed", let Peers emit it. Bind the event to one of your
own tables with `whenRowsChange`, in the `autoEmit` of the contract that lists the event:

```ts
import { implementContract, whenRowsChange } from "@peers-app/peers-sdk/define";

export const TasksCalendarSource = implementContract(CalendarSource, {
  tools: { /* … */ },
  autoEmit: {
    itemsChanged: whenRowsChange(Tasks, {
      changed: ["title", "body", "status", "dueDT", "repeats", "sortOrder"],
      payload: { itemIds: { $distinct: "taskId" } },
    }),
  },
});
```

Peers checks each change to the table against the binding, gathers the ones that match for
250 ms, and emits the event once with what they listed, on each device, without your worker.
Subscribing to the event doesn't start your worker either. `defineContract` takes the same
`autoEmit` for a contract your package defines.

- **Filters.** `on`, `source`, `where`, `whereBefore` and `changed` mean what they mean on a
  [filtered subscription](#filtered-subscriptions), and the build refuses a filter Peers can't
  match, with the same message. `source` is `any` unless you say otherwise: subscribers want to
  hear about changes synced from other devices too. With `where`, a row that stops matching it
  also fires the event (`leaving`), so a task whose due date is cleared leaves the calendar; pass
  `leaving: false` to turn that off. With no filters, every change fires it.
- **Payload.** Each payload field is `{ $distinct: "<column>" }`: the distinct values of one
  column across the changes in the batch, before and after an update. A row with nothing there
  adds nothing. The field must be an optional list in the event's payload schema, of the
  column's type (a list of strings holds ids), and the event can't have a required field the
  binding doesn't fill. Declare the list plainly, as `z.array(z.string()).optional()` or
  `z.array(z.enum([...])).optional()`: Peers doesn't apply a length or value check on it
  (`.max()`, `.nonempty()`, `.int()`), and the build refuses a `z.nativeEnum` list (use
  `z.enum`). Leave `payload` out for an event without one.
- **TypeScript checks names.** It checks the event against the contract, columns in `changed`,
  `where`, `whereBefore` and `$distinct` against the table, and payload fields against the event's
  schema. A misspelled payload field gives an error on the event's name. The last line identifies
  the field, for example `Type '"itemIdz"' is not assignable to type '"itemIds"'`.
  Write `payload` in the `whenRowsChange` call and let TypeScript infer the binding's type.
  A `Record<string, …>` payload or an `IAutoEmitBinding[]` annotation leaves field names to the
  package build. So does an event declared with `payloadFields`, a schema that accepts any key
  and names none, or an event name inferred as `string` (a definition kept in a variable without
  `as const`) or as a pattern such as `` `${prefix}Changed` `` with a `string` prefix.
- **More than 200 values.** A list that would hold more is left out of the payload, never cut
  short. Write subscribers so a missing list means "anything may have changed": read everything
  again.
- **Only while someone listens.** Peers watches the table only while the event has a subscriber
  on that device. A change with nobody listening emits nothing, as an event nobody hears does.
- **Your code may still emit it.** `emit()` works on a bound event too, with the same payload
  schema, and subscribers get both alike, so one change can arrive twice.
- **One or more bindings.** Pass a list to fire one event from several tables or filters; each
  binding gathers and emits on its own. A package can have up to 16 bindings.
- **Your own tables only.** To act on another package's table, declare a [reaction](#reactions).
- **Not part of the contract.** Adding or changing a binding changes no contract version, and
  consumers don't see it.
- A package that uses `autoEmit` needs Peers 0.35.10 or later: an older Peers refuses it rather
  than load it with events that never fire. So does any package with events and no `onStart`,
  once it's built with this SDK: its manifest tells Peers that subscribers don't need the worker.

The Packages screen lists each binding in the package's About tab, beside its reactions, and so
does [`peers packages get`](../System/CLI.md#peers-packages).

## Observables

An observable is one value other packages and the UI can read, watch, and (when `writable`)
write. Define it over a `source` the package already uses: a package variable, or a plain
in-memory `observable()`.

```ts
import { defineContract, defineObservable, groupVar, observable, z } from "@peers-app/peers-sdk/define";

const location = groupVar("location", { defaultValue: { query: "", unit: "F" } });
const conditions = observable<{ temp: number } | null>(null);

export const Weather = defineContract({
  // contractId, version, name, description, tools …
  observables: [
    defineObservable({
      name: "location",
      description: "Saved city and display unit.",
      schema: z.object({ query: z.string(), unit: z.enum(["F", "C"]) }),
      writable: true,
      source: location,
    }),
    defineObservable({
      name: "conditions",
      description: "The latest reading.",
      schema: z.object({ temp: z.number() }).nullable(),
      source: conditions,
    }),
  ],
});

conditions({ temp: 71 }); // the package reads and writes the source as usual
```

- **A package variable** is stored. Peers reads it for consumers, and sends its changes from
  any side to subscribers (including changes synced from another device), without starting the
  package's worker. Peers can also write plain values while the worker is stopped
  ([Calls Peers serves without the worker](#calls-peers-serves-without-the-worker)). Pass
  `viaWorker: { reads: true }` (or `writes`) to `defineObservable` to send them through the
  worker anyway. Give the variable a fixed `defaultValue`. While it is unset, a read that Peers
  serves returns the default recorded at build time. A read through the worker returns the
  default from that worker's package load. A generated value such as `newid()` can differ.
- **An in-memory observable** is held by the package's worker. Reading it starts the worker,
  which publishes the value before the read returns, and the package's changes reach
  subscribers as they happen. The value starts over when the worker does. Use it for state
  that doesn't need to outlive the worker, like what the package is doing right now.
  - The worker publishes after the package's variables load, so a value derived from them
    starts out right.
  - Each value is copied as it's published, like an event payload.
  - `peers-package` fails the build when the source's starting value doesn't fit the value
    type. If the first publish still fails, the worker doesn't start; later failed publishes
    are logged.
- Consumer reads and writes run under the caller's authority. A write must fit the manifest's
  value type, then is parsed with the schema before the source takes it, for stored and
  in-memory observables alike. A stored write replies once its value is saved, and fails if
  the save does.
- The schema sets the value type the Runtime checks (`string`, `number`, `boolean`, `object`,
  `id`, or `any`): an enum or string literal is `string`, an array is `object`, and a value
  that can be `null` or `undefined`, or that comes from a transform, is `any`. Values are JSON,
  so a schema with a `Date` anywhere in it is rejected. The manifest also carries the value's
  full shape as `value`: a nullable object, say, is `any` to the Runtime and an optional object
  with its fields to readers ([Schemas in the manifest](#schemas-in-the-manifest)). Fields of an
  object value follow [Empty values](#empty-values).
- For a contract defined elsewhere, pass `valueType` instead of a schema, or list the IR
  observable (with its `persistentVar` binding) in the contract's `observables` directly.

## The declaration

`src/package.ts` exports the package's own contract and default-exports the package's
definition:

```ts
import {
  defineContract,
  definePackage,
  SystemHttp,
  SystemScheduler,
} from "@peers-app/peers-sdk/define";

export const News = defineContract({
  contractId,
  version: 1,
  name: "News",
  description: "Headlines from a few RSS and Atom feeds.",
  tables: [Feeds, Headlines],
  tools: [refreshTool, headlinesTool],
});

export default definePackage((pkg) => {
  pkg.packageId = packageId;
  pkg.version = version;
  pkg.provides(News);
  pkg.provides(NewsVoiceSkill);
  pkg.consumes(SystemHttp);
  pkg.consumes(SystemScheduler, { optional: true });
  pkg.network = { allowedHosts: ["feeds.bbci.co.uk", "feeds.npr.org"] };
  pkg.appNavs = [{ name: "News", iconClassName: "bi bi-newspaper", navigationPath: "app" }];
});
```

- `defineContract` declares a contract: its id (from `newid()`), version, name, description,
  and the `tables`, `tools`, `observables`, and `events` it exposes. `alsoImplements: [1]` keeps
  serving an older, frozen version's consumers with this version's handlers
  ([Package contracts](./contracts#evolving-stable-contracts-with-alsoimplements)). It checks each member's
  kind and rejects a name used twice. The value and its member lists are frozen and typed
  read-only. Export it so the package's UI (and other packages) can reference it by type.
- `pkg.provides(contract)` provides it. A contract another package declares is provided the same
  way, once implemented: News's `NewsVoiceSkill` is Voice Hub's Voice Skill declaration with
  News's widget, exposing News ([below](#exposing-your-contracts-through-a-hubs-contract)).
- `pkg.consumes(ref, { optional })` declares a dependency. Without `optional` it's required: the
  package installs but waits, with no tools, background work or screens running, until a
  package that provides the contract runs in the same group, and then starts by itself
  ([Required contracts](./contracts#required-contracts)). News requires System HTTP, a contract
  Peers itself provides, and uses System Scheduler only when it's there.
- `pkg.network`, `pkg.appNavs`, and `pkg.executionMode` set the manifest fields of the same
  names.
- `pkg.requestsDelegate({ level, why })` asks the person to let the package act for them
  through the Tool Catalog, up to `level` ([System Delegates](../System/Delegates.md)). It
  grants nothing by itself.
- `pkg.globalWidgets` lists what the package draws over every app
  ([Global widgets and commands](./global-widgets)).
- `pkg.microphone = { reason }` lets the package's screens use the microphone, once the person
  allows it on each device ([Isolated screens](./isolated-screens#the-microphone)).
- `pkg.onStart(fn)` runs background work when the worker starts ([below](#background-work)).

## Declaring a contract other packages implement

Some contracts have many providers: every voice skill provides Voice Skill, and Voice Hub works
with each one. Declare such a contract on its own, with no handlers, in the package that owns it,
and let each provider implement it. In this example a dashboard declares a Dashboard Card contract
with a tool, an observable, and an event ([Voice Skill](./voice-skills) is a real one, with an
observable and an event):

```ts
// dashboard/src/contracts/dashboard-card.ts: no handlers, safe to import or copy
import {
  AccessLevel,
  declareContract,
  declareObservable,
  declareTool,
  defineEvent,
  z,
} from "@peers-app/peers-sdk/define";

// Exported, so providers can emit it.
export const cardAlert = defineEvent({
  name: "alert",
  description: "The card needs attention.",
  payloadSchema: z.object({ title: z.string() }),
});

export const DashboardCard = declareContract({
  contractId: "00mvokbnd4asry58e038t5yuj", // from newid()
  version: 1,
  name: "Dashboard Card",
  tools: [
    declareTool({
      name: "summary",
      usageDescription: "A one-line summary for the card.",
      accessLevel: AccessLevel.Reader,
      inputSchema: z.object({}),
      outputSchema: z.object({ text: z.string() }),
    }),
  ],
  observables: [
    declareObservable({
      name: "card",
      description: "The card's title and icon.",
      schema: z.object({ title: z.string(), iconClassName: z.string().optional() }),
    }),
  ],
  events: [cardAlert],
});
```

- `declareTool` and `declareObservable` take what `defineTool` and `defineObservable` take,
  without the handler or the source. Events (`defineEvent`) and tables (`defineTable`, without a
  `tableClass`) are listed as they are.
- `declareContract` checks the same things as `defineContract`, and refuses a member with a
  handler or a source.

A provider implements the declaration: a handler for each tool and a source for each
observable, by name. The result is a contract to provide:

```ts
import { deviceVar, implementContract } from "@peers-app/peers-sdk/define";
// A generated copy of the dashboard's declaration (see below).
import { DashboardCard, type DashboardCardObservables } from "../contracts/dashboard-card.v1";

export const TasksCard = implementContract(DashboardCard, {
  tools: {
    summary: async (input, ctx) => {
      // `input` is typed from the declared input schema, and the result from the output schema.
      return { text: "3 tasks due today" };
    },
  },
  observables: {
    card: deviceVar<DashboardCardObservables["card"]>("card", {
      defaultValue: { title: "Tasks", iconClassName: "bi-list-task" },
    }),
  },
});

// In definePackage:
pkg.provides(TasksCard);
```

- Handlers are typed from the declaration: the parsed input in, the declared output back. A
  source must hold the declared value. A writable source must accept every value allowed by the
  declaration; give its variable or `observable()` that full value type.
- A missing or unknown member fails the build, so an implementation can't drift from the
  declaration: its manifest shape comes from the declaration.
- A tool's entry may set this provider's deadline: `summary: { handler, timeoutMs: 90_000 }`.
  Its access level and `authorityPropagation` come from the declaration.
- A declared event is emitted with its own `emit` (`cardAlert.emit({ ... })`), from any
  package that provides an implementation listing it. Export the declaration's events so
  providers can reach them.

Consumers use the declaration as the reference: `pkg.consumes(DashboardCard, { optional: true })`,
`DashboardCard(ctx).tools.summary({})` in a handler, and `hostContract(DashboardCard)` in a UI.

A declaration holds no handlers or sources, so other packages can import it or copy it. Once a
stable package release freezes a contract version, its shape can't change (the Runtime refuses
a provider whose shape differs); descriptions may still change. Contracts from dev and beta
packages remain mutable. `npx peers-package contract freeze` records what a stable release froze,
so your build catches a change first
([Package lifecycle](./package-lifecycle#freeze-your-contracts-before-a-stable-release)).

### Exposing your contracts through a hub's contract

A package can only call contracts it declares with `pkg.consumes`, so a hub can't call a
provider's own contracts directly: it doesn't know them when it's built. Instead, a provider's
implementation of the hub's contract can name other contracts it provides. The hub contract's
consumers may then call those contracts' tools on that provider:

```ts
// News
pkg.provides(News);
pkg.provides(
  implementContract(Hub, {
    observables: {
      widget: deviceVar("voiceSkillWidget", { defaultValue: { peersUIId: newsWidgetId } }),
    },
    exposes: [News],
  }),
);
```

- Each exposed contract must also be in `pkg.provides`; the build fails otherwise. It takes the
  contract or its reference (`contractRef(contractId, version)`).
- `exposes` isn't part of the hub's contract. It belongs to this provider, so it doesn't freeze
  with the hub's contract, and a generated copy of the hub's contract doesn't carry it.
  Changing it takes a new release of your package.
- The hub reaches only the exposed contracts' tools, each at its own access level. Their tables,
  observables, and events still need `pkg.consumes`.
- Expose a small contract when your main one has tools a hub shouldn't reach, such as one your
  scheduler calls back.

Installing your package makes its exposed tools available to every package that consumes the
hub's contract, including hubs installed later.

A hub lists each provider's exposed contracts with `listContractProviders` (see "Calling every
provider of a contract"). Each provider's `exposes` lists, per exposed contract, its name and
description, and the tools the current caller may run there, with each tool's description,
access level, and JSON Schema for its arguments. Then the hub calls the tool on that provider:

```ts
for (const provider of providers) {
  for (const exposed of provider.exposes ?? []) {
    // exposed.name, exposed.tools[i].name, .description, .inputSchema ...
  }
}

// Later, the tool the user or model chose:
await contractRef(exposed.contractId, exposed.version)(ctx, {
  providerPackageId: provider.packageId,
}).tools[toolName](args);
```

Such a call runs as the signed-in user, never with more than the user's own level, and fails
when there's no signed-in user or when it names another device:

- The hub's consume ceiling on the hub's contract applies, if an admin set one. When several
  consumed hub contracts expose the same target on that provider, any eligible one may admit
  the call.
- If your package consumes or provides the target contract directly, its ordinary call rules
  apply instead, including its direct consume ceiling and provider restrictions.
- An ordinary calling tool caps it at that tool's own level; a calling tool declared
  `authorityPropagation: "preserve"` passes the user's level through.
- A call that names no provider, a provider that doesn't expose the contract, or one outside
  the hub's `providerPackageIds` is refused as an undeclared consume.
- The listing is a guide: the Runtime checks every call again.

### Getting a declaration you don't have

From your package folder, fetch a registered contract from the running Peers:

```bash
peers contracts add 00muxgugn6xvs8f2r80ru205t@2
```

Add `-c <groupId>` for a group, or `--device <deviceId>` to read another device's contracts.
The file is written locally to `src/contracts/<name>.v<version>.ts`. Use `--dir <folder>` to
choose the package folder, `--out-dir <folder>` to change the output directory, and
`--name <Name>` to choose the export name.

A [UI contract](./ui-contracts) works the same way: you get a `declareUIContract(...)` file
whose pieces' props and emits are typed, for `pkg.consumes` and `hostUIContract`.

If the contract isn't registered, or you're working offline, use
`npx peers-package contract add <source>` with one of:

- A declaration module and its export, such as `../voice-hub/src/contracts/voice-skill.ts#VoiceSkill`.
  This needs `esbuild` in your package: `npm install --save-dev esbuild`.
- A provider's `dist/package.bundle.js` or `dist/manifest.json`. Add
  `--contract <contractId>@<version>` if it provides several contracts.
- A JSON file previously saved from `getContractDefinition` (the complete result, including
  tool access levels).

The offline command uses `--root <folder>` for the package folder. Both routes generate the
same file for the same contract. Check it in and regenerate it rather than edit it.
Both accept `--check`: it writes nothing and exits `1` if the file is missing or out of date,
including a file whose older generated format needs updating.

The file exports the declaration, its events, and types for observable values, event payloads,
and table rows. It preserves declared types, descriptions, fixed defaults, and tool access
policy. If you implement the generated declaration, its table schemas omit length and range
checks, regexes, and defaults made for each row. Supply values such as ids and timestamps
when saving to those tables.
For contracts with tables, use an up-to-date Peers host or generate from the provider's
declaration module or built bundle.

## Background work

`pkg.onStart(fn)` runs `fn(ctx)` each time the package's worker starts: after the package's
variables load, and before its in-memory observables publish, so a value `fn` sets is the first
one readers see. Weather loads its cached forecast into its `forecast` observable this way, and
follows the saved city:

```ts
export default definePackage((pkg) => {
  // …
  pkg.onStart(async (ctx) => {
    forecast({ snapshot: await loadForecast(ctx), refreshing: false, error: "" });
    location.subscribe(() => {
      /* the saved city changed, here or synced from another device */
    });
  });
});
```

- The worker waits for `fn`, and a failure fails its start (and every call to the package), so
  catch what can fail and don't await long-running work. Hooks run in the order they're added.
- `ctx` belongs to no call. It reaches the package's own tables, and the package's variables,
  events, and observables work as usual. Calls to other contracts, System HTTP included, are
  refused outside a call.
- Worker timers (`setTimeout`, `setInterval`) can use the package's own tables and variables
  the same way, but not other contracts. For work that keeps going and calls other contracts,
  declare a [job](#jobs). To fetch or call other contracts at a time, have a
  tool book its next run with [System Scheduler](../System/Scheduler.md): the scheduled tool
  runs as a call, with the access of the person signed in on the device, so a Reader's device
  can't run a Writer tool this way. Whether it also runs as that person depends on what made the
  schedule ([Who a wake-up runs as](../System/Scheduler.md#who-a-wake-up-runs-as)). Weather's
  `refresh` books the next refresh an hour out each time it runs, keeping the booking's id in a `groupDeviceVar` so the next refresh replaces it, and its widget
  calls `refresh({ ifStale: true })` when it opens to start the cycle.
- Workers start on first use, so `onStart` runs when something first calls the package's code
  on that device, not at install. A [job](#jobs) counts as a use: on desktop and headless
  devices, a package with jobs starts its worker a few seconds after Peers starts, and when
  it's installed or turned on. Reading a table Peers serves without the worker, or a stored
  observable, doesn't start it
  ([Calls Peers serves without the worker](#calls-peers-serves-without-the-worker)): work that
  only started because a screen read a table no longer starts that way. Start it from a tool
  the screen calls, or keep the table's reads in the worker with `viaWorker`.

`ctx.deviceId`, on every `ctx`, is the id of the device the worker runs on. Use it to keep work
on one device, such as background work that needs tools or credentials only one machine has:
save the chosen device's id in a group variable, and start the work in `onStart` only where
`ctx.deviceId` matches. It says where the code runs, not who is calling, so never use it to
decide what a caller may do.

`ctx.callerUserId` is the user a call acts for: the signed-in user for a call from this device's
own screens, CLI or scheduled tools, and the member whose device called for a
[remote tool call](./contracts#remote-tool-calls-across-devices). Use it to record who did
something, such as who created a row, and for rules about your own rows, such as only a
message's author editing it. You don't need it to check the member's role: Peers has already
checked the call against the member's access rules. For a contract event delivery it
identifies the subscriber, not the person who caused the event. Where the call came from
(a screen, the CLI, another device) is [`ctx.caller`](#ctx-caller).

`ctx.callerUserId` is `undefined` in `onStart`, when no user identity is available, and on Peers
versions before it existed. Timers and `watchOwnedTable` callbacks have no caller of their own.
A `ctx` captured from an earlier call keeps that call's metadata. For local work on an older
host, you can use [System Identity](../System/Identity.md)'s `getSession` to learn the signed-in
user. That fallback can't identify a remote caller.

`pkg.onStop(fn)` runs `fn()` when the package's worker stops: when another version replaces
this one, when the package is turned off or removed, and when Peers quits.

```ts
let watcher: ChildProcess | undefined;
pkg.onStart(async (ctx) => {
  watcher = startWatching(ctx);
});
pkg.onStop(() => {
  watcher?.kill();
});
```

- Use `onStop` for local cleanup such as ending child processes, closing files, or flushing a
  buffer. It gets no `ctx`. By the time it runs, Peers refuses access to the package's tables,
  variables, and events. Save progress in the running call [before it returns](#ctx-signal).
- The worker's subscriptions to tables, variables, and events end with it, so there's no need
  to unsubscribe in `onStop`. Peers would refuse those calls anyway.
- Running calls get up to 3 seconds to return first, or none when the user leaves or turns off
  the group. Then the worker gets 5 seconds for its stop hooks, and it's ended. A crash or a
  forced kill runs none, so check for leftovers in `onStart` if they matter.
- In a privileged package, ordinary child processes end with the worker whether or not `onStop`
  ends them ([Provider execution modes](./getting-started#provider-execution-modes)).

### Stopping on time: `ctx.signal` {#ctx-signal}

Tool calls, scheduled wake-ups, contract event deliveries and [reactions](#reactions) each get an
[`AbortSignal`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) on `ctx.signal`.
Check `ctx.signal?.aborted` before starting work and between steps. Return promptly when it's
true. Peers 0.35.3 and earlier leave `signal` undefined.

Once the signal aborts, `ctx.signal?.reason.name` tells you which happened first.

- `"AbortError"` means Peers is quitting, trying to activate a new version, or turning off
  or removing the package, or the user is leaving or turning off the group. If the update
  fails, the old version keeps running. Calls already asked to stop stay aborted, and later
  calls get live signals again.
- `"TimeoutError"` means the call reached its deadline, normally 30 seconds or the tool's
  `timeoutMs`. The call fails. The handler can still write its own tables and variables while
  the worker runs, but it can no longer call other contracts.

For example, this scheduled tool tries to book its next run first, even if Peers has already
asked it to stop. Then it copies batches until none are left or the signal aborts.

```ts
handler: async (args, ctx) => {
  await bookNextTick(ctx);
  while (!ctx.signal?.aborted) {
    const batch = await nextBatch(ctx);
    if (!batch || ctx.signal?.aborted) break;
    await copyBatch(batch, ctx);
  }
  return { stopped: ctx.signal?.aborted === true };
},
```

- Peers gives running calls up to 3 seconds **in total** to return before `onStop`. A call
  that starts during the stop can already be aborted. Save progress while the call still
  has its usual access to other contracts, [System Scheduler](../System/Scheduler.md)
  included, and its own tables and variables. When Peers quits, a wake-up that starts
  after the grace period ends can fail to book its next run. The stop doesn't extend the
  call's deadline. Peers logs an error naming the package for calls that overrun the grace
  or are still running when the worker ends. A handler still running past its call's deadline
  isn't named, because that call has already failed. Work that ends with the worker can be
  lost.
- Leaving or turning off a group gives no grace period. The signal aborts, the package's calls
  to Peers stop working at once, its own tables and variables included, and the worker ends.
  Save progress as you go when losing it matters.
- After a call returns, stopping the worker won't abort that call's signal. Use the signal
  from `onStart` for work that outlives a call.
- The signal from `onStart` aborts only when the worker is about to stop. Stop loops and clear
  timers when it aborts. Peers doesn't wait for them, so save progress as you go. Check
  `aborted` before adding a listener because a listener added after the abort never runs.

  ```ts
  pkg.onStart((ctx) => {
    const timer = setInterval(() => void flushQueue(ctx), 60_000);
    const stop = () => clearInterval(timer);
    if (ctx.signal?.aborted) stop();
    else ctx.signal?.addEventListener("abort", stop, { once: true });
  });
  ```

To wait inside a call, use `ctx.sleep(ms)` rather than a timer of your own. It waits `ms`
milliseconds, or less once the call's signal aborts, and resolves `true` after the full wait and
`false` when the signal ended it. On `onStart`'s `ctx`, a sleep ends early only when the worker
is about to stop. A wait can be up to 2,147,483,647 ms (about 24 days); a negative, longer or
non-number one is refused. Peers 0.35.4 and earlier don't provide it.

### Reactions: code that runs when rows change {#reactions}

A reaction runs when rows in a table change. Peers checks each change against the reaction's
filters, even while the package's worker is off, and starts the worker for matches. Declare
the reaction with `defineReaction` and list it in `pkg.reactions`. Its `run` is private to the
package.
To tell other packages that rows changed, without running code, bind an event instead
([`autoEmit`](#auto-emit)).

This example uses your package's `packageId` and `version`, the ID and type of the Tasks
contract you consume, and your own `fileInvoice` function.

```ts
import { contractRef, definePackage, defineReaction } from "@peers-app/peers-sdk/define";
import { packageId, version } from "./package-info";
import { TASKS_CONTRACT_ID, type TasksContract } from "./tasks-contract";
import { fileInvoice } from "./invoices";

const Tasks = contractRef<typeof TasksContract>(TASKS_CONTRACT_ID, 1);

const onInvoiceTask = defineReaction({
  name: "on-invoice-task",
  description: "Files new tasks that mention an invoice.",
  table: { contract: Tasks, table: "Tasks" },
  on: ["insert"],
  where: { title: { $matchWords: "invoice" } },
  run: async ({ changes }, ctx) => {
    for (const { row } of changes) await fileInvoice(ctx, row);
  },
});

export default definePackage((pkg) => {
  pkg.packageId = packageId;
  pkg.version = version;
  pkg.consumes(Tasks);
  pkg.reactions = [onInvoiceTask];
});
```

**Choosing a table.** Use `table: Items` for a table from `defineTable` that you expose in a
contract or list in `pkg.tables`. For another package's table, use `{ contract, table }` and
declare that contract and version with `pkg.consumes`. A missing required provider makes the
package [wait](../System/Packages.md#waiting-packages). If the dependency is optional, the
reaction can show as stopped while the rest of the package runs. When several packages provide
the contract, the reaction watches the provider the package's own calls reach, so
`providerPackageIds` and `fallbackToDefaultProvider` in `pkg.consumes` apply to it too
([declaring a consumed contract](contracts.md#declaring-a-consumed-contract)).

The person signed in must be allowed to list the consumed table, and
[Peers must serve its reads](#calls-peers-serves-without-the-worker). Otherwise the reaction
starts out stopped with a reason. If it stopped for lack of access, gaining access alone
doesn't restart it. Restart Peers to check again. Once the reaction is watching, Peers checks
access before each batch. If the person loses access, the delivery fails and `run` gets no rows.

**Choosing changes.** All applicable filters must match.

- `on` takes a nonempty list of `"insert"`, `"update"` and `"delete"`, each at most once.
  Omit it for all three.
- `source` defaults to `"local"` for writes on this device. Choose `"remote"` for changes synced
  from elsewhere or `"any"` for both. See [Remote changes](#reaction-remote-changes).
- `where` tests the row after the change, or the deleted row for a delete.
- `changed` requires at least one of the named top-level fields to change.
  `whereBefore` tests the previous row. Both apply only to updates. The build refuses them
  if `on` excludes updates. They leave inserts and deletes alone.

For example, to catch tasks becoming Done, exclude inserts and deletes explicitly.

```ts
on: ["update"],
changed: ["status"],
whereBefore: { status: { $ne: "Done" } },
where: { status: "Done" },
```

Use a filter object for each of `where` and `whereBefore`. As with [`list`](#tables), use field
values or one operator per field (`$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`,
`$exists` or `$matchWords`). Combine filters with `$and` and `$or`. Use `$col` inside a comparison.
Peers also accepts `$substr` inside a comparison, though the SDK's TypeScript types don't cover
that operand. Use `null` to test for an unset field and ISO strings for dates. The build
refuses `undefined`, `$expr` and, for your own tables, unknown field names.

`$matchWords` looks for each space-separated word anywhere in the field, ignoring case for
ASCII letters. It treats `%` and `_` as wildcards. For example, `"50%"` also matches `"500"`.

For consistent results on consumed tables, compare values of the same type and avoid
filtering on `any` and `blob` fields. In the web app, matching large or high-precision numbers
as text can also give different results from `list`.

**What `run` gets.** Peers calls `run({ reaction, changes, missed }, ctx)` with the reaction's
name and up to 50 changes in the order this device saw them. It delivers one batch at a time
per reaction. Different reactions can run concurrently. Each change has `op`, `source`
(`"local"` or `"remote"`) and `row`, the row tested by `where`.

An update normally includes `previous`, the row before the change, and `changedFields`, the
names of the top-level fields that changed. Peers ignores updates with no visible changes,
treating missing fields and `null` alike. Rarely, one edit arrives in two updates: when code in
the Peers app changes a row again while saving it, the first update's `row` can already show
the later edit, and the save that stores it sends it again. **When the previous row is
unavailable**, an update passes `changed` and `whereBefore` and carries neither `previous` nor
`changedFields`. If you need proof of a transition, check `previous` in `run`.

**Who it runs as.** As for a [job](#jobs), calls to other contracts use the person signed in
on this device and their current role in this group. The write that caused the change grants
no permissions, and it doesn't limit them either: a change made by someone with less access,
on this device or another, can lead your reaction to act with the access of the person signed
in here. When the writer's access should limit the work, do it in the tool that writes the
row, with that tool's `ctx`. `ctx.caller.kind` is `"reaction"` and `ctx.callerUserId`
identifies the signed-in person. A reaction can't use their
[Acts for you](../System/Delegates.md) grant. You can call a tool you provide with
`ctx.callConsumedTool` under the usual contract checks.

**Best-effort delivery.** A reaction watches its own group on each device running the package,
including the web app while open. Installing it doesn't replay existing rows.

- Peers keeps changes in memory. It loses changes still waiting when it quits, crashes,
  turns off the package or replaces the running version. Local changes made while Peers
  isn't running aren't replayed.
- If a reaction becomes **stopped**, for example because an optional provider goes away,
  it loses any changes still waiting. These don't count toward `missed`.
- When more than 1,000 changes wait for one reaction, Peers drops the oldest. The next batch's
  `missed` counts drops from overflow and [pauses](#reaction-loops) since the last delivery.
  It doesn't count failed batches or changes skipped to prevent loops.
- Each call to `run` has the usual [30-second deadline](#ctx-signal). The whole batch,
  including previous rows, must fit the usual call size limit. Keep large content in
  [files](#file-fields). If delivery fails, including when `run` throws or times out, Peers
  logs the failure and moves on to later changes without sending that batch again. A timed-out
  handler can still be running when the next batch starts. Check `ctx.signal?.aborted` between
  steps and return promptly. Late writes to your own tables can set the reaction off again.
- If your package fails to start for a delivery (an `onStart` hook throws, say), its
  reactions wait a second before starting it again, and twice as long after each failed start
  in a row, up to five minutes. The same wait applies if another package fails to start for
  a call or subscription your handler makes. During the wait, those deliveries, calls and new
  subscriptions fail instead of starting the package again. Any successful start ends the
  wait.

When gaps matter, pair the reaction with a short [job](#jobs) that checks for unfinished
work at startup, catches up and returns. Make it safe to process the same work twice.
Jobs don't run in the web app.

**Seeing your reactions.** The About tab shows each reaction's status on this device and,
when available, its description and what it watches. A reaction normally waits or delivers.
Three failed deliveries in a row mark it as failing. It keeps trying new changes, and a
success clears the count. While stopped or paused, it shows that status instead.
The Packages list can show **Reaction failing**, **Reaction stopped** or **Reaction looping**.
Open the package for a failing reaction's last error, a stopped reason or the pause time.
`peers packages get <packageId>` prints names and status under **Reactions**. To see even a
single failure, use `--json` and look for `lastError` in
[`runtime.reactions`](../System/Packages.md#requested-and-observed-state).

**Limits.** Declare at most 16 reactions with distinct names per package. Start each name with
a lowercase letter and use only lowercase letters, digits and dashes, up to 40 characters.
Give each a nonempty description of up to 300 characters. Each filter can have up to 4,000
characters as JSON and nest up to 32 levels. Leave NUL characters out of filter text. Use
finite numbers, with whole numbers in JavaScript's safe integer range and nonzero fractions
at least `1e-50` in magnitude. A `$matchWords` pattern can have up to 999 words, including
empty ones between spaces. If supplied, `changed` lists 1 to 32 distinct fields.

**Peers version.** Peers 0.35.7 and earlier refuse packages that declare reactions. Update
your devices first.

#### Changes a reaction makes itself {#reaction-loops}

A reaction that changes the rows it watches can set itself off. Peers limits these loops.

- By default, Peers skips a reaction's own changes, including writes through other calls
  on this device during delivery. Await those calls in `run`. Work that runs later or on
  another device can set it off again. In the web app, another local write to the same
  table at the same moment can also be skipped. Set `reentrant: true` to allow self-triggering.
- Even with `reentrant: true`, a chain can set off at most eight reactions on this device.
  Peers skips further matches in that chain. The About tab counts skipped changes.
- More than 20 matches for one row in 10 seconds pause the whole reaction for a minute.
  This can happen even with ordinary edits. The triggering change, all changes still waiting
  and matches during the pause count toward `missed`. The reaction shows as **looping** and
  resumes automatically. Each successive pause doubles, up to an hour. Once the reaction runs
  for an hour without pausing, the next pause lasts one minute again.

Narrow the filters to the fields your reaction reads. For example, a reaction that sets `slug`
from `title` can use `on: ["update"]` with `changed: ["title"]`. This skips edits to `slug`
alone when Peers has the previous row. To act only on confirmed title changes, check
`change.changedFields?.includes("title")` for each change in `run`.

#### Remote changes {#reaction-remote-changes}

Leave `source` at `"local"` for actions like sending an email. With `"remote"`, each **other**
device watching the table can send a copy when it syncs the row. With `"any"`, the writing
device can send one too. A reaction on another device can answer your own writes.

Changes made elsewhere while this device was off can arrive when it next syncs. Several
edits to one row can arrive as one change. On first sync, a group's existing rows can all
arrive as remote inserts, even if they were created years ago.

At startup, Peers waits up to 10 seconds before syncing a group when a version of one of its
packages that this device has loaded before declares reactions. Sync can start first if the
package takes longer to load, the first time this device runs a version with reactions, or when
you join a group while Peers is running. The reaction misses changes that arrive before it
starts watching.

### Jobs: work that runs as long as the package does {#jobs}

A job is work the package keeps doing in the background, such as keeping a folder in step with
its rows, or holding a connection open. For acting on changes to rows, use a
[reaction](#reactions) instead: it doesn't need the worker running while it waits, and Peers
starts the worker when a change matches. Declare a job with `defineJob` and list it in
`pkg.jobs`:

```ts
import { defineJob, definePackage } from "@peers-app/peers-sdk/define";

const sync = defineJob({
  name: "sync",
  description: "Keeps each attached folder in step with its rows.",
  run: async (ctx) => {
    while (!ctx.signal?.aborted) {
      await syncOnce(ctx);
      await nextChange(ctx); // resolves on a change, or when ctx.signal aborts
    }
  },
});

export default definePackage((pkg) => {
  // …
  pkg.jobs = [sync];
});
```

For work in rounds, such as checking a feed every minute, wait between rounds with
[`ctx.sleep`](#ctx-signal). It returns `false` as soon as Peers asks the job to stop, so the loop
ends then instead of waiting out the minute:

```ts
const poll = defineJob({
  name: "poll",
  description: "Checks the feed for new posts every minute.",
  run: async (ctx) => {
    do {
      await checkFeed(ctx);
    } while (await ctx.sleep(60_000));
  },
});
```

A stop can also come while a round is running, and `ctx.sleep` can't cut the round short. If a
round can take more than a moment, check `ctx.signal` between its steps, as in
[Stopping on time](#ctx-signal), so it returns within the grace too.

- **Where and when it runs.** On every desktop and headless device where the package is
  installed and turned on, once in each group it's in, Personal included. Peers starts it a few
  seconds after Peers itself starts, not during startup, and when the package is turned on or a
  new version starts. Jobs don't run in the web app. A package with jobs still works there; its
  jobs just don't run. To keep work on one device, check `ctx.deviceId` in `run` and return
  where it doesn't match.
- **Who it runs as.** `run` gets a `ctx` of its own, live for as long as `run` runs, with no
  deadline. Its calls to other contracts run as the person signed in on the device, with their
  role in the group at the time of each call. A Reader's device runs the job with a Reader's
  access. A role change applies from the job's next call. `ctx.callerUserId` identifies the
  person signed in when `run` began. While they're signed out, even if someone else signs in,
  Peers refuses calls from `run` to other contracts. A job can't use the person's
  [Acts for you](../System/Delegates.md) grant or ask for one. Work a tool hands to a job, such
  as a queue the job drains, runs with the job's access, not the access of whoever called the
  tool. When the caller's access should limit the work, do it in the tool, with the tool's `ctx`.
- **Subscriptions.** A [subscription](./contracts#isolated-contract-packages-electron) keeps
  the role the job had when it subscribed. If the job subscribed as a Reader and the person
  later becomes a Writer, another package's Writer tool can still refuse a call from the
  callback. To use the current role, have the callback wake `run`, as `nextChange` does
  above, and make the call from `run`.
- **Stopping.** `ctx.signal` aborts when the worker is about to stop: Peers quitting, a new
  version, or the package turned off or removed. Return within the 3-second grace
  ([Stopping on time](#ctx-signal)). If an update fails, the job starts again in the version
  that stays.
- **Ending and failing.** A job that returns is done until the package next starts. One that
  throws, or whose worker crashes, starts again after a second, then after waits that double up
  to five minutes. A run of ten minutes or more before failing starts the waits over. Peers logs
  each failure as an error naming the package and the job.
- **Seeing your jobs.** The package's page in Packages lists its jobs on its About tab, each with
  its description and where it stands on this device: running, done, failing (with its last
  error and the next try) or stopped. A failing job also marks the package **Job failing** in
  the Packages list, and shows its error below the page's header. `peers packages get
  <packageId>` prints the same under **Jobs**; add `--device <deviceId>` for another of your
  devices, and `--json` for `runtime.jobs`.
- **Limits.** At most four jobs per package. A name is lowercase letters, digits and dashes,
  starting with a letter, up to 40 characters. A description is a sentence, up to 300
  characters.
- **Peers version.** Peers 0.35.4 and earlier refuse a package that declares jobs, so it doesn't
  load there. Update your devices first.

Which to use:

- A [**reaction**](#reactions) to act on rows as they change, such as filing new tasks that
  mention an invoice.
- A **job** for work that should keep going while Peers runs, such as syncing or holding a
  connection open.
- [System Scheduler](../System/Scheduler.md) for work at a time, such as a timer or a daily
  refresh. A wake-up booked by a call the person made can use their Acts for you grant; a job
  or reaction can't.
- **`onStart`** to set up state when the worker starts, not for work that calls other
  contracts.

## Every call goes through the package

A package is the server for its contracts, and its consumers (UIs and other packages) are its
clients. Every consumer call reaches the package's code in its worker, under the caller's
authority, and everything sent back passes through it, except the calls the package's code
wouldn't change, which Peers answers the same way without the worker
([below](#calls-peers-serves-without-the-worker)):

- **Tables:** `get`, `list`, `count`, `findOne`, `save`, and `delete` run the table's class
  ([Overriding table methods](#overriding-table-methods)). Each change on its way to a
  subscriber passes through the class's `dataChanged`, with that subscriber's context.
- **Observables:** reads and writes go to the observable's source (or, for an IR declaration,
  the package variable it names). Values on their way to subscribers pass through unchanged.
- **Events:** emitted by the package's code; each payload on its way to a subscriber passes
  through the package unchanged.
- **Subscriptions:** subscribing and unsubscribing go to the package too. The package accepts
  every subscription; there's no hook to refuse one yet. A subscription carries on across the
  package's restarts and updates, and unsubscribing never starts the worker.
- **Tools:** run their handlers, as always.

If the package's worker can't start, the contract calls that need it fail, as a request to a
stopped server would; the reads Peers serves without the worker keep working
([below](#calls-peers-serves-without-the-worker)). The package's own calls to its tables and
variables go straight to Peers, and so does sync: a change that arrives from another device
already went through the package on the device that made it.

Build with `peers-package build`; it generates the required guest API 3 manifest.
Rebuild older packages with `peers-package` before installing or updating them.
If Peers says the package needs a newer version of Peers, update Peers to use it.

### Calls Peers serves without the worker

Starting a worker to answer a read costs time and memory, so Peers skips it when the package's
code wouldn't change the answer. `peers-package build` records, for each table in the manifest,
whether its reads and its writes need the worker (`viaWorker: { reads, writes }`):

- **Reads** (`get`, `list`, `count`, `findOne`, and changes on their way to `dataChanged`
  subscribers) need it when the table's class overrides one of them.
- **Writes** (`save` and `delete`) need it when the class overrides one of them, or when the
  schema does something the manifest can't describe exactly: a default Peers doesn't make
  (below), coercion (`z.coerce`), a transform, a refinement, a check Peers doesn't run (below),
  your own error messages (`required_error`, `invalid_type_error`, `message`, `errorMap`), a
  native enum, a nested object, or anything else the build doesn't recognize. A plain schema
  (strings, numbers, booleans, dates, ids, string enums, arrays of those, and `.optional()`)
  doesn't, and neither do its length and range checks and defaults, written as below.
- **Both** need it when the build can't see everything the class does. Examples include a
  constructor, a class field, a computed member name, a static member or block, a private
  (`#`) member, and decorators such as
  `@tableMethod`, whose compiled code runs when each table instance is made. A method you add
  with `@tableMethod` always runs in the worker, and so does a method a class re-levels or hides
  with it.

**Length and range checks Peers runs.** A string's `.min()`, `.max()` and `.nonempty()`; a
number's `.int()`, `.min()` or `.gte()`, `.max()` or `.lte()`, `.gt()`, `.lt()`, `.positive()`,
`.negative()`, `.nonnegative()` and `.nonpositive()`; and an array's `.min()`, `.max()` and
`.nonempty()`. Peers refuses a save that breaks one with the same error your schema would give,
word for word, so write them the way Peers runs them: `.int()` first, then at most one lower
bound, then at most one upper bound, each without a message of your own:

```ts
name: z.string().trim().min(1).max(40),  // .trim() changes the value: the worker
title: z.string().min(1).max(40),        // Peers
count: z.number().int().nonnegative().max(99), // Peers
tags: z.array(z.string().max(30)).max(10).optional(), // Peers
note: z.string().max(200, "Keep it short").optional(), // your own message: the worker
```

`.length()`, other checks such as `.regex()`, `.email()` or `.multipleOf()`, and, on a string or
number, a second check of the same kind (`.min(1).min(2)`) or another order (`.max(9).min(1)`)
keep writes in the worker. An array keeps only its last `.min()` and its last `.max()`, so their
order doesn't matter there.

**Defaults Peers fills.** A fixed value, `.default(false)`, `.default("")` or `.default([])`, and
two that make a value for each row: `.default(Date.now)` on a number field, the time in
milliseconds, and `.default(newid)` on an id or string field, a new peer id. Pass the function
itself. A function of your own that calls it keeps writes in the worker, and its result
(`.default(Date.now())`, `.default(newid())`) is one fixed value, not one for each row:

```ts
import { newid, z, zodPeerId } from "@peers-app/peers-sdk/define";

itemId: zodPeerId.default(newid),              // Peers
itemId: zodPeerId.default(() => newid()),       // your own function: the worker
createdAt: z.number().default(Date.now),       // Peers
done: z.boolean().default(false),              // Peers
note: z.string().max(200).default(""),         // Peers, checked too
dueAt: z.date().default(() => new Date()),      // your own function: the worker
```

The default goes on the outside, over a value that can't be empty: `.optional().default(...)` and
`.default(...).optional()` keep writes in the worker, and so does any default on a signed table.

Put overrides in the table class so the build can see them. If `pkg.onStart` or a tool assigns
a method later, that method runs only on calls through the worker. Use `viaWorker` for the
affected reads or writes, as shown below.

What the class doesn't change, Peers serves itself, after the same access checks, with the table
as the package version active in that group declares it, and with the same answers and errors,
word for word: rows leave out the empty fields the schema lets them leave out, nested ones
included (the build records which), a list too large to send fails with the same "page it"
error, a save keeps only declared fields, and changes reach subscribers in order. Peers also
reads and watches observables declared over package variables. For a writable observable,
Peers can serve writes with a plain string, number, boolean, SDK id, `z.any()` or `z.unknown()`
schema, or with a `valueType` and no schema. An object or array schema, or one with extra
checks, keeps writes in the worker. While the worker is starting or running, a consumer's write
goes through it, after any write the package's code has queued. In-memory observables and tools
always run in the package. Peers delivers events to subscribers itself when they're bound with
[`autoEmit`](#auto-emit) or the package has no `onStart` ([Events](#events)). The worker still
starts for anything else, and the
package's own calls work as before.

Two things differ from a call through the worker. A read Peers serves works even when the worker
can't start. And a read of an observable doesn't wait for a value the package's running worker
set but hasn't saved yet: it answers with what's stored, and a consumer watching the observable
gets the new value when it's saved.

The package's code then doesn't see those calls. That's what you want for a table the package
only stores, but not when the call itself should start something: a hook in
[`pkg.onStart`](#background-work) runs when the worker starts, and a screen's read no longer
starts it. To keep a table's or an observable's calls in the worker anyway, say so in its
declaration:

```ts
export const Feeds = defineTable({
  name: "Feeds",
  // …
  viaWorker: { reads: true }, // reads, and changes to subscribers, go through the worker
});

defineObservable({
  name: "location",
  // …
  source: locationVar,
  viaWorker: { writes: true }, // consumers' writes go through the worker
});
```

`viaWorker` takes `reads` and `writes`, each `true` or `false`; it can only add the worker. Use it
for a special need, such as a data migration that should run before anyone reads the table, and
take it out in a later version when that's done. A method the class overrides runs whatever it
says. An observable takes it only over a package variable (an in-memory observable is always in
the worker). For a contract declared with `declareContract`, pass it with the source:
`implementContract(Decl, { observables: { location: { source: locationVar, viaWorker: { reads: true } } } })`.

A package built before this records nothing, and every call goes through its worker, as before.
An older Peers refuses a manifest with `viaWorker`, so update Peers on your devices before you
install a package rebuilt with an SDK that records it. A Peers from before length and range
checks and defaults sends a table whose saves rely on them through the worker, reads and writes
alike: nothing is saved unchecked or unfilled, it's only slower there.

### Totals over a growing table {#running-totals}

Tables count rows (`count(filter)`) but don't sum them. A screen that shows a total over a table
that only grows, such as a points balance over a ledger, would read every row on each open, and
keeping the total in your worker (in `onStart` or a tool) starts the worker for every screen that
shows it. Store partial sums instead, which screens read like any table, without the worker:

- **A checkpoints table.** Each row sums the rows dated before a fixed day, per whatever the total
  is kept for (a member, an account). Pick the day from the date alone, such as the Monday one to
  two weeks back, so every device picks the same one, and a reader adds at most two weeks of rows.
- **An id from its day,** with ``idFromKey(`checkpoint:${day}`)``, and sums from the rows alone, so
  two devices that make it at once save the same row rather than two.
- **The count it summed.** A reader uses the newest checkpoint whose count still matches
  `count({ dateKey: { $lt: day } })`, plus the rows since. A row dated before it that arrives late
  by sync changes the count, so readers pass over that checkpoint until it's made again. A count
  can't see one old row removed and another added, so build one now and then from every row.
- **Made by a tool,** which a screen calls after drawing when it finds this week's checkpoint
  missing. That starts the worker about once a week, not on every open.

Family Hub keeps its points balances this way, in its `PointCheckpoints` table.

## Using the contract from a UI

A package's screens and widgets are clients of the Runtime, like the admin UI: they call the
package's contract through the host, not the package's code. Give the UI a client for the
contract in one place:

```ts
// ui/news.ts
import { hostContract } from "@peers-app/peers-sdk";
import { contractId, contractVersion } from "../consts";
import type { News } from "../package"; // types only: no handler code in the UI bundle

export const news = hostContract<typeof News>(contractId, contractVersion);
```

Then use it anywhere in the UI:

```tsx
import { useRows, useTool } from "@peers-app/peers-ui";

function Feeds() {
  const { rows: feeds } = useRows(news.tables.Feeds, {}, { pageSize: 50 });
  const refresh = useTool(news.tools.refresh);
  return (
    <>
      <button disabled={refresh.pending} onClick={() => refresh.run()}>Refresh</button>
      {refresh.error && <div>Couldn't refresh.</div>}
      {feeds.map((feed) => <div key={feed.feedId}>{feed.title}</div>)}
    </>
  );
}
```

- **Typed from the contract.** `tools`, `tables`, `events`, and `observables` are all typed by
  `import type`, which brings none of the package's code into the UI bundle. At runtime the
  client needs only the id and version, which must match the contract's (a mismatch doesn't
  compile). `hostContract(contractRef<typeof News>(contractId, contractVersion))` is the same
  client, from a reference.
- **`useTool(call, { onSuccess, onError })`** from `@peers-app/peers-ui` runs a tool and tracks
  it: `run(input)` resolves to the result, or `undefined` when it fails (it never throws);
  `pending`, `result`, and `error` describe the latest run; `reset()` clears state without
  cancelling calls or their callbacks. Callbacks run for each completion, including older
  overlapping runs. Callback failures are logged and do not change the tool's outcome; async
  callbacks are not awaited. It takes table writes too (`useTool(news.tables.Feeds.save)`)
  or any async function. `run` keeps one identity
  across renders and calls the latest function; nothing updates after unmount.
- **Tables** have the package's table methods and `dataChanged.subscribe(handler, options)`,
  whose options can [filter the changes](#filtered-subscriptions). Each call
  goes through the package's table, so `save` takes the schema's input and the package's
  defaults, transforms, and overrides apply, and each change reaches the UI through the
  table's `dataChanged`. **Events** have `subscribe(handler)`. **Observables** are
  live local copies: read one with `useObservable(weather.observables.location)` and write it
  by calling it with a value when declared writable. Read-only declarations expose a
  `ReadonlyObservable`; only writable observables have a callable typed `useObservable` setter.
  A write the provider refuses is logged, and the copy reads the
  provider's value again. Writes made while disconnected wait for a connection (up to the
  client's timeout); writes to different observables have independent queues. A write still
  waiting for its reply when the connection is replaced is logged as failed, along with writes
  queued on that connection. Writes made while disconnected or after reconnecting can use the
  new connection, and the copy shows its value. A slow reread
  cannot replace a newer provider push.
- **`useRows(table, filter, options)`** from `@peers-app/peers-ui` keeps rows current. It reads
  on mount, and again when the table changes, after a reconnect, or when the filter or options
  change. It also reads once a remote subscription becomes live, covering changes missed
  during setup. Changes that arrive during a read cause one more read, not one per change.
- **Connection.** Calls wait for the host connection (10 seconds by default). A tool or table
  call still waiting for its reply when the connection is lost or replaced fails. The provider
  may still have run it. Subscriptions and observables wait as long as it takes for a connection
  and re-attach on reconnect. If the provider is still loading, they retry after one second,
  then two, then four, up to every two minutes.
  For table changes and events, `subscribe(handler, { onReconnect })` calls `onReconnect` once
  a retry or reconnect succeeds. Read again there to pick up changes missed during the gap.
  The subscription's `ready` promise reports whether the initial attachment succeeded.
  Unsubscribing stops retries and resolves a still-pending `ready` to `false`.
  The client keeps each observable current until disposal. It retries a failed initial read
  and refreshes the value automatically.
  Calls go to the active group unless the client names another
  ([Screens that show any group](#screens-that-show-any-group)); switching the active group
  reloads the window.
- **One client per contract.** `hostContract` without options returns the same client for
  the same contract id and version, even from a new reference. It isn't a hook, so it works in
  event handlers and plain functions too.
- **One provider.** `hostContract(VoiceSkill, { providerPackageId })` reaches that provider
  rather than the group's default, to show a widget for every installed skill, say. This applies
  to tools, tables, observables, and events. Handler references can't select a table's provider
  yet.
- **Initial observable values.** A local copy starts empty. Await
  `client.observables.widget.loadingPromise` before relying on its first value. It resolves
  after the initial read attempt (a failed read is logged), or when the client is disposed.
- **Disposal.** Shared clients live for the window's lifetime. A client created with options is
  independent; call `dispose()` when its owner ends. Disposal cancels connection waits, ends
  subscriptions, and refuses new calls and observable writes; cached observable reads remain.
- The renderer provides `@peers-app/peers-ui`, like `@peers-app/peers-sdk`; list it as a peer
  dependency and a webpack external.
- **Access.** A UI's calls act as its package, at the signed-in user's role, and reach the
  contracts the package provides and consumes ([Isolated screens](./isolated-screens)).
- **Files.** `hostContract(SystemFiles)` saves a file from a screen, and `useFileUrl(fileId)`
  from `@peers-app/peers-ui` gives a URL to show it, such as an `<img src>`
  ([System Files](../System/Files.md#from-a-screen)).

### Getting only the changes you show {#filtered-subscriptions}

A table subscription gets every change to the table unless you filter it. Put the filter in the
subscription's options, and Peers checks each change before sending it. A change your screen
doesn't show never reaches it. If you subscribe from a worker, a change you filter out never
reaches your worker or runs your handler.

Without a filter, this task detail gets every change in the group:

```ts
Tasks.dataChanged.subscribe((change) => {
  if (change.dataObject.taskId === taskId || change.dataObject.parentTaskId === taskId) reload();
});
```

With a filter, it gets only the changes to the task and its subtasks:

```ts
Tasks.dataChanged.subscribe(reload, {
  where: { $or: [{ taskId }, { parentTaskId: taskId }] },
  leaving: true,
  onReconnect: reload,
});
TaskComments.dataChanged.subscribe(reload, { where: { taskId }, onReconnect: reload });
```

The filter's keys, all optional, work as they do on a [reaction](#reactions). A change must
match every key you set.

- **`on`**: a list of one or more of `"insert"`, `"update"` and `"delete"`, such as
  `on: ["update", "delete"]`. Leave it out for all three.
- **`source`**: `"local"` for changes made on this device, `"remote"` for changes synced from
  another, or `"any"`, the default.
- **`where`**: a filter on the row after the change, or on the deleted row. It uses the same
  operators as a reaction's `where`, and the same limit: up to 4,000 characters as JSON (about
  140 ids in an `$in`).
- **`whereBefore`**: for updates, a filter on the row before the change.
- **`changed`**: for updates, field names. At least one of them must change.
- **`leaving`**: with `where`, also get updates that take a row out of it. The row before the
  change matched `where`, and the row after it doesn't. Use it to drop a row your screen shows.
- **`withPrevious`**: hand each update the row before it, as `previous`.

A filtered subscription also differs in what it gets:

- An update comes with `changedFields`, the names of the top-level fields whose values changed,
  when Peers has the row before it. Some updates come without it (some tables never send it, as
  below), so check for it: `change.changedFields?.includes("status")`.
- A save that changed nothing isn't sent.
- A delete is sent only if it removed a row on this device. Deleting the same row twice sends
  just one event.

On a synced package table, the same delete rule applies without a filter. The event carries
the row as it was stored on this device. On a local-only table, an unfiltered subscription can
also get a delete for a row that's already gone.

**Where you subscribe:**

- From a screen: a contract table's `dataChanged.subscribe(handler, options)`. `onReconnect`
  goes in the same options as the filter.
- From a worker, on your own table: `Requests(ctx).subscribe(handler, filter)`
  ([Watching your own tables](#watching-your-own-tables)).
- From a worker, on a consumed table:
  `ctx.subscribeConsumedTableEvent(contractId, version, "Tasks", "dataChanged", handler, filter)`.

Each filter is its own subscription. Two parts of a screen can follow the same table with
different filters.

**What Peers refuses.** A filter Peers can't check makes `subscribe` throw on a screen. In a
worker, the promise `subscribe` returns rejects. Examples are an operator Peers doesn't match in
memory such as `$expr`, `on` given as a string instead of a list, or `leaving` without `where`.
The message says what's wrong. In a worker, a filter with a key Peers doesn't know is refused
too. A screen's options take the filter's keys and `onReconnect`, and ignore any other key, as
they always have, so check the spelling of the keys you pass.

Some tables can't give a subscriber the row before a change. They refuse `whereBefore`,
`changed`, `leaving` and `withPrevious`, and their updates come without `changedFields`:

- a package table whose reads go through its provider's worker: its class overrides
  `dataChanged` or another read, it's declared with `viaWorker: { reads: true }`, or its package
  was built before Peers recorded this
  ([Calls Peers serves without the worker](#calls-peers-serves-without-the-worker)). On such a
  table, the provider's worker still handles each change that `on` and `source` let through,
  and `where` is checked on the change as the worker shaped it.
- Peers' own tables, such as the tables on its system contracts. On these, you can also get a
  save that changed nothing or a delete synced for a row this device never had if the change
  matches your filter. For a delete synced from another device, rely only on the row's id.

Only the provider knows which kind of table it has, so on a screen these refusals don't throw:
the refusal is logged, and the subscription's `ready` resolves to `false`.

**Older Peers.** A Peers version from before filters ignores them and sends every change. If
your package runs on such versions, keep the check in your handler too.

### Screens that show any group

A screen follows the user's active group. A screen can instead show any of the user's groups
and let them switch inside it, as Threads does, without changing the active group, which reloads
the app. Such a screen keeps one client per group:

```ts
// ui/client.ts
import { hostContract } from "@peers-app/peers-sdk";
import { contractId, contractVersion, packageId } from "../consts";
import type { News } from "../package";

const clients = new Map<string, ReturnType<typeof clientIn>>();
const clientIn = (groupId: string) =>
  hostContract<typeof News>(contractId, contractVersion, {
    dataContextId: async () => groupId,
    providerPackageId: packageId,
  });

/** News in one of the user's groups; Personal's id is the user's id. */
export function newsIn(groupId: string) {
  let client = clients.get(groupId);
  if (!client) clients.set(groupId, (client = clientIn(groupId)));
  return client;
}
```

- **Each group's own provider answers**, and checks the user's role in that group. Your
  package must be installed and running there; otherwise calls fail as having no provider.
- **`providerPackageId`** keeps the calls on your package where another package also provides
  the contract.
- **Clients with options aren't shared.** Keep one per group, and `dispose()` it when the
  user leaves the group.
- **Files** in that group: `hostContract(SystemFiles, { dataContextId })`, or
  `useFileUrl(fileId, { dataContextId })` to show one. Peers 0.35.22 and older ignore the second
  argument, and read the active group's files only.
- **Notifications.** Declare `opensAnyGroup: true` on the screen's route
  ([Authoring routes](./routes-and-ui#authoring-routes)):
  - Opening a notification from any of the user's groups, the active one included, then goes to
    its link in place, with `groupId=<the notification's group>` added, instead of switching
    the active group. That needs your package installed in the active group too; otherwise
    Peers switches groups first, as before.
  - Read `groupId` from the path (`mainContentPath`) and show that group.
  - A link without `groupId` means the active group: after such a switch, and in Peers versions
    that don't know the field.
- **Mentions.** With `opensAnyGroup: true`, a mention of one of your records in another group
  opens in place too, with its `groupId` ([Mentions](./mentions#opening-a-record)).
- **The user's groups.** A screen can read their names and looks with `useGroups()`.
  See [Groups, colors and icons](#groups-colors-and-icons) for the older-host fallback.

### Opening a link

A UI opens a link with `openLink` from `@peers-app/peers-ui`, the same way Peers opens a link the
user clicks:

- **A web or mail link** (`http:`, `https:`, `mailto:`) opens in the browser or the mail app.
- **Another app's link** (`obsidian://…`, `vscode://…`, `zoommtg://…`) opens after the user
  confirms. Ticking **Always open obsidian: links on this device** skips the question for future
  Obsidian links. **Settings › Advanced › Ask again** restores the question.
- **A `peers://` link** opens inside Peers: a record's link (`peers://note/<id>`) opens the
  record, as clicking its [mention](./mentions#opening-a-record) does.

Script, data and file links (`javascript:`, `data:`, `file:`) and a few others that aren't safe to
hand to the operating system are refused, and Peers shows the user why.

```tsx
import { openLink } from "@peers-app/peers-ui";

<button onClick={() => openLink(pullRequest.url)}>Open in GitHub</button>;
<button onClick={() => openLink(vaultLink)}>Open in Obsidian</button>;
```

Links in `MarkdownEditor` and `MarkdownWithMentions`, and plain `<a href>` links in an
[isolated screen](./isolated-screens#navigation-links-and-the-keyboard), open this way too. A page
can't open another app by itself: in the desktop app, navigating to a mail link or another app's
link (setting `location.href`, or a link whose click your own handler stops) does nothing. Call
`openLink`.

### Testing a UI

`mockHostContract` from `@peers-app/peers-sdk/testing` stands in for the host. The UI's own
client connects to it, with no signed-in user and no provider running:

```ts
import { mockHostContract } from "@peers-app/peers-sdk/testing";
import { News } from "../package"; // a test can import the contract itself

const host = mockHostContract(News, {
  tables: { Feeds: [{ feedId: newid(), title: "NPR", url: "https://feeds.npr.org/1001/rss.xml" }] },
  tools: { refresh: async () => ({ errors: [] }) },
});
// Render the screen; it reads and writes through `news` as usual.
await host.tables.Feeds.save(nextFeed); // the screen sees the change
host.tables.Feeds.rows; // what the screen saved
host.dispose();
```

- **Tables** hold rows in memory, and a UI's calls go through the table's class with a test
  context, as on the host: a save runs the class's overrides and the schema, defaults
  included, and observed changes reach subscribers through the class's `dataChanged`.
  Delivery hooks stop when the last subscriber leaves or the mock host is disposed. The test
  context's `callOwnedTable` reaches the mock's rows and its other calls fail.

  Give the mock complete rows to start with. Direct saves through `host.tables` take plain
  objects and check the manifest's field types. They skip the class and package schema, though
  changes still pass through the class. TypeScript expects a complete row here. At runtime a
  direct save fills a `.default(newid)` id or `.default(Date.now)` time if the field is omitted
  or `undefined`. A direct save refuses `null` for these fields. Use the UI's client to test
  how your schema handles empty fields and defaults.

  Filters take [the same operators](#tables) and match the rows a stored table would, in an
  [`any` field](#schemas-in-the-manifest) too. Paging and `sortBy` work; other query options,
  including `skipPast` and text search, fail explicitly. A method your class hides with
  `@tableMethod({ private: true })` refuses UI calls, as the host does, and hiding `list` stops
  `dataChanged`. Method levels aren't checked, and methods you add aren't served yet: test those
  through the table's class directly.
- **Filtered `dataChanged` subscriptions** support [all filter keys](#filtered-subscriptions) on
  [tables Peers reads directly](#calls-peers-serves-without-the-worker). Updates include
  `changedFields`. Set `withPrevious: true` to get the previous row too. Saving the same row
  again sends no update. A table from `declareContract` has no class, so the mock serves it this
  way. In Peers, a provider whose table goes through its worker still refuses the four keys
  below.

  When reads go through the worker, `where` tests the row your class returns from `dataChanged`.
  Updates omit `changedFields`. If you use `whereBefore`, `changed`, `leaving` or `withPrevious`,
  the subscription's `ready` resolves to `false` and the mock logs why. As in Peers, `on`,
  `source` and skipping an unchanged save go by the stored change, before your class sees it, so
  a class that changes `op` or `source` doesn't change which subscribers get the change.
- **Tools** answer with the fakes you pass, given the input as the tool's schema parses it. A
  tool without a fake fails when called, and a private tool refuses UI calls, as the host does.
  Access levels aren't checked.
- **Observables** start with the values you pass; others start as the host serves them, a
  stored observable's default or the value an in-memory one's source holds. Set
  `host.observables.x(value)` to push one, and read it to see what the UI wrote. Read-only ones
  refuse UI writes, as the host does. Every UI write must fit the manifest's value type first,
  including IR declarations; schema defaults and coercion cannot bypass that check. Schema
  declarations then parse the write, and the observable keeps the parsed value, as the
  package does. `host.events.x.emit(payload)` reaches subscribers.
- **A [declared contract](#declaring-a-contract-other-packages-implement)** works too:
  `mockHostContract(VoiceSkill, { tools, observables })`. The fakes stand in for its handlers,
  and its observables start empty unless you give them values. The mock is a single provider:
  a client made with `providerPackageId` reaches it whatever the id.
- **`onCall(call)`** runs before each answer: return a promise to delay it, or throw to fail it
  (an offline read, a refused save). It cannot replace the answer.
- Values are copied using the isolated boundary's supported value types, including Dates and
  `Uint8Array`s. The helper also works in Jest's jsdom environment, without `structuredClone`.
  One mock host runs at a time; dispose it after unmounting what you rendered. Disposing it
  rejects calls still waiting for an answer.

News's `src/ui/ui-test-kit.mjs` renders its screen and widget this way under `node --test`,
bundling them with esbuild so React and the SDK stay single copies.

## Building

```json
"scripts": {
  "generate-manifest": "peers-package manifest",
  "build:package": "peers-package build",
  "dev:package": "peers-package build --watch"
}
```

- `peers-package manifest` loads `src/package.ts` in Node and writes `dist/manifest.json`. It
  fails if the manifest doesn't validate, or if it changes a contract version a stable release
  froze (`frozen-contracts.json`).
- `peers-package build` also bundles the same `src/package.ts` for the sandbox, with a generated
  entry that registers every tool's handler, and writes `dist/package.bundle.js`, the artifact
  the Runtime installs. Its summary prints the SDK version used for the build.
- `peers-package contract add <source>` generates a declaration of a contract the package
  implements or calls ([above](#getting-a-declaration-you-dont-have)).
- `peers-package contract freeze` records the contract versions a release provides as frozen,
  before you release it as stable; `--check` only checks
  ([Package lifecycle](./package-lifecycle#freeze-your-contracts-before-a-stable-release)).
- A failed provider build preserves the last successful manifest and artifact. Watch mode
  rebuilds both outputs, reloads the declaration's CommonJS dependencies, and updates its
  bundler settings when `executionMode` changes.

Pin `@peers-app/peers-sdk` in `package.json` to the Peers version your devices run (an exact
version, without `^` or `~`). Import and reload warn when the folder's installed SDK is newer
than Peers; the warning does not fail the operation. Update Peers or pin the SDK and rebuild.

Use `--root`, `--entry`, and `--out-dir` to select the package root, declaration file, and
output directory. Entry and output paths are relative to the package root; the output directory
can also be outside the package.

The command uses the package's own `esbuild` (`npm install --save-dev esbuild`). The bundle uses
one copy of zod for the package and the SDK, defines `process.env.NODE_ENV` the way other
bundlers do, and strips comments. The sandbox rejects some text even inside a string or
comment (`import(`, `<!--`, `-->`, and a direct `eval(`), so the build fails with the place it
found one rather than leaving it to fail at install.

## Testing

`runPackageTool(tool, args, ctx)` runs a tool the way the Runtime does: it parses the input,
then calls the handler. Pass a fake `ctx` that records or answers host calls.
`startPackage(definition, ctx)` starts the package's variables, events, `onStart` hooks, and
in-memory observables with a fake `ctx`, the way the worker start does. To test what ships,
evaluate `dist/package.bundle.js`'s provider source with a fake `registerContractTool`,
`registerHandler`, `onWorkerStart`, and `ctx`, as News's tests do; the bundle throws if one of
the three functions is missing. Each provided contract registers its member handler under
`contractMemberHandlerName(contractId, version)` (from `@peers-app/peers-sdk`). Call it with
`{ member: "table", name: "Feeds", operation: "save", args: [row] }` to make a consumer's
call, which runs through the table's class.

Consumer calls Peers serves without the worker
([above](#calls-peers-serves-without-the-worker)) answer the same as through the class, so tests
of what the class does hold either way. To check which calls stay in the worker, read
`viaWorker` (its `reads` and `writes`) on the tables of `buildPackageManifest(definition)` (from
`@peers-app/peers-sdk`) in a test, as Tasks does: a class change that should keep a table's calls
in the package then fails the test if it doesn't.

## What the sandbox provides

Sandboxed packages run ordinary isomorphic JavaScript. Besides the language itself, the sandbox
provides the web platform basics that carry no authority:

- `URL`, `URLSearchParams`, `TextEncoder`, `TextDecoder`, `atob`, `btoa`, `structuredClone`
- `crypto.getRandomValues`, `crypto.randomUUID`, `crypto.subtle`
- `setTimeout`, `setInterval`, `clearTimeout`, `clearInterval`, `queueMicrotask`
- `AbortController`, `AbortSignal`, `Event`, `EventTarget`, `DOMException`
- `console`, `performance.now`, `Intl`, the float typed arrays
- `self` and `global`, both the package's own global object

Timers return numeric ids. A timer or microtask callback that throws or rejects is logged with
`console.error` instead of stopping the package. Package `console` output is recorded in the
device's logs, as it is for privileged packages: `peers logs -p worker -s "<package name>"`.
What a package logs as an object is recorded as the line's data, which metrics can read; a
package can also declare its own metrics and alerts with `pkg.metrics` and `pkg.alerts`
(see [Telemetry](../System/Telemetry.md#declaring-a-packages-metrics-and-alerts)).
`pkg.alerts` was `pkg.triggers` (and each alert's `alertId` its `triggerId`); a package that still
sets `pkg.triggers` fails to build.

Anything that carries authority stays behind a contract: the network (System HTTP), files,
processes, and other packages. There is no `fetch`, `process`, `require`, or `Buffer`.

WebCrypto keys are opaque frozen handles so Node's native key objects never enter the sandbox.
The standard `crypto.subtle` operations accept these handles. Keep them in memory;
`structuredClone` does not preserve their key identity. Copy extractable keys with
`subtle.exportKey` and `subtle.importKey`.

Code runs in strict mode, and the built-in prototypes are frozen, so a library that patches
`Array.prototype` or similar fails. Everything is bundled at build time; there is no runtime
module loading.

## Related topics

- **[Getting started](./getting-started)** — create, import, and build a package.
- **[Package contracts](./contracts)** — contracts, the Guest API, and isolated packages.
- **[Voice skills](./voice-skills)** — the Voice Skill contract.
- **[Mentions](./mentions)** — making a table's rows mentionable.
- **[System: Tables](../System/Tables)** — filters, local-only tables, and reactivity.
