---
name: record-video-walkthrough
description: Use when the owner asks for a video walkthrough of a recipe book change, a branch, a pull request or a Linear ticket (REC-12), and from deliver-ticket when a ticket changes a screen. Records the change's Playwright run on seeded sample recipes with video on, slowed to watching speed, cuts it to one MP4 of about a minute that shows what changed, and saves it with a note in tmp/reviews/<ticket id>/recordings/ of the main checkout. Not for still screenshots (use create-screenshot-gallery).
---

# Record a video walkthrough

The walkthrough lets the owner watch the change in the running app: Playwright driving it, slowed down and cut to one video of about a minute, with one note, in `tmp/reviews/<ticket id>/recordings/` of the main checkout. "Review media" in `CLAUDE.md` says how to find the main checkout, called `<main>` below.

It shows each thing the owner can now see or do, once. The small states belong in `create-screenshot-gallery`.

## Gotchas

- **Invented data only.** Record against the worktree's own `npm run all` on a freshly seeded `data/`, or the end-to-end tests' own server. Never the main checkout's `data/`, which may hold the owner's own recipes, and never production. Stop any other recipe-book dev server first: the API port, 4181, is fixed.
- **Record the tests when there are tests.** When the repository has end-to-end tests that walk the changed screens, record those, as they are, through a scratch config that turns video on. Only when none walks the change, write a scratch walk-through script, and say in the note that it is a scripted walk, not a test.
- **The recording config is scratch.** Write it in the worktree's `tmp/recordings/` and never commit it. Only the finished video and note go to `<main>`.
- **Paths in a config are relative to its folder.** Set `testDir` and `outputDir` again, absolute, when extending the repository's config.
- **A failing run makes a misleading video.** Run every listed test the normal way first and say how each came out.
- **Playwright writes WebM.** Convert to MP4 (H.264, `yuv420p`, `+faststart`) so QuickTime, a phone and GitHub play it. Never save a `.webm` in the ticket folder.
- **About one minute, 90 seconds at most.** Cut loading and waiting. Cut clips shorter before dropping one.
- **Phone first.** The family reads recipes on their phones: record at 390 × 844, and add one laptop clip at 1280 × 800 only when the change looks different there.

## 1. Find the ticket and what to record

1. Take the ticket id from the request, else the branch name (`rec-12-…` → `REC-12`). If neither gives one, ask.
2. Read the ticket's Done when and Proof sections, and the diff (`git fetch`, then `git diff --name-only origin/main...HEAD`).
3. List the end-to-end tests that walk a changed screen, if any. Choose one per changed screen: the one that walks most of it. Tests that check an API response rather than the screen run without video and are listed under "Checked without video".
4. Note each Proof item that nothing walks.

If the change shows nothing in a browser, say so and stop.

## 2. Check that recording can run

- `npx playwright --version` must answer from the repository, and `ffmpeg -hide_banner -encoders | grep libx264` must list the encoder. If either is missing, stop and tell the owner; do not install them.

## 3. Record

Write `tmp/recordings/playwright.config.ts`. Extend the repository's config when recording its tests; otherwise make it standalone with `use.baseURL` set to the worktree's web URL.

```ts
import { defineConfig } from "@playwright/test";

import baseConfig from "../../playwright.config.ts";

export default defineConfig({
  ...baseConfig,
  outputDir: "./results",
  retries: 0,
  workers: 1,
  timeout: 120_000,
  use: {
    ...baseConfig.use,
    viewport: { width: 390, height: 844 },
    video: { mode: "on", size: { width: 390, height: 844 } },
    launchOptions: { slowMo: 500 },
  },
});
```

If the base config defines projects with their own `use`, override the one you record, and record one browser only.

Run only the chosen tests: `npx playwright test --config tmp/recordings/playwright.config.ts --reporter line <spec files> --grep "<title>|<title>"`.

Cut each recording to the seconds that show the change, all at one size, then join them in the order a person would meet them. To find where to cut, pull frames and look at them.

```sh
ffmpeg -hide_banner -loglevel error -y -ss <start> -t <seconds> -i <recording>.webm \
  -vf "scale=390:844:force_original_aspect_ratio=decrease,pad=390:844:(ow-iw)/2:(oh-ih)/2:color=0x101820,fps=30,setsar=1" \
  -c:v libx264 -pix_fmt yuv420p -crf 23 -preset medium -an tmp/recordings/clips/01.mp4
# clips.txt has one line for each clip, in order: file '01.mp4'
ffmpeg -hide_banner -loglevel error -y -f concat -i tmp/recordings/clips/clips.txt -c copy -movflags +faststart \
  "<main>/tmp/reviews/REC-12/recordings/REC-12 video walkthrough.mp4"
```

A laptop clip goes in a second file, `REC-12 video walkthrough laptop.mp4`, rather than being padded into the phone frame. The video is silent unless the owner asks for a voice-over.

## 4. Check the recording

A video cannot be read the way an image can, so check what can be checked:

- every chosen screen has its clip;
- a frame from the middle of each clip shows what the note says it shows;
- `ffprobe -v error -show_entries stream=codec_name,pix_fmt:format=duration <file>.mp4` reports `h264`, `yuv420p` and 90 seconds or less;
- only seeded sample recipes and invented names are on screen.

Say in the report that frames were checked and the video itself was not watched.

## 5. Write the note

`<main>/tmp/reviews/<ticket id>/recordings/<ticket id> video walkthrough.md`. If the ticket already has a walkthrough, delete its old videos and update the same note.

```markdown
# REC-12 video walkthrough

What the ticket changed, the commit recorded, the branch or pull request, whether it records end-to-end tests or a scripted walk, and that each step was slowed by 500 ms.

[REC-12 video walkthrough.mp4](<REC-12 video walkthrough.mp4>), 0:52

## 0:00 Filter the grid to Dessert

What to watch for: the one or two moments that show the change.

Test: the test's full title and spec file, or "scripted walk". Result: passed.

## Checked without video

Each test that ran but was not recorded: title, spec file and result.

## Not covered

Each Proof item nothing walks.

## Related

- [REC-12 screenshot gallery](<../screenshots/REC-12 screenshot gallery.md>)
```

State each result as it was; never present a failed run as passing.

## 6. Report

In a few lines: the note's absolute path, what was recorded and what ran without video, how each came out, the video's length, the commit, what nothing covers, and that the video was not watched. The scratch config and its output in the worktree may be deleted.
