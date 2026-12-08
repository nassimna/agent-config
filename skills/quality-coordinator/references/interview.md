# Slots, blocks and owner questions

Fill each `{{SLOT}}` from discovery first. Ask the owner only the questions
in "Owner questions" that discovery and the conversation haven't answered.
Slots inside text take the exact wording shown; an empty value means the slot
disappears.

## Blocks

Keep a block when its condition holds; otherwise delete it with its markers.

| Block | Keep when |
|---|---|
| `prod-branch` | A production branch exists and differs from `TARGET`. |
| `target-prod` | Merging into `TARGET` deploys production, and the owner chose to auto-merge there anyway (question 1). |
| `lane:bugs`, `lane:performance`, `lane:guardrails`, `lane:deps` | The owner chose that lane. Drop `deps` when no bot opens dependency PRs here, and tell the owner. |
| `deps-on-target` | `lane:deps` and the bot's PRs target `TARGET`. |
| `deps-port` | `lane:deps` and the bot's PRs target another branch (usually `PROD`). |
| `deps-to-prod` | `deps-port` and the owner wants bot PRs merged into `PROD` too. |
| `deps-port-only` | `deps-port` without `deps-to-prod`. |
| `excluded` | Some part of the repo is out of scope. |
| `deps-excluded` | `lane:deps`, `excluded`, and the owner wants updates checked there too. |
| `language` | The app has more than one language. |
| `private-data` | The local app runs on copies of real people's records. |
| `local-data` | The owner allowed the coordinator to refresh that local copy. |
| `archive` | The machine has a long-term artifact folder (see the global AGENTS.md). |
| `staging` | A shared deployed environment can serve a PR's build without merging it (preview URLs, a version at 0% of traffic), and the owner wants performance PRs measured there (question 10). |
| `staging-window` | `staging`, and the PR's build lives inside the one deployment that a merge into `TARGET` replaces. |
| `staging-login` | `staging`, and the measured journeys need sign-in. |
| `waiting-label` | The owner wants a label on PRs that wait for them (question 13). |

## Slots

Repo and branches. The coordinator only sees GitHub, so read branches as
`origin/<branch>` and files with `git show origin/<branch>:<path>`. A local
branch ahead of `origin` holds unpushed work: report it as a blocker.

- `PROJECT`: the product's name from the README title or app config, not the repo slug.
- `OWNER`: owner's first name (global AGENTS.md or `git config user.name`). Commits and PRs go out under the owner's git identity and `gh` login, and the playbook keeps every agent trace off GitHub (owner, 2026-12-07).
- `REPO`: `gh repo view --json nameWithOwner`.
- `TARGET`: the branch all work lands on. Candidates: the default branch, and any long-lived branch ahead of it that CI deploys (`git rev-list --count origin/<a>..origin/<b>`).
- `PROD`: the branch that deploys production. `TARGET_DEPLOYS`, `PROD_DEPLOYS`: verb phrases such as "deploys staging", "deploys production at once" or "deploys nothing", from every workflow on `origin/<branch>` (push triggers, `environment:`, deploy steps) and `gh workflow list`. Check `gh api repos/<repo>/branches/<b>/protection` and `.../environments` for required reviewers; a 403 or 404 means GitHub enforces nothing.
- `PROD_MERGER`: who merges `TARGET` into `PROD`, and when (question 3).
- `RELEASE_CHECK` (with `target-prod`): a script you write under `<STATE>/bin/` and test before launch. It exits 0 only inside the owner's window (question 12) and when the repo's own release rules allow it, such as no live event. Otherwise it prints why, and it fails closed when it can't check. Example: `~/.local/state/rize-automation/bin/release-window`.
- `MERGE_METHOD`: `gh api repos/<repo> --jq '.allow_merge_commit,.allow_squash_merge,.allow_rebase_merge'`; prefer `merge`.
- `TITLE_STYLE`: "Conventional Commit" when `git log --oneline -30 origin/<TARGET>` uses it, else "short imperative".
- `PR_LABELS`: "no labels", or with labels (question 13) "with the lane's label (`<label>` for <lane>, …); use no other labels". Create missing labels with `gh label create` before launch, with neutral descriptions that never mention agents or automation, and label the flow's open PRs. `WAITING_LABEL` (with `waiting-label`): its name.
- `OPEN_PR_LIMIT`: question 14.
- `PROD_GATE_EXCEPTION`: with `deps-to-prod`, ", or it is a {{DEP_BOT}} PR that Dependency updates has cleared for `{{PROD}}`"; otherwise empty.

Coordinator:

- `THREAD_TITLE`: "{{PROJECT}} automation coordinator". `THREAD_ID`, `SCHEDULE_ID`: `pending` until launch.
- `ROOT`, `ROOT_BRANCH`: the project root checkout (first `git worktree list` entry, and the T3 project with that root in `t3_project_list`) and its branch.
- `STATE`: absolute `~/.local/state/<repo-name>-automation`.
- `SCHEDULED_PROMPT`: `Run the {{PROJECT}} automation coordinator: read {{STATE}}/PLAYBOOK.md and follow it.`
- `WORKTREE_ROOT`: the folder holding this project's T3 checkouts (from `git worktree list`).
- `LOCK`: first the lock other coordinators on this machine use (`grep -h 'heavy.lock' ~/.local/state/*/PLAYBOOK.md`), so heavy runs never overlap across projects; else the project's own; else `{{STATE}}/heavy.lock`.

Delegates: copy the settings of the coordinators already on this machine (`grep -h -i -A6 'delegates:' ~/.local/state/*/PLAYBOOK.md`), else `opus-sol`'s defaults; confirm with `orchestrator_capabilities`, and ask only when unavailable.

- `DELEGATE_PROVIDER`, `DELEGATE_OPTIONS` (speed: the default service tier unless the owner asks otherwise).
- `REVIEW_MODEL`, `IMPL_MODEL`: finders and reviewers; implementers.
- `REVIEW_EFFORT`, `IMPL_EFFORT`: the full option with the provider's name for it, e.g. `reasoningEffort: xhigh` for Codex or `effort: high` for Claude.

Commands and scope:

- `INSTALL`: the project's documented install for a fresh checkout, e.g. `pnpm install --frozen-lockfile --prefer-offline`, `npm ci`, `uv sync --frozen`. If the project forbids installs, use the command its docs give for reusing an install.
- `CHECKS`: the build, typecheck, lint and format commands from package scripts, task runner and CI, each in backticks, with filters that leave out `EXCLUDED`; never a full test suite (owner, 2026-12-08). Each must exist on `origin/<TARGET>`.
- `FOCUSED_TESTS`: how to run chosen test files with at most 2 workers, e.g. `` `pnpm --filter <package> exec vitest run <files> --maxWorkers=2` ``, plus any generation step the tests need first.
- `VERIFY`: how to run the local app, as a name: the project's verification skill (`` `verify-x` ``) or "the README's local run (`<command>`)". Prefer serving a production build over development servers: it uses far less memory and gives realistic timings. When that run would clash with shared services or with another delegate's run (fixed ports, its own database containers), write `<STATE>/bin/<repo-name>-local up|down|status` instead. It gives each checkout its own database on the shared containers, free ports and a run file, runs one app at a time on fixed ports, reuses builds of the same commit from its own capped cache, and `down` is safe to run twice. Its build counts as the build check. Test it end to end before launch. Example: `~/.local/state/rize-automation/bin/rize-local`.
- `SCOPE`: what the flow may change, e.g. "the whole repo" or "the web app only, `apps/web` and `packages/*`", plus the project's own never-touch rules (live instances, owner accounts, outgoing messages).
- `EXCLUDED`, `EXCLUDED_CHECKS`: paths out of scope (question 6) and, for `deps-excluded`, their check commands.
- `PROD_ACCESS`: question 11. Default: "Delegates never get production credentials, consoles or deploy commands; production changes only through merges that its deploy pipeline ships." With read-only access: "Delegates may read production logs and metrics only through `<read-only account>`; they never change production."
- `SENSITIVE_AREAS`: areas needing the owner, from the code and its docs: default "permissions, roles, tenant isolation, login, sessions, two-factor or payments".
- `CONFIG_PATHS`: "`.github/`, deploy or environment config" plus the project's own (Wrangler, Docker, Terraform…).
- `MEM_GB`: 6, or 4 on machines under 16 GB.
- `SHARED_CACHES`: e.g. "the pnpm store".
- `NEVER_DELETE`: the local data folder (except what Local data allows), the archive folder, other projects' data, and anything the project's docs protect.
- `ARCHIVE`, `ARCHIVE_MOUNT`: `<mount>/t3-artifacts/<repo-name>` and its mount point.

Language and evidence:

- `LANGUAGE`: question 4; discover locales from the i18n config (base locale).
- `DIRECTION_NOTE`: ", right to left" for RTL languages, else empty.
- `LANGUAGE_EXTRA`: languages the repo's own instructions require, e.g. " User-facing changes are then also checked in English, as `apps/web/AGENTS.md` requires."; else empty.
- `SCREENSHOT_LANGUAGE`, `BUGS_LANGUAGE`: ", in {{LANGUAGE}}" with `language`, else empty.
- `DESKTOP_WIDTH`, `MOBILE_WIDTH`: "1440 px", "390 px" unless the app targets other sizes.

Lanes:

- `LANE_LIST`: chosen lanes in backticks.
- `PERF_FOCUS`: what to measure for this stack, e.g. "database reads per request, payload size, render and load time, bundle size" or, for a service, "latency, queries per request, memory".
- `GUARD_SOURCES`: the convention docs (`AGENTS.md` files, contributor docs, project maps) and the cleanup skills that exist here, at least `ai-slop-cleanup`.
- `GUARD_CHECKS`: existing structure tests or lint configs a rule could extend.
- `BUGS_FOCUS`: the app's roles plus "empty and error states, and narrow widths". `BUGS_NEARBY`: e.g. "roles, narrow width".

Dependency bot (only with `lane:deps`):

- `DEP_BOT`: "Dependabot" or "Renovate", from `.github/dependabot.yml`, `renovate.json` and recent bot PRs. `DEP_BOT_LOGIN`: every bot login that opens them, in backticks (`app/dependabot`, `app/renovate`).
- `DEP_BOT_REBASE`: how to ask it to rebase: a `@dependabot rebase` comment, or Renovate's rebase checkbox.
- `DEP_BOT_BASE`: the branch its PRs target. Dependabot security updates always target the default branch, whatever `target-branch` says.
- `DEPS_PROD_DATE`: the date the owner allowed `PROD` merges.

Local data (only with `local-data`): read the data script and the repo's rules about it before filling these.

- `DATA_SOURCE`, `DATA_DIR`: what is copied and where it lives.
- `DATA_PRIVACY`: e.g. "It holds real client records that are not anonymized."
- `DATA_AUTH_DATE`: the date the owner allowed refreshes.
- `DATA_MAX_AGE`: default "7 days". `DATA_WINDOW`: quiet hours when the refresh slows a shared environment, e.g. ", then only between 18:00 and 03:00 UTC", else empty.
- `DATA_REFRESH`: the exact commands, including a temporary checkout and its removal when the root checkout can't run them, and how credentials are read without printing them.
- `DATA_CLEANUP`: which old copies and caches to delete and when, and the process names that mean a copy is in use (skip cleanup while they run).
- `LOCAL_DATA_EXCEPTION`: " and the local data refresh" with `local-data`, else empty.

Staging (only with `staging`):

- `STAGING_URL`, `STAGING_DATE`: the environment's address; the date the owner asked for it.
- `STAGING_HOW`: how a PR's build reaches staging without merging while users stay on `TARGET`, e.g. "`<STATE>/bin/staging-version` uploads the PR's CI build to the staging Worker at 0% of traffic; only requests with the version override header reach it." or "CI posts a preview URL on each PR; staging runs `TARGET`."
- `STAGING_OPEN`, `STAGING_CLOSE` (with `staging-window`): commands you write under `<STATE>/bin/` and test end to end before launch: open refuses a PR behind `TARGET` or with a migration, confirms a request reached the PR's version, and records `coordinator/staging-window.json`; close restores the single `TARGET` version and is safe to run twice. Example: `~/.local/state/ihajj-automation/bin/staging-version`.
- `STAGING_REACH`: how each browser session reaches its version, e.g. "open each with `--headers '<override header JSON>'` so every request reaches it." or "the base at `STAGING_URL`, the head at the PR's preview URL."
- `STAGING_LOGIN` (with `staging-login`): the credentials file the repo's `AGENTS.md` names; never invent a path. If the docs name none, ask the owner where it lives and offer a PR adding it to `AGENTS.md`. If the file is missing, create it with empty values (mode 600) and ask for them with `request_secret`.
- `STAGING_DATA_NOTE`: " It holds real people's records: take no screenshots." when it does, else empty.
- `STAGING_EXCEPTION`: " and the staging commands" with `staging-window`, else empty.

## Owner questions

Ask with the recommended option first, its description naming what you
discovered.

1. Branch: which branch does all automated work land on?
2. Lanes (multi-select): bugs, performance, guardrails, dependency updates.
3. Production (only with `prod-branch`): who merges `TARGET` into `PROD`, and when?
4. Dependency bot (only with `lane:deps` and a bot): merge its updates into `TARGET` only, or (when it targets `PROD`) into both, where each `PROD` merge deploys at once?
5. Main users' language (only with several locales).
6. Parts of the repo the flow must never touch ("none" first, then discovered apps and packages); with `lane:deps`, whether bot updates should still be checked there.
7. Local data (only when a script copies real data): may the coordinator refresh it — no, only when missing, or weekly — always deleting old copies?
8. Schedule: every hour (recommended), every 2 hours, or daily.
9. Open PRs the flow must leave alone (open PRs as options; "none" first).
10. Staging (only when discovery finds a deployed environment that can serve a PR's build without merging): measure every performance PR there before it merges?
11. Production access (only when the owner offers credentials or discovery finds them): "none" first, then read-only logs and metrics through a read-only account. Say that delegates run unattended and merge on their own, so a console, root, `terraform apply` or deploy access lets one bad step take production down.
12. Release window (only with `target-prod`): which hours may it merge, and how does it know the repo's own release rules allow it (live events, traffic peaks)?
13. Labels: none, or a label per lane (reuse the repo's own, such as `bug`) plus one on PRs waiting for the owner, with names the owner picks?
14. Open PR limit: how many of the flow's PRs may be open at once, so they merge before they pile up and conflict? Recommend about one day's merges (one release window with `target-prod`), 6 when unknown.
