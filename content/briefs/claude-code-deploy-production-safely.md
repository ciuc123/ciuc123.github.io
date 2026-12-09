---
slug: claude-code-deploy-production-safely
status: drafting
inbox: none (series "Claude Code as My Team", part 3)
---

# Brief: Letting Claude Code deploy to production safely

**Reader:** a developer or tech lead who uses Claude Code day to day and wonders whether, and how, to let it run deploys and migrations.

**Main question:** is it safe to let Claude Code deploy to production, and how?

**Related questions:**
- Should you let an AI coding agent deploy to production?
- How do you run database migrations safely with an agent?
- What is panic mode in a deploy script?
- How do you stop the agent from deploying when you didn't ask?

**Intent:** learn

**Service it supports:** none (default CTA). Relevant to DevOps and AI-integration work.

**Unique angle / proof:** the real release script and its stages, the flags for a run without a terminal, the host check comparing Neon and Vercel (real code line), the 14-day self-expiring restore point, the dev migration inside the Vercel build that refuses other hosts, panic mode with its real banner, and what still goes wrong (merges outside the script).

**Answer in one paragraph:** Let it run one script you wrote, never improvised commands, and only when you ask. The script checks its own preconditions (right commit, right database host), makes a restore point that expires, migrates before the merge and waits until production serves the commit. A panic mode handles a broken safeguard without making skipping checks a habit.

**Sources to cite:** Claude Code settings docs, Neon branching, GitHub Actions billing, the repo's deploy scripts.

## Distribution
- [ ] LinkedIn: the draft below, link in the first comment (Andrei)
- [ ] r/devops or r/ClaudeAI, only as an answer to someone asking whether agents should deploy

## LinkedIn draft

I let Claude Code deploy to production.

It has never improvised a single command there.

The trick is boring: it runs one script I wrote, and only when I ask.

How it works on Job Radar:

- One command: deploy/deploy-prod.sh all --yes --no-interaction. "--yes" answers the prompts, "--no-interaction" makes sure nothing waits for a terminal. Neither skips a check.
- The script compares the production database host Neon reports with the one Vercel holds. If they differ, it stops.
- Before migrating it makes a database branch as a restore point, set to delete itself after 14 days, because it's a full copy of personal data.
- Migrations run before the merge. New code never meets an old schema.
- The rules file says: "If you think a deploy is due, ask the user first; never start one unasked."

And for the day a safeguard itself breaks (CI out of minutes, Docker down) there's a panic mode: checks off, migrations and health check still on, and the next normal deploy runs whatever was skipped.

The agent isn't trusted with production. The script is. The agent presses the button.

Part 3 of my series on building with Claude Code as my team. Link in the first comment.

Would you let an agent run your deploys?

#ClaudeCode #DevOps #AI #ContinuousDelivery #Postgres

**First comment:** https://ciuculescu.com/posts/2026-12-29-claude-code-deploy-production-safely/
