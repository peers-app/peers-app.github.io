---
sidebar_position: 2
title: Package lifecycle
---

# Package lifecycle

This guide covers how to **develop**, **test**, **release**, and **run** package versions in a group. Each device chooses which version to run; the group shares version records and defaults, but dev work does not automatically switch everyone else.

For the underlying design rationale and remaining roadmap items, see [Package lifecycle design](../Roadmap/package-lifecycle).

## Overview

Packages move through three promotion levels:

```
dev ──▶ beta ──▶ stable
```

| Phase | How it is created | Syncs to the group? | Auto-activates on other devices? |
|-------|-------------------|---------------------|----------------------------------|
| **dev** | Automatically when code is loaded from disk | Yes (version records sync) | **Never**: each device must activate it, then follows its rebuilds until it switches back to a release |
| **beta** | Promote in the package Versions UI or with `peers packages promote` | Yes | When **Follow** includes beta, or when no Follow choice is saved and the device already runs a beta |
| **stable** | Promote in the package Versions UI or with `peers packages promote` | Yes | When **Follow** includes stable, or when no Follow choice is saved and the device runs a stable release |

The platform assigns `versionTag` (dev / beta / stable). Do not set it in
`definePackage()` or contract definitions.

**Metadata vs bundle bytes:** `PackageVersions` (and related `Files` records) sync as group data. As soon as a version record arrives, this device also downloads that version’s package, routes, and UI bundles into the local chunk cache so later activation or UI load does not wait on a peer. A downloaded version is **not** automatically activated. The device waits until the current sync has applied every page and saved its watermark, then evaluates the final package state once using its pin, follow, and device-override rules. An incompatible bundle can fail to load without blocking metadata sync or preventing a newer version from arriving. If a peer cannot provide a bundle yet, metadata sync still succeeds and the missing chunks retry when another peer becomes available.

## Rebuilding old bundles

Old raw package bundles fail to load, including bundles with no tools. So do
isolated packages whose manifest says `guestApi: 2` or has no `guestApi`. Rebuild
with `definePackage()` and `peers-package`. The package's status shows the rebuild
instruction in the UI and in `peers packages get <packageId>`. If an update fails,
the previously running version keeps serving, and other packages can still load.
If an automatic update fails to load at startup, Peers tries the version you
selected on this device, or the group's selection if you haven't picked one here.

If a package was built for a newer guest API, Peers instead reports that it
“needs a newer version of Peers; update Peers to use it.” Update Peers before
installing or loading that package.

## Group defaults vs this device

Two layers work together:

| Layer | Where it lives | Purpose |
|-------|----------------|---------|
| **Group settings** | `IPackage` record (synced) | `activePackageVersionId`, `versionFollowRange`, `followVersionTags` for devices that follow the group |
| **Device preferences** | `groupDeviceVar` per package (`packagePrefs_${packageId}`) | Local active version, pin state, and optional per-device follow overrides |

By default, a device follows the group settings. Turning on **Different settings on this device** on the package's **Updates** tab makes how far it updates by itself, and which releases it follows, local to that device.

Activation scope depends on the version and override state:

- Activating a **non-dev** version with device override **off** updates the group active version.
- Activating a **non-dev** version with device override **on** updates only this device.
- Activating a **dev** version updates only this device, even when override is off.
- Promoting the version this device is already running to a tag the group follows (default `stable`) advances the group active version under the same admin / override / not-pinned rules as Activate.
- Automatic non-dev upgrades advance the group active version only when the device is following group settings, the current user is a group Admin or higher, and the group's own settings would take that release from the version it runs. Otherwise the upgrade remains local to the device. For example, a group on 2.0.0 that takes **Patches only** stays there when an Admin's device that activated 1.0.0 updates to 1.0.1.

## Day-to-day development

1. **Edit and build** your package on disk (local path in Package settings). Before changing a beta or stable release, bump `version` in `package.json`. Reload refuses changed builds at a released number; bump, rebuild, and reload. A rebuild against a newer `@peers-app/peers-sdk` is a changed build even when your source is not, because the SDK's code is bundled into your package.
2. **Reload** with **⋯ → Reload** on the package's page, or `peers packages reload <packageId>`. A changed build at an unreleased number becomes the **dev** version on this device. An unchanged release creates no dev version and leaves the selection alone. A single reload still restarts the selected version; `reload --all` and page refresh leave unchanged packages running.
3. **Dev versions sync** to the group as `PackageVersions` records, and other devices **download those version files immediately**, but they **do not auto-switch** to dev. That holds even for a new package whose only version is dev: other devices show it installed but not running ("Only a dev version is selected; activate it on this device to run it"), and leave its app out of their apps list, until someone activates it on that device. That includes your own other devices in your personal context. A device that activates a dev version keeps loading each rebuild of it, until it activates a beta or stable release, follows the group again, or the dev version is promoted.
4. Open **Packages → your package → Versions** to see versions, hashes, and tags. Use **Activate** on a dev version to run it on **this device** without changing the group active version.

Each changed reload replaces the package's previous dev build in that group. Peers removes the
replaced build's bundles 7 days after no version uses them; bundles a beta or stable version
uses stay. Rebuilding an earlier commit brings its bundles back. See
[System Files](../System/Files.md#what-to-expect).

:::warning A failed dev reload leaves old code running
A failed reload exits `1` and leaves the previous code running. Refused builds are not installed. An accepted dev build that fails to load stays selected, shows **Update failed**, and is tried again on restart. Check `peers packages get <packageId>` after a failure. Page refresh also checks package folders (on by default), but reports failures only in the developer console.
:::

App icons in the apps list come from `appNavs` on the **active PackageVersion** (copied from
the manifest generated from `pkg.appNavs` when bundles are installed). Startup sync
always persists `appNavs` onto new versions, including when the group is currently on a stable
build.

Routes and UI bundles reload when you change the active version on this device (no full page refresh required). Activating a version (**Activate** in Versions, the package page's **Update to …** or **Use release …** button, **⋯ → Use dev version**, or `peers packages activate`) also loads it on this device's Runtime right away; you do not need to restart.

## Releasing to the group

1. In **Versions**, choose **Promote**: **dev → beta**, **dev → stable**, or **beta → stable** (Admin). The version number stays the same. The release is signed when this device has the signing key; otherwise you see an unsigned-release warning.
2. The result says what the group now runs. If it already selected this version, it uses the new channel. Otherwise promotion selects it automatically only when this device selected it, the group is not pinned, and the group follows the new channel (default `stable`). With a device follow override, that automatic selection applies only here.
3. To select the release for the group explicitly, choose **… and use for group** or add `--group` below. This also makes this device follow that selection and keeps pin and update policies. If activation fails, the promotion is kept; retry activation.

```bash
peers packages get <packageId>  # find version ids
peers packages promote <packageVersionId> beta --group
peers packages activate <packageId> <packageVersionId> --group
```

Omit `--group` from `promote` to use automatic selection. When the group stays on another version, the result explains why and gives the activation command. Add `-c <groupId>` to work in a group.

If the group's selected version **isn't on this device**, `get` and Versions warn that it may not have synced yet, and this device's automatic updates don't select a version for the group meanwhile. Wait for sync, or have an Admin select an available beta or stable version with `activate ... --group`. Reloading an unchanged release does not repair the group selection. See [System: Packages](../System/Packages.md).

**Updates in Personal.** If you've added the app to Personal, you can get newer signed releases from any group you belong to, even as a Reader. Keep the app enabled and use **Updates** in Personal to choose which channels and versions to follow.

Personal accepts beta and stable releases from the same publisher. Your current version keeps running while the update downloads. If it misses a release, the next one brings it up to date.

To stay on your current version, set **Update by itself** to **Never** in Personal and turn off **Different settings on this device** on each of your devices. Choosing **Never** on just one device isn't enough.

If you're an Admin in another group, that group can also receive the release. Its own update settings decide when to switch. See [Development and production groups](./development-and-production#how-a-stable-release-reaches-production).

## Old versions are deleted

Peers doesn't keep every version of a package. In each group, and in your personal space, it keeps:

- the version the group runs;
- versions created in the last 7 days;
- for beta and for stable, the newest version, the last one of the previous minor (0.4.9 when 0.5.x
  is the newest) and the last one of the previous major;
- versions an admin marked **Keep** in **Versions**;
- dev versions.

Any other version is marked for deletion, and an admin's device deletes it 7 days later.
**Versions** shows the date. To stop it, an admin chooses **Keep** or makes that version the
group's. Admins can also delete a version by hand at any time.

If one of your devices runs a version that's marked, for example because you pinned it there, you
get a notification with the date. Once that version is deleted, the device is no longer pinned: it
runs the group's version, and updates by its own settings if it has any.

## Signed publish artifacts (local)

Use the local-only System Desktop Tools v1 member `publish-package` to build distributable files **on disk** after you have a signing key and built bundles:

```bash
peers tools run publish-package '{"name":"Groceries","versionTag":"beta"}'
```

This writes (by default under `<packageLocalPath>/dist/publish/`):

- A signed `.peers-pkg.tar.gz` containing the three bundles plus metadata
- A `latest-<tag>.json` pointer with version, hashes, and author signature

**Verification expectations before you trust an artifact:**

- Bundle file hashes in the pointer/payload match the files inside the tarball
- `packageAuthorSignature` verifies against `Packages.publishPublicKey`
- Semver in the pointer is what you intend to publish (remote auto-activation requires a **newer** semver than the installed follow candidate)

The Electron resolver binds publication to `dataContext.userContext`, uses the
existing Self-level admission, and retains catalog ID `000peers0tool000publishpk`.
Headless hosts list its catalog row but cannot execute it. Its six string inputs
(`packageId`, `name`, `localPath`, `versionTag`, `version`, `outputDir`) are optional
in the public shape; the implementation requires either `packageId` or `name`.

**Upload / hosting is a separate step.** `publish-package` does not push to S3 or your `updateUrl`. Point `Packages.updateUrl` at a host only after you have uploaded the tarball and pointer yourself (or via your release tooling).

A version you already promoted doesn't need building again: System Packages `exportPackageVersion` returns the same two files for it, with the signature it got when it was promoted, so what you publish is exactly what you tried.

Peers looks for a newer version at each package's `updateUrl` a minute after it starts and every six hours after that, on the devices of the group's admins.

### Permissions

| Action | Typical role |
|--------|----------------|
| List packages, read versions and runtime state | Reader |
| Create / update dev versions (disk reload) | Writer |
| Import, create, clone, install, or uninstall a package | Admin |
| Promote to beta or stable | Admin |
| Activate beta/stable for the group | Admin |
| Activate dev or use device override | Local device choice |
| Pin a device | Local device choice |

Personal space (no group) bypasses group role checks for your own packages. These are the
[System Packages](../System/Packages.md#system-packages-contract) access levels; the UI and
`peers packages` both go through them.

## The package's page

Open a package from **Packages** to see its page. **‹ Packages** at the top goes back to the list.

The header shows the version selected on this device, its tag (dev, beta or stable), **this device**
when that isn't the group's version, and whether the package runs here. Its button is the main
thing to do, when there is one:

- **Update to v…** when a newer release is out on the channel the package follows. It selects
  that release under the activation rules above.
- **Use release v…** when this device runs a dev version and the group runs a release. This
  device goes back to following the group.

**⋯** holds the rest: **Use dev version** (on a release, when a dev version exists; this device
only), **Reload**, **Make remote** (for a package without a source repository) and
**Uninstall**. The Packages list shows the same facts as badges; acting on them is on the page.

Below the header, a package that is waiting, failed to load, or whose worker failed says why, and
so does each background job that keeps failing, with its last error.
If an update waits or fails and an earlier version keeps running, you can see that version there.

The tabs are:

- **About** — the package's description (from its README), its **Name**, the **Local folder** it's
  built from on this computer (this device's own; ↗ opens it in VS Code if you have it, or in
  your file manager), its **Source** and its **Update address**: the base URL where admin devices
  check for new signed releases (`<address>/latest-<tag>.json`); see
  [Package lifecycle design](../Roadmap/package-lifecycle) for publishing. **Save** keeps a
  changed name or update address and **Cancel** puts them back. Below them: the network hosts it
  may reach, its widgets, the microphone, its background jobs (what each does and where it
  stands on this device) and what it may do for you.
- **Versions** — every version with its hash and tag: **Activate**, **Promote**, **Keep** and the
  rest. [Old versions are deleted](#old-versions-are-deleted) unless an admin keeps them.
- **Updates** — the group's settings, which an admin device acts on for everyone:
  - **Follow**: choose **Stable and beta** to take betas, or **Stable** for stable releases
    only. If you choose **Stable** while the group runs a beta, it keeps that beta until a newer
    stable release arrives. To switch now, use an admin device following the group and choose
    **Activate** on a stable release in **Versions**. With no Follow choice saved, a group on
    stable takes stable releases. On a beta, **Follow** shows **Only beta, like the version it
    runs**. On a dev version, the group takes no releases automatically.
  - **Update by itself**: **Every new version**, **Minor versions** (0.4.x → 0.5),
    **Patches only** (0.4.1 → 0.4.2) or **Never** (pinned to the version it runs).
  - **Different settings on this device**: on, this device has its own Follow and Update by
    itself, and its updates and beta or stable activations move only this device.
- **Folders** — the folders on this computer the package may use
  ([Local folders](../System/Local-Folders.md)).

Pinned devices keep their active version even when new stable or beta versions sync in, or the
group selects another version, until that version is [deleted](#old-versions-are-deleted). A device
that ran the group's version when you pinned it goes back to following the group once you remove
the pin. It moves to the group's version the next time Peers starts, or when a change to the
package syncs.

## Multi-device testing

To test with other devices before a stable release:

1. Promote your build to **beta** in Versions.
2. On each tester device, set **Follow** to **Stable and beta** on the package's **Updates** tab (with **Different settings on this device** for that device alone) if you want automatic beta upgrades, or **Activate** the beta version manually.
3. Dev versions remain available for manual activation on any device but never auto-activate elsewhere.

## Contracts and stable releases

Contract maturity follows the package channel. New contract shapes can evolve freely in **dev** and **beta** builds. Stable releases freeze their provided contract versions when loaded. Use the source-controlled guard below to catch incompatible changes before releasing them.

If you need to extend a **frozen** contract after stable, increment the contract version and keep
serving the old version's consumers: list it in **`alsoImplements`** when the new shape satisfies
it (`alsoImplements: [1]`), or provide both versions explicitly. See
[Package contracts](./contracts#evolving-stable-contracts-with-alsoimplements).

### Freeze your contracts before a stable release

A stable release freezes every contract version it provides. Record them in your package, so a
later build can't change one by accident.

**A freeze can't be undone.** Run it only as part of a stable release. Until then (in development
or beta), change your contracts in place: keep each addition optional so existing callers keep
working, with no new version and no `alsoImplements`. Agents working on your package shouldn't run
it unless you ask.

Before you promote a version to stable, run this in the package:

```bash
npx peers-package contract freeze
```

It writes `frozen-contracts.json` at the package root: each contract version the package
provides, its shape, and the package version that froze it. Commit it with the release, and leave
it as written: the file is generated, so the template's `biome.json` leaves it out of Biome (add
`"!frozen-contracts.json"` to `files.includes` in a package made before that). From then on:

- `peers-package build` fails when the build would change a frozen version's shape, and names the
  table, tool, observable, or event that changed. New descriptions are fine, and so is a tool's
  `remoteAccessLevel`.
- `npx peers-package contract freeze --check` compares against the recorded versions without
  writing anything, for a test or CI. It passes if no file exists; run `freeze` to record a release.
- At the next stable release, `freeze` adds the contract versions that release introduced and
  keeps the rest. If a frozen version changed, it writes nothing and fails.

Malformed contract definitions and duplicate contract identities fail the check and cannot be frozen.
The check also compares shapes carried by `alsoImplements` against previously frozen versions.

To change a frozen contract, declare a new version, with `alsoImplements` naming the frozen one
when the change is backwards compatible. A package may stop serving a frozen version, neither
providing it nor listing it in `alsoImplements`; the check notes it, since that version's
consumers lose this provider. To check the exact artifact you intend to release, build it with
`peers-package build`, then run
`npx peers-package contract freeze --check --bundle dist/package.bundle.js`. The check reads
the generated manifest without running the provider code. Bundle paths are relative to your
current directory, even with `--root`.

## Related

- [Development and production groups](./development-and-production) — separate test data, release propagation, and current setup limits
- [Getting started](./getting-started) — isolated package structure and build basics
- [Package contracts](./contracts) — versioned interfaces, validation, `alsoImplements`
- [Package lifecycle design](../Roadmap/package-lifecycle) — design doc, shipped vs planned work
- [Variables (pvars)](../System/Variables) — `groupDeviceVar` and other persistent variable scopes
