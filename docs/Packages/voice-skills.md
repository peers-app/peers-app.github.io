---
sidebar_position: 4
---

# Voice skills

A voice skill is a package that provides the Voice Skill contract. Voice Hub doesn't know the
package when it's built. It lists every provider of Voice Skill, and calls the tools of the
contracts each one **exposes**, on that provider, as the person speaking.

Voice Skill's contract id is `00muxgugn6xvs8f2r80ru205t`. Implement **version 2**. Version 1, with
its catalog and `invoke`, is [retired](#voice-skill-v1).

## Providing Voice Skill

Voice Hub declares Voice Skill in `voice-hub/src/contracts/voice-skill.ts` (`VoiceSkill`). Generate
your copy of the declaration, and implement it with your widget and the contracts you expose:

```bash
npx peers-package contract add ../voice-hub/src/contracts/voice-skill.ts#VoiceSkill
```

```ts
import { deviceVar, implementContract } from "@peers-app/peers-sdk/define";
import { VoiceSkill, type VoiceSkillObservables } from "./contracts/voice-skill.v2";

export const NewsVoiceSkill = implementContract(VoiceSkill, {
  observables: {
    widget: deviceVar<VoiceSkillObservables["widget"]>("voiceSkillWidget", {
      defaultValue: {
        peersUIId: newsWidgetId,
        iconClassName: "bi-newspaper",
        order: 40,
      },
    }),
  },
  exposes: [News],
});

// In definePackage:
pkg.provides(News);
pkg.provides(NewsVoiceSkill);
```

- **`exposes`** lists contracts your package provides whose tools Voice Hub may call. Voice Skill
  itself has no tools. The rules are in
  [Exposing your contracts through a hub's contract](./declaring-a-package#exposing-your-contracts-through-a-hubs-contract).
- **`widget`** says whether you have a widget in Voice Hub, with its title, icon and order, or is
  `null` when you have none. The widget itself is a piece of the Voice Skill Widget UI contract
  ([below](#contextual-widget)).
- **Keep `widget` in a package variable,** with the value as its `defaultValue`, as above, and
  don't write to it. Peers then reads it for Voice Hub without starting your package, which
  matters on a phone, where Voice Hub reads every skill in the group as it opens. An
  `observable()` works too, but each read starts your package's worker. To change the widget,
  change the default in a new release; a value written to the variable would outlast it.
- **The `contract add` command** works next to Voice Hub's source, as in the Peers repository.
  Without it, generate the copy from a skill's `dist/package.bundle.js` (add
  `--contract 00muxgugn6xvs8f2r80ru205t@2`) or from a running Peers with a skill installed: see
  [Getting a declaration you don't have](./declaring-a-package#getting-a-declaration-you-dont-have).

Once a stable package release freezes Voice Skill v2, a provider with a different shape fails to
install. `exposes` isn't part of that shape: it's yours, and changes with your package's releases.

## What Voice Hub gives the model

Each contract you expose becomes one group of tools for Voice Hub's model:

- **Its name** goes in the prompt ("You can use these skills: News, Weather, Timer Controls") and
  before each of its tools' descriptions ("News: Return cached headlines…").
- **Its tools** are offered as `<slug>__<tool>`, where the slug is made from the contract's name:
  `news__headlines`, `timer-controls__set-timer`. When two groups would share a slug, the later
  one is numbered (`news-2`). The complete tool name must use only letters, digits, underscores,
  and hyphens and fit within 64 characters; tools outside those limits are omitted.
- **Each tool** gets its own `usageDescription`, and its input schema as the arguments' JSON Schema.
  Write them for a model: what the tool does, its units, and its defaults.
- **Times** in epoch milliseconds are shown to the model as local dates and times: a number field
  whose description says "epoch" (`z.number().describe("When it starts, epoch ms.")`) becomes a
  `YYYY-MM-DDTHH:mm` string, and Voice Hub turns what the model writes back into epoch ms in the
  device's time zone before calling you. In your output, a number between the years 2000 and 2100
  under a key that names a time (`startAt`, `endsAt`, `rangeStart`, `from`, `to`, `due`) is shown
  the same way. Models can't do epoch arithmetic, so describe every epoch field as epoch.
- **Only the tools the person speaking may run** are offered: a Reader isn't offered a Writer tool.
  The Runtime checks every call again.

A tool's output is what the model answers from, so return what a person would want said. Weather
exposes a `summary` tool that describes the forecast in the group's unit, and Timers' `list-timers`
gives each timer's time left in words as well as in milliseconds. Keep outputs small.

**A tool that makes or changes something returns it, with its id.** Voice Hub keeps each request's
calls and their output for the requests after it, so "read that back" or "move it to four" can
find what the last request made. Calendar's `calendar-save-event` returns the saved event, Timers'
`set-timer` the timer's `timerId`, and Groceries' `add-shopping-list-item` the item's `itemId`.
Voice Hub keeps about the first 1,200 characters of each output, so put the id and the fields a
person would ask about early.

**A tool that cancels or removes something says what was lost, and a tool brings it back.** People
say "stop" or "cancel" to the wrong thing, then "undo that". Timers' `cancel-timers` returns what
each timer had left, and `restore-timer` brings a canceled timer back as if it had kept running.

When a tool only changes something, Voice Hub confirms it with a tone and an emoji rather than
speech. When the person asked a question, Voice Hub's model answers from your tool's output. Failed calls use the failed tone, and Voice Hub keeps the error so the person can ask what
went wrong.

**Expose a small contract** when your main one has tools a voice model shouldn't reach. Timers
exposes Timer Controls (`set-timer`, `add-time`, `remove-time`, `pause-timer`, `resume-timer`,
`cancel-timers`, `restore-timer`, `list-timers`), not its main contract, whose `fire-timer` is the scheduler's callback. The small
contract's tools work for the assistant and the CLI too.

## Contextual widget

Your widget is the `widget` view of **Voice Skill Widget**, a [UI contract](./ui-contracts) that
Voice Hub declares in `voice-hub/src/contracts/voice-skill-widget.ts`. Voice Hub's cards and
Family Hub's panel embed it from every Voice Skill provider that has one. It runs in a frame of its
own, acting as your package, so it reads and writes through your own contracts.

Generate your copy of the declaration, provide it, and implement the view in your UI bundle:

```bash
npx peers-package contract add ../voice-hub/src/contracts/voice-skill-widget.ts#VoiceSkillWidgetUI --name VoiceSkillWidgetUI
```

```ts
// In definePackage:
pkg.provides(VoiceSkillWidgetUI);
```

```tsx
// src/ui/news-widget.tsx
import { implementPiece, type PieceComponentProps } from "@peers-app/peers-ui";
import type { VoiceSkillWidgetUI } from "../contracts/voice-skill-widget.v1"; // types only

function NewsWidgetView({ props, emit }: PieceComponentProps<typeof VoiceSkillWidgetUI, "widget">) {
  return <NewsWidget view={props.view} active={props.active} onStatus={emit.status} />;
}

export const NewsWidgetPiece = implementPiece<typeof VoiceSkillWidgetUI, "widget">(
  "00mx0r56a7s0qbqhw7kbm2s0g",
  1,
  "widget",
  NewsWidgetView,
);
```

```ts
// src/uis.ts
exportUIs({ uis: [NewsScreenUI], pieces: [NewsWidgetPiece] });
```

Then say in Voice Skill's `widget` observable that you have one:

```json
{
  "peersUIId": "<25-character UI id>",
  "title": "News",
  "iconClassName": "bi-newspaper",
  "order": 40
}
```

Everything but `peersUIId` is optional. `title` defaults to your package's name, the icon to a
generic one, and `order` to `100`. The card's description, shown on a widget set to Full on the Overview, comes
from the first exposed contract with a description, so write that description for the person using Voice
Hub as well as for developers. Lower `order` values appear first when attention and recency are
equal.
Omit `appNavs` when the package should appear only as a widget. Voice Hub subscribes to `widget`
while it's open, so changing it to another widget or to `null` updates the context picker.

Give `peersUIId` a stable id from `newid()`. Both hubs leave the widget out if the id is empty.
To draw it, they open your package's `widget` piece. On Peers after 0.35.1 your widget needs no
plain UI or route under that id. When your skill has no widget piece (an older version), Voice
Hub's card says so. When the piece doesn't run on that device, or fails to draw, the card stays
empty. Family Hub leaves the widget area empty in every case.

The view gets these props:

```json
{
  "view": "summary",
  "active": false
}
```

`view` is `summary` on Overview and `focus` when the user or a voice action selects the context.
A summary takes its own height. A selected context's `focus` view fills the area under Voice Hub's
chips, with no card, header or padding around it, so give it its own margins and let it use the
width (a kiosk's is about 1200 pixels). A widget set to Full on the Overview gets `focus` too,
inside its card, a column wide. `active` is true for the focused widget. `sound` says when a
widget with an alert sound may play it ([Your own alert sound](#your-own-alert-sound)). A widget
can't tell which hub embeds it; give it options as props instead.

Other hubs show your widget too. Family Hub's screensaver puts each widget's `focus` view beside
its photos, with `active: true`, for about 20 seconds at a time, then
hides it until its next turn. The screensaver covers the widget there, so taps
don't reach it. A tap on it opens a second copy of the same focus view on its own, in a tall card
about 760 pixels wide, covered until someone taps Edit; then it's in use until it goes untouched for
20 seconds. Make the focus view read well at a glance without interaction, such as what's left on a
list or what's next, keep it working while it's mounted but hidden, and let it fill a tall
container. A dialog the view opens stays inside the widget's box.

A summary should be quick to mount, compact, and useful from cached or local state. Keep freshness
in the provider rather than the view: Weather's provider books its next refresh through System
Scheduler after each one, and its widget only calls `refresh({ ifStale: true })` when it opens,
which the provider skips while the forecast is fresh. Don't start an unconditional network refresh
on every summary mount.

A focus view should provide the package's common touch actions with targets of at least 44 pixels,
and no keyboard-only or hover-only behavior. Voice Hub owns the cards, the chips and context selection;
the package owns all domain UI and writes.

After one of your tools succeeds, Voice Hub focuses your widget.

### What your widget tells the hub

Send `status` whenever what it says about itself changes. All of its fields are optional; until
the first `status`, a hub treats your widget as not empty, not holding, and saying nothing about
attention:

| Field | Means |
|---|---|
| `empty` | Your summary has nothing to show. Voice Hub draws that card on one line beside its name. |
| `hold` | Keep your widget in front for a while. |
| `attention` | `true` while it needs attention, `false` once it doesn't ([Alert](#alert)). |
| `attentionDetail` | While it needs attention, the line to say aloud. |
| `alerts` | What your widget plays its own alert sound for now: each alert's `title` (as in your `alert` event) and `occurredAt` (milliseconds). Send it only if your widget makes a sound ([Your own alert sound](#your-own-alert-sound)). |

```ts
emit.status({ empty: false, hold: true, attention: true, attentionDetail: "Your Tea timer is done." });
```

Voice Hub returns a focused widget to Overview after about a minute with no voice turn or touch.
To keep yours in front for a while, send `hold: true`: Timers does while a timer is ringing or has
15 minutes or less to go. Voice Hub checks it when the minute is up, and returns to Overview within
a few seconds of your widget sending `hold: false`. While your summary holds, Voice Hub rests on
your widget instead of Overview: another widget's quiet minute returns to yours, and a quiet
Overview opens it. Use it only for what someone in the room needs to see soon.

## Alert

Emit `alert` when a skill needs the user's attention now. Its payload is `kind`, `title`, and an
optional `detail`. Alerts work even when `widget` is `null`. When a widget is present, Voice Hub
focuses it, marks its context, and ranks it first on
Overview until the user opens it. To clear the mark once the matter is settled elsewhere (a timer
dismissed on another device, say), send `attention` in your widget's `status`: `true` while it
still needs attention, `false` once it doesn't. Voice Hub drops the mark when it goes from `true`
to `false`. Without it, the mark stays until the user touches the widget. When `detail` is set and voice output is on, Voice Hub speaks it
once, with no tone before it; without a `detail`, it plays the done tone. If your widget says
`attention: true` after that, Voice Hub listens for a few seconds so the user can just
answer (the Command agent gets what they say, with your `detail` as the conversation's last line),
then says it again while the widget still says `true`, for up to a minute. Put the line to
repeat in `attentionDetail`; it can change as things do (Timers names every ringing timer). Your own alert sound waits until the repeating ends. Alerts wait for an active
voice turn and for each other. Voice Hub doesn't branch on `kind`: keep package-specific wording in
`detail`.

Send it with the declaration's event:

```ts
import { voiceSkillAlert } from "./contracts/voice-skill.v2";

await voiceSkillAlert.emit({ kind: "timer-expired", title: "Tea", detail: "Your Tea timer is done." });
```

### Your own alert sound

If your widget plays a sound of its own while something needs attention (Timers' chime), let the
hub decide when. Your widget runs in its own frame, so it can't hear Voice Hub speaking. Voice Hub
passes your view a `sound` prop from its first render: `false` until it has spoken the alerts your
widget lists in its status's `alerts`, and again while it speaks. Play your sound only while it's
`true`, and stop at once when it turns `false`. A hub that doesn't speak alerts (Family Hub's
panel, an older Voice Hub) leaves `sound` out: then play your sound as you would on your own.

```tsx
function TimersWidgetView({ props, emit }: PieceComponentProps<typeof VoiceSkillWidgetUI, "widget">) {
  // props.sound: undefined means play on your own; true or false means the hub decides.
  return <TimersWidget view={props.view} sound={props.sound} onStatus={emit.status} />;
}

emit.status({ attention: true, alerts: [{ title: "Tea", occurredAt: finishedAt }] });
```

An alert that went off before Voice Hub opened isn't spoken, so Voice Hub lets its sound play at
once. One card per package sounds at a time, so a summary and a focused view don't both play.

Use alerts sparingly, for time-sensitive state such as an expired timer, not for routine refreshes
or every successful call.

## Discovery

Voice Hub consumes Voice Skill v2 as optional and lists its providers with the Contract
Catalog's `listContractProviders`, which includes the contracts each one exposes, with the tools
the caller may run. A package that doesn't provide Voice Skill isn't a skill. Voice Hub's screen
finds skills when it opens, then checks again every 30 seconds and whenever it comes back into
view, so a skill installed or removed while Voice Hub is open shows up or goes away within half a
minute.

News, Weather, Timers, and Groceries in `official-packages/`, and Tasks (in the `peers-core`
repo), provide Voice Skill v2. Groceries exposes Grocery List and Tasks exposes Task
List: small contracts with the tools a person asks for by voice, which the assistant and the CLI
can use too.

Keep actions that Voice Hub shouldn't offer in a separate contract. Groceries and Tasks use
Groceries Screen and Tasks Screen for those actions, which Voice Skill doesn't expose. Their
widgets can still share exposed tools, such as Task List's `create-task`, when the same action
makes sense by voice and on screen.

## Who a call runs as

Voice Hub's calls to exposed tools run as the person speaking, in the active group, and never with
more than that person's own level: a Reader can read the news but can't refresh it, and a Writer
can do both. By default, an exposed tool's calls to other tools are capped at its own access level.
A tool declared with `authorityPropagation: "preserve"` passes through the caller's authority
instead; each target still checks its own required level. A call names your package as the provider
and runs only on it. Installing your package into a group is the trust decision: there's no separate
grant.

## Turn cancellation

Voice Hub checks for cancellation before each model request and each skill call. A skill call
already running may finish, but no later call in that turn starts. Cancellation doesn't roll back
package changes, so keep a tool's changes atomic where it matters.

Spoken listening cancellation happens earlier: a whole utterance of “never mind”, “nevermind”,
“cancel listening”, or “stop listening” is checked after endpointing and transcription, before the
model or any skill. A leading or trailing “please” and the configured wake phrase are supported,
including “please Sterling, never mind” and “Sterling, please stop listening”. Matching ignores
case, punctuation, and extra whitespace; underscores in the wake model name are treated as spaces.
It ends the current recording and any manual conversation without a history entry. It can't
interrupt processing or playback, or undo a skill call. Bare “stop” and “cancel”, “go back to
sleep”, timer commands, and longer requests such as “cancel my timer”, “add never mind to my list”,
or “stop listening now” still reach the model. See [Voice Hub](../voice-hub#use-voice-input) for
the Cancel button for active turns.

## Voice Skill v1

Retired: nothing provides or reads it, and the Runtime no longer supports its action aliases
(`pkg.actionAliases`). Version 1 had a catalog observable and an `invoke` tool that routed to the
skill's own tools. A skill on v1 should move to v2 and expose its contracts. A package whose
manifest still lists action aliases is refused at install and at load ("manifest.actionAliases
is not supported"); move it to v2 and rebuild it.
