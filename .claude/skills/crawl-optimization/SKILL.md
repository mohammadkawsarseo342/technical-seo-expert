---
name: crawl-optimization
description: Diagnose crawl budget waste, robots.txt problems, and crawl errors from real crawl and log data. Use when the user asks about crawl budget, robots.txt, Googlebot not crawling pages, faceted navigation bloat, or crawl stats.
---

# Crawl Optimization

Crawl budget is Google's crawl capacity limit combined with crawl demand for
a site. It mainly matters for large sites; for a small site, first check for
plain blockers before calling anything a budget problem.

## When to use it
- The user asks why Googlebot rarely crawls new or updated pages.
- Crawl stats or log files show heavy crawling of filters, parameters, or
  duplicate URL patterns instead of important pages.
- robots.txt needs writing, reviewing, or fixing after a blocking mistake.
- A large catalogue, faceted navigation, or parameter-heavy site is in scope.
- Server errors, slow responses, or 429 responses appear in crawl data.
- Do not use this skill to explain why a crawled page is not indexed; that
  belongs to indexation-diagnosis.

## Inputs needed — do not guess
- Read `data/site.json` for domain, platform, approximate URL count, and
  whether faceted navigation or URL parameters generate extra URLs.
- Use `data/crawl-templates/crawl-data-sheet.md` for the crawl export and
  `data/crawl-templates/log-file-sheet.md` for server log or crawl stats data.
- Every figure needs a date range and source: crawl tool, Search Console
  crawl stats, or raw logs. Undated numbers are unverified; say so.
- The live robots.txt content, fetched or pasted by the user, with its date.
- If log data is missing, crawl-demand claims are "not checked"; ask for a
  dated log export instead of estimating Googlebot behaviour.
- Empty fields are questions to ask, never values to invent. Sample rows in
  any template must stay labeled as sample data.
- Ask which URL patterns the business actually wants indexed; budget advice
  without that list would be guessing at priorities.

## Exact steps
1. Size the problem first: compare indexable URL count from the crawl sheet
   against crawl activity in the log sheet for the same date range. If the
   site is small and crawling is light, look for blockers, not budget waste.
2. Check server health, because it sets the crawl rate: slow TTFB, 5xx
   errors, and 429 responses all make Google crawl more cautiously. Record
   error rates from the log sheet with dates, not impressions.
3. Follow Google's own order of work: consolidate duplicate URLs first, then
   block unimportant URLs that cannot be consolidated, return 404 or 410 for
   removed pages, clear soft 404s, keep the sitemap current with honest
   lastmod values, and avoid long redirect chains.
4. Hunt the classic budget leaks: faceted navigation combinations and action
   parameters such as sorting, session, or tracking parameters. Block
   non-indexable filter combinations in robots.txt, or better, do not
   generate or link them in the first place.
5. Audit robots.txt line by line. Remember disallow stops crawling, not
   indexing; a disallowed URL can still be indexed without content. A noindex
   directive needs the page to be crawled to be seen, so never combine
   robots.txt disallow and noindex on the same URL.
6. Remember Googlebot ignores crawl-delay, and Google's parser supports only
   user-agent, allow, disallow, and sitemap directives. Remove or flag any
   other directive instead of relying on it.
7. Check the sitemap: only canonical, indexable, 200-status URLs belong in
   it, lastmod must reflect real change dates, and it should be referenced
   from robots.txt and submitted in Search Console.
8. Verify redirect chains from the crawl sheet: every chain should resolve
   to the final 200 URL in one hop; loops and chains through blocked URLs
   are logged in `data/audit-templates/site-error-log.md`.
9. Record each change in `data/reporting-templates/fix-tracker.md` with the
   pattern affected, evidence, date, and the re-check export needed.
10. Re-check with a fresh dated crawl and log export after changes ship;
    compare crawl share by URL pattern before claiming improvement.

## Output
- A crawl summary: date range, source, total crawl activity, and share by
  URL pattern, with every number traced to the named export.
- A waste list: patterns consuming crawl with no indexation value, each with
  example URLs from the data and the chosen treatment from step 3.
- A corrected robots.txt with a plain-English note per rule, plus warnings
  where disallow and noindex conflict.
- Server-health findings: 5xx, 429, and slow-response evidence with dates.
- Areas with no data marked "not checked", with the export that would close
  the gap. No invented crawl statistics, ever.
- No ranking guarantee is made; this work frees crawl capacity for pages
  that matter and removes blockers, and results depend on Google's demand.
- Never recommend cloaking, doorway pages, or hidden text as a crawl tactic.

## Quality bar
- Every claim about Googlebot behaviour cites log or crawl-stats data with
  its date range, or is labeled "not checked".
- robots.txt rules are tested against example URLs from the real crawl
  before being handed over, including one URL that must stay crawlable.
- Budget advice matches site size; small sites get blocker fixes, not
  elaborate budget engineering they do not need.
- Sitemap and lastmod advice is honest: no fake freshness dates.

## Failure fixes
- Important pages stopped being crawled after a robots.txt change: diff the
  old and new file, test the affected URLs against each rule, and revert the
  offending rule first, then re-check in Search Console URL Inspection.
- Disallowed pages still appear in the index: explain that disallow blocks
  crawling, not indexing; to remove them, allow crawling and serve noindex,
  or use the removals tool for urgent cases, then keep noindex in place.
- Crawl waste persists after blocking filters: check whether internal links
  still generate those URLs; blocking crawl while linking everywhere leaves
  the URLs discoverable, so remove or consolidate the links too.
- Server returns 429 or 5xx under crawl load: fix capacity and response time
  before any robots.txt tuning; Google is already backing off to protect it.
- No logs available: work from Search Console crawl stats and the crawl
  sheet only, label demand-side conclusions "not checked", and request logs.
- User asks to block competitors or scrapers via robots.txt: explain it is
  advisory for well-behaved crawlers only and is not access control.
