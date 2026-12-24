---
name: verify
description: Test a change or an existing flow in the real running app, reusing saved start and sign-in notes for the project. Use when asked to verify, try or test something in the app, or when a finished change needs proof from the running app. For a second agent's verdict on a risky change, use independent-verification.
---

# Verify

Prove that a change, or a flow Nassim names, works the way a user would see it.
Tests and type checks alone don't count.

## 1. Find how this project runs

Use the first that exists:

1. The project's own verification skill, such as `verify-<app>`. Follow it and
   skip steps 2 and 5.
2. Saved notes at `~/.local/state/verify/<owner>-<repo>.md`, named from the
   `origin` remote. Every worktree and agent on this machine shares them.
3. The README, runbook, and package scripts. Work out the rest from the code.

Notes describe an earlier build. If a step fails, find out why and correct it.

## 2. Start it

If the app uses shared services such as Postgres or Redis, follow
`developer-workflow`'s environment gate. Before testing, confirm that the running
app is this checkout and that its data is local or made for testing.

## 3. Use it like a user

Start from the normal entry point, do what the request is about, then reload and
check the result is still there. For UI, check desktop and phone width, in the
app's main language and in Arabic when it has it. Include an error or empty state
only when the change touches it.

If a click does nothing right after a cold start, wait and try once more before
calling it a bug. If the flow fails, fix it when the task allows changes, then
repeat this step.

## 4. Capture proof

Save screenshots or command output outside the repository, with a before image
when the old version is easy to show. Look at each image before using it.

## 5. Save what you learned

Write only what you ran successfully, in under 40 lines. Correct old lines in
place. Never save a password or token; say where it is kept.

```markdown
# <owner>/<repo>
Last worked: <date>, commit <sha>
- Needs: <tool versions and paths the default shell lacks>
- Start: <commands, in order>
- Ready when: <what you see>, at <URL>
- Sign in: <account>, and where its password or code comes from
- Test data: <how to get it>
- Stop: <command>
- Watch out: <problem and its fix>
```

## 6. Stop and report

Stop what you started and confirm the ports are free. Report what you tested, the
result with its proof, and what you didn't test.
