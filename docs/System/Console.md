---
sidebar_position: 1
---

# Console

The Console is a JavaScript prompt inside Peers. Every [contract](../Packages/contracts.md) in
a group is a global there, named for the contract: `Tasks`, `TaskList`. Peers' own contracts are
under `peers`: `peers.Packages`, `peers.Logs`. Its
tables, tools, vars (observables) and events are on it by camelCase name: `Tasks.tasks`,
`Tasks.describeTask`. Through them you read and write tables, run tools, and read vars and
events. `Devices`, `Users` and `Groups` name your devices, the people in the group and your
groups. Your calls run as you, at your own level in the group, the same as
your screens' calls.

It's the same prompt as [`peers repl`](CLI.md#repl): the same names, helpers and hints, with
completion and argument hints as you type.

## Opening it

Open the **Console** app from **System apps** on the Apps screen. It fills its tab like any
other app, whatever layout you use.

In the **Tabs + Console** layout ([Choosing a layout](Choosing-a-Layout.md)), the Console is also
a panel beside your tabs: pick that layout with **Use Tabs + Console Layout** in the command
palette (Cmd/Ctrl+K), then show or hide the panel with **Ctrl+\`**. The app and the panel are the
same Console, with the same output, variables, group and unfinished line.

The header shows the group your calls run in and a button that clears the output. The panel's
header also has buttons to dock, maximize and collapse the panel.

If Peers reconnects while the Console is loading contracts, the Console starts the load again
on the new connection and keeps your group. If loading contracts at startup or after a reconnect
takes longer than 10 seconds, the Console shows an error and tries again on the next entry.

## At the prompt

```js
contracts("task")                                  // the contracts with "task" in them
Tasks                                              // what Tasks has: tables, tools, vars, events
Tasks.tasks                                        // a table's fields, and its methods with the level each needs
const open = Tasks.tasks.list({ status: "Queued" }, { pageSize: 5 })
open[0].title
Tasks.tasks.list(null, { sortBy: ["-createdAt"], pageSize: 10 })   // newest first
TaskList.findTasks({ words: "car insurance" })
Tasks.describeTask(open[0].taskId)                 // values fill a tool's arguments in order
Tasks.tasks.get(open[0].taskId); Tasks.describeTask($)   // $ is the last result
const changes = Tasks.tasks.dataChanged.subscribe()      // show each change
changes.unsubscribe()                              // stop showing them
Devices.pc.Tasks.describeTask(id)                  // a tool on your PC, by its name
Devices.pc.Tasks.tasks.list({ status: "Queued" })   // queued tasks on your PC
Users.blair.devices                                // the people here, and their devices
Groups.home.members                                // your groups, and who's in each
use("Home")                                        // move to a group; use() goes back to Personal
Groups.archerGroup.use()                           // the same, from Groups; also use("archerGroup")
within(Tasks)                                      // read Tasks' names first: tasks.list()
without()                                          // back to the Console's own names
help(Tasks.writeTask)                              // what something is; also help("Tasks.writeTask")
help()                                             // everything else
```

- **Every call you type is awaited for you,** so `open` above holds the rows, not a promise.
  Inside a function you write, use `await` yourself.
- **Your variables stay** from one entry to the next, including ones made with `const`. Making
  one again gives it the new value.
- **Results:** rows show as a table (switch to **tree** to open each row), other objects and
  arrays as a tree you open a level at a time, and a contract, table or tool as what it has.
  In the tree, multiline text keeps its line breaks under its key. An entry shows its result as
  it was when it ran, so changing `t` on a later line doesn't change what an earlier entry shows;
  a contract, a tool or another object that isn't only data shows as it is now.
  What `print(…)` or `console.log(…)` shows sits with the entry that printed it.
- **A name that isn't there** says where it is: `tasks` points you to `Tasks` and `Tasks.tasks`,
  and `findTasks` to `TaskList.findTasks`. The [`peers repl` section](CLI.md#repl) says which
  member names are only in `Tasks.tables`, `Tasks.tools`, `Tasks.vars` or `Tasks.events`.
- **Devices, people and groups by name:** `Devices.pc`, `Devices.blair.phone`,
  `Users.blair.devices.laptop`, `Groups.home.members`. A name two of them share is left off, and
  reading it gives each one's id. Use `Devices["<deviceId>"]` to reach a device by id.
  In a shared group, `Devices.blair.phone` shows only the tools available to others.
  Devices and users update as they change. To refresh the member list while working in Home,
  reload the Console or run `use("Home")` again.
- **Read a table on another device signed in to your account.** Try
  `Devices.pc.Tasks.tasks.list({}, { pageSize: 10 })` for up to ten tasks on your PC.
  You can use `get`, `list`, `count` and `findOne` with your permissions there. You can't
  write to a remote table or subscribe to its changes. See [`peers repl`](CLI.md#repl) for
  paging and result limits.
- **`use()`** takes a group's name in any case, the name `Groups` prints for it
  (`archerGroup`), its id, or the group itself. `use(Groups.home)` and `Groups.home.use()`
  select Home by id. If a name matches several groups, use one of the ids in the error.
  If you stop waiting for a `use()` and then run another, you stay where the later one
  moved you. A contract, table, tool or var you saved in a variable before a `use()` is closed,
  so a call through it is refused: get it from its global again.
- **`within(Tasks)`** lets you type `tasks.list()` for `Tasks.tasks.list()`.
  `within(Devices.pc)` gives you the PC's tools and tables through names like `Tasks`.
  The header shows the stack (`personal › Tasks › Devices.pc`). `without()` leaves the innermost object and
  `use()` leaves them all. If you assign or declare a name that an object lends, you keep
  reading the object's value until you leave it. Your value then appears, and the object's
  field stays unchanged. The
  [`peers repl` section](CLI.md#repl) has the rest.
- **A refused write** lists what's wrong, one issue per line: `status: Invalid enum value. …`.
- **A call the table or tool would misread is refused,** as at `peers repl`: an option `list`
  doesn't take (`skip`), a `sortBy` that isn't a list of fields, or a misspelled field.
- **When a package starts, stops or changes version and the group serves a different set of
  contracts,** the Console reloads them and shows "The packages here changed." The reload ends
  the subscriptions you started: subscribe again. If you saved a table or tool in a variable
  before the reload, get it from its global again.
- **Writes are real.** `save` and `delete` change your data, and the providing package's rules
  apply as they do in its screens. Try writes in a throwaway group.

The [`peers repl` section](CLI.md#repl) says more about names, versions, and how a tool takes
its arguments.

## Typing

- **Enter** runs what you typed. While a bracket is still open, Enter starts a new line instead;
  **Shift+Enter** always does. Only a key you press runs code: `peers ui set --enter` leaves the
  code in the input without running it, until you press Enter yourself. Scripts and agents use
  [`peers eval`](./CLI.md#repl), the same REPL.
- **Completion** shows as you type: after a dot, the members of what's before it
  (`Tasks.` lists its tables, tools, vars and events, each with what it is or how it's called);
  inside a tool's object argument,
  the arguments you haven't written yet. Once you've typed a letter, the closest names come
  first: after `Tasks.task`, `tasks` before `taskComments`. Inside `within()`, the names it
  lends come before the rest. **Tab** takes the highlighted one, **↑** and **↓**
  move through the list, and **Escape** closes it.
- **The grey line above the input** shows the call your cursor is in, with the argument your
  next value fills in bold, and that argument's type and description:
  `describeTask(taskId, subtaskDepth?, includeComments?, commentLimit?)`.
- **↑** and **↓** on the first or last line go through what you ran before, on this device.
- **Ctrl+L** or `clear()` clears the output. **Ctrl+C** with nothing selected empties the input.
- An entry that's still waiting shows **stop waiting**, which lets the next entry run. Its calls
  may still finish. An entry stopped before its turn doesn't run at all.

## What the code can reach

Code at the Console sees the contracts, the helpers, your own variables and the standard
JavaScript globals (`Math`, `JSON`, `Date`, `fetch`, `setTimeout`, …). It doesn't see the app's
page (`window` and `document` aren't defined there, and `this` is the Console's own names), and a
name you assign stays in the Console.
It still runs with your full authority, the same as anything you do in Peers.

`typeof` a name that doesn't exist throws, rather than giving `"undefined"`. To check whether
you've made a variable, write `"rows" in this`.
