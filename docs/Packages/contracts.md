---
sidebar_position: 3
title: Package contracts
---

# Package contracts

**Package contracts** define **stable, versioned interfaces** (tables, tools, observables, and events) that packages can depend on instead of hard-coded table or tool IDs. Multiple packages can **provide** the same contract; one of them is the group's **active provider**: the one installed in the group first, so installing another provider never takes a contract over (a way to choose it is planned). Each device decides from when it first saw each provider; a device that gets both at once, such as a new device, always picks the same one, though not necessarily the one older devices use. Consumers declare what they **consume**; the runtime resolves those declarations to the active implementation.

This page is about API contracts. A package's UI that other packages' screens embed has a
contract of its own, kept apart from its API: see [UI contracts](./ui-contracts).

Declare packages with `definePackage` from `@peers-app/peers-sdk/define` and build them
with `peers-package build`. Peers reads the generated declarations at install time, so
contracts are discoverable before the package's worker starts. See
[Declaring a package](./declaring-a-package) for the complete authoring guide.

Built-in system contracts are available alongside package contracts. [System Local
Folders](../System/Local-Folders.md) is local-only; [System Packages](../System/Packages.md)
provides package administration, including from another device when this device trusts it
as Self.

## Core components

| Piece | Role |
| --- | --- |
| **`definePackage`** | Lists the contracts the package provides and consumes, plus navigation, network access, and lifecycle hooks. |
| **`defineContract`** | Groups tables, tools, observables, and events into a versioned interface. Provide it with `pkg.provides(...)`. |
| **`declareContract` / `implementContract`** | Declare an interface other packages implement, then supply its handlers and observable sources. |
| **`contractRef`** | Gives provider code a typed client for a contract, bound to a handler's `ctx`. |
| **`hostContract`** | Gives a screen or widget a typed client, with subscriptions and reconnect handling. |
| **`peers-package`** | Builds the manifest and worker code, validates declarations, and checks frozen contract versions. |

## Declaring a consumed contract

Create a reference to the contract and list it with `pkg.consumes(...)`. Use the reference
from a handler with that call's `ctx`:

```ts
import { contractRef, definePackage } from "@peers-app/peers-sdk/define";
import type { Tasks } from "./contracts/tasks";

const TasksRef = contractRef<typeof Tasks>(tasksContractId, 1);

export default definePackage((pkg) => {
  // Package identity and provided contracts …
  pkg.consumes(TasksRef, {
    providerPackageIds: [preferredTasksPackageId],
    fallbackToDefaultProvider: true,
  });
});

// Inside a tool handler:
const rows = await TasksRef(ctx).tables.Tasks.list({}, { pageSize: 20 });
```

A declaration from `declareContract` is already a reference. To get one from a running Peers,
run this in your package folder (add `-c <groupId>` for a group):

```bash
peers contracts add <contractId>@<version>
```

It writes `src/contracts/<name>.v<version>.ts`. Check the file in; use `--check` to verify it
without writing. Offline, use `peers-package contract add <module#export|bundle|json>`.
The same contract produces the same file whichever route you use.
See [declaration options](./declaring-a-package#getting-a-declaration-you-dont-have).

- `{ optional: true }` marks a dependency your package can work without. Calls to it fail
  while no package provides it.
- Without `optional`, the contract is **required**: your package doesn't start until a package
  that provides it is running in the same group. See [Required contracts](#required-contracts).
- `providerPackageIds` selects the first listed package registered for that contract version.
  `fallbackToDefaultProvider: true` permits the active provider when none of those packages
  provides it. Without a provider list, calls use the active provider.
- Calls to a contract the package itself provides use that package.
- Supported calls can select a `providerPackageId`, which must be in `providerPackageIds`
  when that list is nonempty, even if fallback is enabled.
  See [Calling every provider](./declaring-a-package#calling-every-provider-of-a-contract).

### Required contracts

Require a contract only when your package can't do its main job without it, and make the other
links optional. A package depends on a contract, not on a package: any package that provides that
contract version meets the requirement, including one that serves a newer version and also
implements yours with [`alsoImplements`](#evolving-stable-contracts-with-alsoimplements). With
`providerPackageIds` and no `fallbackToDefaultProvider`, only the packages you list meet it.

What to expect:

- **Each group, and Personal, is checked on its own.** A requirement is met only by a provider
  running in the same group as your package: a provider in Personal doesn't meet it for a group,
  and one in another group doesn't either.
- **Installing never fails for a missing provider.** If no package running in the group provides
  a contract your package requires, your package is installed but **waits**. Its tools don't run,
  its background work doesn't start, and its screens don't open: opening one shows why it waits
  instead (its routes still load, so the app can be opened to see that). Its own contracts aren't
  served either, so a package that requires one of them waits too.
- **People see why.** The Apps screen marks the app as waiting. Opening it shows a Peers screen
  that names the contract it needs, says why it can't start, and lists the packages that
  provide it: ones installed in the group but not running, and ones from the user's other groups,
  which an admin can add from there. Adding a provider also adds what that provider requires,
  when one of their groups has it. `peers packages` lists the package as `waiting for <contract>`,
  and `peers packages get <packageId>` prints what provides it, with the command to install each.
- **It starts by itself** as soon as a provider is running in the group: added on this device,
  arriving from another device, or turned back on. No reload or restart is needed.
- **If the provider goes away** (removed, turned off, or updated to a version that drops the
  contract), your package stops and waits again, and starts when a provider is back.
- **A new version that adds a requirement** doesn't replace the version that's running: the older
  version keeps serving, with its own screens, until the new one can start. After a restart only
  the selected version runs, so it waits.
- **Data isn't affected.** Your tables keep syncing between devices while the package waits, and
  its rows stay mentionable.
- **Contracts Peers provides never make a package wait.** If a device doesn't serve one (System
  Local Folders on the web app, for example), your package runs there and calls to it fail;
  `peers packages get` lists it as `Not served here`.
- **Don't require each other.** Two packages that require each other's contracts can never start.
  The waiting screen says so; make one of the links optional.

### Declaring a remote contract

Declare a contract with `pkg.consumes(...)` when calling another package's tools on another
device. Mark it `{ optional: true }` unless your package also needs a provider on this device: a
required contract keeps your package waiting until one runs in its group here. Your own
provided contracts are available too. From a handler, call
`ctx.callRemoteTool(contractId, version, deviceId, toolName, args)`; the target device
selects its provider and authorizes the call. See
[Remote tool calls across devices](#remote-tool-calls-across-devices).

## Contract lifecycle and promotion

Contract maturity is **coupled to the package lifecycle**. Developers do not set `devTag` in code — the platform manages it:

- **Dev package versions**: new contracts are mutable. A version already frozen in the registry cannot be reopened as dev; use a new contract version for a changed shape.
- **Beta package versions**: same as dev — contracts can still evolve during testing.
- **Stable package versions**: packages freeze every contract version they provide when loaded. Run the [build-time guard](./package-lifecycle#freeze-your-contracts-before-a-stable-release) before releasing them too.

The lifecycle is one-way: once a contract version is frozen (stable), it **cannot** be re-registered as dev. A dev or beta package that provides a frozen version registers it as the frozen version. That's the usual case for a beta package implementing a contract another package released as stable, such as a beta voice skill. Its definition must match the frozen shape; a changed shape fails to load and needs a new contract version. This doesn't depend on the order packages load in.

A frozen version's shape can't change, but its descriptions can: reword a tool's `usageDescription` or any `description` to clarify usage or point callers at a newer version. A tool's `remoteAccessLevel` is policy, not shape, so it can change too. Run `npx peers-package contract freeze` before a stable release, so your build refuses a change to a frozen version ([Package lifecycle](./package-lifecycle#freeze-your-contracts-before-a-stable-release)). Reordering members or fields doesn't need a new contract version either, though a table still raises its own `versionNumber` whenever its field list changes, order included. Adding the [richer schema keys](./declaring-a-package#schemas-in-the-manifest) when rebuilding a provider preserves compatibility with the same frozen version. A rebuild that also changes a field's type or whether it is optional needs a new version: for example, a field declared `.optional().nullable()`, which SDKs before this release marked required.

Reloading a changed dev/beta build restarts its worker and updates its contract shape.
An already-frozen definition cannot be reopened as mutable.

### Evolving stable contracts with `alsoImplements`

When a frozen contract needs a backwards-compatible change, such as a new optional input,
**increment the version number** and list the older versions it still serves in
`alsoImplements`. One set of handlers then answers every one of them:

```ts
export const Notes = defineContract({
  contractId,
  version: 3,
  name: "Notes",
  tools: [add, list],
  alsoImplements: [1, 2], // v1's and v2's consumers are served by v3's handlers
});
```

- An older version is named by its number. The build reads its shape from the package's
  `frozen-contracts.json`, so it has to have been frozen by a stable release
  ([Package lifecycle](./package-lifecycle#freeze-your-contracts-before-a-stable-release)). A
  version that was never released stable can simply change, and should: while your package is in
  development or beta, add to its contract in place instead of making a new version. Don't freeze
  a version just to name it here. A group may still run an older provider, which drops an input
  field it doesn't know, so never let a new field choose which record a tool writes.
- The new version has to satisfy each one, which the build checks. Every older tool, table,
  observable, and event exists with a compatible shape: an input may become optional or gain
  optional fields, and an output or event may gain fields. Required outputs and event payload
  fields stay required; table fields keep their optionality. Nested fields and enum values
  aren't checked for compatibility yet, so keep those compatible yourself.
- Callers can use only the members their version declares. If v2 adds a table, v1 callers
  can't read or write its rows or subscribe to its `dataChanged` event. They also can't use
  observables or events added in v2. An observable that v2 makes writable stays read-only through v1.
- The list doesn't chain: v3 names every older version it still serves. Drop a number to stop
  serving it.
- An older version's callers run the new version's tools under the new version's policy: its
  `accessLevel` and `remoteAccessLevel` decide who may call each tool, whichever version the
  caller names. The older release's settings no longer apply.
- The manifest carries each older version's shape, so a device can serve its consumers after a
  restart, even when nothing else provides that version.
- `implementContract(declaration, { ..., alsoImplements: [1] })` works the same way, and another
  contract can be named by its declaration (from `declareContract` or `peers-package contract
  add`) instead of a number.
- Hosts released before `alsoImplements` came to `/define` don't install a package that uses it.

When an older version needs different behavior, or the change isn't backwards compatible, provide
the older version as its own contract with `pkg.provides`, with handlers that call shared code.

### Exposing contracts through a hub's contract

When a package implements a hub's contract, its `implementContract` declaration can list
other contracts it provides in `exposes`. Consumers of the hub's contract can then call
those contracts' tools on that provider. Each tool still checks the caller's access.
See [Exposing your contracts through a hub's
contract](./declaring-a-package#exposing-your-contracts-through-a-hubs-contract).

## Tools in contracts

Define each tool with `defineTool` from `@peers-app/peers-sdk/define`: its name, description,
access level, input and output schemas, and handler. List it in `defineContract`'s `tools`
and provide that contract with `pkg.provides(...)`. The build derives the manifest's fields
from your schemas; the handler and its public shape stay together.

The Runtime checks input fields before a call reaches your code, and the package parses the
input with its Zod schema before invoking the handler. A rejected call reports the invalid
fields to the caller. Keep the schemas compatible with every contract version the package
serves. See [Tools](./declaring-a-package#tools) for authoring and
[Tools and access](../System/Tools) for permissions.

### Naming tools and contracts {#naming}

Agents, the CLI and Voice Hub find a tool by its name and description, and code calls it as
`consumer.tools.<name>(...)`. Name tools the way every package does, so they're easy to find and
type:

- **Tool names are camelCase, verb first:** `listTasks`, `getTask`, `createTask`. Use letters and
  digits only, with no hyphens or underscores, and keep names to 64 characters, the most a model
  accepts. A camelCase name is also a JavaScript identifier, and it matches the argument and field
  names beside it: `consumer.tools.getTask({ taskId })`.
- **Use the standard verbs** for the common operations. Other verbs are fine for other actions,
  such as `completeTask`, `sendMessage` or `logTime`.

  | Verb | For | Example |
  | --- | --- | --- |
  | `list` | rows that match a status or filter | `listTasks` |
  | `find` | rows that match words a person would say | `findTasks` |
  | `get` | one row, by its id | `getTask` |
  | `create`, `update`, `delete` | changing rows | `createTask`, `updateTask`, `deleteTasks` |

- **Name the thing the tool works on,** in the plural when it takes or returns several:
  `deleteTasks`, `listEvents`. A bare verb is fine when the contract has only one kind of thing,
  as with News' `refresh`.
- **Don't prefix the app's name.** Callers see a tool together with its contract and app
  ("Notes › findNotes"), so `notesFind` would say "notes" twice. Names must be unique within a
  contract.
- **Name a contract for what it gives a person,** as a short noun: "Task List", not "Tasks
  Screen API". Agents see that name beside the contract's tools. It should still read as an
  identifier with the spaces removed (`TaskList`).
- **Start a description with what the tool does,** then what it matches on, what's required,
  the defaults, and what it leaves alone: "Find tasks by words in their title or details… This
  doesn't change them." The description is all an agent knows about the tool.
- **Keep plumbing out of sight.** Mark a tool that only your package's own code calls
  `private: true`. It's left out of the contract, so agents, the CLI and other packages never see
  it, and it refuses every other caller, your screen included. A public tool that only
  something else calls for you, such as a tick the scheduler wakes, still gets a plain name. Its
  description says who calls it ("Mirror's scheduler calls this; it isn't for people or
  agents.") so an agent doesn't pick it.

A tool's name is part of its contract's shape and its catalog ID. A version that isn't frozen
can rename a tool in place, but everything that calls it by the old name breaks: other packages,
Voice Hub skills and scripts. Update those in the same release. A frozen version keeps its names,
so rename in a new version that lists the old one in `alsoImplements`
([Evolving stable contracts](#evolving-stable-contracts-with-alsoimplements)). Some of Peers' own
packages still use hyphenated names (`list-tasks`), and they're being renamed to this convention.

### Context-bound tool providers

A tool handler receives `(args, ctx)`. Use that `ctx` with the package's table and contract
handles, so each operation stays bound to the current call and data context. Keep it with
that call; don't save one caller's context for use by another. The same package installed
in two groups has separate workers and group data.

For a contract declared elsewhere, supply handlers with
[`implementContract`](./declaring-a-package#declaring-a-contract-other-packages-implement).
The build checks that every declared member is implemented.

### Runtime-owned tool identity

Peers adds public contract tools to its permanent `Tools` catalog from their declarations,
without starting package workers. Authors name contract members; they don't allocate tool
catalog IDs. Each `(contractId, version, toolName)` has a deterministic ID or reviewed
historical aliases. Provider selection does not change those IDs. Generate new contract
IDs once with `newid()` and keep them in source.

`alsoImplements` keeps older versions' catalog identities, without exposing newer-only
members through the older version. Catalog rows survive uninstall and member removal;
a row can remain discoverable while its tool is unavailable. The selected provider's
current policy decides whether a caller may run it. See
[Tools identity protocol](../System/Tools#permanent-runtime-catalog).

### Migrating from toolInstances

Replace `toolInstances` assignments with tools declared using `defineTool` and
provided through `definePackage` from `@peers-app/peers-sdk/define`. Rebuild with
`peers-package`. See [Declaring a package](./declaring-a-package).

Host-backed packages (a `definePackage()` from the SDK root, evaluated in the host
process) no longer load, so there's no other way to provide a tool. Update saved tool
references to the contract's catalog IDs; arbitrary `toolId` values
cannot allocate catalog identities. See [Legacy execution removed](../System/Tools.md#legacy-execution-removed).

## Consuming a contract through a proxy

In provider code, use a [contract reference](./declaring-a-package#calling-contracts)
with the current `ctx`. In a screen or widget, use
[`hostContract`](./declaring-a-package#using-the-contract-from-a-ui). Both call the selected
provider's implementation; consumers don't import its handlers or storage.

### Remote tool calls across devices

From a tool handler, call a tool on a contract your package consumes or provides:

```ts
await ctx.callRemoteTool(
  sessionContractId, 1, otherDeviceId, "join", { sessionId },
);
```

The target device selects its active provider. Only tools cross devices through this API;
tables, observables, and event subscriptions remain local.

**How a call travels.** A call goes over the direct connection to the target device when one
exists, and through the Peers mesh otherwise, relayed by other devices. A relayed call is
refused with `Payload Too Large` when its encoded request exceeds 64 KB, so keep the arguments
of a call that may be relayed small and put bulk data in results. Each call picks its route
when it starts. A direct connection from another account than the one your device list or the
group's names for the target isn't used, even if it gives the target's device ID.

**Asking for a direct connection.** Calls never open connections themselves. Before a run of
calls that moves a lot of data, ask for one:

```ts
const direct = await ctx.connectToDevice(holderDeviceId);
// true: calls to holderDeviceId now go over a direct connection.
// false: they go through the mesh; size them for it.
```

It resolves `true` once a direct connection exists, waiting up to about 15 seconds, and `false`
when no direct connection is available. It never throws for an unreachable device. Only
devices in your package's data context answer. A direct connection can still drop later; calls
then go through the mesh again.

**Deadlines and failures.** Remote calls have a 30-second round-trip deadline, even if the
target tool declares a longer `timeoutMs`. If the connection carrying a call drops, the call
fails at once with `connection has been closed`; your next call takes whatever route is left.
The same happens when Peers replaces a direct WebRTC connection with a faster WebSocket.
A timeout or dropped connection doesn't prove the tool made no changes. A mesh call that fails
with `Device <id> may have received the contract call, but its reply was lost` reached the
device and may have run. Calls that may already have run aren't automatically retried.

**Binary data.** Pass binary arguments and results as a `Uint8Array`. The receiving package gets
its own copy.

**Opting a tool in.** Set `remoteAccessLevel` in `defineTool` to allow callers from other
accounts in a shared group. Both it and the tool's ordinary `accessLevel` must admit the
caller. For example, `accessLevel: AccessLevel.Reader` and
`remoteAccessLevel: AccessLevel.Writer` let group Writers call from another device.
Omit `remoteAccessLevel` to deny other accounts unless they are Self-trusted.

**Taking mail from other people.** A remote call needs a shared group and both people online.
To let people you share no group with reach a tool, or to reach someone whose devices are
offline, mark the tool with `mail` and send it calls through [System Mail](../System/Mail.md):
they wait until one of the recipient's devices can be reached, then run there as a call from
the sender. `mail` is policy, like `remoteAccessLevel`, so it can change on a frozen version.

**Who may call.** The receiving device verifies the caller's identity and authorizes every call:

1. The caller's signing and box keys must match a valid, known, self-signed user record.
2. The provider's own account, or an account granted exact `TrustLevel.Self` in its personal
   context, keeps full access. `remoteAccessLevel` does not restrict Self.
3. Other verified callers must name a shared group. Their role must be above None and meet
   both access levels on the selected provider's tool. The package must be loaded in that group.

Packages cannot call system contracts on another device. The user's own UI and CLI calls
can reach remote system contracts where those contracts permit it. Update both devices when
your handler or isolated screen calls a tool on a target device. The target then treats the
call as your package's, at the sending user's role, and applies its own limits on that
contract. With an older version on either device, the target treats the call as the sending
user's own. A tool called through System Mail runs as the person who sent the mail. See
[Trust](../System/Trust.md).

### Local UI-to-host contracts

Use `hostContract<typeof Contract>(contractId, version)` from `@peers-app/peers-sdk` in a
screen or widget. Import the contract with `import type` so its handlers stay out of the UI
bundle. The client follows the active group, or the group its `dataContextId` option names
([Screens that show any group](./declaring-a-package#screens-that-show-any-group)), waits for
a connection, and reattaches
subscriptions after reconnecting. `useRows` and `useTool` from `@peers-app/peers-ui` keep
React views current. Tests can use `mockHostContract` from `@peers-app/peers-sdk/testing`.

A screen can call the contracts its package provides or consumes. When a screen calls as its
package, it uses the signed-in user's role and has the same consume limits on another
package's tools as its worker. Peers currently has no setting for these limits.
On this device the screen calls System Mentions, System Groups, System Contract Catalog and
System Files as the user. Omit the target device for these four. Without a declaration,
an isolated screen has read-only access to Peers' built-in providers for all four. Declaring
System Groups still gives the screen only read access to Peers' group looks. See
[Isolated screens](./isolated-screens) and
[Using the contract from a UI](./declaring-a-package#using-the-contract-from-a-ui).

### Device connections

Peers verifies device identities and applies the receiving device's trust and group roles
before running a contract call. Lowering trust ends affected subscriptions and causes
later calls to be checked again. An unavailable device produces an error; a connection
failure does not prove that a tool made no changes, so check its result before retrying
an operation with side effects.

### Table-call boundary

A table on a contract is the contract's basic API for its data. It exposes `get`, `list`,
`count`, `findOne`, `save`, and `delete`, plus `dataChanged` subscriptions: reads and
`dataChanged` at Reader, `save` and `delete` at Writer, checked before the call reaches the
package. Each call runs through the providing package's table class. With `@tableMethod` on that
class, a package changes a method's level, hides one, or adds one of its own
([Who can call a table's methods](./declaring-a-package#table-method-access)). A method the
package adds is part of the contract; levels and hidden methods are its policy, as a tool's level
is. Private tables and the class's other methods aren't exposed. Use a contract tool for an
operation that spans tables or reaches outside the table. See
[Overriding table methods](./declaring-a-package#overriding-table-methods).

### Observables and events

Define observables with `defineObservable`, backed by a package variable or an in-memory
source. Consumers need Reader to get the value or subscribe to changes. Writing requires
Writer and an observable declared `writable`. A package capped at Reader can read the
value but can't change it, even when the person using it is a Writer.

Peers checks access before starting the provider's worker or serving the call itself.
The worker serves in-memory observables. For a package variable, Peers can read the
value, send changes and write plain values without starting the worker unless the
observable says `viaWorker`
([Calls Peers serves without the worker](./declaring-a-package#calls-peers-serves-without-the-worker)).
In a UI, use `useObservable` and wait for the observable's `loadingPromise` when the initial
value matters. Provider code reads or writes through `Contract(ctx).observables.name.get()`
or `.set(value)`. That call is checked like a consumer's, with the level of whoever started
it, so a tool a Reader runs can't `.set` this way. To change the value no matter who
started the tool, write the observable's source: the package variable or the in-memory
observable.

Define events with `defineEvent` and emit them with the event's `emit(payload)`. Events
have no replay: subscribers receive only events emitted while subscribed. Store durable
state in a table or variable. Table `dataChanged` reports writes made through the contract,
by the package itself, or by device sync. Events and table notifications remain local to
the device; remote tool calls do not carry subscriptions.

## Permission and transport limits

Cross-device access has two tiers. The broad tier is an identity-equivalent **Self**
grant: authorization uses the provider's personal `UserTrustLevels` table, not a trust row
supplied by the caller or a shared group. The provider's own account is implicitly Self. A
different account must have an explicit personal-context row whose value is exactly
`TrustLevel.Self`; `Trusted` and every lower level get no Self access. The narrow tier is
per-tool: a verified member of a shared group may run a tool that the provider's contract
marks with `remoteAccessLevel` at or below the member's role, and nothing else. See
[Remote tool calls](#remote-tool-calls-across-devices).

User ID alone is insufficient. The verified connection's signing and box keys must match a
valid self-signed `Users` record in data already known to the provider. Missing identities,
unsigned discovery stubs, malformed signatures, and key mismatches fail closed. A known
user's key mismatch is also rejected during the connection trust handshake even when the
device itself is new.

**Self grants full remote contract access.** After authorization, an omitted data context
selects the provider user's personal context and an explicit `dataContextId` retains its
existing behavior. Therefore Self can reach every contract and data context available to
the provider process; it is not limited to the context containing the trust row. Assign it
only to an identity that should have the same control as the local user. Lowering the trust
level resets every provider route for that connection, disposes live subscriptions, and
causes subsequent calls to re-evaluate and fail.

Granular per-package UI permissions and remote subscriptions remain deferred. Desktop,
headless and the PWA limit values crossing a package's worker boundary to 16 MB.

## Isolated contract packages (desktop, headless and PWA) {#isolated-contract-packages-electron}

Packages declared with `definePackage` and built with `peers-package build` run in supervised
workers on Electron, headless and the PWA. Peers reads the generated manifest without executing the
package, then starts its code when a contract is first used. The build selects guest API 3;
authors don't set a guest API version.

:::note Migrating older packages
Older formats are no longer supported. Peers refuses them at install, update, and load
with “Rebuild it with peers-package”. Use `definePackage` from `@peers-app/peers-sdk/define`
and rebuild with `peers-package`. See [Rebuilding old bundles](./package-lifecycle#rebuilding-old-bundles).
If a package needs a newer version of Peers, update Peers to use it.
:::

- **Isolation.** The default `pkg.executionMode` is `"sandbox"`: no ambient filesystem,
  subprocess, or network access. Use declared contracts such as [System HTTP](../System/HTTP)
  for those capabilities. `"privileged"` runs trusted package code in its own Node process
  with the user's OS access. It keeps contract permission checks, but direct OS access
  bypasses sandbox confinement. See [Provider execution modes](./getting-started#provider-execution-modes).
  Routes and UI gain no Node access. The PWA runs sandbox providers; privileged providers
  show “This package runs only on desktop or headless”. On the PWA, System HTTP reaches only
  sites that accept requests from a browser ([details](../System/HTTP#in-a-browser)).
- **Lazy startup.** Installation registers contracts, tables, and tool catalog entries
  without starting a worker. The first call that needs the package's code starts it: a tool
  call, an in-memory observable, an event subscription, or a table call the table's class
  changes. Reads of a table whose class doesn't change them (and its subscriptions), reads of a
  package variable's observable, and writes whose schema the manifest describes exactly don't:
  Peers serves those itself
  ([Calls Peers serves without the worker](./declaring-a-package#calls-peers-serves-without-the-worker)).
  Each package has a separate worker per data context.
  Loading a screen alone doesn't start its provider; a contract call from that screen does,
  unless it's one of those calls Peers serves itself.
  A package with only screens and no runtime work runs no worker and loads even on a host
  with no isolated runtime. Each start logs one `worker.start` line when it ends. Run
  `peers logs --event worker.start -q <packageId> --full` to see what started your package's
  worker and how long it took to reach
  [each phase](../System/Telemetry#metrics-peers-keeps) (`workers.start.ms`). The `ready` time
  includes your `onStart` hooks. If startup fails, the line includes up to 200 characters of
  the error's first line. Add `--device <deviceId>` to read another device's logs.
- **PWA lifetime.** Packages run while the app is open. A frozen page pauses work; it resumes
  with the page. System Scheduler runs overdue schedules at startup or when the page resumes.
  Only one tab per account owns the device. See [Using Peers in a browser](../System/Devices#using-peers-in-a-browser).
- **Every member goes through the package.** Consumer table calls run the table's class,
  observables use their declared sources, and subscriptions and notifications pass through
  the provider. If its worker cannot start, those calls fail. Calls the package's code wouldn't
  change are the exception: Peers serves them the same way without the worker, and they work
  even when it can't start. A package can keep them in its worker with `defineTable({ viaWorker })`,
  or `defineObservable({ viaWorker })` for an observable.
  The package's own storage operations and device sync don't invoke consumer table overrides.
  See [Every call goes through the package](./declaring-a-package#every-call-goes-through-the-package).
  An older Peers refuses a manifest with `viaWorker`, so update Peers on your devices before
  you install a package rebuilt with an SDK that records it.
- **Concurrent calls.** Calls and event callbacks can overlap. Serialize changes that read
  shared state and then write it back, using a queue per record or per package. Time in the
  queue counts against the tool's deadline. Don't hold a queue while calling a contract
  that may call back into the same queue.
- **Deadlines and restarts.** Startup has a 30-second deadline; tool calls default to
  30 seconds and can declare `timeoutMs` up to 120 seconds. A timed-out call fails while its
  handler, timers, and module state can keep running. Later calls to other contracts from
  that expired call are denied, but writes to the package's own state can continue. A stuck
  or crashed worker is stopped, and a later call starts a fresh one. For longer work a call
  starts, return an ID for it at once, record progress in a table, and provide a cancel tool.
  For work that keeps going while Peers runs, declare a [job](./declaring-a-package#jobs): it
  has no deadline.
  Check `ctx.signal?.aborted` in long-running work. The signal aborts at the call's deadline
  or when Peers asks the worker to stop, whichever comes first. At a stop, running calls have
  up to 3 seconds to save progress and return before `onStop`. They can still use System
  Scheduler during that grace period. Their usual permissions and deadlines still apply
  ([Stopping on time](./declaring-a-package#ctx-signal)). Leaving or turning off a group
  gives no grace period: its packages' calls to Peers stop working at once.
- **Owned state.** Use `defineTable` for tables and the `/define` variable helpers for
  persistent values. Tables stay private unless listed on a provided contract. Package
  variables are private; expose an observable to share a value. `localOnly: true` on a
  table keeps its rows on each device ([Local-only tables](../System/Tables#local-only-tables)).
  In-memory observable values reset when the worker restarts; stored values survive.
- **Background work.** Use `pkg.onStart` for startup and `pkg.onStop` for cleanup. Startup
  hooks finish before calls run, so handle optional failures and don't await long-running
  work. Timers can use owned tables, variables, and events while the worker runs. Clear timers
  when the signal from `onStart` aborts. Peers doesn't wait for them. For work that keeps
  going and calls other contracts, declare a [job](./declaring-a-package#jobs). For work at a
  time, such as a timer or a daily refresh, use [System Scheduler](../System/Scheduler).
  A stored-value change alone doesn't start a dormant worker to run a variable watcher. See
  [Background work](./declaring-a-package#background-work).
- **Subscriptions.** A running package subscribes with `ctx.subscribeConsumedEvent` or
  `ctx.subscribeConsumedTableEvent` for table `dataChanged`, including during `pkg.onStart`.
  A table subscription can take a filter, so only the changes it matches reach the worker
  ([Getting only the changes you show](./declaring-a-package#filtered-subscriptions)).
  Use the `ctx` passed to the callback and return its asynchronous work so its calls finish
  within that delivery. The call that opens a subscription supplies its access. A subscription
  opened outside a call, such as in `pkg.onStart`, uses the signed-in member's access in that
  group when it opens. Its callbacks keep that access, and `ctx.callerUserId` identifies the
  signed-in member. For example, a Reader's startup subscription to a table whose `list`
  needs Admin is refused. A subscription opened as a Reader can't run a Writer tool from
  its callback. Subscriptions don't replay earlier changes. Set them up again on startup
  after a consumer worker stops. A subscription carries on when the providing package is
  updated, or turned off and on again while yours keeps running. Table changes made during
  the switch, and anything sent while the package is off, aren't delivered. When you turn the
  package back on, it can send events from `pkg.onStart` before your subscription resumes.
  An update starts the new version's worker when there's a subscriber to an in-memory
  observable, to a table whose changes Peers doesn't serve without the worker
  ([Calls Peers serves without the worker](./declaring-a-package#calls-peers-serves-without-the-worker)),
  or to an [event that needs the worker](./declaring-a-package#events). That way, values,
  changes and events from `pkg.onStart` or a timer keep arriving without a call. If startup
  fails, subscribers miss in-memory values sent during startup and any events sent then
  that need the worker. Events bound with [`autoEmit`](./declaring-a-package#auto-emit) can
  still arrive.
  A subscription ends with a warning in the log when the package comes back without its
  table or event, or no longer lets the subscriber call the table's `list`. Provider-side
  subscriptions to other contracts' observables aren't supported yet. UI clients can
  subscribe to them.
- **Package updates.** Calls can finish on the old version while it's stopping. If the switch
  interrupts a local contract call, Peers can retry it on the new version. That covers table
  reads (`get`, `list`, `count`, `findOne`), observable reads and calls that hadn't reached
  the old version's code. An interrupted tool call or write that already reached the old
  version fails because it may have acted.
- **Permissions.** Declare every consumed contract and any provider restrictions with
  `pkg.consumes`. Set tool admission with `accessLevel`; declaring a dependency does not
  grant authority above the caller's limits. Owned-state access stays within the package
  and its data context. Secret variables aren't readable by package code; System HTTP can
  inject a declared credential without returning its value. Use `pkg.network` to declare
  allowed HTTPS hosts. See [Tools and access](../System/Tools).
- **Boundary values.** Plain data, `Date`, and `Uint8Array` can cross the worker boundary.
  Functions, unsupported objects, cycles, non-finite numbers, oversized values, and
  excessive nesting are rejected. Observable values must be JSON-compatible.
- **Replacement.** A successful update stops the old worker; a failed replacement keeps
  the previous version running. Package removal and shutdown also stop it. Cleanup hooks
  don't run after a crash or forced kill, so recover persistent jobs on startup if needed.

For declarations and build options, see [Declaring a package](./declaring-a-package).

### Observing lazy worker startup

The `official-packages/isolation-smoke` and `isolation-consumer` packages are e2e
and runtime-test fixtures. Both declare their members in `src/package.ts` with
`@peers-app/peers-sdk/define`; `npm run build` runs `peers-package build` and builds
their renderer bundles.

Isolation Smoke provides contract versions 2–6 under the same contract id.
v4 provides `observeWorker`, backed by a package-private `IsolationSmokeState` table and
`invocationCount` device pvar, plus a public `IsolationSmokeSharedState` table
and writable `sharedInvocationCount` device-variable observable. The private
table and `invocationCount` are reachable only through the tool. v3/v2 remain
tool-only contracts; v5 adds `probeGrant`, `watchGrant`, and `lastFolderEvent`,
consuming System Local Folders v1 through `contractRef`. v6 adds `saveFile` and `readFile`,
which save text as a file and read it back through System Files. v4–v6's `observeWorker`
allows remote group Writers (access level 40); the other tools remain local-only.
Both fixture screens use `hostContract` in the selected context; Smoke's screen calls v5.
To check them manually in a test context:

1. Build and import the package, then select its context. Registration leaves
   its worker dormant until a contract call needs it.
2. Open the package screen. This loads its renderer bundle but does not start its
   provider worker.
3. Click **Call isolated tool**. The host logs `Starting worker …` and
   `Worker ready …`.
4. Click again. The table-persisted, pvar-persisted, and worker-local counts
   increment, showing that the existing worker handled the second call.
5. After a worker restart or package reload, the worker-local count resets to
   one while both persisted counts continue.
6. Click **Increment public state** to update the public table and observable
   through the provider worker. This action also starts the worker if needed:
   table and observable calls run through the package.
7. Import `official-packages/isolation-consumer`; its worker consumes v4 and
   increments the same public values. Private names, guessed physical/system
   names, and undeclared members fail closed. Imported into a context without
   Isolation Smoke, it [waits](#required-contracts) instead: it requires Smoke's v4,
   from Smoke only. It starts by itself once you import Smoke there.

Isolated public tools are indexed in `Tools` while their workers remain dormant.
The screen uses a contract consumer; local `peers tools run <toolId>` also invokes
these tools through the [System Tool Catalog](../System/Tools.md#system-tool-catalog).
The catalog validates the requested version and selects the current provider
without granting additional caller authority.

## Related topics

- **[Getting started](./getting-started)** — package system overview.
- **[Package lifecycle](./package-lifecycle)** — develop, release, and run package versions.
- **[Package lifecycle design](../Roadmap/package-lifecycle)** — design rationale and shipped vs planned work.
- **[System: Tools](../System/Tools)** — tool catalog, access levels, and authority propagation.
- **[System: Tables](../System/Tables)** — storage, local-only tables, and sync.
