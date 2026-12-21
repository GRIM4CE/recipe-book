# Definition of ready

What a ticket in the Recipe Book (`REC`) team must hold before it is built. The "Shared skills" table in [`CLAUDE.md`](../CLAUDE.md) names this file, so `plan-tickets`, the `junior-engineer` agent and the `small-change` skill read it instead of their own lists. Record [0003](../docs/adr/0003-definition-of-ready-and-small-changes.md) says why it exists.

A ticket takes one of two paths to Ready. The small-change check decides which one; nobody chooses by hand. "When planning a ticket" in `CLAUDE.md` gives the order of the steps.

## Sections

A ticket has these sections, in this order:

1. **Why**
2. **Done when**
3. **Proof**
4. **Not doing**
5. **Sources**

## Full checklist

A ticket that is not stamped as a small change is ready when all of these hold. If one fails, say which, and leave the ticket in Backlog.

From `plan-tickets`:

- **Why** names who it is for, the family or the owner, and what they get. "Cleanup" is a reason when it says what gets easier.
- Every line of **Done when** can be checked. "Looks better" and "works" cannot.
- A changed screen says what it shows at each of the **Widths**: phone 390 × 844 and laptop 1280 × 800.
- It fits in one pull request.
- Nothing in it is undecided.

For this app:

- **Proof** lists the screens and states the gallery and the walkthrough must show, at both **Widths**, or says `none: no screen changes`.
- Every new or changed piece of text on a screen is given word for word, in English and in French.
- A changed screen says what it does in each state the change touches: signed out and signed in, a filter with results and with none, a recipe with and without a photo, a form with an error.
- A schema or API change names its tables, columns or routes, and says what `applySchema()` does to a database that already has rows.
- A schema or API change is not in the same ticket as a redesign.
- A ticket that records what people do names each thing recorded, and who can see it.
- Each line of **Done when** names the check that proves it: `npm test` for the API, `npm test --prefix web` for the web app's logic, or a look at the screen on the **Seeded server**. There are no end-to-end tests yet, so a line asks for one only if the ticket adds Playwright.
- A new dependency, environment variable, secret or outside service is named, with what it is for.
- A decision that is costly to undo names the record it adds to `docs/adr/`, or the accepted record it follows.
- **Sources** lists the specs in `docs/superpowers/specs/` and the records in `docs/adr/` that cover the area, or says `none`.
- The ticket holds none of the details "Private details" in `CLAUDE.md` keeps out. Its title and description are sent to TypeSafe by the small-change check.
- Blocking relations to other tickets are set in Linear.
- The owner has approved it.

## Small changes

A ticket the `small-change` skill calls `small` skips the `junior-engineer` review. It is ready when all of these hold:

- **Done when** says exactly what changes: for wording, the old and new text in English and in French; for a package, its name and the version; for a look, the element, the property and the new value.
- **Not doing** names what stays as it is, such as the screens and the behavior next to the change.
- It fits in one pull request.
- **Proof** lists the screens to show, or says `none: no screen changes`.
- The ticket holds none of the details "Private details" in `CLAUDE.md` keeps out.
- The owner has approved it.

If one of these fails, fix the ticket and run the check again, or give it the full checklist.

### The stamp

When the check says `small` and the short checklist holds, post this comment on the ticket, filled in from the skill's output, then move the ticket to Todo:

```markdown
Small change: approved

- Model: <model>
- Kinds: <every kind that matched>
- Answers:
  - copy_only: <probability>
  - dependency_only: <probability>
  - style_only: <probability>
  - changes_behavior: <probability>
  - changes_sign_in: <probability>
  - changes_stored_data: <probability>
  - changes_outside_calls: <probability>
  - changes_deployment: <probability>
  - leaves_choice_open: <probability>
```

List every answer in the output, under the names it gives. If the skill adds or renames a question, its output wins over this list.

An edit to a stamped ticket's title or description voids the stamp. Run the check again on the saved text and post a new stamp, or take the full checklist.
