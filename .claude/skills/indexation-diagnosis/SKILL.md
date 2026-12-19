---
name: indexation-diagnosis
description: Diagnose why pages are not indexed using the Search Console Page Indexing report and URL Inspection. Use when the user asks why a page is not indexed, what a Page Indexing reason means, or why indexed counts dropped.
---

# Indexation Diagnosis

Not every URL should be indexed. The goal is that canonical pages that matter
are indexed, duplicates resolve to them, and every exclusion reason is
understood rather than feared.

## When to use it
- The user asks why a page or section is missing from Google's index.
- The Page Indexing report shows growing excluded counts or a new reason.
- Indexed page count dropped, or a launch or migration needs index checks.
- The user is repeatedly requesting indexing with no result and wants to know why.
- Canonical choices by Google differ from the site's declared canonicals.
- Do not use this skill for pure crawl-rate problems on large sites; that is
  crawl-optimization, though the two often hand findings to each other.

## Inputs needed — do not guess
- Read `data/site.json` for the domain, platform, and which sections matter.
- Use `data/gsc-templates/gsc-technical-sheet.md` for the Page Indexing
  export: reason, URL count, example URLs, and export date are all required.
- A dated crawl export in `data/crawl-templates/crawl-data-sheet.md` to
  cross-check status codes, canonicals, and noindex directives.
- URL Inspection results for specific pages the user cares about, with the
  date inspected. Without them, single-page claims are "not checked".
- If no Search Console export exists, say indexation state is not checked
  and ask for the export; never estimate indexed counts from memory.
- Empty fields are questions, not values to invent. Sample data in templates
  stays labeled as sample and is never reported as this site's data.
- Ask which pages must be indexed for the business, so effort goes there
  first instead of chasing every excluded URL equally.

## Exact steps
1. Read the Page Indexing reasons with their counts and example URLs, and
   sort them into real problems, expected exclusions, and needs-evidence.
2. Server error 5xx: Google could not fetch the page. Check the error log
   and server health first; fix the errors, then let Google recrawl.
3. Redirect error: chains that are too long, loops, or redirects to blocked
   or error URLs. Point every redirect at the final 200 URL in one hop.
4. Blocked by robots.txt: confirm the block is intended. If the page should
   be indexed, remove the disallow; remember disallow stops crawling, not
   indexing, and a noindex behind a disallow can never be seen.
5. URL marked noindex: confirm intent page by page. Accidental noindex from
   templates, staging settings, or SEO plugins is a common launch bug.
6. Not found 404 is usually fine for genuinely removed pages; do not chase
   it. Blocked 403 and other 4xx need checking, because they can hide real
   pages behind bot rules or login walls.
7. Soft 404 means a 200 page that looks empty or like an error; this needs
   fixing. Return a real 404 for dead pages, or add genuine content and
   proper status handling for live ones.
8. Alternate page with proper canonical is fine and expected. Duplicate
   without user-selected canonical, and Duplicate where Google chose a
   different canonical, mean canonical signals conflict: align canonical tag,
   internal links, sitemap, and redirects on one chosen URL.
9. Crawled - currently not indexed usually signals quality, duplication, or
   weak internal links. Improve the page and its internal linking; do not
   resubmit repeatedly, which does not change Google's assessment.
10. Discovered - currently not indexed means Google knows the URL but has
    not crawled it yet. Strengthen internal links, include it in the sitemap
    if it is canonical, and check server load is not throttling crawl.
11. For single important pages, use URL Inspection to see Google's view:
    last crawl, canonical chosen, and rendering. Log confirmed issues in
    `data/audit-templates/site-error-log.md` and actions in
    `data/reporting-templates/fix-tracker.md` with dates and re-check plan.

## Output
- A reason-by-reason table: reason, count from the dated export, verdict
  (fix, expected, or monitor), example URLs, and the exact action.
- A short list of pages that matter and are not indexed, separated from
  bulk exclusions that are correct behaviour.
- Canonical conflicts named explicitly: declared canonical versus Google's
  chosen canonical, with the signals to align.
- Every number traced to a dated Search Console export or crawl; anything
  without data marked "not checked". No invented indexation statistics.
- No ranking guarantee is made; fixing indexation makes pages eligible to
  rank, it does not promise positions or traffic.
- Never recommend cloaking, doorway pages, or hidden text to force indexing.

## Quality bar
- Expected exclusions are called expected, so the user does not waste effort
  "fixing" alternate canonicals or genuine 404s.
- Each fix addresses the cause named by the reason, not a generic resubmit.
- Counts are quoted with export date; stale exports are flagged as stale.
- Advice distinguishes canonical pages that matter from URLs that should
  stay excluded, and says so plainly.

## Failure fixes
- Page still not indexed after fixes: re-inspect the URL, confirm the live
  page returns 200, is crawlable, has no noindex, and self-canonicals; then
  check internal links actually point to it from indexed pages.
- Google keeps choosing a different canonical: look for conflicting signals
  in redirects, sitemap entries, internal links, and near-duplicate content;
  align all of them, then wait for recrawl rather than resubmitting daily.
- Soft 404s keep returning: check whether empty search, filter, or category
  pages return 200; give them real content, a proper 404, or noindex with
  crawl allowed so Google can see the directive.
- Indexed count fell after a migration: compare old and new URL sets,
  redirect mapping, robots.txt, and noindex settings before assuming a
  quality problem; log gaps in the site error log with dates.
- User wants every excluded URL indexed: explain why duplicates, parameters,
  and thin utility pages should stay out, and agree the must-index list.
- No Search Console access: work from crawl data only, label indexation
  state "not checked", and request the Page Indexing export by name.
