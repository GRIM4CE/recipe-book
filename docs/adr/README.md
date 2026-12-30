# Architecture decision records

A decision that the code cannot show on its own (why this approach over the
obvious one, a constraint from outside the code, a trap that tidying would
spring) is recorded here.

Each record is short: Context, Decision, Consequences, and a **Code** list
naming the files the decision governs, so it can be found from the code side
with a search for the file name.

To change a decision, add a new record that supersedes the old one and mark the
old one `Superseded by NNNN`. Do not rewrite history in place.

The design specs and plans in `docs/superpowers/` predate these records and are
left as they were written.

| No. | Decision |
| --- | --- |
| [0001](0001-ticketed-agent-workflow.md) | Small tickets, Playwright proof, an independent review and an owner who merges |
| [0002](0002-shared-skills-and-team-key.md) | Shared skills from the owner's global folder, and a Linear key for this team only |
| [0003](0003-definition-of-ready-and-small-changes.md) | A definition of ready, a junior engineer review, and a short path for small changes |
| [0004](0004-dependabot-auto-merge.md) | Dependabot's npm minor and patch updates merge themselves once CI passes |
