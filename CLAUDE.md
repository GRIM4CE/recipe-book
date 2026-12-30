# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.

---

## Project conventions

The above are general behavioral rules. Project-specific operational conventions — pull requests, commits, branch naming, git rules, dependencies, testing, safety, and commands — live in [`.claude/conventions.md`](.claude/conventions.md). Read that file when a task touches any of those areas.

---

## Private details

This repository is public, and so is everything in its tickets' pull requests. Keep these out of tracked files, and out of ticket, commit and pull request text:

- The family's names, usernames and email addresses, including the Cognito accounts and `ADMIN_USERNAMES`
- The deployed URLs (Amplify app, Lambda Function URL), the Turso database URL, bucket names and AWS account ids
- Keys, tokens and secrets of any kind
- Local paths and vault paths, and links into the owner's Linear workspace

Production holds the family's own recipes and photos, and once usage is measured, data about the people using the app. A screenshot, video or export of production data never goes into a pull request, a ticket or the vault. The main checkout's `data/` may hold the owner's own recipes too; proof is made on a freshly seeded database (see "Review media").

Before committing, search the staged diff for these. If one slipped into a commit that is not pushed, fix it and amend. If it is pushed, stop and ask the owner.

## How work moves

Record `docs/adr/0001-ticketed-agent-workflow.md` has the reasoning.

1. **Plan.** Work starts as a ticket in the Recipe Book (`REC`) team in Linear, through the `plan-tickets` skill. Write no code until the owner approves the ticket. A fix the owner asks for directly in chat needs no ticket.
2. **Build, check and review.** The `deliver-ticket` skill takes one ready ticket to an open pull request, with the `stickler` agent as reviewer and the `pr-writer` agent opening it.
3. **Show it.** A ticket that changes a screen carries proof: a screenshot gallery (`create-screenshot-gallery`) and a video walkthrough (`record-video-walkthrough`), both driven by Playwright.
4. **Merge.** Only the owner merges into `main`, except Dependabot's npm minor and patch updates, which `ci.yml` merges once the checks pass (`docs/adr/0004-dependabot-auto-merge.md`). `.claude/settings.json` refuses the plain commands for it.

Commit, push and open a pull request only when the owner asks. Asking for a ticket to be delivered is that ask.

### Done means

- Every check command under "Review" passes, locally and on GitHub.
- A changed screen was looked at in a browser at phone (390 × 844) and laptop (1280 × 800) width, and has its gallery and walkthrough.
- A decision that is costly to undo has a record in `docs/adr/`.
- The report says which checks ran, and what was not checked.

### Review media

Proof is made on invented data: a worktree's own `data/`, filled by `npm run seed`, which writes only sample recipes. Never on the main checkout's `data/` and never on production.

Everything for one ticket goes in the main checkout's ignored `tmp/reviews/<ticket id>/`, so it outlives the worktree. From a worktree, the main checkout is `"$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")"`. Touch nothing else there.

| Skill                       | Saves                                                           | Where                                  |
| --------------------------- | --------------------------------------------------------------- | -------------------------------------- |
| `create-screenshot-gallery` | Annotated screenshots of the changed screens, with a note       | `tmp/reviews/<ticket id>/screenshots/` |
| `record-video-walkthrough`  | A video of about a minute, cut from the change's Playwright run | `tmp/reviews/<ticket id>/recordings/`  |

Show only the work at hand: each saved shot or clip shows something the ticket added, changed or removed. Scratch scripts and check shots stay in the worktree's `tmp/`.

### Notes

Plans, research and lessons go in the project's Obsidian vault (the owner's second brain), through the owner's global `obsidian-vault`, `log-improvement` and `retrospective` skills. Decisions go in `docs/adr/`. `CLAUDE.local.md`, which Git ignores, says where the vault is and links the Linear team. Never write either into a tracked file. The specs and plans in `docs/superpowers/` are from before this workflow; leave them as they are and write new ones in the vault.

That vault is the only one this project may open. Never read, search or change another project's vault; ask the owner to bring over what is needed.

Global skills name no project. A rule starts here, and moves to them only when a second project needs it too and the owner says yes.

A cloud session has no vault and may have no Linear connection. Say what could not be read or written, and put a note meant for the vault in the report.

### Scratch space

`tmp/` is ignored by Git, so each worktree has its own. Put scratch notes, Playwright scripts and throwaway output there, never in tracked folders.

## Shared skills

The owner's global skills are the same in every project and read what differs from this table. If one is missing (a cloud session has none of them), say so rather than writing a copy here. Where a row differs from a skill's own text, the row wins. This project's own skill is `verify`.

| Name | This project |
| --- | --- |
| **Linear team** | Recipe Book (`REC`), and no other team |
| **New issues** | Through `plan-tickets`, in the `REC` team, once the owner approves: Todo when ready to build, otherwise Backlog |
| **Planning skill** | `plan-tickets` |
| **Audience** | The family, who cook from the app on their phones, and the owner who runs it |
| **Branch names** | `rec-<number>-<short-name>` |
| **Install** | `npm ci`, `npm ci --prefix web`, then `npm run seed` |
| **Wording only** | A diff that changes nothing but words on a page or in Markdown |
| **After a merge** | Confirm the deployed app shows the change, or ask the owner to. Amplify deploys the web app on every merge; `deploy-api.yml` deploys the API only when `src/`, `template.yaml` or the root package files change. A ticket that deploys nothing needs no check |
| **Work log** | The ticket comments `deliver-ticket` writes: what blocked or changed the work, a failed Stickler round, and the pull request opening |
| **Process files** | `CLAUDE.md`, `.claude/`, `.mcp.json`, `docs/adr/` |
| **Decisions folder** | `docs/adr/` |
| **Pull request base** | `main` |
| **Review folder** | `tmp/reviews/<issue id>/` in the main checkout |
| **Review page** | None |
| **Seeded server** | `npm run seed`, then `npm run all`; open the URL Vite prints. Stop any other recipe-book dev server first: the API port, 4181, is fixed, so the pages would show another checkout's data. For a clean start, stop the servers, delete the worktree's `data/recipe-book.db` and seed again |
| **End-to-end tests** | None yet. Playwright is not a dependency, so the gallery and walkthrough skills stop until a ticket adds it and updates this row. Check with `npm ls @playwright/test`: `npx playwright --version` downloads a copy and answers even when it is missing |
| **Widths** | Phone 390 × 844 and laptop 1280 × 800. Phone comes first, because the family reads recipes on their phones: record a walkthrough at phone width, and add a laptop clip only when the change looks different there |
| **Callout color** | Violet, `#7B2FF7`. The category cards already use pink |
| **Definition of ready** | `.claude/definition-of-ready.md` |
| **Small changes** | "Small changes" in `.claude/definition-of-ready.md`: the small-change checklist and the stamp |
| **TypeSafe key** | `TYPESAFE_API_KEY` in the environment, from the owner's global Claude settings. No file in this repository holds it, so run the check without `--key-file` |

When planning a ticket:

- Read the older specs in `docs/superpowers/specs/` where they cover the area.
- Split anything that mixes a schema or API change with a redesign.
- Add a "Proof" section after "Done when": the screens and states the gallery and the walkthrough must show, at both **Widths**, or `none: no screen changes`. A ticket without it is not ready.
- A schema or API change names its tables, columns or routes. A ticket that records what people do names each thing recorded, and who can see it.
- Once the owner approves the list, save each ticket in Backlog. Both checks below read the ticket as saved in Linear.
- Run the `small-change` skill first on each saved ticket. If it says `small` and the ticket meets "Small changes" in the **Definition of ready**, post the stamp and move the ticket to Todo.
- Otherwise the ticket takes the full checklist. Give it to a fresh `junior-engineer` agent, and after every revision give it to another fresh one, until one says Ready. Then move the ticket to Todo.
- A revision that changes what gets built goes back to the owner first. After an edit to a stamped ticket, run the small-change check again.

When delivering a ticket:

- Once Stickler passes a commit, make the proof the ticket asks for on that commit: `create-screenshot-gallery`, then `record-video-walkthrough`. Open every picture before it leaves the machine, and leave out any that shows a private detail.
- Open the pull request through the `pr-writer` agent. Give it the ticket id, the checks, Stickler's verdict, the choices made, and where the gallery and walkthrough are, for the owner to attach by hand.

For a shot or a clip:

- Use only a worktree's seeded recipes and invented names, as "Review media" says.
- Routes are hashes, such as `#/recipes/<id>`, `#/new` and `#/categories`. The `verify` skill has the sign-in steps.
- The app renders in the browser, so wait for the recipe cards (`a.card`) or the screen's own content.
- Cover the states the change touches: signed out and signed in, English and French, a filter with results and with none, a recipe with and without a photo, a form with an error.

## Review

The `stickler` agent reads this section. In a ticket, "Done when" holds the acceptance criteria and the requirements, "Not doing" is what is out of scope, and "Proof" lists what the gallery and walkthrough must show.

Check commands, all four on every diff. There is no linter:

- `npm run typecheck`
- `npm test`
- `npm test --prefix web`
- `npm run build --prefix web`

Checks of this project's own:

- The rules under "Gotchas" in `.claude/conventions.md` still hold: `src/lambda.ts` imports `@libsql/client/web`, CORS is set in Express only, the db client is injected into `createApp()`, and local dev needs no AWS credentials.
- A schema change is applied by `applySchema()` without breaking a database that already has data.
- No private detail is in the diff, as "Private details" says. Anything that records what people do in the app stores no more than the ticket names.
- Stickler looks at each changed screen itself, on the **Seeded server** and at both **Widths**. Seeding writes the worktree's ignored `data/`, which is allowed. The `verify` skill says how to drive the app.
