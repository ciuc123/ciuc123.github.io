---
slug: claude-code-agents-unattended-laptop
status: drafting
inbox: none (series "Claude Code as My Team", part 4)
---

# Brief: Unattended Claude Code agents froze my laptop

**Reader:** a developer who runs several Claude Code agents or sessions in parallel (worktrees, background agents) on one machine and wants to leave them working unattended.

**Main question:** how do I run several Claude Code agents unattended without breaking my machine or my repo?

**Related questions:**
- How many Claude Code agents can run at once on a laptop?
- How do you review work from unattended agents?
- What should an unattended agent never do on its own?

**Intent:** learn

**Service it supports:** none (default CTA).

**Unique angle / proof:** a real freeze (five agents, November 14, work lost), the machine's specs, a second crash traced to 35 orphaned MCP server processes holding 13 GB (commit charge 42.7 of 47.8 GB), the "Unattended use" rules that followed, the commit-size rules, the fixed four-part PR, and what still went wrong (85 commits in two days, a shared test account, worktrees left behind).

**Answer in one paragraph:** Limit what each agent runs more than how many run: no builds, dev servers or browser tests in agent worktrees, one test database per agent, at most three at a time on a laptop. Write the batch into the plan first, have agents commit (never push) one task per commit, and end with one PR whose last section lists what needs you.

**Sources to cite:** Claude Code common workflows and best practices docs, git worktree docs, the repo's CLAUDE.md and lock file.

## Distribution
- [ ] LinkedIn: the draft below, link in the first comment (Andrei)
- [ ] r/ClaudeAI or r/ClaudeCode: an answer where someone asks about parallel agents freezing their machine

## LinkedIn draft

Five Claude Code agents.
One laptop.
One frozen Windows, and their uncommitted work gone.

That was November 14. Each agent did what a careful developer would: npm ci, a build, the test suite. Five at once on 16 GB of RAM was the problem, not any one of them.

What I run by now when I leave agents working unattended:

- At most 3 background agents. The rest wait in a queue.
- No builds, dev servers or browser tests inside an agent's worktree. The main session does those, one at a time.
- Each agent on its own local test database. Only one agent per batch may add migrations.
- The batch's tasks go into the plan and get committed before any code.
- One task per commit, roughly 50 to 500 lines. Agents commit; they never push.
- One PR at the end: Summary, Checks run, Smoke checks per task, and "Needs the owner" for every decision the batch must not make alone.

And a twist: the next crash, two days later, wasn't the agents. 35 orphaned MCP server processes from an IDE plugin were holding 13 GB of memory at rest.

Part 4 of my series on building with Claude Code as my team. Link in the first comment.

How many agents do you run at once, and what broke first?

#ClaudeCode #AI #DeveloperTools #SoftwareEngineering #Productivity

**First comment:** https://ciuculescu.com/posts/2027-01-05-claude-code-agents-unattended-laptop/
