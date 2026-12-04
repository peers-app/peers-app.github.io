---
sidebar_position: 4.5
---

# Reporting time to Desk

Desk shows where a person's time went, and it doesn't keep that time itself. Each app keeps the
time spent on its own things and answers for it through the **Time Log** contract: Tasks for
tasks, Calendar for meetings. Desk lists every provider in a group, reads their entries, and logs
time through the app that owns the thing. Provide Time Log when people spend time on your
package's things and would want it counted.

Time Log's contract id is `00mx83gg1j5zp8teh7c2fv75j`, version 1. It's beta: its shape changes in
place, each addition optional, until a stable release of any provider freezes it.

## Providing Time Log

Desk declares Time Log in `desk/src/contracts/time-log.ts` (`TimeLog`). Generate your copy, and
implement it:

```bash
npx peers-package contract add ../desk/src/contracts/time-log.ts#TimeLog
```

```ts
import { definePackage, implementContract } from "@peers-app/peers-sdk/define";
import { TimeLog, timeLogEntriesChanged } from "./contracts/time-log.v1";

export const MyTimeLog = implementContract(TimeLog, {
  tools: {
    "time-log-list": async ({ from, to, userId }, ctx) => ({ entries: await entriesIn(ctx, from, to, userId) }),
    "time-log-add": async (input, ctx) => ({ entry: await logTime(ctx, input) }),
    "time-log-remove": async ({ entryId }, ctx) => ({ removed: await removeOwnEntry(ctx, entryId) }),
  },
});

export default definePackage((pkg) => {
  pkg.provides(MyTimeLog);
  // Tell Desk when your time changes, here or by sync.
  pkg.onStart(watchMyTime);
});
```

Keep the time in your own table. It doesn't need to be in a contract: list it in `pkg.tables`.

## Entries

An entry is one person's stretch of time on one of your things:

| Field | |
|---|---|
| `entryId` | The entry's id in your package. |
| `subjectKind` | What it's on, such as `"task"` or `"event"`. One package may have several kinds. |
| `subjectId` | The thing's id in your package. |
| `occurrenceKey` | Which occurrence of a repeating thing, when it repeats. Optional. |
| `title` | The thing's title as you read it, so Desk can show the entry without asking again. Optional. |
| `userId` | Whose time it is. |
| `seconds` | How long. |
| `startAt`, `endAt` | When it began and ended, epoch ms, when you know. Optional. |
| `loggedAt` | When it was logged, epoch ms. |
| `note` | What the person said about it. Optional. |
| `measured` | `true` for time your app measured (time spent in it), rather than time the person logged. Optional. |

## The tools

- **`time-log-list`** (Reader) takes `from` and `to` (epoch ms, `to` not included) and an optional
  `userId`, and returns the entries whose `startAt`, or `loggedAt` when there's no start, falls in
  that window, everyone's unless `userId` is given.
- **`time-log-add`** (Writer) logs time to one of your things for the caller (`ctx.callerUserId`):
  `subjectId`, `occurrenceKey` when it repeats, `seconds`, and optionally `startAt`, `endAt` and
  `note`. Refuse a thing that isn't in the group. Your copy of the declaration keeps the types but
  not the limits, so check them yourself: `seconds` is a whole number above zero and at most a
  week, and a note is at most 2,000 characters.
- **`time-log-remove`** (Writer) removes one of the caller's own entries, and refuses anyone
  else's. It returns `removed: false` for an entry that isn't there.

Send **`entriesChanged`** (`{ subjectIds }`, optional) a moment after your entries change,
whoever changed them: subscribe to your table in `onStart`, and send one event after a burst. The
payload is a hint; Desk reads the entries again.
