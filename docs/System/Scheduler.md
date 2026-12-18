---
sidebar_position: 12
---

# System Scheduler

Use System Scheduler (`system.scheduler`) to run one of your isolated package's tools later on this device. Call `schedule` with the time and the tool to wake.

It is available on desktop, headless and the PWA. On the PWA, scheduled work runs only while
the app is open and the browser allows it to run. Overdue schedules catch up when the page
resumes or the app is reopened. Keep the owning Peers tab open for timely alarms.

## Calls

`schedule` takes `at` (epoch milliseconds), `contractId`, `version`, `toolName`, and an optional JSON `payload`. The host returns `scheduleId`. `cancel` removes one schedule owned by the calling package. `list` returns schedules in the call's data context. An isolated caller sees only its own.

A package can schedule only a tool on a contract it provides. The tool runs using the signed-in user's current access level, subject to the delegated limits described below. Normal tool authorization still applies. The payload is capped at 32,000 characters. `at` must fall within 366 days.

### Who a wake-up runs as

When a person's call leads to the schedule, the wake-up runs as that person. That covers someone using the package's screen, the CLI, or another of their own devices, with the package scheduling as part of that work. It has to be the user signed in on this device. The scheduled tool can then call another package's exposed tools (as through their Voice Skill), within the original call's delegated limits. Access is checked again when it wakes: a lowered role applies, but a raised one doesn't add access the original call didn't have. Schedule each follow-up from the tool handling that step to carry the user forward.

Work a package schedules on its own wakes without a user. That includes a schedule made from a wake-up that wasn't for a person, from an event or table subscription set up at startup, or from another group member's call. Such a wake-up can run the package's own tools and use its own data, but calls that need a signed-in user are refused. `list` doesn't say which kind a schedule is.

A wake-up booked by a package's [job](../Packages/declaring-a-package.md#jobs) or [reaction](../Packages/declaring-a-package.md#reactions) is in between. It runs as the person signed in on the device, as the job or reaction does, so calls that need a signed-in user work. Like the job or reaction, it isn't something the person did, so it can't use their [Acts for you](./Delegates.md) grant. The same goes for a wake-up booked from a subscription's callback, when a person's call opened the subscription.

Official Timers' `fire-timer` and News' `refresh` require Writer (40), matching their
ordinary write/refresh operations. Writers may call these tools directly as well. Losing
Writer access can stop their scheduled callbacks; scheduling does not grant Self authority.

### A wake-up, a reaction or a job

Book a wake-up for work at a time: a timer, a reminder, a daily refresh. To act on rows as they
change, declare a [reaction](../Packages/declaring-a-package.md#reactions). For work that should
keep going while Peers runs, such as syncing or holding a connection open, declare a
[job](../Packages/declaring-a-package.md#jobs) instead: Peers starts it shortly after it starts
and keeps it running, with no schedule to book again. Work that repeats every few minutes
while Peers runs, such as checking a feed, fits a job that waits between rounds with
[`ctx.sleep`](../Packages/declaring-a-package.md#ctx-signal).

## Device local

Schedules stay on the device where they were created. They do not sync. A timer created on another device gets a local alarm on this device only when something on this device schedules it, or when a screen or widget on this device is open and does the work itself.

When every device books the same thing for itself, such as a reminder, each one fires it. If the scheduled tool notifies, send it with System Notifications' `once` and a key that names the occurrence, so the copies are one notification ([Notifications](./Notifications.md)).

A time that is already past runs as soon as possible.

## Delivery

Pending schedules survive closing and reopening Peers. You do not need to open a package's
screen or schedule another call to resume them. Future wake-ups wait until their due time;
overdue wake-ups run after Peers starts.

Schedules are one-shot attempts, not guaranteed delivery. A missing package, denied access,
or failed tool does not block other schedules. A crash at delivery time can lose a wake-up.
If your package schedules another attempt, make the tool safe to run more than once.

For recurring work, try to book the next wake-up before starting work or checking
`ctx.signal`. A wake-up can start with its signal already aborted during an update or quit.
The version active when the next wake-up runs handles it.

Then check `ctx.signal?.aborted` between steps, and return promptly once it's true. When Peers
quits, tries an update, or turns off or removes the package, running calls have up to
3 seconds to save progress and return. During that grace period, `schedule`, `cancel` and
`list` keep working. When Peers quits, a wake-up that starts after the grace period ends
can fail to book its next run. The tool's deadline still applies
([Stopping on time](../Packages/declaring-a-package.md#ctx-signal)). Leaving or turning off a
group gives no grace period: its packages' calls to Peers, these included, stop working at
once.
