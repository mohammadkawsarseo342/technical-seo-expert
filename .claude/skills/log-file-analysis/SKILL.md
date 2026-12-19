---
name: log-file-analysis
description: "Analyse server log files to see how search and AI crawlers actually crawl a site. Use when the user asks for log file analysis, Googlebot crawl behaviour, crawl budget waste, bot traffic by section, or whether important pages are being crawled."
---

## When to use it

Use this skill when real crawler behaviour matters more than what tools predict.

- The user asks which pages Googlebot crawls, how often, and what it ignores.
- A large site suspects crawl waste on parameters, facets, search pages, or soft 404s.
- New or important pages seem undiscovered despite sitemap and internal links.
- The owner wants to know which AI crawlers visit and how heavily.
- A migration or robots.txt change needs before/after crawl evidence.
- Do not use logs to claim indexing or ranking; logs show crawling only.

## Inputs needed — do not guess

Log analysis is only as honest as the raw data and its date range.

- `data/site.json`: domain, host/CDN, log location, timezone, and recorded crawler decisions.
- Raw access logs for a defined date range, with source system and export date recorded.
- `data/crawl-templates/log-file-sheet.md` for structuring segments, counts, and findings.
- A dated crawl export and the sitemap URL list for comparison against crawled URLs.
- GSC indexation data for the same period, recorded in `data/gsc-templates/gsc-technical-sheet.md`.
- `data/audit-templates/technical-audit-checklist.md` and `data/audit-templates/site-error-log.md`.
- Confirmation of which fields logs contain: timestamp, IP, user-agent, URL, status, bytes.
- Honesty rule: every figure comes from the supplied logs with date range and source attached.
- Honesty rule: periods or bots not present in the data are labelled "not checked", never estimated.
- Honesty rule: an empty field means ask for the data; sample log lines are labelled sample data.
- Privacy rule: handle IP addresses carefully, aggregate results, and never publish raw visitor IPs.

## Exact steps

1. Record log source, date range, timezone, total lines, and any sampling or rotation gaps.
2. Parse fields consistently; separate bots from human traffic before drawing any conclusion.
3. Verify Googlebot by reverse DNS or published IP ranges; never trust the user-agent alone.
4. Apply the same verification mindset to other search bots where verification methods exist.
5. Segment verified bots: Googlebot smartphone, Googlebot desktop, other search, AI crawlers.
6. Name AI crawlers separately, such as training, search, and user-triggered agents, per owner policy.
7. Count requests, unique URLs, and status-code distribution per bot segment.
8. Break crawl frequency down by site section, template, and URL pattern.
9. Identify important pages never crawled in the period and check links, sitemap, and robots rules.
10. Identify heavily crawled low-value areas: parameters, facets, sorting, internal search, calendars.
11. Flag wasted crawl on soft 404s, error pages, redirect chains, and duplicate variants.
12. Check status codes served to bots: 200, 301, 404, 410, 5xx, and any bot-specific anomalies.
13. Compare crawled URLs against the sitemap: crawled but not listed, listed but never crawled.
14. Compare crawl evidence with GSC indexation for the same period, keeping the concepts separate.
15. State explicitly that logs show crawling, not indexing, ranking, or traffic value.
16. Look at crawl timing around launches, migrations, or robots.txt changes for cause and effect.
17. Check response size and error spikes that may indicate server strain under bot load.
18. Aggregate IP-level data; report patterns, not identifiable visitor addresses.
19. Recommend crawl controls only where waste is proven: internal links, canonicals, robots rules.
20. Remember robots.txt Disallow stops crawling, not indexing, when proposing blocks.
21. Never recommend cloaking, doorway pages, hidden text, or fake reviews/ratings to steer bots.
22. Prioritise fixes by proven crawl share and page importance, not by invented percentages.
23. Define the follow-up measurement: same segments, same period length, after changes ship.
24. Re-run the analysis on fresh logs and compare like with like, with dates stated.
25. Record findings and decisions in `data/crawl-templates/log-file-sheet.md` and the error log.
26. Note every gap: missing days, unverified bots, or truncated logs, as "not checked".

27. Compare bot crawl of new URLs against their publication dates to measure discovery lag.
28. Check whether sitemap-listed URLs are crawled soon after submission or ignored for weeks.
29. Segment error responses by template to find broken sections bots hit repeatedly.
30. Watch for crawl spikes after releases that signal redirect loops or parameter explosions.
31. Cross-check robots.txt changes against subsequent bot behaviour in the logs.
32. Archive the analysed log extract and segment definitions so the next run is comparable.

## Output

Deliver evidence about crawler behaviour with its limits stated up front.

- Data summary: log source, date range, timezone, line count, gaps, and verification method.
- Bot segment table: verified bot, requests, unique URLs, status mix, and top sections.
- Section table: crawl frequency by area, with important-but-uncrawled pages named.
- Waste report: parameter, facet, soft-404, and error crawl, quantified from the logs only.
- Reconciliation: log-crawled vs sitemap vs GSC indexation, each with date and source.
- Prioritised recommendations tied to specific proven patterns, with expected crawl effect.
- Privacy note confirming IPs were aggregated and no raw visitor data is included.
- A plain statement that crawling evidence carries no guarantee of indexing or ranking.

## Quality bar

- Googlebot and other bots are verified, not identified by user-agent string alone.
- Every number traces to the supplied logs with date range, source, and segment defined.
- Smartphone and desktop Googlebot, other search bots, and AI crawlers are reported separately.
- Comparisons use like-for-like periods and identical segment definitions.
- Crawling, indexing, and ranking are never conflated in findings or recommendations.
- IP addresses are aggregated and handled as personal data throughout.
- Missing periods or unverified segments are marked "not checked"; nothing is extrapolated silently.
- No invented crawl-budget figures and no ranking guarantee; guarantee appears only in negations.
- Discovery lag for new URLs is measured from publication date to first verified bot hit.
- Sitemap submission dates are compared with first-crawl dates for listed URLs.
- Error responses are segmented by template, not reported as one site-wide lump.
- Post-release crawl spikes were checked for loops and parameter explosions.
- Robots.txt changes are verified against observed bot behaviour afterwards.
- Segment definitions are archived so future analyses remain like-for-like.

## Failure fixes

- Logs too short or gappy: request a longer complete range and limit conclusions to what exists.
- Bot verification fails: treat the traffic as unverified and exclude it from Googlebot findings.
- CDN logs differ from origin logs: state which source was used and analyse one consistently.
- Important pages uncrawled: fix internal links and sitemap inclusion before blaming crawl budget.
- Parameter crawl dominates: clean internal links, canonicalise, and consider targeted robots rules.
- Bots receive 5xx errors: escalate server capacity or bot-rate issues with dated log evidence.
- AI crawler load is heavy: revisit the recorded owner decision in `data/site.json` with real counts.
- If raw logs are unavailable, say "not checked" and request them instead of estimating behaviour.
