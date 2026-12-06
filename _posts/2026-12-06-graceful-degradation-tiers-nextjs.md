---
layout: post
title: "Graceful Degradation in Tiers for a Next.js App"
description: "How my Next.js job dashboard stays fast and up on free tiers: a CDN tier, a shared data cache, parts that fail alone, a demo fallback and a quota guard."
date: 2026-12-06
tags: [vercel, nextjs, performance, free-tier]
series: vercel-hobby-cpu
series_part: 4
tldr:
  - "On a quiet site most Vercel CPU is new instances, not rendering: a warm page render measured 50 to 100 ms of CPU, a new instance plus its first request 2.5 to 3.5 s."
  - "Signed-out visits to five public pages are served from Vercel's CDN for 15 minutes plus 15 stale, so a cached visit starts no function; signed-in visits are rewritten to a URL of their own."
  - "Reads that are the same for everyone sit in Next's data cache for an hour, keyed on a jobs stamp re-read at most once a minute, so a fetch shows up within a minute."
  - "Each part fails alone: one job source, the error reporter, the rate-limit table, the database itself. Without a database the app runs read-only on demo data."
  - "A guard outside the app reads every free quota every few hours and slows background work in steps of 1, 0.5, 0.25, 0.125 and 0. It never pauses production."
faq:
  - q: "What does graceful degradation mean for a web app on free tiers?"
    a: "Deciding in advance what each layer does when the one below it is slow, missing or over budget, so the user gets a smaller app instead of an error page. For a free-tier app the budget is part of it: background work slows down before a quota runs out, and the pages people see keep working."
  - q: "How do you cache signed-out pages on Vercel without serving them to signed-in users?"
    a: "Send Vercel-CDN-Cache-Control only when the request has no session cookies, using the missing condition of headers() in next.config.ts, and keep the middleware off those requests. Vercel's cache key is method, host and URL, so rewrite every request that has a session to the same URL with a random query parameter: no cached copy can ever match it."
  - q: "Why does a quiet Next.js site use so much Vercel CPU?"
    a: "Because with a few dozen requests an hour most requests find no warm instance, and a new instance's start costs far more than a render. On my app a new instance with its first request measured 2.5 to 3.5 seconds of CPU locally, against 50 to 100 ms for a warm render. Fewer starts saves more than faster code."
  - q: "Should a usage guard pause production when a quota runs low?"
    a: "No. The point of the guard is that the live site stays up for the whole window. Mine slows the scheduled job fetch, monitors and scans, and proposes harder steps to me by email, but nothing it does touches the running app or needs a deploy."
---

Graceful degradation means deciding, layer by layer, what the app does when the layer below it is slow, missing or out of budget, so a visitor gets a smaller app instead of an error page. My job dashboard, [Job Radar](https://jobs.ciuculescu.com), runs on Vercel Hobby, Neon's free tier and GitHub Actions, and it degrades in five tiers: **the CDN, a shared data cache, parts that fail alone, a demo mode without a database, and a guard that slows background work before a quota runs out**. Here is each tier as it runs today, what it cost, and what I'd build next.

This is the fourth post about the app's CPU budget. [The first](/posts/2026-11-24-sentry-uptime-vercel-hobby-cpu/) was a Sentry monitor, [the second](/posts/2026-11-26-vercel-hobby-pause-30-days/) the 30-day pause it caused, [the third](/posts/2026-11-28-ai-crawlers-vercel-hobby-cpu/) the AI crawlers. This one steps back to the design that came out of them.

## Where does the CPU of a quiet Next.js site go?

Mostly into starting instances, not into rendering. On a local production build I measured a warm render of a job page or the home page at **50 to 100 ms of CPU**, and a new instance with its first request at **2.5 to 3.5 s**. At about 25 requests an hour most requests find no warm instance, so a quiet day is a floor of start-ups.

That changed what "performance work" meant. The numbers behind it, from 2026-11-28:

| What | CPU |
|---|---|
| Warm render of `/jobs/<id>` or `/` | 50 to 100 ms |
| New instance plus its first request | 2.5 to 3.5 s |
| Of which Sentry's server start-up | about 0.65 s |
| First request per route, fresh start, Sentry not started | 160 to 710 ms |

The table explains two things I had seen on the usage page. Ten times the invocations (5,000 against 50,000 a day) cost only about three times the CPU, and a quiet day was about 8.3 minutes against a budget of 7.2. Rendering about 600 pages a day is only about 50 seconds of that.

Two changes followed. Sentry now starts at the **first error report** instead of in `instrumentation.ts`, because most instances never report anything. And I profiled the cold start per route to find a module worth loading lazily: none stood out, the cost is React, Clerk and Next starting up. So the lever is **fewer starts**, which is what the first tier is for.

## How do you serve signed-out pages from Vercel's CDN?

Send a CDN cache header only when the request has no session, and keep the middleware off those requests, so a cached visit starts no function at all. Job Radar does this for five public pages: `/`, `/jobs/<id>`, `/privacy`, `/terms` and `/sources`. The copy is kept 15 minutes, then served stale for another 15 while one request refreshes it.

The header is set in `next.config.ts` with a `missing` condition, so it only applies to requests without Clerk's cookies:

```ts
...PUBLIC_CACHED_PATHS.map((source) => ({
  source,
  missing: SIGNED_OUT_CONDITIONS, // no __session, __client_uat absent or 0, no rsc header
  headers: [
    {
      key: "Vercel-CDN-Cache-Control",
      value: `public, max-age=${PUBLIC_CACHE_SECONDS}, stale-while-revalidate=${PUBLIC_CACHE_SECONDS}`,
    },
    { key: "Content-Security-Policy-Report-Only", value: publicPolicy },
  ],
})),
```

`Vercel-CDN-Cache-Control` is read by Vercel's CDN only, so Next's own `Cache-Control: private` still goes to the browser. The middleware's matcher skips the same paths, and a test keeps the two lists equal.

My first try was reverted the same day. **Vercel keys its cache on method, host and URL, not cookies**, so on dev a signed-in visit to `/` got the cached signed-out page. The fix is one line in the proxy: every visit with a session is rewritten to the same URL plus a random `__live` parameter. No cached copy can ever match a random value, the page ignores the parameter, and the browser's address doesn't change.

Two costs came with it. The cached pages can't carry a per-request CSP nonce, so they get a report-only policy that allows scripts by host. And a person whose cookie only arrives after Clerk loads is moved to the live page by a small client hook. Both are in the repo's architecture doc, so the next change doesn't undo them.

## What do you cache when a page can't be cached?

The database reads that are the same for everyone. Every signed-in page still renders per request, because the layout reads the session and Clerk's scripts need the nonce. One level down, `cachedRead` wraps Next's data cache, so instances share one result instead of each querying Neon:

```ts
export async function cachedRead<T>(run: () => Promise<T>, key: string[], options: { revalidate: number; tags?: string[] }) {
  try {
    return await unstable_cache(run, key, options)();
  } catch (error) {
    // Outside a Next request (scripts, tests) there is no cache: read directly.
    if (error instanceof Error && error.message.includes("incrementalCache missing")) return run();
    throw error;
  }
}
```

The catch is freshness. The job fetch runs in GitHub Actions, outside Next, so it can't end cache entries. Instead every entry carries a **jobs stamp** in its key: the latest `jobs.updated_at`, re-read at most once a minute. The fetch touches `updated_at` on every job it writes or sees again, so entries kept for an hour still start fresh within a minute of a fetch.

What sits there today:

| Read | Kept |
|---|---|
| Signed-out dashboard, per page and filter | 1 hour, keyed on the stamp |
| Filter options, locations, top technologies | 1 hour, keyed on the stamp |
| Signed-out job page and its role variants | 1 hour per job, keyed on the stamp |
| Source health cards on `/sources` | 5 minutes, ended at once by a manual fetch |
| A signed-in person's own list | 30 minutes, user id in the key and the tag |

The rule that keeps this safe: **a shared entry holds nothing that depends on who is asking**. Signed-in reads take the per-user branch first. Exchange rates aren't cached at all, because a rescore right after the admin changes them must see the new values.

## What should happen when one dependency fails?

It should fail alone, and the app should say so instead of throwing. That is the third tier, and it is a set of small decisions rather than one mechanism:

- **Job sources.** The fetch starts every source at once and persists them one at a time. One source failing doesn't stop the others; each one's status goes to a `sourceHealth` row that `/sources` shows.
- **The error reporter.** App code only calls `logError`. If the build asks for Sentry but has no DSN, reporting falls back to the local reporter: a row per failure type in the database and an email at most once an hour per type. Failures are never silenced by a missing setting.
- **Rate limits.** Each quota is checked in memory first, per instance, then in a shared database counter. Without a database, or when the counter write fails, the memory half still applies.
- **AI features.** The Claude-backed fit analysis and CV tools are optional, off by default and capped per person per day. Without the API key the job pages simply don't offer them.
- **The scheduled steps.** The fetch, digests, journey emails and the inactive-account sweep run as separate steps in one workflow, and each runs even when the one before it failed.

## Can the app run with no database at all?

Yes, read-only. Without `DATABASE_URL`, `db` is `null` and the dashboard and job pages read a fixed set of demo jobs from `src/lib/demo-jobs.ts`. That's the fourth tier, and it's the one that costs discipline: **every query path must handle `db` being null**, which is written in the project rules so no change forgets it.

It pays for itself beyond outages. The visual tests run in demo mode, so screenshots of every public page on desktop and phone need no database and no account.

## How do you slow down before a free quota runs out?

With a guard that lives outside the app. Every few hours it reads each free quota (Vercel usage, Neon transfer and compute, GitHub Actions minutes), compares it with a baseline that ends at **90% of the limit** at the end of the window, and sets levels and a pace on the repository as Actions variables. A guard inside the app would spend the CPU it is meant to save, and it stops when the project is paused.

The levels:

| Level | When | What happens |
|---|---|---|
| 0 On plan | within 20% of the baseline | a line in the morning email |
| 1 Deviation | a spike or drift of 20% | automatic: dev scans and the dev fetch are skipped, the uptime check slows down, a root-cause report joins the email |
| 2 Over | projected past 100% | the email proposes harder steps (deployment protection on dev, a bot firewall rule) with the command; I run it |
| 3 Limit | 98% used | an urgent email, nothing more automatic |

It has already acted once on its own: on 2026-11-27 it slowed the uptime check from every 20 minutes to hourly.

The pace is the gentler half. For each quota the guard picks the largest of **1, 0.5, 0.25, 0.125 or 0** whose projection still ends under 90%, and the fetch workflow reads it: twice a day at 1, midnight only at 0.5, every second day at 0.25, every fourth at 0.125, none at 0. Digests and emails still go out every run, and a manual run always fetches.

The rule I care most about is in the guard's design doc: **production is never paused or blocked by the guard**. No lever needs a deploy or touches the running app, so degrading costs no CPU and no database transfer.

## What happens when a whole vendor is gone?

There is a fifth tier, half built. Vercel did pause the site once, in November, when the CPU limit was reached. Since then:

- **Two Neon projects take turns as production.** Neon's free allowances are per project, and a project that runs out of transfer is suspended until the next period. The other project is a standby; a move copies the data, compares row counts and repoints Vercel. The first move, on 2026-11-27, was by hand.
- **A standby on Google Cloud Run.** It scales to zero, so it costs nothing while unused, and reads the production database. The deploy script exists and builds on my laptop, but it has never been run against Google yet, and the DNS switch hasn't been tested.

I'm counting this tier as planned, not working, until the switch has been tried on a quiet day.

## Did it work?

Partly measured. The CDN tier was built and tested on dev on 2026-11-28 and reached production with the release of 2026-12-02. Before it, the firewall and robots.txt work had already cut job-page renders to about 340 a day from crawlers that got through. It has been in production for four days, too few for a clean before-and-after of the daily CPU, so I won't quote one here. The deadline that matters is 2026-12-27, when Vercel's one-time raise ends and every day has to fit in 8 minutes.

## What could come next?

These are the open items, roughly in the order I'd do them:

1. **Measure the CDN tier.** Daily CPU and invocations for a full week against the 8.3-minute baseline. Every other step depends on that number.
2. **Close job pages to all crawlers, only if still over.** `Disallow: /jobs/` would act within days, at the price of the job pages leaving search results. It's the last resort, not the plan.
3. **Test the Cloud Run standby.** Deploy it once, switch DNS to it on a quiet day and back. Until then it's a script, not a backup.
4. **Automate the Neon switch.** Offer the move as a link in the guard's email at about 90% of transfer, while a full copy still fits.
5. **Cache more of the signed-in app.** Signed-in pages render per request for the session and the CSP nonce. Moving the session read lower in the tree would let more of the shell be cached.
6. **A tier in front of Vercel.** Cloudflare's proxy could cache and filter bots before Vercel sees a request. It changes how Vercel sees client addresses and certificates, so it's a project of its own.
7. **Vercel Pro once it earns money.** Hobby is non-commercial. At $20 a month Pro brings spend limits and real per-route CPU numbers, and most of this guard becomes a safety net instead of a necessity.

The order of the tiers is the lesson I'd keep: **first stop requests from starting a function, then share what is the same for everyone, then let each part fail alone, and only then worry about the whole vendor.** Each tier is cheaper than the one after it.

## Sources

- [Vercel: Hobby plan](https://vercel.com/docs/plans/hobby)
- [Vercel: CDN cache-control headers](https://vercel.com/docs/headers/cache-control-headers)
- [Next.js: headers in next.config.js](https://nextjs.org/docs/app/api-reference/config/next-config-js/headers)
- [Next.js: unstable_cache](https://nextjs.org/docs/app/api-reference/functions/unstable_cache)
- [RFC 5861: HTTP Cache-Control extensions for stale content](https://www.rfc-editor.org/rfc/rfc5861)
- [Neon: plans](https://neon.com/docs/introduction/plans)
- [Cloud Run: mapping custom domains](https://cloud.google.com/run/docs/mapping-custom-domains)

*The cheapest request is the one that never starts a function; the second cheapest is the one that shares an answer.*
