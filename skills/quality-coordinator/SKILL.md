---
name: quality-coordinator
description: Set up or change a scheduled T3 Code coordinator thread that runs a project's quality lanes (bugs, performance, guardrails, dependency updates) with delegates, independent reviewer verdicts and gated auto-merge, after interviewing the owner. Use when asked to set one up for a project; for a single task use opus-sol.
---

# Quality coordinator

You set up the coordinator; you never run its lanes. Before step 1, read
[playbook-template.md](references/playbook-template.md), the coordinator's
rules, and [interview.md](references/interview.md), where to find each slot
and what to ask the owner.

This needs T3 Code's orchestration tools: threads, schedules, delegates and
pull request tools. Without them, stop and say so.

## 1. Discover

If `grep -lF '<owner>/<repo>' ~/.local/state/*/PLAYBOOK.md` finds a
playbook, or `t3_thread_search` finds "<project> automation coordinator", go
to step 6.

Fill every slot you can from the repo, GitHub, the machine and the
conversation before asking anything. Find which branch deploys what by reading
the workflow files, not from branch names. Read a data or seed script, and the
repo's rules about it, before calling its data private or refreshable. Take
credential paths only from the repo's docs; never invent one. Look for an
environment that can serve a PR's build unmerged. Note each value's source,
and collect for step 4:

- blockers: unpushed work on the target branch, no CI on GitHub, missing
  check commands;
- repo instructions that conflict with an owner answer (delegates follow
  them, so offer a PR to `TARGET` that updates them);
- other threads or schedules already automating this repo.

## 2. Interview

Ask only the owner questions that discovery left open: `AskUserQuestion`,
at most 4 per call, recommended option first; where that tool is missing, one
message with numbered questions. Production merges, production access and
refreshing real data need the owner's explicit answer; never infer them.
Without answers to questions 1 and 2, and to 3 and 4 when they apply, stop.

## 3. Write the state folder

Create `STATE` (`~/.local/state/<repo-name>-automation/`):

- `PLAYBOOK.md` from the template: fill every slot; keep the blocks whose
  condition holds and delete the rest with all `<!-- if: -->` and
  `<!-- end: -->` markers; remove the lane names, ownership clauses, review
  bullets and finder bullets of lanes not chosen; renumber lists. Leave
  `THREAD_ID` and `SCHEDULE_ID` as `pending`.
- `coordinator/lanes.md`: a header with the owner's decisions and today's
  date, PRs to leave alone, then per chosen lane `paused: no`, `item: none`,
  `stage: idle`.
- `coordinator/last-report.md`: setup time and the `origin/<TARGET>` SHA.
- `<lane>/backlog.md` with `## Open`; `<lane>/ledger.md` with `## Done`,
  `## Declined`, `Last audited SHA: none` and `Found nothing at: none`
  (guardrails also `Next folder: none`).
- `LOCK`, if it doesn't exist yet: an empty file.

Exit check: `grep -n -E '\{\{|<!-- (if|end):' PLAYBOOK.md` prints nothing, and
every file and script used by `INSTALL`, `CHECKS`, `VERIFY` and `GUARD_CHECKS`
exists on `origin/<TARGET>` (`git cat-file -e origin/<TARGET>:<path>`).

## 4. Confirm

Send the owner a short summary with `send_to_user`: the branches it may merge
into and what each merge deploys, the lanes, which PRs merge without them,
delegate models and speed, the schedule, what is off-limits, the local data
permission, and everything collected in step 1. With a blocker, say what
must change and launch only once it is fixed or the owner accepts it. Launch
only after an explicit yes; from then on the coordinator merges and deploys
without asking.

## 5. Launch

1. Run `VERIFY` once on a fresh checkout. With `local-data`, run the refresh
   first and confirm the app starts on the copy. With `staging-window`, open
   and close a window once on an open PR and confirm staging serves one
   version again. Stop and report a failure.
2. `t3_thread_launch` with the `projectId` whose root is `ROOT`, no
   `workspaceStrategy`, titled `THREAD_TITLE`, `runtimeMode: "full-access"`,
   and this message:

   > Create your schedule with `schedule_task`: `bindToCurrentThread: true`,
   > `freshSession: true`, `schedule: {type: "interval", everyMs: <ms>}`,
   > title `<THREAD_TITLE>`, prompt `<SCHEDULED_PROMPT>`. Replace `pending`
   > in the Fixed setup of `<STATE>/PLAYBOOK.md` with this thread's ID and the
   > returned `scheduledTaskId`. Then: <SCHEDULED_PROMPT>

3. After its first turn, `t3_thread_read` it and `list_scheduled_tasks`:
   the schedule exists and is bound to the thread, both IDs are in
   PLAYBOOK.md, and each lane started or says why it is idle. Retry a failed
   step once; otherwise report it.

## 6. Change an existing coordinator

Read its PLAYBOOK.md and `coordinator/lanes.md`. Copy PLAYBOOK.md to
`coordinator/playbook-<date>.md`, then edit each rule where it lives; never
append an exception elsewhere. Don't edit `lanes.md` yourself; tell the
coordinator with `t3_thread_send` (`mode: "auto"`): the changed sections, the
new rule in one or two sentences, and what to do with running delegates
(default: finish under their old brief).

Only the coordinator merges into `TARGET`. When the owner asks you to merge
one of its PRs, first tell it with `mode: "steer"`, and merge only while
`coordinator/staging-window.json` doesn't exist.

## 7. Hand off

Report the thread link, next run time, state folder, each lane's first step,
the owner decisions recorded, what still needs the owner, and what hasn't run
yet (first merge, first daily cleanup, first data refresh).
