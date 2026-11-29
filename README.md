# React dashboard: Claude Code skills

The [Claude Code](https://claude.com/claude-code) skills I built and used while developing a
React, TypeScript and MUI dashboard. They take a Figma design system through to a working
theme, icons and Storybook stories, and they keep a team's day-to-day workflow moving: tidy
ticket-sized branches, parallel work across agents, daily standups and retrospectives.

| Skill | What it does |
| --- | --- |
| `design2code` | Figma to design tokens, theme files (MUI, Tailwind, SCSS, CSS), React icon components and Storybook stories |
| `extracting-figma-tokens` | Narrower Figma token extraction (colors, fonts, spacing) into an MUI theme |
| `branch-splitter` | Splits a branch's commits into one task-focused branch per ticket |
| `fan-out` | Checklist for splitting work across parallel subagents safely |
| `standup` | Scrum-style daily check-in |
| `retrospective` | Scrum retro (went well, went wrong, improve, lessons, action items) that saves lessons to whatever memory is available |

## Using them

Copy any folder from `.claude/skills/` into your project's `.claude/skills/`, or into
`~/.claude/skills/` for every project.

The general-purpose skills are also published as installable Claude Code plugins in
[llm-skill-marketplace](https://github.com/gilbertanderson/llm-skill-marketplace), and the full
Figma pipeline lives in [design2code](https://github.com/gilbertanderson/design2code).
