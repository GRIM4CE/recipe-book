---
name: plan-tickets
description: Turn an idea or a piece of the recipe book's plan into small Linear tickets in the Recipe (REC) team, each one pull request, with what done looks like and what the family can see or do afterwards. Use when the owner asks to plan, scope, break down or ticket something for this app, or to check whether a ticket is ready to build. Creates tickets only after the owner approves them.
---

# Plan tickets

Turn one piece of work into tickets small enough to build, check and review in one sitting.

## Steps

1. **Read first.** The plan note in the project's vault (through `obsidian-vault`), the records in `docs/adr/` that touch the area, the older specs in `docs/superpowers/specs/` where they cover it, and the open tickets in the `REC` team, so nothing is planned twice.
2. **Ask what is not settled.** Offer a recommended answer.
3. **Cut the work.** One ticket is one pull request that leaves the app better on its own. Split anything that mixes a schema or API change with a redesign, or needs more than one sitting to review.
4. **Draft each ticket** in the layout below.
5. **Show the owner the list**: title, why, and what blocks it. Change it until they approve it.
6. **Create the approved tickets** in Linear, in the order they should be built, with blocking relations. Approved tickets go to Todo. Anything still open stays in Backlog.

If this session cannot reach Linear, stop after step 5 and give the owner the drafts to create.

## Ticket layout

```markdown
## Why

What is wrong or missing today, and what the family can see or do once it lands. "Cleanup" is a reason when it says what gets easier.

## Done when

- [ ] Something a person can see or a command can prove.

## Proof

The screens and states the gallery and the walkthrough must show, at phone and laptop width. Or `none: no screen changes`.

## Not doing

- The nearest thing that stays out.

## Sources

- The records, specs and anything else the work rests on. Or `none`.
```

## Ready means

A ticket is ready to build when all of these hold. If one fails, say which, and leave the ticket in Backlog.

- **Why** says what changes for the family or the owner.
- Every line of **Done when** can be checked. "Looks better" and "works" cannot.
- **Proof** names each changed screen and state, at phone and laptop width, or says none.
- A ticket that changes the schema or the API names the tables, columns or routes.
- A ticket that records what people do names each thing recorded, and who can see it.
- It fits in one pull request.
- Nothing in it is undecided.

## Public text

Tickets feed a public repository. Keep private details out of them, as "Private details" in `CLAUDE.md` says. The family's recipes, names and usage numbers, and anything from the vault, stay out.
