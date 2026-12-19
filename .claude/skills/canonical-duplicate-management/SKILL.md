---
name: canonical-duplicate-management
description: "Resolve duplicate URLs and conflicting canonical signals across redirects, sitemaps, internal links, and hreflang. Use when the user asks about duplicate content, wrong canonical chosen by Google, parameter URLs, www or trailing-slash variants, or consolidating similar pages."
---

## When to use it

Use this skill when several URLs compete for the same content or Google picks an unexpected canonical.

- GSC reports "Duplicate without user-selected canonical" or "Alternate page with proper canonical tag".
- The same page is reachable via parameters, tracking codes, print views, or sorting/filter options.
- www/non-www, http/https, trailing-slash, or case variants all resolve with a 200 status.
- Similar landing pages, location pages, or product variants overlap heavily.
- A migration created old and new versions of the same content.
- Do not use it to justify doorway pages or near-identical pages built only to target keywords.

## Inputs needed — do not guess

Canonical decisions need evidence about which URL should win and why.

- `data/site.json`: preferred host, protocol, trailing-slash rule, CMS, and canonical policy.
- A dated crawl export with URL, status, canonical target, indexability, and internal inlinks.
- GSC indexing and canonical data (user-declared vs Google-selected), with date range and source.
- `data/gsc-templates/gsc-technical-sheet.md` for recording GSC evidence exactly as exported.
- `data/audit-templates/technical-audit-checklist.md` and `data/audit-templates/site-error-log.md`.
- The sitemap URL list and hreflang annotations, since both must agree with canonical choices.
- Business input: which variant converts, which URL is shared externally, and which must stay live.
- Parameter inventory: which parameters change content, which only sort/filter/track.
- Honesty rule: use only actual crawl/GSC/export data with date and source; no invented traffic shares.
- Honesty rule: clusters not crawled or not in GSC are labelled "not checked", not assumed fine.
- Honesty rule: an empty field means ask; sample clusters used for illustration are labelled sample data.

## Exact steps

1. Cluster duplicate and near-duplicate URLs from the crawl by content, title, and canonical target.
2. For each cluster, name the intended canonical: the version users should land on and share.
3. Check the declared canonical on every variant; it must be absolute and point to a 200 indexable URL.
4. Add a self-referencing canonical to every indexable page, including the canonical itself.
5. Remember canonical is a hint: Google may choose differently when signals conflict.
6. Align every signal to the same winner: canonical tag, internal links, sitemap, redirects, hreflang.
7. Remove non-canonical variants from the sitemap and from internal links; link only to the winner.
8. Consolidate with 301 redirects where pages truly merge and the variant need not stay live.
9. Keep variants live with canonicals only when users genuinely need them, such as print or sort views.
10. Handle parameters by discipline: canonical to the clean URL, clean internal links, robots rules if needed.
11. Note the URL Parameters tool was retired in 2022; do not plan around it.
12. Enforce one form everywhere for trailing slash, www/non-www, http/https, and letter case.
13. Redirect each non-preferred host/protocol/slash variant in a single hop to the preferred form.
14. Check canonical chains and loops; every canonical must point directly at the final URL.
15. Verify hreflang annotations reference final canonical post-redirect URLs only.
16. Compare user-declared vs Google-selected canonicals in GSC for the highest-value clusters.
17. Where Google disagrees, find the conflicting signal instead of merely repeating the tag louder.
18. Assess near-duplicates honestly: duplicate content is not a penalty.
19. Explain the real cost: lost control over which URL ranks and wasted crawl on variants.
20. Merge thin overlapping pages into one stronger page when intent is genuinely the same.
21. Differentiate pages that stay: unique content, purpose, and internal-link context per page.
22. Never use cloaking, doorway pages, hidden text, or fake reviews/ratings to manage duplicates.
23. Implement changes at the template/CMS level so new pages inherit correct canonical behaviour.
24. Re-crawl after deployment and verify status, canonical target, sitemap, and internal links agree.
25. Monitor GSC canonical reporting with dated exports; record what changed and when.
26. Log each cluster decision and rationale in `data/audit-templates/site-error-log.md`.

27. Check Open Graph URLs, structured data URLs, and breadcrumb links against the canonical winner.
28. Audit pagination and faceted combinations separately; they rarely share one correct rule.
29. Confirm canonical tags survive rendering and are present in the final HTML Google receives.
30. For syndicated content, agree canonical credit with the partner instead of assuming it.
31. Test representative clusters in GSC URL Inspection and record declared vs selected values.
32. Add canonical checks to release QA so new templates cannot ship conflicting signals.

## Output

Deliver a cluster-by-cluster decision record, not a vague warning about duplicate content.

- Cluster table: variant URLs, intended canonical, current declared canonical, Google-selected canonical.
- Signal audit per cluster: canonical tag, internal links, sitemap presence, redirects, hreflang.
- Action list grouped by fix type: 301 merge, canonical correction, link cleanup, sitemap removal.
- Parameter rules table: parameter, effect on content, handling chosen, and reason.
- Host/protocol/slash/case standard, with the single preferred form stated explicitly.
- Developer instructions precise enough to implement in templates without further interpretation.
- A plain note that canonicals are hints and there is no guarantee Google will honour every one.
- Dated before/after evidence from crawl and GSC, recorded in the GSC technical sheet.

## Quality bar

- Every indexable page carries a self-referencing canonical to its preferred URL form.
- Canonical, internal links, sitemap, redirects, and hreflang all name the same winner per cluster.
- No canonical points to a redirect, noindex page, blocked URL, or error page.
- One host, protocol, slash, and case form is used consistently across the whole site.
- Merged pages use single-hop 301s; live variants canonicalise cleanly without chains.
- Every claim traces to a dated crawl or GSC export; unchecked clusters say "not checked".
- No invented duplication percentages, no penalty scare tactics, no ranking guarantee language.
- Fixes live in templates and generation rules, not one-off manual edits that will regress.
- Open Graph, schema, breadcrumb, and internal-link URLs agree with the declared canonical.
- Pagination and facet handling follow documented rules tested on real URL combinations.
- Canonical tags are present in rendered HTML, not only in an unrendered template draft.
- URL Inspection spot checks are dated and recorded for the highest-value clusters.
- Release QA includes a canonical check for every new template or URL pattern.
- Merged URLs retain their redirect targets through future migrations and redesigns.

## Failure fixes

- Google keeps choosing another canonical: find conflicting links, sitemap entries, or redirects and align them.
- Canonical tag ignored on parameter URLs: clean internal links first; add robots rules only with care.
- Redirect chains after consolidation: point every old URL directly at the final canonical in one hop.
- Canonical points to a noindex or blocked page: choose an indexable winner or fix the target's directives.
- Slash/host variants both indexed: enforce server-level redirects and update all internal references.
- Near-duplicate location pages compete: merge or genuinely differentiate; never spin doorway variants.
- CMS regenerates wrong canonicals: fix the template or plugin setting, then re-crawl to verify.
- If business intent for a cluster is unknown, mark it "not checked" and ask before merging anything.
