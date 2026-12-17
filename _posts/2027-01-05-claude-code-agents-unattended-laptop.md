---
layout: post
title: "Unattended Claude Code Agents Froze My Laptop"
description: "Five parallel Claude Code agents froze my laptop and lost their work. The rules I run unattended batches by now: three agents, light worktrees, one final PR."
date: 2027-01-05
tags: [claude-code, ai, devops, wsl]
series: claude-code-team
series_part: 4
tldr:
  - "On November 14, 2026 five Claude Code agents running at once, each with its own `npm ci`, builds and tests, froze my Windows laptop under WSL. The session died and their uncommitted work was lost."
  - "Since then: at most 3 background agents at a time, no `next build`, dev server or Playwright inside an agent's worktree, and each agent on its own local test database."
  - "Two days later a crash during a visual test run was most likely memory, not agents: 35 orphaned PhpStorm MCP server processes held 13 GB, and Windows' commit charge stood at 42.7 of 47.8 GB at rest."
  - "A batch starts with its tasks written into the plan and committed; agents commit on their own branches and never push; the main session cherry-picks, runs the full checks once and opens one PR."
  - "The PR has a fixed shape: Summary, Checks run, Smoke checks per task, and Needs the owner. The last part is where the decisions go that an unattended batch must not make."
faq:
  - q: "How many Claude Code agents can run at once on a laptop?"
    a: "It depends on what each agent runs, not on Claude Code. On my 16 GB laptop with WSL capped at 5 GB, five agents each installing packages, building and testing froze the machine. Three light agents, with builds and browser tests kept to the main session, have run without trouble since."
  - q: "How do you review work from unattended agents?"
    a: "Make them produce reviewable units: one task per commit, roughly 50 to 500 changed lines, each task written in the plan before any code, the tick in the task's last commit. Then a single PR lists each task with its commits, the checks that ran, and how to confirm the change by hand after deploying."
  - q: "What should an unattended agent never do on its own?"
    a: "Push, merge, add secrets, change environments or make product decisions. Mine commit on a branch and stop. Anything that needs the owner, such as a secret, a vendor setting or a production step, is prepared and listed at the end of the PR instead of being done or asked mid-batch."
---

Five Claude Code agents running in parallel **froze my laptop on November 14**, and their uncommitted work went with the session. The fix wasn't a bigger machine but rules about what an agent may run: **at most three at a time**, no builds or browser tests in their worktrees, each on its own test database, and every batch ending in **one pull request with a fixed shape** I can review in the morning. Here is how an unattended batch runs now, and what went wrong on the way.

This is part 4 of the series. [Part 3](/posts/2026-12-29-claude-code-deploy-production-safely/) covered letting Claude Code deploy to production.

## What happened on November 14?

I had handed over a batch of tasks and started five background agents, one per task. Each one did what a careful developer would: `npm ci` in its own git worktree, a build, the test suite. Five of those at once on one laptop was too much. Windows froze, the session died, and the work the agents hadn't committed was lost.

The machine matters here: 15.8 GB of RAM, WSL capped at 5 GB, an Intel UHD and a GTX 1650 Ti. Five Node installs and five Next.js builds don't fit in that, whoever starts them.

## What are the rules now?

They're in a section of `CLAUDE.md` called "Unattended use", written the same day:

- **At most 3 background agents at a time**, the main session not counted. The rest wait in a queue.
- **Ask everything up front**, then work without questions until each task is committed. Decisions that can't wait go in the final report.
- **Keep each agent light**: one `npm ci` per worktree; no `next build`, `npm run dev` or Playwright in agent worktrees; no copying `.env` into them; delete any `.next` folder an agent creates.
- **Each agent gets its own local test database** (`jobradar_test_<task>`), and integration tests run with `--test-concurrency=1`.
- **Only one agent adds migrations** per batch, so their numbers don't clash.
- **The main session does the browser work** (visual tests, screenshots), one run at a time, after merging the agents' commits.

The first rule gets the attention, but the third does most of the work. An agent that only edits files and runs unit tests per file is cheap. An agent that builds is not.

## Was it always the agents?

No, and that's worth knowing before blaming them. On November 16 Windows crashed with a blue screen about two seconds into a `next build` inside my visual test run, before any browser started. The next day, with nothing running, Windows' commit charge was **42.7 of 47.8 GB**. Most of it was **35 `phpstorm64.exe stdioMcpServer` processes holding 13 GB**: MCP servers started from WSL by an IDE's agent integration and left running after their parent ended.

A heavy build on top of nearly full memory is the likely trigger. I couldn't prove it: reading the crash dump needs admin rights I didn't use. The practical rule that came out of it is to check the commit charge and orphaned MCP processes before any heavy local run.

## How does a batch start?

With the plan, not with code. Before anything else, the batch's tasks go into `PLAN.md` as one line each and that commit is made first:

```markdown
- [ ] **A lighter cold start** [AI] Why: … Do: … Impact: …
```

Agents work only from those lines. A new idea found on the way becomes a new line, not a silent extra change. A task that's dropped stays unticked with one line on why. This is what makes a batch reviewable: the plan says what was asked, and the diff can be read against it.

## What does a good commit from an agent look like?

The rules are specific because "small commits" means nothing to an agent:

- **One coherent change** that passes the checks of the files it touches: not a 10-line fragment that only makes sense with the next one, not a 10,000-line drop.
- **Roughly 50 to 500 changed lines.** Generated files (lockfile, migration, snapshot) don't count; a mechanical change (rename, format) goes in a commit of its own whatever its size.
- **Every ticked task has at least one commit of its own, and no commit spans two tasks.** The tick goes in the task's last commit.
- **Agents commit on their own branch and never push.** The main session cherry-picks, runs the full checks once and opens one PR.

## What does the final PR look like?

Four parts, always in the same order, so I know where to look:

1. **Summary**: what changed and why, one line per ticked task with its commits, and what was left open and why.
2. **Checks run**: the commands and their results.
3. **Smoke checks**: per task, how I confirm it after the deploy to dev: the page or command, what to do, what I should see, or "no visible change, covered by" a named test.
4. **Needs the owner**: the secrets, decisions and production steps the batch prepared but didn't do.

The PR goes into `development`. It is never merged without me.

## What went wrong anyway?

- **Agents finished things I should have stopped.** The batch of November 28 ran under an exception for cost and uptime work, and the exception grew to 85 commits in two days ([part 1](/posts/2026-12-15-claude-code-983-commits-0-paying-users/) has the rest). Every commit followed the rules. The rules just didn't include "is this worth doing now?".
- **Shared accounts collide.** The signed-in smoke tests write to one test account and some assert exact counts. Two runs at once, from two Claude sessions for example, corrupt each other and fail in confusing ways. Now a lock file per account makes the second run exit at once and name the first: "wait instead of bypassing it".
- **Worktrees pile up.** They live under `.claude/worktrees/`, ignored by the linter, and are removed with `git worktree remove` once their commits are merged. That step is easy to forget.

<!-- TODO(owner): if you want, one line on how often you ran unattended batches and how long a typical one took. -->

## Sources

- [Claude Code: common workflows (git worktrees, parallel sessions)](https://code.claude.com/docs/en/common-workflows)
- [Claude Code: best practices](https://code.claude.com/docs/en/best-practices)
- [git worktree](https://git-scm.com/docs/git-worktree)
- Job Radar's repository: `CLAUDE.md` ("Unattended use"), `smoke/account-lock.ts`, `PLAN.md`; my notes on the November 14 freeze and the November 16 crash

*Three agents I can review beat five I have to restart.*
