# 0004 — Dependabot's minor and patch updates merge themselves

Status: Accepted
Recorded: 2026-12-30

Supersedes part of [0001](0001-ticketed-agent-workflow.md): the line that left
out Dependabot auto-merge, and "only the owner merges" for these updates.

## Context

Dependabot opens grouped npm updates every week. They passed CI and then sat
until the owner merged them, and several were closed unmerged when a newer one
replaced them. The owner asked for them to merge without their input.

## Decision

- **What merges.** A Dependabot npm pull request whose largest change is a
  minor or patch version, once the `check` job passes. A job in `ci.yml`
  squashes it into `main`.
- **What waits for the owner.** Major versions, GitHub Actions updates, any
  update whose checks fail, and any that a person has pushed to. The built-in
  token may not change workflow files, and CI does not exercise the deploy.
- **The deploy.** A merge made with the built-in token does not start push
  workflows, so the job starts `deploy-api.yml` itself when the root package
  files changed.
- **No extra access.** The job uses the built-in token, not a personal access
  token, and needs no branch protection or repository setting.

## Consequences

- These updates reach production with only CI, and Dependabot's seven-day
  cooldown, between them and the family.
- The cooldown does not cover security updates. Those are off in this
  repository today; if they are turned on, minor and patch ones merge without
  the wait.
- `ci` does not run again on `main` after such a merge.
- Agents still may not merge, and every other pull request is still the
  owner's to merge.

## Code

- `.github/workflows/ci.yml`
- `.github/workflows/deploy-api.yml`
- `.github/dependabot.yml`
