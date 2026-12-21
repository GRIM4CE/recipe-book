# 0003 — A definition of ready, a junior engineer review, and a short path for small changes

Status: Accepted
Recorded: 2026-12-21

Supersedes part of [0001](0001-ticketed-agent-workflow.md): the line that left
out a definition of ready beyond `plan-tickets`. Adds to the shared files in
[0002](0002-shared-skills-and-team-key.md).

## Context

Record 0001 left out a definition of ready beyond `plan-tickets` until its
absence cost something twice. The owner has since added two shared pieces to
the global Claude folder. The `junior-engineer` agent reads a drafted ticket as
the engineer who will build it, with nothing but the ticket and the
repository. The `small-change` skill asks TypeSafe's Jev nine yes-or-no
questions about a ticket, and a rule in code decides whether the ticket is
small enough to skip that review. Both stop unless this project names its own
checklist, and neither borrows another project's.

## Decision

- **One checklist.** `.claude/definition-of-ready.md` is what a ticket must
  hold before it is built. It starts from `plan-tickets`' "Ready means" and
  adds what this app's records and conventions ask for. "Shared skills" in
  `CLAUDE.md` names it.
- **Two paths.** Each ticket is saved in Backlog once the owner approves the
  list, and the small-change check runs on the saved text first. A `small`
  ticket meets the short checklist, gets a stamp comment and moves to Todo. Any
  other ticket goes to a fresh `junior-engineer` agent after every revision,
  until one says Ready.
- **The rule is the skill's.** As recorded here: model `jev-1.14.0`, a kind
  counts at 0.7 or higher, a risk clears at 0.3 or lower. A change to the
  kinds, risks, thresholds or model is the owner's decision, made in the
  skill and noted here.
- **The key.** `TYPESAFE_API_KEY` comes from the owner's global Claude
  settings, so every checkout and worktree on this machine has it and no file
  here holds it. `.env.example` says so. Without it, or when the call fails,
  every ticket takes the full checklist.

## Consequences

- A ticket's title and description go to TypeSafe, an outside service, so
  the "Private details" rule in `CLAUDE.md` now also protects that call.
- Tickets reach Linear in Backlog before they are reviewed, and reach Todo
  only when Ready.
- A cloud session has neither shared piece nor the key. It cannot call a
  ticket small, and says the review did not run.

## Code

- `.claude/definition-of-ready.md`
- `CLAUDE.md`
- `.env.example`
