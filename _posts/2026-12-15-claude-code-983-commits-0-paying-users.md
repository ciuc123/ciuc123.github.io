---
layout: post
title: "983 Commits With Claude Code and 0 Paying Users"
description: "Eight weeks building a Next.js and Claude app alone with Claude Code: 983 commits, 307 merged PRs, 0 invitations sent, 0 paying users. What went wrong."
date: 2026-12-15
tags: [claude-code, ai, nextjs, side-project]
series: claude-code-team
series_part: 1
tldr:
  - "From October 8 to December 2, 2026 my side project got 983 commits on its main development branch (677 without merges) and 307 merged pull requests, with Claude Code writing most of the code."
  - "On November 13 I bet on 5 people paying €9 a month by December 15. The rule to invite 5 developers a workday never started: 0 invitations went out, and 265 commits did."
  - "My own weekly log for the first week of the bet: 0 people invited, 10 hours on code. Under 'what worked' I wrote 'having fun coding'; under 'what didn't', 'talking to people'."
  - "An AI agent makes building nearly free, so it makes avoiding the hard, human part nearly free too. The bottleneck moved from code to outreach and I didn't move with it."
  - "On December 9 I froze the product: fixes, security and data duties only. It stays live and free as my own job-search tool and as a portfolio piece."
faq:
  - q: "Can Claude Code build a whole SaaS for a solo developer?"
    a: "It built most of mine: a Next.js app with Postgres, auth, billing, AI features, emails, GDPR tooling, deploy scripts and over a hundred test files in eight weeks. What it could not do was find users. Code stopped being the constraint early; selling did not get any easier."
  - q: "Why did the side project get no paying users?"
    a: "Because nobody was asked. The plan was five personal invitations each workday, gated on finishing the legal pages first. The legal pages needed decisions only I could make, so they waited, while features kept shipping. Zero invitations means the experiment never ran, so it says nothing about demand."
  - q: "What should a solo developer using AI agents do differently?"
    a: "Put the human tasks first and give them the same visibility as code. Track invitations sent per day next to commits per day, stop building on a fixed date, and make the gate before talking to people as small as possible. An agent will always offer another feature; it will never send the message for you."
---

In eight weeks of evenings, Claude Code and I shipped **983 commits and 307 merged pull requests** to Job Radar, a Next.js and Claude app that ranks remote developer jobs for each person. On December 9 I froze it with **0 paying users**. Not because people said no: **nobody was asked**. The plan was to invite five developers a workday from November 13; the invitations never started, and 265 more commits did. This series is what I'd keep and what went wrong, starting with the most expensive lesson.

## What did eight weeks with Claude Code produce?

A working product, more complete than anything I'd have built alone in that time. From the repository, October 8 to December 2, 2026:

| | Count |
|---|---|
| Commits on the development branch | 983 (677 without merges) |
| Pull requests merged | 307 |
| Database migrations | 47 |
| Unit test files | 107, plus integration tests against a local Postgres |
| TypeScript in `src`, `app` and `components` | about 34,000 lines |

It does real things: it reads ten public job feeds twice a day, scores every job against each person's profile with rules, emails a daily digest, runs an optional Claude fit analysis on a job, writes a CV for one job without inventing facts, and has GDPR export and erasure. It runs on free tiers, which is its own story: [the Vercel Hobby CPU series](/series/vercel-hobby-cpu/).

I put in around ten hours a week, mostly evenings. Claude Code wrote most of the code; I wrote the plans, reviewed the changes and made the decisions. The git history can't show that split: its commits carry my name.

## What was the bet, and how did it end?

On November 13 I wrote it down as a bet with a kill rule:

- **Goal:** 5 people paying €9 a month for Pro by December 15.
- **Channel:** my LinkedIn network. Five personal invitations to PHP and Laravel developers each workday, logged in a tracker.
- **Building stops on November 26**; the hours go to getting users.
- **Kill rule:** fewer than 5 paying means Job Radar stays free as a showcase and gets no more features.

It ended on December 9, a week early, because the answer was already clear:

| | Result |
|---|---|
| Invitations sent | 0 (the tracker has its header row and nothing else) |
| Paying users | 0 |
| Commits from November 13 to the freeze | 265 |
| People who signed up | 2 (one of them applied for a job through it) |

## Why did zero invitations go out?

Because the first invitation waited on a gate, and the gate needed me. Before inviting anyone I wanted the legal pages final: who the operator is (a sole trader, a company or a private person), the processor agreements, the privacy contact. Those are decisions, not code, so no agent could do them. They sat in the plan as `[Owner]` tasks while the `[AI]` tasks got done in hours.

My own log for the first week of the bet says it better than I can now:

```text
People invited: 0
Sign-ups: 1
Paying users: 0
Hours on people / hours on code: 0 / 10
What worked: having fun coding
What didn't: talking to people
Adjustment for next week: talk to people
```

The next weeks had no entries. The code had them instead.

## How does an AI agent make this worse?

It removes the friction that used to stop me. Before, a feature cost an evening, so I'd think about whether it was worth it. With Claude Code a feature costs a prompt and a review, and there is always one more that seems useful: a campaign tracker, a market report, a custom CV, a usage guard that throttles the app to stay on the free tiers.

The building stop on November 26 didn't hold either. On November 28 I allowed one exception, "work that lowers running costs or protects uptime may go ahead, run unattended by agents". It was sensible on paper: Vercel had paused the site three days earlier. **The exception grew to 85 commits in two days.**

None of that was wasted as engineering. All of it was a way to not send a message.

## What did the planning document already say?

The irony is that the warning was in the repository from the start. On October 28 I asked Claude for a strategy note, and it wrote, among other things:

> **Job Radar is better evidence of what you can build than it is a product people will pay for.** Keep it running, keep it public, and stop asking it to be the income.

And under "What I would stop doing": "Adding features 'in case someone pays'. Wait for evidence." I read it, agreed, and set up the bet anyway, which was fine. Then I didn't run the bet, which wasn't.

## What does the freeze allow?

The rules went into the project's plan on December 9, so that the next Claude session reads them before anything else:

- **Allowed:** fixes for what breaks, security fixes and dependency updates, data-protection duties, changes that cut cost or upkeep, a case study.
- **Not allowed:** new features, new infrastructure, maintenance runs.
- **The limit:** no commit unless one of the allowed reasons names it.
- **Restart only if** someone asks to pay without being asked, or a contract needs the code.

Job Radar stays live and free. Its daily digest is what I use for my own job search, and it's the most complete thing I can show a client who wants AI built into their product.

## What would I do differently?

1. **Count the human work next to the code.** Invitations per day on the same page as commits per day. A number that stays at 0 for a week is hard to ignore; a task that says "[Owner]" is easy to.
2. **Make the gate before people tiny.** Ten testers I know personally didn't need final legal pages to see a free daily digest. The perfect privacy page was a reason to wait.
3. **Stop building on a date and mean it.** An exception for "important" work is the whole budget again, because with an agent everything can be made to look important and done in an afternoon.
4. **Talk first, then build.** Ten conversations would have said in a week what eight weeks of code didn't.

The rest of this series is the part that worked: the rules file that keeps Claude Code consistent, letting it deploy to production, running agents unattended on one laptop, and putting Claude inside the product with an eval and hard rules against invented facts.

## Sources

- Job Radar's repository: git history (commits, pull requests, migrations) as of December 9, 2026, and its plan's "The freeze" section
- My own bet file and weekly log for Bet 1 (private notes, quoted above)
- [Claude Code documentation](https://code.claude.com/docs/en/overview)
- [Vercel Hobby CPU series](/series/vercel-hobby-cpu/), for the free-tier side of the same project

*The agent will always offer you another feature. It will never send the first message for you.*
