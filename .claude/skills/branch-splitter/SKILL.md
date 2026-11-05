---
name: branch-splitter
description: Split a branch's commits into separate, task-focused branches when it accumulated unrelated work alongside its actual ticket scope — one branch per feature/story/bug, following Feature-Driven Development. Use when the user says "/branch-splitter", "cherry pick and break up my branch", "split this branch by ticket", "these commits should be on another branch", or wants commits grouped onto independent branches for separate review/merge. Also covers trimming a branch that already has an open PR without rewriting its history.
---

# Branch splitter

Branches routinely pick up unrelated work alongside their actual ticket — a docs tweak, a
flaky-test fix, a one-line config change — because it was convenient to commit while already
on that branch. This skill pulls that unrelated work out into its own branches, each
cherry-picked off the base branch, so it can be reviewed and merged independently of the
original ticket's work.

**The organizing principle is Feature-Driven Development: one branch = one feature, story, or
bug — never a mix.** Grouping commits by what they ship, not by file type or by "whatever
happened to be convenient to commit at the time," is the discipline. If the repo already
maintains a feature-driven changelog or similar convention, this mirrors that same discipline
one level earlier, at the branch.

**This is judgment-heavy, not mechanical.** Grouping commits by task, naming branches, and
deciding push scope are all decisions the user should confirm, not ones to infer silently.
Ask before executing; don't guess and present a fait accompli.

## Steps

1. **Establish scope.** Confirm the base branch (default `master`/`main`; check
   `git symbolic-ref refs/remotes/origin/HEAD` if unsure) and list commits unique to the
   current branch, oldest first: `git log <base>..HEAD --reverse --oneline`.

2. **Get the actual task definition for each target grouping — don't infer feature/story/bug
   boundaries from commit messages alone.** In order of preference:
   - If an Atlassian/Jira (or other issue-tracker) MCP integration is connected this session
     (check `ToolSearch` / available tools rather than assuming), look up each ticket by
     number to pull its title, description, and acceptance criteria.
   - Otherwise, ask the user to paste the relevant ticket/story/bug details directly. Either
     way, this is what "one feature" actually means for grouping purposes — commit messages
     are a clue, not the source of truth, since a commit's message reflects what the author
     wrote in the moment, not necessarily which ticket it belongs to.
   - If the user hasn't named tickets for some of the work (e.g. an ad-hoc fix with no ticket
     yet), that's fine — group by what the commit itself describes and use a placeholder
     branch name, per step 5.

3. **Understand every commit before proposing groups.** For each one, run
   `git show --stat --format="%H %s%n%b" <sha>` to read its full message and files touched.
   While reading, watch for:
   - **Dependency chains** — does a later commit edit a file a candidate-different-group
     commit created or substantially reshaped? If so, they must land on the same branch, in
     original order (the later commit's diff assumes the earlier one's tree state).
   - **File overlaps across candidate groups** — touching the same file isn't automatically a
     conflict. Diff each commit's hunks (`git show <sha> -- <file>`) to see whether they touch
     the same lines or just the same file; non-overlapping hunks cherry-pick/auto-merge cleanly
     onto separate branches.
   - Whether the base branch is current (`git log <base>..origin/<base> --oneline` should be
     empty) before branching off it.
   - **What each commit actually ships** — a feature or user-visible fix, vs. infra/chore/
     pipeline/docs plumbing with no user-visible effect. This classification is what drives
     the grouping in the next step, not just "these files feel related."

4. **Propose groupings around features/stories/bugs, and confirm before touching git state.**
   Each group should be one shippable, independently-reviewable unit — if a candidate group
   actually bundles two unrelated features (or a feature plus an incidental chore), split it
   further rather than keeping it convenient-but-mixed. Ask the user (AskUserQuestion if
   there's real ambiguity):
   - Which commits group into which feature/story/bug — state your recommended grouping with
     reasoning, don't just ask open-ended.
   - Branch names — offer placeholders if no ticket number exists yet, otherwise ask for the
     real one. Prefix by what the group actually is (`feat/`, `fix/`, `chore/`, `docs/`,
     `test/`) so the branch name itself signals the classification from step 3.
   - Branch strategy — new branches off the base, leaving the source branch **untouched** as a
     safety net (default/safe), vs. resetting/repurposing the source branch directly.
   - Push scope — local only, push branches, or push + open PRs.

5. **Execute one branch at a time, sequentially.** `git checkout`/`cherry-pick` share one
   working tree — never run these in parallel across groups.
   - `git checkout -b <name> <base>`
   - `git cherry-pick <sha1> <sha2> ...` in original chronological order for that group.
   - If a cherry-pick reports a real conflict (not just an "Auto-merging <file>" message —
     check for actual conflict markers / a non-zero exit needing `--continue`), **stop and
     surface it** rather than guessing a resolution. A pick that stops with no conflict
     markers because the commit became empty is a different case; see the `--skip` bullet in
     "Safety net and scratch worktrees".
   - Verify: `git log --oneline <base>..HEAD` matches the expected commit set exactly, and
     `git status --short` is clean (a pre-existing untracked file unrelated to the split is
     fine — don't mistake it for cherry-pick fallout).
   - Push if authorized: `git push -u origin <name>`.
   - Return to the original branch before starting the next group.

6. **Confirm the source branch afterward.** Unless the user asked for cleanup as part of this
   same task, the original branch should be byte-for-byte unchanged:
   `git log --oneline <base>..HEAD` on it should still show every original commit. Cleaning it
   down to just its "real" commits (or deleting it) is a distinct, separate ask — don't fold it
   into the split itself even if it seems like the obvious next step.

7. **Common follow-ups, each its own explicit confirmation:**
   - **Folding a branch's commit into another branch**: cherry-pick the specific original
     commit(s) onto the target (not a merge commit — keeps history linear, consistent with how
     the branch was built), verify, push.
   - **Deleting a now-redundant branch**: only after its commits are confirmed to live
     elsewhere and the user has confirmed. Delete both locally (`git branch -d <name>`) and on
     origin (`git push origin --delete <name>`).

8. **Splitting a branch that already has an open PR.** When the source branch is a pushed PR
   branch and the user wants it trimmed to one ticket, don't rewrite it. Confirm each move
   with the user first, as everywhere else.
   - **Check the PR first** through your Git host's API or UI. Rewriting a PR branch loses
     review history, and many hosts protect branches: a force-push that rewrites the PR
     branch's history (`git push --force-with-lease` after a reset) may be rejected by a
     pre-receive hook. A push that only adds commits on top is accepted. Do not retry a
     rejected rewrite or look for a bypass.
   - **Preferred path**: keep the PR branch's history. After cherry-picking the moving commits
     onto the new branch (step 5), run
     `git revert --no-edit <sha-newest> ... <sha-oldest>` for those same commits on the PR
     branch, then `git push` normally. It's a plain, non-forced push the hook accepts, and the
     PR then shows only the in-scope diff.
   - **Verify the trimmed branch**: `git diff --stat <base>...HEAD` shows no files of the
     moved feature; run the targeted tests (the full vitest suite OOMs in this repo, so run
     directories) and `tsc --noEmit`.
   - If a moved commit is a test fix the remaining work still depends on, keep it on both
     branches (git merges identical commits cleanly) and say so.
   - The second branch to merge can conflict on shared files, and the revert commits can conflict
  with the new branch's copies of the same changes. Tell the user to rebase that branch onto
  `<base>` after the first one merges.

## Safety net and scratch worktrees

- Do the surgery in a scratch worktree, `git worktree add /tmp/<name>` (use `/private/tmp`
  paths on macOS), so the user's main checkout and any dev server running from it are
  untouched. A branch can be checked out in only one worktree: if the main checkout already
  has the PR branch checked out, `git worktree add <path> <branch>` fails, so use
  `git worktree add --detach <path> origin/<branch>` and push with
  `git push origin HEAD:refs/heads/<branch>`.
- Symlink `node_modules` from the main checkout into the worktree so tests run there.
- Create a local `backup/<branch>-pre-split` branch at the old tip before anything else. Before
  deleting it later, confirm the old tip is still reachable from a remote branch:
  `git merge-base --is-ancestor <backup> origin/<branch>`.
- When a later commit in a cherry-pick sequence becomes empty because an earlier one already
  added the same files, confirm with `git diff HEAD <sha> -- <file>` (empty
  output means the commit adds nothing new), then `git cherry-pick --skip`.

## Don't

- Don't infer groupings, branch names, or push scope silently — confirm with the user first;
  this restructures shared git history and is hard to walk back cleanly once pushed.
- Don't run `git checkout -b` / `cherry-pick` for multiple groups in parallel — one working
  tree, one operation at a time.
- Don't force through a real cherry-pick conflict by guessing a resolution — stop and ask.
- Don't touch the source branch (reset, rebase, delete) as an unrequested "cleanup" step —
  leaving it untouched is the safety net that makes the rest of this reversible.
- Don't push a new branch, delete a branch, or open a PR without the user having authorized
  that specific action — these are visible-to-others, harder-to-reverse operations.
- Don't assume the base branch is `master` without checking — it may be `main` or something
  else; verify or ask if ambiguous.
- Don't invent a ticket's scope, title, or acceptance criteria — pull it from the issue
  tracker if connected, or ask the user to paste it. Group by the commits' own content if no
  ticket is available yet; never fabricate one to make the grouping look more official than
  it is.
- Don't force-push a PR branch that your Git host protects — revert the moved commits instead.
- Don't delete the backup branch without the `git merge-base --is-ancestor` reachability check.
- Don't use `git rebase -i` — it needs an interactive editor; use cherry-pick/revert.
