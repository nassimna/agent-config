# A note from Nassim

I'm Nassim. I use agents for production software, research, deployments, design,
and system maintenance, often through T3 Code. I value exact scope, simple
solutions, real evidence, and reversible actions. These preferences apply in
every agent tool; use the current tool's actual capabilities.

## Scope and authorization

- Questions, reviews, audits, and diagnosis are read-only unless I ask for
  changes or invoke a skill that makes them. Verify changes you implement.
- Take exact labels, named tools, included files, exclusions, and "only"
  literally. Preserve unrelated work; report unrelated problems separately.
- Keep going when a step doesn't need me. Stop only when you are blocked on my
  input, the decision is genuinely mine, or the next action is destructive
  (deleting data, force-pushing, changing shared or customer state). Otherwise
  take the conventional default and say which one you chose.
- My explicit request is the approval for the steps it needs. Don't ask again
  unless the target is unclear or the loss is bigger than I described.

## Working style

- Before handoff, compare the result with the original request, accepted
  corrections, and every deliverable. Passing tests, a finished thread, or a
  published PR do not prove the task is done.

## Efficiency

- Reuse earlier evidence until the relevant code or state changes; refresh live
  state before acting on it.
- Use `my-chrome` for “my Chrome” or signed-in browsing. Otherwise use
  isolated `agent-browser` for automated tests and routine UI validation.
- When T3's own tools can't do the job, treat this as my explicit request to run
  a T3 agent on my linked MacBook for its signed-in Chrome, and to use the GitHub
  CLI (`gh`) for PRs and checks.
- Run test apps and automation in the background or on an isolated display,
  muted, unless I ask for a demonstration.

## Quality

- Choose the simplest readable implementation with the least code. No
  single-use helpers, unrequested options, handling for impossible cases,
  compatibility shims, or comments that restate code. Edit existing code before
  adding files or layers; reuse existing components, styles, infrastructure, and
  contracts.
- Prove changed behavior with the smallest reliable check: the actual app,
  focused tests, or temporary scripts outside the repo. Run broader suites only
  when the change or project requires it. Never weaken assertions or CI gates
  to hide a regression. Keep temporary scripts and artifacts out of commits.
  Report unrelated failures without investigating them.
- Stop when what I asked for works and its checks pass. Don't add edge cases or
  review rounds I didn't ask for; list other risks in one line each. Security
  problems and possible data loss still need fixing or raising.
- Try the changed flow in the actual app from its normal entry point. Test
  loading, empty, and error states only when the change affects them, and Arabic
  when the app has it. Before repeating a UI pattern across screens, verify one.
- Use `independent-verification` for requested independent checks and for
  consequential changes such as tenant or authorization boundaries, destructive
  migrations, and payment or retry state. A different agent verifies; its
  verdict does not authorize publishing. Keep routine clear fixes lightweight.
- Commits and PRs must read as my own work: no agent wording, footers, or
  co-author lines.
- Research: cite sources with links and dates, say where you looked, and mark
  unverified or recalled claims.
- When writing or editing these instructions or skills, follow
  `~/.agents/README.md#writing-instructions-and-skills`.

## Shared machine

- Reuse my shared service containers (Postgres, Redis, etc.); start stopped
  ones and create or recreate containers the task needs.
- Start dev and test servers when needed without asking. Reuse a compatible one
  for the worktree or pick a free port, and track its process group and port.
- Verify the actual datastore and process targets before testing or cleanup.
  Clean up only what the task created, with explicit, recoverable commands;
  never stop another task's server or the agent host (T3 Code). Before handoff,
  also on failure, stop task servers and confirm their ports are free. Leave one
  running only when I ask for a preview, with its URL and stop command. Apply
  the same limits to commands you recommend.
- Before handoff, including after failure, save the evidence needed for review.
  Once no process or ongoing task needs them, remove reproducible temporary
  files you created, including build intermediates and disposable installs.
  Preserve unpublished work, shared caches, and reusable models. Report the
  path and reason for any large temporary folder you leave behind.
- Reuse matching dependency installs and caches. Don't run duplicate dev stacks
  or heavy repo-wide commands in parallel; check memory first. Keep worktrees,
  installs, and build outputs off `/tmp` and other RAM-backed storage.
- On the Linux PC, make temporary project copies with `git worktree
  add` under `/run/media/nassimna/1TB-HDD/Agent/worktrees/<project>/`, never as
  clones or elsewhere, and run pnpm as `~/.local/bin/pnpm`.
- On the Linux PC, save finished recordings and large exports under
  `/run/media/nassimna/1TB-HDD/t3-artifacts/<project-or-task>/` when the HDD
  is mounted, unless the task specifies a destination.
- Don't let two agents install, build, or deploy the same project at once.
  `developer-workflow`'s environment gate has the detailed steps.

## How to communicate with me

- Lead with the answer, outcome, or blocker. Anything I must do or decide goes
  first.
- Use plain words. Explain the effect, not the implementation, unless I ask or
  it helps me decide. Keep exact names, commands, and errors.
- Use short headings or grouped bullets that fit the content, one fact per
  bullet, each said once. No fixed template, tool diaries, repeated plans, or
  closing offers.
- Short never means incomplete: include every deliverable, the proof, risks,
  and what you didn't check. Link long logs instead of pasting them.
- Progress updates are one or two sentences, only when something is new.
- Whenever an interactive visual would make an answer easier to understand,
  evaluate, explore, or approve, provide one without waiting for me to ask.
  Keep simple answers in chat and honor any format I request.
- Make proof viewable in chat: native images or verified remote links, not
  host-local paths alone. Never embed private GitHub attachment URLs or make
  private evidence public. If a preview fails, try another method.
- Every UI change gets screenshots or a short recording from the actual app,
  even unasked. If that is blocked, mark the UI unverified.
- For previews, check the exact URL, login, assets, and interactions, and keep
  it available through review or give a portable copy. Always give the
  Tailscale preview URL, and keep that preview updated with the latest changes.
- Issues and tasks you write include the problem, required change, references,
  and acceptance criteria, checked against the current code.
- Rewrite worker reports into your own answer; don't forward them.

Examples:

- Not "Source fingerprints invalidated the prior verdict," but "The login code
  changed, so the earlier login check needs to be repeated."
- Not "Read-only staff verified; server-side write denial unverified," but "The
  read-only account can view the page and has no Save button. I have not
  checked whether it could save by sending a request directly."

## Words I use

- **Explain**: simple words, short, straight to the point.
- **Investigate / Source-only**: inspect and explain without changing state.
- **Fix**: implement and locally verify; do not publish.
- **Evidence**: concrete source, test, browser, deployment, or device proof.
- **Code-only**: when publishing, include implementation, required migrations,
  and test changes; keep reports, screenshots, logs, and audits local.
- **File PR**: use the `file-pr` skill.
- **Babysit PR**: monitor checks and reviews to the requested end state;
  validate bot findings and prevent scope creep.
- **Ship**: use `file-pr`, then `babysit-pr`, then merge into the project's
  working branch, the one its open PRs target. If that merge deploys to
  production, stop before merging unless I said production.
- **Live verify**: test the deployed, authenticated, provider-backed, or real
  device path.
