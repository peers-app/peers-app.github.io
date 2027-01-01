---
sidebar_position: 11
---

# Releasing

`full-release.js` at the monorepo root versions, tests, publishes, and deploys
the packages that ship together. Tasks isn't one of them: it ships on its own
(see [Tasks (peers-core)](#tasks-peers-core)). Run it from the root. Before any release
mutation or external login check, the script runs the current-tree and history
secret scans, then runs `npm whoami` against the registry `npm publish` will use.
It aborts if either scan fails or the npm login is missing or rejected. `gh`
must be able to see `peers-app/peers-services`:

```bash
npm run release                  # keep the current version
npm run release -- patch         # or minor / major
npm run release:rerun -- patch   # after a failed release: no 1Password request
npm run release -- --forget      # delete a failed release's saved secrets
```

`npm run release` runs `scripts/release.mjs`. It resolves
`~/.config/peers/release.env` through `op run`, and 1Password asks you to approve
the request: that approval is what starts each release. The script saves the
secrets `full-release.js` uses to a file only your account can read
(`peers-release/secrets.json` in the macOS per-user temp folder, which Time
Machine skips and a restart clears), then runs `full-release.js` with them,
masking their values in its output as `op run` does. The arguments after `--`
are passed to `full-release.js`.

A release that succeeds deletes the file, so the next one needs your approval
again. A failed release keeps it for a day: fix the problem and run
`npm run release:rerun` with the same arguments, without another approval.
The rerun passes on whatever arguments it is given, so after a failure partway
through Step 3, give it none to keep the version (see below).
`PEERS_CORE_SIGNING_KEY` is never saved: a stable Tasks release freezes
contracts with it, so that always waits for an approval.

A release takes most of an hour. On macOS the script keeps the Mac from idle-sleeping
until it exits (`caffeinate -i`): on battery an idle Mac sleeps, the e2e devices' timers stall,
and the gate times out. Closing the lid still sleeps the Mac, so leave it open.

## Release credentials

No release step reads a `.env` file inside a repository. Every credential is
injected into the process environment for the duration of the command by the
[1Password CLI](https://developer.1password.com/docs/cli/secrets-environment-variables)
and resolved only when the 1Password app approves the request. The one
exception is the file a failed release keeps for its rerun (above). The env file
holds `op://` references and non-secret identifiers, never values, so it is
safe to leave on disk:

```bash
# ~/.config/peers/release.env
PEERS_CORE_SIGNING_KEY="op://<vault>/<peers-core publisher item>/credential"
AWS_ACCESS_KEY_ID="op://<vault>/<peers-release-publisher item>/access key id"
AWS_SECRET_ACCESS_KEY="op://<vault>/<peers-release-publisher item>/secret access key"
APPLE_ID="<apple id email>"
APPLE_TEAM_ID="<team id>"
APPLE_APP_SPECIFIC_PASSWORD="op://<vault>/<notarization item>/password"
```

| Variable | Used by |
|---|---|
| `PEERS_CORE_SIGNING_KEY` | `scripts/publish-peers-core.mjs`, which releases Tasks; `full-release.js` doesn't use it (dedicated item, see [Signing key](#signing-key)) |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | Step 5 electron-builder publish, and the Tasks S3 upload; the IAM user `peers-release-publisher` is limited to the `peers-electron-app` bucket |
| `APPLE_ID`, `APPLE_TEAM_ID`, `APPLE_APP_SPECIFIC_PASSWORD` | Step 5 macOS notarization |

The macOS code-signing certificate comes from the login keychain (`identity`
in `peers-electron/electron-builder.js`). npm publishing uses the login from
`~/.npmrc` (`npm whoami` is checked up front). Windows and Linux installers are
built by the `Build and Release` workflow in `peers-electron` from Actions
secrets when Step 3 pushes the tag.

Every executable, DLL and native module in the Windows build is signed with
Azure Trusted Signing (`peers-electron/azure-sign.js`), because Smart App
Control (on by default on a fresh Windows 11) and App Control policies refuse
to load an unsigned one. Before December 2026 only `Peers.exe` and its
installer were signed, so Peers couldn't create an account on such a PC.

- electron-builder signs `.exe` files, and `.dll` and `.node` files through
  `win.signExts`.
- The `afterSign` hook (`peers-electron/windows-binaries-signing.js`) then
  signs anything still unsigned, such as `resources/peers-webrtc.exe`. It
  fails the build if a binary still lacks a valid signature.
- A file that already has a valid signature, such as Microsoft's
  `d3dcompiler_47.dll`, keeps it.

That workflow builds `peers-sdk`, `peers-device`, `peers-isolate` and
`peers-cli` at the same tag, so a re-run rebuilds the same release. A
re-run also uses the workflow file as it was at that tag. To rebuild a release
with a newer workflow, run it from `main` with the release's version:

```bash
gh workflow run build-and-release.yml -R peers-app/peers-electron -f version=0.30.1
```

## Freezing releases

Create `RELEASES_FROZEN.md` at the monorepo root and in `peers-electron`,
`peers-sdk`, and `peers-ui`, then disable the `Build and Release` and
`Publish to npm` workflows in GitHub (`gh workflow disable`). `full-release.js`,
`publish-peers-core.mjs`, and each repository's `release-guard.js` (run by the
`release:*` scripts, `prepublishOnly`, and the workflows) fail closed while the
marker exists. Lift the freeze with one reviewed commit that removes all four
markers, and re-enable a workflow only after its credentials are confirmed
current. The 2026-10-02 freeze is recorded in
`working/done/release-credential-exposure-incident.md`.

Install [Gitleaks](https://github.com/gitleaks/gitleaks) 8.25.0 or newer on the
release machine (`brew install gitleaks` on macOS). `npm run scan:secrets`
scans tracked files and non-ignored untracked files in the root and every
initialized submodule. `npm run scan:secrets:history` scans each repository's
commits, on every ref, that weren't on a ref at its last clean history scan on
this machine. The ref tips each clean scan covered are kept in that repository's
Git directory (`peers-secret-scan.json`). A repository with no clean scan yet,
or whose last one ran with another `.gitleaks.toml` or Gitleaks version, is
scanned in full; add `--full` to scan every history in full anyway. CI checks
out full submodule histories and runs both scans, so it scans all history on
every push.

The committed `.gitleaksignore` is an incident baseline, not a declaration that
the listed historical credentials are safe. A new entry requires incident
review and a documented reason; never baseline a new current-tree secret merely
to unblock a release. `.gitleaks.toml` allowlists two kinds of false positive:

- **What the PWA release copies into `peers-services/public`:** everything in
  `assets/`, plus `frame-runtime.js`, `sw.js` and `registerSW.js`. They're
  build output, and `generic-api-key` matches minified expressions such as
  `anchor.key`. Their sources are scanned in their own repositories. Each
  release commits new copies after its own scan, so without this rule the next
  release would stop on them.
- **Peers ids:** a `generic-api-key` match that is exactly 25 lowercase letters
  and digits, such as a tool id after `getKeyInfo:`. Ids are public, not
  credentials.

The Electron release workflow independently scans its archived source tree
before any platform build can publish.

Cross-repository Actions access is split by operation. `PEERS_REPOS_READ_TOKEN`
has only **Contents: read** on explicitly selected private dependency
repositories; the root secret scan needs that read access across all
submodules. `PEERS_SERVICES_WRITE_TOKEN` has **Contents: read and write** on
`peers-services` only and is used only by the Electron download-link update.
Workflows running in `peers-services` use their scoped `GITHUB_TOKEN` for
same-repository pushes. Do not restore the former classic full-control PAT.

Electron packaging uses an explicit application-file allowlist: compiled
`bin/`, `public/`, `preload.js`, `package.json`, and production
`node_modules/`. The shared `afterPack` verifier inspects the ASAR and unpacked
native modules and fails if any other top-level path appears, if forbidden
credential/configuration paths appear anywhere, or if required production
modules cannot load. It also reads packaged application text through the ASAR
Node API and rejects literal `SECRET_KEY`, `rootPrivateKey`,
`userPrivateKey`, or `devicePrivateKey` values without writing extracted files
into the repository.

## Tasks (peers-core)

`peers-core` is the Tasks app: a sandbox package (declared with `/define`) that keeps
peers-core's package id. Its `npm run build` makes the sandbox bundle
(`dist/package.bundle.js`, which carries the package's manifest), the UI bundle and the
routes bundle.

Tasks ships on its own, apart from the app. `full-release.js` doesn't version, lint,
build, test, freeze, commit, tag, push, or publish it, and its version doesn't count
toward the app's. peers-core's `package.json` version is Tasks' own. Step 2b builds it
only as an e2e fixture, because `peers-headless` installs Tasks from that build.

**No app bundles a copy.** Electron and the PWA install Tasks from S3, or copy it from
another of the user's contexts (see [Where apps get Tasks](#where-apps-get-tasks)).
`peers-headless` still reads the sibling `peers-core/dist`, so the e2e fleet and
`--services-url none` hosts install it offline.

### Releasing Tasks

`scripts/publish-peers-core.mjs` runs peers-core's lint and tests, builds it, signs the
three bundles with the peers-core publisher key (see [Signing key](#signing-key)), and
uploads the tarball and `latest-<tag>.json` to `packages/peers-core/` on S3. The lint and
tests add about three seconds. `--version-tag` is required, and is `beta` or `stable`:

```bash
# Beta: what Tasks ships on while it's reworked. Never freezes contracts.
op run --env-file ~/.config/peers/release.env -- node scripts/publish-peers-core.mjs --version-tag beta

# Stable: only when Mark releases Tasks stable. Check the freeze first. This writes nothing,
# but rebuilds dist (add --skip-build to keep it):
node scripts/publish-peers-core.mjs --version-tag stable --dry-run
op run --env-file ~/.config/peers/release.env -- node scripts/publish-peers-core.mjs --version-tag stable
```

A beta on S3 reaches only the Tasks package rows that follow beta. Every install follows
`stable`, so a group gets an S3 beta only once its package's **Updates** tab follows
**Stable and beta**. During the revamp, Mark's own context gets each beta with
`peers packages promote <versionId> beta --group` instead (see
[Package lifecycle](../Packages/package-lifecycle.md)).

A stable release:

1. Proves it can publish before it writes anything: `PEERS_CORE_SIGNING_KEY` must be the
   current publisher key (not revoked), and the AWS credentials must be there. Both come
   from `op run`, so a freeze only happens after Mark approves the 1Password request. A
   stable release never uses the CLI signing fallback, and refuses `--skip-upload` and
   `--skip-build`.
2. Checks that it names what it ships: a committed peers-core checkout; a version newer
   than S3's current stable and not tagged `tasks-v<version>`, here or on `origin`; and
   `peers-sdk` and `peers-ui` from npm, or linked (`link-deps.js`) to clean checkouts at
   their `v<version>` release tags. A linked checkout's `dist` isn't tracked, so build it
   from that tag.
3. Runs peers-core's lint and tests, builds, then freezes the contract versions the build
   provides: `npx peers-package contract freeze --bundle dist/package.bundle.js`, then
   `npx biome format --write frozen-contracts.json`. **A freeze can't be undone** once
   it's committed and the release is out. If the build changed a contract version an
   earlier stable release froze, the freeze fails, nothing is written or published, and
   the contract needs a new version instead.
4. Signs and uploads `latest-stable.json`. Every new user and every Tasks row that follows
   `stable` gets it. If signing or the upload fails after the freeze, the script says that
   `frozen-contracts.json` was written and nothing was published, and how to undo it
   (`git -C peers-core checkout -- frozen-contracts.json`). Running it again instead
   finishes the release: an uncommitted `frozen-contracts.json` is allowed, and the freeze
   has nothing new to add.
5. Says what's left: commit `frozen-contracts.json`, tag the release `tasks-v<version>`,
   push both, and stage the `peers-core` submodule pointer at the monorepo root.

peers-core's release tags are `tasks-v<version>`, created by hand after a stable publish.
Its older `v<version>` tags came from the app releases that used to carry it. Beta
publishes aren't tagged.

### Where apps get Tasks

Hosts install Tasks with `ensurePeersCore` (`peers-sdk`), into a context that has no
version of it yet:

- **A new group** copies it from the user's personal context or another of their groups,
  then falls back to S3.
- **A new user's personal context** installs the latest stable release from S3 when the app
  starts.
- **Without S3** (an account created offline in the desktop app, or a network that blocks
  the bucket), nothing installs and Tasks is missing from the Apps screen. A failed S3 check
  isn't remembered, so the next check tries again: the automatic update check about a minute
  after the app starts, a new group's install, and each start of the desktop app or load of
  the PWA. A group created meanwhile gets Tasks from the same update check.
- **A dev Electron build** installs the same S3 release. To run the local build instead,
  use `peers packages reload <peers-core id> -c <context>`, as for any package.

## Official apps

Official apps are the ones in **Get apps → Official**. They ship apart from Peers: adding one or
publishing a new version needs no Peers release. Each app's releases are in its own folder under
`packages/` in the S3 bucket, and `packages/official-apps.json` is the signed list of them.

### Publish a version

Promote the version to beta in Personal and try it there, then publish that same version:

```bash
op run --env-file ~/.config/peers/release.env -- node scripts/publish-app.mjs relay
```

Nothing is built or signed again. The script takes the version this device runs in Personal from
the running Peers, checks it as a device would, and uploads the archive and then
`latest-<tag>.json`. It refuses when the app isn't running here or runs a dev build, and a version
that isn't signed with the app's key, isn't newer than the published one, or doesn't have the tag
people follow (`versionTag` in the app's entry). `--check` does everything but the upload, and
needs no credentials; run it first, since it names the version it would publish.

If it says a dev build runs here, switch to the promoted version with
`peers packages activate <packageId> <packageVersionId>`, try it, then publish.

An admin's device takes the new version at its next check: a minute after Peers starts there, then
about every six hours while it stays open (a browser tab left in the background can check later).
The rest of each group gets it from that device. A group or device that pinned its version stays
on it.

### Add an app, or change its entry

1. Add it to `scripts/official-apps.json`: its package id, name, description, the public key its
   versions are signed with (`publishPublicKey` on its package row), where its releases go, and
   the tag people follow.
2. Publish a version of it, as above. The list takes its icons, and whether it runs only on
   desktop, from that release.
3. Sign and upload the list:

   ```bash
   op run --env-file ~/.config/peers/release.env --env-file ~/.config/peers/official-apps.env -- \
     node scripts/publish-app.mjs --list
   ```

Taking an app out of the list removes it from Get apps. People who have it keep it.

### The list's key

The list has its own Ed25519 key, apart from the keys that sign the apps. Hosts pin its public
half, `officialAppsPublicKey` in `peers-sdk/src/system-ids.ts`, and refuse a list signed with any
other key, so replacing it needs a Peers release. The secret half is in its own 1Password item,
which `~/.config/peers/official-apps.env` names as `OFFICIAL_APPS_SIGNING_KEY`. Make the pair with
`node scripts/generate-publisher-key.mjs`.

## Signing key

`peers-core` is signed by an Ed25519 publisher key. The public half is
`peersCorePublishPublicKey` in `peers-sdk/src/system-ids.ts` and ships in every
host; the secret half exists only in a dedicated 1Password item, separate from
the AWS, npm, GitHub, Apple, and Azure release credentials, and is never
written to a file in any repository.

**Generate** a key pair with the audited script (requires a built
`peers-sdk`):

```bash
node scripts/generate-publisher-key.mjs            # prints public key and, once, the secret
node scripts/generate-publisher-key.mjs --public-only
```

Paste the secret into the 1Password item and keep only the public key.

**Publish** with the secret injected into the process environment for the
duration of the command:

```bash
op run --env-file ~/.config/peers/release.env -- node scripts/publish-peers-core.mjs --version-tag beta
```

`publish-peers-core.mjs` derives the public key from the secret and aborts
when it does not equal `peersCorePublishPublicKey` or when it appears in
`peersCoreRevokedPublishPublicKeys`.

The signed payload includes `createdBy`. Set `PEERS_CORE_CREATED_BY` (or
`USER_ID`) to record a specific peer; otherwise the peers-core package id is
signed. The installer stores that same value, and a client rejects the version
when it does not match the signature. `0.25.12` and `0.25.13` omitted
`createdBy`; do not add a verifier exception for those historical artifacts.
Publish a newer version with the complete signed payload instead.

**Rotate** when the key is compromised or on schedule:

1. Generate the new pair as above and store the secret in a *new* 1Password
   item.
2. Set `peersCorePublishPublicKey` to the new public key and append the old
   one to `peersCoreRevokedPublishPublicKeys`. Rebuild `peers-sdk` and every
   consumer.
3. Seed the [key registry](./Key-Registry.md) once `peers-services` is
   deployed: `npm run seed-subject-key -- --subject <peersCorePackageId>
   --type package --public-key <old> --status revoked --reason compromised`,
   then the same with `--public-key <new> --status active`.
4. Release the desktop and PWA hosts. Each client re-pins to the new key on
   startup and on its next remote update check.
5. Publish `peers-core` with the new key. Hosts that have not updated reject
   it by design and stay on their current `peers-core`; never dual-sign with
   the revoked key.

## Gates

The script aborts on the first failed gate. Three of those gates exist because
unit tests on a single process cannot see them:

| Gate | When | Bypass |
|---|---|---|
| Step 2b: `peers-headless` tests + `peers-e2e` Tier 0/1 | Before any package is versioned or published | `--skip-e2e` |
| After Step 3 pushes `peers-services`: GitHub Actions `main_peers-services.yml` (build, test, Azure) | Before `peers-electron` is processed | `--skip-services-deploy` |

The skip flags are for emergency releases only and print a loud warning. Step 2c, after the e2e
tiers, takes the [measurement snapshots](#measurement-snapshots); it warns, and never stops the
release (`--skip-measure` skips it). The e2e packages and the measurements are deliberately not
in CI; the Azure workflow *is* CI, and the
release script waits for it so a green local test run cannot ship a client
against a server that never deployed.

### Measurement snapshots

Peers' speed, memory and size are held to accepted snapshots, not budgets. After the e2e tiers,
Step 2c runs `npm run measure` at the monorepo root, which measures and then checks each number
against the snapshot accepted in `snapshots/`. It never stops the release: when a build it needs,
a suite or the check fails, it prints a large warning, prints it again as the release's last
output, and keeps the run with its check for someone to [look into](#when-the-measurements-warn)
afterwards.

| Measures | What | Where |
|---|---|---|
| `frames.*` | First screen, a later screen (the median of the 7 after the first) and a hub of 7 widgets drawn; the longest window task and the heap over 8 screens; each frame runtime's size | Electron, and the PWA in Chromium and WebKit, through the frame bench (`working/tools/frame-bench/`) |
| `crypto.*` | 870 package author signatures checked; SHA-256 of 64 MiB; 100 handshake sides' X25519; a PWA start's 310 signature checks | Node, Electron's Node, and the PWA in Chromium |
| `table-reads.*` | A list of 1,000 rows' cost over the table's own; provider workers left running after reads | Node, on 8 bench packages |
| `worker-wire.*` | Time for a tool to list 1,000 rows from its own table and return the count (`list-own-1000`) or all the rows (`return-1000`) | Node, on one bench package |
| `subscriptions.*` | Time to match a task detail's `dataChanged` filter against 1,000 updates, before they cross to a screen or worker | Node |

`npm run measure` builds nothing, so the release first builds what it reads and Step 2 doesn't:
Tasks' UI bundles, Electron's production frame runtime (`npm run build:client:prod`), and the
Timers, News, Weather and Groceries packages the frame bench draws. Building those doesn't
version, commit or publish them. The PWA's frame runtime comes from Step 2's peers-pwa build; to
measure by hand, build it with `npm run sdk && npm run ui && npm run frame` in peers-pwa. The
PWA bundles its own copies of peers-sdk and peers-ui, so the frames suite refuses a runtime built
from copies that aren't this checkout's. A run takes about two minutes on an M3 Pro, and up to two
more when it re-runs a suite.

- **What fails.** A measure fails when its value (the median of its samples, 5 for anything
  timed and for heap) falls outside its accepted range, widened by its allowance. A measure is
  accepted from three runs, and its range runs from the lowest first quartile of their samples to
  the highest third quartile: a quartile ignores a stray sample, and three runs cover a measure
  whose launches fall into two modes, which one run can miss. A size or count's range is its
  value. A time or heap may move 10% of its accepted value past it, and at least 3 ms or 2 MB. A
  size may move 1 KB, and a count not at all. It fails either way: a number that got better fails
  too, so the gain is accepted rather than left as slack for a later change to spend unseen. An
  accepted measure the run didn't measure, or a suite that failed, fails the run as well.
- **A second try.** A time or heap out of its range may be the Mac rather than the change, so
  the suites behind it run once more, at once, and the check uses their second attempt for those
  measures: the run fails only if they're out of range again. Sizes and counts don't vary, so
  they aren't re-run. The table marks each measure that was re-run, with its first try's value,
  and `.measure/run.json` keeps both attempts.
- **Per machine.** Times and heap compare only on the machine that took them, so they're kept
  per machine in `snapshots/accepted/<machine>.json`, named from its model, chip and memory.
  Sizes and counts are kept once, in `snapshots/accepted.json`. On a machine with no snapshot of
  its own, times and heap are printed but not checked.
- **A change that's meant.** When the check fails on a change you intend, better or worse,
  measure it three times in all, accept those measures, say why, and commit the snapshot with
  the change, so the next release's check passes. Every run is also kept in `.measure/runs/` (the last 10), and
  `--accept` takes ids or prefixes and uses the last three runs that measured them. Their value
  is the median of all three runs' samples together. Git records who accepted them and when:

  ```bash
  npm run measure -- --only frames.electron     # three times, or full runs
  npm run measure -- --accept frames.electron --why "frames load the runtime by URL (FRAME-4)"
  ```

  It refuses, and says why and what to run, when fewer than three runs measured them, when one
  of the three measured another checkout (`--root`), when their repos' commits differ, when times
  or heap come from different machines, when a size or count differs between them, or when a
  suite behind those measures failed in any of the three, on either attempt. A suite behind
  other measures doesn't matter. It only warns when the runs measured uncommitted changes, so
  make sure all three measured the same ones.

- **Each version's numbers.** A release that measures copies its run to
  `snapshots/versions/<version>.json`, whether or not its check passed, with the check in it;
  commit it with the root pointers ([After the
  script](#after-the-script), step 4). `npm run measure -- --history <id>` prints a measure
  across versions, so growth shows even while every build stays in range.
- **When it fails.** The table it prints names each measure, its value, the accepted value, the
  range it had to fall in, and the verdict. The run is in `.measure/run.json`, and each suite's
  output in `.measure/<suite>.log` (a re-run's in `.measure/<suite>-2.log`). Times are only as steady as the Mac: each timed sample is its
  own launch or process, so one that lands on slower cores moves a sample rather than the median,
  but close heavy apps, and let Spotlight finish indexing a fresh checkout, before a release. `npm run measure -- --only
  frames.electron` reruns just some measures.
- **Another checkout.** `npm run measure -- --root <dir>` measures a folder of `peers-*` repos,
  such as a worktree set, against this checkout's snapshot. Its numbers can't be accepted; a
  change's snapshot is accepted when it lands. Add `--out <dir>` to keep the run in that folder
  rather than `.measure/`: it then stays out of `.measure/runs/`, so it doesn't push out the runs
  you mean to accept, and two such runs at once don't overwrite each other.

#### When the measurements warn

A warning means a measure moved, a suite failed, or nothing was measured. The release went on,
and the version's run is in `snapshots/versions/<version>.json`. An agent (or you) looks into it
afterwards, on this Mac:

1. **Read the kept run.** Its `check.results` give each measure's verdict and why, its value
   (and its first try's, when re-run), the bounds it had to fall in, and the accepted value and
   range it was checked against. `machine.load` is the Mac's load when it started, `repos` each
   repo's commit, and `suites` which suites failed. The release's own output names the same
   failures in its warning.
2. **A busy Mac, or the change?** A time or heap is only as steady as the Mac. A load above about
   5, a measure just past its bounds, or several unrelated timings moving together point to the
   Mac: on a quiet Mac (no fresh checkout still indexing, heavy apps closed), run `npm run
   measure -- --only <prefix>` a few times. If they pass, nothing changed. A size or a count is
   never noise: something changed what's built, or what it was built from.
3. **Find what moved it.** `npm run measure -- --history <id>` shows the measure in each released
   version, so you can see the release it moved in. Compare the kept run's `repos` with the last
   version's to find the commits, then confirm by measuring before and after them.
4. **Then:** a change that's meant gets its snapshot accepted from three runs, with a reason,
   and committed ([a change that's meant](#measurement-snapshots)). One that isn't meant gets a
   task in the right milestone, with the numbers and the commit that moved them. A suite that
   failed is a bug in the bench or what it measures: fix it, or file it.

Step 2b also runs `make local` in `peers-webrtc` before the Tier 1 scenarios.
The WebRTC scenario skips itself on machines without a sidecar binary, which
is fine on a laptop and wrong on the release machine, so a failed `make local`
(missing Go, missing checkout) aborts the release instead of letting the
scenario quietly skip. The same rule applies to the pairing and invites
scenarios, which run the real `peers-services` (built in Step 2) with an
in-memory Mongo: Step 2b checks `peers-services/dist/server.js` exists and runs
the scenarios with `PEERS_E2E_REQUIRE_SERVICES=1`, so a machine that cannot
start Mongo fails the release rather than skipping the only end-to-end
coverage of device pairing and the invite mailbox. The first run on a new
machine downloads the `mongod` binary (see
[E2E testing](./E2E-Testing.md)).

Typical Azure time is about five to seven minutes, and occasionally over 20,
when Azure copies the bundle file by file. The wait polls `gh run list` for
the just-pushed commit (35 minute timeout) and treats any conclusion other
than `success` as a failed release, with one exception. The deploy installs
the just-published `@peers-app` packages from npm, and a runner can get a 404
for a tarball for a few minutes after it's published. When the failed job's
log shows that, the release waits a minute and reruns the failed job, at
most twice. You need an authenticated `gh` that can read Actions on
`peers-app/peers-services` and rerun its workflow.

The deploy builds `peers-device`, which isn't on npm, from its `v<version>`
tag, using the version in the pushed `peers-services` `package.json`. That's
the same release as the `@peers-app` packages it installs, so a push to
`peers-device` `main` never changes what Services deploys, and a
Services-only push between releases builds the last released `peers-device`.
The Update Download Links workflow builds it the same way.

The deployed bundle leaves out dev dependencies and the files under
`node_modules` the server never loads (source maps, type declarations,
TypeScript sources, docs, and the SQLite C sources), about 68 MB in under
10,000 files. It adds a brotli copy of each PWA and site file, which Services
sends to browsers that accept brotli. Other browsers get gzip.

## Measuring frame starts

Before releasing a change to how isolated screens start (peers-ui's `isolated-screens/`, the
frame entries `peers-electron/src/client/frame.tsx` and `peers-pwa/src/frame.tsx`, their webpack
or Vite config, or anything that changes what the frame runtimes bundle), follow
`working/tools/frame-bench/README.md` in the Peers monorepo checkout. The bench reports time to
draw the first screen, a later screen and a hub of seven widgets. It also measures heap use,
the longest window task and the runtime's size.

Compare medians from the same device and configuration with the recorded results in the bench
README. FRAME-8 in the monorepo's `specs/frames.md` describes how snapshots are accepted.
Use the `frames.boot.ms` metric to compare boot phases on devices running the app
([Telemetry](./Telemetry.md#metrics-peers-keeps)).

## Server first when the verifier changes

New signatures, handshakes, and other objects that `peers-services` must
*accept* are one-way compatible: a new signer plus an old verifier fails, a
new verifier plus an old signer succeeds (or falls back). The 0.25.0
canonical-JSON signature change shipped a client that `peers.app` rejected
until a later CI fix deployed the matching server.

Rules of thumb:

- Put the new verifier on `peers-services` and wait for Azure to finish
  (`full-release.js` does this wait) before releasing any client that produces
  the new bytes.
- Keep a legacy verify fallback in `@peers-app/peers-sdk` until you are sure
  no pre-change clients remain; do not treat that fallback as permanent.
- Do not announce a desktop or npm client until `https://peers.app` is running
  the commit you just pushed.

## Sync protocol

Each device states its sync protocol (`SYNC_PROTOCOL` in `peers-sdk/src/device/sync-protocol.ts`)
and its Peers release in the signed connection handshake. Releases before protocol 1 count as
protocol 0. Older devices and Peers Services verify the signed handshake and ignore the new
fields, so deployment can proceed in either order. Keep `syncProtocol` a whole number from 0
through 1,000,000 and `peersVersion` to at most 64 characters. Protocol 1 reads the fields
independently and keeps the connection if either is unreadable. A missing or unreadable
`syncProtocol` counts as protocol 0, so the peer receives only the kinds of change protocol 0
knows. A missing or unreadable `peersVersion` leaves the release unreported.

Raise `SYNC_PROTOCOL` in a release that changes what devices send each other while syncing:

- **A new attribute on change records.** Devices from protocol 1 on keep attributes they don't
  know and pass them on. A new attribute must be safe for an older device to ignore. If it
  isn't, use a new `op`, or raise the minimum. Don't put `NaN`, `Infinity` or `-Infinity`
  anywhere in an attribute: the change log stores them as `null`, as it does in any value. An
  older device refuses a pull that filters on a field it doesn't know. Protocol 1 drops
  attributes named `$attributes` or `__proto__`. Devices on protocol 0 strip all new attributes.
  If another device first receives that copy, a later pull from the original source leaves
  the missing attribute unfilled while the device holds the change.
- **A new kind of change (`op`).** Devices from protocol 1 on store and pass on a change whose
  `op` they don't know (a name of 1 to 64 characters), and don't apply it (`isKnownChangeOp`).
  Give it a name no release has used. Protocol 0 also knows `patch-text`, a text patch no
  release creates, which devices from protocol 1 on store and pass on without applying, so
  don't reuse that name. A change refused by protocol 1's `changeRecordSchema` cannot travel through those devices.
  Keep every existing field at its declared type. In particular, an unreadable `appliedAt`,
  `createdAt` or `changeId` at the end of a page can prevent a peer from fetching the next page.
  Use a finite number when the operand itself is a number. A protocol-1 relay serves a bare
  `Infinity`, `-Infinity`, or `NaN` as `null`.
  - **Handle a later write at the same path or above.** A user on an older device can overwrite
    the operation by editing the same field or saving the whole row. While the device is waiting
    for a record's root, it can still pass on both a child operation and the write that would
    replace it.
  - **It can't bring back a deleted row.** A change with the new `op` made after a row's delete
    is kept beside the delete, but an older device still holds the row as deleted and drops
    ordinary edits made after that. An `op` that needs to do this raises the minimum.
  - **At `/`, use it only to create a row.** An older device that holds the operation at `/`
    and no `set` or `delete` at `/` for the row takes the row as one only the newer release can
    build. It keeps the row's changes and stops asking other devices for the missing root. To
    change a row that exists, use a path below `/`.
  - **It's safe to apply to a row that already has its effect.** A root (`set` at `/`) is served
    as the row is now, with the changes made after it still active. A device that builds the
    row from history applies those to it again.
  - **It doesn't create a persistent variable on its own.** An older device keeps a variable's
    changes only when a `set` root tells it the variable's scope.
  - **The release that adds it rebuilds the rows.** At its first start, it rebuilds from
    history every row that has an active change of that `op`: older builds stored those rows
    without it.
  - **Keep the new operation away from protocol 0** (releases through 0.34.0). Such a device
    doesn't keep it. Beside a root it understands, it skips the change. A row-shaped value at
    `/` it stores as the row. For a row it holds as deleted, or whose root it doesn't hold, its
    pull fails at that change and never gets past it. Devices from protocol 1 on serve a
    protocol-0 device only the kinds of change it knows (`PROTOCOL_0_CHANGE_OPS`; keep that
    rule, and that list, as they are). So set the new release's minimum to 1 or more, or update
    every protocol-0 device in the groups that will use the operation first. The minimum covers
    only the new release's own connections. Devices from protocol 1 on also pull from other
    sources when they sync through a protocol-0 device. They list those in their network info
    apart from the devices they elect (`extraSourceDeviceIds`), so elections don't count them,
    and a listed device notifies them of its changes. Keep that split while any device on
    protocol 1 remains. Even two directly connected protocol-1
    devices can use the older device as their only sync route to each other. The operation
    waits until they use a route that can carry it. Update the group's protocol-0 devices
    before rollout to remove that dependency.
  - **Account for sync positions on upgrade.** Protocol 1 ignores a protocol-0 peer's
    positions for other devices. Once that peer updates to protocol 1, it can pass on a
    position beyond an operation it missed, and a device that always ran protocol 1 can take
    that position from it. Nothing stored says which devices hold such a position. So at the
    new release's first start, reset sync positions on every device, not only on those that
    ran protocol 0. Each device then lists every source's changes again and stores only the
    ones it lacks. Devices take positions only from peers on their own protocol or a later
    one, from protocol 1 on, so a device on the new release doesn't take one from a
    protocol-1 peer.
    The daily missing change check can find operations skipped from a connected peer, and
    repairs what it finds. Use **Repair** for any gap it still reports. An operation beyond the
    last pull position is still waiting for sync and won't appear in the report.
    See [Network diagnostics](./Network-Diagnostics.md#missing-change-check).
- **A new `ChangeTrackingV2` column.** The change log gains an optional column in place
  when the existing columns still match. Changing a column's type, nullability or primary key
  can copy the whole log at upgrade. When promoting an attribute to a column, account for
  older rows in queries. Reading one returns its value, but filtering on the column misses it.

Raise `MIN_SYNC_PROTOCOL` when older devices can't take part safely. A device then neither pulls
from nor serves a device below it, in any group, and logs "update Peers on that device". The
connection stays up, so App Updates still reaches the older device. The minimum applies to
each direct sync connection. A device that meets it can still relay changes to devices its own
release accepts. Peers Services relays device messages but doesn't sync groups, so the minimum
doesn't affect it.

### System tables across releases

A Peers release defines its system tables in code. A device can preserve a new field on a
table it knows before it updates to the release that declares the field.

- **A new synced system table.** A device on a release after 0.34.2 defers a peer's rows for
  a system table its release doesn't have. It applies the rest of each pull, doesn't store
  those rows or pass them on, and keeps its sync position for that peer. Until it updates to
  a release with the table, each pull from that peer lists everything since that position
  again, and a device that syncs only through it waits for the rows too. A device on 0.34.2
  or earlier fails any pull that offers it a row of the new table. So update the group's
  devices to a release that defers before you ship the table. Otherwise, raise
  `SYNC_PROTOCOL`, don't serve the table's changes to peers below it, and reset sync
  positions at the new release's first start, as for a new kind of change, so devices that
  update list what they missed. If the table syncs in shared groups, raise `SYNC_PROTOCOL`
  and use that reset even when every device already defers unknown tables. A device on 0.35.12
  or earlier that keeps only a Reader's identity rows still passes on its position for the
  Reader's device, and the Reader's other device can take that position past a row it
  deferred. After the reset it lists the row again, and takes no position from a device on
  the earlier protocol. On a later release, a pull that keeps only a Reader's identity rows
  moves no position, so a device passes none on past rows it left out.
- **A local-only system table made synced.** An older device skips incoming rows for that
  table. A later change from the same peer moves its position past a skipped row, so it
  misses the row after updating. It also passes that position on, so a device on the new
  release can miss the row too. If you keep the table name, raise `SYNC_PROTOCOL` and use the
  same first-start reset. An updated device then lists what it skipped, and a device on the
  new release takes no position from an older one. If you use a new table for the synced
  data, follow the new-table rule above.
- **A synced system table removed.** List its name in `retiredSystemTableNames`
  (`peers-sdk/src/data/orm/retired-tables.ts`). Devices on the new release then skip changes
  older peers still offer for that table, and don't serve the ones they hold. Without the
  entry, a device that defers one of those rows holds its sync position for the peer that
  offered it, and a pull from a device on the new release fails when it reaches one of the
  table's rows in that device's change log.
- **A new field on a synced system table.** Make it optional: a required one shows its fill
  in rows written before it, and a signed row read with that fill no longer verifies. A
  device on a release after 0.34.5 keeps a field its release doesn't declare: it stores the
  field with the row, serves it, keeps it in its own saves, and signs it with the row. A
  device on 0.34.5 or earlier stores rows without the field, though its change log can still
  pass on the original value. A whole-row save on that device erases the field for every
  device, and every save of a signed row is a whole-row save. If a signature covers the new
  value, the older device's copy fails verification. Its group authority can then omit that
  member or group. If any group devices run 0.34.5 or earlier, have the release publish the
  field's value again once they update. On an unsigned table, an ordinary save of an
  unchanged row can send no change.
  Save the current row with `saveAsSnapshot: true` on a device that has the value. For a
  signed row, use its table's `signAndSave`. The `peers groups resign --all` command covers
  groups, memberships, packages and package versions. A user's profile needs its owner's
  signature. Rows stored without the field stay that way until they're written again.
- **A field changed or removed on a synced system table.** Keep each field's declared type,
  and don't add a value to an enum: add a field instead. A device on an earlier release
  refuses a synced row that holds a value its release's schema doesn't accept. It keeps the
  change and applies it once it updates. Until then it shows the row as it was before, or
  not at all.
  Leave optional fields optional and unused fields in the definition. Removing a field leaves
  its values in existing rows and can force the first build to process every affected row in memory at
  once. On a table created before whole rows, the declaration can be the only record that
  distinguishes a date, object or array from text. Removing it can turn the value into text
  and invalidate a signature. If a field becomes required, stored rows missing it show the
  fixed default recorded in the field metadata, or the type's empty value. A Zod default is a
  function and supplies no fixed value for that fill. A device whose release requires the
  field refuses a synced row written without it when the field has no default.

## Desktop update signal

Desktop apps treat the version `peers-services` reports as the newest release
(see [How devices hear about a release](./App-Updates.md#how-devices-hear-about-a-release)).
Each release therefore depends on two things:

- `full-release.js` keeps the `peers-services` version in lockstep with
  `peers-electron`. Do not bump `peers-services` on its own: desktop apps
  would treat the new version as a release and check the S3 feed for up to 24
  hours. The cost is small, but it is pointless.
- `peers-services` deploys before the installers reach S3. Devices see the new
  version within minutes, retry the feed while it lags, and pick up each
  platform's installer within about an hour of its upload.

## Dependency sync

After every release repo is published, Step 4 pins `peers-headless` to the
version just published. Step 1 only sees versions already on npm, so this pass
is what moves that consumer forward. Step 1 itself runs `update-deps.js` and
`link-deps.js` with `--host-only`, so official package manifests are left
alone.

`peers-headless` gets `@peers-app/peers-sdk` set to the release version. The
script fast-forwards that repo, installs from the registry, then lints,
builds, and tests. It commits and pushes only `package.json` and
`package-lock.json` inside the `peers-headless` repo. Its own version stays
`0.1.0`. It is not tagged or published.

Step 4b does the same for `peers-package-template`, which `peers packages create` clones from
its `main` branch: `@peers-app/peers-sdk` and `@peers-app/peers-ui` become the release version
(peer ranges `^<version>`). Commit template source changes **locally**, on `main`, before
running the release. Before it publishes anything, the release checks that the template is on
`main` with a clean working tree and fast-forwards it; Step 4b checks again. After Step 2's
builds, the release checks a copy of the committed files with real ids against this release's
SDK and peers-ui, packed from those builds: installed, linted, built, and tested. A template
that no longer builds or passes its tests stops the release there, before anything is
published. Step 4b repeats that check with both installed from npm, as a new package gets
them, commits the dependency pin in `package.json`, then pushes `main`, including any local
template commits. The dependency pin stays unchanged until the checks pass, so a failed or
interrupted check can be retried. If the template changes during validation, retry the release
with its source committed and its tree clean. Pushing it after npm publish means a new package
never asks for an SDK that isn't on npm yet; don't push template changes that need an unreleased
SDK before a release.

If either sync fails, the release stops before the later publish steps. A
repeat of the same version skips the commit when those manifests are already
pinned.

After `npm publish`, Step 3 waits for the version to be served before the next repo installs it:
npm must list the version and its tarball must download. npm scans new versions first ("Your
package is being processed and may take a few minutes to become available"), which has taken up
to about 25 minutes, so the wait allows 45. If a release
stops partway through Step 3, run it again without a release type (`npm run release:rerun`, or
`npm run release` once its saved secrets are gone): it keeps the
version, skips packages already on npm after tagging and pushing their release commits, and
carries on from the first repo it hadn't finished.

Steps 3 and 4 replace the local `@peers-app/*` links with registry installs,
because the published builds and the desktop installer must use them. Step 6
runs `link-deps.js --host-only` after Step 5 to put the links back; a release
that aborts after Step 3 starts relinks on exit too. Without the links, the dev
checkout loads two copies of `@peers-app/peers-sdk`: the dev app reports no
isolated package runtime, and the Tier 1 e2e scenarios fail. If the relink
fails, the script says so; run `node link-deps.js` before using the dev app or
running e2e.

Step 5 packages `peers-electron/public/` from this checkout. In Steps 2c and 5,
`npm run build:client:prod` runs `npm run clean:public` in `peers-electron/`
before webpack. The cleanup deletes ignored files in `public/`, including old
bundles, fonts and development source maps. It keeps `index.bundle.js` and
`frame.bundle.js` available to the dev app during compilation. Webpack overwrites
them in place, so if a reload or a package screen fails during the write, retry
after the build finishes. The 0.35.11 Mac app carried about 35 MB of development
maps and their gzip copies in `public/`.

Keep local work out of ignored paths. Before retrying Step 5, check `public/`
for untracked files that Git doesn't ignore. They can go into the installer.
Stop webpack watchers before releasing.

The packager (`electron-builder.js`, `files`) excludes `*.map` files throughout the
app and old gzip copies of the public bundles. Electron keeps `peers-device` and
`peers-isolate` as `file:` links even in a release. From those folders the packager
copies only `package.json`, `dist/` (without tests) and production dependencies.
The 0.35.11 Mac app included about 19 MB of sources, tests, maps and other
leftovers from those links, plus 30 MB for peers-device's Node build of
`better-sqlite3-multiple-ciphers`. The packager omits that build because Electron
passes its own driver to peers-device. The after-pack check
(`packaged-app-verifier.js`) fails the build if the app's driver is missing from
`app.asar`, if peers-device resolves a different copy, or if the driver can't open
an in-memory database in the packaged Electron.

If Step 5 fails (notarization refused with HTTP 403 means Apple wants a new
developer agreement signed), everything else is already published, so re-run
only that step. By then the abort has put the links back, and
`yarn release:local` must not run against them: `peers-device`'s
`npm rebuild` follows the link into `peers-sdk` and fails in its esbuild, and
the installer would bundle the links instead of the registry packages. First
put the registry installs back in the repos the Mac build compiles: in each of
`peers-isolate`, `peers-device`, `peers-ui`, `peers-cli`, and
`peers-electron`, delete the `node_modules/@peers-app/peers-sdk` and
`node_modules/@peers-app/peers-ui` links, then run `npm install --force`.
Then build with the release secrets loaded, and relink whether it succeeds or
not:

```bash
cd peers-electron
op run --env-file ~/.config/peers/release.env -- yarn release:local
cd .. && node link-deps.js --host-only
```

Without `op run`, the build has no Apple or AWS credentials, so it can neither
notarize nor publish.

Official packages (`official-packages/`) are not part of this release. Each
one is versioned, built, and promoted on its own through the package
[lifecycle](../Packages/package-lifecycle.md) (dev, then Promote to beta or
stable). A host release does not version them or bump their `@peers-app/*`
pins, with one exception. Electron's release workflow builds `isolation-smoke`
and `isolation-consumer` from `official-packages` main with `npm ci`. So Step 3
pins those two to the SDK and peers-ui it just published, then pushes
`official-packages`, just before it pushes `peers-electron`'s tag. The release
checks first that `official-packages` is on main and that those two fixtures'
`package.json` and `package-lock.json` have no local changes.

Step 2b still builds `isolation-smoke`,
`isolation-consumer`, and `timers` so the Tier 1 package and scheduler scenarios
can install them; that build does not commit or publish those packages. It first
builds `peers-core` the same way, before the `peers-headless` tests, since headless
hosts install Tasks from that build.
The two isolation fixtures build their guest API 3 declarations with
`peers-package build` through `npm run build`, as do the isolate test-artifact
builder and Electron's release workflow. Keep their SDK build dependency and
`esbuild` installed when preparing a fresh checkout.

## After the script

1. Check the published npm packages (`npm view <package-name>`).
2. Check the desktop artifacts (electron-builder / S3).
3. Confirm `https://peers.app` is the just-released `peers-services`. Running
   desktop apps start checking for the new version as soon as it is.
4. Commit the `peers-headless` and `peers-package-template` submodule pointers at the
   monorepo root, with the version's measurements when Step 2c kept them
   (`git add peers-headless peers-package-template snapshots/versions/<version>.json && git commit`).
