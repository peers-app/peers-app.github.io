---
sidebar_position: 4
title: Packages
---

# Packages

Packages are the units Peers installs, runs, and administers. A package is installed
into a data context: your personal context or a group. Its `Packages` and
`PackageVersions` rows sync to every member device, and each device loads the selected
version on its own. When synced rows arrive, a device restarts a package only if the version
or bundle it should run changed; otherwise the running worker keeps serving calls, and a
promotion updates the reported tag and isolated contract maturity without restarting the
worker. Promoting to stable freezes those contract shapes, so later dev builds must use a
new contract version to change them.

At startup, Peers opens the app without waiting for packages to load. Your personal
context's and current group's packages load in the background. Where a package version this
device has loaded before declares [reactions](../Packages/declaring-a-package.md#reaction-remote-changes),
its group's sync waits up to 10 seconds for them to start watching. Other groups can sync independently.

Background work can load a group's packages before you open it. Otherwise the first use
loads them, such as opening the group, a call into it, a scheduled task or a mention search.
A call into a group that is still loading waits until it's ready. Package workers start on
first use too, so the first call to a package may take longer while its code loads.

You administer packages from the **Packages** screen, from `peers packages`, or from any
local client of the **System Packages** contract. All three use the same contract, so they
behave the same way and are checked against the same access levels. To build a package,
start with [Getting started](../Packages/getting-started.md).

The official **[Git package](./Git.md)** shares repositories and personal branches through
`peers://` remotes. It requires Git on a desktop or headless host and is installed separately.
A package's source can be a `peers://` URL shared that way (`peers git share` in the
package's folder records it); package details then offer to copy it, since it opens with
`git clone`, not a browser.

## The Apps screen

The **Apps** tab is the home screen of each group, and of Personal. It shows the apps installed
there:

- **Pinned apps** come first, in the order you choose. Your pins are kept per group and sync to
  your other devices. When you upgrade, each group's initial pins are up to four apps from its
  old Recently Used list. Opening an app doesn't change your pins; choose **Edit** to change
  them. New groups start with no pins.
- **More in &lt;group&gt;** lists the group's other apps by name.
- **System apps** are the apps built into Peers. The **System apps** button shows or hides them.
  Each device remembers its choice; they start hidden on a phone.

The search box filters all three. An app matches on its name, its package's name, and its
package's description; a built-in app matches on its own name only.

**Get apps** adds apps here, for every device in the group. Only admins can add them, and an added
app appears under More. It has two tabs:

- **Official** lists the apps Peers makes. **Add** downloads the newest version, so it works
  without knowing anyone who has the app, and needs a connection. An app that's here already says
  **Installed**.
- **From your groups** lists the apps your other groups use that this one doesn't, by group, and,
  in a group, the apps in Personal too. **Add** copies the version that group runs. The count on
  Get apps is how many packages this tab can add; a package listed under two groups counts once.

A new account and a new group start with three of the official apps: Relay, Threads and Notes. They
download in the background, and the Apps screen says **Adding your first apps…** until they're
here. Without a connection they come later, once Peers can reach the web. One you remove doesn't
come back by itself.

Official apps update by themselves, including a copy that came from a group or a folder, unless
its version is pinned: a device of an admin looks for new versions a minute after Peers starts and
every six hours after that. A package that adds no
screen (a widget or a voice skill) says **No screen**, and one this device can't run says so
instead of offering Add. If an added package then fails to start here, its row says why; it stays
installed for the group's other devices, and its menu on the Apps screen shows the same reason.

### Apps that are waiting

Some apps are built on another package and can't work without it. An app whose package needs
one that the group doesn't have yet is installed but **waiting**:

- Its tile shows an hourglass, and its menu says what it's waiting for.
- Opening it shows what it needs, why it can't start, and the packages that provide it: ones
  already in the group but not running (turned off, or waiting themselves), and ones your other
  groups use. An admin can **Add** one from there; if that package needs another in turn, Add
  brings both. **Turn on** turns one that was turned off back on.
- It starts by itself as soon as a package it needs is running in the group, on this device or
  any other, and its own screen replaces the waiting one. Nothing needs restarting.
- The package it needs has to be in the same group: a copy in Personal or another group doesn't
  count, though you can add it from there.
- If that package is removed later, the app goes back to waiting.
- Its data keeps syncing while it waits, and its items still show up in search and mentions.

When the app's own package only has an update waiting (the new version needs a package the
group doesn't have), the version you have keeps working, and the menu says the update waits.

Choose **Edit** to change your pins: **−** unpins an app, **+** pins it at the end, and dragging
a pinned app moves it. In edit mode, choosing an app opens its menu, where **Move earlier** and
**Move later** reorder pins from the keyboard. **Done** or Escape leaves edit mode. A pinned app
that isn't installed any more stays pinned but hidden, so installing it again brings it back.

An app's menu opens with a right-click, a press-and-hold on a touch screen, or Shift+F10 (or the
context-menu key). Its header shows the version running on this device and the channel it
follows. It offers:

| Item | What it does |
|---|---|
| Open | Opens the app. |
| Pin or Unpin | Adds the app to your pins, or takes it off. |
| Update | Shown when a newer release is ready on the channel the package follows. Selects it, as **Update to v…** on the package's page does. |
| Details and versions | Opens the package on the Packages screen. |
| Remove from &lt;group&gt;… | Admins only. Asks first, then uninstalls the package for every device in the group ([Uninstall](#operations)). |

A built-in app's menu says **Built into Peers** in its header and offers only Open, Pin or Unpin,
and, when it's pinned and you're editing, Move earlier and Move later.

A tile's corner shows when an app needs you:

- a blue arrow: an update is ready;
- a red **!** on a dimmed icon: the app failed to start on this device, and its menu says why;
- an hourglass on a dimmed icon: the app is [waiting](#apps-that-are-waiting) for a package it
  needs;
- **DEV**: this device runs a dev build from a local folder.

Each app's icon has a color: the one its package names
([App icons](../Packages/declaring-a-package.md#app-icons)), or one picked from its package id
and name. Built-in apps are grey.

## Quick reference

```bash
peers packages                              # list packages and their status on this device
peers packages get <packageId>              # versions, runtime state, last load error, its jobs
                                            # and reactions, and for a waiting package what
                                            # provides what it needs
peers packages import ./my-package          # import a built package folder
peers packages import https://github.com/org/pkg.git   # clone, build, import
peers packages create "My Package"          # scaffold from the template
peers packages reload <packageId>           # rebuild from the folder, reload here
peers packages reload --all                 # re-read every package folder on this device
peers packages activate <packageId> <packageVersionId>  # run a version on this device
peers packages activate <packageId>         # drop the device override; follow the group
peers packages activate <packageId> <packageVersionId> --group  # set the group's version
peers packages promote <packageVersionId> beta           # dev -> beta (or stable)
peers packages promote <packageVersionId> beta --group   # also select it for the group (Admin)
peers packages install <packageId> --from personal       # copy a package into a group
peers packages uninstall <packageId>        # remove it from the context
peers packages defaults                     # add the apps a new group starts with, if missing
peers packages capabilities                 # what this host supports
```

Add `-c <groupId>` to work in a group. The default is your personal context. Add `--json`
for machine-readable output: `list` prints one JSON object per line, and every other
command prints one object. `get` returns the same shape as the `getPackage` tool below, and
`promote` prints the whole `promotePackageVersion` result, including `signed` and
`activated`, `groupRunsPromotedVersion`, and `activationNote`. Version ids come from `get`. With `--json`, app-startup progress goes to stderr
so stdout stays parseable even when the desktop app needs to be started first.

Exit code `0` means the operation succeeded. `1` means it failed. That includes an enabled
package that failed to load after import, create, clone, install, activation, or reload,
including missing bundles and unsupported execution modes, and `reload --all` when any
package failed. A package that installs but [waits](#waiting-packages) for a contract it requires
succeeds (exit `0`), and the command says what it waits for. Errors go to stderr. A deliberately disabled package may be imported or
cloned successfully without running it. A `promote` whose automatic activation fails to
load also exits `1`, but the promotion itself is kept and the error starts with
`Promoted ...`; do not retry it. Check `peers packages get`.

`reload --all` cannot be combined with a package id. Folder arguments, including folders
whose names end in `.git`, are resolved against the CLI's working directory; `~/` means your
home folder, and other `~user` paths are rejected. Cloning accepts HTTP(S) URLs and
`git@host:owner/repo` remotes; shell syntax and `.` or `..` path segments are rejected. An
existing folder wins over a remote with the same spelling. On the Packages screen,
⋯ › **Add from a link or id…** takes a URL, which it clones, or a package id, which it
installs. **New package** creates a local package, or imports its folder if one already
exists. The search box only searches.

Contract calls have no timeout, and `create` and `import <url>` run `npm install` and
`npm run build`. If you stop the CLI partway through, the outcome is unknown. Check
`peers packages get` before retrying.

## Requested and observed state

Each package summary has two parts.

**`requested`**: what this device *should* run.

- `groupActivePackageVersionId`: the group's version.
- `groupVersionMissing` (optional): the group's version isn't on this device, possibly pending sync. `get` and Versions warn even with a device override. Wait for sync, or select an available release with `peers packages activate <packageId> <packageVersionId> --group` (Admin; same `-c <groupId>`).
- `deviceActivePackageVersionId`: this device's override, when one is set: a version it selected, or the one its pin holds.
- `effectivePackageVersionId`, `version`, and `versionTag`: what results from the two.
- `pinned`, `followRange`, and `followTags`: the version-follow policy.

**`runtime`**: what this device *is actually running*, observed by the package loader.

| `runtime.status` | Meaning |
|---|---|
| `running` | The selected version loaded and is serving. |
| `failed` | The last load failed. `runtime.running` still names the previous version when it kept serving. |
| `waiting` | The selected version requires a contract that no package running in this context provides, so it hasn't started ([Waiting packages](#waiting-packages)). `runtime.running` names an older version that keeps serving until it can, when one was running. |
| `unavailable` | The selected version's bundle has not reached this device yet (usually still syncing). |
| `unsupported` | This host cannot run the package, for example an isolated package on a host without an isolated runtime. |
| `disabled` | The package is disabled for the group. |
| `unloaded` | The package was unloaded or uninstalled, or the only selected version is a dev version this device has not activated (`reason` says so). |
| `notLoaded` | A version is selected, but this device has not tried to load it. |
| `inactive` | No version is selected yet. |

The other runtime fields:

- `running`: the version that is serving. Gives `packageVersionId`, `version`,
  `versionTag`, `kind` (always `isolated`; Peers versions before the host-backed loader
  was removed also report `contract`), and `executionMode`. It also gives `provides` and
  `consumes`, and each `consumes` entry says whether a provider was found (`satisfied`). A system
  contract counts only when this host serves it.
- `lastError`: the most recent load failure. Gives `phase`, `message`, `version`, and
  `at`, and is cleared by the next successful load.
- `waiting`: set while the status is `waiting`. Gives the waiting version (`packageVersionId`,
  `version`, `versionTag`), `missing` (each required contract no package here provides:
  `contractId`, `version`, `name` when this device knows it, and `providerPackageIds` when the
  package accepts only those), and `provides` (what it serves once it starts, so a package waiting
  on one of those can show the chain).
- `worker`: isolated worker health, `workerRunning` plus `lastWorkerError`. A worker starts
  when needed, including for a tool call, a job or a matching reaction. A provider that
  throws on startup can therefore fail before its first tool call. An unavailable bundle
  or one that fails verification can also cause a worker error on first use. An unexpected
  worker exit updates health immediately, including an exit while idle. A tool call that times
  out is rejected and the worker keeps running. If the worker then misses a liveness check
  (its event loop is stuck), Peers stops it and records the timeout as the worker error.
  A successful worker restart clears the worker error.
- `jobs`: the package's [background jobs](../Packages/declaring-a-package.md#jobs) on this
  device, one entry each: `name`, `status` (`running`, `done`, `failing` or `stopped`),
  `startedAt` and `endedAt` for its latest run, `failures` in a row, `lastError` (`message`, `at`)
  and, while it's failing, `nextTryAt`. Left out when the package has no jobs or they haven't
  started here: on the web app, and for the first few seconds after Peers starts.
- `reactions` lists the running version's [reactions](../Packages/declaring-a-package.md#reactions)
  on this device. It's omitted when none are registered. Each entry gives the reaction's
  `name` and `status` (`waiting`, `delivering`, `failing`, `looping` or `stopped`).
  - `delivered` counts changes in successful batches. `pending` counts changes waiting for
    the next batches. `missed` totals changes dropped during pauses or on overflow since the
    reaction started. `skipped` includes its own writes and changes too many reactions deep.
  - `failures` counts consecutive failed deliveries. Three in a row mark the reaction
    `failing`. A success resets the count. `lastError` keeps the latest failure's `message`
    and time (`at`). `lastDeliveredAt` records when the latest attempt ended, even if it failed.
  - `pauses` counts successive pauses and stays visible after a pause ends. `pausedUntil`
    gives the time the pause ends. A stopped reaction gives a `stoppedReason`.
- `running.autoEmit` lists the events Peers emits from the running version's tables, without
  its worker ([`autoEmit`](../Packages/declaring-a-package.md#auto-emit)): one entry per binding,
  with its `contractName`, `eventName` and `binding` (its table, filters and payload, as the
  manifest has them). Omitted when the package has none.

Runtime state is in memory. It describes the current process and starts again when Peers
restarts, which reloads every package anyway. In the Packages list, a healthy running package
shows only its version and release tag. Any other status shows as a badge, such as **Waiting**,
**Failed**, **Stopped** (unloaded on this device), **Worker failed**, **Job failing**,
**Reaction failing**, **Reaction stopped** or **Reaction looping**. Open the package to see the
running version and the last error; its About tab lists its jobs, its reactions and the events
Peers emits from its tables.

### Waiting packages

A package whose selected version requires a contract (consumes it without `optional`) that no
package running in the same context provides doesn't start: its tools don't run, its background
work doesn't start, and its screens show why it waits (its routes still load, so it can be opened
to see that). Its own contracts aren't served, so what requires those waits too. Each context is
checked on its own: a provider in Personal doesn't meet a requirement in a group. Contracts Peers
itself provides never hold a package back. Installing is never refused for this.

- The loader checks again whenever a package in the context starts or stops. A waiting package
  whose requirements are now met starts, once. A running package whose required provider stopped
  is stopped and waits again.
- A new version that needs an unmet contract doesn't replace the one running; the older one keeps
  serving, and the screens shown are its own, so they match the worker that answers them. When
  the new version starts, open screens switch to its UI. After a restart only the selected
  version runs, so it waits.
- Its tables keep syncing and its rows stay mentionable: only its tools, background work and
  screens are held back.
- `peers packages get <packageId>` prints each missing contract and what could provide it, with
  the command to add it, from the `getPackageRequirements` tool. With `--json`, the same report
  is under `requirements`.

### Diagnosing a broken package

1. `peers packages get <packageId> --json`, then read `runtime.status`,
   `runtime.lastError`, `runtime.worker.lastWorkerError`, and, for a job that keeps failing,
   its entry in `runtime.jobs` (for a reaction, `runtime.reactions`).
2. Fix the package and rebuild it (`npm run build`).
3. `peers packages reload <packageId>`. It exits `0` once the new version is running.

A failed reload leaves the previous version serving: the old worker keeps answering
calls until a replacement loads successfully.

## Operations

| Operation | What it does |
|---|---|
| Import | Registers an existing package folder, stores its path on this device, and installs its dev version. The folder must exist; import never scaffolds. Importing (or creating or cloning) on a device runs the folder's dev build on that device, even when another device already stored the same build. |
| Create | Scaffolds a new package from the template, with a Git repository on `main`, or imports the folder if it already exists. A folder to scaffold may use only letters, digits, and `. _ - @ + ~ / \ :`, because the template step passes it to a shell. |
| Clone | Clones a git repository, builds it, and imports it. Repositories outside `github.com/peers-app` start disabled; enable one with `peers packages install <packageId>`. |
| Install | Re-enables a disabled package, or copies one into this context from another of your contexts, then loads it. On the Packages screen, choose ⋯ › **Add from a link or id…** and enter the package id. Fails with the load error if the package does not run; it stays installed. Installing is an explicit choice on this device: when the selected version is dev, it becomes this device's own selection, and other devices still have to activate it themselves. |
| Activate | Selects a version for this device, or for the whole group with `scope: group`, then loads that exact version immediately. Explicit activation preserves the device's pin policy and clears any automatic compatibility fallback; later automatic resolution still uses the follow policy. Device scope with no version clears the override, so the device follows the group again; a pinned device moves to the group's current version and stays on it. Fails with the load error if the selected version does not run; the selection is kept. A dev version can only be activated for this device; group scope refuses it, because dev builds never run on other devices until promoted. |
| Reload | Reads the local build, then reloads the selected version even when unchanged. An identical release creates no dev version or device selection. Changed builds at a released number are refused: bump `version` in `package.json`, rebuild, and reload. Failures leave the previous code running ([details](../Packages/package-lifecycle.md)). |
| Reload all | Checks every enabled package folder and reloads changed builds. Unchanged packages keep running. Released-number conflicts fail; the CLI exits `1` if any package fails. Page refresh does this by default and logs failures to the developer console. |
| Uninstall | Deletes the `Packages` row for the whole context, so every member device unloads the package. Unloads it on this device immediately. Version rows, bundle files, device preferences, and the signing key are kept, so a later import keeps the same identity. |
| Promote | Moves `dev` to `beta` or `stable`, or `beta` to `stable` (Admin). Signs when the device has the key; otherwise warns. Reports what the group runs and, if unchanged, why and how to select the release. `--group` selects it for the group and follows it here, preserving pin and update policies; Versions offers **… and use for group**. If activation fails, promotion is kept; retry activation. A build duplicating a released number cannot be promoted: bump, rebuild, and reload. See [release selection rules](../Packages/package-lifecycle.md#releasing-to-the-group). |
| Install defaults | Adds the official apps a new account or group starts with, where they're missing. A new group gets them by itself. |

## Who can release a version

In a group, every member's device runs the version the group selects, so only an Admin can
choose it:

- A Writer can add a package without selecting a group version and store dev builds. A dev
  build runs only on a device that activates it while it is tagged dev; automatic updates
  never switch from a release to dev, even when following all tags.
- Promoting a version to beta or stable, and selecting it for the group, needs an Admin. So does
  changing a package's update settings (follow range, followed tags, update URL, publisher key,
  repository, disabled).
- A Writer can change a package's name and description: with **Save** on About, or by reloading
  a build whose README changed. The Admin's approval of everything else stays with the package,
  so the group keeps running the version the Admin selected, and a device that syncs the
  package later still gets it.
- An approval applies to the group where it was signed. Copying a release into another group
  requires approval there, even when the same person administers both groups.
- An Admin's device installs updates from a package's update URL, or copies in a release from
  another of your groups, only for a package an Admin added or last saved. If a Writer added
  the package, or was the last to save its name or description, an Admin saves its settings
  once to turn automatic updates on.
  Copying releases between contexts also requires a publisher key already trusted in the
  destination. A missing publisher key is not filled from another group's package settings;
  install from the publisher's release source to establish it.
- An unauthorized release or group selection appears in **Sync recovery** as
  *Parked, not authorized*. The device keeps running the version it had.

Removing a package or version does not let an older approval replace a newer decision that
this device already received. Reinstalling requires a fresh signature from someone allowed
to approve that package or version.

If an existing dev selection stops loading after an update, activate that dev build again on
that device. If a release fails verification, reinstall an approved release or ask an Admin
for a new release. If the group's selection lacks an Admin's approval, ask an Admin to select
an approved version again. You can also activate an approved release just for this device.

## Administering your other devices

Add `--device <deviceId>` to any `peers packages` command to run it on another of your
devices instead of this one. Your local host forwards the call over the existing
connection, and the target device runs it with its own folders, signing keys, and runtime,
so `get` and `list` show that device's running versions and errors, and `activate` without
`--group` selects a version for that device. Find device ids with `peers devices`.

```bash
peers packages list --device <deviceId>
peers packages activate <packageId> <packageVersionId> --device <deviceId> -c <groupId>
peers packages reload <packageId> --device <deviceId>
```

- The target device must trust the caller as **Self** (see [Trust](./Trust.md)): another
  device of your own account, or an account you have explicitly granted Self trust. Anyone
  else, including group Admins, is refused: "Device … does not trust this account as Self".
  An older device that does not accept remote package administration says so.
- Folder arguments (`import`, `create --location`) must be absolute or `~/` paths on the
  target device; this shell's working directory means nothing there.
- Tools only: the live `runtimeStates` observable does not cross devices, so poll `get`.
- Without `-c`, the command runs in the target device's own personal context, where a
  Self-trusted caller has full access. Another account's device (a shared hub that trusts
  you as Self) is reached this way over a direct connection, for example on the same
  network; otherwise the call fails with a routing or unavailable-context error. With `-c <groupId>`, the
  call travels through that group and access is checked against your role in it on the
  target device.

## System Packages contract

**System Packages** (`packagesContractId`, version 1) is a system contract.

- **Local, plus your own devices.** Reachable over the UI and CLI host transport. Another
  device may call it only if this device trusts that caller as Self (see
  [Administering your other devices](#administering-your-other-devices)); every other remote
  caller is refused, group Admins included. This is the ordinary rule for contract tools
  without a `remoteAccessLevel`, the same one System App Updates uses.
- **Not for packages.** It refuses calls that come from package code, and a device refuses
  to forward a package's call to it on another device (see
  [Trust](./Trust.md#code-you-run-does-not-get-your-self)).

Every call is bound to one data context, and the access level is checked against your
role in that context. In your personal context you are Self, so every tool is allowed.

| Tool | Access level | Notes |
|---|---|---|
| `getCapabilities` | Reader (20) | `{ fileSystem, linkRemote, installDefaults, isolatedRuntime }` |
| `listPackages` | Reader (20) | Summaries, sorted by name. |
| `getPackage` | Reader (20) | Summary plus `versions` (newest first) and `localPath`. Throws when the package is not installed. |
| `importPackage` | Admin (60) | `{ path, name? }`. `path` must be absolute or start with `~`. |
| `createPackage` | Admin (60) | `{ name, location? }`. Returns `created` and an optional `warning`. |
| `clonePackage` | Admin (60) | `{ url }` |
| `listPackagesToAdd` | Reader (20) | `{ packages }`: each package in your other contexts that this one doesn't have, as `{ sourceDataContextId, sourceName, packageId, name, description?, appNavs, version?, unsupportedHere }`, listed once per context it's in. Pass `sourceDataContextId` to `installPackage` as `fromDataContextId`. |
| `listOfficialApps` | Reader (20) | `{ apps }`: Peers' official apps, as `{ packageId, name, description, appNavs, installed, unsupportedHere }`. Reads the signed list from the web, and throws when it can't or the host is kept offline. Pass the `packageId` to `installPackage` with `official: true`. |
| `getPackageRequirements` | Reader (20) | `{ packageId, fromDataContextId? }` returns `{ requirements: { packageId, name, missing } }`: each required contract no package serves here, with the packages that could provide it, `installed` here but not running (with `status`, and a waiting one's own `missing`) and `toAdd` from your other contexts (shaped like `listPackagesToAdd`'s entries, plus their own `missing`). `cycle: true` marks a provider that needs, further down, a package already in the chain. With `fromDataContextId`, it reports on that context's copy of the package, before adding it here. |
| `installPackage` | Admin (60) | `{ packageId, fromDataContextId?, official? }`. Turns a disabled package back on, or adds one: with `official: true` it downloads the newest release of an official app and drops any version this device had pinned or chosen for it, otherwise it copies the package from `fromDataContextId` or any of your contexts that has it. A package that waits for a contract it requires is still installed. |
| `exportPackageVersion` | Reader (20) | `{ packageId, packageVersionId? }` returns `{ pointer, archive }`: a stored version's release files, to put at its `updateUrl` (see [Signed publish artifacts](../Packages/package-lifecycle.md#signed-publish-artifacts-local)). The version must be signed by its publisher, so promote a dev version first. Defaults to the version this context selected. |
| `activatePackageVersion` | Reader (20) | `{ packageId, packageVersionId?, scope? }`. Group scope also needs Admin, enforced when the `Packages` row is signed. |
| `reloadPackage` | Writer (40) | `{ packageId }`. Writers may update dev versions. |
| `reloadAllPackages` | Writer (40) | Returns `{ skipped?, results: [{ packageId, name, ok, changed?, error? }] }`. |
| `linkRemoteRepo` | Admin (60) | With `remoteRepo` (an `https://`, `git@host:` or `peers://` URL), records it as the package's source on any host. Without it, desktop only: creates a private GitHub repository with `gh`. A package that already has a source keeps it. |
| `uninstallPackage` | Admin (60) | `{ packageId }` returns `{ packageId, removed }`. |
| `promotePackageVersion` | Admin (60) | `{ packageVersionId, versionTag, activateForGroup? }` returns `{ packageId, packageVersionId, version, versionTag, signed, activated, groupActivePackageVersionId?, groupRunsPromotedVersion?, activationNote?, warning?, package }`. `activateForGroup: true` is the CLI's `--group` option. See Promote above. |
| `installDefaultPackages` | Admin (60) | Returns `{ installed }`: whether any starting app was missing and was added. |

The tools that add or change a package return
`{ packageId, created?, warning?, package }`, where `package` is the same as `getPackage`.
Legacy versions with a missing or empty release tag are treated as `dev` for promotion
and activation scope, matching the Versions screen: they can only be activated on this
device until promoted.
The `runtimeStates` observable streams this device's runtime state for the context's
packages, keyed by package id, including worker startup and failure changes. Mutating tools
are serialized within each context, including bulk reloads and uninstalls.

### Host support

Every host provides every tool. A host that cannot perform one throws
`System Packages <tool> is not supported on this host (<reason>)`. `getCapabilities`
reports support up front.

| Host | `fileSystem` | `linkRemote` | `installDefaults` | `isolatedRuntime` |
|---|---|---|---|---|
| Desktop (Electron) | yes | yes | yes | yes |
| Headless | yes | no | no | yes |
| PWA | no | no | yes | no |

On the PWA, import, create, clone, and reload from disk are unavailable. Reading,
activating, and uninstalling still work. A CLI talking to an older host without System
Packages reports that the host does not support package administration.

## Related

- [Getting started](../Packages/getting-started.md): create, import, and build a package.
- [Package lifecycle](../Packages/package-lifecycle.md): versions, channels, promotion, and permissions.
- [CLI](CLI.md): every `peers` command.
- [Tools](Tools.md): access levels and how contract tools are called.
