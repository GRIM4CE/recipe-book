---
name: deliver-ticket
description: Build one ready Linear ticket from the Recipe (REC) team through to an open pull request - branch, build, checks, Playwright proof (screenshot gallery and video walkthrough) for any changed screen, an independent review by the stickler agent, then the pull request through pr-writer. Use when the owner asks to build, deliver, pick up or work on a REC ticket. Never merges.
---

# Deliver a ticket

One ticket, one branch, one pull request. The owner asking for a ticket to be delivered is the yes to commit, push and open that pull request. The owner merges.

## Steps

1. **Check it is ready.** Read the ticket and hold it against "Ready means" in the `plan-tickets` skill. If it fails, say what is missing and stop. Stop too if a ticket blocking it is not Done.
2. **Start clean.** Fetch. Work in a worktree on a new branch from `origin/main`, named `rec-<number>-<short-name>`. Run `npm ci` and `npm ci --prefix web`, then `npm run seed` so the worktree's own `data/` holds sample recipes. Move the ticket to In Progress.
3. **Build what the ticket says**, and nothing else. A small choice is yours: make it and list it in the pull request. If the ticket is wrong, or needs a fact, a package or a service it does not name, ask the owner. Put the answer in the ticket's description before going on.
4. **Check it.** Run everything in "Done means" in `CLAUDE.md`. For a changed screen, open it in a browser at phone and laptop width; the `verify` skill says how.
5. **Commit, then review.** Start a fresh `stickler` agent with the ticket id, the worktree path and `origin/main`, and nothing about how the build went. Fix what it finds and start a new one. After three failed rounds, stop and ask the owner.
   - **Wording only:** skip this step when the diff changes nothing but words on a page or in Markdown. Say so in the pull request.
6. **Make the proof** for each screen in the ticket's **Proof** section, on the commit Stickler passed: `create-screenshot-gallery`, then `record-video-walkthrough`. Skip it when Proof says none. Open every picture before it leaves the machine; leave out any that shows a private detail.
7. **Push and open the pull request** into `main` through the `pr-writer` agent, and move the ticket to In Review. Give it:
   - the ticket id, and what changed and why,
   - the gallery's shots: where they are, for the owner to attach by hand,
   - the walkthrough's folder, `tmp/reviews/<ticket id>/recordings/`,
   - which checks ran and how they came out, and what was not checked,
   - Stickler's verdict and rounds, or "Wording only",
   - the choices made along the way,
   - what is worth the owner's eye.
8. **See the GitHub checks through.** If one fails, fix it and repeat steps 4 to 6 for the new commit. Then hand over. Never merge.

## After the owner merges

1. Confirm the deployed app shows the change, or ask the owner to, then move the ticket to Done. Amplify deploys the web app on every merge; `deploy-api.yml` deploys the API only when `src/`, `template.yaml` or the root package files change. A ticket that changes nothing there goes straight to Done.
2. **Keep what was learned.** A small problem goes through `log-improvement`. After two or more related tickets, run `retrospective`.

## The ticket's log

Comment on the ticket only when something blocked or changed the work, when Stickler fails it, and when the pull request opens. Three lines at most. No private details.
