# Crawl Data Sheet

Use one copy of this sheet per crawl. Fill it only from a real crawl export
(for example Screaming Frog, Sitebulb, or an equivalent crawler) or from
Google Search Console. Record the source and the date for every number.
If something was not measured, write **not checked** — never estimate,
never round from memory, and never invent a count.

---

## Crawl identification

| Field | Value |
|---|---|
| Site / domain | |
| Crawl date | |
| Tool used (name + version if known) | |
| Crawl source file / export name | |
| Start URL | |
| Crawl settings that matter (rendering on/off, respect robots.txt, user-agent, max URLs) | |
| Who ran the crawl | |

## Coverage

| Metric | Count | Source + date |
|---|---|---|
| URLs crawled (total) | | |
| HTML pages crawled | | |
| Indexable pages | | |
| Non-indexable pages | | |
| URLs blocked by robots.txt | | |
| URLs with noindex | | |

## Status code breakdown

| Status code | Count | Example URLs (real, from the export) | Source + date |
|---|---|---|---|
| 200 | | | |
| 301 | | | |
| 302 / 307 / 308 | | | |
| 404 | | | |
| 410 | | | |
| 5xx | | | |
| Other / no response | | | |

## Canonical issues

| Issue | Count | Example URLs (real, from the export) | Source + date |
|---|---|---|---|
| Canonical points to a different URL | | | |
| Canonical points to a non-indexable URL | | | |
| Canonical points to a redirect | | | |
| Canonical points to a 404 / 5xx | | | |
| Missing canonical | | | |
| Multiple canonical tags | | | |
| Google-selected canonical differs from declared (from GSC URL Inspection) | | | |

## Redirects

| Issue | Count | Example chains (real, from the export) | Source + date |
|---|---|---|---|
| Redirect chains (2+ hops) | | | |
| Redirect loops | | | |
| Temporary redirects that look permanent | | | |
| Internal links pointing to redirecting URLs | | | |
| Redirects to irrelevant / homepage targets | | | |

## Orphan pages and depth

| Metric | Count / value | How it was determined | Source + date |
|---|---|---|---|
| Orphan pages (no internal links found) | | | |
| Pages only found via sitemap | | | |
| Maximum crawl depth | | | |
| Important pages deeper than expected (list them) | | | |

Note: an orphan count is only as complete as the crawl and sitemap it was
compared against. State what the comparison set was, or mark it not checked.

## Title and meta issues

| Issue | Count | Example URLs (real, from the export) | Source + date |
|---|---|---|---|
| Missing title | | | |
| Duplicate titles | | | |
| Missing meta description | | | |
| Duplicate meta descriptions | | | |
| Missing H1 | | | |
| Multiple H1s | | | |

## Other findings from this crawl

| Finding | Evidence (export field / URL) | Severity (high / medium / low) |
|---|---|---|
| | | |

## Not checked in this crawl

List everything this crawl did not cover, so nobody mistakes silence for a pass:

- [ ] JavaScript-rendered content compared with raw HTML — not checked / checked (delete one)
- [ ] Log files compared with crawl data — not checked / checked
- [ ] Google Search Console data compared with crawl data — not checked / checked
- [ ] Other gaps:

## Rules

1. Every number needs a source and a date. No source, no number.
2. Example URLs must be copied from the real export, never made up.
3. Blank or unknown means **not checked** — write those words, do not leave
   silent gaps and do not fill them with estimates.
4. Keep the raw export file with this sheet so any finding can be re-verified.
