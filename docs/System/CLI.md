---
sidebar_position: 0
---

# CLI

The Peers CLI (`peers`) lets you interact with the Peers app entirely from the terminal. You can query databases, run tools, tail logs, inspect directly connected devices, grant local folders, and control the UI — all without opening the app window.

The CLI communicates with a running Peers host (the desktop app or
`peers-headless`) over a local WebSocket connection. If the desktop app isn't
running and you have not passed `--auth-file`, the CLI starts Electron
automatically. Local commands such as `peers new-id` do not connect to or start a host.

## Installation

The CLI is installed automatically with the Peers desktop app. After installing Peers, the `peers` command is available in your terminal.

Verify it's working:

```bash
peers --version
```

## Quick start

```bash
# Generate an id without starting the app
peers new-id

# List all database tables
peers db tables

# List available tools
peers tools list

# Every contract as a JavaScript global: read tables, run tools
peers repl

# Check app status
peers app status

# List directly connected devices
peers devices

# Invite a contact / see pending invites
peers contacts invite
peers invites

# Talk to a peers-headless process instead of Electron
peers --auth-file ~/peers/cli/headless-auth.json db tables
```

`--auth-file` (or `PEERS_CLI_AUTH_FILE`) points the CLI at any host that wrote
an auth JSON. When that flag is set, the CLI will not auto-start Electron.

Commands that need the desktop app start it when it is not running. With `--json`,
that startup progress goes to stderr, so stdout holds only the command's JSON.

A command keeps one connection to its host and doesn't reopen it. If the host goes away while
the command waits for a reply (the app quit, restarted or crashed), that call fails with
`Peers host disconnected`. `peers logs -f` then stops after three failed polls, and at
`peers repl` every later call fails the same way, so leave and start it again.

## Git remotes

The desktop app installs `git-remote-peers` beside `peers` in `~/.local/bin`, on macOS,
Linux and Windows. Git finds it on `PATH` when a remote starts with `peers://`:

```bash
git clone peers://<groupId>/<repoId>
```

On Windows it needs Git for Windows, which runs the helper with its own `sh`; open a new
terminal after installing so `~/.local/bin` is on `PATH`. `peers git doctor` checks the setup.

Install the Git package in that context and keep the host running. The helper never starts
Electron and writes only Git protocol to stdout; diagnostics go to stderr. It uses the same
CLI authentication file as `peers`. To target a headless host:

```bash
PEERS_CLI_AUTH_FILE=/path/to/headless-auth.json git fetch peers
```

For `peers git`, select that host with `--auth-file`; its push and clone operations use the
same host:

```bash
peers --auth-file /path/to/headless-auth.json git clone "My project" -c <groupId>
```

For monorepo development, build `peers-cli` and add `peers-cli/bin` to `PATH`. See
[Git](./Git.md) for sharing a repository, personal branch names, permissions, and offline
fetches.

## Commands

### `peers` and unknown commands

Bare `peers`, and `peers --help`, print the list of commands; `peers <command> --help`
shows one command's options. Neither starts the app. An unknown command or option, such as
`peers status` or `peers --hlep`, is an error: the CLI prints it on stderr with the help and
exits with status 1, without starting the app or calling it.

Each command also refuses what it can't read in its own arguments: an option or action it doesn't
know, an extra word, or a value of the wrong kind, such as `--since 1h` where `--since` takes
minutes. It prints the error and exits with status 1 without running the command. If the app
wasn't running, it may have been started first.

### `peers db` — Database

Query the local SQLite database, or a directly connected device's database, with read-only
statements. Locally, any single statement SQLite reports as read-only and returning rows runs:
`SELECT`, `WITH ... SELECT` (recursive CTEs included), and pragmas that read, such as
`PRAGMA table_info(Users)`. Writes and pragmas that set something (`PRAGMA user_version = 1`)
are refused. With `--device`, the query is limited to `SELECT` and an allowlist of introspection
`PRAGMA` statements.

:::note
Database access must be enabled in the app: **Help → Enable CLI Database Access**

Remote queries also require a verified direct connection. The target device independently
authorizes the connected user with exact `TrustLevel.Self`; the CLI cannot bypass that check.
:::

```bash
# List all tables
peers db tables

# Query a table (first 20 rows)
peers db Users

# Query with a row limit
peers db Tasks -n 100

# Run a custom SQL query
peers db query "SELECT * FROM Users WHERE name LIKE '%mark%'"

# Inspect table structure
peers db query "PRAGMA table_info(Users)"

# Walk a tree with a recursive CTE
peers db query "WITH RECURSIVE t(id) AS (SELECT '<taskId>' UNION ALL SELECT c.taskId FROM Tasks_00mh0wlipjixk2gqmurbwee0o c JOIN t ON c.parentTaskId = t.id) SELECT count(*) FROM t"

# Output as JSON for piping
peers db tables --json | jq

# Query a directly connected device
peers db query "SELECT * FROM PersistentVars" --device <deviceId> --json

# Database files on the device: size, free space, journal; removed groups and orphans included
peers db size
peers db size --device <deviceId>

# VACUUM every open database (or the ones named) to return free space to the disk
peers db vacuum
peers db vacuum <groupId> --device <deviceId>
```

`peers db size` and `peers db vacuum` use System Storage, not the database access setting.
`--device` runs them on one of your own directly connected devices (it trusts you as `Self`).
VACUUM rewrites a database and takes a few seconds per 100 MB. Meanwhile the desktop app pauses,
and in the browser app every database waits. The free space `peers db size` shows counts only
empty pages, so a VACUUM can get back more than that, from pages left part-filled. Peers may also
vacuum a database once by itself, a few minutes after starting, when that frees a lot of space.

**Options:**

| Flag | Description |
| --- | --- |
| `-n, --limit <count>` | Maximum rows to return (default: 20) |
| `--json` | Output as JSON (one object per line) |
| `-c, --context <id>` | Data context: a groupId, or `personal` (default). The id of a group you removed, or that this device doesn't have, is refused |
| `--device <id>` | Query a directly connected device instead of the local desktop |

Remote results are capped at 500 rows and 1 MB. The result indicates when that provider-side
limit truncated the response. Human output marks the row or table summary as truncated.
With `--json`, stdout remains row-oriented JSON and the truncation warning is written to
stderr.

### `peers devices` — Direct connections

List the local desktop's verified and unverified direct device connections:

```bash
peers devices
peers devices --json
```

Each verified row also says `encrypted` once the per-frame cipher is armed on that
connection (see [Devices](./Devices.md#what-is-encrypted-on-which-transport)); `--json` exposes
the same fact as `frameCipherArmed`.

Inspect the portable administration capabilities and enforced limits advertised by one target:

```bash
peers devices status <deviceId>
```

Only direct connections are listed. A device that is merely known through synchronized records
or an indirect network path is not available to `--device`.

### `peers files` — File storage {#files}

Each account keeps its file contents in its own encrypted database on the device, with the same
key as its other databases: `~/peers/data/dbs/PeersDB_<userId>_chunks.sqlite` on desktop, beside
the personal and group databases, and `<files-dir>/chunks.sqlite` on headless (`<db>/files` by
default; see [`--files-dir`](./Headless.md#offline--test-flags)). Older builds kept them as
plain files in one folder per device (`~/peers/data/files/file_chunks` on desktop,
`<files-dir>/file_chunks` on headless), shared by every account. Each start copies the signed-in
account's contents out of that folder, about half a minute after startup, until the copy is
verified. Reads use the folder in the meantime, so nothing waits for it.

```bash
# How much is stored, and where the copy from the old folder stands
peers files

# Free expired files' unused contents on this device now
peers files gc

# Preview what would be freed in each context and the next deadlines
peers files gc --dry-run

# Inspect personal files, or files in a group
peers files list
peers files list -c <groupId> --json

# Continue a list using its next cursor (50 files per page by default)
peers files list -c <groupId> --after <nextCursor> --limit 100

# Rebuild file references after editing declared file fields through raw SQL
peers files reindex

# Copy now instead of waiting for the next start
peers files migrate

# Delete the old folder, once every account on this device has copied its contents
peers files remove-legacy-chunks
```

`peers files` reports the copy as `pending`, `running`, `verified` or `blocked`. A blocked copy
lists why, for example a file an older build kept in a format this one can't read. The old
folder stays until you remove it. `remove-legacy-chunks` first copies the signed-in account's
contents again, picking up files that arrived since the last copy. It refuses while any account
on the device hasn't copied its contents, and names those accounts: start Peers as each of them,
then try again. Package bundles that no
package version uses any more aren't copied, so they're freed when the folder goes. Desktop and
headless only; the PWA removes its old store by itself.

Collection runs automatically, and `gc` requests a run now. It waits for the legacy copy to be
verified and for sync to be idle; a skipped or interrupted run says why. `--dry-run` deletes
nothing, though it can start the normal retention clock for a newly unreferenced file. See
[System Files](./Files.md#what-to-expect) for what is kept, when unused contents are freed, and
how a file can be fetched again.

`list` shows names, sizes, references, whether contents are in this account's current store, and local expiry
deadlines. A deadline is the earliest a file becomes eligible: shared or recently saved contents
can stay longer. List summaries count logical file sizes, so shared contents can count more than
once; `peers files` reports the device's actual stored total. During migration, reads can also
use the old folder, which listing files does not copy from. `--limit` accepts 1–200 files.
Collection previews likewise show each context's eligible contents, which can overlap across
groups; the overall freed total counts shared contents once.

The [Files tab](./Files.md#seeing-your-files) shows the same list in a group's settings, and in
**Settings → Files** for your personal space.

`gc` and `reindex` require Admin; `list` requires Reader in the selected context. These commands
are for the signed-in user's UI or CLI on this device. `--json` works with each command. A CLI
connected to an older host reports that the host does not provide the new tool; update the host
to use it.

### `peers pair` — Add a new device {#pair}

Approve a new device that is showing a pairing code, from a signed-in host. The host the CLI
is connected to (Electron by default, or a headless host via `--auth-file`) is the signed-in
side; its account credentials are sent to the new device once the code checks out.

```bash
peers pair 7-guitar-revenge-tunnel      # prompts before sending credentials
peers devices pair 7-guitar-revenge-tunnel
peers pair 7 guitar revenge tunnel -y   # approve without the prompt
peers pair status                       # current ceremony state
peers pair cancel                       # abandon the active ceremony
```

`peers devices pair` is the same command as `peers pair`. `--json` prints each state transition as a JSON line (`connecting`, `waiting-for-approval`
with the new device's name, `transferring`, `complete`). The command exits non-zero if the code
is wrong, the ceremony is rejected, or it fails. See
[Add another device](./Device-Pairing.md) for the ceremony and
[Headless host](./Headless.md#pair-instead-of-copying-a-secret) for pairing a headless
process as the new device.

### `peers keys` — Signing key {#keys}

Show the signing key of the account the connected host is signed in to.

```bash
peers keys                               # current key, previous keys, anchors, registry status
peers keys show --json
peers keys email bind --email you@example.com
peers keys email verify --email you@example.com --code 4821-0675-9330
peers keys email session --code 4821-0675-9330
peers keys rotate                        # publish through the open session; prints a document for any https anchor
peers keys rotate --manual               # write nowhere: print the document, then wait for every anchor
peers keys email unbind
peers keys contest --pending <publicKey>
peers keys email session --user <userId>  # signed out, key lost: mail the code
peers keys email session --user <userId> --code <code>
peers keys recover --user <userId>       # publish a new key and sign in
peers keys recover --user <userId> --manual  # print a document for an operator to publish
peers keys recover --user <userId> --manual --url https://example.com/.well-known/peers-identity.json
peers keys anchors list
peers keys anchors add --url https://example.com/.well-known/peers-identity.json
peers keys anchors remove --url https://example.com/.well-known/peers-identity.json
peers --auth-file ~/peers/cli/headless-auth.json keys show
```

`peers keys rotate` publishes the new key to peers-services when a
recovery-email session is open. If an https anchor is also on the account it
first prints the anchor document for you to publish there, then waits. The
host rotates only after every anchor on record lists the new key; if any
anchor refuses or the registry rejects the write, the command exits non-zero
and nothing local changes. If the command says it could not confirm the new key,
run it again on the same device before restarting Peers. With no anchors on
record it reports
`Rotation needs an anchor that accepts writes`. `peers keys rotate --manual`
writes nowhere: it prints the document and waits for every anchor, including
peers-services, which an operator seeds. `peers keys email unbind`
removes the mailbox. `peers keys contest --pending` objects to a recovery
with the key this host still holds. `peers keys recover --user` runs on a
signed-out desktop after a recovery-email session for that user, or with
`--manual`, which prints a document and waits until one of the anchors in it
lists the new key. The command asks Peers Services which anchors the account
has. If Peers Services is off or has no record of the account, name one of its
`https` anchors with `--url`. A headless host is never signed out (see
[Headless › Recovering a lost key](./Headless.md#recovering-a-lost-key)).
After sign-in, the command names the other anchors in the document that
confirmed the key. It skips Peers Services after email recovery or the
confirming address after `--manual`. Different paths or queries on the same
site can point to separate `https` documents. If the command names any
anchors, it also prints the document to publish there. Contacts refuse the
new key while any anchor they check serves a document without it. Groups
need a new invite, and secrets wrapped under the lost key stay unreadable.
`peers keys anchors add` and `remove` publish the full list at the anchors
already on record. If none are on record, Peers publishes the list at the
anchors it names. An `https` anchor must already serve that list.

If you include a `peers-services` anchor in your first list, it must point to
the registry configured on this host. For the default registry, open a session and use
`peers keys anchors add --type peers-services --url https://peers.app/api/v1/keys/<userId>`
with your own user ID. With Peers Services turned off, use an `https` anchor.
A passkey added from the account screen opens the same session as the
recovery email. See
[Key Registry › User key rotation](./Key-Registry.md#user-key-rotation) and
[Identity › Lost your key](./Identity.md#lost-your-key).

### `peers tools` — Tools

List, inspect, and execute [tools](./Tools).

```bash
# List all tools
peers tools list

# Show tool details and schema
peers tools get "new-task"

# Run a tool with JSON input
peers tools run "new-task" '{"title": "Buy groceries", "status": "Queued"}'

# Run a tool in a group context
peers tools run "add-to-shopping-list" '{"name": "milk"}' -c <groupId>

# Inspect and run tools on a directly connected device
peers tools list --device <deviceId>
peers tools run "new-task" '{"title": "Remote task"}' --device <deviceId>
```

Local `tools list [query]`, `tools get`, and direct `tools run` use the
[System Tool Catalog](./Tools.md#system-tool-catalog). Omitted `-c` always means
your personal context. `personal` and `me` are aliases for that context.

Lookup uses exact ID, exact name, then text. Multiple distinct targets are ambiguous
for both names and text; use the stable tool ID. Contract tools invoke the selected
provider after schema validation. Unavailable entries print their actionable
`availability.message` and exit 1. Unknown dispatch values ask you to update Peers.
Legacy tool execution has been removed; migrate packages to contract resolvers.

The list columns are toolId, name, dispatch/reason, contract@version, and description.
`list --json` emits one catalog entry per line; `get --json` emits one entry with
target, availability, providers, and access. `run --json` prints the target result.
For example, an entry contains `availability: {dispatch: "contract"}` and
`target: {contractId, version, toolName}`; it is no longer a raw Tools row.

`--provider` and `--fallback-to-default` are rejected with `--device`. `--device` retains
Device Operations metadata JSON and sends the original lookup query to the remote host,
which runs the tool through its catalog under the caller’s own identity and role.
Local-only targets cannot run remotely.

**Options:**

| Flag | Description |
| --- | --- |
| `--json` | Output as JSON |
| `-c, --context <id>` | Data context: a groupId, or `personal` (default) |
| `-n, --limit <count>` | Max tools to list (default: 100) |
| `--device <id>` | Query or run tools on a directly connected device |
| `--provider <packageId>` | Prefer this contract provider; fail if absent |
| `--fallback-to-default` | Allow the active provider if the preferred provider is absent |

### `peers repl` and `peers eval` — Contracts at a prompt {#repl}

`peers repl` is JavaScript with every [contract](../Packages/contracts.md) in a data context as
a global, named for the contract: `Tasks`, `TaskList`. Peers' own contracts are under `peers`,
without "System": `peers.Packages`, `peers.Logs`. Its tables, tools,
vars (observables) and events are on it by camelCase name: `Tasks.tasks`, `Tasks.describeTask`.
`Devices`, `Users` and `Groups` name your devices, the people here and your groups, so you can
start from one: `Devices.pc.Tasks.describeTask(id)`.
Through them you read and write tables, run tools, and read vars and events, as yourself, at
your own level in the group. `peers eval` runs one piece of code and prints the
value of its last expression as JSON, for scripts. A contract, table, tool or var prints as what
it is instead, as at the prompt, so `peers eval 'Tasks.writeTask'` shows the tool's arguments.
What the code prints with `console.log` or `print` goes to stderr, so stdout holds only the
result.

```bash
peers repl                 # Personal
peers repl -c Home         # a group, by name or id
peers eval 'Tasks.tasks.count()'
peers eval 'var open = Tasks.tasks.list({ status: "Queued" }); open.length'
peers eval 'Tasks.writeTask'                     # its arguments, with each enum's values
```

At the prompt:

```js
contracts("task")                                  // the contracts with "task" in them
Tasks                                              // what Tasks has: tables, tools, vars, events
Tasks.tasks                                        // a table's fields, and its methods with the level each needs
var t = Tasks.tasks.list({ status: "Queued" }, { pageSize: 5 })
t[0].title
Tasks.tasks.list(null, { sortBy: ["-createdAt"], pageSize: 10 })   // newest first; also page, textSearch
TaskList.findTasks({ words: "car insurance" })
Tasks.describeTask({ taskId: t[0].taskId }).text
Tasks.describeTask(t[0].taskId)                    // the same: values fill the arguments in order
Tasks.tasks.get(id); Tasks.describeTask($)         // $ is the last result
Tasks.tasks.dataChanged.subscribe()                // print each change; .unsubscribe() stops it
Devices                                            // your devices by name, others' by owner
Devices.pc.Tasks.describeTask(id)                  // a tool on your PC
Devices.pc.Tasks.tasks.list({ status: "Queued" })   // queued tasks on your PC
Users.blair.devices                                // the people here, and their devices
Groups.home.members                                // your groups, and who's in each
peers.Devices.devices.list({ trustLevel: 100 })    // the table behind Devices
TasksScreen.timerRunning()                         // read a var; timerRunning(true) writes it
use("Home")                                        // move to a group; use() goes back to Personal
Groups.archerGroup.use()                           // the same, from Groups; also use("archerGroup")
within(Tasks)                                      // read Tasks' names first: tasks.list(), describeTask(id)
without()                                          // back to the prompt's own names
help(Tasks.writeTask)                              // what something is; also help("Tasks.writeTask")
help()                                             // everything else
```

- **Every call you type is awaited for you,** so `t` above holds the rows, not a promise.
  Inside a function you write, use `await` yourself:
  `const titles = async () => (await Tasks.tasks.list()).map((row) => row.title)`.
  Calls inside `Promise.all([...])` run one after the other.
- **Names.** A contract's global is its name with the spaces taken out, each word capitalized:
  `TaskList`. Peers' own are under `peers` without their "System": System Group Members is
  `peers.GroupMembers`. Its newest version is the global, and older ones are `Tasks.v3`. When two
  contracts share a name, neither gets it: reach each through its package (`peersCore.Tasks`),
  or by id with `contract("<contractId>@<version>")`.
- **Devices, users and groups by name.** `Devices` has your devices by name (`Devices.pc`), and
  other people's by their name (`Devices.blair.phone`); `Users` has the people in this data
  context, each with their devices (`Users.blair.devices.laptop`); `Groups` has every group
  you're in, with its members (`Groups.home.members`). A name is the one given in Peers, in
  camelCase, with apostrophes left out and accents taken off: "José's Phone" is `josesPhone`.
  Latin ligatures and full-width letters fold to plain letters, so "Ærø" is `aero` and "ＰＣ" is
  `pc`. A name written only in another script, such as "東京", is reached by id. Contract,
  package and member names use the same Latin folds. For a contract with no ASCII word, use
  its declared name if unique (`contract("東京")`) or its id. For a member with no ASCII word,
  use its declared spelling in brackets (`Notes.tools["履歴"]`).
  Print `Devices.pc` for a summary or use `json(Devices.pc)` for all its fields.
  `Devices.pc.peers` lists Peers' own contracts with tools or tables on the PC.
  To call a tool on someone else's device, enter a shared group with `use("Home")`.
  `Devices.blair.phone` shows only the tools available to others in that group.
  Devices and users update as they change. The prompt loads groups and their members at
  startup and each time you call `use`. Keep ids in scripts because names can change.
- **Read a table on your other device.** Sign in to the same account on both devices.
  `Devices.pc.Tasks` and `Tasks.on(Devices.pc.deviceId)` both reach Tasks on your PC.
  Try `Devices.pc.Tasks.tasks.count({ status: "Queued" })` to count queued tasks there.
  In `peers eval` you can name the device you're on too. The same page and result limits
  apply. In a [delegate session](./Delegates.md#running-code-as-the-person), leave off
  `.on(...)` and use `Tasks.tasks.count({ status: "Queued" })` on this device.
  After `use("Home")`, get the table again from `Devices.pc.Tasks.tasks` to read Home's tasks.
  A table you saved before switching groups is closed.
  You can use `get`, `list`, `count` and `findOne` where your access on that device allows
  them. Remote tables are read-only and don't offer change subscriptions. Tables in
  local-only contracts such as Files and Groups stay on their own device.
  A list defaults to 500 rows. To read the next page, keep the filter and set `page` in the
  second argument, as in `Devices.pc.Tasks.tasks.list({ status: "Queued" }, { page: 2 })`.
  If a result exceeds 1 MB, narrow your filter or choose a smaller `pageSize` from 1 to 500.
  Use the same page size for each page.
- **Moving to a group.** `use(Groups.home)` and `Groups.home.use()` select Home by its id.
  With text, `use()` looks for an exact id first, then the group's name ("Archer Group"),
  then the name `Groups` prints (`archerGroup`). Both names work in any case. If a name
  matches several groups, the error lists their ids. `use()` and `use("personal")` always
  go back to Personal. Each `use()` closes the contracts, tables, tools and vars you saved in
  variables before it, so a call through one is refused: get it from its global again.
- **Reading names with `within()`.** After `within(Tasks)`, `tasks.list()` means
  `Tasks.tasks.list()`. You can also run `peers eval 'within(Tasks); tasks.count()'`.
  Keep the full path for names the prompt uses itself, such as `help`, and JavaScript
  keywords such as `delete`. With `within(Tasks, Devices.pc)`, the PC's names come first.
  `Tasks.describeTask(id)` runs on the PC, while `tasks.list()` still reads the local table.
  The prompt shows `peers:personal › Tasks › Devices.pc>`. Run `within()` to see the names.
- **Leaving with `without()`.** `without()` leaves the innermost object. To remove an earlier
  one, pass the object or its label. In the example above, `Tasks` now means the PC's
  contract, so use `without("Tasks")` to remove the local one. Each argument removes one
  occurrence, even if you added the same object twice. `use()` leaves every `within()` and
  says so. `.clear` keeps the stack.
- **Assignments stay yours.** After `within({ x: 2 }); x = 1`, reading `x` still gives 2.
  Run `without()` and `x` gives 1. The object's field stays 2. A name you declare yourself
  can take precedence over a name from `within()`: at the prompt, one declared with `let` or
  `const`; in `peers eval`, one declared any way (`var` too), for all of that code.
- **A name two of them share is left off,** such as two of your devices called Laptop, or two
  people called Eli. Reading it says what each is and gives its id: `Devices["<deviceId>"]`,
  `Users["<userId>"]` and `Groups["<groupId>"]` reach any of them, named or not.
  Print `Devices` or `Users` to see up to ten id paths for entries without a usable name path.
  If the summary says “and N more”, use `peers.Devices.devices.list()` or `peers.Users.users.list()`
  to find the remaining ids. `Groups` prints every group's id.
  `Devices["<userId>"]` lists that owner's devices. A contract named `Devices`, `Users` or
  `Groups` is reached through its package.
- **Members.** A contract's tables, tools, vars and events go by camelCase names (the table
  "Tasks" is `tasks`, the tool `list-tasks` is `listTasks`), on the contract itself and in
  `Tasks.tables`, `Tasks.tools`, `Tasks.vars` and `Tasks.events`. A member named like one of the
  contract's own names (`tables`, `help`, `on`) is only in its list, and so is a name two kinds
  share: if Tasks had a table and a tool both called `items`, `Tasks.items` says to use
  `Tasks.tables.items` or `Tasks.tools.items`. The name a contract declares still works with
  brackets, as in `Tasks.tools["list-tasks"]`. When two members in the same list would get the
  same camelCase name, use their declared spellings.
- **Printing.** A contract, a table or a tool prints as what it is: its members, its fields
  and methods, or how to call it. An argument or field with a fixed set of values shows them
  (`operation: "create" | "update" | "delete"`), and an object's fields are listed under it.
  `help(x)` gives the same text for a value or its name (`help("Tasks.tasks")`), and a word
  says where members by that name are. An array of rows prints as a table; `json(_)` shows the
  last result in full.
- **Vars.** `TasksScreen.timerRunning()` reads a var from its app each time, and
  `TasksScreen.timerRunning(true)` writes a writable one: the call waits for the app, and a
  write it refuses throws.
- **A tool takes one object, or its arguments' values in order.** Printing a tool shows the
  order: `describeTask({ taskId, subtaskDepth?, includeComments?, commentLimit? })`, so
  `describeTask(id, 0)` is `describeTask({ taskId: id, subtaskDepth: 0 })`. One object is the
  whole input, so passing a row gives the tool the row's fields by name. More values than the
  tool has arguments fail with the call it expects.
- **Tab completes** the part the matches have in common. Press Tab twice to list the choices.
  As in the [Console](Console.md), the closest names come first, with names from `within()`
  ahead of the rest. That order applies to the first 50 matches. Type another letter to
  narrow a long list. `Tasks.` offers its tables, tools, vars and events.
  Tab lists the members of Node's own objects in Node's REPL order. Try `process.ar` or
  `fs.readF`. Completing a module's members needs Node 22.3 or later (20.16 or later on
  Node 20). On an older Node, Tab completes module names like `fs` but leaves `fs.readF`
  as typed. Some versions of Node also leave `fs.promises.readF` or `process.stdout.wri`
  as typed. If that happens, give the object a name first. For example, run
  `const fsp = fs.promises`, then press Tab at `fsp.readF`.
  Tab may complete nothing after an index or a call, as in `rows[0].ti` or `$[0].ti`. Name the
  value first: run `const row = rows[0]`, then press Tab at `row.ti`.
  Names you declare at the prompt with `let`, `const` or `class` come after the other names.
  Completing a path through a name you declared this way, a built-in, or one of Node's names can
  run a getter. For example, after `const rows = …`, pressing Tab at `rows.g.` can run the
  getter for `g`.
- **`$` is the last result:** the value of the last statement that had one, on the same line or
  an earlier one. A declaration (`var t = …`) or a statement whose value is `undefined` leaves
  it as it was.
- **A name that isn't there** says where it is: `findTasks` points you to
  `TaskList.findTasks`, and `tasks` to `Tasks` and `Tasks.tasks`.
- **A refused write** lists what's wrong, one issue per line:
  `status: Invalid enum value. Expected 'Inbox' | … | 'Canceled', received 'Cancled'`.
- **A call the table or tool would misread is refused,** saying what it takes: a `list` option
  it doesn't have (`skip`), a `sortBy` that isn't a list of the table's fields, more values than
  `list` or `count` takes, or a tool's field spelled like one it takes (`subtaskDepht`). A row
  passed to a tool whole, as in `Tasks.describeTask($)`, still goes as it is: the tool reads the
  fields it declares.
- **Writes are real.** `save` and `delete` change your data, and the providing package's rules
  apply as they do in its screens. Try writes in a throwaway group.
- Typed lines are kept in `~/peers/cli/repl-history`. Leave with Ctrl+D or `.exit`.

The code runs in the CLI with your own authority, as any `peers` command does.

The [Console](Console.md) in the app is the same prompt, with completion and argument hints
shown as you type.

### `peers logs` — Logs

Query and tail the log lines a device stores. Each line has its text and the data logged with it;
metrics, contract calls and alerts are in [Telemetry](Telemetry.md) (`peers eval 'peers.Telemetry.listMetrics()'`).

```bash
# Show last 50 logs
peers logs

# Follow logs in real-time (like tail -f)
peers logs -f

# Show only errors
peers logs -e

# Show warnings and errors
peers logs -l warn,error

# Logs from the last 5 minutes
peers logs --since 5

# Search log messages
peers logs -q "database" --full

# Filter by process
peers logs -p electron

# What a package's worker printed (privileged or sandboxed)
peers logs -p worker -s "Kube Tools"

# One kind of line, with its data
peers logs --event sync.finished --full

# Everything logged in one trace (a call and the calls it made)
peers logs --trace <traceId>

# Output as JSON for processing
peers logs --json | jq

# Read or follow another of your devices' logs
peers logs --device <deviceId>
peers logs --device <deviceId> -f
```

**Options:**

| Flag | Description |
| --- | --- |
| `-f, --follow` | Follow mode — continuously show new logs |
| `-l, --level <levels>` | Filter by log level(s), comma-separated: `debug`, `info`, `log`, `warn`, `error` |
| `-e, --error` | Shorthand for `--level error` |
| `-w, --warn` | Add `warn` to the levels shown |
| `-p, --process <name>` | Filter by process: `electron`, `ui`, `pwa`, `headless`, `services`, or `worker` (package workers) |
| `-s, --source <source>` | Filter by source: a module (`Mesh`, `Sync`), or the package's name for `worker` lines |
| `--package <id>` | Lines a package's code wrote |
| `-g, --group <id>` | Lines about a group |
| `--event <name>` | Lines with this event, such as `sync.finished` |
| `--trace <id>` | Lines written in one trace |
| `-q, --search <text>` | Words that must all appear in the message |
| `--since <minutes>` | Show logs from last N minutes |
| `-n, --limit <count>` | Maximum logs to show (default: 50) |
| `--full` | Show each line's data and trace in full |
| `--json` | Output as JSON (one object per line) |
| `--device <id>` | Read another of your devices, directly connected or through the mesh |

Lines belong to the device, not to a group, so `--context` is ignored.

Follow mode polls serially and reports polling failures on stderr. A successful poll resets
the failure count; three consecutive failures stop the command with a nonzero exit instead
of leaving a disconnected or unauthorized session running silently. In `--json` mode,
stdout remains newline-delimited log records, each with its `logId`.

On the desktop app, unexpected failures are logged rather than shown as a popup, so an
unattended device keeps running and the cause is in its log. That covers errors nothing
handled, the window's UI crashing (the app reloads it) or hanging, and the system sleeping
or waking. Find them with `peers logs --device <deviceId> -q "[ProcessHealth]"`.

The PWA logs one `[Storage]` line a minute after it opens: what the browser holds for it
(usage and quota, split into OPFS files, IndexedDB and the service worker's cache where the
browser reports that), then each open database's size and free space. Find it with
`peers logs --device <deviceId> -q "[Storage]"`. On any device you can also read one database's
size with `peers db query "PRAGMA page_count" --device <deviceId> -c <groupId>` (times
`PRAGMA page_size`), and its free pages with `PRAGMA freelist_count`. A phone's PWA is reachable
only while it's open on screen.

When its first screen shows, the PWA logs one `[Perf] startup` line with the time spent in each
phase. In the `page` phase, `document` says how long the page took to arrive. A launch from the
app's saved copy says `from cache`. A launch that tried the network says `from network`, even
if the browser opened a saved page after the request failed. The time includes that wait.

A `[PWA] New version downloaded` line means a new version is ready and runs from the next launch
(see [App updates](./App-Updates.md#the-pwa)). Find them with
`peers logs --device <deviceId> -q "[Perf] startup"` and `-q "[PWA] New version"`.

### `peers contacts`, `peers groups`, `peers invites` — Invites

Manage groups and issue, accept, and review [invites](./Invites) from the terminal. These
commands act as the signed-in user in the running app and share the same pending invite list
as the UI.

```bash
# Contacts
peers contacts                          # list contacts
peers contacts invite                   # one-off contact invite (link + token)
peers contacts invite --profile         # reusable profile invite (QR payload)
peers contacts accept <token|link>      # accept a contact invite
peers contacts pending                  # pending contact invites, in and out

# Groups
peers groups                            # list my groups
peers groups removed                    # list the groups I removed
peers groups remove <groupId>           # remove a group from my groups on all my devices (other members keep it)
peers groups restore <groupId>          # bring back a removed group
peers groups purge <groupId>...         # list what deleting a removed group's files on this device would free
peers groups purge --all-removed --yes  # delete this device's files for every removed group and orphan
peers groups invite <groupId> <userId>  # invite an existing contact directly
peers groups invite <groupId> --link    # shareable link (approve each join)
peers groups invite <groupId> --link --mode open --expires 24h
peers groups join <token|link>          # join a group from a link
peers groups pending                    # pending group invites and join requests
peers groups resign <groupId> | --all   # re-sign memberships (bound to each member's key), settings and packages with your key (--all: groups you founded and haven't removed)

# Everything pending
peers invites                           # show pending invites
peers invites preview <token>           # verify a token and show what it grants
peers invites accept <inviteId|token>
peers invites decline <inviteId>
peers invites approve <inviteId> [--role admin]
peers invites deny <inviteId>
peers invites revoke <inviteId>
peers invites sync                      # fetch mailbox, retry queued sends
peers invites regenerate-profile        # revoke all my tokens, issue a new profile QR
```

`peers groups delete <groupId>` is an alias of `remove`. Both are reversible: they hide the
group on all your devices without deleting its data or changing other members' lists. Use
`peers groups removed` to find it and `peers groups restore <groupId>` to bring it back.
`peers groups` (including `--json`) lists only groups you haven't removed.

`peers groups purge` deletes a removed group's database files, permanently, on one device: this
one, or one of yours with `--device <id>`. Without `--yes` it only lists what it would delete.
It also deletes orphans: files for groups that no longer have a record. It refuses a group you
haven't removed. After a purge, restoring the group can only sync its data again from another
member, so a group only you were in can't come back.

**Options:**

| Flag | Description |
| --- | --- |
| `--role <role>` | `reader`, `writer`, `admin`, `owner`, or a number. Default `reader` for `peers groups invite`; for `peers invites approve`, the role the link offers |
| `--mode <mode>` | Link mode: `approve` (default) or `open` (auto-admit) |
| `--uses <n>` | Link uses: `1` or `unlimited` (default) |
| `--expires <duration>` | Lifetime such as `30m`, `12h`, `7d` |
| `--trust <level>` | Trust level for a new contact when accepting |
| `--status <status>` | `peers invites list` filter: `pending`, `accepted`, `declined`, `expired`, `revoked` |
| `--direction <dir>` | `peers invites list` filter: `in` or `out` |
| `--all-removed` | `peers groups purge`: every removed group's and orphan's files, instead of named groups |
| `--yes` | `peers groups purge`: delete, rather than list what would be deleted |
| `--device <id>` | `peers groups purge`: run on one of your directly connected devices |
| `--json` | Output JSON |

Tokens are accepted in any of their forms: the raw code, the `https://peers.app/i#…` link,
or the `peers://i#…` deep link.

### `peers app` — App control

Start, stop, and check the status of the Peers desktop app.

```bash
# Check if the app is running
peers app status

# Start the app
peers app start

# Restart the app
peers app restart

# Quit the app
peers app quit

# Restart another of your devices
peers app restart --device <deviceId>

# Start the development build
peers app start --dev

# Set a custom dev path
peers app config --dev-path ~/peers-app/peers-electron
```

**Options:**

| Flag | Description |
| --- | --- |
| `-d, --dev` | Use development version instead of production |
| `--dev-path <path>` | Set the path to the peers-electron dev directory |
| `--prod-path <path>` | Set the path to the production app |
| `--device <id>` | `restart` or `quit` another of your devices instead of this one |

`restart` and `quit` call the [System Host Shell](./Host-Shell.md) contract, so they also
work against a headless host (`--auth-file`). With `--device`, the target must trust you as
Self and have **Allow my other devices to update and restart this device** turned on (see
[Update another device](./App-Updates.md#update-another-device)).

### `peers ui` — UI control

Inspect, drive, and screenshot the app's UI programmatically. These commands call the
[System Host Shell](./Host-Shell.md) contract, so they need the desktop app; a headless host
answers `System Host Shell <tool> is not supported on this host (headless has no …)`.

```bash
# Reload the UI
peers ui reload

# Hard reload (ignore cache)
peers ui reload --no-cache

# Save a screenshot of the Peers window and print the file path
peers ui screenshot

# Scaled-down JPEG at a chosen path; prints {path,width,height,mimeType}
peers ui screenshot --out ~/Desktop/peers.jpg --jpeg --max-width 1280 --json

# Inspect current UI state
peers ui inspect

# Get UI state as JSON
peers ui inspect --json

# List interactive elements
peers ui inspect --elements

# Get visible text
peers ui inspect --text

# Click an element by CSS selector
peers ui click "#submit-btn"

# Set an input value
peers ui set "#search" "hello world"

# Set value, clear first, and press Enter
peers ui set "#chat-input" "hello" --clear --enter

# Scroll down
peers ui scroll --direction down

# Scroll up by 500px
peers ui scroll --direction up --amount 500

# Run any of these on another of your devices
peers ui inspect --device <deviceId>
```

`screenshot` writes to `~/peers/screenshots/peers-<timestamp>.png` unless you pass `--out`,
and prints the file path, so an agent can open that file to see the UI (for example after a
`reload`). `inspect` prints a CSS selector for each element (using `:nth-of-type`) that
`click`, `set`, and `scroll --selector` accept. `--json` also prints the result of `click`,
`set`, `scroll`, and `reload`. A failed action exits 1, and an unknown action or option is an
error. Scroll offsets accept negative values; use `--` before literal text starting with
`-`, for example `peers ui set '#search' -- '--help'`. `--max-width` must be a positive integer.
`set --enter` sends Enter as a script would, so the [Console](./Console.md) doesn't run what it
types; use [`peers eval`](#repl) for that.

`--device <id>` runs the command on another device, which must trust you as Self. Errors
name the cause:

- `Device <id> does not trust this account as Self, so it refuses UI control from another device`
- `The requested data context is unavailable on device <id>. Personal calls to another account's device require a direct connection; group calls require that group on the target.`
- `This Peers host does not support UI control (System Host Shell). Update Peers.` from an
  older host, or `Device <id> does not support UI control (System Host Shell). Update Peers there.`

In your personal context, a `--device` call to a directly connected device goes over that
connection and runs in the target's own personal context. That is how another account's
device that trusts you as Self, such as a Kitchen hub, is reached.

`peers ui` and `peers app` accept but ignore the global `-c/--context` option: Host Shell
commands always use the personal context. Global flags, including `--auth-file`, are not
interpreted after `--`; those tokens are literal operands. A context option before `--`
still requires a nonempty value.

### `peers fs` — Local folders

Grant and use directories on this device through
[System Local Folders](./Local-Folders.md). The same commands work against the
desktop app and against headless (`--auth-file`).

```bash
# Operator grant (readwrite). groupId is a peer id.
peers fs grant ~/Documents/notes --group <groupId>

# Package-scoped read-only grant
peers fs grant ~/Documents/notes --group <groupId> --package <packageId> --mode read

peers fs grants
peers fs revoke <grantId>
peers fs ls <grantId> docs -r
peers fs index <grantId>
peers fs watch <grantId>

# Headless
peers --auth-file ~/peers/cli/headless-auth.json fs grants --json
```

`index` prints progress (`indexed done/total`) and a summary when the job
finishes. If the host quits or restarts while `index` or `assemble` is waiting
for the result, the command reports `Peers host disconnected` and exits with
status 1. `watch` prints changes to the grant until Ctrl+C.
`--json` prints JSON for any of these verbs.
`--mode` is `read` or `readwrite` (the default).

### `peers delegates`: Delegate grants {#peers-delegates}

Let a package act for you in a group, through [System Delegates](./Delegates.md). A grant
covers one group on one device, up to a level no higher than your own role there. A package
installed in your Personal can have a grant in any of your groups; `<package>` is then found by
name in Personal when the group doesn't have it.

```bash
# Packages that act for you in Personal, on this device
peers delegates

# Read and write in a group; a package by name or id
peers delegates grant Operator --level writer -c <groupId>

# Admin for a while (30m, 2h, or today, meaning until midnight), then back to the grant's own level
peers delegates grant Operator --level admin --for 1h

peers delegates revoke Operator

# Another of your devices (it must trust you as Self)
peers delegates --device <deviceId>
```

`--level` is `reader`, `writer` or `admin`. A raise with `--for` goes over the grant's own
level. For a new grant that's writer in personal and reader in a group. `--json` prints JSON
for any of these verbs.

### `peers packages`: Packages {#peers-packages}

These commands list, inspect, import, reload, activate, and remove packages through the
[System Packages](./Packages.md) contract. They work against the desktop app and against
headless (`--auth-file`). The default is your personal context; add `-c <groupId>` for a
group.

```bash
peers packages                                  # name, id, running version, status
peers packages get <packageId> --json           # versions, runtime state, last error, jobs, reactions, events
peers packages import ./my-package              # relative paths resolve against this shell
peers packages import https://github.com/org/pkg.git
peers packages import ~/peers/packages/new-name --name "New Name"  # rename, or move its folder
peers packages create "My Package" --location ~/code/my-package
peers packages reload <packageId>               # exits 1 if the new version fails to load
peers packages reload --all
peers packages activate <packageId> [<packageVersionId>] [--group]
peers packages promote <packageVersionId> beta [--group] # or stable; reports what the group runs
peers packages list --device <deviceId>         # run on another of your devices (Self trust)
peers packages install <packageId> --from personal -c <groupId>
peers packages uninstall <packageId>
peers packages capabilities --json
```

With `--json`, `list` prints one JSON object per line and every other command prints one
object. A failed operation exits `1` and prints `Error: <message>` to stderr. After a
failed `reload`, the previous code keeps running; `get` shows load errors in
`runtime.lastError`. Changed builds at a released number are refused: bump `version` in
`package.json`, rebuild, and reload. An identical release creates no dev version or device
selection. Single reload restarts the selected version; `reload --all` leaves unchanged
packages running and exits `1` if any package fails. Page refresh also checks folders and
logs failures to the developer console. Import and reload also warn when the folder's SDK is
newer than Peers, without failing the operation (exit `0`). Reload-all identifies each affected
package. Pin `@peers-app/peers-sdk` to the Peers version your devices run, or update Peers.
See [Packages](./Packages.md#requested-and-observed-state).

For a package with [background jobs](../Packages/declaring-a-package.md#jobs), `get` lists them
under **Jobs**: each one's name and where it stands on the device that answered, such as
`running for 2 h`, `done 5 min ago` or `failing (3 in a row), next try in 40 s` with its last
error under it. With `--json` they're in `runtime.jobs`.

For a package with [reactions](../Packages/declaring-a-package.md#reactions), `get` shows each
registered reaction's name and status under **Reactions**. Examples include
`waiting, 12 delivered (1 skipped)`, `delivering, 3 waiting`, `failing (3 in a row)` with its last
error underneath, `looping, paused for 2 min (2 missed)` and `stopped: <reason>`. With `--json`
they're in `runtime.reactions`.

For a package whose events Peers emits from its tables
([`autoEmit`](../Packages/declaring-a-package.md#auto-emit)), `get` lists each binding under
**Events Peers emits (no worker)**: the event, the contract it's on, and what fires it, such as
`itemsChanged  on Calendar Source: Tasks rows added, changed or deleted on any device; changing
title or status; lists itemIds (taskId)`. With `--json` they're in `runtime.running.autoEmit`.

**Renaming a package or moving its folder.** A package keeps the name it was imported with;
`reload` doesn't change it, even when `package.json` does. Import the folder again, from its
new place if you moved it, with the name you want in `--name`. The package keeps its id,
versions, selected version and signing key, and Peers saves the new folder. Each context keeps its own name, so
repeat it with `-c <groupId>` in each group that has the package. Importing in a group also
makes this device run the folder's build there; `peers packages activate <packageId> -c
<groupId>` goes back to the group's version.

`get` also lists each contract the running package uses that nothing on this device serves, as
`Not served here: <contractId> v<version>` (with `--json`, `runtime.running.consumes` entries with
`satisfied: false`). Calls to those fail on this device; not every host serves every system
contract.

A package that requires a contract no package in the context provides is installed but waits
([Waiting packages](./Packages.md#waiting-packages)). The list shows its status as
`waiting for <contract>` (`update waiting for <contract>` while an older version keeps running),
and `install`, `activate` and `reload` succeed and say so. `get` prints each missing contract with
the packages that provide it and the command that adds each one, for example
`peers packages install <packageId> --from <contextId> -c <groupId>`; with `--json` that report is
under `requirements`.

`promote` says what the group runs, including when it already selected that version.
If the selection stays unchanged, it explains why and gives the activation command.
Add `--group` to select the release for the group and follow it here (Admin), preserving
pin and update policies. If activation fails, promotion is kept; retry activation.
A Peers host too old for `--group` still promotes, but `promote` exits `1` and gives the
`activate ... --group` command to run. JSON results include optional `groupActivePackageVersionId`, `groupRunsPromotedVersion`,
and `activationNote` fields.

When the group's version **isn't on this device**, `get` warns that it may not have synced
yet (`requested.groupVersionMissing` in JSON). Wait for sync, or select an available release
with `peers packages activate <packageId> <packageVersionId> --group` (Admin; same `-c <groupId>`).

`--device` targets must trust you as Self. In personal context, another account's device
with that trust is reached only over a direct connection (for example on the same network),
and the call runs in that device's own personal context. An explicit `-c <groupId>` keeps
the call in that shared group and can use the mesh. See
[Administering your other devices](./Packages.md#administering-your-other-devices).

### `peers git`: Git repositories {#git}

Share, list, clone and inspect repositories shared through the [Git package](./Git.md).
A repository is a name, a repository id, or a `peers://` URL. In a working copy with a
`peers://` remote, `status`, `policy` and `adopt` default to that repository and its group.
An explicit `-c` must agree with a URL's context, including `-c personal`.

```bash
peers git share [name] -c <groupId>      # in a working copy: share it, add a "peers" remote, push
peers git list -c <groupId>              # repositories and their peers:// URLs
peers git clone <repo> [dir] -c <groupId>
peers git status [repo]                  # branches, their states, copies to this device
peers git policy [repo]                  # shared branches and maintainers
peers git policy [repo] --branch main --maintainers alice,bob [--threshold 2]
peers git policy [repo] --remove-branch release
peers git policy [repo] --default-branch main [--remove-branch master]   # owner: change the default
peers git adopt [repo]                   # Admins: adopt a repository whose owner left
peers git doctor -c <groupId>            # check Git, the helper, Peers and the package
```

`share` uses the folder's name unless you give one, and makes the current branch the shared
default branch (`--default-branch` picks another). `--no-push` adds the remote without
pushing; `--remote <name>` names it. In a package's folder it also records the URL as the
package's source when the package has none. `policy --default-branch` makes an already shared
branch the default, the one clones check out ([Git](./Git.md#change-the-default-branch)).
Maintainers are named by their branch prefix or user id. Every command takes `--json`; Git's progress then goes to stderr. `doctor` exits
`1` when a check fails. With detached HEAD, check out a branch before sharing, or use
`--no-push` to create an empty remote.

### `peers new-id`: New ids {#new-id}

```bash
peers new-id        # one new Peers id
peers new-id 5      # five, one per line (at most 1000)
```

Prints new Peers ids for a package, contract, or screen: 25 letters and digits, the same kind
`newid()` from `@peers-app/peers-sdk` makes in code. It runs locally, so the app needn't be
running.

### `peers contracts add`: Contract declarations

From your package folder, generate a declaration from a contract registered on the running host:

```bash
peers contracts add <contractId>@<version> -c <groupId>
peers contracts add <contractId>@<version> --check --json
```

The default context is personal. The command writes `src/contracts/<name>.v<version>.ts`; for a
[UI contract](../Packages/ui-contracts), a `declareUIContract(...)` declaration of its pieces.
`--dir <folder>` selects the local package folder; `--out-dir <folder>` is relative to it;
`--name <Name>` changes the export name. `--device <deviceId>` reads another device that
trusts you as Self, while writing locally. `--json` prints `{ path, exportName, changed }`.
`--check` writes nothing and exits `1` if the declaration is missing or out of date.

If the contract isn't registered, use the offline route:
`peers-package contract add <module#export|bundle|json>`. Both routes produce the same declaration;
see [contract declarations](../Packages/declaring-a-package#getting-a-declaration-you-dont-have).

## Data contexts

By default, the CLI operates on your personal data. To work with a group's data, pass the `-c` flag with a group ID:

```bash
peers -c <groupId> "What are our shared tasks?"
peers db Tasks -c <groupId>
peers tools run "add-to-shopping-list" '{"name": "milk"}' -c <groupId>
peers db query "SELECT * FROM GroupMembers" -c <groupId> --device <deviceId>
```

For remote database, tool, and log operations, the context is resolved on the target device.
Options that take values require an explicit value. In particular, a trailing `--device`
or `--device` followed by another flag is an error and never falls back to local execution.

## AI agent integration

The CLI makes Peers fully accessible to AI coding assistants and automation scripts. An AI agent can:

- Query data with `peers db query "..."` and get structured JSON with `--json`
- Discover direct targets with `peers devices` and add `--device <deviceId>` to remote operations
- Run tools with `peers tools run` to create tasks or set timers
- Import, reload, and diagnose packages with `peers packages` (JSON output and exit codes)
- Share, clone, and inspect Git repositories with `peers git` (`--json` throughout)
- Inspect and interact with the UI via `peers ui`, and see it by opening the file `peers ui screenshot` prints
- Tail logs for debugging with `peers logs -f`

## Architecture

By default, the CLI connects to the running Peers desktop app via a local WebSocket
(Socket.IO). Each time the app starts, it writes a new token to `~/peers/cli/cli-auth.json`.
Keep that file private. Anyone with the token can act as you in Peers on this device. On macOS
and Linux, both the desktop app and `peers-headless` restrict their auth files to your account
(mode `600`).

When you call a tool directly with `peers eval`, the tool sees
[`ctx.caller.kind`](../Packages/declaring-a-package.md#ctx-caller) set to `"local"` on this
device and `"device"` on another device. If you use `peers ui click` to press a button in an
isolated package screen and that screen calls a tool directly on this device, the tool sees
`"screen"`.

Commands for contacts, groups, invites, folders, keys, packages, tools, `ui`, and
`app restart|quit` call versioned system contracts over that socket. The `db` command still
uses the desktop RPC bridge, which is being migrated to contracts. Remote operations use that
desktop as a bridge to a versioned System Device Operations or System Telemetry contract over
an existing verified device connection.

On a device that trusts your account as [Self](./Trust.md), you can check status, run
read-only database queries, look up and run tools, and read logs. To [read a contract
table](#repl) with `readTable`, both devices must also be signed in to the same account.
For UI control and restart or quit, see [System Host Shell](./Host-Shell.md).
For package administration, see [System Packages](./Packages.md).

Configuration is stored at `~/peers/cli-config.json`.

## Troubleshooting

### Windows: `EPERM` in an agent's terminal

In some sandboxed terminals on Windows, such as a Codex PowerShell session, even `peers --version` fails before the CLI starts, with an `EPERM` error from `lstat` on your user folder. Node checks every folder above the CLI script when it starts, and the sandbox refuses that check.

Peers versions after 0.33.20 start the CLI with Node's `--preserve-symlinks-main` flag, which skips the check. Peers rewrites the `peers` launcher (`%USERPROFILE%\.local\bin\peers.cmd`) each time it starts, so updating Peers is all it takes.

On an older version, set the flag yourself in the same PowerShell session:

```powershell
$env:NODE_OPTIONS = '--preserve-symlinks-main'
peers app status
peers devices
```

## Related topics

- **[System: Tools](./Tools)** — defining and using tools that the CLI can execute.
- **[System: Tables](./Tables)** — the data model behind `peers db`.
- **[System: Packages](./Packages)**: the contract behind `peers packages`.
- **[System: Git](./Git)**: the package behind `peers git` and `peers://` remotes.
- **[System: Host Shell](./Host-Shell)**: the contract behind `peers ui` and `peers app restart|quit`.
- **[System: Invites](./Invites)** — the invite model behind `peers contacts`, `peers groups`, and `peers invites`.
