# 0002 — Shared skills from the owner's global folder, and a Linear key for this team only

Status: Accepted
Recorded: 2026-12-20

Supersedes part of [0001](0001-ticketed-agent-workflow.md).

## Context

Record 0001 gave this repository its own copies of the gallery, walkthrough
and retrospective skills and of the reviewing agent. The owner's other
projects had near-identical copies, so each fix had to be made several times.
It also reached Linear with the owner's sign-in, which can read and change
every team in the workspace, not only this project's.

## Decision

- **Shared files.** `create-screenshot-gallery`, `record-video-walkthrough`,
  `retrospective` and the `stickler` agent come from the owner's global Claude
  folder. What is particular to this project is in "Shared skills" and
  "Review" in `CLAUDE.md`, under the names those files look for.
- **Own files.** `plan-tickets` and `deliver-ticket` stay here until shared
  versions exist. `verify` and `pr-writer` are about this app and stay.
- **One Linear team.** `.mcp.json` sends `LINEAR_API_KEY`, a key limited to the
  `REC` team. Its value is kept in the project's environment in the owner's
  Claude app, never in a file here.

## Consequences

- A fix to a shared file reaches every project at once, and is made outside
  this repository.
- A cloud session or another person's checkout has none of the shared files,
  and reaches Linear only if it has its own key.
- Blocks on the owner's other vaults are machine settings, so they are in the
  ignored `.claude/settings.local.json`, not here.

## Code

- `CLAUDE.md`
- `.mcp.json`
- `.claude/skills/plan-tickets/SKILL.md`
- `.claude/skills/deliver-ticket/SKILL.md`
