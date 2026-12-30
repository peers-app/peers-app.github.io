---
sidebar_position: 2
title: Variables (pvars)
---

# Persistent variables (pvars)

**Persistent variables** (often called **pvars**) are Peers **observables** (reactive values in `peers-sdk`) whose state is stored in the `PersistentVars` table and survives restarts. They are the usual way to keep UI preferences, feature flags, and small bits of shared state that should not be hard-coded.

Implementation lives in `@peers-app/peers-sdk` (`persistent-vars.ts`). Device-level tests are in `peers-device` (`persistent-vars.test.ts`).

## API overview

| Factory | Scope | Where it lives | Typical use |
| --- | --- | --- | --- |
| `deviceVar(name, opts?)` | `device` | Current device, user’s **personal** database | Machine-local preferences, not synced to other devices |
| `userVar(name, opts?)` | `user` | User’s **personal** database, synced across that user’s devices | Account-wide settings |
| `groupVar(name, opts?)` | `group` | **Group** database for the active group context | Shared settings for everyone in the group |
| `groupDeviceVar(name, opts?)` | `groupDevice` | Personal DB, name disambiguated per group | Per-group value on this device only (not synced to other devices). Example: package version prefs (`packagePrefs_${packageId}`) — see [Package lifecycle](../Packages/package-lifecycle). |
| `groupUserVar(name, opts?)` | `groupUser` | Personal DB, name disambiguated per group | Per-group, per-user value synced across your devices |

Optional `opts` include `defaultValue`, `userContext`, `dataContext`, and `isSecret` (see below).

Instances are **cached** by scope, logical name, user context, and data context. Calling the same factory with the same arguments returns the same observable.

### `dataContext` and where a row is stored

Only `groupVar` stores its row in a group database. For `groupDeviceVar` and `groupUserVar`, `opts.dataContext` (or, when omitted, the current default group) selects **which group's value** is addressed by suffixing the stored name with that data context id (`${name}_${dataContextId}`); the row itself always lives in the user's **personal** database. Two groups using the same logical name therefore get two distinct rows and IDs and never collide.

This matters because server-side code usually pins a `dataContext` (for example `packagePrefsVar(packageId, dataContext)` in the package version resolver) while renderer code follows the default group and passes none. Both address the same personal-DB row, so a version selected in the Packages UI is the version the main process loads.

Without a pinned `dataContext`, all three table-backed variables follow the default group. If you edit a value or call `delete()` in group A and switch to B before the operation finishes, the change still goes to A. Loading B's value updates the observable without writing the value back.

Earlier releases stored some pinned `groupDevice` and `groupUser` variables in the group's database. Peers leaves those rows alone. It reads these scopes only from the personal database and uses the default if the personal row is missing.

### Duplicate names

`name` is unique within a data context. Peers looks up a variable by name and keeps its stored id when loading or editing it. A new row saved without an id gets one derived from its name. Variables created in the Variables screen and some rows from before Peers 0.16.5 have random ids.

When two synced rows with different ids compete for the same name, sync keeps the name-derived id when either row has one. Otherwise it keeps the lexicographically smaller id. The value, scope and secret flag come from the row with the newer `modifiedAt`. A missing timestamp counts as zero. On a tie, the row whose id survives supplies the value. Sync records a deletion (a tombstone) for the other id. Device-only rows stay local.

### Variables Peers itself uses

Some pvars hold Peers' own state. Read and change them through the contract named, not directly:

| Variable | Scope | What it holds |
| --- | --- | --- |
| `groupAppearance` | `group` | A group's color and icon for everyone, `{ color?, icon? }`, set by its admins. See [Groups → Colors and icons](./Groups.md#colors-and-icons) and System Groups. |
| `groupAppearance_<groupId>` | `groupUser` | Your own color and icon for one group (or Personal), synced across your devices. |
| `groupOrder` | `user` | The order of your groups, as group ids (Personal left out), synced across your devices. See [Groups → The order of your groups](./Groups.md#the-order-of-your-groups). |

## Observable shape

A `PersistentVar<T>` is an `Observable<T>` with two extra members:

- **`loadingPromise`** — resolves when the initial database lookup has finished and subscriptions are wired. A missing row is allowed and is not created just by loading. Await this before calling `delete()` or assuming persistence has caught up.
- **`delete()`** — removes the row and resets to the default value, or to `undefined` when no default was provided. The same happens when the row is deleted elsewhere, such as in the Variables screen or on another device. If the name is still free, setting a new value through the observable uses the id derived from the name. A deletion recorded for a random id applies only to that id.

Use `myVar()` to read and `myVar(newValue)` to write. The value changes immediately. Peers saves it in the background and may skip intermediate values if you write to the same row several times in quick succession.

To catch a save failure, await `myVar.loadingPromise` immediately after changing the value. If the save fails, the variable keeps the new value in memory and later changes can still be saved. Setting the same text or number again on the observable won't trigger another change.

In a package handler, use `await writePackageVar(v, value)` from `/define` when you need to know whether the save succeeded. If it fails, you can call it again with the same value. Repeating a successful write of the same text or number won't notify subscribers again.

### Defaults and initial writes

`defaultValue` is a non-authoritative in-memory fallback. Constructing or loading a pvar whose row does not exist does not persist the default by itself.

The first observable-driven save of a synced variable is a **weak insert** when the record id has no local row or deletion history. An established normal write on another device takes priority for that same id. Subsequent edits have normal priority. Setting a variable again after its random-id row was deleted is such a first save: the deletion belongs to the old id, so a value another device wrote under the name-derived id meanwhile can win, even an older one. If the devices have different ids for the name, [duplicate name resolution](#duplicate-names) uses `modifiedAt` to choose the value.

Saving under a previously deleted id restores it with normal priority. `PersistentVarsTable.save` defaults to `restoreIfDeleted: true`. Callers can pass `false` to reject restoration. Re-declaring a name under another scope resets it to the new scope's default and drops the old value. Changing a `user` variable to `device` (or `groupUser` to `groupDevice`) removes its synced copy from your other devices. Changing back shares the new default again.

## Secrets

When `isSecret: true`, new or changed values are encrypted via `rpcServerCalls.encryptData` on the **server** path (not on a thin multi-process client that only proxies SQL). In single-process bundles (for example the PWA), encryption runs in-process when applicable.

Secret values are stored encrypted at rest and are **never decrypted into the UI**. The detail screen leaves a secret's field empty, and decryption only ever happens on the server/main process (see **Copy Value** below).

## Variables screen (UI)

The **Variables** screen lists pvars, with a filter above the list:

- **Yours** shows variables you created.
- **Apps' and Peers'** shows variables that Peers and your apps use. A package variable shows its short name, with the owning package's name underneath when available.

**New variable** creates one of yours: type its name (spaces become underscores) and choose **Create**. The search box only searches. Selecting any variable opens the same detail screen.

On the detail screen, a text value is edited as plain text and saved exactly as typed. It isn't markdown, so `_`, `*`, backticks and backslashes stay as they are; the description is markdown. A value that isn't text (a number, a boolean, an object) is shown read-only.

A secret's value isn't shown, so its field starts empty. Type a value to replace the secret, or leave the field empty to keep it: saving another change, such as the name, keeps the value stored at that moment, even one set elsewhere while the screen was open. To turn a secret into plain text, untick **Is Secret** and type its value again. Until you do, saving is refused and the secret stays as it is. If the variable has no value, you can untick **Is Secret** and save it as is. If **Is Secret** was changed on another device or screen after you opened the variable, a value you typed isn't saved: open the variable again to see the change, then enter the value.

### Copy Value

The variable detail screen has a **Copy Value** button. It copies the variable's value to the system clipboard **entirely on the host** (the server/main process) via the [System Host Shell](./Host-Shell.md) tool `copyVariableToClipboard({ persistentVarId, groupId? })` — the same approach used by "Copy Secret Key". For secret variables, the value is decrypted on the host and written straight to the clipboard; the plaintext is **never returned to or displayed in the UI**.

- On desktop (Electron), a copied secret is automatically cleared from the clipboard after 30 seconds.
- On the PWA (single process), the copy uses the browser clipboard API. True process isolation isn't possible there, but decryption stays out of UI components and auto-clear is best-effort (it only clears if the clipboard still holds the copied value).

## How updates reach the UI

When another process, sync, or tool updates a `PersistentVars` row, your in-memory observable still needs to update. Pvars subscribe to **`PersistentVars` change notifications across data contexts** (not only the default group). Those notifications ride the same **named event** pipeline as table `dataChanged` events.

For how named events are delivered in the desktop shell (including selective forwarding to the renderer), see **[Events](./Events)**.

## Related topics

- **[Events](./Events)** — global `subscribe` / `emit`, cross-process delivery, prefixes for table change streams
- **[Tables](./Tables)** — `PersistentVars` is a normal ORM table; pvars are a convenience layer on top
