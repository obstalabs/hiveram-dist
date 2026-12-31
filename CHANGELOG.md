# Changelog

Customer-facing release notes for Hiveram. Downloads for each version are on the [releases page](https://github.com/obstalabs/hiveram-dist/releases).

## [0.68.1] - 2026-12-30

### Changed

- Include a nonempty `license-verify-keys` file in every hosted deployment bundle, including bundles kept for rollback. Activation and deployment now stop before making changes if the file is missing or empty.

### Fixed

- Deploying an update to an existing Fly app now preserves each machine’s CPU and memory settings unless you request a resize.
- The hosted server can now read its configuration even when the checkout used restrictive file permissions. Deployments of the main hosted service also check that the receiver for build notifications responds as expected.
- Deployment stops if Git is set to hide changes to tracked files. The error names the files and shows how to clear the setting.

## [0.68.0] - 2026-12-27

### Added

- Remote read-only access for agents (MCP) can use its own PostgreSQL login. Hiveram checks that this login can only read before it enables the access. (WO-3517)

- You can start a work order attempt, record its outcome, and see earlier attempts from the command line. Scripts can use the returned attempt ID to track each retry. (WO-3487)
- Hiveram now accepts licenses under more than one signing key, so a change to a key that your version already knows no longer requires you to reinstall. `workledger status` and the health page list the names of the keys your installation accepts. (WO-3522)

### Changed

- If a license was signed with a key your version does not know yet, Hiveram now says so and suggests an update. Versions released before this one do not know newer signing keys and still answer "invalid license key"; update them first. (WO-3522)

### Fixed

- After your trial expires, you can still read and export your work. If you try to make a change, Workledger says that the license has expired and how to activate a new one. (WO-2687)
- After you activate a key, a server started with `--http` alone accepts changes again within seconds, without a restart. Restart it once if it was started with `--mcp` under an expired trial, or if the trial ended just while the server was starting; until then you can still read and export. (WO-2687)
- With a local SQLite database, an update whose history cannot be written is now undone completely. Before, the change was kept and its history was missing. (WO-3485)
- When your license does not allow changes, `verify-pending` and `reconcile --close-phantoms` now stop before they run your verification command. (WO-2687)
- Closing work from an agent session no longer fails with an unknown CI status because GitHub CLI 2.108 printed a hint beside its answer. If CI status is unknown, the reason now tells a failed read from an answer that could not be parsed. (WO-3656)

## [0.67.0] - 2026-12-20

### Changed
- Connected agents can pick up an installed Workledger upgrade on their next request. Agents that support tool updates see the new tools without reconnecting. (WO-2112)
- Responses to agents are now compact by default; ask for the full view when you need it. The bare HTTP API keeps full replies by default and accepts `?view=compact`. (WO-2545)

### Added
- Remote MCP clients can now get, list, and search work orders and read their notes using an API key scoped to the project. (WO-3429)
- The server can now report how large its responses are, per tool, over a chosen time window. (WO-2544)
- Operators can opt in to a read-only remote MCP surface that can read work orders but never change them. It stays off unless explicitly enabled. (WO-3427)

## [0.66.0] - 2026-12-14

### Added
- See where each work order's time went: working time and waiting time, from its recorded history, in the CLI, MCP and HTTP API, for one work order or a whole project. (WO-3193)
- A work order read over the HTTP API can ask for the exact record stored at that project and ID with `?exact=true`, without following project aliases. (WO-3335)

### Fixed
- Deleting or merging work orders now always checks the removal policy and your claim on the exact record it changes. A request that addresses a record through a project alias, instead of the record's own project, is answered as if the record did not exist.

## [0.65.6] - 2026-12-13

### Fixed
- New hosted instances now start on their first deployment. (WO-3396)

## [0.65.5] - 2026-12-10

### Changed
- This release changes only how hosted instances are deployed; nothing changes in the software you install or run. (WO-3376)

## [0.65.4] - 2026-12-10

### Fixed
- A ledger’s background upkeep costs far less and runs once per deployment, however many replicas you run. (WO-3276)
- A push that refers to no work item no longer contacts the server. (WO-3337)
- When the commits of a push cannot be read, the check now reports that before it contacts the server. (WO-3337)

## [0.65.3] - 2026-12-03

### Fixed
- When code carries a link to its work order and the only change to that link is updating it to the work order's current revision, with its reason unchanged, the link now counts as carried across instead of removed. Before, the check asked for that update and then refused it. (WO-3200)

## [0.65.2] - 2026-12-02

### Fixed
- Work items in repositories hosted outside GitHub can be closed with the no-CI acknowledgement instead of failing on a GitHub lookup. (WO-2839)
- A repository recorded on GitHub always needs green GitHub CI to close, however its host name is written. (WO-3259)
- Work filed under an older project name now follows the CI rules of the project it belongs to when it is closed. (WO-3258)
- Closing work through the MCP server now reaches the same CI decision as the command line for repositories hosted outside GitHub. (WO-3260)

## [0.65.1] - 2026-12-01

### Fixed
- Dispatch checks now recognise a runner profile name that includes its model class, and say clearly when a runner name has no recognisable class. (WO-3061)
- When a dispatch check cannot find a file a work order lists, it now says how to mark a file the work will create. (WO-3001)
- When a dispatch check cannot confirm the main branch is green, it now shows the reason (shortened if long) instead of a generic message about output size. (WO-3231)
- After a reviewer sends work back, its fix round can be dispatched on top of its earlier work. (WO-3235)
- A send-back record can only be written by the send-back itself. (WO-3237)
- A send-back admits a fix round only for its own work order, even when two projects' names differ only by letter case. (WO-3242)
- When a local check's first error line is too long to capture in full, the dispatch check now says so instead of showing part of it as if it were complete. (WO-3243)
- A fix round after a send-back is admitted only when the ledger's history shows that send-back by the reviewer it names; a send-back record without that history no longer admits it. (WO-3241)

## [0.65.0] - 2026-11-30

### Added
- When verification fails, reviewers can send work back for changes and record the reason. (WO-2311)

## [0.64.0] - 2026-11-25

### Added
- The HTTP API reference now documents who made each history change: every recent-history entry carries an `actor` field naming who made the change, empty for entries recorded before history tracked it (unknown). (WO-3156)
- Work order history now records who made each change. Every new history entry names the identity that made it: the writer of an update, or the creator of a link between work orders. That name is kept when history is copied to an offline mirror, synced to a hosted ledger, or moved with `migrate-to-postgres`. History in JSON output (CLI, HTTP API and MCP) carries it in a new `actor` field; entries recorded before this release show it empty. (WO-3155)

### Fixed
- Batch updates and MCP updates now record who made the change instead of the tool's name, so work order history names the acting identity. An explicit writer given to a single MCP update is still recorded as provided. (WO-3158)
- Finishing a work order no longer clears an unrelated hold on work that depends on it. A work order waiting on an operator decision, an external service or customer, failure fallout, or an authority override stays blocked with its reason intact when a prerequisite finishes; only a block that is genuinely waiting on that prerequisite is lifted, and only once every prerequisite it waits on has finished. When a block is lifted, a note records which work order closed, so the change is never silent. If one dependent work order cannot be updated, the remaining dependents are still processed, every work order that was unblocked keeps its unblock and its notification, and the failure is reported naming the affected work order instead of being dropped. (WO-2302, WO-3143)

### Changed
- Behaviour change (stricter): a single `--authorized-removal` value may carry at most one `reason=` and one `evidence=`. Giving either field twice in the same value is now refused, and the message names the repeated field and where it appears; before, the second assignment quietly replaced the first, so text you typed could be lost. A reason or evidence that contains commas still works as before, as long as each field appears once. (WO-3126)
- Behaviour change (stricter): when code that carries a link to its work order is replaced in place, the link must come across unchanged. Rewording its reason now counts as changing the link and needs the same approval as removing it, including when the code keeps its name but its behaviour changed, and however the work order is written. The same now holds when the code is left exactly as it was and only the link's reason is reworded. (WO-3103, WO-3149, WO-3151, WO-3166)

## [0.63.2] - 2026-11-23

### Fixed
- Editing a line in place no longer reports its unchanged link to a work order as broken. (WO-3122)
- The audit command now refuses an output format it cannot produce instead of quietly ignoring the request; its report is always JSON. (WO-3023)
- An audit report written to a file appears complete or not at all: the report is fully written and flushed to disk before it appears at its destination, an interrupted write can no longer leave a half-written report, and an existing file is never replaced. If the chosen output directory cannot support this guarantee, the command says so and asks for a different directory. (WO-3023)
- MCP clients see the required fields of the memory and artifact write tools again: storing needs a project, a key and the content, and promoting a draft needs a project and a key. A call that leaves one out is refused before anything is written. (WO-3112)

### Changed
- Behaviour change (looser): the reason and evidence given with `--authorized-removal` can now contain commas, for example `--authorized-removal 'kind=...,id=...,reason=a, b and c'`. Text after a comma that has no `=` in it belongs to the reason or evidence before it. The kind and id still cannot contain a comma, and text after a comma that contains `=` still starts a new field, so an unknown field name is still refused. When a value is refused, the message now says which part failed and that commas are allowed only inside the reason and evidence. (WO-3116)

## [0.63.1] - 2026-11-22

### Fixed
- Internal fix to the deployment tooling of the hosted service. No command, flag, or output changed. (WO-3099)

## [0.63.0] - 2026-11-21

### Added
- Something new is being built into how Workledger keeps code and work records in step. This release carries the early pieces; the full story comes in a later release. (WO-2983)
- New setting `budget.default_lease_lifetime` in the Hiveram configuration file: how long a budget lease lives when it is created without an expiry time. The default stays 60 minutes; an expiry you give when creating a lease still wins. A value that is not a positive duration (for example `sixty` or `0s`) is reported in the log when the server starts and the 60-minute default is used. `workledger status` shows the value in force and where it comes from; when you work against a hosted ledger it says that the server's setting applies. (WO-2951)
- A new audit command, for the change in front of you or the whole history. What it looks for will be described in a later release. (WO-2986)
- Checks now account for everything they were asked to look at, so something that was skipped can no longer pass as clean. (WO-2859)

### Changed
- Behaviour change (stricter): some changes that drop an existing link between code and its work order are now refused unless the work order approved the removal beforehand. If a change is refused, record the approval on the work order and try again. (WO-2970)
- The CLI now says which ledger it is reading when that is a new local one. Notices, including the ledger name for empty results, go to stderr so stdout stays the same. It also points out an unused connection file and how to connect. `status` names the backend, its path or URL without credentials, and where the setting came from. (WO-2921)
- Behaviour change (stricter): a budget lease can now be released only by the one who created it, by the active holder of its work order, or by an operator using the override with a reason (`workledger budget release ... --claim-override --claim-override-reason "..."`, or `claim_override` and `claim_override_reason` over MCP and HTTP). Anyone else is refused, and the message says who can release it. A lease is released once; releasing it again is refused. A lease past its expiry can still be released. Names on this ledger are declared, not verified. (WO-2950)
- Behaviour change (stricter): you cannot mark someone's active work as done in one step: not through update, update-many or close, on the command line, over HTTP or MCP, not by importing a bundle in merge mode, and not through the automatic completion of a parent when its last child closes; the `--override-live-claim` flag does not change this. Not covered: `import --force`, which replaces a work order's status and content from a file and leaves the local claim in place, so it can still mark actively held work as done; offline sync, which copies records written elsewhere; and a new client talking to an older server, where the server decides. If another actor holds an active claim on a work order, release their claim first, with a reason (`workledger release <project> <id> --claim-override --claim-override-reason "<reason>" --override-live-claim`), then close it; or ask them to release, or wait until they have been quiet for 15 minutes. Before, `update --status done` with `--override-live-claim` closed it in one step. Closing your own work, and closing work whose holder has gone quiet, are unchanged. A parent held by someone else stays open with a note when its last child closes. Waiting alone does not complete it, even after the holder goes quiet or releases: its holder closes it, or a later update of one of its finished children completes it once the holder is quiet. A bundle import that would close actively held work lists it as a conflict and applies the rest. (WO-2942)
- Behaviour change (stricter): overriding someone else's claim is now refused when that holder wrote to the work order in the last 15 minutes (a note, or taking or renewing the claim). The refusal names the holder, how long ago they wrote, and what to do: add a note (no override needed), ask them to release or wait, or, for an update of one work order or a release, pass the new `--override-live-claim` flag with the override and its reason. The name given with the override is declared, not verified. Other commands that accept an override have no such flag and are refused while the holder is active. Closing a work order whose executor still holds a fresh claim is refused the same way, so release the claim before handing work over. Also: `update --claim-override` now requires `--expected-rev`, and tells you the current revision if you leave it out. `get` and `context` show when the holder last wrote and whether the claim is live. The 15 minutes can be changed with `claims.live_window` in the server's configuration file; a value that is not a duration, or a configuration file that cannot be read, is reported in the log when the server starts and the default is used. `verify-pending` waits for an active holder instead of failing: it prints one "deferred" line and tries again later. When the server is older than this change, `get` and `context` show no liveness and `context` says the server did not report it. (WO-2625)
- A closure record is now recognised only when the system wrote it as part of closing the work order. A note that merely contains closure-record text is ignored everywhere: when checking a closure, when deciding whether a dependency is finished, in budget reports and in closure statistics. A damaged closure record no longer stops a dependency check; it is reported and treated as missing. Closure statistics for overrides and no-code closures are taken from the record itself, so wording in notes no longer counts toward them. (WO-2887)
- Internal test coverage for the pre-push check when it cannot start or finish its own build. No command, flag, or output changed. (WO-2917)
- Internal test coverage for how the closure check picks CI results from a later commit. No command, flag, or output changed. (WO-2915)
- Internal test coverage for the closure check when GitHub returns more results than it reads or an unreadable answer. No command, flag, or output changed. (WO-2914)
- Behaviour change (stricter): when GitHub's CI results for a commit can be read but the information about what triggered each run cannot, the closure check and the pre-dispatch check no longer report green. Failed runs still count as failed and unfinished runs still wait; passing runs alone now give "unknown" with a message saying the trigger information could not be read. Before this, scheduled or manually started runs could be mistaken for the commit's own CI in that situation. A check that your branch protection requires still counts. If you see the new message, retry once GitHub is answering. (WO-2913)
- Behaviour change: when the commit a work order is closed with has no CI results of its own (for example inside a rebase-merged pull request), the closure check now uses the results of the merged pull request that contained it instead of a later commit, and the closure record names that pull request and commit. A commit that reached the default branch without a merged pull request is now refused; the audited closure override remains the only way past it. If you do not use pull requests, close with a commit that has its own CI results. If GitHub refuses the lookup, the check stops and names the HTTP status. Applies equally from the command line, MCP and the HTTP API. (WO-2890)
- Closing a work order now stores its closure record in the same step as the close itself, marked by the system so that an ordinary note with the same text can no longer pass for one. Notes show the mark as `kind`. Existing closure records are marked once, when you first run this version. After you upgrade, a close made by an older version directly against the shared store is not marked and will be treated as having no closure record. A close made offline by an older version is different: its record is marked the first time a newer version opens that offline database, because existing records are marked once per database, and the mark is then copied to the shared store when that seat syncs. So upgrade every seat before closing work offline. A storage backend that cannot store the record together with the close now refuses the close instead of adding the record afterwards. The offline read mirror keeps the mark and the name on each note. (WO-2886)
- Anyone can now add a note to a work order that someone else is working on, without an override. The note records the name the writer gave when adding it; that name is declared by the writer and is not verified against their credentials. Changing the work order itself (status, priority, content, relationships, linked commits, artifacts, closing it) still requires holding the claim. Notes written before this release show no name. (WO-2255)
- Checks no longer follow a symbolic link that points outside the checkout, and they list any they skipped. (WO-2899)
- Checking staged changes now refuses edits to registered test fixtures; check the commit range instead. (WO-2898)
- Refusals that suggest alternatives now list at most eight, closest match at the top, and say how many more there are. (WO-2881)
- Internal test coverage. No command, flag, or output changed. (WO-2877)
- A run that produces no output removes the earlier output file and says so. Behaviour change: when a check prints its detailed output to standard output, it is now one JSON object holding the report and the detail; scripts that read the old shape need updating. An earlier output file is replaced only by a complete new one, and paths outside the checked directory are refused. When detailed output is requested and the run produces none, the command now exits with an error. (WO-2878)
- `workledger deps --blocking` marks each dependency in the chain with whether it blocks the work order from starting and the reason (open, not yet merged, cancelled, or already done); where run without a local repository, a finished dependency stays marked as blocking so you are never told it is safe when reachability is unknown. (WO-2844)
- The pre-dispatch check now judges the default branch from GitHub's own CI results on that commit instead of re-running the test suite locally, so it finishes in seconds and names any failing check. CI and a local run can disagree (different platforms, lint, late checks), and this check now trusts CI. A local test run is still available on request, and is used automatically when CI results cannot be read. (WO-2841)
- Internal consolidation of how closure records are read. No command, flag, or output changed. (WO-2885)
- Closure checks now read every page of GitHub check-runs, up to 1,000, so a failed check beyond the first thirty is no longer missed; a verdict that needed more than one page says so. (WO-2876)
- **Breaking:** `workledger deps` and `deps-tree` now show one consistent dependency chain no matter which surface you ask from, and the JSON output shape changed from an array to one `{nodes, unrecorded}` envelope, so scripts that read the old array now read `.nodes`; MCP callers read `nodes`. Each dependency names where it came from (a recorded link, the older depends_on field, or a prose reference that needs recording). New `--open-only` and `--status` flags filter to the dependencies you still need. (WO-2843)
- **Breaking:** `workledger identity set` and `identity link` overrides now need an audit work order, matching every other canonical write; pass `--claim-wo <id>` (naming an unclaimed work order acquires it) instead of only a reason. (WO-2774)
  An identity override adds three audit notes to that work order: acquiring the identity lock, changing the identity record and releasing the lock. (WO-2880)
- MCP task-bundle saves that name an unclaimed work order now claim it automatically, as the command line and API already did; before, MCP refused unless you already held the claim. If the save then fails, only the claim acquired for that save is released; claims you already held stay. (WO-2790)
- Breaking for scripts that read exit codes: a command-line write that succeeds but cannot read its result back now exits with code 2 instead of 1, and reports `post_write_read_failed`. This applies to every such write, including memory and artifact saves and promotions through the API, not only task-bundle saves. Treat exit code 2 as written; do not retry the write. Earlier releases exit 1 for the same outcome. (WO-2790)
- Automatically acquired work order claims are recorded before saving and released if saving fails; claims you already held remain in place. (WO-2788)
- Breaking: canonical artifact writes and memory promotions now require a work order claim on every surface. Naming an unclaimed work order acquires it automatically, including from the command line. An override must now name the work order used for the audit; before, the HTTP API and MCP tools accepted an override with only a reason. Pass the work order with claim_wo_id (API and MCP) or --claim-wo (command line). (WO-2728)
- **Breaking:** CLI, MCP and HTTP relationship creation no longer accepts legacy names. Use `companion_of` for `related_to`, `extends` for `child_of`, and `depends_on` for `blocked_by`; replace `parent_of` with `extends`, `blocks` with `depends_on`, and `supersedes` with `superseded_by` while reversing the endpoints. Refusals give the exact replacement command. Existing links and deletion by legacy names keep working. (WO-2430)

### Fixed
- When hosted checks are unavailable, Workledger runs the project's declared verification and explains any failure or missing evidence. (WO-2997)
- The command line and MCP server can connect to your hosted ledger using the installer's credential file. Existing MCP registrations can remove the duplicate credentials from the agent settings after upgrading. (WO-2393)
- Task export now succeeds when its checks pass, and an MCP export that stalls returns a named timeout instead of holding the request open. (WO-2922)
- A budget lease past its expiry time no longer shows as active when you read or list it. It shows as expired, and listing active leases leaves it out, everywhere: the command line, MCP and the HTTP API. Whether a lease has expired when you read or list it is decided by the clock of the server that holds it, not by your computer's clock. (An expiry you give as a number of minutes from now is still counted from your computer's clock when you create the lease.) (WO-2949)
- An active claim holder could be read as inactive after notes were synced from an offline seat or imported by the mirror, which let a plain claim override through. This is fixed. (WO-2940)
- On a PostgreSQL-backed server, a claim override could land in the instant after the holder wrote a note. The server now makes the two wait for each other, so the override sees the note and is refused. (WO-2941)

## [0.62.0] - 2026-11-01

### Changed
- **Breaking:** HTTP task export uses the configured repository and requires an authenticated reason to skip checkout checks. Export policies accept only `require_operator_review` and `deny_path:<relative glob>` with ASCII paths; free-text policies are refused. Control characters and invisible formatting in input fields are refused before they can add instructions to a task. (WO-2165)
- **Breaking for MCP clients:** the event, bundle, solution-lattice and analysis-case list tools now return an object instead of a bare array: `{"events": [...]}`, `{"bundles": [...]}` (governance and release bundles), `{"lattices": [...]}`, `{"cases": [...]}`. Clients that read the old bare array must read the named field. (WO-2664)
- **Breaking:** `workledger release` now releases only your own claim: pass the actor you claimed as with `--claim-actor`. Clearing someone else's claim requires `--claim-override` and a reason with `--claim-override-reason`. Clients older than this version have no `--claim-actor` on `release`: set `WORKLEDGER_ACTOR` to the name you claim with, so the claim and the release come from the same identity. (WO-2673)
- **Breaking:** Status no longer contacts a default server when no HTTP endpoint is configured. Set `WORKLEDGER_URL`, `WORKLEDGER_HOST` or `connection.url`; the old `WORKLEDGER_HTTP_URL` setting is no longer read. (WO-2650)
- Updating status or sections, or linking a commit, no longer reserves a work order for the caller. Explicit claims still protect work from other callers. (WO-2672)

### Fixed
- JSON readers of unresolved-method suggestions now receive names only in qualified_candidates, with any omitted count in omitted_candidates; the displayed message is unchanged. (WO-2901)
- Closing a work order whose commit landed through a rebase-merge now works with that commit: when it has no CI results of its own, the close uses the results of the nearest later commit on the default branch and records which commit supplied them. If no later commit has results, the close is still refused. (WO-2882)
- Exported tasks now contain the complete instructions, verification command and work order version, and can be saved as durable dispatch records. (WO-2165)
- Saving or promoting artifacts and memory through MCP now honors the work order claim you hold, and refusals name the correct content type. Save and promotion refusals retain claim details and recovery guidance. (WO-2663)
- Search recognizes existing positional projects while preserving unquoted queries, similarity search accepts query text, and both commands report an error for TSV requests instead of returning an unexpected format. (WO-2599)
- On a fresh installation with no agent config, doctor shows the registration command or settings fragment and the file where it belongs. (WO-2603)
- Doctor no longer warns about normal MCP permission prompts or complete approvals; explicit denials still name the affected tools in user and project settings. (WO-2643)
- Creating a work order on a hosted ledger keeps its provenance links and honors the requested strict contract checks. (WO-2609)

## [0.61.0] - 2026-10-27

### Added
- `workledger reaped <project> --expiring` lists the work orders the inactivity
  sweep will cancel in the next 7 days (`--days` to change), with each deadline,
  so you can keep them before they are cancelled. `workledger doctor --project`
  warns when that list is not empty (WO-2623).

### Fixed
- Windows: home directories, `~\` paths and key files saved with Windows line
  endings now resolve the same way as on macOS and Linux, and `memory put`
  shows an input hint instead of waiting when nothing is piped in (WO-2608).
- Windows: capture promotion keeps input inside the allowed temporary
  directories, as it already did on macOS and Linux (WO-2600).
- When MCP registration is missing, `doctor` prints the exact command to
  register the installed `workledger` with Claude Code, Codex or Qwen,
  including paths with spaces (WO-2603).
- `doctor` checks the connection saved in your configuration file and no
  longer reports an unused local database as a failure (WO-2626).
- With a hosted ledger, `plan`, `next`, `queue` and `reaped` showed only the
  first 50 work orders. They now read every work order, or stop with a clear
  error instead of a shortened list (WO-2621).
- Windows: `scoop install workledger` stayed on 0.54.2 from 0.55.6 to 0.60.0. Scoop
  now receives every release, and the release checks that Homebrew and Scoop both
  show the new version (WO-2156).

## [0.60.1] - 2026-10-24

### Fixed
- 0.60.0 was not published as a GitHub Release: its release archives were never
  built. 0.60.1 is the first release that ships the 0.60.0 changes; install
  0.60.1 or later. The 0.60.0 container image was published and contains the
  same product changes (WO-2579).

## [0.60.0] - 2026-10-23

### Added
- `workledger update` accepts `--found-in <project/WO-N>` to record where a
  follow-up was found, using the same checks as `--depends-on` (WO-1330).

### Changed
- Budget spend can now be recorded by token counts alone when no trusted
  price is available; dollar budgets are unaffected (WO-2522).
- The release notes for 0.55.1 through 0.55.5 now state accurately that those
  versions were not published as GitHub Releases and that the Helm chart first
  became downloadable with 0.55.6 (WO-2010).

### Fixed
- Release archives now contain only the `workledger` binary and the public
  distribution's README, CHANGELOG and LICENSE (WO-2579).
- The inactivity sweep no longer cancels work that is claimed, priority P0 or
  P1, ready for dispatch, waiting for verification or landing, waiting on an
  operator decision, or depended on by active work. A swept work order's
  reason now lists what was checked (WO-2268, WO-1383).
- `workledger recent` answers from a bounded server-side query instead of
  reading every work order, so it works on large shared ledgers (WO-2180).
- Releasing a work order that has no active claim succeeds and reports
  `no_active_claim`, instead of re-checking closure and failing (WO-2461).
- The MCP `workledger_add_note` tool accepts `claim_override` with a required
  reason, matching what the claim refusal tells you to do (WO-2258).
- Closure CI checks run `gh` from the repository checkout, and a failed lookup
  now shows the first line of the `gh` error (WO-1670).
- Edits to contract sections with variant names (for example `Acceptance`
  or `scope_2026_10_19`) now advance the work order's intent revision
  (WO-2553).
- Fewer false credential warnings on work orders and friction reports that
  quote code, while real secrets are still refused (WO-1672).
- Closure refusals name a forbidden attribution trailer as such, and give an
  override path for commits already on the main branch (WO-2558).
- CLI errors print once without the usage text (WO-2512); a failed audit note
  after a successful MCP update is reported as a warning (WO-1292); a parent
  stays open when its own acceptance goes beyond its children (WO-959);
  decomposition validates everything before writing (WO-2463); reopened
  verifications state their reason (WO-2259).

## [0.59.0] - 2026-10-17

### Added
- Budget spend events can now carry the token counts your provider reported
  (provider, model, and input, output, cache and reasoning tokens) through the
  CLI, API and MCP tools. A count that was not reported stays empty instead of
  reading as zero, and totals are kept separate for each provider and model
  (WO-2500).
- `budget spend-events` reads one work order's spend over a time window, and can
  summarise spend for work orders closed with green CI, grouped by complexity
  tier (WO-2496).

### Fixed
- Budget lease and spend listings return an empty list instead of `null`, and the
  MCP budget tools' results now pass client validation (WO-2496).
- Repeated friction reports with the same fingerprint are added to the open work
  order instead of creating duplicates, and keep a running occurrence count
  (WO-2304).

## [0.58.1] - 2026-10-02

### Fixed
- The local pre-push check now cancels the push whenever it cannot reach a
  verdict, and names the reason: it ran out of time, it could not stop its own
  work cleanly, the server was unreachable, or the check failed to start.
  Previously a check that ran out of time allowed the push. To push anyway,
  prefix that one push with `WORKLEDGER_SKIP_MERGE_GATE=1`; every use prints an
  audit line (WO-2308).
- With an API key configured, work orders claimed by one CLI command are no
  longer refused by the next command run from the same shell; claims are now
  recorded under your key's identity instead of a generic "cli" name (WO-2330).
- Work orders awaiting final promotion are no longer closed automatically by
  background reconciliation unless the caller is authorised to promote them;
  instead they are listed with the reason, so every promotion is attributable
  (WO-2323).

## [0.58.0] - 2026-09-30

### Added
- Writing to the database directly, rather than through the server, now prints
  a notice, so these writes are visible before they are phased out (WO-2322).

## [0.57.0] - 2026-09-28

### Added
- `reaped --defects` lists cancelled work orders whose reason is missing or
  unrecognized, so a swept record is distinguishable from a decided one (WO-2267).
- Release status now shows whether work has been merged but not yet released, so a
  merge is no longer mistaken for a shipped version (WO-2307).

### Fixed
- Updating a work order's dependencies now returns the updated record rather than
  its state from before the update (WO-2036).

## [0.56.4] - 2026-09-27

### Fixed
- When you update a work order, the relationships in the response are limited to
  the ones your key is allowed to see (WO-2034).
- Closure verification now receives the complete proof, so a close is checked
  against the canonical branch state as intended (WO-1670).

## [0.56.3] - 2026-09-26

### Fixed
- Closing a work order while acknowledging its outstanding follow-ups is now
  accepted, instead of being refused until you overrode the check (WO-2299).
- Structured closure evidence you supply is now checked as intended, so a commit
  reference that was never linked is caught at close time rather than passing
  unexamined (WO-2300).
- A work order naming a file that no longer exists is refused when you dispatch
  it, rather than failing later for whoever picks it up (WO-2274).

## [0.56.2] - 2026-09-25

### Fixed
- When you update a work order, the response now reflects the relationships
  stored on it. A warning about a missing reference clears in that same
  response rather than waiting for the next read (WO-2032).
- Quality checks now account only for the relationships your key is allowed to
  see, so a hidden relationship cannot silently satisfy a requirement on your
  behalf (WO-2031).

## [0.56.1] - 2026-09-24

### Fixed
- A reference to a work order in another project is now matched by that project's
  exact identity. Previously a reference could be satisfied by a work order with
  the same number in a different project, so a warning about a missing reference
  could be hidden when it should have been shown. References without a project
  still belong to the work order's own project, and a reference naming a project
  that cannot be found is now reported rather than quietly treated as local
  (WO-2029).

## [0.56.0] - 2026-09-24

### Added
- A work order can now list files that should be read for background without
  allowing them to be changed. Previously the only way to give an agent the
  context it needed was to add those files to the list it was allowed to edit,
  which granted more permission than the work actually required. Files named for
  reading stay read-only, what may be changed is exactly what it was before, and
  a work order that does not use this behaves as it always has. (WO-2174)
- When you create a work order you can point at those background files directly,
  repeating the option once per file. (WO-2248)
- If the wrong person or agent was recorded as having done the work on a record
  awaiting review, that can now be corrected. The correction is added as a note,
  carries the identity of whoever made it, and leaves the original entry visible,
  so the record shows both what was first written and what corrected it. (WO-2253)

### Fixed
- Work could be handed to review under the same identity that would then approve
  it, which meant the same party effectively signed off on its own work. That is
  now refused, with an explanation of how to name whoever actually did the work.
  The command also tells you which identity it is about to record before it
  writes anything, so the ordinary case is a reminder rather than a refusal.
  (WO-2252)
- The check that runs before you publish could ask you to move a work order into
  a state the system does not permit, leaving no way forward except to bypass the
  check entirely. Work that has been reviewed but not yet merged now passes, and
  every refusal names only states you can actually move to. (WO-1906)

## [0.55.26] - 2026-09-21

### Fixed
- `workledger --version` reported an unknown flag instead of printing the
  version. It now prints the same line as `workledger version` and exits
  successfully, without contacting a licence server or a backend first.
- On an installation without a licence, `workledger status` listed local
  changes as permitted while every command refused them. The reported
  capabilities are now taken from the same check the commands apply, so what
  the status says and what the tool allows agree, and the reason is stated.
- Duplicate-work warnings shown when you create a work order now consider every
  project you can see, and include work that was previously cancelled, with the
  reason it was cancelled. Nothing is matched that you do not have access to,
  and the number of results is unchanged.
- Writes to stored notes and context now carry the same revision check on every
  supported database, so a write made against an out-of-date copy is refused
  rather than silently overwriting a newer one.
- Published examples and workflows now carry their work-order references, so
  every change in the distribution points back to its record.

## [0.55.25] - 2026-09-16

### Fixed
- A work order could be saved with an invalid internal number, after which one
  part of the system would show it and another would refuse it. Such a record is
  now rejected when it is saved, so every view agrees on what exists.
- A project name containing spaces could be accepted when work was first
  recorded, producing a project that no longer matched the name anyone typed.
  Project names are now checked at that point, and a name with spaces is
  refused rather than quietly altered - a silently corrected name would not be
  the one you chose. Projects you already have are unaffected and remain fully
  readable.

## [0.55.24] - 2026-09-14

### Fixed
- Work orders whose changes were delivered as part of a combined commit could
  not find that commit, and were reported as having nothing landed. They are now
  matched to the probable commit and shown as a candidate for review. The match
  is presented as a suggestion, never treated as proof, and never completes a
  work order on its own.
- Verification could fail for a project whose tests pass normally, because the
  isolated environment it ran in did not match a real one. The environment now
  uses conventional locations, so a passing project verifies as passing.
  Verification remains fully isolated from your own configuration.
- Work orders that nobody had looked at yet were being cancelled automatically
  for inactivity. For a record filed and not yet reviewed, no activity is
  expected and says nothing about its value. Such records are now kept and the
  skip is logged. Once anyone acts on a record - a note, a status change, any
  edit - the usual inactivity rules resume. Records that genuinely were worked
  and then abandoned are still cleaned up.

## [0.55.23] - 2026-09-14

### Fixed
- When an automated agent lacked the authority to mark a work order done, the
  refusal said only that the authority was missing and gave no way forward.
  The message now explains the handoff: an authorized person reviews the work
  and completes it, supplying proof that the change is on the canonical branch.
  It also states plainly that automated agents must not grant themselves this
  authority. The rules governing who may complete work, and what proof is
  required, are unchanged - only the explanation improved.

## [0.55.22] - 2026-09-13

### Fixed
- Work orders that had already been delivered were being cancelled as
  abandoned. The automatic clean-up of stale work orders looked only at how
  long a record had been untouched - and a finished work order is untouched
  by definition, so completed work was the most likely to be swept away. Work
  orders with a linked commit are now left alone. Genuinely abandoned ones
  are still cleaned up. If this has already affected your records, they were
  cancelled rather than deleted and can be reopened.

## [0.55.21] - 2026-09-12

### Fixed
- Verifying completed work orders reported errors for ones it had just
  closed. The closures were correct and nothing was lost, but the run ended
  with a list of failures that looked alarming and made real problems hard
  to spot among them. Those false reports are gone. Genuine failures are
  still reported.

## [0.55.20] - 2026-09-11

### Fixed
- Completed work orders awaiting verification were being reopened instead of
  closed. If your team squashes pull requests when merging, the check that
  looks for the work order's commit on your main branch could never find it,
  so finished work stayed open and eventually aged out. Verification now
  finds the squashed commit. Work orders that genuinely never landed are
  still reopened, as before.

## [0.55.19] - 2026-09-10

### Fixed
- Searching your work orders from a connected assistant returned an error
  instead of results. The previous release said this was fixed; duplicate
  detection was, but search was not. It works now. No action is needed
  beyond upgrading.

## [0.55.18] - 2026-09-10

### Fixed
- Searching your work orders and checking for duplicates work again from
  connected assistants. Both returned an error instead of results, and the
  only way round it was to pull back every full record. No action is needed
  beyond upgrading.

## [0.55.15] - 2026-09-08

### Added
- Task bundles handed to an automated runner now carry an explicit halt rule: if the runner meets a decision the work order does not answer, it must stop and record what was missing instead of choosing for you. The rule appears in both the readable and machine-readable forms of the bundle.
- Work order readiness now reports two additional advisories: wording that leaves a choice to whoever picks the work up, and questions left open in the acceptance criteria. Both are advisory. They never withhold a readiness badge and they change no existing work order's state.

### Changed
- Every change to the service is now checked against the previously published client before it can be accepted. A client from the last release drives the new server over HTTP, so a change that would stop older clients reading responses is caught before it ships rather than after you upgrade.

## [0.55.14] - 2026-09-07

### Fixed
- Older clients keep working after a server upgrade. Search and similar-item results are returned in the form the client understands: clients from before 0.55.10 receive complete work-order rows, and newer clients receive the compact form only when they ask for it.
- When a client cannot read a server response, the error now says which side is older and what to do, in one sentence, instead of showing an internal row number. The same explanation appears in tool errors and in `workledger doctor`.
- Deployments on the hardened container image are verified over HTTPS on each running machine. Verification no longer needs SSH or a shell inside the image, which the hardened image does not provide.

## [0.55.13] - 2026-09-06

### Note
- Version 0.55.12 was prepared but never published, so no downloads exist for it; like 0.55.9 through 0.55.11 before it, its changes are carried by this release. Nothing about the artifacts or the install commands changed, and no action is required.

### Changed
- Releases are no longer held back by the disconnected-node install proof introduced in 0.55.9. The proof still runs on every release and its result is recorded in the release run, but a failure in the proof itself no longer prevents the image and chart from publishing. It becomes a hard requirement again once it has passed on a real release.
- Internal restructuring of the command-line tool's test suite so releases stop timing out at the test stage. No command, flag, or output changed.

## [0.55.12] - 2026-09-03

### Note
- Versions 0.55.9, 0.55.10 and 0.55.11 were prepared but never published, so no downloads exist for them; 0.55.12 is the first release that carries the changes listed under those entries. Nothing about the artifacts or the install commands changed, and no action is required.

## [0.55.10] - 2026-09-03

### Changed
- The install instructions on this repository's front page now lead with the registry install and no longer name a specific version, so they stay correct as releases land. The airgapped download path resolves the current release itself rather than pointing at a fixed one.

## [0.55.9] - 2026-09-03

### Changed
- Each release now installs the published container image into a disconnected Kubernetes node and requires it to start, using the same node-preloaded commands published in the chart's own README. The node has no route to any registry, and the release fails if the image cannot be resolved from the node alone. This proves the airgapped install path against the exact image being released rather than a rebuild of it. Currently covers `linux/amd64`; the same proof for `linux/arm64` follows. Nothing about the artifacts or the install commands changed, and no action is required.

## [0.55.8] - 2026-09-01

### Changed
- The distribution licence has been restated to cover every artifact published here, including the container image and the Helm chart, and to name Obsta Labs Pte. Ltd., Singapore as the licensor. The terms are unchanged in substance: these artifacts are proprietary and licensed for use under a commercial agreement, subscription, or written evaluation permission.

### Fixed
- The container image now appears in this repository's package listing. It was always pullable, but it was filed under a different repository, so browsing here showed no image. Nothing about the image itself changed and no action is required.

### Added
- The Helm chart installs directly from the registry, with no download step:

  ```bash
  helm install workledger oci://ghcr.io/obstalabs/charts/workledger --version 0.55.8
  ```

  The chart tarball remains attached to every release for airgapped and mirrored
  installs, and each release verifies that both copies are byte-identical.
- Every release now verifies that the published image can be pulled with no credentials, on both `linux/amd64` and `linux/arm64`, before the release is announced. If an image is not reachable to an anonymous client, the release fails instead of publishing.

### Note
- Images published before v0.55.7 are listed under the previous repository. They remain pullable at the same address and their checksums are unchanged.

## [0.55.7] - 2026-09-01

### Note
- This version published the container image only. Its release page carries no downloads; use v0.55.8, which contains the same changes with everything published.

## [0.55.6] - 2026-09-01

### Added
- The Workledger Helm chart is published as a release asset. Deploy on Kubernetes against your own PostgreSQL, with a values schema, per-value documentation, an optional migration hook, and restricted Pod Security defaults.

### Changed
- The container image is published alongside the rest of the distribution, so it can be pulled from the same place you download everything else.

### Note
- This release supersedes 0.55.0 through 0.55.5, which were tagged but never published. Install 0.55.6.

## [0.55.5] - 2026-08-31

### Added
- The Workledger Helm chart was prepared as a release asset; it first became downloadable with 0.55.6. Deploy on Kubernetes against your own PostgreSQL, with a values schema, per-value documentation, an optional migration hook, and restricted Pod Security defaults.

### Changed
- The container image is now published alongside the rest of the distribution, so it can be pulled from the same place you download everything else.

### Note
- 0.55.0 through 0.55.5 were tagged but not published as GitHub Releases. Install 0.55.6 or later.

## [0.55.4] - 2026-08-31

### Added
- The Workledger Helm chart was prepared as a release asset; it first became downloadable with 0.55.6. Deploy on Kubernetes against your own PostgreSQL, with a values schema, per-value documentation, an optional migration hook, and restricted Pod Security defaults.

### Fixed
- The container image no longer refuses a valid license after a key rotation, and expired licenses are still refused. The fix was proven on native amd64 and arm64 build hardware; the released arm64 image of this tag was not runtime-proven with its release verifier.

### Note
- 0.55.0 through 0.55.4 were tagged but not published as GitHub Releases. Install 0.55.6 or later.

## [0.55.3] - 2026-08-30

### Note
- The OCI image index for this tag published. The final GitHub Release job failed during public-distribution validation, so no GitHub Release, binaries, or chart asset was published for this tag.

### Known issue
- The released arm64 image has not yet been runtime-proven with its release verifier. Treat it as unverified until exact-digest validation is published.

## [0.55.2] - 2026-08-30

### Added
- The Workledger Helm chart was prepared as a release asset; it first became downloadable with 0.55.6. Deploy on Kubernetes against your own PostgreSQL, with a values schema, per-value documentation, an optional migration hook, and restricted Pod Security defaults.

### Note
- The 0.55.0 and 0.55.1 tags had OCI image indexes but no GitHub Release or binary/chart assets. The 0.55.2 OCI image index also published, but its final GitHub Release and assets did not.

### Known issue
- The released arm64 image has not yet been runtime-proven with its release verifier. Treat it as unverified until exact-digest validation is published.

## [0.55.1] - 2026-08-30

### Added
- A Helm chart for deploying Workledger on Kubernetes against your own PostgreSQL, with a values schema, per-value documentation, an optional migration hook, and restricted Pod Security defaults.

### Note
- The 0.55.0 tag had an OCI image index but no GitHub Release or binary/chart assets. The 0.55.1 OCI image index also published, but its final GitHub Release and assets did not.

### Known issue
- The released arm64 image has not yet been runtime-proven with its release verifier. Treat it as unverified until exact-digest validation is published.

## [0.55.0] - 2026-08-29

### Added
- Self-hosted Kubernetes deployments can use a dependency-free Helm chart with immutable image selection, existing Secret references, fixed restricted Pod Security controls, external PostgreSQL, health and license-aware readiness checks, an optional migration preflight, and explicit retained-state cleanup.
- The public distribution now carries the maintained release history and the tested standard-library Python HTTP API quickstart, with a release-time drift check that fails before publication when those mechanical artifacts are stale.

## [0.54.2] - 2026-08-28

### Note
- This release supersedes 0.54.0 and 0.54.1, which were tagged but never published. Install 0.54.2 — it contains the same changes.

## [0.54.1] - 2026-08-28

### Note
- This release supersedes 0.54.0, which was tagged but never published. If you were waiting on 0.54.0, install 0.54.1 instead — it contains the same changes.

## [0.54.0] - 2026-08-28

### Added
- Releases can include an immutable multi-architecture container image designed for non-root, read-only operation under enforced Kubernetes restricted Pod Security. Operators can mirror the complete platform index and deploy its exact digest while keeping only the documented state and temporary paths writable.
- The authenticated HTTP API now exposes a machine-readable OpenAPI 3.1 contract and a dependency-free Python quickstart for safe create, get, claim, note, update, and close flows. The contract is checked against all 146 literal `/api/v1` registrations and validates the lifecycle responses used by integrations.

### Fixed
- The Python quickstart now protects both bearer tokens across redirects, inherited proxy settings, diagnostics, malformed responses, and unsafe plaintext origins while handling uncertain mutations without blind non-keyed retries. During the documented retry-retention window, restarting a completed example reuses the matching work order only to read its evidence; indefinite recovery uses the returned work-order ID.
- Webhook administration now checks administrator authority before exposing whether webhook storage is enabled.
- Container release verification now checks licensed readiness on both published architectures, proves restricted Pod Security enforcement, excludes nested operator credentials from the build context, and runs the exact-tag proof and public-release safety check before serialized immutable publication.

## [0.53.3] - 2026-08-26

### Fixed
- Webhook notifications that were already accepted are no longer lost when the server restarts. Previously a routine restart could drop deliveries that were mid-retry, so a subscriber would silently never receive them. Deliveries now complete their full retry schedule before shutdown finishes, and shutdown still returns within a bounded time rather than waiting indefinitely on an unreachable endpoint.

### Note
- This release supersedes 0.53.2, which was tagged but never published. If you were waiting on 0.53.2, install 0.53.3 instead — it contains the same fix.

## [0.53.2] - 2026-08-24

### Fixed
- Webhook notifications that were already accepted are no longer lost when the server restarts. Previously a routine restart could drop deliveries that were mid-retry, so a subscriber would silently never receive them. Deliveries now complete their full retry schedule before shutdown finishes, and shutdown still returns within a bounded time rather than waiting indefinitely on an unreachable endpoint.

## [0.53.1] - 2026-08-16

### Fixed
- Removing a project relationship now works when that relationship is actually in use. The safety check that confirms your work orders keep a valid project could fail on exactly the setups the correction was meant to fix, blocking the change. The check still refuses corrections that would leave work orders without a project.

## [0.53.0] - 2026-08-16

### Added
- Project identity can now be corrected, not only declared. If a project was set up with the wrong relationship to another — for example recorded as the same project when it is a separate customer-facing surface — you can now remove that relationship through the CLI instead of editing the database by hand. Removing one relationship leaves the others untouched.
- Corrections are refused when they would leave work orders without a repository, owner, or branch. The command tells you which work orders are affected rather than silently detaching them.

### Changed
- Identity changes are applied as a single transaction, so a failure part-way through no longer leaves a project half-updated.

## [0.52.0] - 2026-08-15

### Fixed
- Creating your first work order no longer looks like an error. A successful create previously led with an `[INVALID]` label, showed a cost estimate you did not ask for, and asked for a file list even when you were not working in a repository. It now reports success plainly.
- Upgrading is safe from older versions. Clients older than 0.51 could fail to read work orders, and — more seriously — could report a write as failed when it had actually been saved, so retrying created a duplicate. Older clients are now served a compatible response, and unknown fields from a newer server are ignored instead of breaking the read.
- Work orders read reliably over HTTP. Some records could fail verification on read through no fault of the data, and the same record could fail differently depending on which command you used. Records now verify consistently across every command.
- An invalid pricing override file now reports a clear error instead of crashing.

## [0.51.0] - 2026-08-12

### Changed
- When a work order cannot be read, the tools now tell you which one. An
  integrity mismatch previously reported only two long checksums, which said
  that something disagreed but not what — enough to know you had a problem,
  not enough to act on it. The mismatch now names the specific field that
  disagrees. Nothing about what is checked has changed; only what you are told
  when a check fails.
- One unreadable work order no longer blocks completion of unrelated work in
  the same project. A project-wide scan that meets a row it cannot read now
  reports that row by name, completes over the rest, and records on the
  completed work order exactly which rows were skipped — so a partial result
  can always be told apart from a full one afterwards. Genuine reasons to
  refuse completion still refuse.
- The health check reports unreadable work orders directly, so you find out
  before the condition blocks a release rather than at the moment you try to
  close something.

### Fixed
- The local pre-push check no longer lets a push through when it is
  interrupted. Stopping the check, or the check being stopped for you, now
  cancels the push instead of quietly allowing it. If the check runs out of
  time it still allows the push and now says so plainly, including the time
  limit it applied, because your continuous integration runs the same check
  again. The check is also bounded so it cannot occupy your machine
  indefinitely.
- A write that is refused no longer leaves the work order looking claimed. When
  a change was rejected after the system had briefly taken the work order on
  your behalf, that hold could survive the rejection — so the record showed
  someone working on it when nothing had happened. The hold is now released
  along with the change it belonged to. This matters because a work order held
  by an operation that never landed looks exactly like abandoned work, and
  sends whoever looks next in the wrong direction.
- A completed work order and its record of what was skipped are now written
  together, so the two can never disagree about the same completion.
- Alternate addresses for the same repository are verified before that
  repository is trusted, closing a case where a differently-configured address
  could satisfy a check it should not have.
- Provenance checks follow files that were renamed or moved, instead of
  reporting against a path that no longer exists.
- The health check and the completion process now agree on which states count
  as finished, so the same work order is not described differently depending on
  which one you ask.

### Compatibility
- No action required. Existing clients and stored records are unaffected.

## [0.50.1] - 2026-08-10

### Fixed
- Some work orders could not be read at all, and the same records blocked
  completion of unrelated work in the same project. A record could be stored
  perfectly and still fail its own integrity check, because the check depended
  on a detail of the machine that produced it rather than on the record alone.
  Anything holding such a record now reaches the same verdict, so those records
  read normally again and the work they were blocking can complete.
- No records were damaged and none were altered to fix this. The affected ones
  were intact the whole time; only the check disagreed with itself.

### Compatibility
- No action required, and no coordinated upgrade. Records that read correctly
  before are unaffected and produce an identical integrity value. Only the
  records that were already failing change, and they change to working.

## [0.50.0] - 2026-08-08

### Changed
- The grace period after a licence expires is now set deliberately rather than
  by accident. Paid keys already carry a short extension inside the key itself,
  which meant the real window was longer than either number suggested. A paid
  licence now has a seven-day total window from the end of your billing period
  before the service stops serving. Trial and free keys, which carry no such
  extension, keep the full seven days after their stated expiry date. Nothing
  about enforcement changes: the service still keeps running throughout the
  window and still tells you plainly that you are in it and when it ends. A key
  that was never valid gets no grace at any point, exactly as before.
- If your API key is scoped to a project that is also known by another name,
  you now see that project's work orders instead of an empty list. Projects can
  carry alternate names from renames or historical usage; a key scoped to one
  of those names previously returned nothing for work stored under the
  project's main name, which looked like missing data rather than a naming
  mismatch. The service resolves those names on its side, so a key can only
  ever see the projects it was already entitled to see.
- Complexity routing information returned to agent tooling now says where it
  came from — whether it was set explicitly on the work order, worked out from
  the work order's shape, or unavailable. A default value was previously
  indistinguishable from a genuine result, so tools could route work at the
  wrong size without any sign that the number was a placeholder. The
  classification an execution attempt ran under is also now recorded with that
  attempt, so a later reading reflects the routing decision as it was made.

### Compatibility
- No action required. The storage change is additive and applies itself on
  upgrade; existing records and older clients are unaffected.

## [0.49.0] - 2026-08-07

### Added
- An expired licence no longer cuts you off the moment it lapses. A licence
  that was valid and has just passed its expiry date now enters a bounded
  grace period during which the service keeps running normally, and the health
  endpoint says plainly that you are in that window and when it ends. That
  gives you time to install a new key without an interruption, and it makes the
  reason obvious instead of leaving you to guess at an outage. Enforcement is
  unchanged once the window closes, and a licence that was never valid — a
  corrupted, mistyped, or not-yet-active key — gets no grace at any point.
- You can now inspect and repair execution records from the command line,
  including across every project at once, without needing the API. Inspection
  reports counts and separates the two kinds of problem record, because they
  need different handling. Projects that cannot be read are named rather than
  quietly skipped, so a partial scan is never mistaken for a clean result.
  Repair is a separate, deliberate command that requires a reason, and it
  offers a preview mode that shows exactly what would change while writing
  nothing.

### Fixed
- One unreadable record no longer blocks unrelated work. Reviewing a change
  used to fail completely if it happened to reach a single record that could
  not be read, even when that record belonged to a different project and had
  nothing to do with the change. Such records are now reported by name and the
  rest of the review continues. A record that cannot be read is never treated
  as though it passed.
- Deployments no longer fail on a healthy release. A verification step compared
  the wrong thing and reported failure even when the deployment had succeeded
  and the service was running correctly — after the release had already gone
  out. Machines that are stopped are now skipped rather than misread, at least
  one running machine must still pass the check, and when the earlier setup
  step does fail it now says why instead of reporting a bare failure.
- Marking work as ready to land now explains what it needs. The refusal
  previously described where the system had looked rather than what you had to
  provide, which sent operators hunting in the wrong place. It now names the
  evidence that satisfies it, and accepts a commit you have already linked
  instead of asking you to supply the same details twice. The evidence
  requirement itself is unchanged.

## [0.48.0] - 2026-08-04

### Added
- Your deployment now tells you whether it can actually verify a licence. The
  health endpoint reports this directly, and a deploy stops rather than
  completing if the backend it just published cannot verify — including when a
  licence key was mistyped or truncated. Previously a deployment that could not
  verify looked identical to a healthy one from the outside.
- Deployments now confirm activation against the instance they just released,
  waiting for the rollout to finish before checking. A deploy can no longer
  report success by reaching a machine still running the previous licence.
- You can now list and repair execution records that were left in a
  contradictory state by an earlier defect — marked finished while still
  reporting as running. Listing them no longer fails, repair is explicit and
  audited, and records that completed correctly cannot be altered.

### Fixed
- An expired licence no longer takes the service down silently. It now reports
  the reason on its health endpoint instead of failing to start, and recovers on
  its own once a valid licence arrives — no restart needed. Refusing a licence
  also can no longer leave the service listening more openly than it would with
  a valid one.
- Work-execution records are now written completely or not at all. A record can
  no longer end up marked finished while still reporting as running, and the
  response you get back always matches what was stored.
- Bulk work-order updates now run through the same safety checks as single
  updates, so an update based on a stale read is refused rather than applied to
  a record that changed underneath it.
- Adding a note is now safe to retry. If the connection drops before you see a
  response, retrying returns the original note instead of creating a duplicate
  or losing the write.

## [0.47.1] - 2026-07-31

### Improved
- You can now see a work order's complexity level directly — not just the
  suggested model. The level shows up when you look up a work order, review its
  detail, check status, or plan, so it's clear at a glance how heavy a piece of
  work is before you assign it. When the level was inferred rather than set, that
  is shown honestly instead of being presented as a confirmed value.

### Fixed
- The local, offline-capable store is more robust when its license has lapsed and
  is later restored: it recovers cleanly, never leaves its data half-migrated if
  something is interrupted mid-recovery, and stays safe under concurrent shutdown.
  A restored license reconnects to exactly the file you were working on.

## [0.47.0] - 2026-07-28

### Added
- Automated work-order verification can now reopen a work order whose commit is
  no longer reachable, even when someone else holds it — through a single
  dedicated, separately-authorized path. Only a credential explicitly granted
  this permission can perform the reopen; an ordinary write or admin key cannot,
  and the permission survives key rotation. Every reopen records who did it, why,
  and the evidence behind it.

### Improved
- The automated completion pipeline is more reliable under failure: a reopen now
  either fully lands with its audit record in one step or fails cleanly and
  surfaces the error — it can no longer leave a work order half-changed if a
  network call is interrupted. The same safety rules apply identically across the
  command line, the HTTP API, and agent tools.

## [0.46.1] - 2026-07-24

### Fixed
- Closing or completing a work order now behaves identically whether you use the
  command line, the HTTP API, or an agent tool — the same safety checks, the same
  override rules, and the same audit record apply on every path. Overriding a
  blocked work order requires supplying the operator reason in the same action; a
  reason left over from an earlier edit can no longer stand in for it.
- When the shared backend is slow to respond, diff-time checks fall back to your
  validated local copy so you still see every finding, while genuine connection
  and authentication failures are still reported loudly instead of being masked.

## [0.46.0] - 2026-07-23

### Added
- Faster, more predictable reads during the working day. Listing clusters,
  looking up work orders by commit, discovering projects, and planning are now
  answered by the backend in one request instead of many round trips, so large
  workledgers stay responsive and results are never silently cut off at a page
  boundary. A scheduled health probe measures read and write latency during
  working hours and records the evidence, so "stable" is something you can see,
  not assume.

### Fixed
- Status and priority totals are now counted across your whole work-order set,
  not just the first page — so the numbers you see are the real totals.
- Reads no longer hang indefinitely on a slow backend; a stalled scan returns
  control instead of blocking other reads.
- When the backend is briefly unreachable, read-only commands can fall back to a
  local mirror for DNS/connection/timeout errors while still failing loudly on
  auth errors and never allowing a write against the mirror.
- Changing a work order's linked commit evidence is now atomic: the change and
  its audit record are saved together or not at all, and the commit that proves
  a work order's completion can no longer be removed. Looking up work orders by a
  short commit prefix returns a clear "too many matches, refine the prefix" error
  instead of an incomplete result.

## [0.45.3] - 2026-07-22

### Fixed
- A work order that is ready to land but still carries a hard block can now be
  closed with an operator override note, and clearing a hard block is recorded
  reliably — a work order whose blocks were legitimately cleared no longer gets
  stuck unable to reach done. The safeguards are unchanged: a real, unresolved
  block still blocks closure.

## [0.45.2] - 2026-07-22

### Added
- License enforcement is now consistent across every way you use Hiveram — the
  CLI, the MCP integration, the HTTP API, and the server all apply the same
  check in one place, so there are no gaps where a write could slip through
  unlicensed. When a license is missing, expired, or can't be verified, writes
  are refused with a clear, machine-readable reason and exit code — but reads
  and health checks keep working, so an expired license can never take your
  instance down.

### Fixed
- Wrapping the store with the license check no longer changes any unrelated
  backend behavior — status, history, batch updates, and search all behave
  exactly as before; only unlicensed writes are refused.
- The offline mirror now publishes its data and metadata together as one atomic
  switch, so an interrupted refresh can never leave you reading a new database
  paired with stale metadata.
- Read-only operations (including a dry-run link-commit) continue to work under
  an expired license, so you can still inspect your work orders while sorting
  out licensing.

The completion-integrity improvements (work orders reaching "done" on their own,
visibility into anything stuck) shipped in 0.45.1.

## [0.45.1] - 2026-07-21

### Added
- Finished work now reaches "done" on its own. When an agent completes a work
  order and the evidence is verified and landed, the work order is promoted
  automatically — on merge, on a schedule, and via a manual recovery run — so
  completed work no longer sits stranded in a holding state waiting for someone
  to run a command by hand. The automation only ever runs the authorized
  promoter; it never bypasses the checks that make "done" trustworthy.
- See what's stuck before it piles up. Status and stats now report how many work
  orders have been waiting in a holding state past a threshold, and how long the
  oldest has waited, so completion drift is visible early instead of
  accumulating silently.

### Fixed
- An out-of-date client can no longer overwrite server-computed fields.
  Readiness, blockers, and quality shown for a work order are held to the
  server's value when you're connected to a hosted backend, so a stale or
  version-skewed client cannot clobber them. Version and commit are now visible
  on the health endpoint so version skew is easy to spot.
- Automatic promotion is stricter about proof. A work order is only promoted
  when the verification result itself proves the commit is reachable and the
  identity is confirmed; a passing-but-incomplete result reopens the work order
  instead of closing it.
- Bulk status changes now honor the same rules as single updates. Updating many
  work orders at once against a local backend can no longer force an invalid
  status change that the normal, one-at-a-time path already rejects.

## [0.45.0] - 2026-07-20

### Added
- Find the next independent chunk of work in one command: `workledger clusters
  --in-flight <ids>` hides the group already being worked (and anything that
  overlaps or depends on it) and shows the next most important cluster that is
  safe to start in parallel.
- Close a work order on a green build without a manual override, even when the
  hosted backend can't reach your CI provider itself: a signed, identity-bound
  confirmation from your side is accepted and recorded with who confirmed it and
  the exact commit that landed. A backend that can verify on its own stays the
  authority, so nothing weakens the check — it just removes a needless override
  step when the backend has no line of sight to CI.

## [0.44.3] - 2026-07-20

### Fixed
- Faster search on the hosted backend: search and find-similar no longer make
  redundant follow-up requests for each result, so results come back with
  noticeably less latency and less load on the service.

## [0.44.2] - 2026-07-20

### Changed
- Work-order search is faster: a search that scans many candidates now completes
  in far fewer database round-trips, returning the same results with less load on
  your database.

### Fixed
- Steadier under load: the database connection pool is now sized for real
  concurrency (tunable with `WORKLEDGER_DB_MAX_CONNS`) and every query and request
  runs under a bounded timeout, so a busy backend no longer starves on a small
  fixed pool.
- No more cold-start failures: the first request after your database has been idle
  now waits for it to wake up instead of failing outright.
- More reliable over the network: a dropped connection on a read is retried
  automatically, and a backend that stays unreachable now reports a clear error
  and a non-zero exit code instead of silently returning nothing.
- Linking a commit to a work order you already hold no longer needs an override —
  your identity is resolved automatically, while a mismatched actor is still
  blocked with a clear message.
- Terminal sync rows that cannot be verified can now be cleared without a live
  backend connection, and the status output shows the exact recovery command.
- `workledger projects` now honors `--format json` and `--format tsv`, and
  rejects an unsupported format instead of quietly emitting plain text.

## [0.44.1] - 2026-07-18

### Changed
- Work orders are now validated more strictly at write time: an invalid work
  classification is rejected before it is stored, so bad data cannot enter the
  ledger through any interface (CLI, API, or offline sync).
- Work-order intent and history are preserved more durably across syncs,
  strengthening the long-term integrity and auditability of your records.
- Setting a work order's complexity now reliably persists the value you choose,
  and an explicit choice is kept instead of being overwritten.
- Status and closure errors now name the governing policy and the exact
  remediation, so a refused transition tells you how to proceed.

### Added
- You can now supply a note body from a file, making it easier to attach longer
  or pre-written notes to a work order.

### Fixed
- Recovering a blocked work order can clear its reason codes in a single atomic
  update, and a work order that needs rework is steered to an auditable held
  state instead of being marked complete.

## [0.44.0] - 2026-07-14

### Changed
- The work-order quality gate now reports a clear readiness state — `READY`,
  `READY_WITH_WARNINGS`, `NEEDS_UPSPEC`, or `INVALID` — instead of a single numeric
  score, so a spec with a serious gap can no longer average its way to green. Each
  issue is a typed finding that names what is wrong, where, and how to fix it.
- New advisory checks surface common gaps before a spec reaches a builder: vague or
  unverifiable acceptance wording, references to files or work orders the spec does
  not declare, and high-complexity work orders that lack decomposition. These are
  advisory-only in this release — they inform, they do not block.
- Parallel-planning output now highlights independent work-fronts you can run at the
  same time. It is advisory only and does not change what gets selected.

### Fixed
- Removing a single work-order relationship now works over the hosted API, matching
  local behavior.
- Work-order reads now consistently show claim state, cancellation reason, and
  relationships across the CLI, API, and tools — a work order that is claimed or
  cancelled no longer reads as unclaimed or reason-less depending on which surface
  you use.
- A batch work-order update over the tool interface no longer stalls for several
  minutes before responding.

## [0.43.2] - 2026-07-11

### Added
- A new `--no-outbox` flag skips the passive offline-queue status check for latency-sensitive and headless callers, so a slow or stale local queue no longer adds time to every command.

### Changed
- Work order changes over the command line, HTTP API, and MCP now go through one shared path, so claim, closure, and audit behavior is identical no matter which surface you use.

### Fixed
- Invalid requests — a missing project, a non-positive id, a missing claim actor, or bad relationship ids — now return a clear `400 Bad Request` instead of a `500` server error.
- Audit and closure notes that fail to save are now reported instead of being silently dropped, so a rejected note can no longer look like a clean success.

## [0.43.1] - 2026-07-09

### Fixed
- Listing work orders over the HTTP API with quality, complexity, or title filters now pages through large projects instead of stalling.

## [0.43.0] - 2026-07-09

### Added
- A new check can validate just the changed lines of a commit or diff across Go,
  Swift, TypeScript, Python, and shell — scoped to what actually changed, so it runs
  fast on large or mixed-language repositories and skips generated files
  automatically.
- `reaped` lists work orders that were auto-cancelled by TTL, with a stable age, so you can review and reopen them.

### Fixed
- TTL auto-cancel now measures from last meaningful activity, not creation time, and a reopened work order stays open instead of being swept again on the next tick.
- Reopening a work order out of a terminal state clears its old cancel reason, so it never carries a stale "why it was cancelled".
- Closure and transition errors now name the exact next command (inspect / retry / land) instead of a bare rejection.
- Outbox `status` and `list` honor `--format oneline|tsv` and keep their advisory banner on stderr, so read output stays parseable.

## [0.42.0] - 2026-07-08

### Added
- `next` and `context` now show parallel-dispatch lanes when two or more independent work orders are ready, so a safe parallel set is visible at a glance.
- `next-parallel` leads with the runnable clusters and summarizes the rest, with full detail behind `--verbose`; `--wos` explains pairwise write-path overlap for a set you supply.
- `guardrail worktree-clean`, with a sourced shell hook, detects and blocks a dirty branch switch in a marked shared checkout.

### Fixed
- `context` reports exact project, status, and priority totals while keeping output bounded.
- Outbox terminal-row pruning verifies the target write actually landed before dropping a row, so an unsynced change is never silently discarded.
- Creating a work order over MCP against the HTTP store now decodes correctly.

## [0.41.0] - 2026-07-07

### Added
- A new `status` command and `/status` API endpoint show velocity (closed in 7 and 30 days), remaining backlog by state, a runway estimate, and how long items have sat in holding states — so completion drift is visible instead of silent.
- `reconcile` finds and clears status-vs-git drift for work orders left in `ready_to_land` after a squash merge, so a merged item does not sit falsely open.
- `friction` records internal-tooling friction as tagged work orders and groups repeats by tool and error.
- `create` gains a strict contract mode that refuses work orders whose acceptance needs files missing from the write contract; the default stays advisory.
- `unlink-commit` removes or atomically replaces a stale linked commit with a required audit reason.

### Fixed
- `unlink-commit` refuses to strip the last linked commit from a done work order unless you pass an audited override, so a completion cannot be left with no evidence.
- Rocket-ready file matching accepts dot-prefixed directories and basename-only references when they unambiguously point at a contracted file.
- `target-plan` resolves an explicit work order by id even on large projects, and tells backend timeouts apart from empty results.

## [0.40.0] - 2026-07-04

### Fixed
- Over MCP, `add_relationship` now uses the `claim_actor` you pass. It was falling back to the connection's identity, so a note or edge could be recorded as `mcp` instead of the agent that made it; `claim_override` and its reason now reach the server too.
- An override with no reason is now rejected instead of being accepted with a filler reason. If you pass `claim_override` you must say why.
- Notes no longer have claim bookkeeping pasted into their text. The "who claimed this" record is kept as its own note, so the note you wrote is the note that's stored — over the command line, MCP, or the API.
- If a `create` or `link-commit` fails on a dropped connection or a 5xx, the command checks whether the write actually landed before it reports back. If it landed you get the existing item; if it didn't you get a clear "safe to retry" message instead of a guess. The landed check matches on the id or a create fingerprint, never on title alone.
- `target-plan --wo N` now finds a work order by its id even on large projects, where it previously reported "not found" past the default page size (while `detail N` found it).
- Readiness checks for "acceptance mentions tests/CHANGELOG/a file" now look at the work order's declared write paths when it has them, so a read-only or generated path doesn't get flagged as missing.

## [0.39.0] - 2026-07-03

### Added
- A blocked work order now says why it's blocked — waiting on a dependency, waiting for its commit to land, or manually held — in `get` and the compact list/search output.
- `workledger update --delete-section` removes a section explicitly. Deleting a section used to mean passing an empty `--section key=`, which was easy to trigger by accident (a shell-mangled value would wipe content). That empty form is now rejected; use the flag when you mean to delete.

### Changed
- Creating a work order with the same title as an existing active one is refused unless you pass `--force`. This catches accidental duplicates; when a duplicate is intentional, `--force` creates it and records why. Concurrent creates of the same title can't both slip through.

### Fixed
- Merging and updating work orders enforce ownership and removal rules in one atomic step, so a merge can't partially apply or bypass a protected work order under concurrency.
- Readiness checks no longer flag a work order for referencing a data or cross-project file it only reads — only files it's actually meant to edit.

## [0.38.0] - 2026-07-02

### Added
- Reads tell you how much you're seeing. `list` and `search` now report the total, how many were returned, and whether more exist — so a capped page (the MCP default of 50 was the common surprise) is distinguishable from a complete result. A short notice prints when results were truncated.
- The status check reports "waking" as well as up/down. A backend that is serving reads but whose health endpoint briefly stutters (cold start) is no longer reported as unavailable; a genuinely-down backend still is.
- `serve` refuses to run an unauthenticated API on a non-loopback address unless you pass `--insecure-no-auth` explicitly. Local (loopback) development is unaffected.

### Changed
- Reads fail loud on backend trouble. `list`/`search`/`get`/`projects`/`stats` now return an error and a non-zero exit when the backend is unreachable, instead of an empty result that looks like "nothing found". If you relied on falling back to a local mirror on read failure, opt in with `WORKLEDGER_ALLOW_READ_MIRROR_FALLBACK=1`.
- Changing a work order's status either applies or tells you why not (with the allowed transitions and a command to run) — it no longer quietly does nothing.
- Errors now include the command to fix them.

### Fixed
- Delete and merge honor a work order's removal policy at the storage layer, so a protected work order can't be deleted from any surface. Merge and bulk updates are all-or-nothing, and can't sneak a work order to "done" without its close checks.
- Over a hosted connection, an override and its reason (and close proof) reach the server instead of being dropped.
- Connection errors no longer echo the raw database connection string. Queued offline changes surface instead of sitting unseen, and replay on reconnect without dropping anything that failed.

## [0.37.0] - 2026-06-30

### Added
- `workledger close` for work orders that were squash-merged. It records the landed commit on the default branch as the close proof, refuses to let the person who did the work close it themselves, and keeps the original pre-squash branch SHA. If it can't determine who executed the work, it stops rather than closing — pass `--allow-unverified-executor` to override with an audit note.
- `workledger reconcile` compares each work order's status against git. It reports the ones where the code already landed but the status was never advanced, the ones marked ready with no commit behind them, and stalled claims. It can close the unambiguous landed ones for you, through the same close-proof check as a normal close.

### Fixed
- A dependency that was auto-expired by the time-to-live sweep no longer counts as a completed prerequisite. Before this, a work order could start as though its groundwork was done when that work had only been abandoned. Cancellations now carry why they happened (intentional, superseded, or swept), and a dependency only counts as met when it was finished or deliberately superseded.
- `done` and `cancelled` now require a recorded reason. No more terminal work orders with no explanation of how they got there.
- Readiness rejects a work order whose acceptance criteria are empty or just a restatement of the problem. An under-specified work order no longer reads as ready to dispatch.

## [0.36.0] - 2026-06-28

### Added
- Much better search recall on large projects. Search now down-weights the common words that appear in almost every work order, so the distinctive terms that actually identify what you're looking for carry the result. On a realistic self-retrieval benchmark this roughly doubled the rank quality of the correct match. Search stays fully deterministic — no model call, no per-query network request.

### Operator action
- This is a server-side improvement, and it takes effect only after a one-time backfill. After updating, run `workledger reembed` once (whole corpus, no project filter) to rebuild the search index with the new weighting. Until you do, search keeps working exactly as before — no regression, but you won't see the recall gain. You can turn the semantic layer off entirely with `WORKLEDGER_EMBEDDINGS_DISABLED=1`.

## [0.35.0] - 2026-06-27

### Added
- Safe in-session MCP upgrades. A new supervised mode keeps your editor or agent connected to a stable process while the work order server behind it is refreshed, so you can pick up a newer install without restarting your whole session. It only refreshes when the installed version is genuinely newer and the available tools are unchanged; if the tool set changed, it tells the client to reconnect instead of swapping silently. An in-flight request always finishes first, and if a refresh fails the existing connection keeps working.

### Operator action
- Optional and off by default. Start it with `workledger mcp-shim`; enable automatic refresh with `--allow-worker-restart` once you want hands-off upgrades. Existing `workledger serve --mcp` usage is unchanged.

## [0.34.2] - 2026-06-26

### Added
- Smarter search: search now blends keyword matching with meaning-based recall, so a work order that is the right match but uses different words is more likely to surface — reducing "no results for something that clearly exists." Each result shows how it was matched. Meaning-based recall is computed locally at write time (no external service is called per search) and can be turned off to fall back to keyword-only. A new `reembed` step backfills existing work orders, including for teams connected over the network. Existing keyword searches are unaffected.

## [0.34.1] - 2026-06-25

### Fixed
- Work-order creation now triggers its "created" event no matter how you create the item — command line, editor integration, or API — instead of only over the API. Local command-line creates deliver the event before the command returns.
- Safe retries: if a create is interrupted (timeout, dropped connection) and you retry it, you get the same work order back instead of an accidental duplicate — either by passing a stable retry key or automatically when the same item is created again within a short window.
- A completed item awaiting a single batch landing can no longer get stuck un-closable when its change was squash-merged; it can be closed with an audited override while normal completions keep their full verification.

### Changed
- Listing, creating, and the same operations across all interfaces now share one implementation, so they behave identically and return the same shapes — fewer surprises when switching between the command line, editor, and API.

### Added
- New create options: a stable retry key for safe send-and-forget creates, and a canonical complexity-tier flag. Listing uses a consistent default page size.

## [0.34.0] - 2026-06-22

### Added
- Lighter-weight output for scripts and agents: read commands can now return plain one-line or tab-separated rows (`--format oneline|tsv`, with an optional `--no-header`) instead of JSON, so tooling no longer has to parse JSON for simple lists. JSON remains the default and is unchanged.
- Attention cues on work clusters: the cluster view now flags clusters that look worth a second look (for example, very broad scope or mixed risk) under a REVIEW group. These are advisory only — they never change priorities, links, or what is allowed to run.
- Record where a work item was discussed: you can attach a short pointer and summary linking an item back to the conversation that produced or refined it.
- More forgiving search: multi-word searches no longer need quotes; a helpful hint is shown if it looks like you meant to filter by project.

### Fixed
- More reliable emergency recovery for the completion-evidence safeguard: if the safeguard is switched off or its settings cannot be read, completions are allowed through with an audit note rather than being blocked — the safeguard can never lock you out of closing work.
- More honest completion checks on hosted setups: completion proof supplied by the client is trusted when valid, and its source is recorded clearly instead of being reported as a configuration problem; completions with no proof still fail safely.
- Fixed a data-integrity issue where bulk status updates on the hosted database could mis-store some work-item fields.

## [0.33.1] - 2026-06-21

### Fixed
- Reliability: work orders that had been automatically claimed could become un-updatable in some cases; they can now be updated and closed normally.
- More trustworthy automatic completion: a work order is only marked done when its completion is genuinely verified, never on incomplete evidence.
- Audit clarity: memory and context writes now record who made the change separately from which machine it came from.

## [0.33.0] - 2026-06-20

### Added
- See which work to do next, by cluster: a new command ranks ready-to-start work clusters in priority order and shows, for each, its members, priority, risk class, and whether it is ready or blocked (and by what) — so you can pick the next shippable unit at a glance instead of hunting through individual items.
- Mark each work item's risk class (high / medium / low) so high-stakes changes are visible and treated differently from routine ones.
- Land a whole cluster at once: when a related set of work is complete and verified locally, land it together with a single step — closing the cluster as one unit with shared proof, instead of one item at a time.

### Changed
- More reliable verification: the test suite no longer depends on machine-specific state, so results are consistent across environments.

## [0.32.0] - 2026-06-19

### Added
- Reserve a work-order number before you create it: `reserve-id` returns the next free number and holds it briefly so two people (or agents) working at once never land on the same id, and `get-next-id` reads it without holding. This keeps branch names, commits, and the work order itself pointing at the same number.
- Wire dependencies as you create work: `create --depends-on` records a new work order's prerequisites in one step, instead of creating it and linking afterwards.
- A pre-dispatch readiness check confirms a work order is fully specified, its repository is in a clean (green) state, and a suitable runner is available before any work is handed off — so a dispatch that would fail is stopped up front instead of partway through.

### Changed
- Closing a work order now requires real evidence: a landed commit plus a passing build signal. Closing without that evidence requires an explicit, recorded acknowledgement, and an attempt to close without proof gets a clear, recoverable message rather than silently completing. Overriding the check requires a recorded reason.
- Under parallel branches, each work order remembers the exact code revision it was claimed against, so work is always verified against the right checkout.

### Fixed
- Work orders that merely describe credentials or security topics in plain prose are no longer mistaken for leaked secrets; only real secret values are blocked, and the message points to how to redact or reference them. Genuine secret detection is unchanged.

### Reliability
- Continuous-integration builds on our self-hosted runners are now stable; a cache conflict that intermittently produced false build failures has been resolved.

## [0.31.0] - 2026-06-15

### Added
- A new verify-pending command lets an operator confirm work orders awaiting verification: it promotes those whose implementing commit has landed on the canonical branch and reopens those that have not, each with a clear note. Runs once by default, with continuous and preview modes.

### Changed
- Work-order readiness now advises when a spec asks a worker to act for-each item of a category without listing the category's members, so the spec can be pinned before it is handed off. This is advisory and does not block creation.

## [0.30.0] - 2026-06-11

### Added
- A new `doctor` command reports which backends the tool can reach (hosted API, database, or local file) and, when one is unreachable, names the setting to check — without ever printing a credential. Useful for diagnosing setup from an automation environment.

### Changed
- The command-line tool now authenticates from its own configuration in a fresh shell, so automated agents no longer need a hand-sourced environment to read and write work orders.
- Routine writes (notes, updates, relationships) no longer require a manual override flag; the tool resolves who is making the change from its configuration, while still protecting work actively claimed by someone else.
- Choosing the local database or a specific backend explicitly is now honored exactly, instead of quietly falling back to a configured remote; degraded local reads are clearly marked.
- Common command mistakes now produce an actionable error that shows the correct usage and valid values rather than a bare usage dump.

## [0.29.1] - 2026-06-09

### Fixed
- Work orders with `removal-policy: prohibited` now reach rocket-ready even when
  their planning prose contains removal verbs naming functionality objects (flags,
  endpoints, commands). The signal is surfaced as an advisory note rather than a
  hard blocker, so additive work no longer requires prose rewrites or no-op
  workarounds to pass readiness checks.

## [0.26.1] - 2026-06-01

### Added
- `link-commit` links a commit directly to a work order, so closing work no longer depends on commit-message conventions — useful for audit-closing already-shipped work with proper evidence.
- `find-similar` surfaces related work orders before you create a new one, reducing duplicates.
- Two-stage closure: work orders can move through a pending-verification state before done, with the queue and stats accounting for it.

### Fixed
- Direct commit links are preserved end-to-end over the hosted API, including ownership checks and author identity.
- Closure checks no longer mistake internal backend identifiers for commit references.
- Similarity search runs reliably against the hosted API.
- Destructive operations over the API require explicit confirmation.
- Bulk and empty results return consistent, predictable output.

## [0.25.13] - 2026-05-28

### Added
- `search --summary` returns a compact one-line-per-result view with complexity and readiness badges, matching `list --summary`.

### Fixed
- Saving shared memory and context no longer requires anchoring to a work order. Memory writes are audited automatically (who, which machine, when) and sync to the shared store directly. Other canonical writes are unchanged.

## [0.25.12] - 2026-05-28

### Added
- The CLI and MCP server now work fully against the hosted HTTP API backend. Batch updates, similar-WO search, blocked-WO and dependency queries, and the execution-object surface all work over HTTP — no direct database connection required.

### Fixed
- Operator memory and context saves can be authorized with an audited override when no specific work order applies, instead of being blocked.
- Work order updates preserve claim ownership and closure evidence when applied over HTTP or through the agent tools.

## [0.25.11] - 2026-05-27

### Fixed
- Status line no longer shows permanent `wl:!` when an unrelated backend probe fails. Readiness computed from resolved backend only.
- Rate limit raised to 300 requests per minute; admin keys are exempt.

## [0.25.10] - 2026-05-27

### Fixed
- Proxy from config.yaml now applies to all outbound connections including healthcheck and status probes.

## [0.25.9] - 2026-05-27

### Fixed
- Config file now reads API keys from `export VAR=value` format, not just bare keys. Existing `api-key.env` files work without changes.

## [0.25.8] - 2026-05-27

### Added
- **Config file support.** `~/.workledger/config.yaml` is now the single place to configure your backend, API key, and proxy. No more setting environment variables in every terminal session.
- **SOCKS5 and HTTP proxy.** Set `connection.proxy` in config.yaml to route all API traffic through a proxy. Instant fix for VPN environments where direct connections are unreliable.
- **Capture promotion.** `workledger artifact capture-promote` stores sanitized smoke-test captures as durable evidence with provenance links to work orders.

### Fixed
- Private key blocks are now redacted from capture evidence before storage.
- Closure proof enforcement requires branch evidence before marking work complete.

### Proxy quick start

```yaml
# ~/.workledger/config.yaml
connection:
  backend: http
  url: https://workledger.fly.dev
  api_key_file: ~/.workledger/api-key.env
  proxy: socks5://127.0.0.1:1080
```

See [docs/postgres-support.md](docs/postgres-support.md) for the full proxy guide.

## [0.25.7] - 2026-05-22

### Fixed
- Offline outbox recovery handles retryable failures, preserves receipt evidence, and counts failed bundle entries correctly.
- Project identity preservation prevents stale local mirrors from blanking shared repo guardrails.
- Completed-work safety checks tie closure evidence to the write that records completion.

## [0.25.6] - 2026-05-19

### Fixed
- Default convergence corpus bound lowered for responsive shared-backend queries.

## [0.25.5] - 2026-05-19

### Fixed
- HTTP-backed CLI respects server `Retry-After` for rate limiting.
