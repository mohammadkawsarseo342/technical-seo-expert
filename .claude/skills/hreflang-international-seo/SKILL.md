---
name: hreflang-international-seo
description: "Implement and audit hreflang for multilingual and multi-regional sites. Use when the user asks about hreflang tags, wrong language version ranking, international SEO setup, x-default, language/region codes, or expanding a site into new countries or languages."
---

## When to use it

Use this skill when language or regional versions exist, are planned, or are ranking in the wrong market.

- The user asks to add or fix hreflang annotations in HTML, HTTP headers, or XML sitemaps.
- The wrong language or country version appears in search results for a market.
- A new language, country folder, subdomain, or ccTLD version is launching.
- Crawl tools report missing return tags, invalid codes, or non-canonical hreflang targets.
- Users are auto-redirected by IP or browser language and crawlers may be trapped.
- Do not use hreflang to disguise duplicate doorway pages with no real localised value.

## Inputs needed — do not guess

International targeting fails on small inconsistencies, so map the full set first.

- `data/site.json`: markets served, languages, URL structure, and default language/region.
- A dated crawl of every language/regional version with canonical, status, and indexability.
- The page-mapping table: which URL in each language corresponds to which URL in the others.
- Current hreflang implementation method and where annotations are generated.
- `data/audit-templates/technical-audit-checklist.md` and `data/audit-templates/site-error-log.md`.
- `data/gsc-templates/gsc-technical-sheet.md` for recording any GSC evidence with date and source.
- Business rules: which markets get dedicated content, pricing, currency, and fulfilment.
- Honesty rule: use only actual crawl/export data with date and source; no invented market shares.
- Honesty rule: language versions not crawled are labelled "not checked", never assumed correct.
- Honesty rule: an empty field in the mapping means ask the owner; sample mappings are labelled sample data.
- Confirm translations are real and complete; machine-translated stubs need an honest quality note.

## Exact steps

1. List every language/regional version and its URL pattern: folder, subdomain, ccTLD, or parameter.
2. Build the equivalence map page by page; hreflang links equivalents, not just homepages.
3. Choose one annotation method per site section: HTML head, HTTP headers, or XML sitemap xhtml:link.
4. Use ISO 639-1 language codes, with optional ISO 3166-1 Alpha-2 region codes where needed.
5. Write en-GB, never en-UK; write zh-CN for Simplified Chinese in mainland China conventions.
6. Use a hyphen between language and region, never an underscore such as en_GB.
7. Include a self-referencing hreflang tag on every page in the set, pointing to itself.
8. Ensure reciprocal return tags: if A lists B, B must list A, or the pair is ignored.
9. Publish the full mesh: an identical annotation block listing every version on every page.
10. Add x-default pointing to the fallback page for unmatched languages or a selector page.
11. Annotate only final canonical post-redirect URLs; never redirecting, blocked, or noindex URLs.
12. Make each language version self-canonical; never canonicalise one language to another.
13. Align canonical, internal links, and sitemap entries with the hreflang targets exactly.
14. Remember hreflang is a hint, not a directive; conflicting signals can override it.
15. Avoid auto-redirecting by IP or Accept-Language in a way that blocks crawlers from other versions.
16. Let users switch language/region manually with a visible selector that crawlers can also follow.
17. Check that each version is indexable, returns 200, and is not blocked by robots.txt.
18. Validate with crawl tools: return tags, codes, canonical conflicts, and orphan versions.
19. Note the GSC International Targeting report was removed in 2022; do not plan around it.
20. Check localised signals beyond hreflang: currency, address, phone, shipping, and content quality.
21. For partially translated sites, annotate only pages that truly have equivalents.
22. Never use cloaking, doorway pages, hidden text, or fake reviews/ratings for local markets.
23. Generate annotations from the mapping table/CMS so new pages inherit the full mesh.
24. Re-crawl all versions after deployment and diff annotation blocks for identity.
25. Monitor which version ranks per market with dated checks; record source and date.
26. Log mapping decisions and market rules in `data/site.json` and the site error log.

27. Check language declarations in HTML lang attributes match the hreflang language codes.
28. Confirm translated metadata, headings, and calls to action are genuinely localised per version.
29. Test the language selector with cookies disabled so crawlers are not forced into one locale.
30. Verify sitemap-based annotations, if used, regenerate when translations are added or removed.
31. Plan hreflang updates into the launch checklist for every new market or language.
32. Audit for versions that exist but are unlinked, unannotated, or orphaned from navigation.

## Output

Deliver an implementation map a developer can build without guessing equivalents.

- Market inventory: language, region, URL pattern, annotation method, and crawl date.
- Page-mapping table for templates and key pages, with gaps and untranslated pages named.
- The exact hreflang block per page type, including self-reference and x-default.
- Validation report: missing return tags, invalid codes, canonical conflicts, blocked targets.
- Redirect and language-selector behaviour specification that keeps every version crawlable.
- Developer instructions for generating annotations from the mapping source of truth.
- A plain statement that hreflang is a hint with no guarantee of correct-version ranking.
- Updates to `data/site.json`, the audit checklist, and `data/audit-templates/site-error-log.md`.

## Quality bar

- Every annotated page has a self-referencing tag and reciprocal return tags from all versions.
- Annotation blocks are identical across the full mesh for each equivalent page set.
- Codes are valid ISO language/region pairs with hyphens; no invented or legacy codes remain.
- All targets are canonical, indexable, 200 URLs; each language version is self-canonical.
- x-default exists and points to a sensible fallback that users and crawlers can reach.
- No IP/language auto-redirect prevents crawlers from discovering every version.
- Findings rest on dated crawls; uncrawled versions are marked "not checked".
- No invented traffic-by-country figures and no ranking guarantee except in negations.
- HTML lang attributes agree with hreflang codes on every version checked.
- Localised metadata and on-page content match the market each version claims to serve.
- The language selector works without cookies and never forces a crawler into one locale.
- Sitemap annotations regenerate correctly when translations change, if that method is used.
- New-market launches include hreflang generation and validation as release gates.
- No live language version is orphaned from navigation, sitemap, and annotations.

## Failure fixes

- Missing return tags: regenerate the full mesh from the mapping table; do not patch single pages.
- Invalid code errors: correct to ISO format, such as en-GB instead of en-UK or en_GB.
- Wrong version ranking: check canonical conflicts, internal links, and local relevance signals.
- Hreflang targets redirect: update annotations to final URLs and fix the redirect source links.
- One language canonicalised to another: restore self-canonicals and align sitemap entries.
- Crawlers stuck in one locale: remove forced redirects and expose a crawlable language selector.
- Partial translations annotated anyway: remove annotations for pages without true equivalents.
- If the page mapping is incomplete, mark gaps "not checked" and ask instead of inventing equivalents.
