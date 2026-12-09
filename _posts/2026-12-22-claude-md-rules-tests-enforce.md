---
layout: post
title: "Writing CLAUDE.md Rules That Tests Enforce"
description: "My CLAUDE.md changed in 67 commits in seven weeks. The rules that held were the ones a failing test backs. Real examples from a Next.js app built with Claude."
date: 2026-12-22
tags: [claude-code, ai, testing, nextjs]
series: claude-code-team
series_part: 2
tldr:
  - "A CLAUDE.md rule is a request; a test that fails when the rule is broken is a guarantee. Every rule I could check in code got a test named in the rule itself."
  - "Job Radar's CLAUDE.md was edited in 67 commits between October 13 and November 28, 2026 and is about 2,900 words: a short list of rules, with the explanations moved to an architecture doc."
  - "Most rules came from incidents: a Sentry start-up that cost 0.65 s of CPU per server instance, a dev server whose reload loop used 84% of a database's monthly transfer, a CDN that served a signed-in visitor the cached public page."
  - "Rules about process (one plan file, tasks as one line, no to-do lists in other docs) held best when a test checked the docs too: every doc listed in the index, every path in a doc pointing at a real file."
  - "The rule that failed had no test: 'building stops on November 26'. An exception to it became 85 commits in two days."
faq:
  - q: "What should go in a CLAUDE.md file?"
    a: "The commands, the environments and the rules that must not be broken, each in a line or two, with a pointer to the doc that explains why. Long explanations belong in an architecture document the agent reads when it changes that area. Keep CLAUDE.md short enough that every session reads all of it."
  - q: "Does Claude Code always follow CLAUDE.md?"
    a: "Mostly, and not always. It reads the file at the start of a session, but a long session, a vague rule or a conflicting request can win over it. That is why the rules that matter in my project each name a test that fails when the rule is broken, so a missed rule shows up before merge."
  - q: "How do you turn a CLAUDE.md rule into a test?"
    a: "Write the rule as something the code can check: two lists that must be equal, a file that must not contain a call, a table whose foreign key must cascade. Put the check in the normal test suite and name the test file in the rule, so the agent knows where to look when it fails."
---

A rule in `CLAUDE.md` is a request to the agent; **a test that fails when the rule is broken is what makes it hold**. In eight weeks of building Job Radar with Claude Code, the rules file changed in 67 commits. The rules that kept working were the ones with a test named next to them. The one that didn't hold had no test at all. Here are real examples, the incident behind each and the one rule I couldn't enforce.

This is part 2 of the series. [Part 1](/posts/2026-12-15-claude-code-983-commits-0-paying-users/) has the outcome: 983 commits and 0 paying users.

## What is in my CLAUDE.md?

Four sections: **Commands** (every npm script that matters, with what it touches), **Environments** (which branch deploys where, which database each one uses), **Architecture** (the rules that must not be broken, one bullet per area) and **Releases** (when the agent may deploy, covered in part 3). It's about 2,900 words. It doesn't only grow: each time a section turned into an explanation, the explanation moved to `docs/ARCHITECTURE.md` and the rule stayed, with a pointer:

```markdown
**Read the matching section of `docs/ARCHITECTURE.md` before changing an area**: it describes the fetch
pipeline, role families, scoring, auth, CSP, onboarding, preferences, the dashboard read, custom CVs, demo
mode, styles and GDPR. The rules below are the part that must not be broken.
```

The agent reads the short file every session and the long one only when it works in that area.

## Why back a rule with a test?

Because the agent will break a rule it has read, and so will I. A session that has been going for an hour, a request phrased as "just quickly", or a rule that is vague about an edge case: any of these wins over a line of text. A test doesn't get tired. The pattern I ended up with is a rule that names its test in brackets, so when the test fails the agent knows which rule it broke and why it exists:

| Rule (shortened) | Test that fails |
|---|---|
| Every npm script is described in `npm run help` | `tests/help.test.ts` |
| Signed-out pages served from the CDN: keep the proxy's matcher and the cached-page list equal, never cache a page that writes or reads a cookie | `tests/public-cache.test.ts` |
| Do not move `Sentry.init` back into `instrumentation.ts` | `tests/error-reporting.test.ts` |
| Every new table with personal data gets a `user_id` foreign key with `onDelete: "cascade"` | `tests/integration/erase-user.test.ts` |
| An admin path that touches other people's data calls `recordAdminAction` | `tests/admin-audit-wiring.test.ts` |
| The dashboard's SQL view and the in-memory reference apply the same filters | `tests/integration/dashboard-view.test.ts` |
| Every doc is in the docs index; a path written in a doc points at a file | `tests/docs.test.ts` |

## Which incidents became rules?

Most of them. Three examples, with the numbers that made them worth writing down.

**Sentry's start-up cost.** On Vercel's Hobby plan the app had 4 hours of CPU a month. Measuring a local production build showed that starting Sentry on the server cost about 0.65 s of CPU on every new instance, and most instances never report an error. Sentry now starts at the first report. The rule says not to move it back, and the test checks that `instrumentation.ts` no longer registers anything:

```ts
const instrumentation = await import("../instrumentation");
assert.equal("register" in instrumentation, false);
```

**The dev server and the database.** Pointing `npm run dev` at the hosted dev database once let a reload loop use 84% of that database's monthly transfer. The rule: local Postgres for everyday development, never the hosted one. That one has no test; the dev script starts a local proxy and applies migrations to the local database, which makes the right way the easy way.

**The cached page that a signed-in person got.** On November 28 signed-out pages moved to the CDN, and for a while a signed-in visit could get the cached public copy. The fix came with a test whose name records the date:

```ts
test("every way through the proxy rewrites a public page (2026-11-28: the CDN served signed-in visits the cached copy)", () => {
```

## Can tests check process rules too?

Some of them. The project has one plan file, `PLAN.md`, where each task is one line (`- [ ] **Title** [Owner|AI] Why … Do … Impact …`) and the **Now** section holds five lines at most. The rule that matters is "other docs must not grow their own to-do lists", because an agent asked to "note this for later" will happily start a list wherever it is.

`tests/docs.test.ts` can't read intent, but it keeps the docs findable: every file under `docs/` must be listed in `docs/README.md`, and every relative link or `docs/` path written in a doc, a script or a code comment must point at a file that exists. When the agent moves or renames a doc, the test says which mentions to update. Records (`docs/history/`) are exempt, because they keep the paths that were true when they were written.

## Which rule didn't hold?

The one about me. On November 13 the plan said "building stops on November 26; the hours go to getting users". On November 28 I added an exception for work that cuts cost or protects uptime, to run unattended by agents. The plan later recorded what happened: **the exception grew to 85 commits in two days**.

No test could have caught it, because nothing was wrong with any single commit. Each was small, reviewed, tested and in scope. The freeze of December 9 says it more bluntly: "no commit unless one of the allowed reasons names it". Even that is a rule for a person, not a test.

## What would I tell someone starting a CLAUDE.md?

1. **Write rules, not explanations.** One or two lines each, with a pointer to the doc that explains them.
2. **Name the test in the rule.** If you can't write the test, say what goes wrong when the rule is broken, with the incident and its number.
3. **Write rules after incidents, not before.** My best rules have a date in them. My worst ones were guesses about problems I never had.
4. **Keep process in one place.** One plan file with a fixed task format; everything else explains and records.
5. **Accept that some rules are for you.** The agent follows a test. Only you can follow "stop building".

## Sources

- [Claude Code: memory and CLAUDE.md files](https://code.claude.com/docs/en/memory)
- [Claude Code: best practices](https://code.claude.com/docs/en/best-practices)
- [Node.js test runner](https://nodejs.org/api/test.html)
- Job Radar's repository: `CLAUDE.md` history (67 commits, October 13 to November 28, 2026), the tests named above, `docs/VERCEL_CPU.md` for the Sentry measurement

*A rule the agent can break quietly is a suggestion. Give it a test and it becomes part of the build.*
