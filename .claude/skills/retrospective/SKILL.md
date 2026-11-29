---
name: retrospective
description: Run a Scrum-style retrospective on a session or project (what went well, what went wrong, what to improve, lessons learned, action items), then save the durable lessons to whatever memory the environment has. Works for personal and work projects. Use when the user types /retrospective or asks for a retro, lessons learned, a post-mortem, "how did that go", or to "capture what we learned".
---

# Retrospective

Look back at a stretch of work the way a Scrum team runs a retro, so the next stretch goes
better. The point is change, not a recap: every finding should either be worth repeating or
lead to a concrete fix. Then keep the durable lessons where future sessions will find them.

## Arguments

All optional, in any order: `/retrospective [scope] [work|personal] [verbose on|off]`

- **scope**: what to review. Default is the current session. Can also be a project, a PR or
  branch, a date range, or a past chat ("last week's auth work").
- **work | personal**: which rules apply to what gets written (see *Work projects*). If not
  given, infer it from the repo, remote, org and topic; if it's unclear and the retro will be
  shared or saved somewhere others can see it, treat it as `work`.
- **verbose**: `off` (default) keeps each bullet to a line or two. `on` allows root cause, the
  shape of the fix and what's still outstanding.

## 1. Gather the facts first

Build the review from evidence, not from how the session felt.

- Reread the conversation: requests, decisions, corrections, what was delivered.
- Check the record where you can: commits, PRs, CI runs, deploys, tickets, files produced.
  A quick `git log`, `gh pr list` or CI check beats guessing whether something shipped. Use
  whatever tools this environment has; skip what it doesn't.
- If the history was summarized or compacted, work from the summary plus what you can
  verify, and say that part of the history is summarized.
- For a past session or project, search past chats, notes or the repo history first.

For each event, note what was asked, what happened, how many round trips it took, and
whether anything had to be redone.

## 2. Sort into the retro categories

- **What went well**: outcomes that shipped and practices worth keeping. Say why it worked
  ("comparing the port against golden files caught the bug before deploy"), not just that it did.
- **What went wrong**: failures, rework, wrong assumptions, blockers, wasted round trips,
  corrections the user had to give. Include your own mistakes plainly. Include external
  blockers (approvals, access, outages) and what they cost. A retro that only praises is useless.
- **What we can improve**: root causes behind what went wrong, plus friction that slowed
  things even when they worked. Keep asking "why did this happen?" until you reach something
  that can actually change: a missing check, an unclear handoff, a tool limit, a habit.
- **Lessons learned**: the durable takeaways, stated as rules or facts rather than story
  ("confirm the target cloud account before writing infra files").

Keep each category to the few items that matter most. Merge duplicates, drop trivia, and say
so when a category is empty rather than padding it.

## 3. Turn improvements into action items

Each action item gets:

- **What**: a concrete change small enough to do, not a wish ("be more careful").
- **Owner**: the user, Claude, or the team. Things only a person can do (account settings,
  approvals, secrets, talking to someone) are theirs.
- **When**: now, next session, or before a named milestone.

Separate what Claude can do right away from what needs a person.

## 4. Save the durable lessons

Keep only what will matter in a future session: stated or confirmed preferences, corrections
with the right approach and why, project facts not visible in the code or git history,
environment and tooling quirks, and reference pointers. Drop what the repo already records
and what only mattered to this conversation. If nothing durable came out, say so rather than
inventing memories.

Save to the first of these that exists:

1. **A memory tool or memory directory** provided by the environment (for example Claude
   Code's file-based memory under `~/.claude/projects/<project>/memory/` with its `MEMORY.md`
   index, or a `memory_*` tool on claude.ai). Follow its own format and rules. Read what's
   there first; edit an existing entry when a lesson extends or contradicts it, instead of
   adding a duplicate.
2. **The project's own docs** if the user keeps lessons there (a `CLAUDE.md`,
   `docs/retros/`, a project knowledge doc). Ask before editing a file the team shares.
3. **Nowhere**: if there's no memory available, put the lessons in the report and offer to
   write them to a file.

Save clear, explicitly stated preferences without asking. Ask about a lesson that is
ambiguous or might be a one-off. Never save secrets, credentials, or anything under
*Work projects* below.

## 5. Report back

Short enough to read on a phone:

```
## Retro: <scope>

**Goal:** what this stretch set out to do, and whether it got there.

### ✅ Went well
### ⚠️ Went wrong   (and how it got resolved, if it did)
### 🔧 Improve
### 📌 Lessons learned

### Action items
| Action | Owner | When |
|---|---|---|

**Still open:** unfinished work carrying into the next stretch.
**Memory changes:** what was saved, updated or deleted, by title (or "none").
```

Follow the user's known preferences on tone, length and format. If they want to keep or share
the retro, offer to save it as a doc or a file in the repo (`docs/retros/YYYY-MM-DD-<scope>.md`).

## Work projects

Work retros often get shared and can outlive the session, so:

- **Blameless.** Describe what happened and the process gap, not who caused it. Don't name
  coworkers in "went wrong"; roles are enough ("the reviewer", "ops").
- **No sensitive data** in the retro or in memory: no credentials, tokens, account numbers,
  customer or user data, internal hostnames or IPs, or anything classified, export-controlled
  or marked confidential. Describe it generically ("the staging account", "a customer record").
  Follow the employer's rules on where AI-generated notes may be stored; if unsure, keep the
  retro in the chat and don't save it.
- **Separate personal from team lessons.** How the user likes Claude to work goes to their
  personal memory; team process changes go in the team's retro doc, and only if they ask.

For personal projects, these limits relax except the one on secrets: still never save
credentials, keys or tokens anywhere.

## Tone

Honest, blameless and brief. Credit the user's good calls as specifically as your own. Report
mistakes without excessive apology: the fact, its cost, the fix.
