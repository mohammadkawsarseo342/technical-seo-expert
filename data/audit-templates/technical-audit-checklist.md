# Technical Audit Checklist

Work through every group. For each item set the status to **pass**, **fail**,
or **not checked**, and put the evidence in the evidence column: the tool,
report, URL, or file the judgement came from, with a date.

Rules:

- **Not checked is an honest answer.** Never mark pass because nothing looked
  wrong at a glance, and never guess a status to complete the table.
- A fail needs evidence: at least one real example URL or report reference.
- A pass needs evidence too: what was looked at, and when.
- Delete rows that genuinely do not apply to this site only after writing
  "not applicable — [reason]" in the status column. Do not silently drop them.

Site: ______________________  Audit date: ____________  Auditor: ____________

---

## 1. Crawl

| # | Check | Status (pass / fail / not checked) | Evidence (source + date) |
|---|---|---|---|
| 1.1 | Important pages are crawlable (not blocked by robots.txt, login, or geo rules) | | |
| 1.2 | Crawl budget is not visibly wasted on parameters, faceted URLs, or internal search | | |
| 1.3 | Server responds without frequent 5xx errors to crawlers | | |
| 1.4 | No redirect chains or loops on important URLs | | |
| 1.5 | Internal links point to final URLs, not redirecting URLs | | |
| 1.6 | URL parameters are handled consistently (canonicals / internal linking) | | |
| 1.7 | Crawl data compared with log files and/or GSC (state which) | | |

## 2. Indexation

| # | Check | Status | Evidence (source + date) |
|---|---|---|---|
| 2.1 | GSC Page Indexing report reviewed, reasons and counts recorded with date | | |
| 2.2 | Important pages are indexed (spot-checked in GSC URL Inspection) | | |
| 2.3 | Noindex is used only where intended | | |
| 2.4 | No important page is excluded by accident (robots, noindex, canonical, soft 404) | | |
| 2.5 | Thin / duplicate / low-value pages are handled deliberately, not by accident | | |
| 2.6 | "Crawled — currently not indexed" and "Discovered — currently not indexed" reviewed | | |
| 2.7 | Manual actions report checked in GSC | | |
| 2.8 | Security issues report checked in GSC | | |

## 3. Site architecture

| # | Check | Status | Evidence (source + date) |
|---|---|---|---|
| 3.1 | Important pages are reachable within a reasonable click depth from the homepage | | |
| 3.2 | URL structure is consistent and descriptive | | |
| 3.3 | No orphan pages among important content | | |
| 3.4 | Pagination is crawlable and handled consistently | | |
| 3.5 | Faceted navigation / filters do not create uncontrolled URL growth | | |
| 3.6 | Breadcrumbs exist where the site structure calls for them | | |

## 4. Internal links

| # | Check | Status | Evidence (source + date) |
|---|---|---|---|
| 4.1 | Important pages receive internal links from relevant pages | | |
| 4.2 | No broken internal links (404 targets) of significance | | |
| 4.3 | Anchor text is descriptive, not all identical or empty | | |
| 4.4 | Links use crawlable `<a href>` elements, not only JavaScript handlers | | |
| 4.5 | Footer / navigation links do not dilute or misdirect to low-value pages | | |
| 4.6 | New important content gets internal links when published | | |

## 5. XML sitemap

| # | Check | Status | Evidence (source + date) |
|---|---|---|---|
| 5.1 | Sitemap exists and is submitted in GSC | | |
| 5.2 | Sitemap contains only canonical, indexable, 200-status URLs | | |
| 5.3 | No redirecting, noindex, blocked, or 404 URLs in the sitemap | | |
| 5.4 | lastmod values are accurate, not all identical or auto-generated wrongly | | |
| 5.5 | Sitemap is referenced in robots.txt | | |
| 5.6 | Sitemap index / split files are valid and within size limits | | |
| 5.7 | GSC sitemap report shows discovered URLs without errors | | |

## 6. robots.txt

| # | Check | Status | Evidence (source + date) |
|---|---|---|---|
| 6.1 | robots.txt exists, is reachable, and returns 200 | | |
| 6.2 | No important section is disallowed by mistake | | |
| 6.3 | CSS / JS / image resources needed for rendering are not blocked | | |
| 6.4 | Rules match the owner's AI crawler policy (see `data/site.json`) | | |
| 6.5 | Noindex is not relied on inside robots-blocked URLs | | |
| 6.6 | Staging / dev rules have not leaked onto production | | |

## 7. Canonicals and duplicates

| # | Check | Status | Evidence (source + date) |
|---|---|---|---|
| 7.1 | Indexable pages have a self-referencing canonical (or a deliberate alternative) | | |
| 7.2 | Canonicals point to indexable, 200-status, final URLs | | |
| 7.3 | No conflicting signals (canonical vs sitemap vs internal links vs hreflang) | | |
| 7.4 | Duplicate versions (www / non-www, http / https, trailing slash, parameters) resolve to one version | | |
| 7.5 | Google-selected canonical matches declared canonical on spot-checked pages | | |
| 7.6 | Near-duplicate pages are consolidated or differentiated deliberately | | |

## 8. Core Web Vitals and speed

| # | Check | Status | Evidence (source + date) |
|---|---|---|---|
| 8.1 | GSC Core Web Vitals report reviewed for mobile and desktop, with date | | |
| 8.2 | LCP status recorded from field data where available | | |
| 8.3 | INP status recorded from field data where available | | |
| 8.4 | CLS status recorded from field data where available | | |
| 8.5 | Lab tests (for example PageSpeed Insights) labelled as lab data, not field data | | |
| 8.6 | Largest images / hero media are sized and compressed appropriately | | |
| 8.7 | Render-blocking resources and unused JS/CSS reviewed | | |
| 8.8 | Server response time (TTFB) checked | | |

## 9. JavaScript rendering

| # | Check | Status | Evidence (source + date) |
|---|---|---|---|
| 9.1 | Main content and links are present in rendered HTML | | |
| 9.2 | Raw HTML vs rendered HTML compared on key templates | | |
| 9.3 | Titles, meta tags, canonicals, and structured data survive rendering | | |
| 9.4 | No content depends on user interaction (click / scroll) to exist in the DOM | | |
| 9.5 | Rendering errors checked (GSC URL Inspection / rendered screenshot) | | |
| 9.6 | Soft 404s from client-side routing checked | | |

## 10. Structured data / schema

| # | Check | Status | Evidence (source + date) |
|---|---|---|---|
| 10.1 | Schema types in use match the page's visible content | | |
| 10.2 | No fake, self-serving, or invisible-content markup | | |
| 10.3 | Key templates validated in the Rich Results Test / Schema Markup Validator | | |
| 10.4 | GSC enhancement reports reviewed for errors | | |
| 10.5 | No retired rich-result types relied on (see `data/schema-templates/schema-examples.md`) | | |
| 10.6 | Required properties present for each type in use | | |

## 11. hreflang and international

| # | Check | Status | Evidence (source + date) |
|---|---|---|---|
| 11.1 | hreflang annotations exist where multiple language/region versions exist | | |
| 11.2 | Return tags are present and reciprocal | | |
| 11.3 | Language / region codes are valid | | |
| 11.4 | hreflang URLs are canonical, indexable, 200-status | | |
| 11.5 | x-default is set deliberately, or its absence is a recorded decision | | |
| 11.6 | No automatic redirect forces users/bots into one language version | | |

If the site has a single language/region version, mark this group
"not applicable — single version" with the date that was confirmed.

## 12. HTTPS and security

| # | Check | Status | Evidence (source + date) |
|---|---|---|---|
| 12.1 | Whole site serves over HTTPS with a valid certificate | | |
| 12.2 | http redirects to https in one hop | | |
| 12.3 | No mixed content on key templates | | |
| 12.4 | GSC HTTPS report reviewed, with date | | |
| 12.5 | HSTS present, or its absence is a recorded decision | | |
| 12.6 | No hacked content, spam injections, or unexpected indexed URLs | | |

## 13. Mobile

| # | Check | Status | Evidence (source + date) |
|---|---|---|---|
| 13.1 | Mobile version has the same main content and links as desktop | | |
| 13.2 | Viewport is configured; text is readable without zooming | | |
| 13.3 | Tap targets and layout do not overlap or overflow | | |
| 13.4 | Mobile rendering checked in GSC URL Inspection or equivalent | | |
| 13.5 | Intrusive interstitials do not block main content | | |

---

## Summary

| Group | Pass count | Fail count | Not checked count |
|---|---|---|---|
| Crawl | | | |
| Indexation | | | |
| Architecture | | | |
| Internal links | | | |
| Sitemap | | | |
| robots.txt | | | |
| Canonicals | | | |
| CWV / speed | | | |
| JS rendering | | | |
| Schema | | | |
| hreflang | | | |
| HTTPS / security | | | |
| Mobile | | | |

Counts must come from the statuses actually marked above. Every fail should
also appear in `data/audit-templates/site-error-log.md` and, once agreed,
in `data/reporting-templates/fix-tracker.md`. Every not-checked item must be
named in the audit report's honest-limits section.
