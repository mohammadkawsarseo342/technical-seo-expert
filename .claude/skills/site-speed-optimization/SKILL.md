---
name: site-speed-optimization
description: Diagnose and fix slow loading beyond the vitals: TTFB, assets, caching, third parties, and server response. Use when the user asks why the site is slow, how to speed it up, or what to fix first for performance.
---

# Site Speed Optimization

Speed work starts from measured bottlenecks on real templates, not from a
generic checklist. Every fix here should name the evidence that justifies it
and the re-test that will prove it worked.

## When to use it
- The user asks why pages load slowly or how to make the site faster.
- TTFB is high, pages time out, or the server struggles under crawl or traffic.
- Images, scripts, or third-party tags have grown without anyone auditing them.
- A platform, theme, or plugin change made the site slower and needs triage.
- Hosting, caching, or CDN settings are being reviewed or chosen.
- For LCP, INP, and CLS verdicts specifically, use core-web-vitals; this
  skill owns the underlying causes and hands metric verdicts back there.

## Inputs needed — do not guess
- Read `data/site.json` for domain, platform, hosting, and key templates.
- Dated measurements: PageSpeed Insights or Lighthouse lab runs per template
  with URL, device setting, and date; field data from
  `data/gsc-templates/gsc-technical-sheet.md` where available.
- Crawl data from `data/crawl-templates/crawl-data-sheet.md` for response
  times and status codes across many URLs, not just the homepage.
- Log evidence from `data/crawl-templates/log-file-sheet.md` if server load,
  5xx, or 429 responses are suspected, with its date range.
- If no measurements exist, speed state is "not checked"; request tests on
  named templates instead of declaring the site fast or slow.
- Never invent load times, savings, or percentages. Empty fields are
  questions; sample data stays labeled as sample wherever shown.
- Ask what the user can actually change: hosting, code, theme settings, or
  only content. Fixes must match the access they really have.

## Exact steps
1. Measure before touching anything: test the homepage and each key template
   (category, product or article, landing page) on mobile settings, record
   date, tool, and URL, and note field data separately from lab data.
2. Split the problem into server response, asset weight, rendering blocks,
   and third parties. Fix in that order; shaving images will not rescue a
   server that takes seconds to respond.
3. Attack TTFB first when it is high: check hosting capacity, database or
   application bottlenecks, uncached pages that should be cached, and
   missing CDN coverage for static assets and, where suitable, HTML.
4. Audit assets from the crawl and lab data: oversized images without modern
   formats or responsive sizes, uncompressed files, and unused CSS and JS
   shipped to every page. Resize and compress to displayed dimensions.
5. Remove render-blocking resources from the critical path: inline critical
   CSS where practical, defer non-critical scripts, and load fonts with
   font-display swap so text paints before fonts arrive.
6. Inventory third parties (tag managers, chat, reviews, ads, embeds) with
   their measured cost. Remove what nobody uses, defer what can wait, and
   load the rest after main content; every tag needs an owner and a reason.
7. Set caching deliberately: long cache lifetimes for versioned static
   assets, sensible HTML caching, and compression (gzip or Brotli) verified
   in response headers rather than assumed from a settings toggle.
8. Reduce request chains and redirects: internal links and assets should
   point at final URLs, and each redirect hop found in the crawl sheet is
   logged in `data/audit-templates/site-error-log.md` for fixing.
9. Protect the metrics while optimising: hero images get preload and
   fetchpriority, images and video get width and height, and space is
   reserved for ads and embeds, so speed work does not create CLS.
10. Record each change in `data/reporting-templates/fix-tracker.md` with
    before measurements, date shipped, and after measurements from the same
    tool, URL, and settings. Unmeasured changes are not claimed as wins.

## Output
- A measurement table: template, URL, tool, device, date, and key timings,
  with field and lab data labeled separately and never blended.
- A bottleneck summary in fix order: server, assets, rendering, third
  parties, each with the evidence that puts it there.
- A fix list with owner, expected mechanism (not invented savings figures),
  and the exact re-test that will verify each change.
- Untested templates or layers marked "not checked", with tests requested.
- No invented numbers or statistics anywhere in the report.
- No ranking guarantee is made; faster pages help users and remove a
  technical drag, they do not promise positions or conversions.
- Never recommend cloaking, doorway pages, or hidden text, including serving
  a lightweight page only to speed-test tools or crawlers.

## Quality bar
- Before and after numbers come from the same tool, URL, and settings, with
  dates, so comparisons are honest.
- Every recommended fix traces to a measured bottleneck on this site, not a
  copied checklist item with no evidence behind it.
- Third-party removals name the business owner who approved losing the tool.
- Mobile results lead the report unless field data shows desktop dominance,
  and that data is cited when it changes the order.

## Failure fixes
- Optimisations shipped but timings did not move: verify changes are live in
  production, caches were cleared, and the tested template is the one that
  changed; re-measure before stacking more changes on top.
- TTFB stays high after caching work: profile the application and database,
  check for uncached dynamic pages and slow external calls, and escalate to
  hosting with dated log evidence rather than guessing.
- Site got faster in lab but users still complain: check field data and
  real-device conditions, third-party behaviour after load, and interaction
  delays; lab conditions may not match the audience's devices or networks.
- A plugin or theme update reintroduced bloat: diff asset weight against the
  fix tracker baseline, disable the offending feature, and re-test.
- Images are the main weight but the user cannot re-export them: use CDN or
  platform image resizing and modern formats at delivery time instead.
- User asks for a speed score target: redirect to measured timings and
  field thresholds, and explain scores vary between runs and tools.
