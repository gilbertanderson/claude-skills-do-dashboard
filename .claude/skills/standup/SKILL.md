---
name: standup
description: Run a daily standup check-in, scrum-style — yesterday's work, today's plan, blockers/questions, team announcements. Accepts a `verbose on` / `verbose off` flag to control length. Use when the user types /standup or asks to "do a standup", "daily check-in", or "standup update".
---

# Daily standup

Walk through the four standard daily-standup prompts, scrum-style. The user invokes this with
`/standup` for a quick daily check-in — either about themselves or to summarize on behalf of
the team/session.

## Verbosity flag

The skill accepts an optional `verbose on` / `verbose off` argument (`/standup verbose on`).
**Default is `off`.** Bare `/standup`, or any invocation without the flag, is brief.

- **`verbose off` (default) — brief.** One short line per item, 2-3 items per section. Name
  the ticket and the symptom, nothing more. No root-cause explanation, file names, function
  names, or test details — those belong in the PR. A bullet running past ~2 lines is too long.
- **`verbose on` — long form.** Multi-clause bullets are fine: root cause, the shape of the
  fix, which areas were touched, what's still outstanding. Still no headers-within-headers.

The flag controls the *standup text only*. Regardless of setting, gather context just as
thoroughly and save the same detail to memory — brevity is about what gets pasted into chat,
not about how much investigation happens or what gets persisted. Substantial technical
findings belong in their own `project` memory, not in the standup text, even in verbose mode.

If the user asks for it shorter or longer mid-session, honor that for the current draft and
treat it as the new default for the rest of the session.

## Output format

The user pastes standups into MS Teams, which does not render markdown. Hand over the draft
as a plain-text block: no `**bold**`, no `##` headers, no backticks. **Keep the emoji section
headers** (⏪ ⏩ ⏸️ 📯) — they are plain Unicode, they paste fine, and they are the visual
structure that replaces markdown formatting. Do not strip them as part of "removing markdown."

## Steps

Default to drafting the standup for the user, not asking blank questions. Before writing
anything, gather what's available from ALL of the following sources — they're
complementary, not a priority-ordered fallback chain, so check each one rather than
stopping once memory turns something up:

- **Git activity** — `git log --since=yesterday --author="$(git config user.name)"` (or since
  their last standup/session, if known) across the current repo, to infer "yesterday."
- **Session/project memory** — check the project's `MEMORY.md` and linked memory files,
  especially `project` and `feedback` entries, for in-flight work, blockers, or decisions.
  This is largely fed by `/retrospective`: a retro run at the end of a work session distills
  exactly this kind of durable, dated fact into memory, so the more consistently the user
  runs `/retrospective`, the richer this source gets. Favor the most recently-dated project
  memories — older ones may be stale or already resolved.
- **Current conversation context** — anything discussed earlier in this session about
  what's being worked on, open questions, or planned next steps.
- **Prior standups**, if the user has saved past ones somewhere (a file, a memory) — reuse
  "today" from the last standup as a starting point for "yesterday" in this one.

Combine all sources that produced anything relevant for each section — e.g. "yesterday" can
merge a git commit, a memory fact, and something the user mentioned earlier in this session
into one line, rather than picking just one source and ignoring the rest. Draft all four
answers from that combined context, then present them together as an editable draft —
not one at a time — and ask the user to confirm or correct before treating it as final. If a
section genuinely has nothing to go on (e.g. no announcements found anywhere), say so plainly
rather than inventing content, and leave it for the user to fill in.

1. ⏪ **Yesterday** — What did you work on yesterday (or your last day at work)?
2. ⏩ **Today** — What are you working on today (or planning to work on)?
3. ⏸️ **Blockers/questions** — Do you have any (unknown) blockers or open questions?
4. 📯 **Announcements** — Any team announcements (e.g. out for an appointment, PTO, meetings)?

## Notes

- This is a lightweight conversational skill — there is no app or driver to run. Once the
  user confirms the draft as final, always save it to memory as a `project` memory (dated,
  concise) without asking where to save it — don't prompt about files or Slack. Do this
  silently as part of finalizing; just note in one short line that it's saved.
- Don't over-format. A short answer per section is the goal — no headers-within-headers, no
  restating the question back at length. See the verbosity flag above for how long each
  bullet should run.
- `/standup` and `/retrospective` pair naturally: retro at end-of-day writes the memory,
  standup next morning reads it back. If memory turns up thin, it's worth suggesting the
  user run `/retrospective` more regularly rather than trying to compensate here.
