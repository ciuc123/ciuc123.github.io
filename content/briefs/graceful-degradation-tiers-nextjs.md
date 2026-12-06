---
slug: graceful-degradation-tiers-nextjs
status: published
inbox: none (Job Radar, follow-up to ai-crawlers-vercel-hobby-cpu, 2026-12-06)
---

# Brief: Graceful degradation in tiers for a Next.js app on free tiers

**Reader:** a developer running a server-rendered Next.js app on free tiers (Vercel Hobby, Neon free, GitHub Actions minutes) who wants it fast and up all month without watching dashboards.

**Main question:** how do you make a Next.js app degrade gracefully instead of going down when a free tier, a vendor or the database runs out?

**Related questions:**
- Where does the CPU of a quiet Next.js site on Vercel actually go?
- How do you cache signed-out pages on Vercel's CDN without serving them to signed-in users?
- What should an app do when one dependency (a job source, Sentry, the database) fails?
- How do you slow background work automatically before a free quota runs out?
- What is left to build after that?

**Intent:** learn (architecture, with the real tiers of one app)

**Service it supports:** none. The default CTA (contact) applies.

**Unique angle / proof:** the tiers Job Radar runs today, from its repo (docs/ARCHITECTURE.md, docs/VERCEL_CPU.md, docs/decisions/USAGE_GUARD.md, PLAN.md, all read 2026-12-06): warm render 50 to 100 ms against 2.5 to 3.5 s for a new instance with its first request (local production build, 2026-11-28); Sentry start-up about 0.65 s moved to the first report; first request per route 160 to 710 ms with no module standing out; CDN for signed-out visits (15 minutes, stale-while-revalidate, a `__live` rewrite for signed-in visits) shipped 2026-11-28; a data cache keyed on a jobs stamp re-read once a minute; independent sources; memory-first rate limits; error reporter falling back to local; demo mode without a database; usage guard levels 0 to 3 and fetch pace 1 to 0; Neon A/B pair; Cloud Run standby (script ready, never run against Google). No post-CDN CPU numbers yet: the first read is still open, say so.

**Answer in one paragraph:** Decide in advance what each layer does when the one below it is slow, missing or over budget. Job Radar serves signed-out pages from the CDN with no function, caches shared reads one level down, lets each source and reporter fail alone, runs read-only on demo data without a database, and has a guard that slows background work by quota pace while production is never paused.

**Sources to cite:** Vercel Hobby plan and CDN cache headers docs, Next.js data cache (unstable_cache) docs, Neon plans, Cloud Run domain mapping, RFC 5861 (stale-while-revalidate).

## Distribution
- [ ] LinkedIn: hook + 3 takeaways, link in the first comment (Andrei)
- [ ] Add to `_data/llms.yml`? Maybe, as the overview of the Vercel Hobby series.
