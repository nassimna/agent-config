---
name: catch-me-up
description: Tell Nassim what changed and what needs a decision, in this thread or across all open threads. Use when asked to "catch me up", "what did I miss", "where are we", or "what needs me". Read-only.
---

# Catch me up

Assume Nassim remembers the last message they wrote and nothing after it. Change
nothing and start nothing.

## Scope

- **This thread** (default): everything since their last message, including work
  by delegates.
- **Everything** ("on everything", "all threads"): list threads with
  `t3_thread_list` (`allProjects: true`, `settled: false`). Leave out delegate
  threads and this one. Read the last messages of every thread left: one that
  T3 calls completed can still be blocked on them. If T3 tools are missing, say
  you can only cover this thread.

Check the current state of every pull request, check, running agent, and linked
file you mention. An old message is not proof of what is true now.

## Reply

1. **What needs you.** One sentence, or "Nothing needs you." Then one bullet per
   decision: the question, your pick, what it changes for users, and the risk.
   Include actions only they can take, such as sending a file or signing in.
   Leave out optional offers and work you can finish.
2. **What happened.** One short bullet per thing they asked for: done, still
   running, failed, or not tested. Keep it under 100 words. Add screenshots the
   work already produced when the change is visible.
3. **Next.** One line on what you will do without them, if anything.

Say what changed for users. Leave out commit hashes, file paths, commands, and
test counts unless they need one to decide. Call each thing by a name they would
recognize.

For everything, group the decisions by project, most urgent first, then give each
remaining thread one line instead of the 100-word limit. Use each thread's `link`
exactly as T3 gives it. Name threads you couldn't read.

Adapted from [pstack's ketchup](https://github.com/cursor/plugins/tree/main/pstack/skills/ketchup)
by Lauren Tan (MIT).
