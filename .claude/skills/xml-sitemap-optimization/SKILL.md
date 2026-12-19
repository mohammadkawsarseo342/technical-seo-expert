---
name: xml-sitemap-optimization
description: "Audit, clean, split, and validate XML sitemaps so they list only canonical indexable URLs. Use when the user asks to fix a sitemap, check submitted versus indexed pages, add or remove URLs, split a large sitemap, or diagnose sitemap errors in Google Search Console."
---

## When to use it

Use this skill when sitemap quality may be wasting crawl attention or hiding indexation problems.

- The user asks to create, audit, clean, split, or resubmit an XML sitemap or sitemap index.
- Google Search Console reports sitemap errors, unreadable files, or submitted pages not indexed.
- A migration, redesign, new section, or large catalogue launch changed the URL inventory.
- The sitemap contains redirects, parameters, login pages, or pages the owner does not want indexed.
- Crawl data and sitemap data disagree about which URLs matter.
- Do not use it as a substitute for fixing indexation, canonical, robots.txt, or internal-link problems.

## Inputs needed — do not guess

Collect evidence before recommending any change; an empty field means ask, never invent.

- `data/site.json`: domain, preferred host/protocol, CMS, sitemap URL(s), owner, and last audit date.
- Current sitemap index and every child sitemap, fetched live, with fetch date and HTTP status.
- A dated crawl export with URL, status code, canonical, indexability, and robots directives.
- Google Search Console sitemap and submitted-pages data, exported with its date range and source.
- `data/gsc-templates/gsc-technical-sheet.md` for recording GSC figures exactly as shown.
- `data/audit-templates/technical-audit-checklist.md` and `data/audit-templates/site-error-log.md`.
- Known URL rules: parameter patterns, faceted navigation, search/login/cart/account areas.
- Honesty rule: use only actual crawl, GSC, or export data with date and source attached.
- Honesty rule: anything not fetched or tested is labelled "not checked", never assumed clean.
- Honesty rule: sample URLs or sample rows must be labelled as sample data.
- If access to GSC or a crawl is missing, say what is missing and limit conclusions accordingly.

## Exact steps

1. Fetch the sitemap index and each child file; record URL, status, size, URL count, and fetch date.
2. Confirm each file is valid XML, UTF-8, reachable without authentication, and served with a 200 status.
3. Check limits: no file may exceed 50,000 URLs or 50MB uncompressed; split before either limit.
4. Split large sets by type or section (pages, posts, products, categories) behind a sitemap index.
5. Join sitemap URLs to the crawl export on the exact URL string; do not normalise away differences.
6. Flag every sitemap URL that returns a redirect, 4xx, or 5xx; only final 200 URLs belong here.
7. Flag noindex URLs, robots-blocked URLs, and URLs canonicalised to a different URL; remove them.
8. Flag parameter, session, tracking, internal-search, login, cart, checkout, and account URLs.
9. Keep only canonical, indexable, 200 URLs that the owner genuinely wants in search results.
10. Check the reverse gap: indexable canonical crawl URLs missing from the sitemap, by section.
11. Decide per gap whether the page should be in the sitemap or is intentionally excluded; ask if unsure.
12. Verify one host/protocol form only: no mixed www/non-www, http/https, or trailing-slash variants.
13. Audit lastmod: keep it only when it reflects a significant content change, verifiably and consistently.
14. Remove lastmod values that merely repeat build/deploy time or change on every regeneration.
15. Do not spend effort on priority or changefreq; Google ignores both, so drop or leave them untouched.
16. Reconcile three views: sitemap URLs, crawl indexable URLs, and GSC submitted-pages view.
17. Record counts per view with date and source; investigate differences instead of averaging them away.
18. For submitted-but-not-indexed URLs, check quality, duplication, canonical choice, and internal links.
19. Remember a sitemap is a hint, not a guarantee of crawling or indexing; say so in the report.
20. Note that the sitemap ping endpoint was retired in 2023; submit via GSC or robots.txt instead.
21. Reference the sitemap index in robots.txt with a full absolute `Sitemap:` line.
22. Regenerate from the CMS/database source of truth; never hand-edit a generated file as the fix.
23. Re-fetch the new files, recount URLs, and re-run the status/canonical/indexability join.
24. Resubmit in GSC only after validation, then record submission date and the status GSC returns.
25. Log every removed URL class and reason in `data/audit-templates/site-error-log.md`.
26. Never use cloaking, doorway pages, hidden text, or fake reviews/ratings to chase indexation.

27. Check image, video, and news sitemap extensions only where those media types genuinely exist.
28. Confirm alternate-language annotations, if present in sitemaps, match the hreflang implementation.
29. Test a random dated sample from each child file for status, canonical, and indexability.
30. Compare URL counts before and after cleanup and explain every material change by reason class.
31. Schedule regeneration checks after catalogue imports, migrations, and template releases.
32. Hand the developer the generation rules, not just a one-off cleaned file to upload.

## Output

Deliver a sitemap audit the owner can act on without re-running the analysis.

- Summary table: each sitemap file, URL count, size, status, fetch date, and pass/fail per check.
- Removal list grouped by reason: redirect, error, noindex, blocked, non-canonical, parameter, private.
- Addition list: indexable canonical URLs missing from the sitemap, grouped by section.
- Reconciliation table: sitemap vs crawl vs GSC submitted pages, each with date and source.
- The corrected sitemap structure: index plus child files, with the split logic explained.
- Exact next actions for the developer or CMS settings, in priority order.
- A plain statement that inclusion is a hint with no guarantee of crawling, indexing, or ranking.
- Update `data/gsc-templates/gsc-technical-sheet.md` and the site error log with dated results.
- Label any illustrative URL rows as sample data; real counts come only from the dated exports.

## Quality bar

- Every URL in the final sitemap is canonical, indexable, returns 200, and is not robots-blocked.
- No file exceeds 50,000 URLs or 50MB uncompressed; splits sit behind one sitemap index.
- Host, protocol, and trailing-slash form match the canonical form used across the site.
- lastmod is present only where it is consistently and verifiably accurate, or it is removed.
- Counts reconcile across sitemap, crawl, and GSC, or every difference has a named explanation.
- Every number carries its date and source; untested areas are marked "not checked".
- No invented statistics, no ranking promises, and no guarantee language except in negations.
- The fix is made at the generation source so the next regeneration stays clean.
- A dated sample from every child sitemap was spot-checked live, not only joined to crawl data.
- Removed-URL classes are counted and explained; no silent mass deletion goes unreported.
- The sitemap index, robots.txt reference, and GSC submission all point to the same live files.
- Regeneration after a test content change produces a clean file without manual intervention.
- Image/video/news extensions, where used, reference only live canonical host pages.
- The owner can state which URL types are deliberately excluded and why.

## Failure fixes

- GSC says "couldn't fetch": check status, redirects, robots blocking, server errors, and file size first.
- GSC shows far fewer discovered pages: look for blocked resources, wrong host form, or a stale index file.
- Submitted pages stay unindexed: treat it as a quality/canonical/internal-link issue, not a sitemap issue.
- Sitemap regenerates dirty URLs: fix the CMS query, plugin settings, or template, then regenerate.
- lastmod changes daily with no content change: remove lastmod until the source data is trustworthy.
- Child sitemap exceeds limits after growth: split by section and update the index and robots.txt line.
- Parameter URLs keep reappearing: fix internal links and canonicals; the sitemap alone will not stop them.
- Two sitemap systems conflict (plugin plus custom): keep one source of truth and remove the other.
- If evidence is missing, report "not checked" and request the crawl or GSC export instead of guessing.
