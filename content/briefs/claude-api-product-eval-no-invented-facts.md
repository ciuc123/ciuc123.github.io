---
slug: claude-api-product-eval-no-invented-facts
status: drafting
inbox: none (series "Claude Code as My Team", part 5)
---

# Brief: Adding Claude to a product: an eval and no invented facts

**Reader:** a CTO, founder or senior developer at a small company planning to add an LLM feature to an existing product, worried about wrong answers, made-up facts and cost.

**Main question:** how do I add Claude (or another LLM) to a product without it inventing facts or running up a bill?

**Related questions:**
- How do you evaluate an LLM feature on a small budget?
- How do you stop an LLM from inventing facts about a person?
- How much does a Claude API feature cost per call?
- How do you keep untrusted input (a job listing) from steering the model?

**Intent:** learn, then hire (this is the post closest to the AI-integration service)

**Service it supports:** AI integration (contract work). No service page yet; the default CTA (contact) applies. TODO(owner): link a service page here if one exists by January 12.

**Unique angle / proof:** a product where rules stay in charge and Claude only drafts, the real 15-case eval with multiple accepted answers and about $0.19 a run, the real prompt lines forbidding invented facts, the "stretches" list, untrusted-input delimiters, the real caps and per-call costs ($0.08 per custom CV), and the honest list of what wasn't done (no re-run after the SDK upgrade, CV prompts tuned on one CV, no testers).

**Answer in one paragraph:** Keep the deterministic part in charge and let the model draft. Write a small labeled eval with every acceptable answer per case and run it before any model or prompt change. Name the only allowed sources of facts in each prompt and make the model list its stretches for the person to check. Treat third-party text as data, validate output against a schema, and check caps before every call.

**Sources to cite:** Claude docs on evals, reducing hallucinations, structured outputs and prompt caching; the repo's eval script, prompts and config.

## Distribution
- [ ] LinkedIn: the draft below, link in the first comment (Andrei)
- [ ] Send directly to the leads who asked about AI integration, as the one link that shows the approach
- [ ] Add to `_data/llms.yml`: yes, if it's among the ten best posts by then (it's the one closest to the service)

## LinkedIn draft

The best line in my AI prompts isn't clever.

"Never invent employers, titles, dates, degrees, technologies, numbers or results."

And the second best one makes the model confess where it bent the truth anyway.

Here's how I put the Claude API into Job Radar, and how I'd put it into your product:

- The rules stay in charge. Ranking is deterministic and works with no AI at all. Claude drafts and gives a second opinion; it never sets the score.
- A labeled eval: 15 real job listings, each with every answer a careful reviewer would accept. About $0.19 a run, so it runs before every model or prompt change.
- Every prompt names the only allowed sources of facts.
- The CV writer must list its "stretches": every phrase that goes beyond what the CV says, with what the CV actually says. The person checks them.
- Job listings are untrusted text. Inside delimiters, never followed as instructions.
- Caps are checked before each call, not after the bill: per person per day, per month, and a global monthly budget.

A custom CV costs about $0.08. Getting it wrong about someone's career costs a lot more.

The last part of my series on building with Claude Code as my team. Link in the first comment.

If you're adding an LLM to a product this year and want a second pair of eyes, my inbox is open.

#AI #ClaudeAPI #LLM #AIEngineering #ProductDevelopment

**First comment:** https://ciuculescu.com/posts/2027-01-12-claude-api-product-eval-no-invented-facts/
