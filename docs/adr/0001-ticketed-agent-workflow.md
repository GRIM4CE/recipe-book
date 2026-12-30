# 0001 — Small tickets, Playwright proof, an independent review and an owner who merges

Status: Accepted. Superseded in part by [0002](0002-shared-skills-and-team-key.md): the Linear sign-in, and where the skills and the reviewing agent live; and by [0003](0003-definition-of-ready-and-small-changes.md): a definition of ready; and by [0004](0004-dependabot-auto-merge.md): Dependabot auto-merge
Recorded: 2026-12-20

## Context

Most of this app is written by directing AI agents. Features were designed
and planned in `docs/superpowers/` and built in one go, with CI on GitHub as
the only check before merge. The owner's other projects now plan in Linear,
keep notes in an Obsidian vault, prove screen changes with Playwright and have
an independent agent review the work before the owner merges it. The next work
here, measuring how the app is used, touches data about people in a public
repository, which raises the cost of a careless change.

## Decision

Use the smallest version that still puts a check at each step, the same shape
as the owner's other projects.

- **Plan.** Work starts as a ticket in the Recipe (`REC`) Linear team that
  says what changes for the family, how to tell it is done, and which screens
  its proof must show. The owner approves it before it is built.
- **Build.** One ticket, one branch (`rec-<number>-<short-name>`), one pull
  request, opened through the existing `pr-writer` agent.
- **Check.** Typecheck, both test suites and the web build run locally, then
  again on GitHub.
- **Review.** A fresh agent judges the diff against the ticket without the
  builder's account. Wording-only changes skip it.
- **Show it.** A ticket that changes a screen comes with a Playwright
  screenshot gallery and a video walkthrough, at phone and laptop width, made
  on seeded sample recipes and kept in the main checkout's ignored
  `tmp/reviews/`.
- **Merge.** Only the owner merges. `.claude/settings.json` refuses the plain
  commands for it, which guards against a slip and is not a security boundary.

Linear is reached through Linear's own MCP server with the owner's sign-in
(`.mcp.json`), as in the owner's other projects, not a team-limited key.

Notes live in this project's own Obsidian vault, and no other vault is opened
from here. The skills that read and write it are the owner's global ones and
name no project. The retrospective belongs to this project. Decisions stay
here. `CLAUDE.local.md`, ignored by Git, says where the vault is.

Left out on purpose: project branches, contracts, a fast track, a definition
of ready beyond `plan-tickets`, a local review page for galleries, and
Dependabot auto-merge. Add one only when its absence has cost something twice.

## Consequences

- A change takes a pull request, even a small one.
- `docs/superpowers/` stops growing; new plans go to the vault.
- The proof skills need `@playwright/test` and ffmpeg. Playwright is not yet a
  dependency of this repository, so they stop until a ticket adds it.
- The global vault skills, and often Linear, are missing in a cloud session.

## Code

- `CLAUDE.md`
- `.claude/conventions.md`
- `.claude/skills/plan-tickets/SKILL.md`
- `.claude/skills/deliver-ticket/SKILL.md`
- `.claude/skills/create-screenshot-gallery/SKILL.md`
- `.claude/skills/record-video-walkthrough/SKILL.md`
- `.claude/skills/retrospective/SKILL.md`
- `.claude/agents/stickler.md`
- `.claude/agents/pr-writer.md`
- `.claude/settings.json`
- `.mcp.json`
- `.worktreeinclude`
