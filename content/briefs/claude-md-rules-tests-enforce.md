---
slug: claude-md-rules-tests-enforce
status: drafting
inbox: none (series "Claude Code as My Team", part 2)
---

# Brief: Writing CLAUDE.md rules that tests enforce

**Reader:** a developer using Claude Code (or another coding agent) on a real codebase, whose agent sometimes ignores the rules file.

**Main question:** how do I make Claude Code follow the rules in CLAUDE.md?

**Related questions:**
- What should go in a CLAUDE.md file?
- Does Claude Code always follow CLAUDE.md?
- How do you turn a CLAUDE.md rule into a test?
- Can tests check process rules (plans, docs) too?

**Intent:** learn

**Service it supports:** none (default CTA).

**Unique angle / proof:** a real CLAUDE.md with 67 commits of history, seven rules each named next to the test that enforces it, the incidents behind them with numbers (0.65 s Sentry start-up per instance, 84% of a database's transfer, the CDN serving a signed-in visit the cached page on November 28), and the rule with no test that failed (85 commits in two days).

**Answer in one paragraph:** A CLAUDE.md rule is a request; back the ones that matter with a test that fails when they're broken, and name the test in the rule. Keep the file short, move explanations to an architecture doc, write rules after incidents, and accept that rules about your own behaviour can't be tested.

**Sources to cite:** Claude Code memory docs, Claude Code best practices, Node test runner, the repo's tests.

## Distribution
- [ ] LinkedIn: the draft below, link in the first comment (Andrei)
- [ ] Hacker News: "Writing a good CLAUDE.md" style posts did well there; submit with the post's title
- [ ] One genuine answer in r/ClaudeAI or r/ClaudeCode where someone asks why their agent ignores CLAUDE.md

## LinkedIn draft

My CLAUDE.md changed in 67 commits in seven weeks.

The rules that held all had one thing in common.

A test that fails when the rule is broken.

A line in CLAUDE.md is a request. After an hour-long session, or a "just quickly" prompt, the agent will break it. So will I.

What worked on Job Radar, a Next.js app I built with Claude Code:

- Each rule that matters names its test: "do not move Sentry.init back into instrumentation.ts (tests/error-reporting.test.ts)".
- Most rules came from incidents, with the number that made them worth writing: 0.65 s of CPU per server start, 84% of a database's monthly transfer used by a dev reload loop.
- One test keeps the docs honest: every doc in the index, every path in a doc pointing at a real file.
- Explanations live in an architecture doc. CLAUDE.md keeps the rules short enough to be read every session.

And the rule that failed? "Building stops on November 26." No test for that one. An exception to it became 85 commits in two days.

Some rules are for the agent. Some are for you.

Part 2 of my series on building with Claude Code as my team. Link in the first comment.

What's the one rule your agent keeps breaking?

#ClaudeCode #AI #SoftwareEngineering #Testing #DeveloperTools

**First comment:** https://ciuculescu.com/posts/2026-12-22-claude-md-rules-tests-enforce/
