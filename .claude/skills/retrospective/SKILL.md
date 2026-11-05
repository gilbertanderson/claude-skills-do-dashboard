---
name: retrospective
description: Run a session retrospective, scrum-style — what went well, what went wrong, what we can improve, lessons learned — then distill durable lessons (workflows, preferences, project facts, gotchas) and persist them to file-based memory. Use when the user types /retrospective or asks to "do a retro", "capture what we learned", "save this workflow", or reflect on a finished piece of work.
---

# Session retrospective

Reflect on the current session the way a scrum team runs a retro — what went well, what went
wrong, what we can improve, lessons learned — then write the durable takeaways into
persistent file-based memory so they survive across sessions. The user invokes this with
`/retrospective` whenever they want the session reviewed and its lessons captured.

## Where memory lives

Use the persistent memory directory named in your system context for this project
(the `.../memory/` path under `~/.claude/projects/<project-slug>/`). Each memory is one
file holding one fact, with this frontmatter:

```markdown
---
name: <short-kebab-case-slug>
description: <one-line summary — used to decide relevance during recall>
metadata:
  type: user | feedback | project | reference
---

<the fact. For feedback/project, follow with **Why:** and **How to apply:** lines.
Link related memories with [[their-name]].>
```

Types: `user` (who the user is — role, expertise, preferences), `feedback` (how I should
work — corrections and confirmed approaches, with the why), `project` (ongoing work, goals,
constraints not derivable from code/git; convert relative dates to absolute), `reference`
(pointers to URLs, dashboards, tickets).

`MEMORY.md` is the index loaded each session: one line per memory
(`- [Title](file.md) — hook`), never put memory content there.

## Steps

1. **Review the session through the four scrum-retro categories.** Look back over what
   actually happened this session and sort it:
   - **What went well** — approaches, commands, or decisions that worked cleanly and are
     worth repeating.
   - **What went wrong** — mistakes, failed attempts, or corrections the user had to give.
   - **What we can improve** — friction points or awkward workflows that weren't outright
     wrong but could go smoother next time.
   - **Lessons learned** — the durable takeaway distilled from the three categories above,
     stated as a rule or fact rather than a narrative.
   Focus on the real trajectory — tasks completed, decisions made, corrections given,
   workflows followed, commands that worked or didn't, gotchas and environment quirks
   discovered — not a generic summary.

2. **Distill durable lessons.** Keep only what will matter in a *future* session. Good
   candidates:
   - Workflow preferences the user stated or implied ("push directly to main until >3
     contributors", "always run tests before pushing").
   - Corrections — where I did something the user changed; record the correct approach + why.
   - Project facts not visible in code or git (goals, constraints, ownership, deadlines).
   - Environment/tooling quirks (e.g. cwd doesn't persist between Bash calls, use `git -C`).
   - Reference pointers (repo URLs, dashboards, IDs).

   Drop anything the repo already records (code structure, past fixes, git history,
   CLAUDE.md) or that only mattered to this one conversation.

3. **Dedup before writing.** Read `MEMORY.md` and skim existing memory files. If a lesson
   extends or contradicts an existing memory, **edit that file** instead of creating a
   duplicate. Delete memories that this session proved wrong.

4. **Write each lesson** as its own file with correct frontmatter and type. For `feedback`
   and `project`, always include **Why:** and **How to apply:** lines. Link related
   memories with `[[name]]`.

5. **Update `MEMORY.md`** — add a one-line pointer for each new memory; fix lines for any
   edited/removed ones. Create `MEMORY.md` if it doesn't exist.

6. **Report back** to the user as a scrum retro, in five short parts:
   - **What went well**
   - **What went wrong** (and how it got resolved, if it did)
   - **What we can improve**
   - **Lessons learned** — the durable takeaways, stated as rules/facts, independent of
     whether each one ended up persisted to memory.
   - **Memory changes** — a short bullet list of what you saved/updated/deleted (by title),
     so they can see the retro's memory output at a glance.
   Keep every section tight — a few bullets each, not paragraphs. It's fine for a category to
   be empty ("nothing went wrong this session") — say so rather than padding it.

## Notes

- If the session produced nothing durable, say so plainly rather than inventing memories.
- Don't ask permission to save obvious, clearly-stated preferences — just capture them and
  report. Only ask the user if a candidate lesson is ambiguous or might be a one-off.
- Prefer many small single-fact files over one large file; that keeps recall precise.
