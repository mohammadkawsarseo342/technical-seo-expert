---
name: core-web-vitals
description: Measure and fix LCP, INP, and CLS using field data for pass or fail and lab data for diagnosis. Use when the user asks about Core Web Vitals, LCP, INP, CLS, PageSpeed scores, or the Search Console Core Web Vitals report.
---

# Core Web Vitals

Core Web Vitals are LCP, INP, and CLS. INP replaced FID on 12 March 2024, so
any report still leading with FID is out of date and should be refreshed.

## When to use it
- The user asks whether the site passes Core Web Vitals, or why it fails.
- Search Console's Core Web Vitals report shows URL groups needing improvement.
- A page feels slow to load, laggy to tap, or jumpy while loading.
- The user has PageSpeed Insights results and wants them interpreted.
- A redesign or new template needs a vitals check before or after launch.
- Do not use this skill for general speed work with no vitals framing; that
  is site-speed-optimization, which hands metric-specific fixes back here.

## Inputs needed — do not guess
- Read `data/site.json` for domain, platform, and the templates that matter.
- Field data first: the Search Console Core Web Vitals report or CrUX data,
  recorded in `data/gsc-templates/gsc-technical-sheet.md` with export date,
  device split, and URL groups. Field data decides pass or fail.
- Lab data second: Lighthouse or PageSpeed Insights lab runs, with the exact
  URL tested, device setting, and date. Lab data diagnoses causes.
- If only lab data exists, field status is "not checked"; say so and ask for
  the Search Console report instead of declaring a pass or fail.
- Never invent metric values or percentages of passing URLs. Empty fields
  are questions to ask; sample data stays labeled as sample.
- Ask which templates drive revenue or traffic, so fixes target URL groups
  with real users rather than one hand-picked page.

## Exact steps
1. State the published thresholds before judging anything: LCP good at or
   under 2.5s, poor over 4s; INP good at or under 200ms, poor over 500ms;
   CLS good at or under 0.1, poor over 0.25. Values between good and poor
   need improvement.
2. Assess at the 75th percentile, with mobile and desktop judged separately.
   Averages and single test runs do not decide the verdict.
3. Read field data (CrUX, the Search Console report, 28-day rolling window)
   to decide pass or fail per metric, device, and URL group. Note the date
   range, because fixes take time to move a 28-day window.
4. Use lab data only to diagnose: which element is the LCP element, which
   tasks block interaction, and which elements shift. Lab scores never
   override field verdicts.
5. Fix LCP by attacking its parts: preload the hero image and set
   fetchpriority so it loads early, cut server TTFB, remove or defer
   render-blocking CSS and JS, and load fonts without blocking first paint.
   Confirm the LCP element from data; do not assume it is the hero image.
6. Fix INP by freeing the main thread: break up long tasks, reduce total
   JavaScript, yield to the main thread during heavy work, and debounce
   expensive input handlers. Check third-party scripts as suspects.
7. Fix CLS by reserving space: width and height attributes on images and
   video, reserved slots for ads and embeds, and font-display swap with
   fallback metrics close to the web font so text does not jump.
8. Prioritise by field impact: URL groups with the most real users failing
   a metric come before a single slow page with little traffic.
9. Log each fix in `data/reporting-templates/fix-tracker.md` with metric,
   URL group, evidence, date shipped, and the field re-check date.
10. Re-check in field data after enough of the 28-day window has refreshed;
    use lab runs meanwhile only to confirm the cause is gone.

## Output
- A verdict table: metric, device, URL group, 75th percentile value, date
  range, source, and pass, needs improvement, or poor against thresholds.
- Diagnoses from lab data clearly labeled as lab, never mixed with field.
- A fix list ordered by field impact, each fix tied to the metric part it
  addresses and the template or component to change.
- Anything without field data marked "not checked", with the export needed.
- No invented numbers or statistics; every value names its source and date.
- No ranking guarantee is made; passing vitals removes a drag on experience
  and rankings, it does not promise positions.
- Never recommend cloaking, doorway pages, or hidden text, including serving
  a stripped page only to test tools or crawlers.

## Quality bar
- Field and lab data are never blended into one score or one claim.
- Thresholds, percentile, device split, and date range appear with every
  verdict, so the reader can reproduce the judgement.
- Fixes name the actual LCP element, long task, or shifting element found
  in data, not generic advice copied from a checklist.
- The 28-day field window is explained whenever a fix has shipped but the
  report has not moved yet.

## Failure fixes
- Lab score is green but field data fails: trust the field data. Real
  devices, networks, and third parties differ from the lab; find the failing
  URL groups and diagnose those templates specifically.
- Field data is missing for low-traffic pages: say so, use origin-level or
  URL-group data if available, and label page-level status "not checked"
  rather than substituting a lab run as the verdict.
- LCP fix shipped but LCP did not move: verify the preloaded asset is the
  real LCP element, check TTFB and render-blocking resources again, and
  confirm the change is live on the failing template, not just the homepage.
- INP stays poor after trimming JS: profile interactions on the failing
  template, look for long tasks from third parties and hydration, and break
  or defer the specific handlers the data names.
- CLS returns after ads or embeds load: reserve fixed-height slots, avoid
  injecting content above existing content, and re-check font swap shifts.
- User asks for a perfect 100 score: explain the score is a lab diagnostic,
  field thresholds are the target, and chasing 100 can waste effort.
