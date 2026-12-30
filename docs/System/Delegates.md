---
sidebar_position: 7
---

# System Delegates

A **delegate grant** lets one package act for you in one group, up to a level you choose. With
it, the package can use what your other apps provide, such as Tasks, Calendar and Notes, as
you: their tools, their tables and their vars. It goes through the
[System Tool Catalog](./Tools.md#system-tool-catalog), the same way `peers tools run` does.

Only you turn a grant on or off. A package can ask for one, but it can't give itself one.

## What a grant lets a package do

- **Use what installed packages provide in that group, as you:** run their tools, call their
  tables' methods, and read and write their vars. They see the call as yours: a task the package
  creates is "created by" you.
- **Up to the grant's level:** Read only (Reader), Read and write (Writer), or Admin. A tool or
  table method that needs more than that is refused; reading a var needs Reader, and writing one
  Writer. No grant goes above your own role in the group.
- **No subscriptions or events yet.** A package acting for you reads and writes; it can't
  subscribe to a table's changes, a var or an event as you.
- **Not Peers' own tools.** A grant doesn't reach Peers' own tools, such as signing in, pairing
  devices, installing packages, folders, files and notifications, and it changes nothing about
  them. The one exception is reading which contracts the group has (System Contract Catalog's
  `listContracts` and `getContractDefinition`), which a session needs to move there with
  `use()`. A package uses the system contracts open to packages, such as System Files, System
  Notifications and System Scheduler, as itself, by consuming them. The ones only you may use,
  such as signing in, pairing devices and installing packages, refuse it with or without a grant.
- **Only in work you started on this device.** That covers a call you made from the package's
  screen, and a schedule the package made during such a call. These are refused:
  - the package's own background work;
  - a call another member's device made into it;
  - work that started on another of your devices;
  - the package's code that runs for a subscription, even one made during your call: its
    handler for an event or change, and its code serving another app's subscription. Whatever
    fires it later isn't you.
- **One group, one device.** A grant covers one group (or Personal) on one device. A grant on
  your laptop doesn't apply on your phone, and a grant in Personal doesn't apply in Home: each
  group has its own.
- **Your other groups, for a package in your Personal.** A package installed in your Personal
  can have a grant in any of your groups, so it can act for you there too, under that group's
  grant. A package installed in a group acts for you only in that group: the group's admins
  choose its version, not you alone. See [Your other groups](#your-other-groups).
- **From the next call.** A change, or turning it off, applies from the package's next call.

## Turning it on

Each package that asks gets an **Acts for you** setting:

| Choice | The package may |
|---|---|
| Off | Use only what it could use before: its own data, and the contracts it consumes as itself |
| Read only | Run tools and table methods that need Reader, and read vars |
| Read and write | Run tools and table methods that need Writer or less, and write vars |
| Admin | Run tools and table methods that need Admin or less, for an hour, until tomorrow (midnight), or always |

Admin for a while goes back to the grant's own level when it ends. If you hadn't chosen one,
that's Read and write in your Personal and Read only in a group. The setting says when, for
example "Admin until 3:40 PM, then Read and write", and you can end it early.

You'll find the setting in three places, all showing the same control:

1. **The package's page** in Packages, on its About tab, for the group the Packages screen shows.
   In Personal, your other groups follow, each with its own setting.
2. **After you install it** from this device, if it asks. Peers offers the setting once. A
   package that reaches the device another way, such as by sync, isn't offered there; it can
   ask when you use it.
3. **When the package asks**, for example from a button on its own screen. Peers opens the
   dialog, and only your choice changes the setting.

From the CLI:

```bash
peers delegates                                   # Packages that act for you in Personal, on this device
peers delegates grant Operator --level writer     # Read and write
peers delegates grant Operator --level admin --for 1h -c <groupId>
peers delegates grant Operator --level reader -c <groupId>   # A package in your Personal, in another group
peers delegates revoke Operator
peers delegates --device <deviceId>               # Another of your devices (it trusts you as Self)
```

### Your other groups

A package installed in your Personal, such as Operator, can act for you in your other groups as
well. On its page in Packages, in Personal, **In your other groups** lists each of your groups
with what the package may do there. Every group starts Off. Choose **Change** next to a group to
pick a level for it, with the same choices as above. Each group's setting applies on this device
only, like every grant.

With Home turned on, the package's work can reach Home's apps as you, up to Home's level, and
still can't reach a group you left Off. Text other members wrote in a shared group can try to
steer an assistant, so turn on only the groups you want it to work in, at the level it needs.

## For package authors

### Asking for a grant

Declare the request, and consume the catalog and System Delegates:

```ts
import {
  AccessLevel,
  definePackage,
  SystemDelegates,
  SystemToolCatalog,
} from "@peers-app/peers-sdk/define";

export default definePackage((pkg) => {
  pkg.packageId = packageId;
  pkg.version = version;
  pkg.consumes(SystemToolCatalog);
  pkg.consumes(SystemDelegates);
  pkg.requestsDelegate({
    level: AccessLevel.Writer,
    why: "So Operator can file and update your tasks, notes and events for you.",
  });
});
```

- `level` is Reader, Writer or Admin: the most the package needs. The person can choose less.
- `why` is one sentence, up to 300 characters, shown to the person in the dialog. Say what the
  package will do with it.
- Asking grants nothing. A package that declares a request needs a Peers version that knows it;
  older versions refuse to install the package.

### Using it

```ts
const { grant } = await SystemDelegates(ctx).tools.getGrant();
if (grant) {
  const { tools } = await SystemToolCatalog(ctx).tools.listTools({ limit: 500 });
  const result = await SystemToolCatalog(ctx).tools.invokeTool({ toolId, args });
}
```

- **`listOwnGrants()`** returns the groups the package may act for the person in from this call,
  with each group's `name`: from Personal, every group where it has a grant; from a group, only
  that group. `dataContextId` says which context the call itself runs in. Outside the person's
  own work it lists only the call's own context.
- **`getGrant()`** returns the package's own grant in the group, if any: `level`,
  `effectiveLevel` (the level that applies now), and `raisedLevel` / `raisedUntil` while a raise
  lasts. It also returns the package's `request`, and `userAccessLevel`, the person's own
  level in the group: no grant goes above it. System Delegates' `changed` event tells the
  package when its own grant changes.
- **`listTools`** lists the tools installed packages provide in the group. Each entry's
  `access.allowed` says whether the grant reaches it. Older versions of a contract are listed
  too; choose the newest you understand. Your own package's tools are in the list.
- **`invokeTool`** runs one as the person. A call outside the person's own work, without a
  grant, to a Peers system tool, or above the grant's level is refused with a message that says
  why. A [job](../Packages/declaring-a-package.md#jobs)'s calls are outside the person's own
  work.
- **`requestDelegate()`** opens the Acts for you dialog for the package, from a call the person
  made, such as a button press on its screen. It returns `{ opened: true }` at once, or
  `{ opened: false, reason: "busy" }` while another request is open. Without a
  `pkg.requestsDelegate` declaration it throws. Call it when the person asks for it. Background
  work that no call of theirs started is refused; there, say what's missing and let the person
  press the button.
- Without a grant, keep working with what the package consumes as itself, and tell the person
  what turning on Acts for you would add.

### Running code as the person

A package can also reach the person's apps the way [`peers eval`](./CLI.md#repl) and the
[Console](./Console.md) do: each contract a global by name, with its tables, tools and vars.
`DelegateSession` runs code that way, for one of the package's calls, under the grant. Operator's
assistant works like this. Consume the Contract Catalog as well:

```ts
import { SystemContractCatalog } from "@peers-app/peers-sdk/define";
import { DelegateSession } from "@peers-app/peers-sdk/delegate";

pkg.consumes(SystemContractCatalog);

// In a tool's handler, during a call the person made:
const session = await DelegateSession.open(ctx, { packageId });
try {
  const { value } = await session.run(`
    const rows = await Tasks.tasks.list({ status: "Queued" }, { pageSize: 20 });
    return rows.map(({ taskId, title }) => ({ taskId, title }));
  `);
  const about = session.help("Tasks.writeTask"); // a tool's arguments, as text
} finally {
  session.dispose();
}
```

- **The globals** are the contracts installed packages provide in the package's group: not
  Peers' own, and not the package's. A contract named after a JavaScript built-in, such as
  `Map` or `JSON`, doesn't take its place: code reaches it through its package, as in
  `myAtlas.Map`. `session.overview()` lists the contracts, a line each, and
  `session.help(name)` describes one, or one of its members.
- **The code** awaits its calls. It's one expression, whose value is the result, or statements
  that `return` it. It runs in a sandbox of its own that sees only the globals, `help`,
  `contracts`, `contract`, `groups`, `use`, `json`, `newid`, `print` and `console.log`, not the
  package's code or its `ctx`.
- **Other groups.** For a package installed in the person's Personal, `await use("Home")` moves
  the session to another group where the person has granted it, with that group's contracts as
  the globals, and `groups()` lists those groups. Each call there is checked against that
  group's grant and the person's role in it. A table or tool the code saved in a variable before
  the move is closed: get it from its global again. A later run carries on in the group the last one
  moved to, and `use()` goes back. A move still loading when a run stops or fails is dropped, so
  the session stays where it was. `session.groups()` and `session.use(group)` do the same from
  the package's own code, and a run's result says which group it ended in (`group`). Consume
  System Delegates too; without it, or on a Peers version before this, the session stays in the
  package's group.
- **Limits:** a run makes at most 200 calls and takes at most a minute; one call returns at most
  a million characters of JSON. Past any of them it stops with an error that says what to ask for
  instead. A loop that never waits on a call can't be stopped, so don't run code you didn't
  mean to.
- **A failed run** throws a `DelegateRunError` with the message, what the code printed before it
  failed, and how many calls it made.
- **Open a session per call, and dispose it when the call ends.** Its calls are part of the
  call that opened it, so one kept for later is refused.

To call one member without code, use `callMember` on the catalog:
`SystemToolCatalog(ctx).tools.callMember({ contractId, version, member: "table", name: "Tasks", operation: "list", args: [{ status: "Queued" }] })`.
`member` is `table`, `observable` (with `get` or `set`) or `tool` (with `run` and one object).
From Personal, `dataContextId` names another of the person's groups to call into, under that
group's grant.

### What your tools see

A delegate call arrives at a package's tool or table as the person's own call. The tool's
[access level](./Tools.md#policy), or the table method's
([who can call a table's methods](../Packages/declaring-a-package.md#table-method-access)), is checked against the grant's level. So:

- describe your tools and tables for agents as well as people;
- give each tool and table method the level that fits what it does;
- mark package-internal tools `private`, and hide table methods only your own code should call,
  so they stay out of an agent's reach.

## Related

- [Tools and access](./Tools.md): levels, the catalog, and step-up approval.
- [Declaring a package](../Packages/declaring-a-package.md#the-declaration).
- [CLI](./CLI.md#peers-delegates).
