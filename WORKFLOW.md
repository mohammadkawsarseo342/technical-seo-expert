# Workflow — 30 Days of Technical SEO, Then Monthly

Better Data. Better Skills. Better Rankings.

This plan uses all 16 skills in a deliberate order:
blockers before polish, evidence before fixes, measurement
before claims. It assumes one site, access to Google
Search Console (GSC), a crawler you can run or an export
someone can run for you, and a developer or platform
settings you can actually change. If any of those is
missing, say so in `data/site.json` on day 1 — the plan
still works, but some steps become "not checked" with a
named reason, not silent skips.

Honest timeline up front: 30 days is enough to find the
problems, fix the important ones and set up measurement.
It is not a promise that rankings or traffic will have
moved by day 30. Search engines recrawl on their own
schedule, field performance data collects over a rolling
window, and large or low-authority sites change slowly.
Judge this plan by blockers removed and evidence gathered,
then judge outcomes over the following weeks with
same-window comparisons (see "Measuring honestly" below).

## Before day 1: set up

- Copy the pack into the project so `.claude/skills/`
  sits at the project root (or set up a Claude.ai Project
  as described in `README.md`).
- Fill `data/site.json` with real facts: domain,
  platform/CMS, languages and countries, key templates
  and URL patterns, sitemap locations, who can deploy
  changes and how often. Unknown means empty or
  "not checked" — never invented.
- Read `examples/technical-seo-expert-example.md` once.
  It is sample data, labelled sample, showing the shape
  of a good run.

## Week 1 (days 1–7): Data, audit, indexation blockers

Goal: know what Google can see, and find anything that
stops important pages being indexed at all. Nothing else
matters until this is known.

- **Days 1–2 — `technical-seo-master`.** Audit data
  completeness. List what exists (GSC access, crawl
  export, logs, analytics, deploy access) and what is
  missing. Agree the priority URL sets: the templates and
  sections that carry the business (for example product,
  category, service or article pages), not every URL on
  the site equally.
- **Days 2–3 — Collect the baseline.** Export and file,
  dated, in `data/`:
  - GSC Pages report (indexed and not-indexed reasons),
    Performance by page and query, Core Web Vitals
    report, sitemap status — into `data/gsc-templates/`.
  - A full crawl export (status codes, indexability,
    canonicals, titles, depth, inlinks) — into
    `data/crawl-templates/`. Record crawler, settings
    (especially JavaScript rendering on or off) and date.
  - Live copies of robots.txt and each sitemap, checked
    by fetching them, not from memory.
  - Server logs if available; if not, record "no log
    access" as a limitation for week 4.
- **Days 3–5 — `technical-audit-reporting` (first pass)
  with `indexation-diagnosis`.** Group not-indexed URLs
  by GSC reason and by template. For each group, answer
  with evidence: is this exclusion intended (thank-you
  pages, filtered duplicates, admin) or a blocker
  (important pages excluded by noindex, robots rules,
  canonicals pointing elsewhere, server errors, soft
  404s)? Check a sample of real URLs per group; do not
  diagnose from the reason label alone.
- **Days 5–7 — Fix or ticket the blockers.** Anything
  stopping priority pages being crawled or indexed goes
  first: accidental noindex, robots.txt blocking a key
  section, broken canonicals, 5xx errors on key
  templates, redirect loops. Record each fix, its deploy
  date and how it will be verified. If a fix needs a
  developer release you do not control, the ticket —
  with evidence and affected URL set — is the deliverable
  for this week.

Week 1 output: a dated baseline in `data/`, a blocker
list with evidence, and fixes shipped or ticketed. Not
yet: opinions about speed, schema or content.

## Week 2 (days 8–14): Crawl, architecture, sitemaps, robots, canonicals

Goal: make the site's structure and signals consistent,
so crawl effort lands on pages that matter and every
signal agrees about which URL is the real one.

- **Days 8–9 — `crawl-optimization` and
  `site-architecture`.** From the crawl export: which
  URL patterns eat the crawl (faceted filters, parameter
  duplicates, internal search, calendar or archive
  traps), how deep priority pages sit, and whether URL
  patterns are clean and stable. Decide what should be
  crawlable, what should be blocked or noindexed, and
  what should not exist as a URL at all.
- **Days 9–10 — `internal-linking-audit`.** Find orphan
  pages (in sitemap or GSC but with no internal links)
  and under-linked priority pages. Plan links from
  relevant hubs and related pages — links a user would
  thank you for, with honest anchor text. Internal links
  are also a canonical signal; make them point at the
  canonical URL, not at duplicates.
- **Days 10–11 — `xml-sitemap-optimization`.** Sitemaps
  list only canonical, indexable, live (200) URLs that
  you actually want indexed. Remove redirects, noindex
  pages, duplicates and errors; split by type or section
  if that helps diagnosis; check `lastmod` is truthful
  or omit it. Resubmit in GSC and record the status and
  date.
- **Days 11–12 — `robots-txt-management`.** Rewrite or
  repair robots.txt from the week 2 decisions: block
  junk patterns, never block CSS/JS needed for rendering
  or priority sections, keep the sitemap line correct.
  Remember robots.txt controls crawling, not indexation.
  Include the owner's AI-crawler choices if they have
  made them (see `README.md` rules); if they have not,
  flag the decision, do not make it for them. Test every
  rule against real URLs before deploy.
- **Days 12–14 — `canonical-duplicate-management`.**
  For each duplicate set (parameters, trailing slash,
  www/non-www, http/https, print/mobile variants,
  near-identical pages): pick the canonical, then make
  canonical tags, internal links, sitemap entries and
  redirects all agree. Self-referencing canonicals on
  normal pages. Verify on live URLs after deploy, and
  note in GSC which canonical Google chose where it
  differs from yours — that difference is data, not an
  insult.

Week 2 output: consistent crawl/architecture/sitemap/
robots/canonical signals, verified live, with before and
after copies filed in `data/`.

## Week 3 (days 15–21): Core Web Vitals, speed, JavaScript, schema, hreflang, HTTPS

Goal: pages that are indexed should also load well,
render correctly, describe themselves honestly and be
secure. Work template by template, worst-affected
priority template first.

- **Days 15–16 — `core-web-vitals`.** Start from field
  data (GSC Core Web Vitals report / CrUX): which
  templates fail LCP, INP or CLS for real visitors, on
  mobile and desktop separately. Use lab tests
  (Lighthouse/PageSpeed Insights) to diagnose causes,
  not to declare victory — lab scores are a debugging
  tool, field data is the record. No field data for a
  template means "not checked" for that template, not a
  borrowed score from the homepage.
- **Days 16–17 — `site-speed-optimization`.** Turn the
  diagnosis into prioritised fixes: largest contentful
  element (often a hero image — size, format, priority,
  server response), layout shifts (dimensions, fonts,
  injected banners), interaction delays (heavy scripts,
  long tasks), plus caching, compression and third-party
  weight. Each fix names the template, the expected
  metric effect and how it will be re-measured. Ship
  what you can; ticket the rest with evidence.
- **Days 17–18 — `javascript-seo`.** Compare what users
  see with what a crawler sees: rendered HTML vs initial
  HTML on key templates, content and links that only
  appear after interaction, client-side routing, lazy
  loading that hides content, and whether titles,
  canonicals and structured data survive rendering.
  Important content and links should be in the rendered
  output without requiring clicks or scrolls a crawler
  will not perform.
- **Days 18–19 — `structured-data-schema`.** Add or fix
  schema only where the page genuinely contains the
  facts: organisation, breadcrumbs, product, article,
  FAQ only where the questions and answers are visible
  on the page, and so on. Validate every type, check
  eligibility honestly, and file the templates used in
  `data/schema-templates/`. No invented reviews, ratings,
  prices or offers — markup that lies about the page is
  a policy problem, not a tactic.
- **Day 19–20 — `hreflang-international-seo`** (skip with
  a recorded "single-language site, not applicable" if
  true). Every language/region version lists itself and
  all alternates, reciprocally, with correct codes, an
  `x-default` where appropriate, and canonicals that do
  not contradict the cluster. Check a full cluster, not
  one page.
- **Day 20–21 — `https-security-check`.** Valid
  certificate everywhere, http-to-https redirects in one
  hop, no mixed content, HSTS where appropriate, secure
  handling of forms, and no security warnings on key
  templates. Record findings even when the answer is
  "all clear, checked on this date".

Week 3 output: per-template performance and rendering
findings with fixes shipped or ticketed, valid schema
from real facts, a checked hreflang cluster (or a
recorded not-applicable), and an HTTPS check on file.

## Week 4 (days 22–28): Logs, fixes, verification, reporting

Goal: confirm what crawlers actually did with your
changes, close the loop on every finding, and report
honestly.

- **Days 22–23 — `log-file-analysis`.** If logs are
  available: which sections Googlebot (and other crawlers
  you care about) actually fetched, status codes served
  to crawlers, crawl hitting parameter junk or error
  pages, and whether priority pages are being revisited
  after your fixes. Verify bot identity properly before
  trusting user-agent labels. No log access: record the
  limitation and use GSC crawl stats as the partial
  substitute, labelled as such.
- **Days 23–25 — Fix sweep and re-crawl.** Re-run the
  crawl with the same settings as week 1. Diff against
  the baseline: blockers gone, new errors introduced,
  canonicals and sitemap now consistent, depth and
  orphans improved. Anything regressed goes back on the
  list immediately — shipping a fix that broke something
  else is a finding, not an embarrassment to hide.
- **Days 25–26 — `technical-seo-master` review.** Walk
  the original blocker list: fixed and verified, fixed
  awaiting recrawl, ticketed with owner and date, or
  consciously accepted with a reason. Nothing silently
  drops off the list.
- **Days 26–28 — `technical-audit-reporting`.** Write
  the audit report from evidence: baseline, findings by
  template and URL set, fixes with deploy dates, what is
  still open and why, and what to watch next. Separate
  clearly: (a) technical state changed, (b) search-engine
  response so far, (c) business outcomes. (a) is provable
  now; (b) and (c) need time and same-window comparison.
- **Days 29–30 — Buffer and handover.** Use the last two
  days for deploy delays, verification checks and
  updating `data/` so the next person (or next month's
  you) starts from current facts. Set the monthly cycle
  below in the calendar.

## The monthly cycle (after day 30)

Technical SEO is maintenance, not a one-off project.
Each month, in about half a day to a day for a typical
site:

1. **Refresh the data.** New GSC exports (Pages,
   Performance, Core Web Vitals), a fresh crawl with the
   same settings, robots.txt and sitemap fetched live.
   Date everything; keep old exports for comparison.
2. **Check indexation first.** New not-indexed groups,
   priority pages dropping out, sitemap errors. Run
   `indexation-diagnosis` on anything that changed.
3. **Check performance.** Field Core Web Vitals by
   template; investigate regressions (new scripts, new
   banners, heavier images) with `core-web-vitals` and
   `site-speed-optimization`.
4. **Spot-check signals.** Canonicals Google chose vs
   yours, orphan pages from new content, internal links
   to new priority pages, schema validity after template
   changes, hreflang after new language pages, HTTPS
   certificate expiry.
5. **Logs quarterly** (or monthly on large sites):
   crawler behaviour, wasted crawl, error responses to
   bots.
6. **Report.** One honest monthly report via
   `technical-audit-reporting`: what changed technically,
   what the same-window GSC comparison shows, what is
   next. No cherry-picked windows, no unlabelled samples.

Trigger an out-of-cycle check after any redesign,
migration, platform update, new language launch or
traffic drop — those events invalidate old data.

## Measuring honestly

- Compare same-length GSC windows (for example 28 days
  before vs 28 days after a fix's deploy date), with the
  same page/query filters. Note the exact dates in the
  report.
- Allow recrawl time. A fix deployed yesterday has not
  failed because GSC has not moved; it has not been
  measured yet. Say which.
- Separate technical state (errors fixed, pages now
  indexable, field metrics by template) from search
  response (impressions, clicks, positions) and from
  business outcomes (leads, sales). Report all three,
  never blur them into one claim.
- Note confounders: seasonality, campaigns, algorithm
  updates, site changes outside this work, tracking
  changes. If you cannot separate causes, say so.
- Sample data stays labelled sample, forever, including
  in screenshots and slides.

## What success looks like at day 30

- Every priority template is crawlable, renderable and
  indexable, verified on live URLs — or the blocker is
  ticketed with evidence, an owner and a date.
- Sitemap, robots.txt, canonicals, internal links and
  hreflang agree with each other.
- Core Web Vitals are known by template from field data,
  with fixes shipped or ticketed; lab-only claims are
  labelled lab-only.
- Schema matches visible page facts and validates.
- `data/` holds a dated baseline, every finding and every
  deploy date, so next month's comparison is possible.
- The report says plainly what is not checked and what
  has not had time to show results yet.

That is a technically sound site with honest measurement.
Rankings and traffic after that depend on content,
competition and search-engine judgement as well — this
plan removes the technical obstacles and proves it; it
does not promise positions.
