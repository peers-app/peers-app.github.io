# Telemetry

Every device keeps its own logs, metrics, contract calls and alerts, in a telemetry database of its
own. Metrics come from three sources:

- **Log lines.** A line keeps its text for people to read, and whatever data was logged with it.
  Metric definitions pick lines out by that data, or by patterns in the text, and measure them as
  they're written.
- **Contract calls.** Every call Peers routes is timed, with no log line: which contract and
  operation, which package served it, who called, in which group, and whether it failed.
- **Resource samples.** Once a minute: memory, CPU, event-loop delay, and on the PWA long tasks.
  Database sizes every 15 minutes.

A metric is kept per minute, hour and day, with counts, sums, averages and percentiles. It outlives
the lines it came from: logs are kept for a week, minute rows for two days, hour rows for 90 days
(30 on the PWA), and day rows indefinitely.

If the device's clock is set to another time, metrics and alerts go on from the new time, adding
to what the hour and day it moves to already hold. What was measured before the change stays at
the time the clock gave then. A change of up to a minute and a half is waited out.

If the telemetry database is damaged, Peers replaces it with a new, empty one at startup, and
logs where the old one went:

- **Desktop and Services** keep it beside the new one, as `…_telemetry.unusable-<time>.sqlite`
  (with its `-wal` and `-shm`) in the databases folder, `~/peers/data/dbs/` on desktop.
- **Headless** keeps it as `telemetry.unusable-<time>` in its data folder
  (`~/peers/headless/data/` by default).
- **The PWA** deletes it.

A kept copy is only there in case you want to recover something from it; delete it when you
don't. A database that's only busy or locked, or on a full disk, is kept and tried again next
time, and until then metrics and alerts work in memory only.

**Alerts** watch metrics. Each device checks them once a minute against its own metrics, and an
alert that fires notifies you, or calls a tool. When its condition stops holding it resolves, and
its notification is withdrawn. When notifications are enabled, each firing gets its own,
however soon it follows the last one.

An alert counts matching values in its window, including those from before you created it or
before Peers restarted. Peers resumes alerts that were firing. A value logged in the minute
Peers quit in can still fire or resolve an alert when Peers starts again (a package's alert
only if the package loads before the first minute closes after startup). If an alert was still
pending, its run of consecutive checks (`forMinutes`) starts over. Minutes when Peers wasn't
running have no values, so an alert that watches for missing activity can fire soon after Peers
starts again if it was off for longer than the window.

If a package stops providing a metric you watch, or is still loading after a restart, its last
values count until they leave the window or another owner takes over the metric. When you remove
the last running copy of a package, Peers withdraws notifications from the package's own alerts.

Metrics stay on the device that computed them. You can read your other devices over the network
with Monitoring, `peers logs --device`, or `peers eval`. You can also read a connected device
that belongs to another account, such as a kitchen display, if it trusts you as
[Self](./Trust.md#giving-self-to-another-account).

## The Monitoring app

**Monitoring** (in Apps) shows one device's telemetry at a time, and every device's at a glance
in **All devices**. Pick the device at the top right: this one, any of your own devices, or
another account's device that trusts you as Self while it's connected to this one. Another
account's device is listed with the account's name first, as in "Blair · Laptop", or just
"Kitchen" when the device has its account's name. Monitoring reads other devices over the
network. If a device connects or its owner changes your access while Monitoring is open,
choose **Refresh** in **All devices** to update the list. Monitoring has seven sections:

- **Overview:**
  - errors, call p95 and failed dials over the last 24 hours, each with an hourly trend, and the
    telemetry database's size;
  - what's firing, and the latest firings.
- **All devices** lists your devices, including offline ones, and the other accounts' devices
  shown in the picker. Each row shows how many alerts are firing, errors and call p95 over the
  last 24 hours, and the telemetry database's size. A row says when the device is unreachable,
  refuses access, or runs a version without telemetry. Hover over the message for details.
  Select a device's name to open its Overview.
- **Metrics:** a chart of any metric over 1 hour to 30 days, with the statistic and the label to
  split it by, a histogram for distributions, and a table.
- **Alerts:** each alert's state and firings. Create, edit and delete your own alerts here.
- **Definitions:** every metric and alert definition, where it came from, and any a device
  stopped. Create, edit and delete your own here. They're saved on this device and sync to your
  others, even while you're looking at another one.
- **Logs:**
  - it follows new lines, with **Pause**;
  - filters by level, words, source, package, group, process, event or trace;
  - opens a line to its data;
  - **Clear** deletes this device's stored lines only.
- **Calls:** the latest contract calls, or the slow and failed ones. A trace shows its calls as a
  tree, linked to the lines logged in it.

On another account's device, the metrics and alerts its owner defined are marked **Owner's**
instead of **Yours**. You can read them there, but you can't edit or delete them. What you
create while looking at that device is still saved to your account, so it runs on your own
devices and not on that one.

Console Logs is now Monitoring's Logs section; a saved Console Logs tab opens it.

## Reading telemetry from the CLI

Logs:

```bash
peers logs -f                         # follow this device's lines
peers logs -e --since 60              # errors in the last hour
peers logs --event sync.finished      # one kind of line, with its data
peers logs -p worker -s "Kube Tools"  # what one package's worker logged
peers logs --device <deviceId> -f     # follow a remote device's lines
```

Everything else is in the **System Telemetry** contract, which `peers eval` reaches as
`peers.Telemetry`:

```bash
peers eval 'peers.Telemetry.listMetrics()'
peers eval 'peers.Telemetry.queryMetric({ metricId: "calls.duration", groupBy: ["contract"], stats: ["count", "p95"] })'
peers eval 'peers.Telemetry.queryMetric({ metricId: "sync.duration", histogram: true })'
peers eval 'peers.Telemetry.readSpans({ notableOnly: true })'   # slow and failed calls
peers eval 'peers.Telemetry.alerts()'
peers eval 'peers.Telemetry.status()'                           # database size, rows, stopped definitions
```

To read another of your devices by name, use `peers eval 'Devices.pc.peers.Telemetry.status()'`.
For a connected device on another account that trusts you as Self, use its device ID from your
Personal context, as in `peers eval 'peers.Telemetry.on("<deviceId>").status()'`.
See [Contracts at a prompt](CLI.md#repl).

| Tool | What it does |
| --- | --- |
| `readLogs` | Stored lines, newest first. Filter by level, source, package, group, process, event, trace, words or time. Pass `after` (a `logId`) to follow new lines, oldest first, or `before` to page back. |
| `clearLogs` | Delete this device's stored lines. Metrics stay. |
| `ingestLogs` | How Peers' own window on this device stores the lines it logs. A line without a level, a time and text is skipped, and `ingested` counts the ones taken. Packages and other devices can't call it. |
| `listMetrics` | Every metric this device has: kind, unit, labels, series, when it last had a value. |
| `queryMetric` | A metric over time: per `minute`, `hour` or `day` (chosen from the range unless you say), `count`, `sum`, `avg`, `min`, `max`, `last`, `p50`, `p90`, `p95`, `p99`, kept apart by the labels in `groupBy`, and with `histogram: true` the whole range's histogram. `where` keeps only the series whose labels equal its values; `exclude` leaves out those whose labels equal all of its values, as in `exclude: { contract: "System Telemetry" }` to leave out a monitor's own reads. |
| `readSpans` | The latest contract calls, or only the slow (a second or more) and failed ones, which are kept a day. Filter by contract, provider, caller or trace. |
| `alerts` | Each alert's state (`ok`, `pending`, `firing`), and its recent firings. |
| `status` | Telemetry's own health. Alerts this device refused are under `stoppedAlerts`. |
| `listDefinitions` | Every metric and alert definition: Peers', packages' and yours, and any this device stopped, with why. |
| `saveMetricDefinition`, `deleteMetricDefinition` | Your metric definitions. |
| `saveAlertDefinition`, `deleteAlertDefinition` | Your alerts. |

Peers 0.35.7 and earlier called alerts triggers. If you read another device's alerts, update
both devices. An alert you save with a newer Peers won't run on a device still on 0.35.7 or
older. In scripts, read `alerts` instead of `triggers` from `alerts` and `listDefinitions`, and
`stoppedAlerts` instead of `stoppedTriggers` from `status`.

Peers still reads your saved alerts. Check any that use the old names.

- If an action calls `saveTriggerDefinition` or `deleteTriggerDefinition`, change the tool to
  `saveAlertDefinition` or `deleteAlertDefinition`. In the arguments, rename `triggerId` to
  `alertId` inside `definition` for a save or at the top level for a delete.
- If you filter calls to either tool, update `where.op` or `ratioWhere.op` in alerts and
  `where.op` or `exclude.op` in queries. New calls use `tool.saveAlertDefinition.run` and
  `tool.deleteAlertDefinition.run`. Past calls keep their original labels.
- A tool your alert calls now receives the id as `alert.alertId`. Update any tool that expects
  `alert.triggerId`.

Another device's telemetry can be read, not changed: clearing logs, and saving or deleting
definitions, work only on the device you run them on. Your definitions sync to your other devices.

A package sees its own lines and metrics and the calls it made or served. To let it read all
telemetry, grant it **Acts for you** at Reader or above in Personal on the device being read.
Packages declare their definitions in their manifests. Only you can clear logs or change your
definitions.

### Metrics Peers keeps

| Metric | What it measures |
| --- | --- |
| `calls.duration` | Every contract call's duration in ms, by `contract`, `op` (`tool.writeTask.run`), `provider`, `caller` (a package, `user`, or `device`), `groupId`, `where` (`local`, `in`, `out`) and `outcome` (`ok`, `error`, `denied`, `timeout`). Caller and group are kept at minute resolution only. |
| `calls.bytesIn`, `calls.bytesOut` | The size of a package's calls: its arguments, and the result it got back, in characters as sent. Same labels as `calls.duration`. |
| `startup.ms` | How long the app took to start, by `stage` and process: `device-ready`, from the start of the device's startup (on the PWA, from the page opening), and on the PWA also `first-screen`. |
| `startup.phase.ms` | On the PWA, how long each phase of the start took, by `phase`. |
| `frames.boot.ms` | How long each [isolated screen](../Packages/isolated-screens.md#how-a-screen-starts)'s frame took to reach each phase of its start, in ms from its frame being added: `hello`, `boot`, `ready`, `init` and `drawn`, by `phase`, `kind` (`screen`, `piece`, `widget`), `first` (the window's first frame, or a `later` one) and process. Each frame also logs one `frame.boot` line with all its times, and the priming frame a `frame.prime` line. |
| `workers.start.ms` | How long each package's worker took to start, in ms from the call that needed it: `source` (its code read, for a package whose code is read at its first start), `session` (the worker up and ready for its code) and `ready` (its code ran and its `onStart` hooks finished), by `phase`, `mode` (`sandbox`, `privileged`), `first` (the process's first worker, or a `later` one) and process. Each start also logs one `worker.start` line, ready or failed, with its package, what started it (`reason`: `tool`, `member`, `subscribe`, `event`, `job`, `reaction` or `start`) and its times. |
| `resource.rssMB`, `resource.heapMB`, `resource.cpuPercent`, `resource.eventLoopLagMs` | The process's memory, CPU and worst event-loop delay each minute. The delay leaves out time the process wasn't running at all, such as a laptop asleep or an app the operating system paused in the background. |
| `resource.dbMB` | Each open database's size, by `name` (a group id, or `personal`), read every 15 minutes. An alert on it needs a window of 15 minutes or more. |
| `resource.longTasks`, `resource.longTaskMs` | On the PWA, main-thread tasks over 50 ms. |
| `logs.lines`, `logs.errors`, `logs.warnings` | Lines logged, by level, process, package and source; errors also by `error.name`. |
| `sync.duration`, `sync.items` | Each sync with another device, by group. |
| `sync.wait` | How long a sync waited to start, in milliseconds, by group. A slow device can delay changes from other devices in the same group. A sync records its wait when it finishes pulling changes, even if it reports an error afterward. A sync skipped because the group is caught up adds no sample. |
| `mesh.attempt.duration`, `mesh.attempt.failures`, `mesh.lost`, `mesh.episode.duration` | Connection attempts, failures by reason, lost connections, and how long reaching every device took. |
| `rpc.retries` | Calls retried after a timeout or an error. |

Log lines from a package's provider count in the `logs.*` metrics, by package. They don't count
in Peers' other metrics, even when they use an event such as `sync.finished`. Your own metric
definitions can still match those lines.

## Logging data

In Peers host code or a package provider, pass an object to `console.log` to record
structured fields.

```ts
console.log("Sync finished", { event: "sync.finished", groupId, items, ms });
```

The text arguments make the message. The first plain object is the line's **data**, and three of
its keys become the line's own fields: `event` (a stable name for what happened), `groupId` and
`traceId`. An `Error` becomes `data.error`, with its `name`, `message` and `stack`. Anything
else goes in `data.args`. A message starting `[Module]` gets that module as its source.

A message is kept up to 8,192 characters, and its data up to 16,384 characters of JSON (longer
data is kept cut, under `truncated`). A line logged more than 10 times in 5 seconds, with the
same text, still counts in metrics, but only the first 10 are stored.

In Peers host code, use `Logger.metric` to measure something without storing or printing a line.

```ts
import { Logger } from "@peers-app/peers-sdk";

const log = new Logger("Importer");
log.info("Imported", { event: "import.done", rows: 1200, ms: 340 });
log.metric("import.queue", { depth: queue.length }); // feeds metrics; no line is stored or printed
```

Peers records provider output with the package's ID on each line. In a sandboxed provider,
log the fields a metric needs in a small, JSON-serializable object. Log an error's name and
message as fields if the metric needs them, since a sandboxed provider logs an `Error` as text.
Keep each provider `console` message, including its fields, comfortably below 8,192 characters.
Messages that exceed the output limit arrive as shortened text and lose their structured fields.
For warnings and errors from a package screen, look for `[Package name screen]` in the host's
logs. These messages arrive as text without a package ID or structured fields.

## Metric definitions

A definition is data: which lines it picks out, what it measures, and how it splits them into
series.

```json
{
  "metricId": "import.duration",
  "description": "How long an import took, by source",
  "unit": "ms",
  "kind": "distribution",
  "match": { "event": "import.done" },
  "value": "ms",
  "labels": ["source"]
}
```

- **`kind`**:
  - `count` counts matching lines, or sums `value` when one is given;
  - `distribution` keeps a histogram of `value`, for percentiles;
  - `gauge` keeps `value` as a level: last, min, max, average.
- **`match`** picks lines by any of:
  - `event`, `levels`, `source`, `packageId` and `process`;
  - `where`, paths that must equal values;
  - `has`, paths that must be present;
  - `message`, with `prefix`, `contains` and `pattern`.
- **Paths** name a place in the line's data, nested with dots (`durationMs`, `failure.reason`).
  They can also name one of the line's own fields: `$level`, `$source`, `$packageId`,
  `$groupId`, `$process`, `$event` or `$traceId`.
- **`value`** is the path holding the number. A distribution and a gauge need one.
- **`labels`** are up to 4 paths that split the metric into series. Changing them starts new
  series: values already recorded keep the labels they were recorded with, so `where` finds them
  by their old names.

A metric keeps up to 200 detailed series per UTC day, across restarts. Further values count
under `(other)`. Call metrics still split those values by `where` and `outcome`. A `contract`
label keeps its value if it matches a built-in contract name, such as `System Telemetry`.
Other contract names appear as `(other)`.

### Text patterns

When a line carries no data, match its text. A regular expression's named groups become
`$match.<name>` paths:

```json
{
  "metricId": "legacy.sync",
  "description": "Syncs, from the old text line",
  "kind": "distribution",
  "match": { "message": { "prefix": "Sync finished", "pattern": "(?<items>\\d+) items, (?<ms>\\d+)ms" } },
  "value": "$match.ms"
}
```

Data is more dependable: a reworded message silently stops a pattern from matching. Three guards
keep a pattern from slowing the device:

- **Only the first 2,000 characters of a message are matched.**
- **A pattern that can blow up is refused when it's saved:** one that repeats a group which
  itself repeats (`(a+)+`), repeats a group of alternatives (`(a|b)*`), or uses backreferences.
- **A definition whose pattern runs too slow is switched off** on that device: 20 ms on one line,
  or 100 ms in a minute. `listDefinitions` and `status` say which and why. It stays off until the
  definition changes, or Peers restarts on that device.

### Your definitions

`saveMetricDefinition` stores a definition in your Personal group. It syncs to your devices, and
each one computes it from its own lines:

```bash
peers eval 'peers.Telemetry.saveMetricDefinition({ definition: { metricId: "voice.slow", description: "Slow voice turns", kind: "count", match: { event: "voice.turn" }, labels: ["$groupId"] } })'
```

A metricId is letters, digits, dots, dashes and underscores, at most 100 characters. It can't
take one Peers or a package uses, nor start with `calls.`, `logs.` or `resource.`, which are
Peers' own.

## Alerts

```json
{
  "alertId": "slow-calls",
  "description": "Contract calls slow at the 95th percentile",
  "metricId": "calls.duration",
  "where": { "where": "local" },
  "stat": "p95",
  "windowMinutes": 10,
  "op": ">",
  "threshold": 500,
  "minCount": 50,
  "forMinutes": 2,
  "action": { "notify": { "title": "Contract calls are slow" } }
}
```

- **`alertId`** names the alert: letters, digits, dots, dashes and underscores, at most 100
  characters.
- **`where`** keeps only the series whose labels equal these.
- **`stat`** is the value compared, over the last `windowMinutes` (1 to 60):
  - `count`, `sum`, `avg`, `min`, `max`, `last`, `p50`, `p90`, `p95` or `p99`;
  - or `ratio`: the share of the window's count whose labels also match `ratioWhere`, as in
    `{ "stat": "ratio", "ratioWhere": { "outcome": "error" }, "op": ">", "threshold": 0.1 }`
    for an error rate.
- **`minCount`** ignores the window until it holds that many values.
- **`forMinutes`** is how many checks in a row the condition must hold before the alert fires.
- **`action`** is either or both of:
  - `notify` (`title`, optional `body` and `level`): a notification to you, saying which device
    and what was measured;
  - `tool` (`contractId`, `version`, `toolName`, optional `args` and `providerPackageId`): a tool
    called as you. Its arguments also get `alert`, with the firing's details and the device.

Save yours with `saveAlertDefinition`. Like your metric definitions, alerts sync to your
devices, and each device checks its own metrics.

## Declaring a package's metrics and alerts

A package can declare metrics on its own lines and alerts on its metrics. This example
measures the rows of each `console.log("Imported", { event: "import.done", rows })` in a
provider.

```ts
export default definePackage((pkg) => {
  pkg.packageId = "00mx...";
  pkg.version = "1.2.0";
  pkg.metrics = [
    {
      metricId: "importer.rows",
      description: "Rows each import wrote",
      kind: "distribution",
      match: { event: "import.done" },
      value: "rows",
    },
  ];
  pkg.alerts = [
    {
      alertId: "importer.failing",
      description: "Imports failing",
      metricId: "logs.errors",
      where: { $packageId: "00mx..." },
      stat: "count",
      windowMinutes: 15,
      op: ">",
      threshold: 5,
      action: { notify: { title: "Imports are failing" } },
    },
  ];
});
```

- **A package's metrics see only its own lines.** Peers adds the package filter itself.
- **A package's alert can watch:**
  - its own metrics;
  - Peers' call metrics (`calls.duration`, `calls.bytesIn`, `calls.bytesOut`), counting only the
    calls it served or made;
  - Peers' log metrics (`logs.lines`, `logs.errors`, `logs.warnings`), counting only its own
    lines.
- **A package reads only its own telemetry:** its lines, its metrics, the calls it served or
  made, and its alerts' firings. Unless you granted it **Acts for you**, its `listMetrics`
  shows Peers' call metrics without their series count or last activity.
- **Its notification comes from the package.** A tool action calls one of the package's own
  tools.
- **Name metrics after the package** (`importer.rows`). One whose metricId is already taken is
  skipped. A metricId that changes hands (a package takes one your definition used, or another
  package declares one a removed package had) starts over: its earlier history stays with
  whoever recorded it.
- **Limits:** at most 50 metrics and 20 alerts. `peers-package build` checks each definition,
  as saving one does.
- **Peers version:** a Peers that predates `metrics` or `alerts` in a manifest refuses a package
  that declares them. `alerts` needs a Peers newer than 0.35.7.
- **`pkg.triggers` is now `pkg.alerts`, and each alert's `triggerId` is now its `alertId`.**
  `peers-package build` fails a package that still sets `pkg.triggers`, and says to rename it. A
  package built before the rename keeps loading, and its alerts keep running: its manifest lists
  them under `triggers`, each with a `triggerId`, which Peers still reads. A tool its alert calls
  gets the alert's id as `alert.alertId` now, not `alert.triggerId`.
