# Incidents by cause

What has been seen, per cause, in the recoveries of warden's `recover` workflow, and what resolved it. Read the
section for your incident's cause code: Observer's request names it under "why it is held", and adds a line
"seen before" with how often that cause ended which way, in that workflow and on that run.

Basis: 244 recoveries on one installation, from 2026-10 to 2026-12-06. The counts below come from that installation
only; read them as what was seen there, not as rates for yours. The guide is changed by a person, not by a recovery
run. When you learn something this guide lacks, say so in your outcome.

## Everywhere

- **Already resumed?** First read the history after the incident. A `run.resume`, `run.recover` or new attempt by
  someone else (a person, another agent, another recovery) means you do nothing to the run (13 of 244).
- **The latest attempt.** Recover against the latest ended attempt. An older one is refused as stale.
- **Repeats on the same run.** Every incident that came back after a recovery was on the same target run.
  - When "seen before … on this run" is not zero, your `--reason` must change what the next attempt does: name
    the step it skipped, say what is already done and must not be redone, and say what not to wait on.
  - A plain "continue" was what failed before.
- **What the log shows decides.** The attempt log (`agdev core exec status` names it) shows the last tool calls and the
  final text, and the run branch shows commits.
  - History alone records only what was recorded. Six recoveries judged "nothing was done" from history, and their
    next recoveries found commits and two pushes to main.
- **Copies on another worker** cannot be read from here.
  - Say so. Put "check your partial outputs first" in `--reason`.
  - A checkpoint there cannot be published from here (`checkpoint-worker`).
- **`agdev core run integrate` while the attempt is open** (even `--dry-run`) is refused. Integration is the continued
  run's job once it records its node.

## `left-running`: the session ended while a node was recorded running

**Means.** The agent ended its session (exit 0, `end_turn` in all 46 cases read); nothing crashed. Typically:
- it waits on a person's review (`present`, `agent_review`, `confirm` running after `review.prepare`), about 11 of 46;
- it did the work inside a talk-type node and never completed it, about 9;
- an earlier node was never completed while later ones are done, about 9;
- it waited on a background task (render, test, `sleep`), which died with the session, about 8;
- it took up a child's event and ended without settling it, about 8.

**Check.**
1. Already resumed? Then do nothing.
2. Is the running node only waiting for a person, and did the last attempt record nothing new? Then another recovery
   reproduces the hold: leave it held, saying what the person decides. If bookkeeping remains (complete
   `present`, relay a review), recover.
3. Did background work die? Is it local and idempotent, or is an orphan still running or finished? Tell the agent
   to use the output, to run it in the foreground, and not to delete it.
4. Was an external effect (push, post, deploy) already done? Then say "do not repeat" in `--reason`.
5. For a delegation: did the child complete, and is its event untaken? Tell the agent to take it up and not to
   re-dispatch.

**Resolved by.** `agdev core run recover`, with a `--reason` naming the node to complete and what is already done: 41 of 46.

**Not enough when.** The agent ends again while waiting (background job, review, child). Example: a `sleep 420` in the background, killed twice.

The second recovery succeeded only when its reason said what not to wait on, or left the run to a person.

## `left-ready`: a clean exit left a node ready that was never started

**Continued by rule first, where configured.** On the installation this guide comes from, a person agreed that
Observer continues a first-time `left-ready` interruption itself, with no recovery run, when every ready node is an
agent's (`study`, `do` or `delegate` node types) and nothing about the run involves a person; the rule is a setting in
Observer's configuration that can be deleted. Where your installation has no such setting, every incident of this
cause reaches you. Where it has, an incident that reaches you is one the rule left: a repeat on the run, a person's
node (`talk`, `workflow__talk`, `review`) is ready, the run was resumed or placed by someone, or the rule is off. The
incident's events say which (`rule-not-applied`). Judge it as below.

**Means.** The agent completed one node and ended before the next (exit 0 in all 42 cases read). Typically:
- a free-form workflow's `talk` done, the next node left ready, about 15 of 42;
- the next node of a longer graph (`present`, `verify`, `judge`, `boast`, `_report.*`), about 15;
- a node that follows a finished delegation, 6;
- a human node ready (`human_review`, `human-check`), which the agent correctly does not run, 4;
- a question asked and answered after the agent ended, 2.

**Check.**
1. Already resumed? Then do nothing.
2. Is the only ready node a person's node, and did the last attempt do nothing? Then do not recover.
3. Does the run's request actually ask for the ready node? A trial that asked only for its delivery loops on a
   recovery.
4. Read the attempt's last message for why it stopped, and answer that in `--reason` ("start workflow__talk",
   "delegate or skip boast", "do not repost #619").

**Resolved by.** `agdev core run recover`: 38 of 42. No left-ready recovery needed a repair, a kill, a publication or a
hand-off.

**Not enough when.** The next attempt has nothing it can or will do: the ready node belongs to a person, or the
request does not ask for it. Examples: a 35 s re-attempt that did nothing; a run that stopped again right after starting its `confirm` node.

## `nothing-recorded`: the attempt ended with no node started

**Means.** The history holds only the attempt's begin, session and end. It does **not** mean nothing was done:
- in about 60 %, the agent did the request and answered in chat without `agdev core run start/complete`;
  - in about a third of those, something external was already done: a conversation or discussion reply posted, a
    push straight to main, a request filed to another project;
- in about 20–25 %, the session was truly empty, often for a tiny or "no work needed" request;
- a few waited on background tasks.

**Check.**
1. The attempt log's tool calls and final text: `git commit`/`push`, `agdev core conversation reply`,
   `agdev core discussion`, writes to the run folder, and whether `agdev core run start` was ever called.
2. The run branch: `git log`, and `git branch -r --contains <sha>` for main.
3. For a conversation or discussion: `agdev core conversation show` / `agdev core discussion show` say whether the request was
   answered and by which post.
4. Earlier recoveries of the same run: this may be its second or third unrecorded end.

**Resolved by.** `agdev core run recover` whose `--reason` names the existing result (commit, file, post #) and says:
verify it, do not redo or repost, start `<node>`, record the result, complete it. One recovery was enough in 59
of 91.

**Not enough when.**
- **The request is tiny or answerable in chat** (add a placeholder node, report the hostname, acknowledge). The
  agent treats its chat answer as the job and ends unrecorded again, whatever the reason says. A held batch
  of such runs ended this way a third time. On a second recovery of such a run, say in `--reason` and
  your outcome what the person should do if it fails again.
- **A reason with no instruction** ("continue from talk") after assuming an empty session: most of the cases
  interrupted again (a dozen cases).
- **The only work was an external post.** A rerun may post twice. Hand it to the person with `agdev core run handoff …
  --needs "mark talk complete or cancel; the result is #M"` (two cases).
  - Conversation posts are deduplicated ("Already posted"); discussion posts are not.

## `process`: the attempt's process ended without a clean exit

**Means.**
- Usually (9 of 15) the executor could not start the agent: the Claude login on a worker had expired ("Not logged
  in"), or a backend rejected its input (a backend rejected a character of the input).
  - The signature is an end within milliseconds to about 5 s, with 1 synthetic turn, 0 tokens and 0 tool calls.
- Otherwise: the 4 h time limit (exit 143), the executor's EINVAL crash in signal handling, or a deliberate kill
  in a test.

**Check.**
1. Log length and content: the start-failure signature means nothing ran, no external effect is possible, and
   the failure will recur.
2. The same error on the previous attempt, or on other attempts of the same worker or backend, means it is the
   executor, not the run.
3. For a mid-work end: the last tool calls, and whether the work script is idempotent (skips finished jobs).

**Resolved by.**
- A start failure: a hand-off to a person, every time. All 5 that were recovered failed the same way.
- A time limit, the EINVAL crash or a test kill: `agdev core run recover` (5 restored). For a time limit, say in `--reason`
  that the same limit applies again and that partial outputs come first.

**Not enough when.** Any recovery of a start failure: three pairs of recoveries failed the same way twice.

## `missed-event`, `missed-correction`, `missed-review`, `lost`

**Means.** The agent exited cleanly with its bookkeeping undone. Its work is usually not lost:
- a correction's fix committed but `agdev core run correction cN` never recorded;
- a child's completed event not taken up;
- requested changes neither addressed nor taken up `--no-change`.

`lost` is a process gone with no exit code (during renders); background work is dead with it.

**Check.**
1. What was recorded last, and which events are still untaken (`agdev core run show --history`).
2. Whether the copy already holds the commit that does the work.
3. What the attempt left behind: temporary servers, ports, presentations kept for review.

**Resolved by.** `agdev core run recover`, with a reason naming exactly the missing step ("record c2 as done, do not
redo the work", "take up d1 event 2", "rerun the unfinished renders"): 8 of 8.

**Not enough when.** None failed. The same run repeats the pattern (a correction c1, then c2).

## Unowned continuation (family `continuation`)

**Means.** Nothing will continue the run: no attempt, no job, no hold.
- Usually work is ready and nothing picked it up: a child finished after the parent exited, a review event was not
  relayed, or `cleanup` is ready.
- A run waiting on a person's answer is not unowned .

**Check.**
1. 20 s after recording a recovery, does `agdev core exec status` or `agdev core coordinate view` show a job? If not, the recovery
   did nothing and the next one will not either.
2. Is the run's executor one that no worker serves (a trial executor, backend unknown)?
3. Open questions and who answers them.

**Resolved by.** `agdev core run recover` (`--attempt none` for a run that never started), when work is ready and an
executor serves it: 3 of 3.

**Not enough when.** The executor never claims. Seven identical recoveries of one trial run were accepted, and none queued a job. Recover at most once, check that a job appears, and
otherwise hand off.

## Failed publication or integration

**Means.** A checkpoint's commit, or an integration, failed. The run itself is almost always completed. Causes
seen:
- a stale `index.lock`;
- a run folder that is a symlink ("beyond a symbolic link");
- an include list naming a deleted file;
- a worker with no git identity ("Author identity unknown");
- a concurrent `git worktree add`.

**Check.**
1. Is the run completed? Then do not `agdev core run recover` it; only the publication matters.
2. The checkpoint's error (`agdev core exec status`), and whether a retry fails the same way.
3. Is the lock still there, and is a git process running on the copy?
4. Which worker owns the copy.
5. `git status` and the staged index; whether the run folder is a symlink.
6. For an integration: `agdev core run integrate --status` and `--dry-run`.

**Resolved by.**
- `agdev core exec publish <checkpoint>` after the lock is gone;
- `git reset -q` (index only), then publish;
- `agdev core run integrate` again.

**Not enough when.**
- The copy is on another worker.
- The cause is the worker's setup (for example a missing git identity, which affects every run placed there; it is
  a person's to fix, so hand it off).

## Delivery incidents (family `delivery`)

A parent run recorded an answer, instruction or correction for its delegated child, and WFE's delivery of that one
item stopped somewhere. Observer keys the incident to the transfer (`<delegation uid>|<child uid>|<receipt>`), not
to the run. The parent may look healthy because another delegation is progressing. These incidents hold no attempt:
never `agdev core run recover` or `agdev core run handoff` for them.

**Check.** The request names both runs, the item, its receipt and the blocking cause, and gives the inspection
command. Run it first and read only what it says:
`agdev core delegate inspect <parent run> <d> --item <item> --workspace <ws>`. It prints both sequence numbers, the
bound child, the item's journal facts, whether the child holds the receipt, what the parent was told, the child's
take-up, any independent settlement, and **the one repair the evidence allows**.

**Resolved by** `agdev core delegate repair <parent run> <d> --workspace <ws> --item <item> --incident <id> --reason
"<what you checked>" --child <child uid> --receipt <receipt> --parent-seq <n> --child-seq <n>`, with the numbers
exactly as `inspect` printed them. It runs as your own attempt (`WFE_ATTEMPT`); WFE checks that this run was assigned
this incident.

| `inspect` says | The repair does |
| --- | --- |
| the child holds the receipt, the journal does not (`journal absent`/`failed`, child `applied`) | `journal-from-child`: rebuilds the journal row, then tells the parent if it was not told |
| settled (`applied`/`refused`) and the parent not told (`relay pending`, or parent told: nothing) | `relay`: tells the parent under the existing receipt |
| the head of the queue, never applied, its cause gone (the child is readable again) | `retry`: the same payload under the same receipt; the child validates it again |
| applied, the child has not taken it up, and nothing is queued, running or holding the child | `continue-child`: asks the scheduler to continue the child |
| refused with a correction owed, the parent has not read it and nothing wakes it | `continue-parent`: asks the scheduler to continue the parent |
| anything else: settled elsewhere, waiting behind another item, a hold, the child unreadable or another run, a changed binding | nothing is written; the output says what remains |

- **After one repair, stop.** Complete `investigate` with the repair receipt and its outcome. Observer verifies from
  a later observation whether the child took the item up. Do not repeat the repair to make sure. A repeat with the
  same incident returns the recorded outcome.
- **`stale` or `binding-changed`**: the records moved while you looked. Inspect once more. If the item is now
  resolved or settled, do nothing and say so.
- **Never**: answer for the parent or the person, write a corrected answer yourself, run `agdev core delegate sync
  --retry` (it retries every delegation), edit a database, resume or lift a hold, publish, or start another child.
  A competing decision stays as it is. An effect you cannot tell happened or not goes in your outcome as a question
  for a person.

**Worked example: a malformed answer.** A parent run's first answer to a delegated child's scope question was
malformed, and a corrected second answer followed. WFE settles the first as `refused` (`scope-answer-invalid`,
correction owed), tells the parent and delivers the second. These are the variants that can still reach you:

- **The Catalog answer arrived first.** The person chose on the Catalog page before WFE delivered the second answer.
  `inspect` shows `settlement answered-elsewhere` and allows no repair. Do nothing to the child. Say "settled on the
  Catalog page; the second answer not delivered and not needed". Observer records the independent settlement and credits
  no repair.
- **A refusal awaiting correction.** `inspect` shows the first answer `refused (scope-answer-invalid, correction owed)`,
  parent told. The correction is the parent's agent's job. If the parent has read the refusal, nothing is repaired:
  say that the parent owes the corrected answer. If it has not read it and nothing wakes it, the allowed repair is
  `continue-parent`. When the same refusal comes back for the same question, Observer tells the owners instead.
- **An applied answer whose wake is missing.** `inspect` shows the second answer `applied`, take-up `pending`, and no job
  or attempt for the child. The repair is `continue-child`. If the child's own run already has an `unowned` incident,
  Observer links to it and does not assign this one.

### A scope decision refused

A publish run's scope question is bound to one proposal, and only a structured decision settles it. A refused
decision is never a transport problem: no repair resends the same choice. Observer's finding names `next` (its actor
and action); `inspect` names the code. What the evidence means and who acts:

| Evidence | Responsible action |
| --- | --- |
| `scope-answer-required` or `scope-answer-invalid` on an open question | A permanent refusal with a correction owed: the parent's agent submits a structured choice (relaying the person's with `--scope-from`). Observer follows the corrected item and marks the earlier one `superseded`. The same refusal twice goes to the owners once (`repeated-refusal`). Repair only a missing wake (`continue-parent`). |
| `stale-proposal`, `scope-question-retired` (the publisher asked again), `scope-authority-insufficient` | The parent refreshes the binding (`delegate show`), the publisher reassesses, or the person is linked (`run ask --relays`), as `next` says. An open person wait is respected. Never retry the same choice as a repair. |
| `scope-evidence-unavailable`, `scope-binding-legacy`, `scope-proposal-invalid` | A temporary lookup failure retries on the bounded path by itself. A missing or unprovable source artifact is the publisher's (it asks again bound). Nothing is repaired or staged while it cannot be verified. |
| `scope-answered`, or settlement `answered-elsewhere` | Another decision won (the Catalog page, the person). Observer verifies `settled-independently`; no repair credit. Do nothing to the child. |
| A valid decision whose journal row, relay or wake is missing | Inspect the item and make only the guarded repair `inspect` allows (`journal-from-child`, `relay`, `continue-child`, `continue-parent`). |

You never choose, widen an authority, rewrite a decision or publish. The decision's record is readable with
`agdev core catalog publication decision <publisher run>#<q>` (who decided, on what authority, what was approved).

## Cleanup incidents (family `cleanup`)

A managed process (`agdev core process`, a handle `mp-…` on one worker) needed stopping or cleaning up and its worker
did not finish it: a stop that is due (the attempt ended, its deadline passed, a stop was asked) and still not done
after the worker's own window, or an instance that ended with cleanup `failed` or `uncertain`. The worker owns normal
cleanup; you retry it once, through the worker. Observer keys the incident to the worker, the handle and the
instance's immutable launch (`ln-…`). These incidents hold no attempt: never `agdev core run recover` or `agdev core
run handoff` for them, and never touch the owner run.

**Check.** Run the inspection the request gives, first: `agdev core process inspect <worker> <mp-id>`. It prints the
launch and the revision, the owner run, the lifetime, the stop that is due, the ownership the last scan found
(supervisor, workload, survivors), the work outcome and both cleanups (as recorded and now), any repair receipt, the
evidence of the worker's last inspection, and **the one repair allowed now, or what blocks it**.

**Resolved by** `agdev core process repair <worker> <mp-id> --launch <ln-…> --expect-revision <n> --incident <id>
--reason "<what you checked>"`, with the launch and revision exactly as `inspect` printed them. It runs as your own
attempt (`WFE_ATTEMPT`); WFE checks that this run was assigned this incident on that owner run. It waits up to a
minute for the worker and prints the receipt (`cleanup:<incident>:<worker>/<mp-id>#<launch>`) and what the worker
reported.

| `inspect` says | The repair does (on the owning worker) |
| --- | --- |
| `stop-due`: still running although a stop is due, past the worker's window | the ordinary stop of that instance (SIGTERM, grace, SIGKILL, verified) |
| `clean-survivors`: ended, cleanup failed, N owned processes remain | ends exactly those, each revalidated by identity; verifies none remains |
| `record-disappearance`: ended, cleanup failed, no owned process remains | records that, without a signal |
| `none`, or any blocker | nothing; the output says why |

Blockers you respect, without a request: a live attempt process or a durable job with no stop due (its lifetime: a
render between attempts, a job of a held run), a reservation, evidence that is not `ok` (a stale or unavailable host,
a failed or old scan, a worker that cannot report), survivors that could not be listed (ownership unproven), an
unreadable record, a repair already claimed or requested.

- **Request once, then stop.** Complete `investigate` with the receipt and what the worker reported (or why nothing
  fits). Observer credits the repair only from a later inspection of the same launch. Do not request again to make
  sure: the same request returns the same receipt.
- **`revision`, `launch` or `expired`**: the instance moved, the handle names another instance, or the request was not
  carried out in time. Inspect once more. If the instance is now settled, do nothing and say so. A new launch is not
  yours.
- **A repair that ran but did not verify** (`signalled → failed`, `uncertain`): say so. Observer tells the owners once;
  no automatic retry.
- **A competing ordinary stop** (the owner's agent stopped it meanwhile): the revision moved or the instance ended;
  inspect again. Its own stop settles it, and Observer credits nothing.
- **Never**: a PID, `kill`, a signal, a shell on the worker, `process stop` of an instance you were not assigned, a
  hold lifted, a job restarted, a result changed, or the work started again. A protected durable job and a service
  stay as they are.

Examples:

- **Ended, failed cleanup, one survivor** (an engine a launcher registered survived SIGKILL): `inspect` says
  `clean-survivors (1)`. Request it once; the worker reports `signalled → verified`. Report the receipt.
- **A protected durable job**: a render of a held run between attempts. `inspect` says `none: running (durable) with
  no stop due`. Do nothing; say its lifetime is respected.
- **Unproven ownership**: `survivors unknown` (the worker could not list its processes) or evidence `stale`. Do
  nothing; say what blocks it. Observer keeps the incident open and tells the owners if it persists.

### Native review windows (scope `presentation`)

A desktop app a person reviews runs as a managed process of scope `presentation` on the display PC (`inspect` shows
`[presentation <run> <p>]`, the owner run and its creation identity). WFE owns its lifetime: the person's Start review
opened it, the person may close it, and WFE's stop (the review's cleanup, `present stop`, expiry, cancellation) is the
only stop obligation.

- **An open review window with no stop due is protected**: `inspect` says `none — … an open review window with no stop
  due; its lifetime is respected (protected)`, and a repair is refused `protected`. Do nothing; say so.
- **A missed close**: once WFE's stop is due, a window still running past the worker's window is `stop-due`, and an
  ended one whose cleanup failed (an engine child survived) is `clean-survivors`. The one repair applies as for any
  instance; its owner run is the presentation's run, even when the review was on a parent run.
- **A window the person launched by hand** (`agdev core present manual`) is not a managed process: it has no handle and
  is never yours.
- **Never** open or reopen a window, stop another instance or another launch, or approve, request changes on or close a
  review. Review completion resumes by itself once the cleanup is verified.

## Worker-transfer incidents (family `transfer`)

A run's agent asked to move its node's work to another worker and ended normally. Somewhere between its end and the
destination's start one effect is missing: the source checkpoint, its recorded publication, the index row coordination
reads, WFE's automatic assignment (no coordination here), or the continuation on the destination. Observer keys the
incident to the transfer and the missing effect (`<transfer uid>|<effect>|g<generation>`). These incidents hold no
attempt: never `agdev core run recover`, `run resume`, `run start` or `run handoff` for them.

**Check.** The request names the run, the transfer, its phase and the entry that began it, the missing effect and the
clock. Run the inspection first and read only what it says:
`agdev core run transfer-inspect <run> --workspace <ws>`. It prints the transfer's phase and entry, the source
checkpoint, the index row, the last decision, the jobs, the destination attempt, both workers, what is absent or
contradictory, and **the one repair the evidence allows** with its basis.

**Resolved by** `agdev core run transfer-repair <run> --workspace <ws> --incident <id> --effect <effect> --transfer
<uid> --phase-seq <n> --generation <n> --revision <rev> --reason "<what you checked>"`, with the values exactly as
`transfer-inspect` printed them. It runs as your own attempt (`WFE_ATTEMPT`); WFE checks that this run was assigned this
incident on this run.

| `transfer-inspect` says | The repair does |
| --- | --- |
| `YIELDED`, no checkpoint of the source attempt (it ended) | `resubmit-checkpoint`: WFE makes and publishes it (a local source), or owes it to the source worker again (a remote source publishes from its own copy) |
| `YIELDED`, WFE's checkpoint pending or failed | `resubmit-checkpoint`: WFE publishes it again |
| `YIELDED`, the checkpoint is published (or verified unchanged) | `record-publication`: WFE records the verified publication |
| `PUBLISHED`, coordination here, the index cannot show it | `restore-need`: the index row is rewritten from the record and coordination is asked to look |
| `PUBLISHED`, no coordination here | `derive-assignment`: WFE's own automatic assignment to the target |
| `ASSIGNED`, no open job and no attempt | `derive-continuation`: the scheduler queues the owed continuation |
| anything else: a hold, a stop, an open attempt, a cancellation, the worker's own pending checkpoint, a missing copy, a visible need, an open job | nothing is written; the output says who holds it |

- **After one repair, stop.** Complete `investigate` with the repair receipt and its outcome. Observer verifies the
  effect from a later observation (a recorded publication, a visible need or a decision, an eligible job or a
  destination attempt) and follows the destination's take-up apart. A repeat with the same incident returns the
  recorded outcome.
- **`stale`, `other-effect` or `transfer-changed`**: the transfer moved while you looked. Inspect once more. If the
  effect is no longer missing, do nothing and say so.
- **Not this repair**: a destination attempt that ended before starting the node holds the run (`transfer-untaken`):
  that is an ordinary interruption incident (`agdev core run recover`, once, on the target). An `UNCERTAIN` source
  end is resolved with `agdev core run transfer-resolve --proceed` or `--withdraw` (recover.md).
- **Never**: start the node yourself, assign or start the run by hand, approve, defer or refuse for coordination,
  accept a missing copy (`--proceed` on `YIELDED`) or retarget (both the owner's), lift a person's hold, write an
  instruction to the run or create a new run. A decision overdue, an unresolved refusal, a worker's own publication,
  an unclaimed job and a copy that could not be verified are told to the owners by Observer, not assigned to you.

## Review policy findings (family `policy`)

Observer compares what the person agreed to review with what actually waits or finished (agdev's Observer
documentation, *Review policy findings*). These incidents have no held attempt: never `agdev core run
recover` or `agdev core run handoff` for them. Observer verifies the outcome from the records, not from your words.

Before any action, read again: the target run (`agdev core run show <run> --workspace <ws> --history`), the cycle's own run
(`input.cycle.via`, or the scheduling service's record of the task), and the person's list of requests awaiting
them (the WFE service's person requests view). A later answer, a correction, a reserved point or
an owner's pause changes what is right; then do nothing and say why.

### `cycle-wait`: an ordinary cycle waits on the person

The request names the clause (`expected.clause`, frozen at the claim), the waiting request (`observed.request`), the
node and what waits.

- **The cycle's run decides how its work goes on.** Send the finding once to the cycle's own long-task run (the
  run in `input.cycle.via`, or the task's `open_run`): `agdev core run instruct <run> --workspace <its workspace>
  --instruction "REVIEW POLICY <incident>: <the clause>; <the request id> on <child run> <node> waits on the person
  for routine feedback the policy delegates; work still possible: <…>" --from warden-agent`. It continues eligible
  work through the producer (its instruction and plan-revision path). You do not instruct the producer yourself.
- **A wait created in error** (a routine-feedback question, a review node added without the condition): its owner
  corrects it in its own run with a reason that names the incident (`agdev core run withdraw <run> <q> --reason …`, or a
  revision), so the original question or round stays in the record. That is the producer's act on the cycle run's
  instruction.
- **Leave alone**: a round the policy keeps (reserved point, the project's own review node), a person-only
  operation, a paused task. Do not answer, approve or withdraw anything for the person.
- Done when the affected node actually goes on, or the person decided anyway. Outcome line: the instruction id you
  sent and to which run.

### `missing-review`: a one-off result completed without its review

The request names the obligation (`expected`: basis, source, reason) and each unreviewed result revision
(`uncovered`: presentation, title, revision).

- **Route the result to its responsible project.** If the run was requested by an agent that can return its result
  (a delegating parent: `input.source.kind = delegation`), tell that run (`agdev core run instruct`), naming the exact
  revision. Otherwise ask the producing project for a **linked review follow-up**: `agdev core request <the project's free-form workflow> --workspace
  <producing project> --requester warden-agent --on-behalf-of <the person> --receipt policy:<incident> --request -`
  with a request that asks only to prepare one review round for the person whose subject is the original run's
  result at that revision (`agdev core review prepare <its run> <review node> --subject <ws>:<wf>/<run>:<presentation>
  --summary …`), and nothing else. The receipt keeps a repeat from making a second run.
- Never prepare a second round for a revision that already has an open one, never decide a round, never look it
  over for the person.
- Two stages, both from records: **review offered** (a round naming that revision is open and listed in the person's list of requests awaiting them) and **person decided**. Your run ends after the first; Observer follows the second.
- Outcome line: the follow-up run (or the instruction) you made and the revision it names.

### The same cause again

When the request says earlier incidents had the same template, shared fragment or project override (Observer's
"seen before"), name it in your outcome (`template:<id>@r<N>`, `fragment:<id>@r<N>`, `project:<p>/<workflow>`) with
the example run ids; its maintainer corrects it. Do not open a second correction for an incident already routed.
