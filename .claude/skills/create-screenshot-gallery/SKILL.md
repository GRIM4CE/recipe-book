---
name: create-screenshot-gallery
description: Use when the owner asks for a screenshot gallery of a recipe book change, a branch, a pull request or a Linear ticket (REC-12), and from deliver-ticket when a ticket changes a screen. Drives the local app on seeded sample recipes with Playwright through every screen and state the ticket changes, takes annotated phone and laptop screenshots, and saves them with a gallery note in tmp/reviews/<ticket id>/screenshots/ of the main checkout. Not for a video (use record-video-walkthrough) or for screenshots a test asserts on.
---

# Create screenshot gallery

Shows the owner, in pictures, what one ticket did to the app. The output is a set of PNGs and one gallery note in `tmp/reviews/<ticket id>/screenshots/` of the main checkout, every file name starting with the ticket id. "Review media" in `CLAUDE.md` says how to find the main checkout, called `<main>` below.

It is evidence for review. It does not replace the end-to-end tests.

## Gotchas

- **Invented data only.** Shoot the worktree's own dev server (`npm run all`) on the worktree's own `data/`, filled by `npm run seed` with sample recipes. Never the main checkout's `data/`, which may hold the owner's own recipes, and never production. If the worktree's `data/recipe-book.db` holds anything but seeded recipes, delete it and reseed.
- **A shot that does not show the change is not in the gallery.** A screen shot only to confirm it did not change, a second shot of a state already shown, and a step walked only to reach the change go to the worktree's `tmp/screenshots/checks/`, never to `<main>`. Name them in one line under `## Checked, not shown`.
- **The script is scratch.** Write it in the worktree's `tmp/screenshots/` and never commit it. Don't change the tracked Playwright configuration or the tests for it.
- **One dev server at a time.** The API port, 4181, is fixed and Vite's proxy points at it. Stop any other recipe-book dev server before starting the worktree's, or the shots show another checkout's data.
- **Wait for the data.** The app is a client-rendered SPA. Wait for the recipe cards (`a.card`) or the screen's own content, and for `document.fonts.ready`, before you interact or shoot.
- **Routes are hashes.** Go to `#/recipes/<id>`, `#/new`, `#/categories` directly. Writes need the dev sign-in: `#/login`, any name in `.login-form input`, submit, then wait for `a[href="#/new"]`. Use an invented name.
- **The data moves.** A write in one shot shows in the next. Delete `data/recipe-book.db` in the worktree, reseed and restart the servers before a run, so every run starts from the same recipes.
- **Annotations are removed before the next shot.** Inject, shoot, remove.
- **Callout labels never cover what they point at.** A numbered badge on the box's top-left corner, the text in a legend bar along the bottom of the viewport. Move the legend to the top when the change sits at the bottom.
- **Callouts are violet, `#7B2FF7`.** The category cards already use orange, red, pink, blue and green.
- **Screenshot paths are absolute.** `page.screenshot` resolves from the working directory, not the config.
- **Shots are found by name.** Don't rename a shot after writing the note.

## 1. Work out what changed

1. **Find the ticket id.** From the request, else the branch name (`rec-12-…` → `REC-12`). If neither gives one, ask.
2. **Read the ticket**: its Done when, its Proof section and any mockup it points to.
3. **Read the diff**: `git fetch`, then `git diff --stat origin/main...HEAD` and the page and component files it touches.
4. **List the shots**, one line each, in the order a person would meet them: the screen, the state, and what the callouts point at. Cover every state the ticket added or changed: signed out and signed in, English and French, a search or category filter with results and with none, a recipe with and without a photo, a form with an error. Shoot at phone (390 × 844) first, since the family reads recipes on their phones in the kitchen, and at laptop (1280 × 800) when the change shows there too.

If the change shows nothing in a browser, say so and stop.

## 2. Write and run the script

1. `npx playwright --version` must answer from the repository. If Playwright is not installed, stop and tell the owner; adding a package is the owner's decision.
2. Run `npm run seed`, start `npm run all` in this worktree, and use the web URL Vite prints.
3. Write `tmp/screenshots/playwright.config.ts` as a standalone config: no `webServer`, `testDir` its own folder, `outputDir: "results"`, `workers: 1`, `use.baseURL` the dev server, `deviceScaleFactor: 2`.
4. Write `tmp/screenshots/<ticket id in lower case>.spec.ts`. One test, one `test.step` per shot. Set the viewport per shot.
5. Save each gallery shot straight into `<main>/tmp/reviews/<ticket id>/screenshots/`, named `<ticket id> <two-digit order> <Short title> <phone|laptop>.png`, for example `REC-12 03 Dessert filter phone.png`. Keep `# ^ [ ] | : / \` out of titles.
6. Run it: `npx playwright test --config tmp/screenshots/playwright.config.ts --reporter line`.
7. Open every PNG and look at it. Retake any where a callout covers something, the page hadn't finished loading, the screen doesn't show the change, or anything private is in frame.

### The overlay

```ts
import type { Locator, Page } from "@playwright/test";

type Callout = { target: Locator; text: string };

async function annotate(page: Page, callouts: Callout[]): Promise<void> {
  const boxes = [];
  for (const callout of callouts) {
    const box = await callout.target.boundingBox();
    if (box === null) throw new Error(`Nothing to annotate for "${callout.text}"`);
    boxes.push({ ...box, text: callout.text });
  }
  await page.evaluate((boxes) => {
    const color = "#7B2FF7";
    const layer = document.createElement("div");
    layer.dataset.galleryAnnotation = "";
    layer.style.cssText = "position:absolute;inset:0 auto auto 0;z-index:2147483647;pointer-events:none;";
    const legend = document.createElement("ol");
    legend.style.cssText = `position:fixed;left:0;right:0;bottom:0;margin:0;padding:8px 12px;list-style:none;
      background:rgba(255,255,255,.96);border-top:2px solid ${color};font:500 13px/18px sans-serif;color:#20262B;`;
    boxes.forEach((box, index) => {
      const left = box.x + window.scrollX - 4;
      const top = box.y + window.scrollY - 4;
      const outline = document.createElement("div");
      outline.style.cssText = `position:absolute;left:${left}px;top:${top}px;width:${box.width + 8}px;
        height:${box.height + 8}px;border:2px solid ${color};border-radius:6px;`;
      const badge = document.createElement("div");
      badge.textContent = String(index + 1);
      badge.style.cssText = `position:absolute;left:${left - 9}px;top:${top - 9}px;min-width:18px;height:18px;
        border-radius:9px;background:${color};color:#fff;font:700 11px/18px sans-serif;text-align:center;`;
      const line = document.createElement("li");
      line.textContent = `${index + 1}. ${box.text}`;
      layer.append(outline, badge);
      legend.append(line);
    });
    layer.append(legend);
    document.body.append(layer);
  }, boxes);
}

async function clearAnnotations(page: Page): Promise<void> {
  await page.evaluate(() => {
    for (const node of document.querySelectorAll("[data-gallery-annotation]")) node.remove();
  });
}
```

One to three callouts a shot, one sentence each. A whole new screen needs none.

## 3. Write the gallery note

1. **One gallery per ticket.** Delete PNGs from an earlier run that this run did not replace. Leave other tickets' folders alone.
2. **Write `<main>/tmp/reviews/<ticket id>/screenshots/<ticket id> screenshot gallery.md`.** A `#` heading, then one or two sentences: what the ticket changed, the commit, and that the recipes are seeded samples. One `##` heading per screen, phone and laptop shots side by side, each image linked in angle brackets with its callouts listed under it:

   ```markdown
   ## Recipe grid

   ![Dessert filter, phone](<REC-12 03 Dessert filter phone.png>)

   1. Only Dessert cards remain.
   ```

   End with `## Not shown` (each Proof item you could not show, and why), `## Checked, not shown` (one line, or left out), and a link to `../recordings/<ticket id> video walkthrough.md` if there is one.
3. **Check it.** Every linked file exists, and every PNG is linked once.

## 4. Report

In a few lines: the note's absolute path, the shot count at each width, the commit, each Proof item you could not show, and the screens you checked and left out. The scratch script and `results/` in the worktree may be deleted.
