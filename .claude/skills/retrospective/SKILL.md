---
name: retrospective
description: Look back on two or more Recipe (REC) tickets that were built, usually after the owner merges the last of them, or when the owner asks for a retrospective or a retro. Reads the tickets, pull requests, checks and sessions, and writes a note in this project's vault only if something is worth keeping. Not for a single ticket.
---

# Retrospective

Find what slowed the work down or let a fault through, and the one change that would help most. The `obsidian-vault` skill owns the note's frontmatter, file name and index.

- **Deciding not to write is a result.** If nothing is worth keeping, say what was checked and stop.
- **Evidence, not memory.** Every claim cites a ticket, pull request, check, commit or session.
- **Proposals, not decisions.** Change no rule, skill, record or ticket until the owner says yes.
- **Only this project's vault.** Never look in another project's retrospectives.

## Steps

1. **Scope.** List the tickets, pull requests and dates. Stop if there is only one ticket.
2. **Read.** Each ticket and its comments, each pull request with its checks and review comments, the commits that changed `CLAUDE.md`, `docs/adr/` or `.claude/`, the sessions that did the work, and earlier notes in `Retrospectives/`.
3. **Look for** a question the ticket should have answered, a failed Stickler round, a check that failed more than once, proof that missed a changed state or had to be redone, a ticket that was split or redone, a correction from the owner, and a step that cost more than it caught.
4. **Write the note**, named for what it found, with `type: retrospective` and `status: draft`:
   - **Conclusion:** the causes, and the one change that would help most.
   - **What happened:** the events in order, with evidence.
   - **What to change:** proposals, the most useful first. Removing a step counts.
   - **Not checked.**
   - **Related.**
5. **Report** the note's path and the top findings, at most three, and ask which proposals to act on.

## Where a fix goes

A fix to how this project works goes in this repository. When the owner says the same problem also happened in another project, propose the fix for the global skills or rules instead, worded so that it names no project.
