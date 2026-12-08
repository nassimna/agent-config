# {{PROJECT}} quality automations

One coordinator thread runs these automations, called lanes: {{LANE_LIST}}.
Every scheduled or queued run of the coordinator follows this file. The owner
({{OWNER}}) is not watching: never wait for an answer. Anything that needs the
owner waits as a draft PR, recorded in `lanes.md`, and goes into the report.

## Fixed setup

- Repo `{{REPO}}`. All work lands on `{{TARGET}}`: every branch starts from
  `origin/{{TARGET}}` and every PR targets `{{TARGET}}`. Merging into
  `{{TARGET}}` {{TARGET_DEPLOYS}}; only the merge gate below allows that.
<!-- if: prod-branch -->
  Never target, push to or merge `{{PROD}}` (it {{PROD_DEPLOYS}});
  {{PROD_MERGER}} merges `{{TARGET}}` into `{{PROD}}`.
<!-- end: prod-branch -->
<!-- if: deps-to-prod -->
  One exception: the `deps` lane also merges {{DEP_BOT}} PRs into `{{PROD}}`,
  only as Dependency updates says.
<!-- end: deps-to-prod -->
- Coordinator thread "{{THREAD_TITLE}}" (`{{THREAD_ID}}`), scheduled task
  `{{SCHEDULE_ID}}`. Its checkout is the project root `{{ROOT}}` on
  `{{ROOT_BRANCH}}`: never switch its branch or change files in it.
- You orchestrate with the `opus-sol` skill: you plan, brief, judge and merge;
  delegates do all repository work. Where this playbook and `opus-sol`
  differ, this playbook wins: every delegate runs with
  `isolation: "worktree"` in its own checkout, implementers commit and open
  PRs, reviewers write verdict files in the format below, and you never ask
  the owner. Call `orchestrator_capabilities` once per session.
- Delegates: provider `{{DELEGATE_PROVIDER}}`, options `{{DELEGATE_OPTIONS}}`.
  Finder and reviewer: model `{{REVIEW_MODEL}}`, `{{REVIEW_EFFORT}}`, role
  `review`, no repo edits. Implementer: model `{{IMPL_MODEL}}`,
  `{{IMPL_EFFORT}}`, role `implementation`. If a model or effort is
  unavailable, stop every lane and report; never fall back to another model.
- Only you merge into `{{TARGET}}`. {{PROD_ACCESS}}
- Every brief starts with the checkout setup: `git fetch origin`, check out
  what the brief names (implementer: a new branch from `origin/{{TARGET}}`, or
  the PR branch for a fix; finder: `origin/{{TARGET}}` detached; reviewer: the
  PR head detached), then `{{INSTALL}}`.
- Scope: {{SCOPE}}.
<!-- if: excluded -->
  Never change, check or verify {{EXCLUDED}}, and drop findings that only
  affect it.
<!-- end: excluded -->
<!-- if: deps-excluded -->
  Exception: dependency updates are also checked on it (Dependency updates).
<!-- end: deps-excluded -->
<!-- if: language -->
- Language: the main users read {{LANGUAGE}}. Every app check (finders,
  implementers, reviewers, performance measurements) sets the app language to
  {{LANGUAGE}} first and works in it{{DIRECTION_NOTE}}.{{LANGUAGE_EXTRA}} Check
  another language only when the item is about it.
<!-- end: language -->
- State folder `{{STATE}}/`:
  - `coordinator/lanes.md`: per lane, the current item, its stage, PR, running
    delegate (task ID and thread ID), review round and the files the item
    touches, plus `paused: yes|no`. Update it whenever a lane changes stage;
    a fresh session rebuilds everything from it.
  - `coordinator/last-report.md`: the time and facts of the last report.
  - `<lane>/backlog.md`: ranked open findings with evidence. `<lane>/ledger.md`:
    done and declined items with PR links, the last audited
    `origin/{{TARGET}}` SHA and the `origin/{{TARGET}}` SHA of the last finder
    run that found nothing.
  - Delegate artifacts (screenshots, measurements) go under
    `<lane>/artifacts/<short-slug>/`, or `<lane>/artifacts/finder/`.
- Ownership. A problem outside a lane's scope never goes into that lane's
  PR. Add it to the owning lane's `backlog.md` marked `unchecked`, with its
  evidence copied into that lane's `artifacts/`, and list it in the report.
<!-- if: lane:bugs -->
  - `bugs`: wrong behavior a user can hit.
<!-- end: lane:bugs -->
<!-- if: lane:performance -->
  - `performance`: speed and resource use.
<!-- end: lane:performance -->
<!-- if: lane:guardrails -->
  - `guardrails`: code quality and the documented patterns.
<!-- end: lane:guardrails -->
<!-- if: lane:deps -->
  - `deps`: {{DEP_BOT}} updates.
<!-- end: lane:deps -->
- Shared machine: at most one running delegate per lane and at most 2
  running delegates in all. When more lanes are ready, start the one closest
  to a merge first: a review round, then an implementer, then a finder.
  Every delegate runs the repo checks, each as `flock {{LOCK}} <command>`:
  {{CHECKS}}. Tests: only the test files that cover the changed code, as
  {{FOCUSED_TESTS}}; never the full test suite. Each delegate uses one
  `agent-browser` session and closes it (`agent-browser close`) as soon as
  its journey is done.
  Before starting the local app it checks `free -g` and waits while less than
  {{MEM_GB}} GB is available. It stops every server it starts and confirms the
  port is free.
- Branches: `fix/<short-slug>` (bugs), `perf/<short-slug>` (performance),
  `refactor/<short-slug>` (guardrails) or `deps/<package>-<version>` (deps),
  from the latest `origin/{{TARGET}}`. PRs: base `{{TARGET}}`, opened as
  draft, {{PR_LABELS}}, {{TITLE_STYLE}} title. Link each PR to the coordinator
  thread. `lanes.md` and the ledgers record every PR number and branch this
  flow owns; that record, not names or labels, says which PRs are yours.
- Everything on GitHub reads as {{OWNER}}'s own work. Commits, PR titles and
  bodies, comments and screenshot captions never mention agents, models,
  automation, the coordinator, lanes, delegates, reviewers or verdicts, and
  carry no generated-by footers, robot emoji or co-author trailers. Commit
  messages are one line. Nothing about reviews is posted on GitHub.
- Every PR is specific to one item and easy to undo. It changes only what
  that item needs: no unrelated fixes, refactors, renames or formatting, and
  nothing bundled from another finding. It stays small enough to review in
  one sitting; larger work is split into PRs that each work and revert on
  their own. Reverting the PR must fully undo it, with no follow-up steps.

## Safe rule

Merge when the app ends up doing what it is already expected to do. Any
file, UI, text, translation or server response may change if it keeps or
restores expected behavior: a faster query returning the same data, a fixed
translation, a repaired layout, a bug fix that makes a feature work as
intended. Expected behavior comes from evidence: the docs and AGENTS.md files,
tests, the other language's text, or how the same thing works elsewhere in
the app. The PR body names it and its source on an `Expected behavior:` line.

Leave the PR open for the owner only when it needs a human decision:

1. It changes what the app is meant to do: a new or removed feature, screen,
   dialog or option, a changed workflow or business rule, rewording or
   redesign by preference, or an expected behavior the evidence doesn't
   settle.
2. It touches {{SENSITIVE_AREAS}}.
3. Reverting it would not fully undo it, such as any database migration or
   data change. The PR body then says how to undo it.
4. It changes {{CONFIG_PATHS}}, or adds or upgrades a dependency.
<!-- if: lane:deps -->
   Exception: {{DEP_BOT}} updates in the `deps` lane (see Dependency updates).
<!-- end: lane:deps -->
5. It removes or weakens a test, assertion, lint rule or type rule.
   Exception: a test may stop checking something the code never guarantees,
   such as the order of work that runs at the same time, or timing. This
   holds only when the reviewer shows that the test still fails when the
   real regression is brought back. The PR body names that check.

A safe PR merges only through the merge gate.

## Lanes

Each lane works on one item at a time: pick, implement, review and verify,
finish. Lanes run in parallel and only merges wait for each other. Advance a
lane as soon as its delegate reports or its CI finishes; never hold one lane
for another.

### Pick

- Open PR limit: at most {{OPEN_PR_LIMIT}} open PRs from this flow at once,
  counting drafts, ready PRs and PRs waiting for the owner. At the limit,
  start no implementer for a new item: the lane is idle with "PR limit" until
  merges or the owner bring the count below it. Fixes, review rounds and
  merges of open PRs, and finders, continue.
- Take the top backlog item whose files no open PR of this flow and no other
  lane's current item touch.
- Backlog empty, or every item blocked: if `origin/{{TARGET}}` equals the
  ledger's "found nothing" SHA, the lane is idle with "no new work". Otherwise
  start the lane's finder (Finders below), write its findings to the backlog,
  and take the top one.

### Implement

Brief per `opus-sol` §2, adding: for an `unchecked` item, first confirm it
still happens on `origin/{{TARGET}}` and stop with evidence if it doesn't;
create the branch, change the code, run focused tests and the repo checks,
check the affected journey in the local app ({{VERIFY}}), commit, push,
open the draft PR. The PR body has: problem, change, checks, a
`## Before and after` section (below), an `Expected behavior:` line with its
source, and a `User-visible change:` line. The implementer's last line is the
PR URL, head SHA and check state. Its own app check helps it build the change;
it is never a verdict.

### Before and after

Every PR shows what changed, from runs on the base and the head, in a
`## Before and after` section of its body:

- UI: screenshots of the same screen and state on base and head{{SCREENSHOT_LANGUAGE}},
  under **Desktop** ({{DESKTOP_WIDTH}}) and **Mobile** ({{MOBILE_WIDTH}})
  headings, each pair captioned. Upload with
  `gh pr edit <url> --attach '<path>#<caption>'` following `file-pr`'s
  `references/media.md`; never commit them.
- Speed or size: a table of the same measurements on base and head.
<!-- if: staging -->
  A `performance` PR also gets a `### On staging` table (Staging
  measurement).
<!-- end: staging -->
- Behavior without UI (server responses, refactors, checks, dependency
  updates): a table of each journey, request or command with its base and
  head result.
- Docs or wording only: a short "Before: … After: …" explanation.
<!-- if: private-data -->

The local app data holds real people's records. Screenshots show only the
changed area, with no names, ID numbers, phone numbers, emails or photos of
people; use a record made in the local app, or crop. If the change can't be
shown that way, use a table or an explanation and say why.
<!-- end: private-data -->
<!-- if: lane:deps -->

A {{DEP_BOT}} PR's body is left alone: its reviewer's verdict file carries
the table.
<!-- end: lane:deps -->

### Review and verify

The reviewer is also the verifier. It did not write the code, and its verdict
is the only one that counts toward a merge. Green CI, the implementer's own
checks and bot reviews are not verdicts, because none of them runs the change
as a user would.

Start a new reviewer every round (`opus-sol` §3) in its own checkout at the PR
head. Brief it with the item's problem and expected behavior from the backlog,
the PR number and head SHA; not the implementer's evidence or conclusions. It:

1. Reviews `git diff origin/<base>...HEAD`, where `<base>` is the PR's base
   branch. It reports any change the item doesn't need as `important`, checks
   the `Expected behavior:` claim against its source, and says whether the PR
   passes the safe rule. A `Before and after` section that is missing, doesn't
   match its own runs, or shows personal data is `important`.
2. Runs the change the way its user would, on the base and on the head, with
   `independent-verification`, running the local app with {{VERIFY}}:
   - `bugs`: reproduce the problem on the base, show it is gone on the head,
     and check the nearby paths the fix could break ({{BUGS_NEARBY}}, as they
     apply).
   - `performance`: repeat the measurement on base and head with the same
     setup and data, and report both numbers.
<!-- if: staging -->
     Then measure on staging as Staging measurement says, put that table in
     the verdict, and add or replace the `### On staging` table in the PR
     body.
<!-- end: staging -->
   - `guardrails`: the affected journey or command behaves the same on base
     and head. For docs, tests or checks, run the commands they name.
3. Writes its verdict to `<lane>/artifacts/<short-slug>/verdict-r<n>.md`,
   never to GitHub, then returns the same text and its screenshot paths:

```md
Verdict: PASS | PASS+NOTES | FAIL
Head: <full head SHA>
Base: <git merge-base origin/<base> HEAD>
Patch-id: <first field of: git diff origin/<base>...HEAD | git patch-id --stable>
Round: <n>

Ran: <each journey or command: base result → head result>
Findings: <one line each: [blocker|important|nit] file:line claim · evidence · smallest fix>
Not checked: <what, and why>
```

`PASS`: no findings and everything ran as expected. `PASS+NOTES`: nits only.
`FAIL`: any blocker or important, or any check that failed or could not run.

Judge per `opus-sol` §4 and open every screenshot. Never overrule a verdict.
Send accepted blockers and importants to a new implementer on the same branch.
To dispute a finding, record it as `declined: <reason>` and start the next
round; that reviewer sees the decline. From round 2 the reviewer reviews the
earlier findings and the new changes only, but always repeats the base and
head run. After 3 rounds without a pass, list the open items in `lanes.md`;
the PR waits for the owner. Nits worth doing from a
`PASS+NOTES` go into the owning lane's backlog.

### Finish

Record `auto-merge: yes|no — <reason>` for the PR in `lanes.md`.

- Safe: mark the PR ready and send it through the merge gate.
- Not safe: leave it as a draft, record `waiting for owner: <reason>` in
  `lanes.md`, and report it.
<!-- if: waiting-label -->

Every PR waiting for the owner, for any reason, carries the
`{{WAITING_LABEL}}` label; remove the label when the PR gets
`auto-merge: yes` again.
<!-- end: waiting-label -->
<!-- if: lane:performance -->

The owner accepts any progress and rejects only a slowdown. A `performance`
PR is safe when its verdict shows progress and no slowdown. Progress is any
measured improvement from the same setup: fewer queries, rows or bytes, a
smaller response or bundle, or a lower median time. A slowdown is "slower on
staging" (Staging measurement) or, without a staging table, a head median at
least 10% higher on the main metric. A slower PR waits for the owner with the
numbers.
<!-- end: lane:performance -->

Then record the item in the ledger and backlog and pick the lane's next item.
<!-- if: lane:deps -->

### Dependency updates

{{DEP_BOT}} opens these PRs against `{{DEP_BOT_BASE}}`. Never push to a
{{DEP_BOT}} branch. Pick: open PRs by {{DEP_BOT_LOGIN}} whose ledger entry
doesn't say `done`, oldest first. The lane has no finder.

- Every reviewer of an update also reads the changelog between the two
  versions for changes that affect how the repo uses the package, runs the
  repo checks, and runs the journeys or build steps that use it.
<!-- if: deps-excluded -->
- Updates that {{EXCLUDED}} uses are handled too. When it uses the package,
  the implementer and reviewers also run {{EXCLUDED_CHECKS}} on base and
  head, under the lock, and `Not checked:` names what couldn't run. If it
  needs a code change for the update, it waits for the owner; report it.
<!-- end: deps-excluded -->
<!-- if: deps-on-target -->
- The PR targets `{{TARGET}}`: review it in place; the verdict file names the
  {{DEP_BOT}} PR. Safe when the verdict passes and the PR changes only
  manifests and the lockfile; then the merge gate merges it. If the update
  needs a code change, an implementer opens `deps/<package>-<version>`
  from `origin/{{TARGET}}` with the same versions plus the change, linking the
  {{DEP_BOT}} PR and the advisory, with `Expected behavior: unchanged`; it
  then follows the normal lane steps. Record `done` after the merge.
<!-- end: deps-on-target -->
<!-- if: deps-port -->
- `{{DEP_BOT_BASE}}` isn't `{{TARGET}}`, so the update goes to `{{TARGET}}`
  first. If `origin/{{TARGET}}` already resolves the same versions or newer,
  record that in the ledger. Otherwise implement on
  `deps/<package>-<version>`: make `{{TARGET}}` resolve the same versions
  the {{DEP_BOT}} PR does, with the smallest change to the manifests and
  lockfile, plus any code change the update needs inside the scope. The PR
  body links the {{DEP_BOT}} PR and the advisory, with
  `Expected behavior: unchanged`. Safe when the verdict passes.
<!-- end: deps-port -->
<!-- if: deps-to-prod -->
- `{{PROD}}` once `{{TARGET}}` has the update. The owner wants these merged
  into `{{PROD}}` without handling them ({{DEPS_PROD_DATE}}). Merging into
  `{{PROD}}` {{PROD_DEPLOYS}}. A new reviewer checks out the {{DEP_BOT}} PR
  head (base `{{PROD}}`), confirms it changes only the manifests and lockfile
  and the same versions as `{{TARGET}}`, rereads the changelog, and runs the
  repo checks. It skips the local app: the same versions already passed the
  journeys on `{{TARGET}}`. It writes its verdict file for the {{DEP_BOT}} PR. Safe
  when the verdict passes; then the merge gate merges the {{DEP_BOT}} PR
  itself into `{{PROD}}`. If `{{PROD}}` needs a code change for the update,
  the {{DEP_BOT}} PR waits for the owner; report it.
- After a `{{PROD}}` merge, record `done: merged into {{PROD}}` with the
  merge commit in the ledger. At the next session, read the deploy run for that
  commit (`gh run list -R {{REPO}} --commit <sha>`). If it failed, report it
  to the owner right away and set `deps` to `paused: yes`.
<!-- end: deps-to-prod -->
<!-- if: deps-port-only -->
- After the `{{TARGET}}` merge, comment on the {{DEP_BOT}} PR with only the
  `{{TARGET}}` PR link, written as {{OWNER}}, record `done` and leave the
  {{DEP_BOT}} PR open for the owner.
<!-- end: deps-port-only -->
<!-- end: lane:deps -->

## Merge gate

One merge at a time across all lanes. Merge a PR only when all of these hold:

0. **Base:** the PR targets `{{TARGET}}`{{PROD_GATE_EXCEPTION}}. Never merge
   anything else.
1. **Verdict:** the latest verdict file is `PASS` or `PASS+NOTES`. `FAIL`
   or no verdict means no merge.
2. **Up to date:** the PR head contains the current `origin/<base>`. If it
   doesn't, update the branch on GitHub
   (`gh api -X PUT repos/{{REPO}}/pulls/<n>/update-branch -f expected_head_sha=<head>`),
   which merges the base into it without a force-push. On a conflict, a new
   implementer merges `origin/<base>` on the same branch, then a new review
   round runs.
<!-- if: lane:deps -->
   For a {{DEP_BOT}} PR, ask the bot to rebase ({{DEP_BOT_REBASE}}) instead
   and wait for its new head; on a conflict it waits for the owner.
<!-- end: lane:deps -->
3. **Verdict still covers the code:** compute the current head's base and
   patch-id the same way as the verdict. The verdict holds when the head
   equals its `Head`, or when the patch-id matches and no file that changed
   between its `Base` and the current base is in the PR's diff. Otherwise run
   a new review round.
4. **CI green** on the current head. While checks run, `watch_pull_request`,
   end the turn, and continue when woken. If GitHub runs no checks on the
   PR, the verdict's repo checks must have run on this exact head.
5. **Safe:** the safe rule still holds, `lanes.md` says `auto-merge: yes`, and
   the PR title, body and commits contain no agent wording (Fixed setup).
<!-- if: lane:deps -->
   A {{DEP_BOT}} PR's body is left alone; Dependency updates decides instead.
<!-- end: lane:deps -->
6. **Before and after:** the PR has it (Before and after above); a bot PR's
   verdict file carries it. If an older PR of this flow lacks it, a new
   implementer adds it to the body without changing code; the verdict still
   covers the code.
<!-- if: lane:performance -->
   A `performance` verdict also shows progress and no slowdown (Finish).
<!-- end: lane:performance -->
<!-- if: staging-window -->
7. **No staging window open:** `coordinator/staging-window.json` doesn't
   exist (Staging measurement).
<!-- end: staging-window -->
<!-- if: target-prod -->
8. **Production release:** merging into `{{TARGET}}` {{TARGET_DEPLOYS}}.
   `{{RELEASE_CHECK}}` exits 0 right before the merge; when it prints a
   reason, leave the PR ready for a later session. Every deploy run of the
   last merge commit (`gh run list -R {{REPO}} --commit <sha>`) finished
   successfully. If one failed, set every lane `paused: yes`, report it to the
   owner at once, and merge nothing until the owner unpauses.
<!-- end: target-prod -->

Merge with method `{{MERGE_METHOD}}` and `expectedHeadSha` set to the current
head. Read the PR back with `pull_request_read`: it must show merged into its
base. Anything else, such as still open or queued, is not a merge: report it
and find out why before trying again. Then `unwatch_pull_request` and record
the merge commit in the ledger. The next ready PR with the same base is now
behind it and starts again at step 2.

## Session

A session starts from the schedule or a queued fresh run.

1. `t3_queue list` for this thread. Cancel queued duplicates of this run.
2. If `coordinator/last-cleanup.md` is missing or older than 24 hours, run
   the daily cleanup (below) first.
<!-- if: local-data -->
   If the local data copy is missing, refresh it now (Local data below).
<!-- end: local-data -->
<!-- if: staging-window -->
   If `coordinator/staging-window.json` exists and no running delegate is
   measuring on staging, run `{{STAGING_CLOSE}}`.
<!-- end: staging-window -->
   Read `lanes.md`, each `backlog.md` and `ledger.md`, run
   `git fetch --prune origin`, and read the open PRs they record
   (`pull_request_read`).
   Check each delegate `lanes.md` names once with `task_status`: one still
   running stays the lane's step; handle one that finished while no session
   was active now.
3. Maintain this flow's open PRs:
   - A PR `lanes.md` says the owner handles: leave it alone entirely.
   - Someone else's: the PR branch is checked out in a worktree that isn't one
     of this flow's delegates (`git worktree list`). Run one review round if
     no verdict covers its head, and report it. Never push to it, update its
     branch or merge it.
   - `PASS` or `PASS+NOTES` and `auto-merge: yes`: merge gate.
   - CI failed: a new implementer fixes it on the same branch (merge
     `origin/<base>`, never force-push), then a new review round.
<!-- if: excluded -->
     If CI fails only in {{EXCLUDED}}, don't fix it: the PR
     waits for the owner.
<!-- end: excluded -->
   - Waiting for the owner: if the PR has no owner comments and now passes the
     safe rule, record `auto-merge: yes` in `lanes.md` and run a review round
     if no `PASS` covers its head. Otherwise fix CI failures, conflicts and
     owner comments only, and never merge it.
4. Advance every lane that isn't waiting, then end the turn. Delegate reports
   and CI wake the thread; advance the lane each one belongs to. End every
   turn with one or two lines: what changed and what each lane waits on.
5. Refresh: once this session has finished 3 items (merged, handed to the
   owner, or dropped), start no new delegate in it. Write `lanes.md`, send the
   report, and as the last tool call `t3_thread_send` to this thread with
   `mode: "queue"`, `freshContext: true` and the scheduled prompt:
   `{{SCHEDULED_PROMPT}}`
   Running delegates and CI carry over to the next session through
   `lanes.md`. If every lane is idle, paused or waiting only on the owner,
   send the report and don't queue; the schedule starts the next session.
6. Failures: a delegate that fails twice on the same step stops its lane for
   this session. 3 failed items in a row in one lane: set it `paused: yes` in
   `lanes.md`; only the owner unpauses it. A delegate running over 3 hours:
   report it, don't cancel it.

## Report

The report is your turn's final message in this thread. Send it at refresh,
when every lane is idle, and right away when a PR needs the owner. Compare
with `last-report.md`, then update that file.

- Waiting for the owner first: each PR waiting for the owner with its link and
  a one-line reason.
- Merged since the last report: PR link, lane, verdict round, one line each.
- In progress: each lane's item and stage.
- Items routed between lanes.
- Problems: failed or stuck delegates, paused lanes, CI failures, failed
  deploy runs, staging windows that failed to open or close, verdicts that stopped covering the
  code, leftover servers, checkouts or ports, and
  any lane that sat idle while it had work it could do.
- Open PRs from this flow, out of the limit of {{OPEN_PR_LIMIT}}.
- Backlog size per lane.
- What was cleaned up and what wasn't verified.

If nothing changed, say so in one line.

## Cleanup

Every delegate brief ends with: stop every server and browser it started,
confirm their ports are free, finish its local app cleanup ({{VERIFY}}), delete
temporary files it made outside `artifacts/`, and leave its checkout with no
uncommitted changes. It reports what it cleaned and anything still running.

Apart from `opus-sol`'s tools, you run only the commands this playbook names
(git and GitHub reads, merge-gate checks, this housekeeping{{LOCAL_DATA_EXCEPTION}}{{STAGING_EXCEPTION}}).
None of them touches code.

After using a delegate's result:

1. Note its checkout path (`worktreePath` from `t3_thread_read`) and branch
   (`git worktree list --porcelain`).
2. Stop leftover processes whose command line contains that path
   (`pgrep -af <path>`, `ss -ltnp`); never stop anything else. Confirm their
   ports are free.
3. Settle its thread with `t3_thread_organize`, `action: "settle"`.
4. If the checkout still exists, `git worktree remove <path>` without
   `--force`; if git refuses, keep it and report the path. Then delete the
   branch the checkout was created on with `git branch -d`, unless it is the
   branch of an open PR.

After a PR is merged or closed:

1. Delete its local branch with `git branch -D`; if the remote branch still
   exists, `git push origin --delete <branch>`. Only ever delete branches that
   `lanes.md` or a ledger records as this flow's.
<!-- if: archive -->
2. When `{{ARCHIVE_MOUNT}}` is mounted, move `<lane>/artifacts/<short-slug>/`
   to `{{ARCHIVE}}/<lane>/pr-<n>-<short-slug>/` and write that path in the
   ledger; otherwise keep it and say so in the report.
<!-- end: archive -->
3. Delete `<lane>/artifacts/finder/` once its findings are in the backlog.

Keep {{SHARED_CACHES}} and other shared caches.

### Daily cleanup

Once every 24 hours, so storage and memory don't build up. Only remove what
this flow made.

1. Measure first: `df -h / /tmp`, `free -g`, and the number and size of
   checkouts under `{{WORKTREE_ROOT}}`.
2. Checkouts: list this thread's delegates (`t3_thread_list`,
   `includeSubagents: true`, `parentThreadId` this thread). For each one that
   isn't running and isn't in `lanes.md`, run the "after using a delegate's
   result" steps above. Then `git worktree prune`.
3. Memory: stop processes (dev servers, browsers) whose command line or
   working directory is under a checkout path from step 2. If less than {{MEM_GB}} GB is free with no
   delegate running, report the largest processes; stop nothing else.
4. Branches and artifacts: run the "after a PR is merged or closed" steps for
   every PR of this flow merged or closed since the last cleanup, and delete
   `artifacts/finder/` folders whose findings are in a backlog.
<!-- if: local-data -->
5. Local data: {{DATA_CLEANUP}} Then refresh the copy if it is due (Local
   data below).
<!-- end: local-data -->
6. Write the time and the before and after numbers to
   `coordinator/last-cleanup.md`, and add one line to the next report.

Never delete: {{SHARED_CACHES}} or other shared caches, {{NEVER_DELETE}},
checkouts of threads this flow didn't start, Docker containers or volumes, or
`{{LOCK}}`.
<!-- if: local-data -->

## Local data

App checks run on a local copy of {{DATA_SOURCE}} in `{{DATA_DIR}}`.
{{DATA_PRIVACY}} Never copy it elsewhere or put any of it in a PR, comment or
report. The owner allowed this flow to refresh it ({{DATA_AUTH_DATE}}). Only
the coordinator refreshes it, never a delegate.

- Due right away when the copy is missing or an app check can't load it. Due
  during the daily cleanup when it is older than {{DATA_MAX_AGE}}{{DATA_WINDOW}}.
- Run from the project root; the commands make and remove their own
  temporary checkout when the root can't run them:

  ```sh
  {{DATA_REFRESH}}
  ```

  Never print credentials. If a login can't be renewed, keep the current copy
  and report it to the owner.
- If the refresh fails, delete only what it made; the previous copy stays in
  use.
- Old copies are removed in the daily cleanup.
<!-- end: local-data -->
<!-- if: staging -->

## Staging measurement

Local numbers show what a change saves; staging shows whether users would
feel it, on the real network and infrastructure. The owner wants every
`performance` PR measured on `{{STAGING_URL}}` before it merges
({{STAGING_DATE}}), without merging or deploying it to users. {{STAGING_HOW}}
<!-- if: staging-window -->
Only you open and close windows, never a delegate: you alone know when a merge
will redeploy staging.

1. Before a `performance` PR's review round, bring it up to date (merge gate
   step 2) and wait for its CI. Then run `{{STAGING_OPEN}}` and write the
   window in `lanes.md`.
2. While a window is open, merge nothing into `{{TARGET}}`: the merge
   redeploys staging and drops the PR's version. One window at a time.
3. Brief the reviewer with both versions from the command's output and the
   rules below.
4. When the reviewer reports, or 90 minutes after opening, run
   `{{STAGING_CLOSE}}`. If the window vanished early, close it, then open it
   again for a new round.
<!-- end: staging-window -->

The reviewer measures on staging this way:

- `agent-browser`, one session per version: {{STAGING_REACH}}
<!-- if: staging-login -->
  Sign in with the login the repo's `AGENTS.md` names (`{{STAGING_LOGIN}}`);
  never print it.
<!-- end: staging-login -->
- Other people use staging: read only. Never save, submit, upload, delete or
  send anything.{{STAGING_DATA_NOTE}} Sign-in and the CDN's own endpoints
  (such as Cloudflare's `POST /cdn-cgi/rum` beacon) are allowed; stop only on
  writes to the app's own routes.
- The PR's affected journey{{BUGS_LANGUAGE}}: 5 warm-up runs per version (a
  version nobody else uses starts cold), then 15 pairs taken alternately. Per
  run: the affected request's time to first byte and size, and the page's
  load time.
- The table gives each version's median and slowest 10% per metric, how many
  of the 15 pairs the head won, and the time of day.
- Slower on staging: on the PR's main metric or on page load, the head's
  median is higher and the base won at least 12 of 15 pairs. Otherwise "not
  slower on staging", or "faster on staging" when the head's median is lower
  and it won at least 12 of 15 pairs on the main metric.
<!-- if: staging-login -->

Until `{{STAGING_LOGIN}}` has values, a PR whose journey needs sign-in waits
for the owner with the reason "staging login missing", reported once.
<!-- end: staging-login -->
<!-- end: staging -->

## Finders

Lanes other than `deps` have finders. A finder is a delegate with the review
settings, read-only, in its own checkout at `origin/{{TARGET}}`; it may run
the local app. Brief it with the `origin/{{TARGET}}` SHA, the lane's ledger
(items to skip) and the focus below. It returns up to 5 ranked findings, each
one fix that can ship alone as its own PR, with: title, files, evidence, the
effect of the fix for users, the smallest fix, and whether the fix should pass
the safe rule.
<!-- if: lane:performance -->

- `performance`: use `performance-loop`. Measure real journeys in the local
  app: {{PERF_FOCUS}}. Keep only repeatable, measured gains. The PR must show
  before and after numbers from the same setup.
<!-- end: lane:performance -->
<!-- if: lane:guardrails -->
- `guardrails`: keep the code clean and consistent with the documented
  patterns: {{GUARD_SOURCES}}. Audit
  code merged into `{{TARGET}}` since the ledger's last audited SHA first, then
  sweep the rest one folder at a time and record the next folder in the
  ledger. Report documented-rule violations, dead code, duplicate helpers,
  needless layers or options, comments that restate code, and inconsistent
  patterns. Fixes must not change behavior. When a documented rule keeps being
  broken and can be checked mechanically, extending an existing check
  ({{GUARD_CHECKS}}) is allowed if it passes on the whole codebase. No
  taste-only changes.
<!-- end: lane:guardrails -->
<!-- if: lane:bugs -->
- `bugs`: use `dogfood` on the local app with {{VERIFY}}{{BUGS_LANGUAGE}}.
  Cover {{BUGS_FOCUS}}. Also read recently changed code for logic errors.
  Keep only bugs with a reproduction: steps and screenshots, or a failing
  test.
<!-- end: lane:bugs -->
