---
sidebar_position: 10
---

# System Local Folders

System Local Folders (`system.fs`) is the Runtime contract that lets an operator
grant a package access to a directory on this device. The user's folder stays
the storage. The host keeps a local index of content-defined blocks so it can
serve byte ranges without copying the tree into the app data directory. On the
desktop, a package can also open what it keeps there, in the file manager or the
file's own app.
[Mirror](../mirror.md), the folder-sync app, is built on it.

The contract is **local-only**. Another device cannot call it, even on a
verified connection. `assemble` is the host job that pulls blocks from other
devices; the block protocol itself is not a contract.

The desktop app and `peers-headless` provide it by importing
`@peers-app/peers-device/local-folders`. That entry is not on the package root,
so the PWA bundle does not load the filesystem code or the native watcher. The
Packages screen shows "System Local Folders is not available on this host."

## Who can call what

Grants live in the personal database and never sync.

| Caller | What they can do |
| --- | --- |
| Operator (Packages UI, `peers fs`, headless `--folder`) | Create, list, and revoke every grant on this device. Pass `absolutePath` or, on the desktop, omit it and use the folder or file picker. |
| Isolated package | Use and revoke only grants whose `packageId` is that package. Cannot create a grant, and cannot pass `absolutePath`. Its screens get one through [Peers' folder picker](#asking-for-a-folder-from-a-screen). |

An operator grant has no `packageId`. It is for the UI, the CLI, and startup
flags. A package grant is created by the operator with `--package` (or the
package field on `requestGrant`) and is invisible to every other package.
Revocation is checked on every call, so it takes effect immediately, and any
index or assemble job for that grant is cancelled. Revoking does not delete the directory.
`changed`, `jobProgress`, and `jobFinished` follow the same rule: an isolated
subscriber hears only its own grants and jobs. An operator subscriber hears
every grant on the device.

`groupId` is a peer id stored on the grant. It labels which group the folder
belongs to. The contract does not require that group to exist yet.

## Path rules

Every relative path is resolved inside the grant root:

- Paths are NFC-normalized.
- Absolute paths, `..`, and NUL bytes are rejected.
- Parent folders must stay inside the grant and outside `.peers`, even when
  reached through a symlink.
- In a folder grant, `list` and `stat` identify a link with `kind: "symlink"`.
  `index` skips links. After moving a link, `getFileBlocks` returns
  `indexed: false` at both names. `list`, `readRange`, and `open` can follow a
  link to a destination inside the grant and outside `.peers`.
- `move`, `trash`, and `restore` move the link itself and leave its target in
  place. Save the `trashPath` from `trash` to restore a link. `listTrash` omits
  links. On Peers 0.35.12 and earlier, trashing a link moves its target instead.
- The directory `.peers` is reserved, at any depth and in any capitals
  (`.Peers` too, on every platform, since Mac and Windows drives treat it as the
  same folder). `list`, `index`, and `changed` skip it, and the other tools
  refuse a path through it. Trash is stored at `.peers/trash/<YYYY-MM-DD>/`, keeping the original
  relative path; when that path is already taken that day, at
  `.peers/trash/<YYYY-MM-DD>-<n>/`. Earlier versions that `assemble` kept are at
  `.peers/versions/<relPath>/<epoch ms><extension>`. `.peers` and the
  directories in it must be real directories; a symlink there makes `trash`
  and `restore` fail and makes `purgeTrash` remove nothing.
  `assemble` writes `.peers/tmp/<manifest-key>.part` and a sibling state file.

`move`, `trash`, `restore`, `purgeTrash`, `index`, and `assemble` require `mode: "readwrite"`.
`list`, `stat`, `readRange`, `getFileBlocks`, `listTrash`, and `open` accept either mode.

## Grants of picked files

A grant can cover a few files instead of a whole folder: what you'd want when someone picks a
file to send, not a folder to keep. Ask for one with `pick: "files"` (on the desktop, the OS
file picker opens, allowing several files in one folder), or, as the operator, with
`absolutePath` and `files: ["video.mp4", ...]` (plain file names in that folder).

- **It's read-only**, whatever `mode` says, and covers nothing but those files. Every path a
  call names must be one of them; `list` of the root returns only them (recursive or not);
  `stat` of the root works; `changed` names only them.
- **It can be indexed,** so its blocks can be served to other devices: `index` of the root
  indexes just the files, and a path given must be one of them. A read-only folder grant still
  can't be indexed.
- If a symlink replaces a picked file, Peers won't read or share the file through that link.
- **Nothing that writes,** and no `listTrash`: the trash belongs to the folder.
- **Never reused.** Each request makes a new grant, and a folder request never returns one.
  `listGrants` and `requestGrant` report its `files`.
- Picked files from two folders at once are refused. At most 1000 files.

A Peers that predates this ignores `pick` and opens the folder picker, and its grant has no
`files`. Since `mode` doesn't matter to a grant of picked files, a caller that needs to index
can ask for `mode: "readwrite"` and get a folder it can index on an older Peers.

## Tools and events

Contract version 1. Tools do not use an access level of their own; the grant
check is the authorization.

| Tool | Purpose |
| --- | --- |
| `requestGrant({ groupId, mode, packageId?, absolutePath?, pick?, files? })` | Create or reuse a grant. Omit `absolutePath` on the desktop to open the folder picker, or with `pick: "files"` the file picker. `files` (with `absolutePath`) grants only those files ([grants of picked files](#grants-of-picked-files)). Isolated packages cannot call this. |
| `listGrants()` | Active grants visible to the caller. Returns `{ grants }`. |
| `revokeGrant({ grantId })` | Revoke one grant. Returns `{ revoked }`. |
| `list({ grantId, relPath?, recursive? })` | Directory entries (`kind`, `size`, `mtimeMs`, `inode`). Returns `{ entries }`. Skips `.peers`, and anything deleted while it's listing. Fails when the folder itself is missing or, with `recursive`, when a folder in it can't be read. Peers 0.35.12 and earlier also fail, with `ENOENT`, when an entry is deleted while they're listing. |
| `stat({ grantId, relPath })` | One entry. |
| `readRange({ grantId, relPath, offset, length })` | Up to 256 KB, returned as base64. |
| `open({ grantId, relPath?, reveal? })` | On the desktop, open a folder in the file manager or a file in its app, or show it in its folder. Returns `{ opened }`: `folder`, `app` or `revealed`. See [Opening a folder or file](#opening-a-folder-or-file). |
| `index({ grantId, relPath?, relPaths? })` | Start a host index job for one file or directory (the whole grant when empty), or for up to 10,000 in `relPaths`. Returns `{ jobId }`. |
| `getFileBlocks({ grantId, relPath })` | Indexed blocks for one file: `{ indexed, size?, mtimeMs?, blocks: [{ hash, size }] }`. Read mode is enough. `indexed` is false when the path has no row. |
| `assemble({ grantId, relPath, blocks, mtimeMs?, mode?, sources?, expect?, keepVersions? })` | Start a host job that writes those blocks to `relPath`. Returns `{ jobId }`. See [Replacing a file](#replacing-a-file). |
| `getJob({ jobId })` | Job status, including after it finishes. `kind` is `index` or `assemble`. |
| `cancelJob({ jobId })` | Cancel a running index or assemble. An assemble keeps its partial file. |
| `move({ grantId, from, to })` | Rename inside the grant and retarget the local index. |
| `trash({ grantId, relPath })` | Move into `.peers/trash/<date>/` and drop the index row. Returns `{ trashed, trashPath }`. |
| `listTrash({ grantId, limit? })` | Deleted files and kept earlier versions, newest first: `{ entries: [{ trashPath, relPath, kind, at, size, mtimeMs }], truncated }`. `kind` is `deleted` or `version`; `relPath` is the path it had; `at` is about when it was deleted or replaced (epoch ms). At most 2,000 entries. |
| `restore({ grantId, trashPath, to?, expect? })` | Move a trash entry or an earlier version back to `relPath`, or to `to`. The destination must not exist. `expect: { size, mtimeMs }` restores it only if it still has them (else the error `changed`). Returns `{ relPath }`. The restored file isn't indexed until you `index` it: until then `getFileBlocks` returns `indexed: false`. |
| `purgeTrash({ grantId, olderThanDays })` | Delete dated trash directories and kept versions older than that many UTC days, and `.peers/tmp` files (including resumable assemble partials) whose mtime is older than the same cutoff. `0` drops partials last written before today UTC. Returns `{ removed }`. An item that can't be deleted, such as a file locked in Finder, stays and isn't counted: the host logs a warning, deletes the rest, and tries it again on the next purge. |

Events:

| Event | Payload |
| --- | --- |
| `changed` | `{ grantId, changes: [{ relPath, kind }] }`. v1 hosts emit `created`, `modified`, and `deleted`. `renamed` is reserved. An empty `relPath` (`modified`) means anything in the folder may have changed: look it all over. |
| `jobProgress` | `{ jobId, done, total }` |
| `jobFinished` | `{ jobId, status, error? }` |

`changed` is debounced 250 ms and coalesced per path. The native watch
(`@parcel/watcher`) starts when the first `changed` subscriber attaches and
stops when a grant is revoked. There is no replay: subscribe, then change the
file. A subscriber that attaches after a write does not see that write.

When the granted folder itself is moved away, renamed, deleted or unplugged,
every call on the grant fails with `Granted folder is not available` until it's
back; don't take its files for deleted. The watch stops meanwhile. On Peers
newer than 0.33.16, within a few seconds of the folder coming back, or of a
different folder appearing at its path, it's watched again and `changed` reports one change with an empty
`relPath`: changes made while it was away weren't seen one by one, so look the
whole folder over. `stat` with an empty `relPath` gives the folder's own
`inode`, to tell a folder that's back from a different one at the same path.

The same happens when the native watch fails, as it does on macOS and Windows
when too many changes come at once. On Peers newer than 0.35.12, the folder is
watched again within about ten seconds, and `changed` then reports one change
with an empty `relPath`. A folder whose watch keeps failing, such as one on a
network drive that doesn't report changes, is tried again after longer and
longer waits, up to an hour. On Linux, changes lost this way aren't noticed, so
look a folder over now and then even if `changed` is quiet.

## Opening a folder or file

`open` lets a package's screen open a granted folder in Finder, Explorer or the Linux file manager,
or a file in its default app. Omit `relPath` to open the grant root. A grant of picked files lets
the screen open those files and their containing folder.

- **A file opens in its app** when its extension is one of the document, picture, audio and
  video types in `LOCAL_FOLDERS_OPEN_EXTENSIONS` (exported by `@peers-app/peers-sdk`): `pdf`,
  `jpg`, `png`, `heic`, `txt`, `md`, `csv`, `docx`, `xlsx`, `pptx`, `mp3`, `mp4`, `mov` and the
  like, in any capitals. Linux and other Unix platforms except macOS show a file with an execute
  bit set. A Mac picks the app by the extension alone, so the bit doesn't count there (every file
  on an exFAT or FAT drive has it). Instead, Peers shows a file in Finder when it's a Finder
  alias, when it's set to open in a particular app (**Open with** in Get Info), when other Mac
  file information could choose its app, or when Peers can't read that information.
- **A ZIP archive** opens in its default app on Windows and, if it has no execute bit, on Linux.
  On a Mac, Peers shows it in Finder so the person decides whether to extract it.
- **A file is shown in its folder** when it's anything else: an app, a script, an installer, a
  shortcut (`.exe`, `.bat`, `.ps1`, `.lnk`, `.command`, `.sh`, `.pkg`), a web page or an SVG, a
  document format that can contain macros (including `.docm`, `.doc`, `.odt`, `.ods`, and
  `.odp`), or a name with no extension.
- **A pipe, socket or device** is shown in the file manager. On Linux, asking to show a pipe
  or device fails with `Path is not a file or folder`.
- **A folder opens in the file manager,** unless its name has an extension (`Foo.app` is a Mac
  app, which opening would launch), or, on a Mac, its Finder information marks it as a package or
  that information can't be read: then it's shown in its folder. (On an exFAT or FAT drive that
  Finder information can come from a `._name` file a package could write.)
- **`reveal: true`** asks the file manager to show the item and select it if possible.

The result tells the screen which action Peers requested. A file manager may show the folder
without highlighting the item. With a folder grant, a symbolic link follows the rules for its
target, which must still be inside the grant. With a grant of picked files, replacing a picked
file with a link to another file makes both opening and revealing it fail. A missing item in an
available grant fails with the filesystem's `ENOENT` error.

`open` is only on the desktop app: `peers-headless` fails it with `This device can't open
files: it has no desktop`, and the PWA has no System Local Folders at all. Another device
can't call it. A Peers that predates it (0.34.15 and earlier) fails with `Contract <id> does not
provide tool 'open'`: say the screen needs a newer Peers.

## Jobs and the local index

`index` returns as soon as the job id exists. The walk runs on the host, one
index per grant at a time, and it can be cancelled between blocks. It skips a
file when size, mtime, and inode are unchanged, and it can resume per file.
Block rows are written before the file row, so an interrupted file is indexed
again on the next run. A path that no longer exists drops the stale rows for
that path.

A file or folder the job can't read (no permission, or locked by another app) is
left out, and the rest is still indexed. The finished job's `result` is
`{ files, rehashed, skipped, removed, failed? }`: `failed` lists what it couldn't
read as `{ relPath, error }` (at most 10,000), and is absent when it read
everything. A file listed there has no index row, so `getFileBlocks` returns
`indexed: false` for it; the rows under a folder it couldn't list stay as they
were. A job that could read nothing it was asked to, such as one for a single
unreadable file, ends with `status: "error"` instead. Peers 0.35.12 and earlier
end the job at the first file they can't read and don't index the ones after it.

`move` replaces any stale index rows at the destination, so a
rename onto a path that was deleted outside Peers does not fail. Progress events
can be missed; `getJob` is the catch-up, and finished jobs stay readable for one
hour. `getFileBlocks` is how a package reads the block list without querying the
tables directly.

Two device-local tables back the index:

- `LocalFolderFiles`, keyed by `(grantId, relPath)`, stores size, mtime, inode,
  and the block list.
- `LocalFolderBlocks`, keyed by block hash, stores `grantId`, `relPath`,
  offset, length, and mtime.

## Replacing a file

`assemble` replaces the file at `relPath` when it finishes. Without `expect`,
it can also replace a broken link or a link to a file inside the grant, leaving
the target alone, and it refuses a link to a folder. With `expect`, any of
those links counts as a change. A link that resolves outside the grant or into
`.peers` is refused either way, with the same error as a path through one.

Sync apps can use two inputs to protect local edits.

- `expect` is what the caller last saw there: `{ size, mtimeMs, inode? }` for a
  file, or `{ absent: true }` for nothing. The job checks it when it starts and
  again just before the finished file is renamed into place. If the file
  changed (someone saved it while the copy ran), the job fails with
  `error: "changed"` and leaves the file alone. The partial file stays, so a
  later `assemble` of the same blocks, for example after you moved the edited
  file aside, finishes without copying them again.
- `keepVersions: n` moves the file being replaced to
  `.peers/versions/<relPath>/` first and keeps the newest `n` versions of that
  path (at most 100). `listTrash` lists them as `kind: "version"`, `restore`
  puts one back, and `purgeTrash` deletes old ones. Keeping a version is best
  effort: if it can't be kept, the file is still replaced and the host logs a
  warning.

A host older than these inputs ignores them, and `listTrash` and `restore` fail
there with an error saying the contract does not provide that tool (`Contract
<id> does not provide tool 'listTrash'`). Treat that as "not available on this
device".

## Block exchange

`assemble` is a host job. Packages pass a path, a block list, and a job id.
The bytes move on the verified device connection, not through `system.fs`.

Control calls are `lf.haveBlocks` and `lf.getBlocks`. Block bytes travel in
stream mode as `[u16 hash length][hash][data]`. An empty payload means this
device cannot serve that block (the row is gone, the grant was revoked, the
file can't be read or its mtime changed, or the bytes no longer match the hash)
from any of its copies. The server checks
authorization on every request: the caller is the same user, or has at least
Reader on the grant's group, with the signing key
[that role belongs to](./Groups.md#who-can-change-what). A group id that does not
exist does not count as founder. The same-user check is what lets a synthetic
`--folder` group id work before a `Groups` row exists.

The manifest key is the SHA-256 of one line per block, in order: its hash, a
space, its size and a newline. Sizes count because they place each block in the
file, so a list with the same hashes and other sizes gets a partial file of its
own. The partial file is `<root>/.peers/tmp/<key>.part`, preallocated to the total size,
with `<key>.state.json` holding a received-block bitmap. A bit is set only
after the partial file is `fdatasync`'d, so a crash cannot mark a block that is
not on disk. A later `assemble` of the same block list resumes from that file.
Jobs for the same block list in one folder (two copies of a file, or two grants
on the folder) take turns: a job stays `running` while it waits, then copies its
blocks from the file the one before it finished, so they're pulled once. Peers
0.35.12 and earlier run them together, and one fails with `ENOENT`.
Blocks already in this device's index are copied locally before anything is
pulled. A copy that can't be read (no permission, or locked by another app) is
passed over for another copy on this device, then for a peer. Peers 0.35.12 and
earlier end the job with the read's error, such as `EACCES`, instead.
When the file is complete the host fsyncs, renames it onto `relPath`,
applies `mtimeMs` and the low 9 mode bits, and writes the index rows from the
manifest without hashing the file again.

The job stays `running` while no peer can serve a block. If no block arrives
for 10 minutes it ends with `error: "stalled"`. If this device can't write a
block (its disk is full, say), the job ends at once with the system's error, such
as `ENOSPC: no space left on device, write`, and a later `assemble` of the same
blocks resumes. Peers 0.35.12 and earlier keep asking the peers instead and end
with `stalled`. `cancelJob` and revoking the
grant abort the job and leave `.part` in place. `getJob` on a finished assemble
returns `{ bytesPulled, bytesReused, sources }`: bytes received from peers (each
block counted once, even if it arrived twice), bytes copied from this
device's index, and how many peers sent blocks. Blocks a resumed job found
already in `.part` count in neither total.

## Chunking

Indexing uses FastCDC and SHA-256 (`node:crypto`):

| Bound | Size |
| --- | --- |
| Minimum | 256 KB (a smaller file is one block) |
| Average | 1 MB |
| Maximum | 4 MB |

An empty file is one block with `size: 0`. `assemble` writes an empty file from that list or from an
empty one. Peers 0.35.12 and earlier refuse a block of size 0 (`block size must be from 1 to ...`),
so empty files don't copy to a device running one of those.

The same bytes always cut in the same places. Inserting bytes in the middle of
a file changes the block at the edit and at most the neighboring block, then
the cut resynchronizes. On this development machine a 64 MB file indexed at
about **33 MB/s** (Node, production bounds, average block about 1.2 MB).

## Asking for a folder from a screen

A package can't make a grant, its screens included: a screen's calls go out as its package.
Instead the screen places `LocalFolderPicker` from `@peers-app/peers-ui` where its button
goes. Peers draws that button itself, over the screen, so the screen's code can't click it. A
click opens the OS picker, titled with your package and the group ("Mirror: choose a folder for
Pow-wow"), and Peers grants what the person picks to your package in that group. Then
`onPicked` gets the grant, as `requestGrant` returns it. It works like a browser's
`<input type="file">`: your screen asks, Peers draws the control and the picker, and your screen
gets only what was picked.

```tsx
import { LocalFolderPicker } from "@peers-app/peers-ui";

<LocalFolderPicker
  groupId={groupId}
  label="Choose a folder"
  onPicked={(grant) => startKeeping(grant.grantId)}
  onError={(message) => setError(message)}
/>
```

| Prop | What it does |
| --- | --- |
| `groupId` | The group the grant is for. Your package uses the folder there. |
| `mode` | `"readwrite"` (the default) or `"read"`. |
| `pick` | `"folder"` (the default), or `"files"`: one or more files in one folder, granted read-only and covering only them ([grants of picked files](#grants-of-picked-files)). |
| `label`, `icon`, `variant`, `size` | The button's text (80 characters at most), a Bootstrap icon name (`null` for none), Bootstrap's button variant (`primary`, `secondary`, `outline-primary`, `outline-secondary` or `link`) and size (`sm` or `lg`). |
| `offerExisting` | Adds a ▾ listing the folders your package already has on this device, in any group, so the person can use one here without the picker. Folders only. |
| `disabled` | Shows the button disabled. |
| `onPicked(grant)` | The grant is made. Pass its `grantId` to your provider code, which uses it with these tools. |
| `onError(message)` | The grant failed. Cancelling the picker calls neither. |

On the web app, which has no folders on this device, a click reports "Folders on this device need
the Peers desktop app" through `onError`. A screen that still runs in the Peers window gives the
package in `packageId`; in a frame, Peers uses your screen's own package and ignores it.

If you need a folder for a [piece](../Packages/ui-contracts.md), ask for it in your package's own
screen. When the UI embedding the piece runs in a frame, showing the picker calls `onError`
with a message that the picker is unavailable.

Each grant is the person's choice, so a grant in another group is too: to use the same folder in
a second group, offer `offerExisting` there and let the person pick it from the ▾.

To hide the button, don't render the picker, or give it `display: none`. Peers draws its button
wherever the picker takes up space in your screen, so `visibility: hidden` or `opacity: 0` (a
button that shows only on hover, say) still leaves Peers' button showing and clickable.

## Packages screen

On the desktop app, **Folders packages may use**, below the Packages list,
opens the folders this device has granted: path, group, package, mode, created
time, Revoke, and Add folder. Add folder asks for a group and a mode, then
opens the OS folder picker.

A package's details page has a **Folders** tab filtered to grants for that
package. Add folder there stores the package id on the new grant.

## CLI

`peers fs` talks to the running desktop app, or to headless with `--auth-file`.

```bash
peers fs grant ~/Documents/notes --group <groupId>
peers fs grant ~/Documents/notes --group <groupId> --package <packageId> --mode read
peers fs grants
peers fs revoke <grantId>
peers fs ls <grantId> [relPath] -r
peers fs index <grantId> [relPath]
peers fs blocks <grantId> <relPath>
peers fs assemble <grantId> <relPath> --from <manifest.json|-> [--source <deviceId>]
peers fs watch <grantId>
```

`--json` prints JSON. `index` prints `indexed done/total` and a summary line,
then names any files it couldn't read and exits with an error.
It also polls `getJob` every 1.5 seconds so a missed `jobFinished` cannot
hang the command. `blocks` prints the indexed manifest as JSON and exits with
an error when the path is not indexed. `assemble` reads a blocks array, or
`{ blocks, mtimeMs?, mode? }`, from a file or stdin, and polls the same way.
Repeat `--source` to limit which devices may serve blocks. `watch` checks that the grant can be listed, then streams
`changed` until Ctrl+C. `grant` resolves the path and defaults to `readwrite`.

```bash
peers --auth-file ~/peers/cli/headless-auth.json fs grants
```

## Headless

Headless has no folder picker. Grant a directory at startup, or later with
`peers fs grant`:

```bash
npx peers-headless --db ~/peers/headless/server \
  --folder <groupId>=/srv/notes \
  --folder <groupId>=/srv/archive:ro
```

`--folder` is repeatable. `:ro` is read-only; the default is readwrite. The
same group, real path, and package are reused on the next start. `open` isn't
available on headless: there's no desktop to open things on.

That process is the always-on node for a folder: a laptop that is asleep cannot
serve the files, and a headless host in the same group can hold the grant while
it stays up. While it is running it also serves indexed blocks to devices that
are allowed to read the grant's group, and it can `assemble` files from those
peers.
