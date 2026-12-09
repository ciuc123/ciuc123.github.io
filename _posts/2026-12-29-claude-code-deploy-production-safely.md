---
layout: post
title: "Letting Claude Code Deploy to Production Safely"
description: "Claude Code deploys my Next.js app to production with one script: tests, a 14-day restore point, migrations before the merge, host checks and a panic mode."
date: 2026-12-29
tags: [claude-code, devops, deployment, postgres]
series: claude-code-team
series_part: 3
tldr:
  - "Claude Code runs exactly one command to release: `deploy/deploy-prod.sh all --yes --no-interaction`. It never splits it into steps, and it never starts a deploy unless I ask in that turn."
  - "`--yes` answers the script's prompts and `--no-interaction` makes sure nothing waits for a terminal, but the preflight still runs: a clean tree equal to the remote branch, and the production database host checked against what Vercel holds."
  - "Before migrating, the script makes a Neon branch of production as a restore point that deletes itself after 14 days, because it is a full copy of personal data."
  - "Migrations run before the merge, so new code never meets an old schema. The dev database is migrated by the Vercel build itself, which refuses any host but the dev one."
  - "A panic mode turns the checks off when a safeguard itself is broken, logs it, and makes the next normal deploy run the skipped checks."
faq:
  - q: "Should you let an AI coding agent deploy to production?"
    a: "Only through a script that you wrote and reviewed, that checks its own preconditions, and that the agent may run only when you ask. Then the agent is pressing a button you built, not improvising commands. Mine is allowed two deploy scripts in its permission settings and nothing else that touches production."
  - q: "How do you run database migrations safely with an agent?"
    a: "Migrate before the code that needs the new schema goes live, make a restore point first, verify the migration count afterwards, and split destructive changes over two releases. The agent never runs a migration command against production by itself; the deploy script does it after its host checks pass."
  - q: "What is panic mode in a deploy script?"
    a: "A flag that turns off the checks that can block a release, for the day a safeguard itself is broken: CI out of minutes, Docker down, a scan that fails for reasons unrelated to the code. Migrations, the merge, the build wait and a health check stay on, and the next normal deploy runs what was skipped."
---

Claude Code deploys Job Radar to production, and I'm comfortable with it, because **it doesn't improvise**: it runs one script I wrote, with two flags that stop it from waiting on a terminal, only when I ask. The script checks that it's on the right commit and the right database, makes a restore point that deletes itself after 14 days, migrates before the merge and waits until production serves the new commit. Here is what it does, the rules around it and the panic mode I added for the day a safeguard breaks.

This is part 3 of the series. [Part 2](/posts/2026-12-22-claude-md-rules-tests-enforce/) was about `CLAUDE.md` rules backed by tests.

## What does the agent actually run?

One command, from a clean `development` checkout equal to the remote:

```bash
git checkout development && git pull --ff-only
deploy/deploy-prod.sh all --yes --no-interaction
```

`all` runs three stages in order:

1. **check**: tools present, clean tree, `HEAD` equal to `origin/development`, the production database host checked (below), then the unit tests and the integration tests against a local Postgres in Docker.
2. **migrate**: a restore point, the production migrations, a check that the number of applied migrations equals the number of files in `drizzle/`.
3. **release**: a pull request from `development` into `main`, its GitHub checks, the merge (on Vercel the merge is the deploy), then a wait until `/api/health` on production reports the new commit.

The rule in `CLAUDE.md` is blunt about splitting it: "Do not split it into check / migrate / release." An agent that runs the stages by hand can skip one without noticing. The script can't.

## Why `--yes --no-interaction`?

Because Claude Code has no terminal to type into. The script asks before every production step, which is right for me and a hang for the agent. So:

- `--yes` answers every prompt "yes" and passes `--yes` on to the production migration;
- `--no-interaction` makes sure nothing reads the terminal or waits for Enter (it sets `CI=1`, turns off git and `gh` prompts, and sleeps where it would have said "press Enter"); a prompt `--yes` didn't answer fails instead of hanging.

Neither flag skips a check. The release waits for Vercel for several minutes, longer than a foreground command may run, so the agent starts it in the background and reads the result when it ends.

## What stops it from deploying when I didn't ask?

Two things. The permission settings allow the two deploy scripts and `gh pr merge`, and nothing else that reaches production. And `CLAUDE.md` says when to use them:

> If you think a deploy is due, ask the user first; never start one unasked.

The permission makes the deploy possible without a prompt each time; the rule makes it something I asked for. When a deploy needs a decision (a new secret, a migration that drops data), the agent writes the steps and stops.

## How does it know it's migrating the right database?

It compares two independent answers. Production's Neon project is named in a repository variable. The script asks Neon for that project's connection host, asks Vercel for the host of the `DATABASE_URL` it holds for Production (run from an empty folder, so a local `.env` can't answer instead), and compares the endpoint ids. If they differ, it stops:

```bash
[ "$(endpoint_of "$vercel_host")" = "$(endpoint_of "$neon_host")" ] || die "Vercel Production DATABASE_URL host is $vercel_host, but PROD_NEON_PROJECT ($(neon_project)) is $neon_host: fix the one that is wrong first (docs/DATABASE.md)."
```

That check matters since November 27, when production moved to another Neon project to stay inside the free transfer quota. After a move like that, the Vercel setting, the GitHub secret and the repository variable all have to change, and the check refuses to migrate until they agree.

The dev database works the other way round: a merge into `development` migrates it from inside the Vercel build. That script refuses any host that isn't the dev database, whatever the environment says, and a failed migration fails the build, so Vercel keeps serving the previous one.

## What is the restore point?

A Neon branch of production, made just before the migrations, named for the release and set to expire:

```bash
expires="$(date -u -d '+14 days' +%Y-%m-%dT%H:%M:%SZ)"
neonctl branches create --name "$restore" --project-id "$(neon_project)" --expires-at "$expires"
```

A branch is a full copy of production, personal data included, so it must not live forever. After a good release I can delete it at once with `deploy/deploy-prod.sh cleanup <branch>`; if I forget, Neon deletes it after 14 days. Destructive migrations take two releases: first the code stops using the column, then a later release drops it.

## What is panic mode for?

For the day a safeguard is what blocks a fix. On November 28 the account's 2,000 free GitHub Actions minutes for the month reached 90%, and other things can break the same way: Docker not starting, a security scan failing for reasons that have nothing to do with the change. I asked for a way to ship anyway that wouldn't become a habit.

`--panic` turns off the static checks, the unit and integration tests, the wait for the pull request's GitHub checks and the dev security scan. It keeps the git and database preflight, **migrations before the merge**, the merge, the wait for the Vercel build and one health check that production serves the new commit. Every panic run prints this, adds a line to a git-ignored log, and the next normal deploy prints that log before its checks and clears it only once they pass:

```text
!! PANIC MODE: production release
   skipped: static checks, unit + integration tests, PR checks, security scan, standby refresh.
   kept: migrations, merge, build wait, health check. Run the full checks once things are calm: deploy/deploy-dev.sh test
```

The agent uses it only when I ask for it by name.

## What runs where, and why on my laptop?

The repository is private, so GitHub Actions minutes cost money past the free 2,000 a month. The slow, secret-dependent work runs on my machine inside the deploy scripts: integration tests, format, lint, type checks, an unused-code check, `npm audit` and gitleaks. GitHub keeps the checks on the release pull request into `main` and a weekly security scan. The smoke tests against production run in a GitHub workflow on every fifth production commit, because each run cost Vercel CPU on a plan with 4 hours a month.

## What went wrong?

- **Merges outside the scripts skip everything.** A pull request merged in GitHub's interface, or by Dependabot, ran none of the local tests. There is a documented checklist for that case, and nothing enforces it.
- **The release got long.** By late November the script also refreshed a standby copy on a second cloud. Since the freeze, that part is on its way out.

<!-- TODO(owner): if you have it, the number of production releases the script made in total (24 from November 6 to November 27 is the figure in the CPU notes). -->

## Sources

- [Claude Code settings and permissions](https://code.claude.com/docs/en/settings)
- [Neon: branching](https://neon.com/docs/concepts/branch-your-backend)
- [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- Job Radar's repository: `deploy/deploy-prod.sh`, `deploy/lib.sh`, `scripts/vercel-migrate.mjs`, `docs/DEPLOY_PROD.md`

*An agent that runs your script is a pair of hands. An agent that writes the commands as it goes is a second opinion on production.*
