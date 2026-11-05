---
name: fan-out
description: Split a task across parallel subagents the right way - check the pieces are independent, isolate anything that writes in its own git worktree, brief each agent fully, make them block on their own background work, and verify what comes back. Use when the user says "/fan-out", "fan out subagents", "use subagents for this", "do these in parallel", or hands over several independent pieces of work at once.
---

# Fan out subagents

Subagents are worth it when a task has several independent pieces, or when a piece would flood
the main conversation with output. They are not worth it for a single command, a quick lookup, or
work where each step needs the previous result. This skill is the checklist for doing it well.

Subagents start with no memory of this conversation. Everything they need has to be in the prompt.

## Steps

1. **Decide whether to fan out.** List the pieces of work. Fan out only if at least two pieces do
   not depend on each other's output and each is more than a couple of commands. Otherwise do it
   inline. Dependent steps (A must finish before B starts) stay sequential, even if they look
   like separate tasks.

2. **Check the pieces cannot collide.**
   - Two agents must never edit the same file, branch or checkout at once. Give every agent that
     writes its own git worktree (`git worktree add /tmp/<name> <branch>`; on macOS use
     `/private/tmp/...`, since `/tmp` is a symlink) and symlink `node_modules` from the main
     checkout if tests need it.
   - Anything shared and mutable gets one owner: a dev server port, a toggle that edits tracked
     files (like a script that rewrites a config file), a database, a lock file. Name the owner in the prompts
     and give the others a different port or tell them to leave it alone.
   - Read-only agents (searching, auditing, reading logs) can share the checkout freely.

3. **Write a full brief for each agent.** Include: the goal and why it matters, exact paths and
   branch names, what is already known or ruled out, whether it may edit files, the checks it
   must run, and a cap on the report ("under 200 words"). Say which actions are off limits
   (no force-push, no pushing at all, no touching the main checkout). Terse prompts produce
   shallow work.

4. **Launch the independent agents in one message** so they run concurrently, in the background.
   Give each a short description. After launching, do not guess at results; say they are
   running and carry on with other work.

5. **Make agents commit early and block on their own work.** An agent gets no wake-up for
   background commands it starts itself, so tell it to wait for them (`TaskOutput` with
   `block=true`, repeated until the task is completed) before ending its turn. Also tell it to
   commit locally as soon as its checks pass and to report the worktree path, so that work is
   not stranded if its later commands are blocked.

6. **Verify, do not trust the summary.** When an agent reports back, check the actual result:
   `git status` and `git diff` in its worktree, re-run the key command, open the file. An
   agent's report says what it meant to do. Reconcile conflicts between agents' findings yourself.

7. **Finish the shared steps yourself.** Pushing, opening PRs, closing tickets and anything that
   other people can see belong to the main conversation, after the user has agreed. Then clean
   up: remove scratch worktrees (cd out of them first) and stop only the servers you started.

## Don't

- Don't fan out one trivial command, or steps that depend on each other.
- Don't let two agents write to the same worktree, branch, file or port.
- Don't hand an agent a vague goal ("fix the bug") without paths, constraints and a report format.
- Don't have agents push or create PRs unless the user explicitly asked for that action.
- Don't assume an agent that stopped early finished; read its worktree and its report.
- Don't kill a process you did not start. Check who owns a port first (`lsof -nP -iTCP:<port>`).
- Don't use more agents than the work needs; a handful, each with a clear piece, beats a swarm.
